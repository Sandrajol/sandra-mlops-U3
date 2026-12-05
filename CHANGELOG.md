# Registro de cambios del pipeline de MLOps

Este documento compara la propuesta original de la entrega 1 con la reestructuración presentada en la entrega 3.

Las versiones siguientes identifican propuestas de arquitectura y documentación. No representan versiones de un modelo clínico implementado o validado.

## Versión 2.0 — Reestructuración de la entrega 3

### Propuesta original utilizada como referencia

La versión original se encuentra en:

[Pipeline de la entrega 1](https://github.com/Sandrajol/mlops-entrega-1/blob/main/pipeline.md).

La propuesta inicial organizaba el proceso en tres bloques: diseño y preparación, desarrollo del modelo, y despliegue y seguimiento.

Ya contemplaba datos autorizados, protección de la identidad, separación por paciente, pesos por clase, evaluación por enfermedad, Docker, monitoreo y revisión antes del reentrenamiento. La nueva propuesta conserva estas decisiones y detalla cómo llevarlas a la práctica.

### Comparación de cambios

| Aspecto | Propuesta original: entrega 1 | Propuesta reestructurada: entrega 3 | Motivo del cambio |
|---|---|---|---|
| Organización del proceso | Tres bloques generales. | Once etapas documentadas con responsables, actividades, tecnologías y salidas. | Facilitar que un equipo pueda interpretar e implementar el proceso. |
| Alcance y supuestos | Clasificación a partir de síntomas y apoyo al personal médico. | Lista de enfermedades por definir con el equipo médico, población objetivo, exclusiones y supuestos explícitos. | Reducir ambigüedades sobre el uso del sistema. |
| Tipo de clasificación | No se definía si las enfermedades eran mutuamente excluyentes. | Clasificación multietiqueta, con un clasificador por enfermedad. | Contemplar que un paciente pueda presentar varias enfermedades. |
| Relación con el prototipo | Se mencionaba una función simulada en Docker. | Se distingue el prototipo por reglas de un modelo entrenado para estimar enfermedades. | Evitar interpretar categorías de gravedad como diagnósticos clínicos. |
| Protección y almacenamiento | Se planteaban registros autorizados y protección de identidad. | Se detallan seudonimización, custodia de identificadores, almacenamiento privado, permisos y conservación. | Definir controles concretos para los datos sensibles. |
| Calidad de datos | Revisión general de faltantes y duplicados. | Validaciones de esquema, tipos, unidades, rangos, fechas, etiquetas y casos por enfermedad; aislamiento de registros inválidos. | Detectar problemas antes de entrenar y registrar cómo se resuelven. |
| Versionado y trazabilidad | Documentación general de versiones de datos, código y modelo. | DVC, GitHub y MLflow vinculan conjuntos de datos, commits, configuraciones, experimentos y modelos. | Hacer reproducible cada ejecución. |
| Preparación de datos | Separación por paciente en entrenamiento, validación y prueba. | Se conserva esa separación y se detalla el ajuste de transformaciones solo con entrenamiento y la posible evaluación temporal o externa. | Evitar fuga de información y estudiar la generalización. |
| Enfermedades huérfanas | Pesos por clase, métricas por enfermedad y recopilación de más casos cuando fueran insuficientes. | Se añaden revisión de positivos por partición, restricciones al remuestreo y deshabilitación de salidas sin evidencia suficiente. | Hacer explícito cómo se actuará ante la escasez de datos. |
| Evaluación | Precisión y sensibilidad por enfermedad, con criterios acordados previamente. | Se amplían las métricas, calibración, intervalos de confianza, subgrupos y protocolo de prueba independiente. | Evaluar limitaciones e incertidumbre además de resultados promedio. |
| Registro y aprobación | Registro de una versión aprobada. | Se especifican evidencia técnica y clínica, ficha del modelo, transformaciones, etiquetas y umbrales registrados. | Documentar por qué una versión puede utilizarse. |
| Pruebas e integración continua | No se detallaba un flujo automatizado de pruebas. | Pull requests, protección de rama y pruebas unitarias y de integración con GitHub Actions y pytest. | Detectar errores de software antes de integrar cambios. |
| Empaquetado y entrega | Docker y despliegue como servicio. | Imágenes privadas en GHCR, identificación por digest, entorno de pruebas y aprobación de entrega. | Desplegar versiones verificadas y recuperables. |
| Acceso del médico | Servicio descrito de forma general. | Alternativas de ejecución local y servicio en Azure Container Apps con autenticación. | Responder a las posibilidades de uso local o en la nube. |
| Monitoreo | Errores, latencia, cambios de entradas y comparación con diagnósticos confirmados. | Se separan servicio, datos y modelo; se detallan herramientas, ventanas de alerta, responsables y registros protegidos. | Convertir el seguimiento general en un proceso operativo. |
| Reentrenamiento | Revisión previa y nueva evaluación antes de sustituir el modelo. | Se mantienen esas condiciones y se añade orquestación con Azure Machine Learning Pipelines y comparación con la versión vigente. | Coordinar y rastrear las actualizaciones. |
| Recuperación | No se detallaba un procedimiento de recuperación. | Restauración de una imagen anterior por digest o suspensión si no existe una versión segura. | Contar con una respuesta definida ante fallas. |
| Diagrama | Representación de los bloques generales del pipeline. | Imagen con nueve grupos de actividades, tecnologías y notas de retroalimentación y controles. | Mejorar la lectura y mantener coherencia con las once etapas descritas en el README. |
| Viabilidad | Descripción general de la solución. | Se explicitan condiciones de datos, recursos, permisos, costos y responsables. | Identificar qué debe verificarse antes de implementar. |

### Decisiones conservadas

- Uso de datos autorizados y diagnósticos confirmados.
- Separación de conjuntos por paciente.
- Regresión logística como referencia y comparación con bosque aleatorio.
- Tratamiento del desbalance y evaluación por enfermedad.
- Restricción de uso cuando los casos disponibles sean insuficientes.
- Empaquetado mediante Docker.
- Revisión de alertas antes de decidir un reentrenamiento.
- Evaluación y aprobación de nuevas versiones antes de desplegarlas.

### Documentación incorporada

- README con problema, objetivo, alcance y supuestos.
- Descripción detallada de las etapas del pipeline.
- Tecnologías y justificación de su elección.
- Alternativas de despliegue local y en la nube.
- Diagrama general como imagen.
- Registro de cambios respecto a la propuesta original.

## Versión 1.0 — Propuesta de la entrega 1

Propuesta inicial del proceso de extremo a extremo, estructurada en diseño y preparación, desarrollo del modelo, y despliegue y seguimiento.

Esta versión constituye el punto de partida de la reestructuración.
