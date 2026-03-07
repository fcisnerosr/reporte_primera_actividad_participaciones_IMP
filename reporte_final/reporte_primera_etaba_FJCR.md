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

---

## 1. Introducción

El presente documento constituye el reporte técnico de la primera etapa del proyecto D.72044, enfocado en el estudio estructural de plataformas marinas en desuso con miras a su aprovechamiento para la generación de energía eólica. Durante esta etapa se llevaron a cabo actividades de capacitación en el software estructural especializado Bentley SACS 2025, el modelado inicial de una plataforma de celosía de cuatro piernas, y la gestión alternativa de datos técnicos derivada de las limitaciones operativas encontradas durante el desarrollo del trabajo.

El reporte integra las actividades originalmente planeadas, describe con detalle el proceso de modelado estructural realizado, documenta las restricciones técnicas asociadas a la licencia del software y presenta las acciones sustitutivas implementadas para mantener la continuidad del proyecto y avanzar en los objetivos de investigación.

---

## 2. Objetivo del Trabajo

El objetivo principal de la primera etapa consistió en capacitar al estudiante en el uso del software estructural Bentley SACS 2025 y construir el modelo base de una plataforma marina de celosía de cuatro piernas. El modelo debía servir como punto de partida para la ejecución de análisis estructurales avanzados (modal, de resistencia última y de fatiga) previstos en las etapas subsecuentes del proyecto.

Como objetivo secundario, se buscaba contrastar el modelo desarrollado en SACS con el modelo previamente generado en el software ETABS, a fin de validar la coherencia geométrica y la configuración estructural entre ambas plataformas de simulación.

---

## 3. Actividades Inicialmente Planteadas

El plan de trabajo establecido para el proyecto contemplaba tres actividades principales distribuidas a lo largo del periodo de ejecución. La Tabla 1 resume el alcance, las fechas y los entregables asociados a cada actividad.

**Tabla 1. Actividades planeadas, periodos de ejecución y entregables.**

| Actividad | Descripción | Fecha de inicio | Duración | Entregable |
|-----------|-------------|-----------------|----------|------------|
| Actividad 1 | Capacitación en software estructural. Modelado estructural del caso de estudio en SACS. Ajustes, validación y revisión del modelo inicial con base en buenas prácticas y normatividad aplicable. | 15 de septiembre de 2025 | 1.5 meses | Reporte técnico |
| Actividad 2 | Ejecución de análisis modal, análisis de resistencia última y análisis de fatiga. Comparación numérica de resultados entre SACS y el software previamente utilizado. Discusión de ventajas, limitaciones y diferencias. | 31 de octubre de 2025 | 1 mes | Reporte técnico |
| Actividad 3 | Selección y documentación del caso de estudio de una plataforma marina real en desuso. Modelado estructural en SACS. | 1 de diciembre de 2025 | 1.5 meses | Reporte técnico |

---

## 4. Desarrollo del Modelado Estructural

### 4.1 Descripción General del Modelo

El modelo base —denominado V1— representa una plataforma de celosía cuadrada con cuatro piernas y siete bahías en altura. La subestructura comprende cinco bahías (B1 a B5) con inclinación hacia el exterior, mientras que la superestructura incluye dos bahías verticales (B6 y B7) con claro constante. Las cinco bahías inferiores cuentan con arriostramiento tipo X en las cuatro caras laterales; la superestructura incorpora vigas perimetrales en los dos niveles superiores. Se dispusieron pilotes a través de la pierna, uno por pierna, sin anillos intermedios.

El sistema de referencia global tiene su origen en el lecho marino, con el eje X apuntando al Este, el eje Y al Norte y el eje Z positivo hacia arriba.

Como se muestra en la Figura 1, la vista general alámbrica del modelo permite apreciar la configuración completa de la estructura, incluyendo las siete bahías en altura, la inclinación de las piernas en la subestructura y la verticalidad de la superestructura.

![Figura 1. Vista general alámbrica de la plataforma.](../reporte_1_modelado/figs/001_vista%20general%20alambrica%20de%20la%20plataforma.png)

**Figura 1. Vista general alámbrica de la plataforma.**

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

