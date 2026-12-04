# Analiza danych prestrzennych: Laboratiorium 3

> - Autor: Tobiasz Sleziona
> - Nr dziennika: 103868

# Prosty wykrywacz aut

W tym laboratorium zaprojektowano prosty wykrywacz aut z użyciem modelu YOLO oraz bibliotek Streamlit, Rasterio, Plotly. Sprawozdanie zawiera tylko najważniejszy kod oraz informacje; Cały kod znajduje się w `app.py`.

## Narzędzia
Narzędzia użyte w tym laboratorium:
- **Streamlit** -- biblioteka do pisania aplikacji webowych
- **Rasterio** --  odczyt danych rastrowych z georeferencją (GeoTIFF)
- **Ultralytics/YOLO** -- narzędzie do detekcji obiektów; model yolo11n-obb

## Aplikacja, wczytywanie obrazów GeoTIFF

1. Utworzono plik `app.py` z prostym boilerplatem Steamlit. Aplikacja (jak każda aplikacja Streamlit) po każdej interakcji użytkownika będzie wykonywała cały skrypt pliku od nowa.

```python
st.set_page_config(page_title="Simple Cars Detector", page_icon="🚗", layout="wide")

st.title("🚗 Simple Cars Detector")
st.write("Wgraj zdjęcie lotnicze lub ortofotomapę w formacie GeoTIFF i kliknij „Wykrywaj”.")
```

2. Dodano funkcjonalnośc wysyłania oraz wyświetlania obrazów GeoTIFF za 
pomocą biblioteki `rasterio`. Funkcja loguje również metadane typu `width`
czy `height`.

```python
@st.cache_data
def read_geotiff(data: bytes) -> tuple[np.ndarray, dict]:
    with MemoryFile(data) as memfile, memfile.open() as src:
        bands = src.read(list(range(1, min(src.count, 3) + 1)))
        meta = {
            "width": src.width, "height": src.height, "count": src.count, "dtype": src.dtypes[0],
            "crs": src.crs.to_string() if src.crs else None, "res": src.res, "transform": src.transform,
        }
    ...
    return bands.transpose(1, 2, 0), meta

...

uploaded = st.file_uploader("Plik GeoTIFF", type=["tif", "tiff"])
if uploaded is None: st.stop()

image, meta = read_geotiff(uploaded.getvalue())
```

> Dane pliku są odczytywane za pomocą Rasterio. Odczytywane są dane o pasmach, CRS, transofrmację pikseli na współrzędne na mapie (`[row, col] -> [crs_x,crs_y]`), rozdzielczości, wysokości oraz szerokości obrazu.
> 
> - Pasma w Rasterio numerują się od 1. Bierzemy pierwsze 3 (RGB).
> - `bands.transpose(1, 2, 0)` przenosi informacje o pasmach na sam początek listy: [wysokość, szerokość, pasma] na [pasma, wysokość, szerokość]

![img_1.png](imgs/img_1.png)


3. Dodano sidebar z metadanymi obrazu, który uruchamia się po funkcji `read_geotiff(...)`.

```python
with st.sidebar:
    st.header("Metadane")
    st.write(f"Rozmiar: {meta['width']} x {meta['height']} px, pasma: {meta['count']} ({meta['dtype']})")
    st.write(f"Układ współrzędnych: {meta['crs'] or 'brak (zwykły TIFF)'}")
    if meta["crs"]:
        st.write(f"Rozmiar piksela: {meta['res'][0]:.2f} x {meta['res'][1]:.2f}")
    st.write(f"Współrzędne narożników: {meta["transform"] * (0, 0)} {meta["transform"] * (meta["width"], meta["height"])}")

```

4. Dodano konwersję zdjęć na format 8-bitowy — Zdjęcia satelitarne i 
lotnicze często są 16-bitowe lub zmiennoprzecinkowe, co utrudnia wyświetlanie.

```python
def to_uint8(bands: np.ndarray) -> np.ndarray:
    if bands.dtype == np.uint8: 
        return bands
    
    low, high = np.nanpercentile(bands, (2, 98))
    return (np.clip((bands - low) / max(high - low, 1e-9), 0, 1) * 255).astype(np.uint8)
```

> Ideą funkcji jest rozciągnięcie wartości obrazu do zakresu 8-bitowego, czyli [0,255], omijając dane skrajne oraz wartości NaN.

