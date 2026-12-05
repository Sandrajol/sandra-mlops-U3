# Pipeline de MLOps para la predicción de enfermedades comunes y huérfanas

## 1. Descripción del problema

Se propone un sistema de apoyo al personal médico que estime la posibilidad de que un paciente presente alguna de las enfermedades incluidas en el alcance del modelo, a partir de sus síntomas y de otras variables clínicas disponibles.

El problema considera enfermedades comunes, con una mayor cantidad de registros, y enfermedades huérfanas, con pocos casos documentados. Esta diferencia exige controlar el desbalance de los datos y evaluar el desempeño por enfermedad.

La propuesta reestructura el pipeline presentado en la entrega 1 e incorpora prácticas de gestión de datos, reproducibilidad, pruebas automatizadas, integración y entrega continuas, despliegue, monitoreo y actualización del modelo.

## 2. Objetivo

Diseñar un pipeline de MLOps reproducible y trazable que permita preparar datos clínicos autorizados, entrenar y evaluar modelos, aprobar versiones, desplegarlas y supervisar su funcionamiento.

Cada predicción deberá poder relacionarse con la versión del modelo utilizada. Cada modelo deberá vincularse con los datos, el código, la configuración y los resultados de evaluación que permitieron obtenerlo.

## 3. Alcance y uso previsto

La solución propuesta recibirá información estructurada sobre síntomas y variables clínicas definidas con el equipo médico. Retornará estimaciones para un conjunto limitado y explícito de enfermedades, junto con información sobre las limitaciones del modelo.

La decisión clínica final corresponde al profesional de salud. Una probabilidad baja para las enfermedades incluidas no permite descartar enfermedades que estén fuera del alcance del sistema.

Se contempla una aplicación local empaquetada con Docker para equipos con recursos suficientes. Como alternativa, se propone un servicio en la nube al que el médico pueda acceder mediante una interfaz web autenticada.

Esta entrega documenta la arquitectura y el proceso propuestos. No presenta un modelo clínico entrenado ni una validación con pacientes reales. El clasificador por reglas de las entregas anteriores se considera un prototipo para comprobar el funcionamiento de la aplicación; sus categorías de gravedad no equivalen a diagnósticos de enfermedades.

## 4. Supuestos y decisiones iniciales

| Supuesto o decisión | Implicación para el pipeline |
|---|---|
| Se dispone de registros clínicos autorizados y diagnósticos confirmados por profesionales. | Los diagnósticos se utilizan como etiquetas; las predicciones del sistema no se convierten automáticamente en etiquetas de entrenamiento. |
| El equipo médico definirá una lista inicial de enfermedades y las variables necesarias. | Antes de entrenar se documentarán las enfermedades incluidas, las exclusiones, las unidades y el significado de cada variable. |
| Un paciente puede presentar más de una enfermedad. | Se propone una clasificación multietiqueta, con una etiqueta por enfermedad. La ausencia de un diagnóstico registrado no se interpretará automáticamente como ausencia de esa enfermedad. |
| Las variables de entrada estarán disponibles en el momento de la consulta. | Se excluirán datos obtenidos después del diagnóstico o que revelen directamente la respuesta, para evitar fuga de información. |
| Un paciente puede aparecer en varios registros. | La separación de entrenamiento, validación y prueba se realizará por paciente, evitando que sus registros aparezcan en conjuntos diferentes. |
| Algunas enfermedades tendrán muy pocos casos. | Se evaluará la suficiencia de datos por enfermedad. Cuando no sea posible demostrar un desempeño adecuado, esa enfermedad no se habilitará para uso clínico. |
| No se conoce todavía el volumen real de datos ni la demanda del servicio. | Se prioriza una arquitectura sencilla y se condiciona el aumento de recursos a mediciones de almacenamiento, memoria, concurrencia y latencia. |
| Los datos clínicos requieren acceso restringido. | El repositorio público contendrá documentación y código; los datos identificables, las credenciales y los secretos se mantendrán fuera de GitHub. |
| El desempeño puede cambiar con el tiempo. | Se supervisarán los datos de entrada, el servicio y el desempeño cuando existan diagnósticos confirmados posteriores. |
| Los criterios de aceptación requieren acuerdo clínico. | Se definirán antes de evaluar el conjunto de prueba y quedarán documentados por enfermedad y uso previsto. |

Las decisiones anteriores deberán revisarse con el equipo médico y los responsables de los datos antes de implementar el pipeline.

