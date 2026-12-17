# 🦙 LiveGuard AI

<p align="center">
  <strong>Moderación de contenido en chats en vivo con IA generativa</strong><br />
  <em>Detectar señales. Entender riesgos. Escalar con criterio humano.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="MIT License" />
  <img src="https://img.shields.io/badge/Platform-Google%20Colab-F9AB00?logo=googlecolab&logoColor=white" alt="Google Colab" />
  <img src="https://img.shields.io/badge/Language-Python-3776AB?logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/NLP-Text%20Classification-2563EB" alt="NLP" />
  <img src="https://img.shields.io/badge/Generative%20AI-Llama%20Guard-7C3AED" alt="Generative AI" />
  <img src="https://img.shields.io/badge/Language%20of%20data-Spanish-16A34A" alt="Spanish" />
  <img src="https://img.shields.io/badge/Status-Experimental-orange" alt="Experimental" />
</p>

**Desarrollado por Orli Dun** · Software Developer · Tech Content Creator · Systems Engineering student  
**Proyecto de investigación aplicada · Notebook reproducible · Diciembre de 2026**

---

## 👋 ¿Qué es LiveGuard AI?

**LiveGuard AI** es un prototipo experimental que investiga cómo combinar procesamiento de lenguaje natural (NLP), modelos de lenguaje y reglas explícitas para apoyar la moderación de conversaciones en español.

El proyecto compara tres enfoques sobre una muestra de comentarios anotados por personas:

1. **Baseline NLP:** TF-IDF + Logistic Regression, entrenado con las etiquetas automáticas del corpus ALIA.
2. **Modelo de seguridad generativo:** Llama Guard 3-1B en inferencia *zero-shot*, tomando únicamente la categoría `S10 - Hate` como señal positiva para la evaluación binaria.
3. **Política híbrida:** combina las señales del baseline y Llama Guard; los desacuerdos, coincidencias de riesgo y salidas no interpretables se derivan a revisión humana.

Además, el notebook incluye una simulación secuencial de mensajes para explorar cómo una política puede tener en cuenta señales repetidas de un mismo usuario.

> [!IMPORTANT]
> LiveGuard AI es un **prototipo de investigación**, no un moderador listo para producción. No se conecta a Twitch, YouTube, Discord ni a otra plataforma; tampoco elimina mensajes, silencia usuarios ni aplica sanciones automáticas. Sus salidas son señales experimentales para apoyar una revisión humana.

## 🎯 Problema que explora

En una conversación en vivo, el volumen y la velocidad de los mensajes dificultan que una persona moderadora revise cada intervención. La automatización puede ayudar a priorizar contenido, pero una detección demasiado agresiva también puede marcar críticas legítimas, humor, expresiones coloquiales o comentarios inocuos.

La pregunta que guía este proyecto es:

> **¿Cómo podemos identificar posibles casos de discurso de odio en conversaciones en español sin sacrificar precisión, contexto ni supervisión humana?**

La investigación no parte de la premisa de que un modelo generativo siempre será mejor. Busca medir diferencias entre enfoques, analizar errores y documentar los compromisos entre detección, falsos positivos y latencia.

## ✨ Objetivos

- Construir una línea base reproducible con técnicas clásicas de NLP.
- Evaluar Llama Guard 3-1B como clasificador de seguridad *zero-shot*.
- Comparar las predicciones de los modelos con una referencia de anotación humana.
- Diseñar una política híbrida con estados `ALLOW`, `REVIEW` y `ESCALATE_HUMAN`.
- Medir precision, recall, F1 macro, tasa de falsos positivos y latencia p95.
- Inspeccionar desacuerdos y errores para identificar límites de los modelos.
- Documentar las limitaciones de los datos, del entorno experimental y de la generalización al español latinoamericano.

## 🧪 Resultados experimentales

Los siguientes valores son los resultados compartidos de la ejecución experimental sobre **3.000 comentarios**. No son cifras estimadas ni resultados universales: corresponden a esta configuración, muestra, hardware y protocolo.

