# LiveGuard AI

Notebook experimental para evaluar moderación de discurso de odio en español con un baseline NLP, Llama Guard 3-1B y una política híbrida.

## Ejecución

1. Sube `LiveGuard_AI_Experimentos.ipynb` a Google Colab.
2. Ejecuta los módulos 00 a 05.
3. Para activar el modelo generativo, solicita acceso a `meta-llama/Llama-Guard-3-1B`, acepta su licencia, guarda `HF_TOKEN` como secreto en Colab y cambia `RUN_LLAMAGUARD = True`.
4. Ejecuta el notebook de arriba hacia abajo.
5. Conserva `liveguard_artifacts/` junto con la versión del notebook y los metadatos de hardware.

## Alcance

Es un prototipo de investigación; no se conecta a una plataforma de streaming ni aplica sanciones automáticas. La etiqueta de evaluación es la mayoría de tres anotadores humanos del subset `human_sample` de ALIA. El corpus principal se usa solo para entrenar el baseline.

## Licencias y datos

Consulta la licencia CC BY 4.0 y las condiciones de uso en la ficha de [ALIA](https://huggingface.co/datasets/SINAI/ALIA-es-discriminative-hate-speech). Llama Guard está sujeto a la licencia comunitaria Llama 3.2 y a la aprobación de acceso de Meta/Hugging Face. No incluyas tokens ni comentarios crudos en el repositorio.
