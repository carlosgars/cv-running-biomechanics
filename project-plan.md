# Planificación del proyecto de investigación

## Objetivo general

Desarrollar y evaluar un método robusto a oclusiones para segmentar, seguir (tracking) y estimar la pose 2D de múltiples corredores en vídeos largos de maratón con cámara fija, de forma que la salida sea lo bastante estable para calcular métricas biomecánicas básicas (ángulos articulares, cadencia y eventos de zancada).

La meta se centra en visión por computador (CV): mejorar continuidad de identidad (menos ID switches) y calidad de pose bajo oclusión, con un diseño eficiente para vídeo largo. La parte biomecánica se explorará después.

⸻

Línea de investigación seleccionad

Propuesta de línea de investigación

Teacher-refresh + feedback temporal máscara <-> pose:
1. Segmentación/Tracking de corredores con SAM3 (teacher) en keyframes
	-	Usar SAM3 PCS con prompt de concepto (“runner/person”) para obtener instancias + máscaras + IDs en frames seleccionados (“keyframes”).
	-	Motivación: evitar prompting dependiente de keypoints imperfectos (limitación fuerte en BMP) y mejorar robustez en crowd/oclusión.

3. Modelo ligero para frames intermedios (student/alternativa)
	-	Entre keyframes, usar un segmentador/tracker más barato (por definir):
	-	opción 1: un modelo tipo SAM2-video (si encaja),
	-	opción 2: un “student” (posible EfficientSAM/EfficientSAM3-like),
	-	opción 3: una combinación de prompts baratos + propagación basada en máscara/flujo.
	-	Importante: no asumimos que se pueda “pasar la memoria interna” de SAM3 directamente. En su lugar, se mantiene una memoria externa propia (última máscara, bbox, scores, track state). Si se busca transferencia real de memoria, eso ya implicaría entrenamiento/destilación.

4. Política inteligente de refresco (decisión clave del método)
	-	Definir cuándo volver a ejecutar SAM3 (caro) para corregir drift/merges y recuperar tras oclusión.
	-	Señales candidatas para disparar refresh:
	-	caída de confianza/presencia,
	-	cambios bruscos de área,
	-	fragmentación de máscara,
	-	inconsistencia temporal,
	-	inconsistencia máscara↔pose (ver punto siguiente).
	-	Esto será una parte central del paper: trade-off calidad vs coste (número de llamadas a SAM3 por minuto / FPS vs métricas de tracking/pose).

5.	Feedback temporal máscara↔pose inspirado en BMP, pero orientado a vídeo
	-	Usar la máscara no solo para recortar, sino como prior para estabilizar pose y evitar swaps:
	-	detectar keypoints fuera de la máscara (inconsistencia),
	-	usar ese score para: (a) rechazar asociaciones de tracking, (b) pedir refresh a SAM3, o (c) activar “reparación” (completion) de máscara.
	-	Extensión clave respecto a BMP: no solo por-frame, sino en el tiempo, con foco explícito en ID switches y oclusiones prolongadas.

⸻

Decisiones ya tomadas (explícitas)
	-	No se va a basar la contribución en “solo unir piezas” (SAM + pose). El núcleo científico será:
	-	política de refresco teacher -> student en vídeo largo,
	-	y feedback temporal máscara <-> pose para oclusión/identidad.
	-	“Sagital izquierda/derecha” se tratará como dirección de avance y se hará normalización (flip) para comparar métricas, pero no “reconstrucción por dos vistas simultáneas”.
  - Posteriormente se puede estudiar cómo usar las dos vistas para mejorar la precisión en casos de oclusión
	-	La clasificación de pisada en 3 clases (retropié/mediopié/antepié) se considera arriesgada sin validación; se plantea como estudio posterior
	-	No se va a depender de que EfficientSAM3 Stage 2/3 esté listo/estable: si no está disponible, el student será otra alternativa viable (SAM2-video o método ligero equivalente).

⸻

Decisiones aún por tomar

Implementación
1. Elección del modelo ligero (student)
  -	Criterios: velocidad, estabilidad temporal, facilidad de integrar prompts, disponibilidad de código/pesos.
	-	Plan: prototipar 2–3 opciones y elegir la que dé mejor coste/calidad en un set de evaluación.
  -	
2. Diseño exacto de la política de refresco
	-	Definir:
	-	keyframes fijos (cada N frames) vs refresh adaptativo,
	-	thresholds/score de oclusión o drift,
	-	reglas de re-asociación de IDs tras refresh.
	-	La decisión final se basará en ablations y en la métrica principal (ID switches + OKS/AP).

3. Definición formal del score máscara <-> pose (consistencia)
	-	Versión simple: porcentaje de keypoints dentro/cerca de máscara + penalización por saltos.
	-	Versión avanzada: energía temporal (suavidad + plausibilidad + consistencia) usada para decidir re-estimación o reconexión de componentes.

4. Nivel de entrenamiento
	-	Opción “training-free”: todo con heurísticas/energías y ajustes.
	-	Opción “mínimo entrenamiento”: entrenar un pequeño “refinador” temporal o un clasificador de plausibilidad de pose.
	-	Se decidirá según recursos disponibles (GPU/tiempo) y resultados preliminares.

Investigación / evaluación
1.	Dónde se prueba cuantitativamente
	-	Para evitar anotación pesada de maratón, el núcleo se evaluará en benchmarks existentes:
	-	vídeo/pose-tracking (tipo PoseTrack),
	-	crowd/occlusion (CrowdPose, OCHuman, etc.).
	-	Maratón quedará como demo de dominio (y, si es posible, evaluación ligera con métricas internas/estabilidad).
  
2.	Qué métricas
	-	Tracking: ID switches / continuidad (y métricas del protocolo del benchmark).
	-	Pose: AP/OKS, especialmente estratificado por oclusión si es posible.
	-	Eficiencia: coste computacional + nº de llamadas a SAM3 por minuto.

⸻

Salida biomecánica (caso de uso para demo)

A partir de la pose final por corredor (ya normalizada por dirección), se calculará:
	-	Ángulos articulares sagitales (cadera/rodilla/tobillo) con suavizado temporal.
	-	Cadencia a partir de periodicidad y/o eventos de apoyo estimados con keypoints del pie.
	-	Eventos aproximados (aterrizaje/despegue) y estimación de tiempo en el aire si la calidad/FPS lo permite.
	-	Clasificación de pisada: solo si los datos lo soportan; en caso contrario, binario o continuo.

Estos resultados se usarán para demostrar que “mejor tracking/pose → señales más estables y útiles”, sin afirmar validez clínica fuerte salvo que se haga validación con dataset con ground truth de fuerza/mocap.

⸻

Resultado esperado del proyecto

Un método y un conjunto de experimentos que permitan realizar un trabajo de investigación con una conclusión del estilo:

“En vídeos largos y con multitudes, usar SAM3 como teacher en keyframes + un modelo ligero entre medias, junto con feedback temporal máscara <-> pose, reduce drift e ID switches y mejora la estabilidad de la pose bajo oclusión, habilitando extracción de métricas biomecánicas básicas en vídeos reales de carrera.”
