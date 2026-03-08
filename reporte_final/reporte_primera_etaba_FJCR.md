# Reporte Técnico de Primera Etapa  
## Proyecto D.72044 — Generación de Energía Eólica en Plataformas Marinas en Desuso

| Concepto              | Dato                                                       |
|-----------------------|------------------------------------------------------------|
| Proyecto              | D.72044 — Generación de Energía Eólica en Plataformas Marinas en Desuso |
| Periodo del reporte   | 15 de septiembre de 2025 – 28 de febrero de 2026           |
| Autor                 | Francisco Javier Cisneros Ruiz — Matrícula 92735           |
| Jefa de proyecto      | Dra. Claudia Rendón Conde                                  |
| Supervisor técnico    | Dr. Izael Nava Viveros                                     |
| Institución           | Instituto Mexicano del Petróleo                            |
| Software estructural  | Bentley SACS 2025                                          |
| Unidades              | m – kN – MPa                                               |

## 1. Introducción

El presente documento constituye el reporte técnico de la primera etapa del proyecto D.72044, enfocado en el estudio estructural de plataformas marinas en desuso con miras a su aprovechamiento para la generación de energía eólica. Durante esta etapa se llevaron a cabo actividades de capacitación en el software estructural especializado Bentley SACS 2025, el modelado inicial de una plataforma de celosía de cuatro piernas, y la gestión alternativa de datos técnicos derivada de las limitaciones operativas encontradas durante el desarrollo del trabajo.

El reporte integra las actividades originalmente planeadas, describe con detalle el proceso de modelado estructural realizado, documenta las restricciones técnicas asociadas a la licencia del software y presenta las acciones sustitutivas implementadas para mantener la continuidad del proyecto y avanzar en los objetivos de investigación.

## 2. Objetivo del Trabajo

El objetivo principal de la primera etapa consistió en capacitar al estudiante en el uso del software estructural Bentley SACS 2025 y construir el modelo base de una plataforma marina de celosía de cuatro piernas. El modelo debía servir como punto de partida para la ejecución de análisis estructurales avanzados (modal, de resistencia última y de fatiga) previstos en las etapas subsecuentes del proyecto.

Como objetivo secundario, se buscaba contrastar el modelo desarrollado en SACS con el modelo previamente generado en el software ETABS, a fin de validar la coherencia geométrica y la configuración estructural entre ambas plataformas de simulación.

## 3. Actividades Inicialmente Planteadas

El plan de trabajo establecido para el proyecto contemplaba tres actividades principales distribuidas a lo largo del periodo de ejecución. La Tabla 1 resume el alcance, las fechas y los entregables asociados a cada actividad.

**Tabla 1. Actividades planeadas, periodos de ejecución y entregables.**

| Actividad | Descripción | Fecha de inicio | Duración | Entregable |
|-----------|-------------|-----------------|----------|------------|
| Actividad 1 | Capacitación en software estructural. Modelado estructural del caso de estudio en SACS. Ajustes, validación y revisión del modelo inicial con base en buenas prácticas y normatividad aplicable. | 15 de septiembre de 2025 | 1.5 meses | Reporte técnico |
| Actividad 2 | Ejecución de análisis modal, análisis de resistencia última y análisis de fatiga. Comparación numérica de resultados entre SACS y el software previamente utilizado. Discusión de ventajas, limitaciones y diferencias. | 31 de octubre de 2025 | 1 mes | Reporte técnico |
| Actividad 3 | Selección y documentación del caso de estudio de una plataforma marina real en desuso. Modelado estructural en SACS. | 1 de diciembre de 2025 | 1.5 meses | Reporte técnico |

## 4. Desarrollo del Modelado Estructural

### 4.1 Descripción General del Modelo

El modelo base —denominado V1— representa una plataforma de celosía cuadrada con cuatro piernas y siete bahías en altura. La subestructura comprende cinco bahías (B1 a B5) con inclinación hacia el exterior, mientras que la superestructura incluye dos bahías verticales (B6 y B7) con claro constante. Las cinco bahías inferiores cuentan con arriostramiento tipo X en las cuatro caras laterales; la superestructura incorpora vigas perimetrales en los dos niveles superiores. Se dispusieron pilotes a través de la pierna, uno por pierna, sin anillos intermedios.

El sistema de referencia global tiene su origen en el lecho marino, con el eje X apuntando al Este, el eje Y al Norte y el eje Z positivo hacia arriba.

