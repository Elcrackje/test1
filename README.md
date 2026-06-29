# Plan de Reingeniería — Proceso de Extracción IBC (PDF → Excel consolidado)

> **Cómo usar este documento:** Es la arquitectura completa + checklist de ejecución para pasarle a Codex. Cada sección que dice `[COMPLETAR]` es donde tú agregas el detalle específico que yo no puedo ver (estructura exacta del PDF, nombres reales de campos, lógica de negocio protegida). El resto ya está razonado para que Codex pueda arrancar a construir sin pedirte más contexto del que ya le vas a dar.

---

## 0. Diagnóstico del proceso actual (por qué reingeniería)

**Problemas identificados en el código actual (`ibc_processor.ipynb`):**

| Problema | Causa raíz | Impacto |
|---|---|---|
| Demora mucho | Extracción palabra-por-palabra con `pdfplumber` + reconstrucción de tablas vía grafo (`networkx`) por cada PDF, sin paralelización ni cache | Con 12k archivos, procesar secuencialmente es inviable en tiempo razonable |
| Datos se mueven / desalinean | La asignación de palabras a columnas usa heurísticas de coordenadas (x0, x1, tolerancias en píxeles) que son frágiles ante variaciones mínimas de layout | Columnas con datos en la celda equivocada, sin que el proceso lo detecte |
| Faltan validaciones | No hay verificación de que lo extraído tenga sentido (tipos de dato, rangos, conteo de columnas esperado vs. real) | Errores como el que ya viste en los logs: `"11 columns passed, passed data had 12 columns"` — el proceso falla silenciosamente o se cae sin aislar la causa |
| Mezcla de tipos de archivo sin loop diferenciado | PDFs nativos, PDFs escaneados y Excels comparten la misma ruta de código con ramas condicionales | Difícil de mantener, difícil de testear cada caso por separado |

**Composición real del universo de archivos (~12,000):**
- ~40% PDF escaneado (requiere OCR)
- ~30% PDF con estructura nativa (texto seleccionable)
- ~30% Excel u otros formatos

**Decisión de secuenciación (la que ya definiste):** no se ataca todo a la vez. El orden es:

1. **Fase 1** — Reingeniería del pipeline ya existente (solo PDF nativo estructurado), con arquitectura nueva, validaciones, y performance.
2. **Fase 1.5** — Agregar campos nuevos al modelo de extracción (sobre la arquitectura ya reingenierizada).
3. **Fase 2** — Validación de estructura + lógica OCR para PDFs escaneados.
4. **Fase 3** — Soporte para Excel y otros formatos de entrada dentro del mismo pipeline unificado.

Este documento desarrolla las 4 fases. Fase 1 está al nivel de detalle más alto porque es donde arrancas ahora; las demás están en nivel de arquitectura para que no tengas que re-diseñar cuando llegues a ellas.

---

## 1. Decisión de arquitectura: dejar de depender de coordenadas (el "cómo" queda abierto a benchmark)

**El problema raíz del código actual no es la librería, es el método.** Todo el proceso depende de coordenadas de píxeles (x0, x1, y0, y1) para decidir "esta palabra pertenece a esta columna". Eso funciona solo si el layout visual del PDF no cambia ni un poco. Cualquier variación mínima (versión del software que generó el PDF, fuente, ancho de columna) rompe la heurística — es exactamente el bug que ya viste: `"11 columns passed, passed data had 12 columns"`.

**Lo que sí está decidido:** dejar de resolver filas/columnas a mano con coordenadas, y delegar esa resolución a una librería que entienda la tabla como tabla.

**Lo que NO está decidido todavía, y se resuelve con benchmark (sección 1.1):** si esa tabla ya resuelta se consume como **texto/Markdown** o como **objeto tabla nativo** (lista de filas/columnas, sin pasar por texto). Son dos rutas válidas con tradeoffs distintos — no hay que asumir una sin medir, sobre todo porque en bancos es común que ciertas librerías o sus dependencias estén bloqueadas por políticas de seguridad de TI, y eso puede decidir la ruta por motivos que no son de calidad de extracción sino de qué se puede instalar.