5. Dodano interaktywny pogląd z przybliżaniem za pomocą biblioteki Plotly.
Wyświetlana jest kopia obrazu, zeskalowana do maksymalnego rozmiaru
3000x3000px oraz w formacie JPEG; Model YOLO będzie pracować na
oryginalnym obrazie.

```python
DISPLAY_MAX_PX = 3000  # larger images are shrunk for display only (zooming in shows no more detail)
PLOTLY_CONFIG = {"scrollZoom": True, "displaylogo": False}

...

@st.cache_data
def image_source(image: np.ndarray) -> tuple[str, float]:
    picture = Image.fromarray(image)
    picture.thumbnail((DISPLAY_MAX_PX, DISPLAY_MAX_PX))  # Scale
    
    buffer = io.BytesIO()
    picture.save(buffer, format="JPEG", quality=85)  # JPEG convert
    
    return "data:image/jpeg;base64," + base64.b64encode(buffer.getvalue()).decode(), image.shape[1] / picture.width


def interactive_view(image: np.ndarray) -> go.Figure:
    source, scale = image_source(image)
    fig = go.Figure(go.Image(source=source, dx=scale, dy=scale, x0=scale / 2, y0=scale / 2, hoverinfo="skip"))
    ...
    fig.update_xaxes(visible=False, range=[0, image.shape[1]])
    fig.update_yaxes(visible=False, range=[image.shape[0], 0], scaleanchor="x")  # rows grow downwards
    return fig

...

st.plotly_chart(interactive_view(image), config=PLOTLY_CONFIG, width="stretch")
```

> Osie wykresu **Plotly** są w piskelach oryginalnego obrazu, nie
> zeskalowanej kopii (funkcje `fig.update_xaxes(...)` oraz
> `fig.update_yaxes(...)`) — Umożliwia to rysowanie ramek YOLO bez
> przeliczania współrzędnych

---

## Dodanie modelu i predykcje

1. Wybrano odpowiedni model YOLO trenowany na zdjęciach satelitarnych.

```python
MODEL_FILE = "yolo11n-obb.pt"
```

2. Dodano funkcjonalność predykcji (na początku na całym obrazie, później zostanie dodana możliwość
predykcji na kafelkach obrazu).

```python
@st.cache_resource
def load_model() -> YOLO:
    return YOLO(MODEL_FILE)

...

if st.button("Wykrywaj", type="primary"):
    with st.spinner("Wykrywam obiekty na całym obrazie..."):
        result = load_model().predict(image[..., ::-1].copy(), conf=0.25, verbose=False)[0]
    ...

```

> - Obiekt `results` posiada `.names` oraz `.obb`, czyli nazwy klas oraz ramki predykcji.
> - Obiekty ramek zawarte w liście `results.obb` posiadają `.xyxyxyxy`: 4 narożniki każdej ramki, `.cls`: indeks klasy oraz `.conf`: pewność predykcji od 0 do 1.

![img_2.png](imgs/img_2.png)

3. Dodano podział obrazu na kafelki, aby ułatwić pracę inferencji modelu
YOLO; Zaktualizowano funkcjonalność `st.button("wykrywaj")`, używając
nowej funkcji predykcyjnej `detect_tile` oraz konkatenując predykcje
pojedynczych kafelek.

```python
VEHICLE_CLASSES = {"small vehicle", "large vehicle"}

TILE = 1024  # the model sees the image in tiles of this size
OVERLAP = 128  # tiles overlap, so a car on a tile edge is whole in one of them
MIN_CONF = 0.1  # detection keeps weak boxes too; the slider filters them afterwards

...

def tiles(width: int, height: int) -> list[tuple[int, int]]:
    step = TILE - OVERLAP
    return [(col, row) for row in range(0, max(height - OVERLAP, 1), step)
            for col in range(0, max(width - OVERLAP, 1), step)]


def detect_tile(image: np.ndarray, col: int, row: int) -> list[dict]:
    tile = image[row:row + TILE, col:col + TILE]
    result = load_model().predict(tile[..., ::-1].copy(), imgsz=TILE, conf=MIN_CONF, agnostic_nms=True, verbose=False)[0]
    boxes = []
    
    for corners, cls, score in zip(result.obb.xyxyxyxy.cpu().numpy(), result.obb.cls.tolist(), result.obb.conf.tolist()):
        label = result.names[int(cls)]
        cx, cy = corners.mean(axis=0)
        # Overlapping tiles see the same car twice; keep it only in the tile whose inner part holds its centre.
        inner = (col == 0 or cx >= OVERLAP / 2) and (row == 0 or cy >= OVERLAP / 2) \
            and (col + TILE >= image.shape[1] or cx < TILE - OVERLAP / 2) \
            and (row + TILE >= image.shape[0] or cy < TILE - OVERLAP / 2)
        if label in VEHICLE_CLASSES and inner:
            boxes.append({"label": label, "score": score, "corners": corners + (col, row)})
    return boxes

...

if st.button("Wykrywaj", type="primary"):
    positions = tiles(meta["width"], meta["height"])
    progress = st.progress(0.0, text="Wczytuję model...")
    boxes = []
    
    for i, (col, row) in enumerate(positions, start=1):
        boxes += detect_tile(image, col, row)
        progress.progress(i / len(positions), text=f"Kafelek {i} z {len(positions)}: wykryto {len(boxes)} pojazdów")
    
    st.session_state.boxes = boxes
```

