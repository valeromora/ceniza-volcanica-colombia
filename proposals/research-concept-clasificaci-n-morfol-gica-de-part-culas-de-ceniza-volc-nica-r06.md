<!-- proposal-workspace:artifact:v1 -->
# Clasificación morfológica de partículas de ceniza volcánica en Colombia mediante inteligencia artificial

## Planteamiento y alcance del proyecto

Clasificación morfológica de partículas de ceniza volcánica en Colombia mediante inteligencia artificial. Planteamiento y alcance del proyecto. La propuesta integra morfometría, aprendizaje automático y transferencia educativa para apoyar la caracterización de cenizas colombianas mediante una base de datos curada, una tarea de clasificación científicamente definida, validación independiente y una herramienta abierta.

## Paper Guide Reference

### guidance/paper-guide/project-brief/project-brief.md

# Proyecto: clasificación morfológica de partículas de ceniza volcánica en Colombia

## Objetivo general propuesto

Contribuir a la caracterización y comprensión de la ceniza volcánica en Colombia mediante la integración de análisis morfológico e inteligencia artificial, generando una base de datos, un modelo de clasificación y una herramienta educativa de acceso abierto para comunidades e instituciones en zonas expuestas a la amenaza volcánica.

## Objetivos específicos propuestos

1. Construir, curar y estandarizar una base de datos multifuente que integre repositorios abiertos internacionales y muestras colombianas disponibles, sin presuponer que estas últimas serán numerosas. Mantener trazabilidad desde cada imagen y partícula hasta su muestra, fase y evento mediante identificadores de fuente/procedencia, volcán, intervalo temporal cuando esté disponible, modalidad y protocolo de adquisición, procesamiento y segmentación, licencia, esquema y fuente de etiqueta, evidencia volcanológica, comparabilidad y revisión experta. Definir criterios previos de inclusión y armonización; las fuentes que solo ofrezcan clases de componentes o formas podrán apoyar segmentación, morfometría y baselines, pero no generar etiquetas de mecanismo sin evidencia independiente compatible.
2. Extraer y cuantificar descriptores morfométricos —circularidad, convexidad, redondez y vesicularidad solo cuando la modalidad permita medirla de forma defendible— mediante segmentación y análisis de forma. Usar fuentes abiertas compatibles para desarrollar y probar el flujo de imágenes, los descriptores y baselines; entrenar el clasificador primario de mecanismos únicamente con fases que tengan etiquetas volcanológicas independientes, trazables y compatibles. Las etiquetas de componentes o formas no se equipararán automáticamente a mecanismos. Las mediciones de partículas se agregarán por muestra hasta la fase. Evaluar con particiones agrupadas por fuente, muestra, evento y, cuando proceda, volcán, y reservar fases/eventos colombianos independientes para prueba si hay cantidad suficiente. Si la cobertura colombiana etiquetada no permite una prueba independiente estable, limitar la conclusión a factibilidad o transferencia exploratoria, informar la incertidumbre y no afirmar validación ni generalización nacional.
3. Desarrollar una herramienta de clasificación de acceso abierto y un módulo educativo para instituciones educativas y comunidades en zonas expuestas a la amenaza volcánica, y evaluar su usabilidad y utilidad para la transferencia de conocimiento mediante un protocolo explícito, con criterios definidos antes de la evaluación.

## Pregunta orientadora

¿En qué medida una base curada que integre datos abiertos internacionales y muestras colombianas disponibles permite desarrollar un flujo reproducible de análisis morfométrico y, cuando existan suficientes etiquetas volcanológicas independientes y compatibles, clasificar el mecanismo de fragmentación por fase —magmático, freatomagmático o freático— y evaluar su transferencia a fases/eventos colombianos independientes; y cómo puede transferirse ese conocimiento mediante una herramienta abierta y comprensible para públicos educativos y comunitarios?

## Productos previstos

- Base de datos versionada con imágenes, máscaras de segmentación, metadatos, procedencia, licencias y criterios de inclusión/exclusión.
- Flujo reproducible de control de calidad, segmentación y extracción de descriptores.
- Modelo entrenado, documentado y evaluado con incertidumbre y métricas desagregadas.
- Herramienta abierta que comunique la predicción, su confianza, sus límites y que no sustituye la interpretación experta ni los sistemas oficiales de alerta.
- Módulo educativo y materiales de divulgación adaptables a docentes, estudiantes universitarias y comunidades campesinas.
- Productos académicos y técnicos de socialización.

## Decisiones científicas que deben cerrarse antes del entrenamiento

