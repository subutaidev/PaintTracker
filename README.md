# Paint Tracker

Herramienta gratuita para apuntar las recetas de pintura de tus ejércitos de miniaturas. Funciona en el navegador, se instala en el móvil como una app, va sin conexión y no necesita cuenta: los datos se quedan en tu dispositivo.

*Free tool to record paint recipes for your miniature armies. Spanish and English UI.*

## Qué hace

- Ejércitos → unidades → **fases** → pasos. Las fases van en el orden que quieras, con título libre (Base, Sombras, Luces cartucheras…) y se pueden repetir: p. ej. Base → Sombras → Luces para lo grande y otra vez para los detalles. Los pasos se mueven de una fase a otra.
- Cada fase puede tener su **nº de minis** para pintar en pirámide (las 10, luego 3, luego el sargento); los tiempos lo tienen en cuenta.
- Cada paso puede ser de una **parte** (Piel, Armadura, Tela…) o de toda la miniatura. Sugerencias + partes propias; filtra la receta por parte.
- Cada paso guarda la técnica, las pinturas o mezclas con proporción, una nota y una foto.
- Una unidad nueva puede empezar con el setup de la unidad anterior, o de cualquier otra.
- Modo pintar: un paso cada vez, en grande, con la pantalla siempre encendida. Por fase, por parte o la receta entera. La tanda del cronómetro sale de las minis de la fase.
- Tiempos: cronómetro por paso en el modo pintar (o tiempos a mano), con el nº de minis de la tanda. Calcula el tiempo por miniatura, por unidad y lo que te queda de cada unidad y del ejército.
- **Compartir**: unidad o ejército en un archivo `.json` (con fotos) que otra persona importa, y **tarjeta en imagen** de la unidad para Instagram o WhatsApp. Las recetas llevan el nombre del autor.
- **Biblioteca de recetas**: recetas sueltas tuyas o de otros pintores (Red Grass, Instagram, YouTube…) con autor, enlace, etiquetas y foto. «Usar en unidad» copia sus pasos con el crédito. Se importa y exporta en `.json`.
- Catálogo de unas 9.900 pinturas de 32 marcas. Puedes marcar las que tienes o quieres, añadir pinturas propias y ver equivalencias en otras marcas (ΔE).
- Lista de la compra con las pinturas de tus recetas que te faltan. Se puede compartir.
- Copia de seguridad: exportar e importar un archivo JSON.
- Interfaz en español e inglés.

Al abrir la v1.2 por primera vez, las recetas por «zonas» de versiones anteriores se convierten solas: cada zona pasa a ser una fase con el mismo nombre y orden.

## Apoya el proyecto

Paint Tracker es gratis, sin anuncios y sin rastreo. Si te resulta útil: [♥ Invítame a un café en Ko-fi](https://ko-fi.com/subutaidev). La app solo enlaza a Ko-fi; no carga ningún script externo.

## Publicar en GitHub Pages

1. Crea un repositorio `paint-tracker` y sube todos los archivos de esta carpeta a la raíz.
2. En **Settings → Pages**, elige **Deploy from a branch**, rama `main`, carpeta `/ (root)`.
3. En un minuto estará en `https://<tu-usuario>.github.io/paint-tracker/`.
4. Abre esa dirección en el móvil. En Android: ⋮ → *Instalar app*. En iPhone: *Compartir* → *Añadir a pantalla de inicio*.

Cuando publiques una versión nueva, cambia el valor de `V` en `sw.js` para que los móviles descarguen la actualización.

## Archivos

| Archivo | Contenido |
| --- | --- |
| `index.html` | Toda la app (HTML, CSS y JS, sin dependencias) |
| `paints.json` | Catálogo de pinturas |
| `sw.js` | Service worker para uso sin conexión |
| `manifest.webmanifest`, `icon-*.png` | Instalación como app |

## Créditos

Datos de pinturas de [miniature-paints](https://github.com/Arcturus5404/miniature-paints) de Rick Fleuren, con licencia MIT. Los valores hex son aproximados.
