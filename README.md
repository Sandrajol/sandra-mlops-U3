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


### 5.7. Registro y empaquetado del modelo aprobado

**Responsables:** ciencia de datos y equipo de MLOps.

Cada candidato aprobado se registrará con un identificador de versión. Se conservarán:

- El modelo y las transformaciones de entrada.
- Las enfermedades habilitadas y el orden de sus etiquetas.
- Los umbrales de decisión por enfermedad.
- El esquema de entrada y salida.
- Las versiones de los datos, código y dependencias.
- Las métricas, limitaciones y aprobaciones técnica y clínica.

**Tecnologías:** MLflow Model Registry para registrar versiones; Docker para empaquetar el servicio; GitHub Container Registry (GHCR) para almacenar las imágenes.

MLflow se alojará en un entorno privado con autenticación, una base de datos PostgreSQL para metadatos y almacenamiento privado para artefactos. Sus permisos limitarán quién puede registrar o promover versiones.

La imagen Docker incluirá la aplicación, las dependencias y una versión concreta del modelo. Se identificará mediante una etiqueta de versión y su digest. No se utilizará únicamente una etiqueta mutable como `latest` para decidir qué versión desplegar.

Las imágenes que incorporen modelos derivados de datos clínicos se mantendrán privadas y sujetas a la revisión institucional correspondiente.

**Justificación:** el registro conecta cada modelo con su evidencia de evaluación. El contenedor permite distribuir el mismo entorno probado y recuperar una versión anterior.

**Salida:** modelo registrado e imagen identificable y reproducible.

### 5.8. Integración continua y pruebas automatizadas

**Responsable:** equipo de desarrollo y MLOps.

Los cambios se realizarán en ramas y se integrarán mediante pull requests. La rama principal estará protegida y exigirá que las comprobaciones obligatorias finalicen correctamente.

**Tecnologías:** GitHub, GitHub Actions y pytest.

Ante cada pull request se ejecutarán:

1. Pruebas unitarias de validación de entradas y transformaciones.
2. Pruebas de compatibilidad entre el esquema de datos y el modelo.
3. Pruebas de la API y de sus respuestas ante entradas inválidas.
4. Pruebas de integración para comprobar que la aplicación carga el modelo y genera una salida con las etiquetas y versiones esperadas.
5. Construcción de la imagen Docker y prueba básica de funcionamiento.

Las pruebas utilizarán ejemplos sintéticos sin información de pacientes. Las comprobaciones con datos clínicos se ejecutarán en infraestructura privada autorizada, mediante procesos separados de los ejecutores públicos.

Cuando una comprobación obligatoria falle, se bloqueará la integración hasta corregirla.

**Justificación:** las pruebas detectan errores de software antes de publicar una versión. Se mantienen separadas de la evaluación clínica del modelo, que requiere sus propios datos y criterios de aprobación.

**Salida:** cambio revisado, probado y apto para integrarse.

### 5.9. Entrega y despliegue controlado

**Responsables:** MLOps y responsable de aprobación.

Al integrar cambios en la rama principal, GitHub Actions repetirá las pruebas y construirá una imagen candidata. La imagen se publicará en GHCR y se desplegará primero en un entorno de pruebas.

Se comprobarán la carga del modelo, la respuesta de la API, la autenticación, la versión desplegada y el funcionamiento del registro de eventos.

La promoción al entorno de uso requerirá aprobación humana y evidencia de que tanto el software como el modelo cumplen los criterios correspondientes. La integración de código no provocará automáticamente la aprobación clínica ni el reentrenamiento.

#### Alternativa A: ejecución local

El médico utilizará una aplicación Flask empaquetada con Docker. El servicio se ejecutará mediante Gunicorn dentro del contenedor y se expondrá únicamente en la interfaz local del equipo.

La interfaz y el modelo funcionarán sin depender de una conexión permanente a la nube. La instalación local requerirá un equipo institucional autorizado, almacenamiento protegido y acceso limitado a sus usuarios.

La viabilidad se comprobará midiendo memoria, tamaño de la imagen y tiempo de respuesta en el equipo objetivo. Si los recursos son insuficientes, se utilizará la alternativa en la nube.

#### Alternativa B: servicio en la nube

La misma aplicación se desplegará en Azure Container Apps, con acceso HTTPS y autenticación mediante Microsoft Entra ID. El médico accederá desde una interfaz web y no necesitará instalar el modelo.