1. **Variable objetivo primaria.** Se fija como el mecanismo de fragmentación asociado a la fase eruptiva, con las categorías magmático, freatomagmático y freático cuando exista evidencia volcanológica independiente y trazable suficiente. La fase es la unidad primaria de predicción. Las fases mixtas o indeterminadas se conservan como tales y no se fuerzan a una clase. Si no es posible delimitar fases con evidencia suficiente, el evento se usa como unidad alternativa y se identifica explícitamente como tal. La fuente volcánica y el estilo eruptivo no son etiquetas equivalentes; podrán estudiarse como objetivos secundarios si los datos lo permiten.
2. **Unidad de independencia.** Separar entrenamiento, validación y prueba por muestra, evento eruptivo y, cuando sea pertinente, volcán; nunca repartir imágenes o partículas hermanas entre conjuntos. Usar validación cruzada agrupada y estratificada para evitar fuga de información.
3. **Comparabilidad y sesgo de selección.** Inventariar procedencia, licencia, modalidad, resolución, etiquetas y metadatos de cada fuente, y fijar criterios de inclusión/armonización antes del modelado. Distinguir expresamente clases de componentes, formas y mecanismos: las bases abiertas sin etiquetas de mecanismo por fase podrán apoyar el flujo de imágenes y la morfometría, pero no supervisar directamente el clasificador de mecanismos. Evaluar comparabilidad sin usar el conjunto colombiano reservado para prueba ni eliminar variación real relevante.
4. **Definición operacional de los descriptores.** Especificar ecuaciones, escala, resolución, modalidad de imagen, calibración y control de calidad. La vesicularidad no se infiere necesariamente del contorno 2D: debe definirse como una medición observable compatible con la modalidad de imagen o excluirse justificadamente.
5. **Evaluación del modelo.** Reportar matriz de confusión, precisión, exhaustividad y F1 por clase y macro, exactitud balanceada, calibración e intervalos de confianza. Comparar contra baselines simples y evaluar robustez por volcán, evento, instrumento y fuente de datos.
6. **Prueba independiente y viabilidad.** Reservar fases/eventos colombianos etiquetados de forma independiente para prueba final si su número y calidad permiten una estimación interpretable; congelarlos antes de selección de variables, hiperparámetros y umbrales. Si no existe cobertura suficiente, reportar la validación colombiana como exploratoria/de factibilidad y no afirmar generalización nacional ni desempeño definitivo.
7. **Evaluación educativa.** Propuesta inicial de método mixto: tareas de usabilidad y escala SUS para la herramienta; prueba breve pre/post sobre conceptos definidos para utilidad educativa; y entrevistas o preguntas abiertas para pertinencia y comprensión. Predefinir población, muestra, consentimiento, análisis y criterio de éxito.

La herramienta apoyará la caracterización y la educación; no será un predictor autónomo de amenaza ni reemplazará la interpretación experta o los sistemas oficiales de monitoreo y alerta. La inferencia primaria será por fase eruptiva; el evento se usará solo cuando la delimitación de fases no sea confiable y esa decisión quede justificada. La fase y el tiempo se registrarán como contexto y metadatos de trazabilidad, no como entradas del clasificador morfológico principal. Los casos mixtos o indeterminados conservarán esa condición y podrán quedar sin asignación concluyente.

### Cinco trabajos de referencia y su aporte

1. **White y Valentine (2016), *Magmatic versus phreatomagmatic fragmentation: Absence of evidence is not evidence of absence* (DOI: 10.1130/GES01337.1).** Advierte que forma, vesicularidad y enfriamiento no son criterios diagnósticos aislados, y que la ausencia de una señal de interacción agua-magma no prueba por sí sola un origen magmático. Sustenta etiquetas conservadoras, evidencia volcanológica positiva y la posibilidad de dejar casos indeterminados.
2. **Nurfiani y Bouvet de Maisonneuve, *Furthering the investigation of eruption styles through quantitative shape analyses of volcanic ash particles* (DOI: 10.1016/j.jvolgeores.2017.12.001).** Combina descriptores de forma con análisis fractal y compara cenizas de distintos estilos eruptivos; apoya evaluar conjuntamente varias señales morfométricas, pero no demuestra que una sola característica diagnostique un mecanismo ni valida un clasificador para volcanes colombianos.
3. **Martínez et al. (2020), *Morphometric analysis of volcanic ashes by digital holographic microscopy* (DOI: 10.31527/analesafa.2020.31.1.23).** Usa microscopía holográfica digital para caracterización 2D/3D y clasificación de cenizas argentinas según mecanismo (magmático/freatomagmático) y comportamiento (dúctil/frágil). Es un antecedente directamente relacionado con la pregunta, aunque sus seis muestras y contexto argentino no sustituyen una validación independiente por fase en Colombia.
4. **Benet et al. (2024), *Volcanic Ash Classification Through Machine Learning* (DOI: 10.1029/2023GC011224).** Compara XGBoost con atributos medidos y un Vision Transformer con imágenes para clasificar componentes de ceniza (p. ej., juvenil, lítico, cristal libre y material alterado). Sirve de precedente para el flujo de ML y evaluación; sus etiquetas son tipos de partícula, no mecanismos de fragmentación. Sus métricas no se trasladarán como benchmark de esta propuesta.
5. **Benet, Migadel y Costa (2026), *VolcAshDB open services for visualization and Machine Learning-driven classification of volcanic ash particles* (DOI: 10.30909/vol/jvso2431).** Presenta servicios abiertos de visualización y clasificación de componentes con probabilidades y una comprobación de imágenes fuera de distribución (OOD); la versión publicada reporta macro-F1 de 0,86 en 600 imágenes de cinco volcanes. Aporta ideas para una interfaz abierta, comunicar incertidumbre y detectar imágenes fuera del dominio, pero no clasifica mecanismos y su resultado no es comparable con el objetivo del proyecto.

