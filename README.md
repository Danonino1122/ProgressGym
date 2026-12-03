# ProgressGym

App web para registrar los pesos del gimnasio y ver cuánto levantaste la última vez en cada ejercicio. Funciona sin internet y se instala en la pantalla de inicio del teléfono.

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La app completa |
| `manifest.json` | Nombre e íconos para instalarla como app |
| `sw.js` | Hace que funcione sin internet |
| `icon-*.png`, `apple-touch-icon.png` | Íconos |

## Publicarla gratis en GitHub Pages

1. Crea una cuenta en [github.com](https://github.com) (gratis).
2. Botón **+** (arriba a la derecha) → **New repository**.
   - Nombre: `ProgressGym`
   - Público (**Public**). GitHub Pages gratis requiere repositorio público. Tus pesos **no** se suben: se guardan solo en tu teléfono.
   - **Create repository**.
3. En el repositorio nuevo: **uploading an existing file** → arrastra todos los archivos de esta carpeta (no la carpeta `.claude`) → **Commit changes**.
4. **Settings** → **Pages** → en *Branch* elige `main` y `/ (root)` → **Save**.
5. Espera 1–2 minutos. Tu app queda en:
   `https://TU-USUARIO.github.io/ProgressGym/`

## Instalarla en el teléfono

Abre ese enlace en el teléfono:

- **Android (Chrome):** menú ⋮ → **Instalar app** (o *Agregar a pantalla de inicio*).
- **iPhone (Safari):** botón Compartir → **Agregar a pantalla de inicio**.

Ábrela una vez con internet; a partir de ahí funciona también sin señal.

## Cómo se usa

1. Toca un grupo muscular (o **Empezar** en el grupo sugerido para hoy).
2. La primera vez, agrega tus ejercicios (ej. *Curl con barra*).
3. Toca un ejercicio: ya aparece el peso de la última vez.
   - Si usaste el mismo: **✓ Guardar**.
   - Si subiste o bajaste: **+2.5 / −2.5** y luego **✓ Guardar**.
   - Las reps son opcionales.
4. Si aparece **↑ subir**, llevas 2 sesiones con el mismo peso llegando a tus reps meta: toca subir peso.

## Respaldo (importante)

Los datos viven **solo en tu teléfono**. Si borras los datos del navegador o cambias de teléfono, se pierden.
Cada cierto tiempo entra a **⚙ Ajustes → Exportar** y guarda el archivo (en Drive, WhatsApp contigo mismo, etc.).
Para recuperarlos: **⚙ Ajustes → Importar**.

## Actualizar la app

Si cambias algún archivo, súbelo de nuevo a GitHub y en `sw.js` cambia `progressgym-v1` por `progressgym-v2` (v3, v4…). Así el teléfono descarga la versión nueva.
