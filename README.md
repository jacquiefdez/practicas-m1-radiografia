
# practicas-m1-radiografia

# J²E Sport Intelligence — Big Data aplicado al rendimiento deportivo

J²E Sport Intelligence es una empresa ficticia que propone una solución basada en visión artificial, Big Data y Business Intelligence para el Centro de Alto Rendimiento (CAR) de Sant Cugat, una organización real especializada en la preparación de deportistas de alto nivel.

El objetivo es complementar los sistemas de medición existentes mediante la captura automatizada y continua de datos durante los entrenamientos, facilitando la toma de decisiones de los entrenadores y el seguimiento de la evolución de los deportistas.

## 1. Problema

| Pregunta | Respuesta |
|---|---|
| ¿Qué organización es y a qué se dedica? | **J²E Sport Intelligence** es una empresa ficticia especializada en la aplicación de visión artificial y análisis de datos al rendimiento deportivo. Su propuesta se dirige al **Centro de Alto Rendimiento (CAR) de Sant Cugat**, una organización pública dedicada a la preparación y mejora del rendimiento de deportistas de alto nivel. |
| ¿Qué decisión o qué problema quiere resolver con los datos? | Automatizar la captura y el análisis de métricas deportivas durante los entrenamientos habituales. El objetivo es disponer de información durante las sesiones, detectar posibles cambios asociados a la fatiga, analizar la evolución histórica de cada deportista y proporcionar información objetiva para que los entrenadores puedan ajustar los planes de entrenamiento. |
| ¿Qué pasaba antes, sin Big Data? | Tradicionalmente, parte del análisis deportivo se realizaba mediante observación directa, revisión manual de grabaciones y pruebas biomecánicas específicas. Actualmente, el CAR dispone de tecnologías avanzadas, como sistemas de análisis 3D, cámaras infrarrojas y plataformas de fuerza, y realiza mediciones tanto en laboratorio como en condiciones reales de entrenamiento. Nuestra propuesta busca complementar estas capacidades mediante la automatización y el seguimiento sistemático de los entrenamientos. |

### Antecedente real: FlexoSkiBoots II

El CAR ha participado en el proyecto FlexoSkiBoots II, orientado al desarrollo de botas de esquí inteligentes que incorporan sensores para analizar la carga acumulada y la técnica deportiva.

J²E Sport Intelligence comparte esta línea de innovación, pero propone obtener métricas de movimiento mediante cámaras externas, sin necesidad de colocar sensores o dispositivos adicionales en el deportista.

