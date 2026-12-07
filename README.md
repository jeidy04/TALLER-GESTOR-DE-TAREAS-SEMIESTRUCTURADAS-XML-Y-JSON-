# Gestor de tareas: formatos semiestructurados (JSON y XML)

Aplicación web que permite crear y eliminar tareas, conservarlas en el navegador y exportarlas a archivos JSON y XML. Taller de la asignatura Aplicaciones para el Cliente Web (ULEAM).

## Funciones
- Agregar tareas con título y descripción.
- Eliminar tareas.
- Persistencia con `localStorage`: las tareas siguen ahí al recargar la página.
- Exportar a **JSON** (`JSON.stringify` con indentación).
- Exportar a **XML**, construido a mano con nodo raíz `<tareas>` y escape de caracteres reservados.

## Ejemplo de salida

JSON:
```json
[
  {
    "codigo": "1765000000000",
    "titulo": "Estudiar JSON",
    "descripcion": "Repasar serialización",
    "fecha": "7/12/2026"
  }
]
```

XML:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<tareas>
  <tarea codigo="1765000000000">
    <titulo>Estudiar JSON</titulo>
    <descripcion>Repasar serialización</descripcion>
    <fecha>7/12/2026</fecha>
  </tarea>
</tareas>
```

## Archivos

| Archivo | Qué contiene |
| --- | --- |
| `index.html` | Formulario, botones de exportación y lista de tareas |
| `aplicacion.js` | Lógica: estado, localStorage, eventos y exportación |
| `estilos.css` | Estilos de la página |

## Cómo usarlo
Descarga o clona el repositorio y abre `index.html` en el navegador.

## Tecnologías
HTML5 · CSS3 · JavaScript