Como se observa en la Figura 1, la vista general alámbrica del modelo permite apreciar la configuración completa de la estructura, incluyendo las siete bahías en altura, la inclinación de las piernas en la subestructura y la verticalidad de la superestructura.

![Figura 1. Vista general alámbrica de la plataforma.](reporte_1_modelado/figs/001_vista general alambrica de la plataforma.png){.figure}

### 4.2 Geometría Global

La estructura presenta una altura total distribuida en siete bahías. El claro en planta decrece conforme se asciende en la subestructura, como resultado de la inclinación de las piernas, hasta alcanzar el nivel de transición donde la estructura se vuelve vertical. La Tabla 2 presenta los valores de claro en función de la elevación para cada nivel.

**Tabla 2. Niveles y claro en planta por elevación.**

| Elevación (m) | 0      | 20     | 40     | 60     | 80     | 100    | 109    | 118    |
|---------------|--------|--------|--------|--------|--------|--------|--------|--------|
| Claro (m)     | 41.667 | 36.667 | 31.667 | 26.667 | 21.667 | 16.667 | 16.667 | 16.667 |

La segmentación vertical de la plataforma se organiza conforme al sistema de bahías definido en la Tabla 3, el cual distingue los tramos correspondientes a la subestructura y a la superestructura.

**Tabla 3. Numeración y rangos de elevación de las bahías.**

| Etiqueta | Tipo de estructura |
|----------|--------------------|
| B1       | Subestructura      |
| B2       | Subestructura      |
| B3       | Subestructura      |
| B4       | Subestructura      |
| B5       | Subestructura      |
| B6       | Superestructura    |
| B7       | Superestructura    |

Tal como se muestra en la Figura 2, la coincidencia nodal, el patrón de diagonales y la configuración en la base de la estructura corresponden al nivel del lecho marino.

![Figura 2. Conectividad y triangulación en el lecho marino.](reporte_1_modelado/figs/002_ conectividad y triangulacion en el lecho marino.png){.figure}

### 4.3 Generación de Nodos, Elementos y Soportes

El modelo se construyó por bahía y por cara, garantizando coincidencia nodal y evitando excentricidades. Las piernas son continuas y mantienen la inclinación en las bahías de la subestructura (B1–B5); en los niveles superiores (B6–B7) se vuelven verticales. Los arriostramientos en X se modelaron en las cuatro caras de B1–B5. Las vigas de B6–B7 son perimetrales. Los extremos de arriostres y vigas no presentan liberaciones, por lo que transmiten momento.

La cimentación se resolvió mediante pilotes a través de la pierna: uno por pierna, con conexión rígida en el cabezal pierna-pilote para esta versión del modelo.

Para asegurar la integridad de la malla estructural, se realizó una revisión de las uniones nodales en modo alámbrico, verificando la ausencia de excentricidades no deseadas. La Figura 3 ilustra el resultado de esta verificación.

![Figura 3. Verificación de la conectividad nodal en la base.](reporte_1_modelado/figs/003_verificacion de la conectividad nodal en la base.png){.figure}

Complementariamente, la coherencia geométrica de los encuentros entre piernas y arriostres fue revisada mediante una visualización en modo sólido. En la Figura 4 se presenta el detalle de estos encuentros estructurales.

![Figura 4. Detalle en vista sólida de encuentro pierna-arriostres.](reporte_1_modelado/figs/004_detalle en vista solida de encuentro pierna-arriostres.png){.figure}

### 4.4 Asignación de Materiales y Secciones

Todos los elementos estructurales del modelo emplean acero A992 Fy50 como material único, incluyendo piernas, arriostres, vigas perimetrales y pilotes. Las propiedades mecánicas de este material se presentan en la Tabla 4.

**Tabla 4. Propiedades del material A992 Fy50.**

| Propiedad                  | Símbolo  | Valor          |
|----------------------------|----------|----------------|
| Módulo elástico            | E        | 200 000 MPa    |
| Módulo cortante            | G        | 76 923 MPa     |
| Coeficiente de Poisson     | ν        | 0.30           |
| Límite de fluencia         | Fy       | 345 MPa        |
| Densidad                   | ρ        | 7 850 kg/m³    |

Las secciones tubulares se definieron mediante el diámetro exterior y el espesor de pared. La Tabla 5 resume las secciones definidas y su asignación por componente estructural.

**Tabla 5. Secciones tubulares definidas (tipo circular).**

