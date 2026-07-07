# Sistema RAG + Agente de Triaje para Políticas Internas

Este proyecto implementa un asistente inteligente para gestionar consultas relacionadas con políticas internas de una empresa. Combina un agente de triaje con un sistema de recuperación de información basado en RAG para responder preguntas de forma más precisa, útil y contextualizada.

## ¿Qué hace este proyecto?

El sistema está pensado para ayudar a los empleados a encontrar respuestas rápidas sobre temas como:

- políticas de reembolso
- teletrabajo
- uso de correo corporativo
- seguridad de la información
- otras normas internas

La solución permite:

1. conectar un modelo de lenguaje local mediante LM Studio
2. clasificar la consulta entrante para decidir si puede resolverse automáticamente
3. recuperar información relevante desde documentos PDF de políticas
4. generar respuestas basadas en fuentes internas y verificables

## Objetivo principal

Reducir el tiempo que una persona necesita para buscar información en documentos empresariales y ofrecer respuestas más consistentes, seguras y accionables.

## Arquitectura general

El flujo del sistema se organiza en tres capas principales:

1. Triage o clasificación de consultas
   - identifica si la pregunta es simple, requiere contexto o debe derivarse

2. Recuperación de información (RAG)
   - busca documentos relevantes dentro de una base vectorial
   - recupera fragmentos de texto relacionados con la consulta

3. Generación de respuesta
   - utiliza un LLM para producir una respuesta grounded en los documentos recuperados

## Funcionalidades destacadas

- integración con un LLM local mediante LM Studio
- procesamiento de documentos en formato PDF
- búsqueda semántica sobre políticas internas
- respuestas guiadas por contexto y fuentes
- flujo modular preparado para expansión con agentes adicionales

## Tecnologías utilizadas

- Python
- Jupyter Notebook
- LangChain
- LM Studio
- FAISS
- Hugging Face / sentence-transformers
- Pydantic
- Pandas y herramientas auxiliares para procesamiento de datos

## Requisitos previos

Antes de ejecutar el proyecto, asegúrate de tener instalado:

- Python 3.10 o superior
- Git
- LM Studio con un modelo descargado y corriendo localmente
- una conexión activa al endpoint local de LM Studio

## Instalación

Clona este repositorio y entra en la carpeta del proyecto:

```bash
git clone https://github.com/KrakenDevCL/RAG-y-Agentes-IA.git
cd RAG-y-Agentes-IA
```

Crea y activa un entorno virtual:

```bash
python -m venv venv
```

En Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

En Linux/macOS:

```bash
source venv/bin/activate
```

Instala las dependencias:

```bash
pip install -U pip
pip install jupyter ipykernel langchain langchain-community langchain-huggingface sentence-transformers faiss-cpu pypdf python-dotenv
```

## Configuración

Asegúrate de que LM Studio esté ejecutándose y que el modelo deseado esté disponible. Luego configura el endpoint local, por ejemplo:

```env
LM_STUDIO_BASE_URL=http://localhost:1234/v1
```

Puedes ajustar el modelo y otros parámetros según el entorno donde ejecutes la solución.

## Uso

1. coloca tus documentos de políticas en la carpeta content/
2. abre el notebook principal con Jupyter
3. ejecuta las celdas para cargar los documentos, crear embeddings y probar consultas

```bash
jupyter notebook
```

## Estructura del proyecto

```text
.
├── README.ipynb
├── proyecto.ipynb
├── content/
│   └── archivos PDF de políticas internas
└── README.md
```

## Flujo de trabajo del sistema

1. el usuario realiza una pregunta sobre una política
2. el agente de triaje evalúa la consulta
3. el sistema recupera los documentos más relevantes
4. el modelo genera una respuesta con base en esos documentos
5. la respuesta se presenta como una ayuda contextual y verificable

## Ventajas del enfoque RAG

- reduce alucinaciones del modelo
- usa información específica del negocio
- mejora la trazabilidad de las respuestas
- facilita la integración con bases de conocimiento internas

## Próximos pasos recomendados

- agregar una interfaz web para interacción más sencilla
- mejorar la evaluación de respuestas
- incorporar más formatos de documentos
- añadir logging y seguimiento de consultas
- extender el sistema con más agentes especializados

## Contribuciones

Las contribuciones son bienvenidas. Si deseas mejorar este proyecto, puedes abrir un issue o enviar un pull request.

## Licencia

Este proyecto aún no define una licencia explícita. Si vas a reutilizarlo o compartirlo, te recomiendo agregar una licencia adecuada según tu caso de uso.

## Contacto

Si quieres colaborar o comentar sobre el proyecto, puedes contactar a través del repositorio de GitHub.