### 1.1 Fase de benchmark — Ruta A (PDF → Markdown) vs Ruta B (PDF → tabla nativa)

Esta es la primera fase real de trabajo, antes de construir nada del pipeline de producción.

**Qué se prueba en paralelo:**

| | Ruta A — PDF → Markdown | Ruta B — PDF → tabla nativa |
|---|---|---|
| **Qué es** | El motor convierte la página a texto, las tablas salen como `\| col \| col \|` | El motor devuelve directamente filas/columnas como objeto (lista de listas, o DataFrame), sin pasar por texto |
| **Librerías candidatas** | `pymupdf4llm` (método `to_markdown()`), `docling` (export a Markdown), `marker` | `pymupdf` (`fitz`) con `page.find_tables()`, `pdfplumber.extract_tables()`, `docling` (export a tabla/JSON en vez de Markdown) |
| **Ventaja principal** | Legible a ojo para debug; sirve como fallback si más adelante se quiere usar un LLM para rescatar casos difíciles | Un paso menos de conversión (no genera texto para después volver a parsearlo); más directo y típicamente más rápido |
| **Riesgo principal** | Parsear Markdown de vuelta a datos tipados es trabajo extra que puede introducir su propio tipo de error | Si la tabla tiene estructura rara (multi-nivel, como `INF`), el objeto nativo puede no resolverla bien y termina necesitando casi el mismo post-proceso que coordenadas |

**Checklist de la fase de benchmark:**
- [ ] Verificar primero si `pymupdf4llm`, `pymupdf`, `docling` se pueden instalar en el entorno del banco (mismo `pip install`, sin bloqueo de proxy/firewall corporativo). Si alguna está bloqueada, se descarta sin gastar más tiempo en probarla.
- [ ] Con lo que sí se puede instalar, correr Ruta A y Ruta B sobre el mismo set de ~20-30 PDFs representativos (cubriendo las 4 tablas: EST, INF, PCL, PPP, y casos ya conocidos como problemáticos, ej. el de "11 vs 12 columnas")
- [ ] Medir por cada ruta: tiempo por archivo, si las 4 tablas salen con el número de columnas correcto sin post-proceso, y específicamente cómo se comporta cada ruta con encabezados multi-línea (el caso INF)
- [ ] Definir criterio de decisión simple: la ruta que necesite **menos post-proceso manual** para llegar a datos limpios gana, a igualdad de disponibilidad en el entorno. Si hay empate, gana la más rápida.
- [ ] Documentar la decisión y descartar la ruta no elegida (no hay que mantener las dos en producción)

**Qué hacer según el resultado:**

- **Si gana Ruta A (Markdown):** la Etapa A de Fase 1 (sección 2.2) produce un `.md` por archivo, y la Etapa C (sección 2.4) incluye un parser de Markdown → registros tipados (reglas de texto/regex ancladas a nombres de columna conocidos). El `.md` se conserva siempre en disco como artefacto de debug, además de ser el insumo del parser.
- **Si gana Ruta B (tabla nativa):** la Etapa A produce directamente un objeto tabla (DataFrame o lista de listas) serializado a `.json`, sin paso por texto. La Etapa C se simplifica bastante: ya no hay que parsear texto, solo normalizar nombres de columna y tipos. En este caso, conviene generar un `.md` o `.txt` **solo como log de debug opcional** (no como insumo real del pipeline) para poder inspeccionar a ojo cuando algo falle, pero el código no depende de él.

### 1.2 Comparación de librerías (insumo para decidir qué probar en el benchmark)

