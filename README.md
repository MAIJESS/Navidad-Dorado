#Navidad Dorada — Tema para Kino TV
Tema oscuro navideño para toda la app: fondo pino profundo en degradado, acento dorado, superficies verdes, bordes dorados sutiles, esquinas redondeadas, reproductor con botones circulares más grandes y logo vectorial propio (pino + KINO).

Compatibilidad
apiVersion: 18 → Kino 0.9.81 o superior.
Sin capacidades, sin red: "hosts": [], "categories": ["themes"].
plugin.js vacío (export {};), como permite la documentación de temas.
Los bordes (colors.border, shape.*Border) se ven desde Kino 0.9.82; en versiones anteriores se ignoran.
Archivos
kino-plugin.json — manifiesto con appThemes y "icon": "icon.png" vinculado directamente.
plugin.js — entrada vacía obligatoria.
icon.png — icono cuadrado 512×512 (<128 KB), junto al manifiesto.
README.md — este archivo.
Instalación
Sube estos archivos a la raíz de un repo público de GitHub y en Kino: Plugins ▸ Agregar con tu-usuario/tu-repo. Luego actívalo en Ajustes ▸ Apariencia ▸ Navidad Dorada. Ahí también puedes personalizar el acento (dorado/rojo/verde/blanco), el redondeo de tarjetas, el tamaño del texto y los botones del reproductor.