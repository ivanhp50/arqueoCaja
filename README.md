# Corte de Caja POS (Bs.)

Aplicación web instalable (PWA) en HTML, CSS y JavaScript puro para realizar el conteo de efectivo, cierre de caja y emisión de ticket térmico de 80 mm en Bolivianos (Bs.).

## Características

- **Conteo completo en Bs.:** Billetes (`200`, `100`, `50`, `20`, `10`) y monedas (`5`, `2`, `1`, `0.50`, `0.20`, `0.10`).
- **Total Monedas directo:** Campo opcional para ingresar el monto total en monedas sin desglosar cada corte.
- **Monto QR:** Se suma automáticamente al Total General y se separa en el resumen y ticket.
- **Denominaciones configurables:** Permite mostrar u ocultar cortes individuales y guarda la preferencia en `localStorage`.
- **Impresión térmica 80 mm:** Formato optimizado en blanco y negro (`@media print`) con vista previa antes de imprimir.
- **Modo Claro / Oscuro:** Cambio rápido con persistencia local.
- **PWA instalable y offline:** Incluye botón **Instalar App** en la barra superior, `manifest.json`, Service Worker (`sw.js`) e íconos PNG.

## Atajos de teclado

| Atajo | Acción |
| :--- | :--- |
| `Ctrl` + corte (o `Alt` + corte) | Salta directo a la denominación (ej. `Ctrl + 200`, `Ctrl + 0.5`) |
| `Ctrl + M` / `Alt + M` | Salta al campo **Total Monedas (Bs.)** |
| `Ctrl + Q` / `Alt + Q` | Salta al campo **Monto QR (Bs.)** |
| `Enter` / `↓` | Avanza al siguiente campo visible |
| `Shift + Enter` / `↑` | Retrocede al campo anterior |
| `Ctrl + P` | Abre la impresión del ticket en 80 mm |
| `Esc` | Cierra modales abiertos |

## Publicación en GitHub Pages

1. Sube todo el contenido de esta carpeta a un repositorio público en GitHub (en la raíz de la rama `main`).
2. Ve a **Settings → Pages → Build and deployment**.
3. Selecciona **Deploy from a branch**, rama `main` y carpeta `/ (root)`, luego guarda.
4. Abre la URL generada (`https://TU_USUARIO.github.io/TU_REPO/`).

## Instalación como App

- **PC (Chrome / Edge):** Haz clic en el botón **Instalar App** en la barra superior (o en el ícono de instalación de la barra de direcciones).
- **Android (Chrome):** Toca **Instalar App** o el menú `⋮` → **Instalar aplicación**.
- **iPhone / iPad (Safari):** Toca **Compartir** → **Añadir a pantalla de inicio**.