### Referencias complementarias

**Shoji et al. (2018), *Classification of volcanic ash particles using a convolutional neural network and probability* (DOI: 10.1038/s41598-018-26200-2).** Es un antecedente secundario de reconocimiento de cuatro formas basales y uso de probabilidades para partículas de forma mixta; no clasifica los tres mecanismos de fragmentación propuestos. Su exactitud reportada no se transferirá al proyecto.

**Nicolás Andrés Luengo Vásquez, tesis de Geología, Universidad de Concepción: *Mecanismos de fragmentación y dinámica eruptiva inferida a partir del análisis temporal de ceniza emitida y observaciones visuales durante la actividad eruptiva del Complejo volcánico Nevados de Chillán entre 2016–2018, Región de Ñuble, Chile*.** Aporta contexto sobre la relación entre ceniza, observación visual y evolución temporal de la actividad. Se utilizará como referencia contextual, no como dato de entrenamiento ni verdad de referencia para volcanes colombianos; el año de publicación sigue pendiente de verificación bibliográfica.


## Hipótesis y formulación matemática

Las hipótesis acordadas a partir de los pilares de la propuesta se formalizan mediante los bloques matemáticos `(Ec. 1)` a `(Ec. 5)`, manteniendo invariantes los criterios de trazabilidad, independencia por unidad y abstención conservadora establecidos en las decisiones científicas previas.

### H1. Trazabilidad, cobertura asignable y consistencia entre revisores

Sea $U$ el conjunto de unidades de predicción curadas (fase eruptiva $u$, o evento cuando la delimitación por fases no cuente con evidencia suficiente), particionado en unidades asignables $U_{\mathrm{asig}} = \{u \in U : y_u \in \mathcal{K}\}$, con $\mathcal{K} = \{1, 2, 3\}$ (`magmático`, `freatomagmático`, `freático`), y unidades preservadas sin asignación forzada $U_{\mathrm{amb}} = \{u \in U : y_u \in \{\text{mixto}, \text{indeterminado}\}\}$. Sea $\mathcal{M}$ el conjunto de campos obligatorios de procedencia y evidencia volcanológica, con indicador $I_{m,u} \in \{0, 1\}$, y sea $U_{\mathrm{multi}} = \{u \in U : R_u \geq 2\}$ el subconjunto evaluado por múltiples especialistas, con desacuerdo observado $D_o$ y esperado por azar $D_e$ sobre $\mathcal{L} = \mathcal{K} \cup \{\text{mixto}, \text{indeterminado}\}$. El protocolo de curaduría se evalúa mediante la completitud media de metadatos $\bar{C}_{\mathrm{meta}}$, la cobertura de unidades asignables $|U_{\mathrm{asig}}|$ y el coeficiente $\alpha$ de Krippendorff en `(Ec. 1)`:

$$
\bar{C}_{\mathrm{meta}} = \frac{1}{|U|} \sum_{u \in U} \frac{1}{|\mathcal{M}|} \sum_{m \in \mathcal{M}} I_{m,u} \geq C_{\min}, \qquad |U_{\mathrm{asig}}| \geq U_{\min}, \qquad \alpha = 1 - \frac{D_o}{D_e} \geq \alpha_{\min} \tag{1}
$$

donde $C_{\min}$, $U_{\min}$ y $\alpha_{\min}$ son umbrales simbólicos que deberán prefijarse en el protocolo experimental antes de la evaluación.

### H2. Agregación jerárquica, abstención calibrada y discriminación por fase o evento