Fuente: [CAR — Proyecto FlexoSkiBoots II](https://www.car.edu/es/innovacion-e-investigacion/proyecto-flexoskiboots-2/).

## 2. Datos

| Pregunta | Respuesta |
|---|---|
| ¿Qué datos usa y de qué fuentes salen? | Grabaciones de vídeo procedentes de cámaras fijas instaladas en las zonas de entrenamiento. Mediante algoritmos de visión artificial se generan metadatos sobre la posición, trayectoria, velocidad, distancia recorrida y características del movimiento de los deportistas. También se incorporan datos de contexto, como la fecha, la sesión, la disciplina deportiva y la serie de entrenamiento. |
| ¿De qué familia es cada uno: estructurado, semiestructurado o no estructurado? | **No estructurados:** grabaciones de vídeo e imágenes obtenidas mediante cámaras. <br><br> **Semiestructurados:** metadatos generados mediante algoritmos de visión artificial, representados en formatos como JSON. <br><br> **Estructurados:** métricas procesadas y normalizadas, almacenadas en tablas, bases de datos relacionales o archivos CSV para su posterior análisis. |
| ¿Cuáles de las 5 V pesan más en este caso y por qué? | Las más relevantes son el **volumen**, debido a la cantidad de vídeo generado; la **velocidad**, por la necesidad de procesar información durante el entrenamiento; y el **valor**, por su utilidad para mejorar la toma de decisiones. También son importantes la variedad de formatos y la veracidad de las métricas obtenidas. |

### Las 5 V del Big Data

| Dimensión | Aplicación al caso |
|---|---|
| **Volumen** | Las cámaras generan grandes cantidades de vídeo durante cada jornada de entrenamiento. |
| **Velocidad** | Los datos se generan continuamente y deben procesarse con suficiente rapidez para detectar cambios durante las sesiones. |
| **Variedad** | Se combinan vídeos, imágenes, metadatos JSON, tablas estructuradas y datos de contexto deportivo. |
| **Veracidad** | Es necesario garantizar la fiabilidad de las mediciones, teniendo en cuenta la iluminación, los ángulos de las cámaras, las oclusiones y los posibles errores de detección. |
| **Valor** | Los datos permiten analizar el rendimiento, detectar posibles señales de fatiga, personalizar los entrenamientos y reducir el tiempo dedicado a revisar grabaciones. |

### Estimación del volumen de datos

Para un proyecto piloto en una pista de atletismo, planteamos los siguientes supuestos:

- 8 cámaras.
- Tasa de bits de 4 Mbps por cámara.
- 4 horas de grabación diaria.
- 240 días de entrenamiento al año.

| Concepto | Cálculo | Resultado |
|---|---|---|
| Velocidad por cámara | 4 Mbps / 8 | 0,5 MB/s |
| Velocidad total | 0,5 MB/s × 8 cámaras | 4 MB/s |
| Volumen por hora | 4 MB/s × 3.600 segundos | 14,4 GB |
| Volumen diario | 14,4 GB × 4 horas | 57,6 GB |
| Volumen anual | 57,6 GB × 240 días | 13,82 TB |

Por tanto, el sistema generaría aproximadamente **58 GB de vídeo al día y 14 TB al año**, antes de aplicar políticas de eliminación, compresión adicional o almacenamiento selectivo.

Estas cifras son estimaciones propias y no corresponden a datos reales del CAR.

Como referencia externa se ha identificado **SportsMOT**, un conjunto de datos de investigación orientado al seguimiento de deportistas mediante visión artificial, con vídeos de baloncesto, fútbol y voleibol.

Fuente: [SportsMOT — Hugging Face](https://huggingface.co/datasets/MCG-NJU/SportsMOT).

## 3. Tecnología

| Pregunta | Respuesta |
|---|---|
| ¿Qué capas del ecosistema intervienen: fuentes, ingesta, almacenamiento, procesamiento y análisis? | Intervienen todas las capas principales del ecosistema Big Data. <br><br> **Fuentes:** cámaras instaladas en las zonas de entrenamiento. <br><br> **Ingesta:** recepción de vídeo y metadatos generados mediante visión artificial. <br><br> **Almacenamiento:** conservación selectiva de vídeos, metadatos y métricas históricas. <br><br> **Procesamiento:** detección, seguimiento, limpieza, transformación y agregación de datos. <br><br> **Análisis:** identificación de patrones deportivos y evolución del rendimiento. <br><br> **Visualización:** representación de indicadores y alertas mediante cuadros de mando. |
| ¿Qué herramientas o plataformas usa, si se sabe? Si no se sabe, ¿cuáles serían razonables? | Para J²E Sport Intelligence se propone una arquitectura tecnológica escalable basada en herramientas de visión artificial, procesamiento de datos y Business Intelligence. La arquitectura descrita es una propuesta propia y no representa necesariamente la infraestructura tecnológica actual del CAR. |

### Arquitectura tecnológica propuesta

| Herramienta | Función |
|---|---|
| **Cámaras CCTV/IP** | Captura de vídeo durante los entrenamientos. |
| **YOLO11** | Detección de deportistas y estimación de pose mediante modelos de visión artificial. |
| **Python** | Seguimiento de deportistas, calibración, cálculo de métricas y transformación de datos. |
| **Apache Kafka** | Ingesta y transmisión de metadatos en tiempo real en una arquitectura distribuida. |
| **Apache Hadoop HDFS** | Almacenamiento distribuido de vídeos y datos históricos cuando el volumen lo justifique. |
| **MongoDB** | Almacenamiento de metadatos semiestructurados en documentos JSON. |
| **Apache Spark** | Procesamiento distribuido, transformación y agregación de grandes volúmenes de datos. |
| **Apache Hive** | Consultas SQL sobre datos históricos almacenados en HDFS. |
| **Microsoft Power BI** | Visualización de indicadores de rendimiento deportivo, tendencias históricas y resultados de los entrenamientos. |

### Flujo del dato

Cámaras → Visión artificial → Ingesta → Almacenamiento → Procesamiento → Análisis → Visualización → Decisión del entrenador.

YOLO11 permite detectar deportistas y estimar posiciones corporales, pero es necesario complementarlo con algoritmos de seguimiento y calibración de cámaras para calcular correctamente métricas como la velocidad, la distancia o la longitud de zancada.

### Arquitectura del piloto frente a una solución escalable

Para el piloto inicial no consideramos necesario implementar desde el primer momento toda la infraestructura distribuida del ecosistema Hadoop.

- **Fase piloto:** cámaras, servidor con capacidad de procesamiento de vídeo, Python, almacenamiento local o en la nube, base de datos y Power BI.
- **Fase de expansión:** incorporación de tecnologías como Kafka, Spark y HDFS cuando el número de cámaras, centros deportivos y volumen de datos justifique su utilización.

La selección tecnológica debe responder a las necesidades reales del proyecto, evitando una arquitectura innecesariamente compleja.

También será necesario revisar las condiciones de las licencias. Ultralytics ofrece YOLO11 bajo licencia AGPL-3.0 y alternativas comerciales. Por su parte, SportsMOT se publica bajo una licencia CC BY-NC 4.0, que restringe su uso comercial.

## 4. Análisis

### ¿Qué tipo de análisis es: descriptivo, diagnóstico, predictivo o prescriptivo?

La solución contempla diferentes niveles de análisis:

| Tipo de análisis | Pregunta que responde | Ejemplo de aplicación |
|---|---|---|
| **Descriptivo** | ¿Qué ha ocurrido? | Medir la velocidad, la distancia recorrida, el número de series y la longitud de zancada de un deportista. |
| **Diagnóstico** | ¿Por qué ha ocurrido? | Comparar las métricas de diferentes series y analizar si una disminución del rendimiento puede estar relacionada con la fatiga u otros factores. |
| **Predictivo** | ¿Qué podría ocurrir? | Utilizar datos históricos para identificar patrones que puedan anticipar situaciones de fatiga o posibles riesgos de sobrecarga. |
| **Prescriptivo** | ¿Qué deberíamos hacer? | Sugerir al entrenador la revisión de la carga, los descansos o la planificación de las sesiones, siempre bajo supervisión profesional. |

En una primera fase, el proyecto se centrará principalmente en el análisis descriptivo y diagnóstico.

Los análisis predictivo y prescriptivo se incorporarían posteriormente, siempre que se disponga de suficientes datos históricos y modelos debidamente validados.

### ¿En qué peldaño de la escalera dato, información, conocimiento y decisión se crea el valor?

El valor se materializa principalmente en el peldaño de la **decisión**, aunque depende de todas las etapas anteriores.

| Peldaño | Ejemplo |
|---|---|
| **Dato** | Fotogramas de vídeo, posiciones corporales y coordenadas del deportista. |
| **Información** | Cálculo de velocidad, distancia y longitud de zancada. |
| **Conocimiento** | Identificación de cambios en el rendimiento respecto a series o entrenamientos anteriores. |
| **Decisión** | El entrenador valora la situación y decide si mantiene o modifica el entrenamiento. |

### Ejemplo práctico

Un velocista realiza seis series de entrenamiento. En la primera serie, su longitud media de zancada es de 200 cm. En la última, disminuye hasta los 186 cm.

El sistema detecta una reducción de 14 cm, equivalente al 7 %, que podría estar relacionada con la fatiga.

El entrenador dispone de esta información durante la sesión y puede contrastarla con otros indicadores y con el histórico del deportista antes de tomar una decisión.

Este ejemplo es ilustrativo y no procede de mediciones reales del CAR.

## 5. Valor

### ¿Qué gana la organización? ¿Y las personas?

**Para el CAR:**

- Complementar los sistemas existentes de análisis biomecánico.
- Automatizar parte del proceso de captura y análisis de métricas.
- Aprovechar mejor el tiempo de los profesionales.
- Disponer de un histórico de rendimiento deportivo.
- Facilitar la toma de decisiones basada en datos.
- Evaluar la posibilidad de extender la solución a diferentes disciplinas deportivas.

**Para los entrenadores:**

- Reducir el tiempo dedicado a la revisión manual de vídeos.
- Disponer de información objetiva durante los entrenamientos.
- Detectar posibles cambios en el rendimiento.
- Comparar sesiones y evaluar la efectividad de los planes de entrenamiento.
- Personalizar las cargas de trabajo según la evolución de cada deportista.

**Para los deportistas:**

- Recibir información más objetiva sobre su rendimiento.
- Mejorar su técnica deportiva.
- Identificar posibles señales de fatiga y sobrecarga.
- Beneficiarse de entrenamientos más personalizados.
- Entrenar sin necesidad de incorporar dispositivos adicionales.

### ¿Cómo se mide ese valor?

Se propone evaluar los resultados del proyecto mediante los siguientes indicadores:

| Indicador (KPI) | Objetivo |
|---|---|
| Tiempo dedicado a revisar vídeos | Reducir el trabajo manual de los profesionales. |
| Precisión de las métricas | Comparar los resultados del sistema con mediciones de referencia realizadas por especialistas. |
| Latencia de procesamiento | Medir el tiempo transcurrido entre la captura del movimiento y la disponibilidad de la información. |
| Evolución del rendimiento | Comparar indicadores deportivos entre sesiones equivalentes. |
| Tasa de lesiones por sobrecarga | Evaluar su evolución por cada 1.000 horas de entrenamiento, considerando otros factores que puedan influir. |
| Coste operativo del sistema | Evaluar los costes de infraestructura, licencias, almacenamiento y mantenimiento. |
| Satisfacción de entrenadores y deportistas | Medir la utilidad percibida y el nivel de adopción de la solución. |

### Evidencia científica

Un estudio publicado por Jacobsson et al. (2013), realizado con 292 atletas de élite de Suecia durante 52 semanas, obtuvo los siguientes resultados:

- El 68 % de los atletas sufrió alguna lesión.
- El 96 % de las lesiones registradas estuvo asociado a mecanismos no traumáticos, relacionados con la sobrecarga.
- El 51 % de las lesiones implicó más de tres semanas de ausencia del entrenamiento normal.

Estos resultados muestran la relevancia de estudiar las cargas de entrenamiento y las lesiones asociadas a la práctica deportiva.

No demuestran que la solución propuesta pueda reducir por sí sola el número de lesiones. Este beneficio deberá evaluarse y validarse mediante estudios específicos.

Fuente: [Jacobsson et al. — Injury patterns in Swedish elite athletics](https://pubmed.ncbi.nlm.nih.gov/23543425/).

### Estimación del valor económico

Se plantea un escenario hipotético de reducción del tiempo dedicado a la revisión manual de grabaciones.

Supuestos:

- 4 técnicos deportivos.
- 30 minutos de trabajo liberado por técnico y día.
- 220 jornadas laborales al año.
- Coste estimado de 30 euros por hora de trabajo.

Cálculo:

- 4 técnicos × 0,5 horas × 220 días = **440 horas anuales liberadas**.
- 440 horas × 30 euros/hora = **13.200 euros anuales**.

Esta cifra representa el valor económico estimado del tiempo de trabajo liberado, no un ahorro económico neto.

Para calcular el retorno de la inversión (ROI), sería necesario considerar también los costes de cámaras, infraestructura, licencias, desarrollo y mantenimiento.

## 6. Riesgos

### ¿Hay datos personales? ¿Alguno de categoría especial?

Sí. Las imágenes y grabaciones de deportistas identificados o identificables constituyen datos personales.

Sin embargo, las imágenes no son automáticamente datos de categoría especial según el RGPD.

Podrían tratarse datos de categoría especial si:

- Se utilizan datos biométricos con la finalidad de identificar de manera unívoca a una persona.
- Se procesan datos relativos a la salud de los deportistas, como información sobre lesiones o determinadas condiciones físicas.

La solución propuesta no utilizará reconocimiento facial ni reconocimiento de emociones.

Se asignarán identificadores seudonimizados a los deportistas siempre que sea posible, limitando el acceso a su identidad a los profesionales autorizados.

### ¿Qué principios del RGPD son más importantes en este caso?

| Principio | Aplicación al proyecto |
|---|---|
| **Licitud, lealtad y transparencia** | Establecer una base jurídica adecuada e informar a los deportistas sobre los datos recopilados, su finalidad y su utilización. |
| **Limitación de la finalidad** | Utilizar los datos exclusivamente para las finalidades deportivas previamente definidas. |
| **Minimización de datos** | Recopilar únicamente la información necesaria para calcular las métricas deportivas. |
| **Exactitud** | Garantizar que las métricas sean suficientemente fiables y corregir posibles errores. |
| **Limitación del plazo de conservación** | Definir periodos de conservación y eliminar las grabaciones cuando ya no sean necesarias. |
| **Integridad y confidencialidad** | Proteger los datos mediante controles de acceso, cifrado y medidas de seguridad. |
| **Responsabilidad proactiva** | Documentar las decisiones adoptadas, evaluar los riesgos y demostrar el cumplimiento de la normativa. |

Por las características del proyecto, será necesario evaluar la obligación de realizar una Evaluación de Impacto relativa a la Protección de Datos (EIPD) antes de su implantación y establecer las garantías correspondientes.

No se instalarán cámaras en vestuarios, baños ni otros espacios privados.

Fuente: [Reglamento General de Protección de Datos — Reglamento (UE) 2016/679](https://eur-lex.europa.eu/eli/reg/2016/679/oj?locale=es).

### ¿Puede haber sesgos? ¿A quién podrían perjudicar?

Sí. Los modelos de visión artificial pueden presentar sesgos derivados de los datos utilizados para su entrenamiento y de las condiciones en las que se aplican.

Por ejemplo, un modelo entrenado con vídeos de SportsMOT, que incluye disciplinas como fútbol, baloncesto y voleibol, podría presentar limitaciones al utilizarse en una pista de atletismo con características diferentes.

Los principales factores de riesgo son:

- Diferentes condiciones de iluminación.
- Ángulos y distancias de las cámaras.
- Diferencias de edad, sexo y características físicas de los deportistas.
- Diversidad de disciplinas y técnicas deportivas.
- Oclusiones entre deportistas.
- Errores en el seguimiento de una misma persona.

Estos sesgos podrían perjudicar a los deportistas mediante evaluaciones incorrectas de su rendimiento y afectar negativamente a las decisiones de los entrenadores.

Para reducir estos riesgos, será necesario validar los modelos con datos representativos del entorno real, evaluar su precisión en diferentes condiciones y contrastar sus resultados con mediciones realizadas por especialistas.

### ¿Qué pasa si el sistema se equivoca?

Un error del sistema podría generar consecuencias como:

- No detectar cambios asociados a la fatiga o a una posible sobrecarga.
- Generar alertas incorrectas.
- Recomendar cambios injustificados en las cargas de entrenamiento.
- Proporcionar evaluaciones incorrectas del rendimiento.
- Confundir a dos deportistas y asociar métricas a la persona equivocada.

Por este motivo, el sistema se plantea como una herramienta de apoyo a la decisión y no como un sustituto del criterio profesional.

**La decisión final sobre el entrenamiento corresponderá siempre al entrenador y, cuando proceda, al personal sanitario especializado.**

## 7. Conclusión y recomendación

J²E Sport Intelligence propone complementar los sistemas actuales de análisis deportivo del CAR mediante una solución que permita transformar grabaciones de vídeo en métricas útiles para la toma de decisiones.

El valor diferencial de la propuesta se basa en tres pilares:

- **Automatización:** generación de métricas sin necesidad de analizar manualmente todas las grabaciones.
- **Inmediatez:** disponibilidad de información durante el entrenamiento.
- **Evolución:** análisis histórico del rendimiento de cada deportista.

La propuesta no pretende sustituir los sistemas de biomecánica existentes, sino complementar sus capacidades y evaluar nuevas oportunidades de seguimiento deportivo.

### Propuesta de proyecto piloto

Se propone realizar un piloto de **tres meses**, inicialmente en la disciplina de atletismo.

1. Definir las métricas deportivas y el alcance del piloto.
2. Instalar y calibrar las cámaras en la zona de entrenamiento.
3. Recopilar y procesar las grabaciones.
4. Validar las métricas obtenidas con especialistas en biomecánica.
5. Evaluar los resultados mediante indicadores de precisión, tiempo, utilidad y coste.
6. Decidir si la solución debe ampliarse, modificarse o descartarse.

La ampliación a otros deportes o centros estará condicionada a que el piloto demuestre un valor diferencial respecto a las soluciones existentes y cumpla los requisitos técnicos, económicos, éticos y de protección de datos.

**Nuestra finalidad no es vigilar a los deportistas, sino medir su rendimiento para ayudarles a entrenar mejor.**

## 8. Fuentes y referencias

- [CAR de Sant Cugat — Unidad de Ciencias, Medicina y Tecnología](https://www.car.edu/es/servicios-a-los-deportistas/unidad-de-ciencias-medicina-y-tecnologia/).
- [CAR de Sant Cugat — Proyecto FlexoSkiBoots II](https://www.car.edu/es/innovacion-e-investigacion/proyecto-flexoskiboots-2/).
- [SportsMOT — Dataset en Hugging Face](https://huggingface.co/datasets/MCG-NJU/SportsMOT).
- [Cui et al. (2023) — SportsMOT: A Large Multi-Object Tracking Dataset in Multiple Sports Scenes](https://arxiv.org/abs/2304.05170).
- [Ultralytics — Documentación de YOLO11](https://docs.ultralytics.com/models/yolo11/).
- [Ultralytics — Licencias](https://www.ultralytics.com/license).
- [Jacobsson et al. (2013) — Injury patterns in Swedish elite athletics: annual incidence, injury types and risk factors](https://pubmed.ncbi.nlm.nih.gov/23543425/).
- [Reglamento (UE) 2016/679 — Reglamento General de Protección de Datos](https://eur-lex.europa.eu/eli/reg/2016/679/oj?locale=es).

### Nota sobre el alcance del caso

J²E Sport Intelligence es una empresa ficticia creada con fines académicos. El CAR de Sant Cugat y el proyecto FlexoSkiBoots II son reales.

La arquitectura tecnológica, el proyecto piloto, los ejemplos de rendimiento y las estimaciones de volumen y valor económico son propuestas propias del grupo y no representan resultados reales de una implantación en el CAR.


#Reflexión individual
2 estrellas: Compartí la información resumida y clara. Al grano.
Un deseo: Más precisión al compartir los datos o fuente de la información.
