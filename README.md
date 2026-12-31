# Nintendo DSi — Dual Screen Edition (Fork en Español para TWiLight Menu++)

> [!IMPORTANT]
> **Solo para Nintendo DSi con tarjeta SD / microSD (sin flashcart R4).**
> El binario publicado en **Releases** está compilado exclusivamente para **Nintendo DSi** usando **TWiLight Menu++** desde la ranura SD interna de la consola (con **Unlaunch**). No está pensado para tarjetas R4 ni Nintendo DS Fat/Lite sin modificar la compilación.

Este proyecto es un **fork en español y optimizado** del proyecto original **[nds-r4-dual-screen-menu](https://github.com/OrkunTarlaci/nds-r4-dual-screen-menu)** creado por **[Orkun Tarlacı (@OrkunTarlaci)](https://github.com/OrkunTarlaci)**. Todo el mérito del diseño original del menú 3D de doble pantalla, los cartuchos, el motor de escenas 3D y la integración con [TWiLight Menu++](https://github.com/DS-Homebrew/TWiLightMenu) pertenece a su creador original.

TWiLight Menu++ sigue instalado y se encarga de lanzar tus juegos (NDS vía `nds-bootstrap`, GBA vía `GBARunner2` y GB/GBC vía `GameYob`), manteniendo intactas tus partidas guardadas y ajustes por juego.

![Escenas del menú](docs/img/scenes.png)

---

## Novedades de este fork

- **Interfaz 100% en español:** todos los textos, fechas (`Dom–Sáb`, `Ene–Dic`), avisos y controles traducidos y medidos para la pantalla de 256 px, con soporte completo de caracteres españoles (`ÁÉÍÓÚÑ¿¡`).
- **7 temas en vivo (botón `X`):** `Oscuro`, `Polar` (claro estilo DSi), `Rojo`, `Morado`, `Esmeralda`, `Cyber` y `Dinámico` (adapta el color de acento a la portada de cada juego).
- **Música de fondo en loop por hardware:** escanea automáticamente todos los archivos `.wav` e `.ima` en `SD:/_macro/bgm/` (hasta 32 canciones), muestra el nombre real del archivo y desplaza los títulos largos con efecto **marquee**. Los `.wav` largos se reproducen mediante **streaming desde la SD con doble búfer de 64 KB** sincronizado por hardware (`TIMER0+TIMER1`), sin límite de duración ni de tamaño.
- **Favoritos (botón `Y`):** marca o desmarca cualquier juego con distintivo dorado y acceso rápido desde la pestaña **`FAV`**.
- **Navegación rápida para colecciones grandes (hasta 400 juegos):**
  - `▲ / ▼` salta de **10 en 10** juegos.
  - `B + ◀ / ▶` salta por **letra inicial** (`A → B → C…`) con insignia flotante.
  - Mantener `◀ / ▶` acelera progresivamente el desplazamiento.
- **Fluidez a 60 FPS en colecciones grandes:**
  - Escaneo diferido en segundo plano para que la animación de inicio corra a **60 FPS** incluso con más de 300 juegos.
  - El escaneo en segundo plano se pausa automáticamente cuando hay un personaje 3D activo (`bossK > 0`).
  - Los **3 espacios HD en VRAM** (`FACE_SLOTS`) se reservan antes que las miniaturas, evitando cuadros de color sólido al navegar más allá del juego #48.
- **Más ajustes en el panel `X`:** reloj `24h / 12h`, activar o desactivar escenas 3D, pestañas vacías ocultas automáticamente y distintivo `3D` en la pantalla superior.
- **Compatibilidad de compilación:** actualizado para versiones recientes de **BlocksDS** (`arm7/source/main.c`) y generación de fuentes en Linux (DejaVu Sans / Liberation Sans).

---

## Instalación rápida (desde Releases)

### Requisitos previos
- Una **Nintendo DSi** con **Unlaunch** y **TWiLight Menu++** ya funcionando desde su tarjeta SD/microSD (guía oficial: [dsi.cfw.guide](https://dsi.cfw.guide/)).
- Copia de seguridad de tu NAND y respaldo de tus archivos actuales `SD:/_nds/TWiLightMenu/r4menu.srldr` y `SD:/_nds/TWiLightMenu/settings.ini`.

### Pasos
1. Descarga el `.zip` desde la sección [**Releases**](../../releases).
2. Descomprímelo directamente en la **raíz de tu tarjeta SD / microSD** (reemplazará `_nds/TWiLightMenu/r4menu.srldr` y copiará `_macro/scenes/` y `_macro/bgm/`).
3. Activa el tema **R4** en TWiLight Menu++:
   - Edita `SD:/_nds/TWiLightMenu/settings.ini` y cambia `THEME = ...` a `THEME = 2`, **o**
   - Mantén presionado **SELECT** al encender la DSi para abrir los ajustes de TWiLight Menu++ y selecciona el tema **R4**.
4. Coloca tus juegos en las carpetas estándar de TWiLight Menu++ (sin subcarpetas):
   - `SD:/roms/NDS/`
   - `SD:/roms/GBA/`
   - `SD:/roms/GB/` y `SD:/roms/GBC/`

> [!NOTE]
> Al actualizar TWiLight Menu++ en el futuro, `r4menu.srldr` se sobrescribe; solo vuelve a copiar el `r4menu.srldr` del Release. Para volver al tema original en cualquier momento, mantén **SELECT** al iniciar y cambia de tema.

---

## Música de fondo (`SD:/_macro/bgm/`)

> Este repositorio **no incluye canciones**. Puedes añadir las tuyas siguiendo estas indicaciones.

El menú reproduce música en bucle infinito directamente por el **hardware de sonido de la DSi (DMA)**, manteniendo los 60 FPS:
- **`.wav` largos (>128 KB):** se reproducen por **streaming desde la SD con doble búfer de 64 KB** sincronizado por hardware (`TIMER0+TIMER1`), **sin límite de duración ni de tamaño** y en calidad **16-bit** real.
- **`.wav` cortos e `.ima` (IMA-ADPCM por hardware):** se cargan completos en RAM con **0% de uso de SD**.

1. Copia tus archivos `.wav` (o `.ima`) en la carpeta **`SD:/_macro/bgm/`** (hasta 32 canciones; el nombre del archivo será el nombre que aparezca en el menú).
2. Formato recomendado para cada `.wav`:
   - **WAV PCM sin compresión (`16-bit` o `8-bit`)**
   - **Mono (1 canal)**
   - **Frecuencia:** `22050 Hz` (recomendado, calidad óptima en DSi; soporta de `4000 Hz` a `44100 Hz`)
3. Ejemplos para convertir cualquier `.mp3` o `.flac`:
   ```bash
   # Con ffmpeg (recomendado: 16-bit mono a 22050 Hz, sin límite de duración):
   ffmpeg -i "cancion.flac" -ac 1 -ar 22050 -sample_fmt s16 "Mi Cancion.wav"

   # Con SoX (remuestreo Sinc de muy alta calidad):
   sox "cancion.flac" -b 16 -c 1 -e signed-integer "Mi Cancion.wav" gain -n -1 rate -v 22050
   ```
4. En el menú, presiona **`X` → Música** para cambiar de canción en vivo o desactivarla. Tu elección se guarda en `SD:/_macro/config.txt`.

---

## Controles

| Botón / Táctil | Acción |
|---|---|
| `◀` `▶` o deslizar | Elegir juego (mantener acelera) |
| `▲` `▼` | Saltar de **10 en 10** juegos |
| `B` + `◀` / `▶` | Saltar por **letra inicial** |
| `A` o tocar el cartucho central | Iniciar juego |
| `L` / `R` o pestañas superiores | Cambiar de sección (`NDS`, `GBA`, `GB`, `FAV`) |
| `X` | Abrir **Opciones y Temas** (Tema, Reloj, Escenas 3D, Música) |
| `Y` | Añadir / quitar de **Favoritos** |
| `SELECT` | Ajustes de TWiLight Menu++ |
| `START` | Menú DSi original de TWiLight Menu++ |

---

## Estructura en la SD

```text
SD:/
├── BOOT.NDS                       # TWiLight Menu++ (no modificar)
├── roms/
│   ├── NDS/                       # Juegos NDS (saves en roms/NDS/saves/)
│   ├── GBA/                       # Juegos GBA
│   ├── GB/  GBC/                  # Juegos GB / GBC
├── _macro/
│   ├── bgm/                       # Tus canciones .wav (PCM mono 16-bit 22050 Hz) o .ima
│   ├── scenes/                    # Personajes 3D animados (.scn)
│   ├── labels/                    # (Opcional) Etiquetas de cartucho (.lbl)
│   ├── cards/                     # (Opcional) Caras HD de cartucho (.crd)
│   ├── hero/                      # (Opcional) Fondos difuminados (.bg2)
│   ├── config.txt                 # Generado automáticamente (tema, reloj, 3D, música)
│   ├── favs.txt                   # Generado automáticamente (tus favoritos)
│   └── last.txt                   # Último juego seleccionado
└── _nds/TWiLightMenu/
    ├── r4menu.srldr               # ESTE MENÚ (dualDSi.nds renombrado)
    └── settings.ini               # THEME = 2
```

---

## Compilar desde el código fuente

Requiere **Python 3.10+** (`Pillow`, `NumPy`) y **BlocksDS** (`/opt/wonderful` y `/opt/blocksds/core`). Consulta [docs/TEST_TOOLS.md](docs/TEST_TOOLS.md) y [docs/DSI_TWILIGHT.md](docs/DSI_TWILIGHT.md) para más detalles.

```bash
python3 tools/test/placeholder_art.py        # o coloca tus plantillas en tools/carts/AD3P.png y tools/photos/gba_cart.png
python3 tools/make_assets.py .
python3 tools/assemble_dual.py
bash ./build.sh dualDSi "-DTWILIGHT"
```

El binario generado `dualDSi.nds` se copia como `SD:/_nds/TWiLightMenu/r4menu.srldr`.

---

## Créditos y licencias

- **Creador original:** **[Orkun Tarlacı (@OrkunTarlaci)](https://github.com/OrkunTarlaci)** — autor del proyecto original [OrkunTarlaci/nds-r4-dual-screen-menu](https://github.com/OrkunTarlaci/nds-r4-dual-screen-menu), en el cual se basa este fork.
- [BlocksDS](https://github.com/blocksds/sdk) — SDK de desarrollo para Nintendo DS/DSi.
- [TWiLight Menu++](https://github.com/DS-Homebrew/TWiLightMenu) — Lanzador y `nds-bootloader`.
- **Modelos 3D:** autores de Sketchfab bajo licencia CC BY 4.0 detallados en [models/CREDITS.md](models/CREDITS.md).
- `bootloader/` y `COPYING`: GNU GPL v2.

Nintendo, Nintendo DS, Nintendo DSi y Game Boy son marcas registradas de sus respectivos propietarios. Este proyecto no está afiliado a Nintendo y no incluye ROMs, portadas ni archivos de audio.
