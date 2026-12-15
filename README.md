# Logic Bytes | Newsletter

Bienvenido al repositorio del newsletter "Logic Bytes". Aquí encontrarás todas las ediciones publicadas y las instrucciones para generar nuevas ediciones.

## Ediciones Publicadas
- [News Sep 2026 1](page/2026/sep/News%20Sep%202026%201.html)
- [News Sep 2026 2](page/2026/sep/News%20Sep%202026%202.html)
- [News Oct 2026 1](page/2026/oct/News%20Oct%202026%201.html)
- [News Nov 2026 1](page/2026/nov/News%20Nov%202026%201.html)
- [News Nov 2026 2](page/2026/nov/News%20Nov%202026%202.html)
- [News Nov 2026 3](page/2026/nov/News%20Nov%202026%203.html)
- [News Dec 2026 1](page/2026/dec/News%20Dec%202026%201.html)
- [News Dec 2026 2](page/2026/dec/News%20Dec%202026%202.html)

## Flujo de generación

El proceso está definido en [`weekly-newsletter.md`](.github/workflows/weekly-newsletter.md).

```mermaid
flowchart TD
    A[Inicio semanal o manual] --> B[Leer proceso.md]
    B --> C[Consultar fuentes.md y lineamientos-marketing.md]
    C --> D[Buscar y verificar noticias]
    D --> E{¿Hay noticias elegibles y verificables?}
    E -- No --> F[Terminar con noop y una razón]
    E -- Sí --> G[Extraer título, resumen, enlace e imagen]
    G --> H[Generar HTML desde News Template.html]
    H --> I[Guardar edición en page/YYYY/mmm]
    I --> J[Actualizar README.md]
    J --> K[Crear pull request]
```