| Modelo | N evaluación | Precision hate | Recall hate | F1 macro | FPR | Latencia p95 |
|---|---:|---:|---:|---:|---:|---:|
| **TF-IDF + Logistic Regression** | 3.000 | 0.1160 | **0.9686** | 0.3423 | 0.6856 | **0.0013 s** |
| **Llama Guard 3-1B (S10)** | 3.000 | **0.2163** | 0.5922 | **0.5940** | **0.1993** | 0.9250 s |
| **Híbrido OR + revisión humana** | 3.000 | 0.1141 | **0.9686** | 0.3333 | 0.6984 | No medida |

**Lectura rápida de los resultados:**

- 🏆 **Mejor F1 macro:** Llama Guard 3-1B, con `0.5940`.
- 🎯 **Mayor recall:** TF-IDF + Logistic Regression y la política híbrida, ambos con `0.9686`.
- 🧯 **Menor FPR:** Llama Guard 3-1B, con `0.1993`.
- ⚡ **Menor latencia p95:** baseline, con `1.3 ms`.
- ⚠️ **La política OR no mejora el baseline:** mantiene su recall, pero aumenta el FPR de `0.6856` a `0.6984` y reduce el F1 macro de `0.3423` a `0.3333`.

### 📊 ¿Cómo interpretar estos números?

**TF-IDF + Logistic Regression** obtiene un recall muy alto, pero su precision es baja y su FPR alcanza `0.6856`. Detecta gran parte de los comentarios positivos de acuerdo con la referencia humana, aunque genera muchas alertas incorrectas. Su latencia es muy baja, pero la velocidad no compensa sus limitaciones de clasificación.

**Llama Guard 3-1B** consigue el mejor F1 macro y reduce el FPR en **48.63 puntos porcentuales** frente al baseline. También mejora la precision, de `0.1160` a `0.2163`. Sin embargo, el recall cae de `0.9686` a `0.5922`, por lo que deja de identificar una parte importante de los positivos de la referencia humana. Su latencia p95 es de `0.925 s` por mensaje en el entorno medido.

**Híbrido OR + revisión humana** conserva el recall del baseline, pero aumenta ligeramente los falsos positivos y reduce el F1 macro. En esta configuración, marcar un mensaje cuando cualquiera de los dos detectores da positivo no produce una mejora global. La latencia híbrida todavía no se ha medido de extremo a extremo.

> [!WARNING]
> Ninguno de los tres enfoques cumple simultáneamente los objetivos provisionales definidos para el laboratorio (`recall hate ≥ 0.80` y `FPR ≤ 0.10`). Por tanto, estos resultados **no justifican moderación automática**. La política debe seguir derivando decisiones a personas moderadoras.

### Criterios de aceptación del experimento

| Criterio | Objetivo | Resultado del baseline | Resultado de Llama Guard | Resultado híbrido |
|---|---:|---:|---:|---:|
| Recall hate | ≥ 0.80 | ✅ 0.9686 | ❌ 0.5922 | ✅ 0.9686 |
| FPR | ≤ 0.10 | ❌ 0.6856 | ❌ 0.1993 | ❌ 0.6984 |
| Latencia p95 | ≤ 5 s | ✅ 0.0013 s | ✅ 0.9250 s | Pendiente |

Los umbrales son criterios experimentales definidos para este prototipo, no estándares universales ni certificaciones de seguridad.

### 🧭 Diagrama del flujo experimental

El siguiente diagrama utiliza Mermaid y se visualiza en plataformas que renderizan Mermaid, como GitHub. En Google Colab, usa las gráficas generadas por las celdas del notebook o consulta este flujo como documentación.