## 5. Etapas del pipeline de MLOps

### 5.1. Definición del problema y criterios de aceptación

**Responsables:** equipo médico y equipo de ciencia de datos.

Antes de recopilar o procesar datos, se documentarán:

- Las enfermedades incluidas y la población a la que se dirige el sistema.
- Las variables disponibles durante la consulta.
- La definición de cada etiqueta y cómo se confirma un diagnóstico.
- Los usos permitidos y las situaciones en las que el sistema debe abstenerse de entregar una estimación.
- Los criterios de aceptación por enfermedad.

El equipo médico definirá los límites aceptables de falsos negativos y falsos positivos. El equipo técnico los traducirá en métricas y umbrales verificables.

No se fijan valores clínicos arbitrarios en esta propuesta. Antes de entrenar se deberá aprobar un documento con los valores requeridos de sensibilidad, precisión y especificidad, el procedimiento para estimar su incertidumbre y el número mínimo de casos positivos necesario para evaluar cada enfermedad.

**Tecnologías:** Markdown y GitHub para documentar requisitos, responsables y decisiones.

**Justificación:** mantener los criterios junto al código permite revisar sus cambios y conocer qué requisitos se utilizaron para aprobar cada versión.

**Salida:** especificación del problema, diccionario de variables y criterios de aceptación aprobados.

### 5.2. Obtención, protección y almacenamiento de datos

**Responsables:** institución que custodia los datos y equipo de ingeniería de datos.

Se utilizarán registros clínicos cuyo uso esté autorizado para el objetivo definido. Se documentarán su procedencia, periodo de recolección, población, permisos y limitaciones.

Antes de incorporarlos al entorno de desarrollo, se retirarán los identificadores directos y se asignará un identificador seudónimo por paciente. La tabla que permita recuperar su identidad permanecerá bajo custodia de la institución y fuera del entorno de entrenamiento.

La seudonimización no convierte los datos en información pública. Se mantendrán controles de acceso, cifrado y una política de conservación y eliminación.

Se organizará el almacenamiento en tres zonas:

- Datos originales: copia restringida e inmutable de cada extracción autorizada.
- Datos validados: registros que cumplen las reglas de calidad.
- Datos preparados: conjuntos destinados al entrenamiento, validación y prueba.

**Tecnologías:** almacenamiento privado en Azure Blob Storage, identidades de Microsoft Entra ID y permisos mediante Azure RBAC.

**Justificación:** se escoge Azure como proveedor de referencia para mantener una arquitectura coherente con el despliegue propuesto. El almacenamiento de objetos permite separar las zonas de datos y restringir el acceso según las funciones de cada integrante.

Para un desarrollo inicial con recursos limitados se podrá utilizar almacenamiento institucional privado con controles equivalentes.

**Salida:** extracción identificada, protegida y acompañada de un registro de procedencia.

### 5.3. Validación de calidad y versionado

**Responsables:** ingeniería de datos y equipo médico.

Cada extracción se comprobará antes de usarla. Las validaciones incluirán:

- Columnas obligatorias, tipos de datos y unidades.
- Valores fuera de los rangos acordados con el equipo médico.
- Registros duplicados y consistencia de identificadores.
- Porcentaje de valores faltantes por variable y enfermedad.
- Consistencia de fechas.
- Disponibilidad y procedencia de las etiquetas.
- Cantidad de pacientes y casos positivos por enfermedad.

Los registros que fallen se aislarán para revisión. No se corregirán ni eliminarán silenciosamente. Una falla crítica detendrá el proceso y generará un informe para el responsable de los datos.

**Tecnologías:** Python, pandas y Pandera para procesamiento y validación; DVC para versionar las extracciones y conjuntos preparados.

Los archivos de datos de DVC se almacenarán en un repositorio remoto privado. GitHub conservará únicamente código, configuración y referencias de versiones que no expongan información clínica. Se revisará también que los informes publicados no contengan datos sensibles.

**Justificación:** las validaciones evitan entrenar con entradas incompatibles. El versionado permite reconstruir qué conjunto de datos se utilizó en cada experimento.

**Salida:** informe de calidad, datos admitidos y versión identificable del conjunto.

### 5.4. Separación y preparación de datos

**Responsable:** equipo de ciencia de datos.