El servicio validará las entradas antes de ejecutar la inferencia. Las solicitudes inválidas se rechazarán con un mensaje claro.

La API devolverá las estimaciones de las enfermedades habilitadas, la versión del modelo y los avisos sobre sus limitaciones. Los casos fuera del alcance definido se identificarán mediante reglas explícitas; no se presupone que el modelo pueda detectar todas las situaciones desconocidas.

**Tecnologías:** Flask, Gunicorn, Docker, GHCR, Azure Container Apps y Microsoft Entra ID.

**Justificación:** Container Apps permite ejecutar el contenedor sin administrar directamente máquinas virtuales. Se reutiliza el empaquetado local y se evita introducir varias plataformas de nube para resolver el mismo problema.

Se configurarán recursos y límites de escalado según pruebas de carga. Si se permite escalar a cero, se medirá el efecto del arranque en frío; cuando no cumpla la latencia acordada, se mantendrá una réplica activa, considerando su costo.

La elección definitiva entre ejecución local y nube dependerá de recursos, conectividad, permisos y costos de la institución.

**Salida:** versión verificada y accesible para los usuarios autorizados.

### 5.10. Monitoreo del servicio, los datos y el modelo

**Responsables:** MLOps, ciencia de datos y equipo médico.

El monitoreo cubrirá tres niveles:

| Nivel | Qué se supervisará | Acción ante una alerta |
|---|---|---|
| Servicio | Disponibilidad, errores, latencia y consumo de recursos. | Revisar infraestructura, configuración y aplicación. |
| Datos | Valores faltantes, entradas inválidas y cambios en la distribución de variables. | Investigar cambios en la fuente o en la población atendida. |
| Modelo | Sensibilidad, precisión y otras métricas por enfermedad cuando se obtengan diagnósticos confirmados. | Revisar el desempeño con el equipo médico y decidir si corresponde restringir, retirar o actualizar una versión. |

Los cambios en los datos de entrada no demuestran por sí solos una pérdida de desempeño. El desempeño clínico se evaluará cuando existan etiquetas confirmadas y suficientes casos.

**Tecnologías:** Azure Monitor y Log Analytics para el servicio en la nube; tareas programadas en Python y reportes de Evidently para comparar distribuciones y revisar desempeño.

En instalaciones locales se generarán registros y reportes protegidos dentro del entorno institucional. Su transferencia requerirá autorización y un canal seguro.

Se registrarán identificador de solicitud, fecha, versión del modelo, estado y tiempo de respuesta. Los registros operativos no incluirán nombres ni texto clínico libre.

Cuando sea necesario conservar entradas, predicciones y diagnósticos para evaluar el modelo, se almacenarán por separado en un repositorio clínico restringido, con identificadores seudónimos y una política de conservación.

Los umbrales de alerta se acordarán antes de habilitar el servicio. Se documentarán la métrica, el valor que activa la alerta, la ventana temporal, el mínimo de observaciones y el responsable de atenderla.

**Justificación:** separar fallas del servicio, cambios en los datos y errores del modelo permite investigar la causa antes de tomar medidas.

**Salida:** paneles, reportes y alertas con responsables definidos.

### 5.11. Reentrenamiento, actualización y recuperación

**Responsables:** ciencia de datos, MLOps y equipo médico.

El reentrenamiento podrá proponerse ante:

- Nuevos datos autorizados con diagnósticos confirmados.
- Deterioro de métricas que incumpla los criterios establecidos.
- Cambios relevantes en la población o en las fuentes de datos.
- Incorporación de nuevas enfermedades, previa revisión del alcance.

Una alerta abrirá una revisión; no sustituirá automáticamente el modelo.

El proceso de actualización volverá a las etapas de validación de datos, preparación, entrenamiento y evaluación. El candidato se comparará con la versión vigente y requerirá nuevas aprobaciones antes de desplegarse.

**Tecnologías:** DVC para reconstruir datos, MLflow para comparar versiones y Azure Machine Learning Pipelines para ejecutar las etapas de entrenamiento como trabajos conectados y trazables.

Las ejecuciones de entrenamiento se realizarán en infraestructura privada autorizada. GitHub Actions coordinará las comprobaciones de software y la entrega del servicio; Azure Machine Learning Pipelines coordinará los trabajos con datos clínicos.