```mermaid
flowchart TD
    A[Corpus ALIA en español] --> B[Preparación y control de fuga]
    B --> C[Referencia humana: mayoría de 3 anotadores]
    B --> D[Corpus principal: etiquetas sintéticas]
    D --> E[Baseline: TF-IDF + Logistic Regression]
    C --> F[Conjunto de evaluación bloqueado]
    E --> G[Predicción baseline]
    F --> G
    F --> H[Llama Guard 3-1B · zero-shot]
    H --> I[Mapeo S10: Hate]
    G --> J[Motor de política híbrida]
    I --> J
    J --> K{Decisión asistida}
    K --> L[ALLOW]
    K --> M[REVIEW]
    K --> N[ESCALATE_HUMAN]
    G --> O[Evaluación y análisis de errores]
    I --> O
    J --> O
    O --> P[Métricas · latencia · artefactos]
```

### 🏗️ Componentes de la arquitectura

| Componente | Tecnología | Responsabilidad |
|---|---|---|
| Entorno experimental | Google Colab | Ejecución del notebook y acceso opcional a GPU |
| Datos | Hugging Face Datasets / ALIA | Carga del corpus y muestra humana |
| Preparación | pandas / NumPy | Limpieza, mayoría humana y controles de contaminación |
| Baseline | scikit-learn | TF-IDF + Logistic Regression |
| Modelo de seguridad | Transformers / Llama Guard 3-1B | Clasificación `SAFE` / `UNSAFE` y categorías |
| Política | Python | Combinar señales y derivar a revisión |
| Simulación | Python / pandas | Reproducción secuencial de mensajes sintéticos |
| Evaluación | scikit-learn | Métricas, matrices de confusión e intervalos bootstrap |
| Rendimiento | `time.perf_counter()` / NumPy | Latencia p50, p95 y throughput secuencial |

## 🗂️ Estructura del proyecto

```text
LiveGuard-AI/
│
├── LiveGuard_AI_Experimentos.ipynb   # Notebook principal de investigación
├── requirements.txt                  # Dependencias del proyecto
├── README.md                         # Documentación del proyecto
├── LICENSE                           # Licencia MIT del código del proyecto
│
└── liveguard_artifacts/               # Se genera al ejecutar el notebook
    ├── metrics.csv                    # Métricas de evaluación
    ├── predictions_no_text.csv        # Predicciones sin texto original
    ├── latency.csv                    # Mediciones de latencia
    └── run_metadata.json              # Configuración y versiones del entorno
```

> La carpeta `liveguard_artifacts/` se crea durante la ejecución. No es necesario subir resultados generados ni datos originales al repositorio. Revisa siempre los archivos antes de publicarlos.

## 🚀 Puesta en marcha: paso a paso

La ejecución de referencia está pensada para **Google Colab**. El baseline puede entrenarse en CPU, pero Llama Guard 3-1B requiere una GPU adecuada para una inferencia razonable.

### 1. 📥 Obtener el proyecto

Clona el repositorio o descarga sus archivos desde GitHub. Asegúrate de tener al menos:

- `LiveGuard_AI_Experimentos.ipynb`
- `requirements.txt`
- `README.md`