En la Figura 2 se aprecia la coincidencia nodal, el patrón de diagonales y la configuración en la base de la estructura, correspondiente al nivel del lecho marino.

![Figura 2. Conectividad y triangulación en el lecho marino.](../reporte_1_modelado/figs/002_%20conectividad%20y%20triangulacion%20en%20el%20lecho%20marino.png)

**Figura 2. Conectividad y triangulación en el lecho marino.**

### 4.3 Generación de Nodos, Elementos y Soportes

El modelo se construyó por bahía y por cara, garantizando coincidencia nodal y evitando excentricidades. Las piernas son continuas y mantienen la inclinación en las bahías de la subestructura (B1–B5); en los niveles superiores (B6–B7) se vuelven verticales. Los arriostramientos en X se modelaron en las cuatro caras de B1–B5. Las vigas de B6–B7 son perimetrales. Los extremos de arriostres y vigas no presentan liberaciones, por lo que transmiten momento.

La cimentación se resolvió mediante pilotes a través de la pierna: uno por pierna, con conexión rígida en el cabezal pierna-pilote para esta versión del modelo.

Para asegurar la integridad de la malla estructural, se realizó una revisión de las uniones nodales en modo alámbrico, verificando la ausencia de excentricidades no deseadas. El resultado de esta verificación se ilustra en la Figura 3.

![Figura 3. Verificación de la conectividad nodal en la base.](../reporte_1_modelado/figs/003_verificacion%20de%20la%20conectividad%20nodal%20en%20la%20base.png)

**Figura 3. Verificación de la conectividad nodal en la base.**

Complementariamente, la coherencia geométrica de los encuentros entre piernas y arriostres fue revisada mediante una visualización en modo sólido, como se presenta en la Figura 4.

![Figura 4. Detalle en vista sólida de encuentro pierna-arriostres.](../reporte_1_modelado/figs/004_detalle%20en%20vista%20solida%20de%20encuentro%20pierna-arriostres.png)

**Figura 4. Detalle en vista sólida de encuentro pierna-arriostres.**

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

La asignación de secciones por bahía se resume en la Tabla 7. El panel de propiedades de grupo del software permite gestionar y auditar esta configuración de manera centralizada, tal como se muestra en la Figura 5.

**Tabla 7. Mapa de secciones por bahía.**

| Bahía  | Piernas    | Arriostres            | Vigas de nivel    |
|--------|------------|-----------------------|-------------------|
| B1–B2  | SECC04     | SECC04 (X en 4 caras) | —                 |
| B3–B5  | SECC01     | SECC01 (X en 4 caras) | —                 |
| B6–B7  | SECC01 (vertical) | —                | W21×62 (perímetro)|

![Figura 5. Ventana de grupo de miembros con grupos SECC04.](../reporte_1_modelado/figs/005_ventana%20de%20grupo%20de%20miembors%20con%20grupos%20SECC04.png)

**Figura 5. Ventana de grupo de miembros con grupos SECC04.**

En la Figura 6 se muestra el editor de sección tubular correspondiente al grupo SECC04, donde se verifican el diámetro exterior y el espesor ingresados.

![Figura 6. Editor de sección tubular SECC04.](../reporte_1_modelado/figs/006_editor%20de%20seccion%20tubular%20SECC04.png)

**Figura 6. Editor de sección tubular SECC04.**

Para una comprobación visual rápida de la asignación de secciones, la Figura 7 presenta una representación sólida del modelo coloreada por grupos y secciones, donde se distingue el arriostramiento en X por bahía y las vigas perimetrales superiores.

![Figura 7. Vista sólida coloreada por grupos y secciones.](../reporte_1_modelado/figs/007_vista%20solida%20coloreada%20por%20grupos%20y%20secciones.png)

**Figura 7. Vista sólida coloreada por grupos y secciones.**

### 4.5 Definición de Cargas

En la versión V1 del modelo se incorporaron dos casos de carga:

1. **Peso propio:** activado directamente en el software con la densidad del acero (7 850 kg/m³).
2. **Carga viva:** aplicada mediante concentraciones verticales en los nudos de las cubiertas B6 y B7.

