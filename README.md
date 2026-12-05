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
