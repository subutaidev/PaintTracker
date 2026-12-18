# Paint Tracker

Herramienta gratuita para apuntar las recetas de pintura de tus ejércitos de miniaturas. Funciona en el navegador, se instala en el móvil como una app, va sin conexión y no necesita cuenta: los datos se quedan en tu dispositivo.

*Free tool to record paint recipes for your miniature armies. Spanish and English UI.*

## Qué hace

- Ejércitos → unidades → zonas (armadura, piel, peana…) → pasos ordenados.
- Cada paso guarda la técnica, las pinturas o mezclas con proporción, una nota y una foto.
- Una unidad nueva puede empezar con el setup de la unidad anterior, o de cualquier otra.
- Modo pintar: un paso cada vez, en grande, con la pantalla siempre encendida.
- Tiempos: cronómetro por paso en el modo pintar (o tiempos a mano), con el nº de minis de la tanda. Calcula el tiempo por miniatura, por unidad y lo que te queda de cada unidad y del ejército. Las unidades que empiezan con el setup de otra heredan su estimación.
- Catálogo de unas 9.900 pinturas de 32 marcas. Puedes marcar las que tienes o quieres, añadir pinturas propias y ver equivalencias en otras marcas (ΔE).
- Lista de la compra con las pinturas de tus recetas que te faltan. Se puede compartir.
- Copia de seguridad: exportar e importar un archivo JSON.
- Interfaz en español e inglés.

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