Para autenticar la automatización con Azure se utilizará identidad federada mediante OpenID Connect, con permisos mínimos, evitando almacenar credenciales permanentes en el repositorio.

Si una versión desplegada presenta una falla, se podrá restaurar el digest de la imagen anterior y su configuración compatible. Antes del primer despliegue se ensayará este procedimiento en el entorno de pruebas.

Si no existe una versión anterior segura, se suspenderá el servicio y se informará a los usuarios autorizados.

**Justificación:** una actualización debe demostrar que mejora o mantiene el desempeño requerido. Conservar versiones permite recuperar el servicio ante errores.

**Salida:** nueva versión aprobada, continuidad de la versión vigente o retirada controlada del servicio.


## 6. Diagrama general del pipeline

**Figura 1. Pipeline propuesto para desarrollar, entregar y mantener el sistema de apoyo médico.**

![Diagrama general del pipeline de MLOps](diagrama_pipeline.png)

### 6.1. Cómo interpretar el diagrama

El flujo comienza con la definición del problema clínico y continúa con la obtención, validación y preparación de los datos. Los pacientes se mantienen separados entre entrenamiento, validación y prueba.

La suficiencia de datos se revisa por enfermedad. Las enfermedades sin evidencia suficiente quedan excluidas de las salidas habilitadas; el resto del pipeline puede continuar para las enfermedades que sí cumplan los requisitos.

Los candidatos deben superar una evaluación técnica y clínica antes de registrarse como modelos aprobados. Cuando se revisa un candidato después de evaluar sus resultados en prueba, se actualiza el protocolo para conservar una evaluación final independiente.

La integración y entrega del servicio incorporan pruebas de software, revisión mediante pull requests, construcción de una imagen identificable y verificación en un entorno de pruebas. Un modelo aprobado no evita que el software deba superar sus propias comprobaciones.

La modalidad local y la modalidad en la nube son alternativas de despliegue. No se requiere implementar ambas para utilizar la solución.

El monitoreo genera información para una revisión humana. Las alertas no activan automáticamente el reemplazo del modelo: el equipo decide si continúa operando, inicia una actualización, recupera una versión anterior o suspende el servicio.

### 6.2. Controles transversales

Durante todas las etapas se aplicarán:

- Acceso restringido a datos y artefactos sensibles.
- Trazabilidad de datos, código, configuración y modelos.
- Documentación de responsables, decisiones y limitaciones.
- Gestión de secretos fuera del código y del repositorio.
- Registro de evidencias de pruebas y aprobaciones.

GitHub Actions automatizará las pruebas y la entrega del software. Azure Machine Learning Pipelines coordinará los trabajos de datos y entrenamiento en infraestructura privada autorizada. Estas herramientas cumplen funciones diferentes dentro de la misma propuesta.

## 7. Tecnologías propuestas y justificación

La arquitectura utiliza Python como lenguaje principal y Azure como proveedor de nube de referencia. GitHub conserva el código y la documentación; los datos clínicos y los artefactos sensibles permanecen en entornos privados autorizados.

Estas tecnologías forman parte de la propuesta de implementación. Su inclusión no significa que estén instaladas o desplegadas en este repositorio.