La Figura 8 ilustra la asignación de la carga viva en los nudos de cubierta, evidenciando el método de aplicación empleado. La magnitud definitiva de esta carga quedará sujeta a la definición formal del proyecto en etapas posteriores.

![Figura 8. Asignación de carga viva a nudos de cubiertas.](../reporte_1_modelado/figs/008_asignacion%20de%20carga%20viva%20a%20nudos%20de%20cubiertas.png)

**Figura 8. Asignación de carga viva a nudos de cubiertas.**

No se reportan resultados estructurales en esta versión del modelo. El objetivo de la V1 es documentar la configuración base de manera coherente para las iteraciones posteriores.

### 4.6 Validación Geométrica y Contraste con ETABS

La validación del modelo a nivel geométrico se llevó a cabo mediante la verificación de la conectividad nodal en el lecho marino y en las intersecciones de arriostres (Figura 3), así como la revisión de la coherencia en claros, inclinación y transición a la verticalidad en B6–B7 mediante vista sólida (Figura 4).

A nivel conceptual, el armado en SACS es equivalente al del modelo previamente desarrollado en ETABS. La Figura 9 presenta una comparativa visual simultánea de ambos modelos, donde se aprecia la misma configuración estructural —siete bahías, inclinación en subestructura, verticalidad en superestructura, patrón de arriostramiento en X y vigas perimetrales— con las diferencias de representación gráfica propias de cada software.

![Figura 9. Comparativa de geometría: ETABS (izquierda) vs SACS (derecha).](../reporte_1_modelado/figs/009_comparativa%20de%20geometria.%20ETABS%20%28izquierda%29%20vs%20SACS%20%28derecha%29.png)

**Figura 9. Comparativa de geometría: ETABS (izquierda) vs SACS (derecha).**

---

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

---

## 6. Replanteamiento de Actividades

Ante la imposibilidad de ejecutar los análisis estructurales en SACS, se tomó la decisión de replantear las actividades de la segunda y tercera etapa, manteniendo el enfoque técnico del proyecto y aprovechando los recursos disponibles.

El replanteamiento consistió en sustituir la ejecución de análisis estructurales por un **proceso de limpieza, organización y análisis preliminar de datos provenientes de archivos de salida del software SACS**, específicamente de reportes de fatiga en formato `.txt` generados en proyectos anteriores. Esta decisión permitió continuar desarrollando competencias técnicas directamente relacionadas con el flujo de trabajo de SACS y mantener el avance del proyecto dentro del periodo de ejecución.

Las actividades alternativas realizadas incluyeron el análisis de la estructura de los archivos de salida del módulo de fatiga de SACS, el diseño de algoritmos de procesamiento de datos y el desarrollo de una herramienta computacional para la consolidación de reportes.

---

## 7. Proceso de Limpieza y Organización de Datos de Archivos de Salida SACS

### 7.1 Objetivo de la Actividad Alternativa

El objetivo de esta actividad consistió en desarrollar una aplicación de escritorio que permitiera a ingenieros estructurales consolidar reportes de fatiga generados por SACS, sumando aritméticamente el daño acumulado entre diferentes etapas temporales y exportando los resultados a un formato estructurado en Excel.

### 7.2 Descripción de los Archivos de Salida SACS FTG

Los archivos de salida del módulo de fatiga de SACS (archivos FTG) son documentos de texto plano con extensión `.txt` que contienen los resultados del análisis de fatiga por elemento estructural. Su estructura interna incluye:

- Encabezados con información general del análisis.
- Secciones denominadas "MEMBER FATIGUE DETAIL REPORT" que agregan resultados por elemento.
- Identificadores de elemento estructural: JOINT (nudo), MEMBER (miembro) y GRUP (grupo).
- Registros de 16 casos de carga por elemento.
- Una línea de daño total identificada con el marcador `*** TOTAL DAMAGE ***` que reporta 8 valores de daño circunferenciales: TOP, TOP-LEFT, LEFT, BOT-LEFT, BOT, BOT-RIGHT, RIGHT y TOP-RIGHT.