| Etiqueta | Diámetro ext. (m) | Espesor (mm) | Uso principal                          |
|----------|-------------------|--------------|----------------------------------------|
| SECC04   | 2.1844            | 38.1         | Piernas y arriostres en B1–B2          |
| SECC03   | 1.9812            | 38.1         | Pilotes (uno por pierna)               |
| SECC01   | 1.6000            | 25.4         | Piernas B3–B7; arriostres B3–B5; vigas |

Las vigas de cubierta en los niveles B6 y B7 se modelaron con perfil laminado W21×62 de material ASTM A992 (Tabla 6), a fin de representar adecuadamente el marco perimetral de la superestructura.

**Tabla 6. Perfil laminado en cubiertas.**

| Etiqueta | Perfil  | Material    | Uso                         |
|----------|---------|-------------|-----------------------------|
| W21×62   | W21×62  | A992 Fy50   | Vigas perimetrales en B6 y B7|

La asignación de secciones por bahía se resume en la Tabla 7. Como puede apreciarse en la Figura 5, el panel de propiedades de grupo del software permite gestionar y auditar esta configuración de manera centralizada.

**Tabla 7. Mapa de secciones por bahía.**

| Bahía  | Piernas    | Arriostres            | Vigas de nivel    |
|--------|------------|-----------------------|-------------------|
| B1–B2  | SECC04     | SECC04 (X en 4 caras) | —                 |
| B3–B5  | SECC01     | SECC01 (X en 4 caras) | —                 |
| B6–B7  | SECC01 (vertical) | —                | W21×62 (perímetro)|

![Figura 5. Ventana de grupo de miembros con grupos SECC04.](reporte_1_modelado/figs/005_ventana de grupo de miembors con grupos SECC04.png){.figure}

El editor de sección tubular correspondiente al grupo SECC04 se muestra en la Figura 6, donde se verifican el diámetro exterior y el espesor ingresados.

![Figura 6. Editor de sección tubular SECC04.](reporte_1_modelado/figs/006_editor de seccion tubular SECC04.png){.figure}

Para una comprobación visual rápida de la asignación de secciones, en la Figura 7 se presenta una representación sólida del modelo coloreada por grupos y secciones, donde se distingue el arriostramiento en X por bahía y las vigas perimetrales superiores.

![Figura 7. Vista sólida coloreada por grupos y secciones.](reporte_1_modelado/figs/007_vista solida coloreada por grupos y secciones.png){.figure}

### 4.5 Definición de Cargas

En la versión V1 del modelo se incorporaron dos casos de carga:

1. **Peso propio:** activado directamente en el software con la densidad del acero (7 850 kg/m³).
2. **Carga viva:** aplicada mediante concentraciones verticales en los nudos de las cubiertas B6 y B7.

Como se observa en la Figura 8, la asignación de la carga viva en los nudos de cubierta evidencia el método de aplicación empleado. La magnitud definitiva de esta carga quedará sujeta a la definición formal del proyecto en etapas posteriores.

![Figura 8. Asignación de carga viva a nudos de cubiertas.](reporte_1_modelado/figs/008_asignacion de carga viva a nudos de cubiertas.png){.figure}

No se reportan resultados estructurales en esta versión del modelo. El objetivo de la V1 es documentar la configuración base de manera coherente para las iteraciones posteriores.

### 4.6 Validación Geométrica y Contraste con ETABS

La validación del modelo a nivel geométrico se llevó a cabo mediante la verificación de la conectividad nodal en el lecho marino y en las intersecciones de arriostres, así como la revisión de la coherencia en claros, inclinación y transición a la verticalidad en B6–B7 mediante vista sólida.

A nivel conceptual, el armado en SACS es equivalente al del modelo previamente desarrollado en ETABS. La Figura 9 presenta una comparativa visual simultánea de ambos modelos, donde se aprecia la misma configuración estructural —siete bahías, inclinación en subestructura, verticalidad en superestructura, patrón de arriostramiento en X y vigas perimetrales— con las diferencias de representación gráfica propias de cada software.

![Figura 9. Comparativa de geometría. ETABS (izquierda) vs SACS (derecha).](reporte_1_modelado/figs/009_comparativa de geometria. ETABS (izquierda) vs SACS (derecha).png){.figure}

## 5. Limitaciones Encontradas en el Software SACS

Durante el desarrollo de las actividades planeadas se presentó una restricción técnica de carácter determinante para el avance del proyecto: **no fue posible activar correctamente la licencia completa del software Bentley SACS 2025**.