| Librería | Pros | Contras | Ruta a la que aplica |
|---|---|---|---|
| **pymupdf4llm** (`fitz`/PyMuPDF) | Muy rápido, activamente mantenida, soporta extracción de tablas nativa con `page.find_tables()` | Tablas complejas (multi-nivel, como `INF`) pueden requerir post-procesamiento en cualquiera de las dos rutas | A (con `to_markdown()`) y B (con `find_tables()`) — **la misma librería sirve para probar ambas rutas**, lo cual la hace el punto de partida más eficiente del benchmark |
| **pdfplumber** (la actual) | Ya la conoces, control fino sobre `extract_tables()` | Más lento, tu código actual ya muestra sus límites con layouts complejos | B (tabla nativa) — mantener como referencia de comparación, ya que es el baseline actual |
| **docling** (IBM) | Detecta tablas con modelos de layout, no solo heurística geométrica; exporta a Markdown o a JSON estructurado | Más pesado, más lento por archivo, dependencias grandes (torch) — más probabilidad de estar bloqueada en un entorno corporativo restringido | A o B — candidato de respaldo si pymupdf4llm no resuelve bien las tablas multi-nivel en ninguna ruta |
| **marker** | Buena calidad PDF→Markdown | Pensado para documentos largos tipo papers/libros, overhead innecesario para informes cortos | A — probablemente no aplica a tu caso, incluirlo en el benchmark solo si pymupdf4llm falla y hay tiempo para explorar más opciones |

**Punto de partida recomendado para el benchmark:** arrancar con `pymupdf4llm` para ambas rutas (A y B), porque es la única librería de la lista que te permite probar las dos sin sumar una dependencia nueva. Si está bloqueada en el entorno del banco, ese mismo hallazgo ya te dice que hay que evaluar disponibilidad antes de invertir tiempo en comparar calidad de extracción.

---

## 2. Arquitectura propuesta — Fase 1 (reingeniería del proceso actual)

### 2.1 Principio de diseño: pipeline en etapas con artefactos intermedios persistidos

A diferencia del notebook actual (que hace todo en memoria y solo persiste el resultado final), cada etapa debe **guardar su salida en disco** antes de pasar a la siguiente. Esto da:
- Capacidad de reproceso parcial (si falla la etapa 3, no repites la 1 y 2)
- Debug fácil (inspeccionas el artefacto intermedio)
- Paralelización más simple (cada etapa puede correr en batch sobre todos los archivos antes de avanzar a la siguiente)

```
PDF original
   │
   ▼
[Etapa A: Conversión a estructura resuelta — Markdown o tabla nativa, según benchmark]  →  guarda .md o .json por archivo
   │
   ▼
[Etapa B: Validación de estructura esperada]  →  guarda reporte de validación (OK / FALLO + motivo)
   │
   ▼
[Etapa C: Parseo de Markdown → registros tipados]  →  guarda .json normalizado por archivo
   │
   ▼
[Etapa D: Validación de datos extraídos]  →  guarda reporte de calidad de datos
   │
   ▼
[Etapa E: Export a Excel individual]  →  uno por RUC/fecha (igual que ahora)
   │
   ▼
[Etapa F: Consolidación a D_IBC.xlsx]  →  igual que el Paso 5 actual, pero con validación de esquema antes de concatenar
```

### 2.3 Etapa A — Conversión PDF → estructura resuelta (formato según resultado del benchmark)

**Qué hace:** toma el PDF nativo y produce, para cada una de las 4 secciones de interés (EST, INF, PCL, PPP), la tabla ya resuelta en filas/columnas — usando los mismos marcadores de inicio/fin que el código actual (`tx_ini`/`tx_fin`) para ubicar el rango de páginas/texto, pero ahora para extraer la tabla con la librería ganadora del benchmark, no para anclar coordenadas manualmente.

**Si ganó Ruta A (Markdown) en el benchmark:**

**Output:** `{ruc}_{fecha}.md` con estructura:
```json
{
  "ruc": "20492197336",
  "fecha": "2026-01-09",
  "archivo_origen": "069Uh...pdf",
  "secciones": {
    "EST": "<tabla en formato markdown>",
    "INF": "<tabla en formato markdown>",
    "PCL": "<tabla en formato markdown>",
    "PPP": "<tabla en formato markdown>"
  },
  "metadata_extraccion": { "motor": "pymupdf4llm", "tiempo_seg": 1.2, "paginas_procesadas": [3, 4] }
}
```
El `.md` es a la vez insumo del parser de Etapa C y artefacto de debug — se conserva siempre.