Se separarán los pacientes en entrenamiento, validación y prueba. Como punto de partida se propone una distribución de 70 %, 15 % y 15 %, ajustable según el número de pacientes y la cantidad de casos positivos.

Todos los registros de un paciente permanecerán en un único conjunto. Se revisará la distribución de enfermedades y las combinaciones de etiquetas entre los conjuntos.

Cuando el objetivo sea estimar el comportamiento en consultas futuras, se incorporará una evaluación temporal. Si existen datos de otra institución, se considerará una validación externa para estudiar la generalización.

El conjunto de prueba permanecerá reservado hasta la evaluación final.

La imputación de valores faltantes, la codificación de categorías y el escalado se ajustarán exclusivamente con datos de entrenamiento. Las transformaciones aprendidas se aplicarán después a validación y prueba.

**Tecnologías:** pandas y Pipeline de scikit-learn, junto con ColumnTransformer para aplicar transformaciones por tipo de variable.

**Justificación:** empaquetar las transformaciones con el estimador reduce diferencias entre entrenamiento e inferencia y ayuda a prevenir fuga de información.

**Salida:** conjuntos separados por paciente y proceso de transformación reproducible.

### 5.5. Entrenamiento y tratamiento de enfermedades con pocos datos

**Responsable:** equipo de ciencia de datos.

Se entrenará una regresión logística como modelo de referencia y se comparará con un bosque aleatorio. Para la clasificación multietiqueta se utilizará un clasificador binario por enfermedad.

El desbalance se abordará inicialmente con pesos de clase. Se compararán configuraciones mediante validación cruzada que mantenga separados a los pacientes, siempre que existan suficientes casos positivos para formar particiones útiles.

Si se utiliza remuestreo, se aplicará únicamente dentro de las particiones de entrenamiento. Los conjuntos de validación y prueba conservarán su distribución original.

Para enfermedades huérfanas:

- Se contabilizarán los pacientes positivos disponibles en cada partición.
- Se evaluará cada enfermedad de manera independiente.
- Se revisarán las etiquetas y las posibles diferencias entre instituciones.
- Se priorizará obtener nuevos casos autorizados y confirmados cuando los datos sean insuficientes.
- No se considerará que los datos sintéticos sustituyen evidencia clínica real.
- Si no se puede evaluar una enfermedad con suficiente confianza, su salida quedará deshabilitada y se documentará esta limitación.

**Tecnologías:** scikit-learn para los modelos; MLflow Tracking para registrar experimentos.

Cada ejecución registrará la versión de los datos, el commit del código, las dependencias, la semilla aleatoria, los parámetros, las métricas y el artefacto del modelo.

**Justificación:** se comienza con modelos adecuados para datos tabulares y de complejidad moderada. La comparación permitirá decidir si un modelo más complejo aporta una mejora demostrable.

**Salida:** modelos candidatos y experimentos reproducibles.

### 5.6. Evaluación y aprobación del modelo

**Responsables:** ciencia de datos y equipo médico.

Los hiperparámetros y los umbrales de decisión por enfermedad se seleccionarán utilizando entrenamiento y validación. Después se evaluará el candidato en el conjunto de prueba reservado.

Se calcularán por enfermedad:

- Sensibilidad o recall.
- Precisión o valor predictivo positivo.
- Especificidad.
- F1.
- Área bajo la curva precisión-recall.
- Matriz de confusión.
- Número de casos positivos y negativos evaluados.

También se revisará la calibración de las probabilidades y se calcularán intervalos de confianza mediante un procedimiento que respete la agrupación por paciente. Las métricas agregadas se acompañarán siempre de los resultados por enfermedad.

Se analizarán subgrupos pertinentes, como rangos de edad o instituciones, cuando el tamaño de muestra permita una evaluación útil.

El modelo se comparará con la referencia y con los criterios definidos antes del entrenamiento. Si no cumple, regresará a la revisión de datos o al desarrollo del modelo. Los resultados de prueba no se utilizarán para ajustar repetidamente el candidato; una nueva iteración requerirá revisar el protocolo de evaluación y disponer de una evaluación final independiente.

La aprobación exigirá revisión técnica y clínica. Superar una prueba automatizada de software no equivale a demostrar validez clínica.

**Tecnologías:** scikit-learn para métricas y calibración; MLflow para conservar resultados y artefactos; Markdown para el informe de evaluación y la ficha del modelo.

**Salida:** candidato aprobado o rechazado, con evidencia, limitaciones y decisión documentada.