| Etapa o necesidad | Tecnología | Función y justificación |
|---|---|---|
| Documentación y control de cambios | Markdown y GitHub | Conservar requisitos, decisiones y documentación junto al código. Las ramas y los pull requests permiten revisar los cambios. |
| Almacenamiento de datos | Azure Blob Storage privado | Separar datos originales, validados y preparados con acceso restringido y políticas de conservación. |
| Identidad y permisos | Microsoft Entra ID y Azure RBAC | Autenticar usuarios y servicios y asignar los permisos mínimos necesarios. |
| Procesamiento y calidad | Python, pandas y Pandera | Preparar datos tabulares y comprobar esquemas, tipos, rangos y reglas de calidad. |
| Versionado de datos | DVC con almacenamiento remoto privado | Identificar y reconstruir los conjuntos utilizados sin publicar datos clínicos en GitHub. |
| Transformaciones y modelos | scikit-learn | Construir pipelines de preparación y comparar regresión logística y bosque aleatorio mediante un clasificador por enfermedad. |
| Experimentos y registro de modelos | MLflow Tracking y Model Registry | Relacionar modelos con parámetros, métricas, datos, código y evidencias de aprobación. |
| Persistencia de MLflow | PostgreSQL y almacenamiento privado de artefactos | Conservar los metadatos de los experimentos y los archivos de los modelos de forma separada y controlada. |
| Orquestación del entrenamiento | Azure Machine Learning Pipelines | Conectar los trabajos de validación, preparación, entrenamiento y evaluación con entradas y salidas identificables. |
| Pruebas de software | pytest | Verificar validaciones, transformaciones, API e integración con el modelo. |
| Integración y entrega continuas | GitHub Actions | Ejecutar comprobaciones ante pull requests y automatizar la construcción y entrega del servicio. |
| Empaquetado | Docker | Distribuir aplicación, dependencias y modelo en un entorno consistente. |
| Registro de imágenes | GitHub Container Registry privado | Conservar imágenes por versión y digest para desplegar y recuperar versiones concretas. |
| Interfaz e inferencia | Flask y Gunicorn | Reutilizar la base de la aplicación anterior y atender solicitudes mediante un servidor WSGI. |
| Despliegue en la nube | Azure Container Apps | Ejecutar el contenedor con recursos y escalado configurables sin administrar directamente máquinas virtuales. |
| Observabilidad del servicio | Azure Monitor y Log Analytics | Consultar errores, latencia, disponibilidad y consumo de recursos del despliegue en Azure. |
| Seguimiento de datos y desempeño | Python y Evidently | Generar reportes sobre distribuciones y métricas cuando existan diagnósticos confirmados suficientes. |
| Autenticación de automatizaciones | OpenID Connect e identidad federada | Permitir el acceso de GitHub Actions a Azure con permisos limitados y sin credenciales permanentes en el repositorio. |

### 7.1. Arquitectura inicial y crecimiento

Se propone comenzar con datos tabulares y procesamiento por lotes para el entrenamiento. La aplicación realizará inferencias cuando el médico envíe una solicitud.

No se incorpora inicialmente Spark porque todavía no existe evidencia de un volumen de datos que requiera procesamiento distribuido. Si las mediciones muestran que el procesamiento elegido resulta insuficiente, se revisará esta decisión.

Se propone una aplicación modular, sin dividirla inicialmente en múltiples microservicios, para reducir los componentes que deben desplegarse y mantenerse.

Se escoge Azure Container Apps para reutilizar la imagen Docker. La alternativa local permite ejecutar esa misma aplicación en un equipo autorizado, siempre que disponga de recursos suficientes.

GitHub Actions coordina las pruebas y la entrega del software. Azure Machine Learning Pipelines coordina los trabajos de entrenamiento con datos clínicos en infraestructura privada autorizada.

### 7.2. Condiciones de viabilidad

Antes de implementar la propuesta se deberán comprobar:

- Disponibilidad de datos autorizados y etiquetas confiables.
- Cantidad suficiente de casos por enfermedad.
- Acceso institucional a los servicios privados necesarios.
- Permisos para descargar las imágenes privadas desde el entorno de despliegue.
- Memoria, almacenamiento y latencia en el equipo local o en la nube.
- Presupuesto de cómputo, almacenamiento, monitoreo y transferencia de datos.
- Disponibilidad de responsables para revisar alertas y aprobar cambios.

Si estas condiciones no se cumplen, se ajustará el alcance antes de habilitar el sistema.

La automatización reducirá tareas repetitivas. Las decisiones clínicas, la aprobación de modelos y la promoción al entorno de uso conservarán revisión humana.

## 8. Registro de cambios

La comparación entre el pipeline original de la entrega 1 y la propuesta reestructurada se encuentra en [CHANGELOG.md](CHANGELOG.md).

El registro identifica las decisiones conservadas, los aspectos ampliados y las nuevas prácticas de MLOps incorporadas.

## 9. Documentos del repositorio

| Archivo | Contenido |
|---|---|
| [README.md](README.md) | Propuesta del pipeline, supuestos, etapas, tecnologías y justificaciones. |
| [diagrama_pipeline.png](diagrama_pipeline.png) | Diagrama general del proceso. |
| [CHANGELOG.md](CHANGELOG.md) | Comparación entre la propuesta original y la reestructurada. |

## 10. Propuesta original

Esta entrega toma como punto de partida el [pipeline presentado en la entrega 1](https://github.com/Sandrajol/mlops-entrega-1/blob/main/pipeline.md).