La notación numérica empleada en estos archivos corresponde al formato científico de Fortran, en el cual los exponentes se escriben sin la letra "E" convencional (por ejemplo, `.817-05` en lugar de `8.17E-06`). Este formato requiere un tratamiento especial para ser procesado correctamente por lenguajes de programación modernos como Python.

### 7.3 Etapas del Proceso de Limpieza y Análisis

El proceso de limpieza y organización de los datos se estructuró en cuatro etapas técnicas, descritas a continuación.

#### Etapa 1: Limpieza y Normalización de Datos

Esta etapa tuvo como objetivo transformar los datos crudos contenidos en los archivos de salida SACS a un formato procesable por Python. Las principales tareas realizadas incluyeron:

- **Normalización de la notación científica Fortran:** conversión de expresiones como `.123-4` a su equivalente en notación estándar de Python (`0.123E-04`).
- **Filtrado de líneas irrelevantes:** detección y eliminación de encabezados del reporte, saltos de página (`FTG PAGE`), líneas de separación (`---`) y líneas vacías, conservando únicamente las líneas que contienen datos de elementos estructurales.
- **Detección de codificación de caracteres:** los archivos de salida SACS pueden presentarse en diferentes encodings (UTF-8, Latin-1/ISO-8859-1 o Windows-1252), por lo que se implementó detección automática del encoding para garantizar una lectura correcta del contenido.

Los criterios de éxito establecidos para esta etapa incluyeron la conversión correcta del 100% de los valores en notación Fortran, la ausencia total de líneas de encabezado en los datos procesados y un tiempo de procesamiento inferior a un segundo por cada mil líneas.

#### Etapa 2: Análisis Sintáctico (Parsing) y Extracción de Datos

Esta etapa implementó un analizador sintáctico basado en una máquina de estados para extraer de forma estructurada la información contenida en los archivos FTG. El parser operó en cuatro estados sucesivos:

1. **SEARCHING:** búsqueda de la sección "MEMBER FATIGUE DETAIL REPORT" dentro del archivo.
2. **READING_HEADER:** procesamiento del encabezado de columnas.
3. **READING_CASES:** lectura de los 16 casos de carga por elemento.
4. **READING_TOTAL:** captura de la línea `*** TOTAL DAMAGE ***` con los 8 valores de daño.

La extracción de identificadores de elementos resultó una tarea de especial complejidad, dado que los archivos SACS presentan múltiples formatos para la identificación del miembro estructural (con espacios, con guiones, con prefijos numéricos), lo que requirió el diseño de lógica de reconocimiento de patrones robusta.

Cada elemento extraído quedó representado por su clave única `JOINT_MEMBER_GRUP` y un arreglo de 8 valores de daño circunferenciales en formato numérico.

#### Etapa 3: Consolidación y Suma de Daños

Esta etapa implementó la lógica de agregación para suma aritmética del daño acumulado de múltiples archivos de salida correspondientes a distintas etapas temporales de la operación de la plataforma. Las actividades realizadas incluyeron:

- Agregación de los datos extraídos de N archivos en una estructura de datos unificada, indexada por la clave `JOINT_MEMBER_GRUP`.
- Suma aritmética de los 8 valores de daño circunferenciales por elemento, acumulando las contribuciones de cada archivo procesado.
- Detección de elementos faltantes entre archivos, registrando aquellos elementos que aparecen en algunos archivos pero no en otros.
- Generación automática de reportes de inconsistencia para auditoría de los datos consolidados.
- Cálculo de estadísticas de daño: daño máximo global, elemento crítico, distribución de daño por rangos y estadísticas por grupo estructural.

#### Etapa 4: Interfaz Gráfica de Usuario

La herramienta desarrollada incorpora una interfaz gráfica de usuario (GUI) construida con la biblioteca Tkinter de Python, diseñada para operar de forma autónoma sin requerir línea de comandos. Las funcionalidades principales de la interfaz incluyen:

