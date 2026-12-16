# SCI Campo – Guía de publicación e instalación

App web instalable (PWA) para diligenciar los formatos del Sistema Comando de Incidentes en campo.
No necesita servidor, no tiene costo, funciona sin internet una vez instalada y los datos quedan solo en el dispositivo.

## Archivos del paquete

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La app completa, incluidas las plantillas oficiales HSES (201, 202, 204, 205, 207, 211, 214, 221) |
| `sw.js` | Permite que la app funcione sin internet |
| `manifest.webmanifest` | Permite instalarla como app en celular y PC |
| `icon-192.png`, `icon-512.png` | Íconos de la app |

Suba los cinco archivos juntos, en la misma carpeta.

## 1. Publicar gratis en GitHub Pages (una sola vez, unos 10 minutos)

1. Cree una cuenta gratuita en https://github.com (si no la tiene).
2. Arriba a la derecha: **+ › New repository**. Nombre: `sci-campo`. Marque **Public**. Clic en **Create repository**.
3. En el repositorio nuevo, clic en **uploading an existing file** (o **Add file › Upload files**).
4. Arrastre los cinco archivos del paquete (no la carpeta, los archivos). Clic en **Commit changes**.
5. Vaya a **Settings › Pages**. En *Branch* elija `main` y carpeta `/ (root)`. Clic en **Save**.
6. Espere 1 a 2 minutos y recargue esa página. Aparecerá la dirección de su app:
   `https://SU-USUARIO.github.io/sci-campo/`

Comparta esa dirección con su equipo.

## 2. Instalar la app

- **Android (Chrome):** abra la dirección › menú ⋮ › **Instalar app** o **Agregar a pantalla principal**.
- **iPhone / iPad (Safari):** abra la dirección › botón **Compartir** › **Agregar a inicio**.
- **PC (Chrome o Edge):** abra la dirección › ícono de instalar en la barra de direcciones › **Instalar**.

Abra la app una vez con internet; después funciona sin conexión en campo.
No pide permisos de instalación: corre dentro del navegador, aislada del sistema. Solo pide la ubicación si usted toca el botón **GPS**, y puede negarla.

## 3. Activar la IA generativa (opcional y gratuita)

El asistente experto que propone objetivos, estrategias y tácticas funciona siempre, sin internet.
Para tener además propuestas redactadas por IA generativa cuando haya señal:

1. Entre a https://aistudio.google.com/apikey con una cuenta de Google y cree una clave (no pide tarjeta).
2. En la app: **Ajustes › IA generativa** › pegue la clave › **Probar conexión**.

La clave queda guardada solo en ese dispositivo. Por defecto la app **no envía** el nombre de la infraestructura, el código del evento ni nombres de personas.
El nivel gratuito de Google tiene límites de uso que pueden cambiar.

## 4. Actualizar la app

1. Entre a `https://github.com/SU-USUARIO/SU-REPOSITORIO/upload/main` con su sesión iniciada.
2. Arrastre los archivos de la actualización (normalmente `index.html` y `sw.js`) y haga clic en **Commit changes**.
3. Espere 1 o 2 minutos, abra la app con internet, ciérrela y vuelva a abrirla.
4. En **Ajustes**, al final, verifique el número de versión.

El número de versión de `sw.js` lo pone automáticamente el empaquetado (`build.py`); no hay que editarlo a mano.

Si HSES publica una versión nueva de un formato con la misma distribución, cada usuario puede cargarla en **Ajustes › Plantillas oficiales** sin actualizar la app.

## 5. Seguridad de la información

- Los incidentes se guardan en el navegador del dispositivo. Use **Respaldo (.json)** para pasarlos a otro equipo.
- Un repositorio público de GitHub deja descargables los archivos de la app, incluidas las plantillas (su hoja *INFORMACION AC* tiene nombres y correos de quienes elaboraron los formatos). Si eso no es aceptable para su empresa, publique en un sitio con acceso restringido, por ejemplo Cloudflare Pages con Cloudflare Access (tiene plan gratuito para equipos pequeños), o en el servidor interno de la empresa.
- Los datos de los incidentes nunca se suben a GitHub: solo viven en cada dispositivo.

## Formatos por periodo

- **Periodo inicial (0 a 4 h):** SCI 201, 211, 214, 221.
- **Periodo operacional (5 a 12 h):** SCI 201, 202, 206, 207, 211, 214, 221; complementarios 204 y 205.

El SCI 206 (Plan Médico) se exporta como página imprimible porque aún no hay plantilla HSES. Cuando exista, se conecta al Excel oficial igual que los demás.

## Novedades de la versión 1.2.1 (correcciones)

- **Fuga de gas:** al elegir "Fuga de gas o GLP" el producto pasa a Gas natural y el asistente usa siempre la guía GRE 115 (aislamiento inicial de 100 m), aunque no se cambie el producto.
- **"Preparado por" del SCI 204 y SCI 221:** la sugerencia en pantalla, el Excel y la versión imprimible usan la misma regla: lo escrito en el formato, si no el Jefe de Operaciones (204) o de Planificación (221) de la organización, y si no quien diligencia el incidente.
- **Respaldos (.json) revisados:** un archivo dañado o manipulado ya no deja la pantalla en blanco ni puede ejecutar código. Si una pantalla falla, la app muestra un aviso con el botón "Ir al inicio".
- **Croquis sin límite de espacio:** las fotos y dibujos se guardan aparte del resto de datos, así ya no llenan el almacenamiento. Los croquis anteriores se trasladan solos al abrir la app. El respaldo .json sigue incluyendo la imagen.
- **Guardado inmediato** al cambiar de app o cerrar, y aviso claro si el dispositivo se queda sin espacio.
- **Periodo N.º** vuelve a 1 al regresar al periodo inicial.
- **"Traer objetivos del SCI 201"** no repite objetivos que ya están en el SCI 202.
- **Clave de Gemini oculta** en Ajustes, con botón "Mostrar".

## Para quien mantenga el código

Carpetas: `src/` (código), `plantillas/` (formatos HSES .xlsx; el nombre debe contener el código, p. ej. `FR-065`), `web/` (sw.js, manifest, íconos y esta guía).
Ejecute `python3 build.py`: deja la app lista en `dist/web/`. La versión se cambia en una sola línea de `src/app.html` (`BRAND.version`).