Como consecuencia directa de esta limitación, el software operó en un modo restringido que únicamente permitió:

- Construir y visualizar la geometría del modelo estructural.
- Asignar materiales, secciones y grupos de elementos.
- Definir y aplicar casos de carga estáticos.

La restricción de licencia impidió acceder a los módulos de análisis estructural del software, por lo que **no fue posible ejecutar** ninguno de los análisis previstos en el plan de trabajo:

- Análisis modal (frecuencias naturales y modos de vibración).
- Análisis de resistencia última.
- Análisis de fatiga.

Esta situación afectó directamente a la Actividad 2 y a los objetivos relacionados con la producción de resultados numéricos comparables entre SACS y ETABS. Asimismo, retrasó el inicio de la Actividad 3 al no contar con un entorno de simulación completamente funcional.

Las gestiones realizadas para la activación de la licencia se mantienen en proceso a la fecha de elaboración del presente reporte. La resolución de esta limitación es condición necesaria para retomar la ejecución de los análisis estructurales en las etapas siguientes del proyecto.

## 6. Replanteamiento de Actividades

Ante la imposibilidad de ejecutar los análisis estructurales en SACS, se tomó la decisión de replantear las actividades de la segunda y tercera etapa, manteniendo el enfoque técnico del proyecto y aprovechando los recursos disponibles.

El replanteamiento consistió en sustituir la ejecución de análisis estructurales por un **proceso de limpieza, organización y análisis preliminar de datos provenientes de archivos de salida del software SACS**, específicamente de reportes de fatiga en formato `.txt` generados en proyectos anteriores. Esta decisión permitió continuar desarrollando competencias técnicas directamente relacionadas con el flujo de trabajo de SACS y mantener el avance del proyecto dentro del periodo de ejecución.

## 7. Proceso de Limpieza y Organización de Datos de Archivos de Salida SACS

### 7.1 Contexto y Necesidad

Los archivos de salida del módulo de fatiga de SACS (archivos FTG) constituyen documentos de texto plano con extensión `.txt` que almacenan los resultados del análisis de fatiga estructural. Estos archivos presentan características particulares que dificultan su procesamiento directo:

- Notación científica en formato Fortran, no compatible con procesadores de datos convencionales.
- Estructura mixta con encabezados, saltos de página y bloques de datos intercalados.
- Identificadores de elementos estructurales en formatos variables.
- Codificación de caracteres heterogénea (UTF-8, Latin-1, Windows-1252).

La necesidad de extraer, organizar y preparar estos datos para análisis posterior motivó el desarrollo de un proceso sistemático de limpieza de datos.

### 7.2 Estructura de los Archivos de Salida FTG

Los archivos FTG contienen las siguientes secciones principales:

- **Encabezados generales:** información del proyecto, fecha de análisis y parámetros de configuración.
- **Sección "MEMBER FATIGUE DETAIL REPORT":** bloque principal que contiene los resultados de fatiga por elemento estructural.
- **Identificadores de elemento:** cada elemento se identifica mediante tres campos: JOINT (nudo), MEMBER (miembro) y GRUP (grupo).
- **Registros de casos de carga:** hasta 16 casos de carga por elemento, con valores de daño para diferentes posiciones circunferenciales.
- **Línea de daño total:** marcada con `*** TOTAL DAMAGE ***`, reporta 8 valores de daño correspondientes a posiciones circunferenciales: TOP, TOP-LEFT, LEFT, BOT-LEFT, BOT, BOT-RIGHT, RIGHT y TOP-RIGHT.

La notación numérica empleada corresponde al formato científico de Fortran, en el cual los exponentes se escriben sin la letra "E" (por ejemplo, `.817-05` en lugar de `8.17E-06`). Este formato requiere conversión para ser procesado correctamente.

### 7.3 Problemas Identificados en los Datos

Durante la inspección de los archivos de salida se identificaron los siguientes problemas técnicos:

**Notación científica no estándar:**
- Valores como `.123-4` deben interpretarse como `0.123 × 10⁻⁴`.
- Ausencia del prefijo "E" para el exponente.
- Posibles valores sin punto decimal inicial.

**Líneas irrelevantes intercaladas:**
- Encabezados de sección con texto descriptivo.
- Saltos de página marcados con identificadores como "FTG PAGE".
- Líneas de separación formadas por caracteres repetidos (`---`).
- Líneas en blanco entre bloques de datos.