**Si ganó Ruta B (tabla nativa) en el benchmark:**

**Output:** `{ruc}_{fecha}.json` con estructura:
```json
{
  "ruc": "20492197336",
  "fecha": "2026-01-09",
  "archivo_origen": "069Uh...pdf",
  "secciones": {
    "EST": [["col1", "col2", "..."], ["valor1", "valor2", "..."]],
    "INF": [...],
    "PCL": [...],
    "PPP": [...]
  },
  "metadata_extraccion": { "motor": "pymupdf4llm.find_tables", "tiempo_seg": 0.6, "paginas_procesadas": [3, 4] }
}
```
Acá el `.md`/`.txt` equivalente se genera solo como log de debug opcional (un volcado legible a ojo de la misma tabla), pero el código de Etapa C no depende de él — consume directamente el `.json` con la tabla ya resuelta.

**[COMPLETAR — pega aquí cómo se ve cada sección en el PDF y cómo la quieres en el formato intermedio, sea Markdown o tabla nativa]**
> Ejemplo de cómo llenar esto (formato sugerido, reemplaza con tu caso real):
> - "En el PDF, la tabla EST sale así: `[pega screenshot o texto crudo de ejemplo]`"
> - "Yo la quiero convertida así: `[pega cómo te gustaría que se vea la tabla ya limpia, en Markdown o como filas/columnas]`"
> - Repetir para INF, PCL, PPP — especialmente para INF dado que tiene encabezados de 2 líneas (ej. "Área total" / "m2")

### 2.4 Etapa B — Validación de estructura esperada (clave para tu queja de "demora y se mueve sin que nadie note")

Esta etapa es la respuesta directa a tu problema #2 ("le faltan validaciones para ver que lo que se extrae concuerda"). Antes de gastar tiempo parseando registro por registro, se valida que el documento tenga la "forma" esperada:

**Checks de Etapa B (por archivo):**
1. ¿Se encontraron las 4 secciones (EST, INF, PCL, PPP)? Si falta una, ¿es válido que falte (ej. PPP puede venir vacío legítimamente) o es señal de fallo de extracción?
2. ¿El número de columnas detectado en cada tabla coincide con el número de columnas esperado para ese tipo de tabla? (Esto directamente previene el error que ya tuviste: `"11 columns passed, passed data had 12 columns"`)
3. ¿La columna clave (`col_key`: "Apellidos y Nombres...", "Dirección", "Nombre") aparece donde se espera?
4. **[COMPLETAR — agrega aquí cualquier otro check de estructura que conozcas]**: por ejemplo, ¿hay un total de filas mínimo/máximo esperado? ¿Hay un patrón de RUC/fecha que deba aparecer siempre en cierta posición del documento?

**Output de Etapa B:** un reporte consolidado (CSV o Excel) con una fila por archivo:

| archivo | ruc | fecha | EST_ok | INF_ok | PCL_ok | PPP_ok | motivo_fallo |
|---|---|---|---|---|---|---|---|
| ... | ... | ... | True | True | False | True | "INF: esperaba 9 columnas, encontró 7" |

Esto te da, de un vistazo, qué porcentaje del universo de PDFs nativos tiene estructura "limpia" vs cuáles necesitan atención manual o ajuste de reglas — sin haber gastado tiempo de cómputo en parsear el detalle de cada celda todavía.

**Regla de avance:** solo los archivos que pasan Etapa B avanzan a Etapa C. Los que fallan quedan en una cola de "revisión" separada (no se descartan, se aíslan).

### 2.5 Etapa C — De estructura resuelta a registros tipados

Aquí se reemplaza la lógica de `conectar_palabras_h` + `construir_dataframes_finales` (la parte más frágil y lenta del código actual). Lo que hace esta etapa depende de qué ruta ganó el benchmark de la sección 1.1:

**Si ganó Ruta A (Markdown):** se necesita un parser de texto/Markdown → diccionario por fila. Si el Markdown sale limpio (`| col | col |`), el parseo es casi directo: cada fila Markdown se mapea a las claves = nombres de columna esperados (ya conocidos de antemano, no inferidos por coordenadas). Si el motor devuelve texto plano en vez de tabla Markdown perfecta, se necesita un parser basado en **patrones de texto conocidos** — expresiones regulares ancladas a los nombres de columna esperados, o separadores consistentes que ya conoces del formato.

**Si ganó Ruta B (tabla nativa):** este paso se reduce a normalización, no a parseo de texto. La tabla ya llega como filas/columnas resueltas por la librería; el trabajo de Etapa C es solo: (1) mapear los encabezados que detectó la librería a los nombres de columna canónicos que usa el resto del pipeline (puede haber pequeñas diferencias de texto, espacios, mayúsculas), y (2) aplicar las reglas de limpieza de valores (ver abajo). No hay regex de extracción de texto libre porque la tabla ya viene segmentada.

**[COMPLETAR — esto es lo más importante para que Codex pueda construir el parser real, sea cual sea la ruta ganadora]**
> Para cada una de las 4 tablas (EST, INF, PCL, PPP), pega:
> 1. Un ejemplo real (o sintético con datos ficticios que preserven la estructura) de cómo sale del resultado de Etapa A (Markdown o tabla nativa, según lo que ganó el benchmark)
> 2. Cómo debe quedar el registro final (qué campos, qué tipos: texto/número/fecha/moneda)
> 3. Reglas de limpieza específicas que ya conoces (ej. el código actual ya limpia `\d+\.` de la columna clave para sacar numeración de lista — ¿hay reglas similares para otras columnas?)

### 2.6 Etapa D — Validación de datos extraídos (segunda capa de validación, ahora a nivel de dato no de estructura)

Mientras Etapa B valida "¿la tabla tiene la forma correcta?", Etapa D valida "¿el contenido de cada celda tiene sentido?". Ejemplos de checks que aplican casi siempre a este tipo de informes:

1. Columnas de monto (ej. "Ventas Cierre... Miles USD") deben ser numéricas o vacías — si llegó texto no numérico, marcar para revisión.
2. Columnas de porcentaje (ej. "Accionistas - %") deben estar en rango 0-100.
3. Columnas de fecha/año (ej. "Cliente desde (año)") deben tener formato de año válido.
4. La suma de "Accionistas - %" por RUC, ¿debería acercarse a 100%? (Si tu negocio lo permite como regla, es una validación de consistencia cruzada muy útil.)
5. **[COMPLETAR — reglas de negocio específicas de validación que tú conoces y no son obvias desde afuera]**

**Output de Etapa D:** igual que Etapa B, un reporte por archivo + por tabla con columnas problemáticas señaladas, para que la revisión manual (si hace falta) sea dirigida y no "revisar todo a ciegas".

### 2.7 Etapas E y F — Export y consolidación

Estas dos etapas pueden mantener la lógica general del código actual (`exportar_tablas_consolidadas` y el Paso 5 de consolidado `D_IBC.xlsx`), pero con dos mejoras:

1. **Concatenación con validación de esquema:** antes de hacer `pd.concat` de todos los Excel individuales, validar que todos tengan las mismas columnas esperadas (el código actual ya tropieza con esto — ver el bug donde hay hojas con 11 vs 12 columnas). Si un archivo individual tiene esquema distinto, se aísla en vez de romper el consolidado completo.
2. **Append incremental real:** en lugar de borrar y reconstruir `D_IBC.xlsx` desde cero cada vez (como hace ahora, leyendo todos los 350+ archivos individuales cada corrida), considerar mantener una base de datos intermedia (SQLite o Parquet) que se actualiza por RUC/fecha, y `D_IBC.xlsx` se regenera como una vista de esa base. Esto es opcional para Fase 1 pero resuelve directamente tu queja de "demora mucho" si el consolidado sigue creciendo.