Abre [Google Colab](https://colab.research.google.com/) y selecciona **Archivo → Subir notebook** para cargar `LiveGuard_AI_Experimentos.ipynb`.

### 2. 🖥️ Configurar el entorno de ejecución

En Colab:

1. Abre **Entorno de ejecución → Cambiar tipo de entorno de ejecución**.
2. Selecciona **GPU** como acelerador de hardware.
3. Guarda la configuración.
4. Comprueba la disponibilidad de GPU desde una celda:

```python
import torch

print("PyTorch:", torch.__version__)
print("GPU disponible:", torch.cuda.is_available())

if torch.cuda.is_available():
    print("GPU:", torch.cuda.get_device_name(0))
```

La disponibilidad y el tipo de GPU dependen de los recursos asignados por Colab; no se garantiza un hardware específico.

### 3. 📦 Instalar dependencias

El proyecto incluye `requirements.txt`. En una sesión de Colab, puedes subir ese archivo y ejecutar:

```python
%pip install -r requirements.txt
```

También puedes utilizar la celda de instalación del Módulo 01 del notebook. **Utiliza un único procedimiento de instalación**: no ejecutes repetidamente bloques que desinstalen y reinstalen Transformers con distintas versiones, porque eso puede dejar archivos de paquetes mezclados.

Si cambias versiones de librerías o limpias una instalación previa, reinicia la sesión de Colab y vuelve a ejecutar el notebook desde el principio. Tras el reinicio, las variables del kernel y los modelos cargados deben inicializarse otra vez.

### 4. 🔐 Solicitar y configurar acceso a Llama Guard

Llama Guard 3-1B es un repositorio restringido (*gated repository*). Cada persona que ejecute el proyecto debe utilizar una cuenta de Hugging Face con acceso aprobado.

1. Inicia sesión en [Hugging Face](https://huggingface.co/).
2. Abre la [ficha oficial de Llama Guard 3-1B](https://huggingface.co/meta-llama/Llama-Guard-3-1B).
3. Lee y acepta la licencia comunitaria Llama 3.2 y la política de uso aceptable, si estás de acuerdo con sus condiciones.
4. Envía la solicitud de acceso y espera la aprobación de los autores.
5. Consulta su estado en [Gated Repositories](https://huggingface.co/settings/gated-repos).
6. Crea un token de lectura (*Read*) en [Hugging Face Settings → Access Tokens](https://huggingface.co/settings/tokens).

> [!NOTE]
> Un token válido autentica la cuenta, pero no sustituye la aprobación del repositorio. Si aparece `403 Forbidden` o `GatedRepoError`, revisa el estado de acceso y los permisos del token. No intentes solucionar una falta de autorización reinstalando librerías.

### 5. 🔑 Guardar `HF_TOKEN` como secreto en Colab

No escribas el token directamente en una celda, no lo incluyas en el notebook y no lo subas a GitHub.

1. En Colab, abre el panel lateral **Secrets** (icono de llave).
2. Crea un secreto llamado exactamente `HF_TOKEN`.
3. Pega el token como valor y habilita el acceso para este notebook.
4. Recupera el secreto desde Python:

```python
from google.colab import userdata

hf_token = userdata.get("HF_TOKEN")

if not hf_token:
    raise RuntimeError("No se encontró el secreto HF_TOKEN")

print("Token disponible:", bool(hf_token))
```

Comprueba identidad y acceso sin imprimir el token:

```python
from huggingface_hub import HfApi

api = HfApi(token=hf_token)
identity = api.whoami()
info = api.model_info("meta-llama/Llama-Guard-3-1B")

print("Cuenta:", identity.get("name"))
print("Acceso confirmado:", info.id)
```

### 6. ⚙️ Configurar los parámetros experimentales

En el Módulo 00 se definen los parámetros principales:

```python
SEED = 42
DATASET_ID = "SINAI/ALIA-es-discriminative-hate-speech"
MODEL_ID = "meta-llama/Llama-Guard-3-1B"

TRAIN_LIMIT = 30_000
EVAL_N = None
RUN_LLAMAGUARD = True

TARGET_HATE_RECALL = 0.80
MAX_FALSE_POSITIVE_RATE = 0.10
MAX_P95_LATENCY_SECONDS = 5.0
```

- `SEED`: semilla para favorecer la reproducibilidad.
- `TRAIN_LIMIT`: máximo de ejemplos con etiquetas sintéticas utilizados para el baseline.
- `EVAL_N = None`: usa la muestra humana disponible completa; en la configuración descrita son 3.000 comentarios.
- `RUN_LLAMAGUARD`: activa o desactiva la carga e inferencia del modelo generativo.
- `TARGET_HATE_RECALL`, `MAX_FALSE_POSITIVE_RATE` y `MAX_P95_LATENCY_SECONDS`: objetivos provisionales de evaluación.

Para una prueba inicial o de depuración, puede utilizarse una muestra menor, por ejemplo `EVAL_N = 100`. Para producir resultados comparables con la tabla de este README, utiliza la misma configuración experimental y registra cualquier cambio.

### 7. ▶️ Ejecutar el notebook en orden

Ejecuta las celdas de arriba hacia abajo. No saltes pasos que crean variables o DataFrames requeridos por módulos posteriores.

| Orden | Módulo | Qué hace | Qué debes comprobar |
|---:|---|---|---|
| 00 | Configuración experimental | Define semilla, dataset, modelo, límites y criterios | Parámetros impresos y coherentes con el experimento |
| 01 | Instalación e importaciones | Instala librerías e importa dependencias | Importaciones correctas y GPU detectada |
| 02 | Ingesta de datos | Descarga `default/train` y `human_sample/test` | Tamaños, columnas y primeras filas |
| 03 | Preparación y prevención de fuga | Limpia datos, crea mayoría humana y excluye IDs/textos compartidos | Aserciones de no contaminación superadas |
| 04 | Exploración y acuerdo | Calcula distribución, acuerdo entre anotadores y unanimidad | Tablas y gráfica de distribución |
| 05 | Baseline NLP | Entrena TF-IDF + Logistic Regression y predice el test humano | `results_df` con `baseline_pred` y `y_true` |
| 06 | Llama Guard 3-1B | Autentica, carga el modelo y ejecuta inferencia | `llm_model`, `llm_tokenizer` y predicciones generadas |
| 07 | Política híbrida | Combina baseline y salida de Llama Guard | Distribución `ALLOW`, `REVIEW` y `ESCALATE_HUMAN` |
| 08 | Simulación de chat | Procesa mensajes sintéticos y señales repetidas por usuario | Traza secuencial de acciones |
| 09 | Evaluación cuantitativa | Calcula precision, recall, F1, FPR e intervalos | Tabla comparativa y matrices/gráficos definidos |
| 10 | Análisis de errores | Inspecciona falsos positivos, falsos negativos y desacuerdos | Muestras de errores anonimizadas para análisis |
| 11 | Rendimiento | Mide latencia p50/p95 y throughput secuencial | Tabla de latencia y visualización |
| 12 | Exportación | Guarda métricas, predicciones y metadatos | Archivos en `liveguard_artifacts/` |

**Importante:** la función `classify_with_llamaguard()` debe estar definida y ejecutada después de cargar el modelo y antes del motor híbrido. Si el notebook está dividido en una celda de carga y otra de inferencia, ejecuta ambas antes de continuar al Módulo 07.

### 8. 📈 Generar y guardar resultados

Después de completar los módulos de evaluación y rendimiento, el notebook puede exportar:

- `metrics.csv`: métricas de clasificación por modelo.
- `predictions_no_text.csv`: identificadores, etiquetas y predicciones sin incluir el texto original.
- `latency.csv`: latencias registradas.
- `run_metadata.json`: fecha, semilla, versiones de librerías, huellas del dataset, modelo y hardware.

Para guardar los artefactos desde Colab, puedes comprimir la carpeta:

```python
import shutil

shutil.make_archive(
    "liveguard_artifacts",
    "zip",
    "liveguard_artifacts"
)
```

Descarga el ZIP desde el panel de archivos de Colab. Conserva el notebook ejecutado y los metadatos junto con los CSV para poder reconstruir las condiciones de cada experimento.

## 🔬 Metodología y decisiones de evaluación

### Dataset ALIA

El proyecto utiliza [ALIA Spanish Discriminative Hate Speech Corpus](https://huggingface.co/datasets/SINAI/ALIA-es-discriminative-hate-speech), con dos configuraciones:

- `default / train`: corpus principal con etiquetas fusionadas generadas por modelos (`foe_class`). Se usa para entrenar el baseline, no como referencia humana definitiva.
- `human_sample / test`: muestra con tres anotaciones por comentario (`annotator_1`, `annotator_2`, `annotator_3`). La etiqueta de evaluación se calcula por mayoría simple.

La mayoría humana es una referencia operativa: no elimina el desacuerdo ni debe confundirse con una verdad absoluta. El notebook conserva medidas de acuerdo y unanimidad para contextualizar los errores.

### Control de contaminación entre entrenamiento y evaluación

Antes del entrenamiento se excluyen del corpus principal:

- Los registros cuyo `id` aparece en la muestra humana.
- Los textos exactamente duplicados tras una normalización mínima de espacios y mayúsculas/minúsculas.

El conjunto humano se reserva para evaluación. No debe utilizarse para seleccionar umbrales, ajustar hiperparámetros o cambiar reglas después de observar los resultados.

### Taxonomía de Llama Guard

Llama Guard genera una señal `SAFE` o `UNSAFE` y, en el segundo caso, una o más categorías de seguridad. Para la comparación binaria de este proyecto:

- `SAFE` → `0`.
- `UNSAFE` que incluye `S10` → `1`.
- `UNSAFE` con categorías distintas de `S10` → `0` para la tarea binaria de hate, conservando las categorías originales.
- Salida no interpretable → no se fuerza una etiqueta; debe marcarse para revisión y contabilizarse como salida no interpretable.

La categoría `S10 - Hate` se refiere a contenido que degrada o deshumaniza a personas por características personales sensibles. No equivale a una taxonomía general de insultos, toxicidad, amenazas, acoso o spam.

### Métricas

| Métrica | Interpretación |
|---|---|
| Precision hate | De los mensajes señalados como hate, qué proporción coincide con la referencia humana positiva |
| Recall hate | De los positivos según la referencia humana, qué proporción detecta el modelo |
| F1 macro | Promedio no ponderado del F1 de ambas clases |
| FPR | De los negativos humanos, qué proporción se marca erróneamente como positiva |
| Latencia p95 | Tiempo por debajo del cual cae el 95 % de las inferencias medidas |
| Throughput secuencial | Mensajes procesados por segundo en la ejecución secuencial medida |

### Evaluación comparable y cobertura

Para comparar directamente dos modelos, deben usarse los **mismos registros de evaluación**. Si Llama Guard genera salidas no interpretables, reporta tanto el número total procesado como el número de predicciones válidas y su cobertura. Las métricas de clasificación del LLM deben calcularse sobre salidas interpretables; la política operativa puede conservar todos los mensajes derivando los casos no interpretables a revisión.

La tabla de este README reproduce los valores facilitados para una evaluación de 3.000 comentarios por enfoque. Antes de una publicación final, confirma en los artefactos que los tres modelos fueron evaluados sobre los mismos IDs y que la cobertura de Llama Guard fue reportada. Si el número de salidas válidas es menor que 3.000, la comparación de clasificación debe indicar el `N` efectivo y utilizar una comparación pareada sobre los IDs válidos.

## ⚠️ Limitaciones y uso responsable

1. **Sesgo del conjunto de datos:** la muestra humana descrita fue anotada por personas seleccionadas en España. Los resultados no deben generalizarse automáticamente a todas las variedades del español, incluido el español venezolano o latinoamericano.
2. **Etiquetas sintéticas:** las etiquetas del corpus principal se utilizan para entrenar el baseline; no sustituyen las anotaciones humanas.
3. **Mayoría humana:** una mayoría de tres anotadores es una referencia de evaluación, no una verdad incuestionable. Los desacuerdos deben analizarse.
4. **Taxonomías distintas:** Llama Guard utiliza la taxonomía de seguridad MLCommons; ALIA plantea una tarea de discurso de odio. Mapear solo `S10` facilita una comparación concreta, pero no hace equivalentes ambas políticas.
5. **Contexto limitado:** la simulación utiliza mensajes y usuarios sintéticos. La ventana de actividad por usuario cuenta señales repetidas; no demuestra comprensión semántica de conversaciones reales.
6. **Latencia de laboratorio:** las medidas son secuenciales y dependen de la GPU/CPU asignada por Colab. No equivalen a pruebas de carga, concurrencia o latencia de producción.
7. **Falsos positivos y negativos:** cualquier salida automática puede equivocarse. Los resultados deben apoyar, no reemplazar, el criterio de moderadores humanos.
8. **Seguridad:** el modelo puede tener sesgos, fallar ante sarcasmo, contexto implícito, modismos, errores ortográficos o entradas adversariales. No debe utilizarse como única barrera de seguridad.
9. **Privacidad:** no publiques tokens, comentarios con datos personales ni ejemplos identificables. Los artefactos predeterminados evitan exportar el texto crudo.

## 🛣️ Próximos pasos

- [ ] Verificar y archivar los IDs exactos utilizados en la evaluación pareada.
- [ ] Registrar la cobertura de salidas interpretables de Llama Guard.
- [ ] Ejecutar y documentar semillas adicionales para estudiar la estabilidad del baseline.
- [ ] Revisar falsos positivos, falsos negativos y desacuerdos entre modelos.
- [ ] Crear un conjunto complementario de español latinoamericano con anotaciones humanas propias, separado del benchmark ALIA.
- [ ] Rediseñar y comparar políticas alternativas al OR, sin ajustar reglas mirando el test final.
- [ ] Medir latencia end-to-end del flujo híbrido.
- [ ] Diseñar pruebas concurrentes fuera de Colab antes de hablar de capacidad de tiempo real.
- [ ] Documentar versiones, hardware, licencias y artefactos usados en la redacción del artículo.

## 📚 Referencias

1. **SINAI Research Group.** [ALIA Spanish Discriminative Hate Speech Corpus](https://huggingface.co/datasets/SINAI/ALIA-es-discriminative-hate-speech). Dataset y documentación metodológica.
2. **Meta.** [Llama Guard 3-1B — Model Card](https://huggingface.co/meta-llama/Llama-Guard-3-1B). Taxonomía, uso con Transformers, idiomas y limitaciones.
3. **Meta.** [Llama 3.2 Community License](https://www.llama.com/llama3_2/license/) y [Acceptable Use Policy](https://www.llama.com/llama3_2/use-policy/).
4. **Hugging Face.** [Transformers documentation](https://huggingface.co/docs/transformers/index) y [Gated models](https://huggingface.co/docs/hub/models-gated).
5. **Google.** [Google Colab FAQ](https://research.google.com/colaboratory/faq.html).
6. **scikit-learn.** [TfidfVectorizer](https://scikit-learn.org/stable/modules/generated/sklearn.feature_extraction.text.TfidfVectorizer.html) y [LogisticRegression](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html).

## 📄 Licencias

### Código de LiveGuard AI — MIT

El código original de este proyecto se publica bajo la **licencia MIT**. Consulta el archivo [`LICENSE`](./LICENSE) incluido en el repositorio para conocer los términos completos.

### Datos y modelos de terceros

La licencia MIT del código del proyecto **no sustituye ni modifica** las condiciones de los recursos externos:

- **ALIA:** consulta la licencia y atribución indicadas en la ficha del dataset; la ficha del proyecto reporta CC BY 4.0. Cita a sus autores y cumple sus condiciones al utilizar o redistribuir datos.
- **Llama Guard 3-1B:** está sujeto a la Llama 3.2 Community License, la Acceptable Use Policy y las condiciones de acceso de Hugging Face/Meta. No se redistribuyen los pesos del modelo en este repositorio.
- **Dependencias:** cada librería conserva su propia licencia.

<p align="center">
  <strong>Built with Llama</strong> · Llama Guard 3-1B de Meta se utiliza como modelo de seguridad en uno de los experimentos de este proyecto.
</p>

---

<p align="center">
  Hecho con curiosidad, código y responsabilidad. 🦙<br />
  <strong>LiveGuard AI · Desarrollado por Orli Dun</strong><br />
  <a href="https://www.linkedin.com/in/orlibetdungonzalez/">LinkedIn</a>
</p>