> Funkcja `tiles(...)` zwraca lewe górne narożniki kafelków.
> 
> Funkcja `detect_tile(...)` wykrywa wszystkie obiekty na danym kafelku,
> opisanym przez `col` oraz `row`.

4. Dodano rysowanie ramek na zdjęciu poprzez aktualizację funkcji `interactive_view(...)`, biorącą dodatkowy argument `boxes`. Dodano dodatkowo slajder progu pewności predykcji.

```python
def interactive_view(image: np.ndarray, boxes: list[dict]) -> go.Figure:
    source, scale = image_source(image)
    fig = go.Figure(go.Image(source=source, dx=scale, dy=scale, x0=scale / 2, y0=scale / 2, hoverinfo="skip"))

    xs, ys = [], []
    for box in boxes:
        corners = box["corners"]
        xs += [*corners[:, 0], corners[0, 0], None]
        ys += [*corners[:, 1], corners[0, 1], None]

    fig.add_trace(go.Scatter(x=xs, y=ys, mode="lines", line={"color": BOX_COLOR, "width": 2}, hoverinfo="skip"))

    ... # invisible points in box centres, only for the hover label

    fig.update_xaxes(visible=False, range=[0, image.shape[1]])
    fig.update_yaxes(visible=False, range=[image.shape[0], 0], scaleanchor="x")  # rows grow downwards
    return fig

...

# confidence slider
conf = st.slider("Próg pewności", MIN_CONF, 0.95, 0.25, 0.05)
shown = [b for b in boxes if b["score"] >= conf]

...
st.plotly_chart(interactive_view(image, shown), config=PLOTLY_CONFIG, width="stretch")
```

![img_3.png](imgs/img_3.png)

5. Dodano tabelę z wszystkimi predykcjami pojazdów.

```python
def results_table(boxes: list[dict], transform) -> pd.DataFrame:
    rows = []
    for box in boxes:
        col, row = box["corners"].astype(float).mean(axis=0)  # float64: map coordinates need the precision
        x, y = transform * (col, row)  # pixel -> map coordinates of the box centre
        rows.append({"klasa": box["label"], "pewność": round(box["score"], 2),
                     "kolumna": round(col), "wiersz": round(row), "x": round(x, 2), "y": round(y, 2)})
    
    return pd.DataFrame(rows, columns=["klasa", "pewność", "kolumna", "wiersz", "x", "y"])

...

st.dataframe(results_table(shown, meta["transform"]), hide_index=True)
```

![img_4.png](imgs/img_4.png)

---

## Testy

Aplikację przetestowano na obrazie skrawka Opola przy dwóch
rozdzielczościach: 10cm na piksel oraz 25cm na piksel.

![img_5.png](imgs/img_5.png)


### `opole_10cm.tif`

- Aplikacja oraz model YOLO znalazło **151** pojazdóœ przy minimalnej
pewności 0.10. **138** z tych predykcji miała przynajmniej pewność 0.5,
zaś tylko **104** miało pewność większą lub równą 0.75.
- Dla progu pewności równej 0.50 aplikacja znalazła 3 duże pojazdy oraz 135
małych. Maksymalna pewność dla pojedynczej predykcji wynosi 0.85.

![img_6.png](imgs/img_6.png)

### `opole_25cm.tif`

- Aplikacja oraz model YOLO znalazło wyłącznie **2** pojazdy przy progu pewności równym 0.10.
- Predykcje miały pewności 0.14 dla pojazdu dużego oraz 0.10 dla pojazdu
małego: model o wiele gorzej sobie radzi z tą rozdzielczością.

![img_7.png](imgs/img_7.png)