### 2.8 Paralelización y performance

Independientemente del motor de extracción elegido, las Etapas A, B, C, D son **embarazosamente paralelas** (cada PDF se procesa independiente del resto). Recomendación concreta:
- Usar `concurrent.futures.ProcessPoolExecutor` (no threads, porque el trabajo es CPU-bound: parsing de PDF) para procesar lotes de archivos en paralelo, con un número de workers = núcleos disponibles - 1.
- Medir tiempo por archivo en el benchmark inicial (sección 1) y proyectar tiempo total para 12k archivos con y sin paralelización, para tener una expectativa realista antes de programar.

---

## 3. Fase 1.5 — Agregar campos nuevos

Como no puedes compartir el detalle de qué campos son (datos protegidos), esta sección queda como plantilla para que la llenes tú mismo, pero ya con la arquitectura de Fase 1 lista para recibirlos sin reescribir nada:

**Por qué este orden funciona:** si Fase 1 ya separó el proceso en Etapas A→F con artefactos intermedios persistidos, agregar un campo nuevo en Fase 1.5 implica:
1. Agregar el campo a la configuración de la tabla correspondiente (la lista `tablas` del código actual, o su equivalente reingenierizado) — **no** tocar la lógica de extracción en sí.
2. Si el campo nuevo viene de una sección del PDF que ya se extrae, solo se ajusta la lógica de normalización/parseo de Etapa C (sección 2.5).
3. Si el campo nuevo viene de una sección del PDF que **no** se extrae todavía, se agrega esa sección a la configuración de Etapa A (nuevo `tx_ini`/`tx_fin`) y de ahí en adelante fluye igual.
4. Las Etapas D (validación de datos) deben actualizarse con las reglas de validación específicas del campo nuevo.

**[COMPLETAR — plantilla para cada campo nuevo que agregues]**

Para cada campo nuevo, documenta (puedes hacerlo en una tabla así, una fila por campo):

| Campo nuevo | Tabla a la que pertenece (EST/INF/PCL/PPP/nueva) | Cómo se ve en el PDF (ejemplo) | Tipo de dato | Regla de validación |
|---|---|---|---|---|
| `[nombre del campo]` | `[EST/INF/PCL/PPP o nueva sección]` | `[pega ejemplo textual]` | `[texto/número/fecha/%]` | `[ej: debe ser positivo, debe matchear regex X]` |

---

## 4. Fase 2 — Validación de estructura + OCR para PDFs escaneados (~40% del universo)

**Por qué va después de Fase 1 y 1.5, y no antes:** tiene sentido tu secuenciación. Primero necesitas el pipeline limpio y con campos completos sobre el caso "fácil" (PDF nativo), porque:
- El parser de Etapa C/D de Fase 1 ya define el "contrato" de cómo debe verse un registro válido. OCR es una fuente de extracción *más ruidosa* del mismo contrato, no un proceso aparte.
- Probar OCR antes de tener el pipeline de validación maduro significa no poder distinguir si un error viene del OCR o de la lógica de parseo.

### 4.1 Arquitectura para Fase 2

```
PDF escaneado
   │
   ▼
[Etapa A-OCR: Pre-validación de que el PDF tiene la estructura/layout esperado]
   │   (usar el mismo PDF nativo de referencia como "plantilla" — comparar posiciones
   │    de texto ancla conocido, ej. "REF.: ANEXO1 - CIRCULAR SBS...", que el código
   │    actual ya usa como validador de formato)
   │
   ▼  (si pasa la validación de estructura)
[Etapa B-OCR: OCR sobre las páginas/zonas relevantes]
   │   Opciones a evaluar: Tesseract (gratis, local, ya integrable en Python),
   │   o servicios de OCR con mejor manejo de tablas si Tesseract no es suficiente
   │   para layouts de tabla complejos
   │
   ▼
[Etapa C-OCR: mismo parser de Etapa C de Fase 1, reutilizado]
   │   (si el contrato de datos es el mismo, el parser no debería cambiar,
   │    solo la fuente del texto)
   ▼
[Etapas D, E, F: idénticas a Fase 1]
```