**Formatos variables de identificadores:**
- Miembros con espacios: `"0003  802L 0005"`.
- Miembros con guiones: `"0002-501L"` o `"401L-0002"`.
- Prefijos numéricos variables en joints.

**Codificación de caracteres inconsistente:**
- Archivos generados en diferentes versiones de SACS pueden emplear encodings distintos.
- Caracteres especiales en identificadores de elementos.

### 7.4 Proceso de Limpieza

El proceso de limpieza se estructuró en tres etapas técnicas:

#### 7.4.1 Normalización de Datos

Esta etapa transformó los datos crudos a un formato procesable:

**Conversión de notación Fortran:** Se implementó un algoritmo para convertir expresiones de formato Fortran a notación científica estándar. El proceso detecta el patrón de mantisa seguida de signo y exponente (sin "E" intermedia), e inserta el marcador "E" en la posición correcta. Ejemplos de conversión:

- `.123-4` → `0.123E-04`
- `.123+4` → `0.123E+04`
- `1.23-4` → `1.23E-04`

**Detección de encoding:** Se implementó detección automática del encoding del archivo mediante prueba secuencial de los encodings más comunes (UTF-8, Latin-1, Windows-1252), seleccionando el primero que permite lectura completa sin errores.

**Filtrado de líneas:** Se aplicaron criterios de exclusión para remover:

- Líneas que contienen encabezados de sección (identificadas por palabras clave como "FATIGUE", "PAGE", "REPORT").
- Líneas de separación (formadas exclusivamente por caracteres de guión).
- Líneas en blanco o con contenido únicamente de espacios.
- Saltos de página y marcadores de formato.

#### 7.4.2 Análisis Sintáctico y Extracción

El análisis sintáctico se implementó mediante una máquina de estados con cuatro estados definidos:

**Estado SEARCHING:** Búsqueda de la sección "MEMBER FATIGUE DETAIL REPORT" dentro del archivo. El parser recorre línea por línea hasta detectar el marcador de inicio de la sección relevante.

**Estado READING_HEADER:** Procesamiento del encabezado de columnas de la tabla de resultados. Se identifican las posiciones de cada campo para la extracción posterior.

**Estado READING_CASES:** Lectura secuencial de los casos de carga asociados al elemento actual. El parser captura hasta 16 líneas de datos correspondientes a los casos de carga definidos en el análisis.

**Estado READING_TOTAL:** Captura de la línea `*** TOTAL DAMAGE ***` que contiene los 8 valores de daño circunferenciales consolidados para el elemento. Una vez capturada esta línea, el parser registra el elemento completo y retorna al estado SEARCHING para el siguiente elemento.

**Extracción de identificadores:** Para cada línea de datos, se extraen los tres campos que identifican el elemento:

- **JOINT:** nudo inicial o final del miembro.
- **MEMBER:** identificador del miembro estructural (puede incluir caracteres alfabéticos, numéricos, espacios o guiones).
- **GRUP:** grupo estructural al que pertenece el miembro.

La extracción se realizó mediante análisis de posiciones fijas de caracteres, considerando los diferentes formatos de nomenclatura presentes en los archivos.

**Extracción de valores de daño:** La línea de daño total se procesó para extraer los 8 valores numéricos en notación científica, correspondientes a las posiciones circunferenciales del elemento. Los valores se almacenaron en un arreglo numérico indexado por posición: [TOP, TOP-LEFT, LEFT, BOT-LEFT, BOT, BOT-RIGHT, RIGHT, TOP-RIGHT].

#### 7.4.3 Organización y Estructuración

Los datos extraídos se organizaron en una estructura de datos indexada por la clave única `JOINT_MEMBER_GRUP`, que identifica de forma unívoca cada elemento estructural. Para cada elemento se almacenaron:

- Los tres identificadores: JOINT, MEMBER, GRUP.
- El arreglo de 8 valores de daño circunferenciales.
- Metadatos del archivo de origen (nombre del archivo, fecha de procesamiento).

Esta estructura permite consultas rápidas por elemento y facilita operaciones de análisis posterior, tales como identificación de elementos críticos, estadísticas por grupo estructural o comparaciones entre diferentes condiciones de carga.

### 7.5 Validación del Proceso

El proceso de limpieza fue validado mediante:

