# Rolla — notas del repositorio

## Qué es Rolla

Un instrumento de percusión formado por **dos mitades que nunca se conectan por
cable**: una webapp secuenciador que corre en el navegador del celular, y un
dispositivo físico de madera con 4 solenoides comandado por un Arduino Nano.

**El acoplamiento entre ambas es óptico.** El celular se apoya en la carcasa y
4 sensores LDR pegados sobre los parches del borde inferior de la pantalla leen
el destello blanco→negro para disparar los solenoides. Esto convierte decisiones
de CSS en decisiones de hardware: ver §3.

## 1. Estructura

| Ruta | Qué es | Cómo se edita |
|---|---|---|
| `index.html` | Landing de rolla.ar | **Cirugía con scripts** — ver §2 |
| `app/index.html` | La webapp (rolla.ar/app) | Archivo normal, edición directa |
| `arduino/` | Firmware | **Ignorado por git** (el repo es público) |
| `assets/` | Video e imágenes de la landing | — |
| `CNAME` | Dominio `rolla.ar` | No tocar |

## 2. La landing NO es un HTML normal

`index.html` pesa ~1,6 MB y es un export de Claude Design: un bundle
autocontenido con React y Babel embebidos. **No se edita con buscar-y-reemplazar
directo.** Antes de tocarlo, entender esto:

- El HTML visible del envoltorio **no es la página**. Al cargar, el runtime hace
  `document.documentElement.replaceWith(...)` (~línea 320): cualquier cosa puesta
  en el envoltorio exterior se borra. Todo lo que tenga que sobrevivir va
  **adentro del template**.
- El contenido real vive en `<script type="__bundler/template">` (~línea 391),
  como **un string JSON** en una sola línea.
- Los componentes (`OnePage`, `NavBar`, `PhoneFrame`, `Button`…) viven en
  `<script type="__bundler/manifest">` (~línea 379): un JSON de
  `asset-id → {mime, compressed, data}`, donde `data` es **base64 de gzip** del
  fuente JSX.

**Receta para editar** (decodificar → modificar → recomprimir → reinsertar):

```python
import json, base64, gzip
lines = open('index.html', encoding='utf-8').readlines()

# -- contenido de la página (template) --
html = json.loads(lines[390].rstrip('\n'))
# ...modificar html...
nuevo = json.dumps(html, ensure_ascii=False).replace('</', '<\\u002F')
lines[390] = nuevo + '\n'

# -- un componente (manifest) --
reg = json.loads(lines[378].strip())
src = gzip.decompress(base64.b64decode(reg[ASSET_ID]['data'])).decode()
# ...modificar src...
nuevo_b64 = base64.b64encode(gzip.compress(src.encode(), 9)).decode('ascii')
lines[378] = lines[378].replace(f'"data":"{viejo_b64}"', f'"data":"{nuevo_b64}"')
```

Reglas:
- Escapar `</` como `</`: un `</script>` literal cortaría el `<script>`
  que contiene el template.
- Usar `ensure_ascii=False` para no convertir los acentos en `\uXXXX`.
- Preferir reemplazos quirúrgicos de un solo campo antes que reserializar todo.
- **Verificar siempre** que los dos JSON siguen parseando después de editar.
- El runtime recrea los `<script>` copiando **todos** los atributos, así que un
  tag con `data-*` (p. ej. el beacon de analytics) sobrevive — pero debe ir
  dentro del template, nunca en el envoltorio.

## 3. La webapp y los sensores LDR

`app/index.html` es un **único archivo autocontenido** (~1990 líneas, CSS y JS
inline, sin build, sin dependencias salvo Google Fonts). Audio sintetizado con
Web Audio API. Persiste en `localStorage` (`rola_melodies`, `rolla_session`).

Restricciones que vienen del hardware:

- **Los parches son una interfaz física.** Los LDR de la carcasa leen su
  blanco→negro. No cambiar sus colores ni su geometría sin entender el efecto
  en la detección.
- **Tres capas tienen que quedar alineadas verticalmente**: las cabeceras de
  pista (`.th-tracks`), la grilla del canvas (`tW=(wW-RULER)/TRACKS`, en JS) y
  los parches (`.indicators`). Si se toca una, revisar las tres.
- **`TWIN = 0.08`** beats es cuánto queda encendido el parche. A 160 BPM (el
  máximo) son **30 ms**, que es toda la ventana que tiene el firmware para
  detectarlo.
- **Los tiempos de `startCalibration()` están acoplados al firmware**: parches
  blancos de 0 a 12300 ms, negros de 12300 a 17300 ms. Cambiarlos rompe la
  calibración del dispositivo.

El acoplamiento está documentado en detalle en `arduino/README.md` §5
(ese archivo está fuera de git; existe solo en la copia local).

## 4. Firmware

En `arduino/`, **ignorado por git** porque el repo es público. Implica que **no
tiene historial de versiones**: sacar copia antes de cambios grandes.
`arduino/README.md` tiene la documentación completa (hardware, pinout,
calibración, problemas abiertos).

## 5. Deploy

Push a `main` → GitHub Actions (`.github/workflows/deploy-pages.yml`) → GitHub
Pages → **rolla.ar**. Tarda ~20 s. El workflow publica el árbol completo del
repo salvo las exclusiones del `rsync`.

- El DNS lo maneja Cloudflare, **sin proxy** (los registros A apuntan directo a
  GitHub Pages). La analítica es Cloudflare Web Analytics por beacon, instalado
  en ambas páginas.
- Pages funciona con repo público en plan gratuito; pasarlo a privado tumbaría
  el sitio salvo con plan pago.

**Pedir confirmación al usuario antes de cada commit y cada push.**

## 6. Cómo probar

No hay build. Servidor local sobre la raíz del repo:

```bash
python3 -m http.server 8934 --bind 0.0.0.0
```

Para probar en el celular (misma red Wi-Fi): `http://<IP-LAN>:8934/...`.
Obtener la IP con `ifconfig | grep "inet "` — **cambia seguido**, verificarla en
vez de reutilizar una anterior.

- **Pasar siempre una URL con cache-busting** (`?v=N`) al usuario: el Safari del
  iPhone cachea agresivamente y ya generó diagnósticos equivocados.
- El `body` de la webapp tiene `touch-action:none`, lo que vuelve poco fiables
  los clicks simulados en el panel del navegador. Conviene manejarla por JS
  (`startPlay()`, `toggleMenu()`…) y verificar **midiendo el DOM**, no de vista.
- "Chrome en el iPhone" usa WebKit, igual que Safari: un bug que aparece en los
  dos **no** descarta que sea específico de WebKit.