**Punto clave de tu plan (que ya identificaste correctamente):** "primero validar que la estructura sea la deseada para seguir jalando más datos de OCR y sea un proceso óptimo". Esto se traduce en la Etapa A-OCR de arriba: **no correr OCR a ciegas sobre los 4,800 archivos escaneados** (40% de 12k). Primero correr una validación rápida y barata (ej. detectar si el texto ancla `tx_ini`/`tx_fin` aparece reconocible, o si la imagen tiene la resolución/orientación esperada) y solo mandar a OCR completo los que pasan ese filtro. Los que no pasan van a cola de revisión manual, igual que en Fase 1.

**[COMPLETAR cuando llegues a esta fase]:**
- Motor de OCR elegido y por qué (después de benchmark)
- Ejemplos de cómo se ve un PDF escaneado típico vs. el resultado esperado de OCR
- Umbral de confianza de OCR aceptable antes de marcar un campo como "necesita revisión humana"

---

## 5. Fase 3 — Soporte para Excel y otros formatos de entrada (~30% del universo)

**Arquitectura:** el código actual ya tiene una función `convert_excel_to_pdf` que convierte Excel a PDF vía COM (Windows + Excel instalado) para reusar el mismo pipeline de extracción de PDF. Esto es frágil (depende de tener Excel instalado y de `win32com`, no es portable, es lento por archivo).

**Recomendación para Fase 3:** en lugar de convertir Excel → PDF → (pipeline de PDF), tratar Excel como una fuente de datos estructurada nativa:
```
Excel
   │
   ▼
[Etapa A-XLSX: lectura directa con pandas/openpyxl, mapeo de hojas/rangos
              a la misma estructura de "secciones" que produce Etapa A de Fase 1]
   │
   ▼
[Etapas B, C, D, E, F: idénticas — reciben el mismo formato de salida intermedio,
 sin importar si vino de PDF nativo, OCR, o Excel]
```

Esto es el motivo por el que vale la pena que el **formato intermedio de Etapa A** (el `.md`/`.json` con las 4 secciones) sea agnóstico de la fuente — así Fases 1, 2 y 3 convergen todas en el mismo pipeline de validación y consolidación (Etapas B en adelante), y solo varía cómo se llega a ese formato intermedio.

**[COMPLETAR cuando llegues a esta fase]:**
- Qué otros formatos de archivo aparte de Excel componen ese ~30% restante (¿Word? ¿imágenes sueltas? ¿CSV?)
- Si los Excel ya vienen con estructura de tabla clara (columnas con headers) o también requieren parseo posicional

---

## 6. Checklist de ejecución (para ir marcando con Codex)

### Fase 0 — Benchmark (antes de construir nada de producción)
- [ ] Verificar qué librerías candidatas se pueden instalar en el entorno del banco (`pymupdf4llm`, `pymupdf`, `docling` — descartar de entrada lo que esté bloqueado por firewall/proxy corporativo)
- [ ] Correr Ruta A (PDF → Markdown) y Ruta B (PDF → tabla nativa) sobre el mismo set de 20-30 PDFs representativos de las 4 tablas, incluyendo casos ya conocidos como problemáticos
- [ ] Medir tiempo por archivo y calidad de tabla resultante (columnas correctas sin post-proceso) en ambas rutas, con foco en el caso INF (encabezados multi-línea)
- [ ] Decidir ruta ganadora (A o B) según criterio de menor post-proceso manual, con tiempo como criterio de desempate
- [ ] Documentar la decisión y descartar la ruta no elegida