Para cada unidad $u$, sea $\mathcal{S}_u$ el conjunto de muestras curadas asociadas que cumplen el mínimo de partículas segmentadas $|\mathcal{P}_{s,u}| \geq n_{\min}$. Cada partícula $p \in \mathcal{P}_{s,u}$ se describe mediante el vector $\mathbf{x}_{p,s,u} \in \mathbb{R}^d$ restringido a descriptores morfométricos de contorno 2D observables en todas las modalidades (circularidad, convexidad y redondez; la vesicularidad se reserva para análisis de sensibilidad en modalidades compatibles, y la fase o el tiempo no ingresan como predictores). Un operador determinista $\Phi$ resume la distribución por muestra en $\mathbf{z}_{s,u}$ y promedia entre muestras para obtener la representación por unidad $\mathbf{z}_u$ en `(Ec. 2)`:

$$
\mathbf{z}_{s,u} = \Phi\!\left(\{\mathbf{x}_{p,s,u} : p \in \mathcal{P}_{s,u}\}\right), \qquad \mathbf{z}_u = \frac{1}{|\mathcal{S}_u|} \sum_{s \in \mathcal{S}_u} \mathbf{z}_{s,u}, \qquad |\mathcal{P}_{s,u}| \geq n_{\min} \tag{2}
$$

Dado un clasificador base $\mathbf{h}$ y una calibración post-hoc $g_{\mathrm{cal}}$ ajustada estrictamente dentro de cada partición de entrenamiento agrupada, la distribución calibrada $\hat{\mathbf{p}}(u) = g_{\mathrm{cal}}(\mathbf{h}(\mathbf{z}_u)) \in \Delta^2$ define la predicción forzada $\hat{y}_u = \arg\max_{k \in \mathcal{K}} \hat{p}_k(u)$ y la regla selectiva con abstención $\hat{y}_u(\tau)$ en `(Ec. 3)`:

$$
\hat{y}_u(\tau) = \begin{cases} \hat{y}_u, & \text{si } \max_{k \in \mathcal{K}} \hat{p}_k(u) \geq \tau \\ \perp, & \text{si } \max_{k \in \mathcal{K}} \hat{p}_k(u) < \tau \end{cases} \tag{3}
$$

donde $\perp$ denota abstención (`indeterminado` / `no concluyente`), auditada mediante calibración y comportamiento sobre $U_{\mathrm{amb}}$. Para evitar sesgos de cobertura frente a una línea base sencilla $b_0$, la hipótesis principal compara la predicción forzada $\hat{y}$ sobre el total de unidades asignables $U_{\mathrm{asig}}$ mediante $\mathrm{F1}_{\mathrm{macro}}$ en `(Ec. 4)`:

$$
\mathrm{F1}_{\mathrm{macro}}(\hat{y}) = \frac{1}{|\mathcal{K}|} \sum_{k \in \mathcal{K}} \frac{2\,\mathrm{TP}_k}{2\,\mathrm{TP}_k + \mathrm{FP}_k + \mathrm{FN}_k}, \qquad \Delta_{\mathrm{F1}} = \mathrm{F1}_{\mathrm{macro}}(\hat{y}) - \mathrm{F1}_{\mathrm{macro}}(b_0) > 0 \tag{4}
$$

evaluada en validación cruzada agrupada por muestra, evento, volcán y fuente, y en el conjunto colombiano independiente $U_{\mathrm{asig}}^{\mathrm{CO}}$ cuando su cobertura permita inferencia estable (o reportada como factibilidad exploratoria en caso contrario).

### H3. Ganancia conceptual y usabilidad de la herramienta abierta

Para $N_{\mathrm{edu}}$ participantes con evaluaciones conceptuales pareadas $E_i^{\mathrm{pre}}, E_i^{\mathrm{post}} \in [0, E_{\max}]$ y $N_{\mathrm{usr}}$ personas evaluadoras de usabilidad con puntajes $\mathrm{SUS}_j \in [0, 100]$, se contrasta la ganancia media pareada $\overline{\Delta E}$ (bajo prueba pareada prefijada) y el puntaje medio $\overline{\mathrm{SUS}}$ en `(Ec. 5)`:

$$
\overline{\Delta E} = \frac{1}{N_{\mathrm{edu}}} \sum_{i=1}^{N_{\mathrm{edu}}} \left(E_i^{\mathrm{post}} - E_i^{\mathrm{pre}}\right) > 0, \qquad \overline{\mathrm{SUS}} = \frac{1}{N_{\mathrm{usr}}} \sum_{j=1}^{N_{\mathrm{usr}}} \mathrm{SUS}_j \geq \tau_{\mathrm{SUS}} \tag{5}
$$

donde $\tau_{\mathrm{SUS}}$ se fija antes de iniciar la evaluación de campo.

[Constelación SOTA con la propuesta r06](research-concept-clasificaci-n-morfol-gica-de-part-culas-de-ceniza-volc-nica-r06.graph.html)