- Selector de archivos múltiple para la carga de N reportes SACS FTG.
- Lista visual de archivos seleccionados con opción de eliminación individual.
- Barra de progreso en tiempo real durante el procesamiento.
- Configuración de ruta y opciones de exportación a Excel.
- Visualización de resumen de resultados tras el procesamiento.
- Manejo de errores con mensajes informativos para el usuario.

### 7.4 Características Técnicas de la Herramienta Desarrollada

La herramienta computacional resultante es una aplicación standalone desarrollada en Python con las siguientes características:

- Carga y procesamiento de N archivos `.txt` de reportes SACS FTG.
- Normalización automática de la notación científica Fortran.
- Extracción de identificadores JOINT, MEMBER y GRUP con soporte para múltiples formatos de nomenclatura.
- Captura de 8 valores de daño circunferenciales por elemento estructural.
- Suma aritmética del daño acumulado entre archivos de diferentes etapas temporales.
- Exportación de resultados consolidados a Excel con formato profesional.
- Reporte automático de elementos con presencia inconsistente entre archivos.
- Procesamiento de archivos de 150 000 líneas en un tiempo inferior a 30 segundos.

---

## 8. Resultados Obtenidos

Las actividades realizadas durante esta primera etapa produjeron los siguientes resultados concretos:

**En el ámbito del modelado estructural:**

- Construcción del modelo base V1 de la plataforma de celosía de cuatro piernas en SACS 2025, con geometría, materiales, secciones y cargas debidamente configurados.
- Verificación de la coherencia geométrica del modelo mediante revisiones alámbricas y en vista sólida.
- Validación conceptual de la equivalencia entre el modelo SACS V1 y el modelo ETABS previamente desarrollado.
- Documentación completa de la configuración del modelo, incluyendo tablas de geometría, materiales, secciones y cargas, preparada para futuras iteraciones.

**En el ámbito del procesamiento de archivos de salida:**

- Diseño e implementación de un pipeline de procesamiento de datos para archivos de salida del módulo de fatiga de SACS.
- Desarrollo de módulos de limpieza de datos con manejo robusto de la notación científica Fortran y de encodings de caracteres.
- Implementación de un parser basado en máquina de estados para la extracción estructurada de datos de fatiga.
- Desarrollo de una herramienta de consolidación y suma aritmética de daño para múltiples archivos.
- Construcción de una aplicación de escritorio con interfaz gráfica para uso por ingenieros sin necesidad de programación.

---

## 9. Conclusiones

El desarrollo de la primera etapa del proyecto D.72044 permitió alcanzar los objetivos de capacitación y modelado inicial planteados, resultando en la construcción y documentación del modelo base V1 de una plataforma marina de celosía de cuatro piernas en SACS 2025. La geometría, los materiales, las secciones tubulares y los casos de carga quedaron configurados de manera coherente, con trazabilidad completa mediante tablas e ilustraciones, y se validó conceptualmente la equivalencia con el modelo ETABS de referencia.

La restricción relacionada con la activación de la licencia completa del software SACS constituyó la principal limitación técnica del periodo, impidiendo la ejecución de los análisis estructurales previstos en las Actividades 2 y 3. Esta situación motivó el replanteamiento de las actividades hacia el procesamiento y análisis de datos provenientes de archivos de salida del software SACS, lo cual permitió mantener el avance del proyecto y desarrollar competencias técnicas directamente aplicables al flujo de trabajo de análisis estructural de plataformas marinas.

El proceso de limpieza, organización y análisis preliminar de los archivos de salida SACS culminó en el desarrollo de una herramienta computacional funcional que consolida reportes de fatiga y genera resultados exportables a Excel, sirviendo como insumo para los análisis de fatiga que se ejecutarán una vez restablecida la operación completa del software.

Como acciones pendientes para las etapas siguientes, se identifican: la resolución de la gestión de licencia de SACS, la ejecución del análisis modal y de resistencia última sobre el modelo V1, la incorporación de acciones ambientales (viento, oleaje, corriente), y el inicio del trabajo sobre plataformas marinas en desuso reales conforme a lo planteado en la Actividad 3.

---

*Reporte elaborado el 7 de marzo de 2026.*  
*Francisco Javier Cisneros Ruiz — Instituto Mexicano del Petróleo*