- **Verificación de conversión numérica:** se compararon manualmente los valores originales en formato Fortran con los valores convertidos para una muestra de 100 registros, confirmando conversión correcta en el 100% de los casos.
- **Verificación de integridad de datos:** se contabilizó el número de elementos extraídos por archivo y se comparó con el conteo de marcadores `*** TOTAL DAMAGE ***` en el archivo original, confirmando correspondencia 1:1.
- **Verificación de formato de identificadores:** se revisó la correcta extracción de identificadores para todos los formatos presentes en los archivos de prueba, incluyendo casos con espacios, guiones y caracteres especiales.
- **Tiempo de procesamiento:** se midió el tiempo de procesamiento para archivos de diferente tamaño, confirmando un rendimiento inferior a 1 segundo por cada 1000 líneas procesadas.

### 7.6 Resultados de la Limpieza de Datos

El proceso de limpieza produjo conjuntos de datos estructurados y depurados, listos para análisis técnico. Los datos organizados permiten:

- Identificación rápida de elementos estructurales por sus identificadores únicos.
- Consulta de valores de daño por posición circunferencial.
- Preparación de datos para análisis estadístico de daño acumulado.
- Exportación a formatos estructurados (tablas, hojas de cálculo) para procesamiento posterior.

Los datos limpios constituyen la base para futuros análisis de vida útil estructural, identificación de elementos críticos y estudios de integridad estructural de plataformas marinas.

## 8. Resultados Obtenidos

Las actividades realizadas durante esta primera etapa produjeron los siguientes resultados concretos:

**En el ámbito del modelado estructural:**

- Construcción del modelo base V1 de la plataforma de celosía de cuatro piernas en SACS 2025, con geometría, materiales, secciones y cargas debidamente configurados.
- Verificación de la coherencia geométrica del modelo mediante revisiones alámbricas y en vista sólida.
- Validación conceptual de la equivalencia entre el modelo SACS V1 y el modelo ETABS previamente desarrollado.
- Documentación completa de la configuración del modelo, incluyendo tablas de geometría, materiales, secciones y cargas, preparada para futuras iteraciones.

**En el ámbito del procesamiento de archivos de salida:**

- Caracterización completa de la estructura y formato de los archivos de salida del módulo de fatiga de SACS.
- Identificación y documentación de los problemas técnicos presentes en los datos crudos (notación Fortran, líneas irrelevantes, formatos variables, encoding inconsistente).
- Diseño e implementación de un proceso sistemático de limpieza de datos en tres etapas: normalización, análisis sintáctico y organización.
- Validación exitosa del proceso con confirmación de conversión correcta del 100% de los valores numéricos y extracción íntegra de todos los elementos estructurales.
- Generación de conjuntos de datos estructurados y depurados, preparados para análisis técnico posterior.

## 9. Conclusiones

El desarrollo de la primera etapa del proyecto D.72044 permitió alcanzar los objetivos de capacitación y modelado inicial planteados, resultando en la construcción y documentación del modelo base V1 de una plataforma marina de celosía de cuatro piernas en SACS 2025. La geometría, los materiales, las secciones tubulares y los casos de carga quedaron configurados de manera coherente, con trazabilidad completa mediante tablas e ilustraciones, y se validó conceptualmente la equivalencia con el modelo ETABS de referencia.

La restricción relacionada con la activación de la licencia completa del software SACS constituyó la principal limitación técnica del periodo, impidiendo la ejecución de los análisis estructurales previstos en las Actividades 2 y 3. Esta situación motivó el replanteamiento de las actividades hacia el procesamiento y análisis de datos provenientes de archivos de salida del software SACS, lo cual permitió mantener el avance del proyecto y desarrollar competencias técnicas directamente aplicables al flujo de trabajo de análisis estructural de plataformas marinas.

El proceso de limpieza y organización de los archivos de salida SACS culminó en la generación de conjuntos de datos estructurados que constituyen la base para análisis de fatiga, identificación de elementos críticos y estudios de integridad estructural. Este trabajo sienta las bases para el desarrollo de herramientas de análisis más avanzadas en etapas futuras del proyecto.

Como acciones pendientes para las etapas siguientes, se identifican: la resolución de la gestión de licencia de SACS, la ejecución del análisis modal y de resistencia última sobre el modelo V1, la incorporación de acciones ambientales (viento, oleaje, corriente), y el inicio del trabajo sobre plataformas marinas en desuso reales conforme a lo planteado en la Actividad 3.

---

*Reporte elaborado el 8 de marzo de 2026.*  
*Francisco Javier Cisneros Ruiz — Instituto Mexicano del Petróleo*