### Fase 1 — Reingeniería del proceso existente
- [ ] Definir y documentar el formato intermedio de Etapa A según la ruta ganadora (`.md` si ganó A, `.json` con tabla nativa si ganó B) — completar sección 2.3
- [ ] Implementar Etapa A: conversión PDF nativo → formato intermedio
- [ ] Definir checks de Etapa B (estructura esperada) — completar sección 2.4
- [ ] Implementar Etapa B + reporte de validación de estructura
- [ ] Definir lógica de Etapa C por tabla (EST/INF/PCL/PPP) — completar sección 2.5
- [ ] Implementar Etapa C: parseo o normalización a registros tipados, según ruta ganadora
- [ ] Definir checks de Etapa D (calidad de dato) — completar sección 2.6
- [ ] Implementar Etapa D + reporte de calidad de datos
- [ ] Reescribir Etapa E (export individual) con validación de esquema
- [ ] Reescribir Etapa F (consolidado D_IBC) con validación de esquema antes de concat
- [ ] Implementar paralelización (ProcessPoolExecutor) sobre Etapas A-D
- [ ] Correr pipeline completo sobre el subconjunto de PDFs nativos (~30% del universo, ~3,600 archivos) y comparar resultado vs. el output del código actual para detectar regresiones
- [ ] Medir tiempo total y comparar contra baseline del proceso actual

### Fase 1.5 — Campos nuevos
- [ ] Completar tabla de campos nuevos (sección 3)
- [ ] Para cada campo: actualizar configuración de Etapa A (si requiere nueva sección del PDF)
- [ ] Para cada campo: actualizar parser de Etapa C
- [ ] Para cada campo: actualizar validaciones de Etapa D
- [ ] Re-correr sobre el mismo subconjunto de prueba de Fase 1 y validar que los campos nuevos salen correctos

### Fase 2 — OCR para PDFs escaneados
- [ ] Completar sección 4 con ejemplos reales de PDF escaneado
- [ ] Implementar Etapa A-OCR (pre-validación de estructura antes de gastar OCR)
- [ ] Benchmark de motor de OCR (Tesseract vs. alternativas) sobre muestra representativa
- [ ] Implementar Etapa B-OCR (extracción OCR)
- [ ] Conectar salida de OCR al mismo parser de Etapa C de Fase 1
- [ ] Definir umbral de confianza para marcar campos como "revisión manual"
- [ ] Correr sobre subconjunto de prueba (~40% del universo, ~4,800 archivos)

### Fase 3 — Excel y otros formatos
- [ ] Completar sección 5 con el detalle de formatos restantes
- [ ] Implementar Etapa A-XLSX (lectura directa, sin conversión a PDF)
- [ ] Validar que la salida de Etapa A-XLSX es compatible con Etapas B-F existentes
- [ ] Correr sobre el ~30% restante del universo

---

## 7. Notas finales sobre cómo trabajar esto con Codex

- Pásale este documento completo de una, no por fases — así Codex entiende el destino final (Fases 2 y 3) aunque construya solo Fase 1 primero, y evita decisiones de diseño en Fase 1 que después haya que deshacer.
- No saltes la Fase 0 (benchmark) aunque tengas ganas de empezar a programar ya — es la que decide si Etapa A y C se escriben para Markdown o para tabla nativa, y reescribir eso a medio camino cuesta más que las 2-3 horas que toma el benchmark.
- Cuando completes los `[COMPLETAR]`, sobre todo la sección 2.3 y 2.5 (ejemplos reales de cómo sale del PDF → cómo lo quieres en el formato intermedio), eso es lo que más acelera a Codex — es la diferencia entre que adivine el formato y que lo replique exacto.
- Pídele a Codex que la Etapa A guarde **siempre** el artefacto intermedio en disco (aunque sea para debug), incluso una vez que el pipeline esté maduro — es lo que te va a salvar tiempo de debug cuando aparezca un PDF con formato ligeramente distinto dentro de los 12k.
- Considera pedirle a Codex que el reporte de validación (Etapas B y D) se genere como un Excel con formato condicional (rojo/verde) — dado que ya trabajas mucho en Excel, te va a ser más rápido de revisar que un CSV plano.
