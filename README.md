# ChromaFace 🎨🧠 

**Analizador facial y asistente de colorimetría personalizado con IA generativa.**

ChromaFace es una aplicación web full-stack (100 % JVM) que analiza una selfie para determinar el **subtono de piel** y la **estación cromática** del usuario (Primavera, Verano, Otoño, Invierno), y ofrece recomendaciones personalizadas de color y moda mediante un **asistente conversacional basado en RAG** (Retrieval-Augmented Generation) alimentado con una base de conocimiento de colorimetría y moda.

El proyecto está diseñado como pieza de portafolio para demostrar competencias end-to-end: visión por computador en Java, procesamiento de lenguaje natural, búsqueda semántica con pgvector, LLMs, testing riguroso, CI/CD y observabilidad distribuida.

---

## ✨ Características principales

- 📸 **Análisis facial objetivo** a partir de una selfie: segmentación de regiones faciales (piel, ojos, labios), extracción de color en espacio **CIELAB** y clasificación de subtono (cálido / frío / neutro).
- 🌸 **Estimación de estación cromática** con nivel de confianza, usando reglas heurísticas sobre los canales `a*` y `b*`.
- 🎨 **Paleta de colores personalizada** generada dinámicamente a partir del perfil del usuario.
- 💬 **Asistente conversacional con LLM + RAG**: responde preguntas como *"¿Qué colores de labial me favorecen?"* o *"¿Qué outfits funcionan para mi paleta?"* fundamentando las respuestas en una base de conocimiento de colorimetría y moda.
- 🔍 **Búsqueda semántica** sobre documentos ingeridos (PDFs, Markdown, artículos web) almacenados como embeddings en PostgreSQL + pgvector.
- 🧪 **Testing exhaustivo**: unitarios con JUnit y Mockito, integración con Testcontainers, cobertura con JaCoCo.
- 📊 **Observabilidad completa**: logging estructurado, trazas distribuidas con OpenTelemetry y métricas.
- 🐳 **Despliegue reproducible** con Docker y Docker Compose.
- 🚀 **CI/CD** con Git Workflow (feature branches, PRs, pipeline automatizado).

---

## 🏗️ Arquitectura de alto nivel

```mermaid
flowchart TB
    subgraph Frontend
        A[Angular + Tailwind]
    end

    subgraph Backend["Backend · Spring Boot (JVM)"]
        B[API REST / Orquestador]
        C[Módulo de Visión<br/>ONNX Runtime]
        D[Módulo de Colorimetría<br/>CIELAB en Java]
        E[Módulo RAG<br/>LangChain4j]
        F[Módulo de Ingesta<br/>Tika · PDFBox · OCR]
    end

    subgraph IA["Capa de IA · LangChain4j"]
        G[Embeddings<br/>OnnxEmbeddingModel]
        H[ChatLanguageModel<br/>Ollama / Hugging Face]
        I[ContentRetriever<br/>PgVectorEmbeddingStore]
    end

    subgraph Datos
        J[(PostgreSQL + pgvector)]
    end

    subgraph Observabilidad
        K[OpenTelemetry · Jaeger<br/>Logs estructurados · Métricas]
    end

    A -->|sube selfie / consulta| B
    B --> C
    B --> D
    B --> E
    F -->|docs → chunks → embeddings| G
    G --> J
    E --> I
    I --> J
    E --> H
    B -.-> K
    C -.-> K
    E -.-> K
```

### Flujo funcional

1. **Análisis de imagen** → El usuario sube una selfie. El backend ejecuta un modelo de *face parsing* exportado a ONNX (vía `onnxruntime` de Java) para segmentar regiones faciales. Se extrae el color medio de la piel en **CIELAB** y se calcula el subtono y la estación cromática.
2. **Consulta al asistente** → El usuario pregunta algo. LangChain4j vectoriza la consulta con `OnnxEmbeddingModel`, recupera los *Top-K* chunks más similares desde pgvector y construye un prompt que combina el **perfil de color del usuario** + los **fragmentos recuperados**.
3. **Generación** → Un `ChatLanguageModel` (Ollama local o Hugging Face) genera la respuesta final, restringida al contexto para evitar alucinaciones.
4. **Ingesta de conocimiento** → Pipeline offline que procesa PDFs, Markdown y artículos web con `Apache Tika`/`PDFBox`/OCR, los divide en chunks y los persiste como embeddings en pgvector.

---

## 🧰 Stack tecnológico

| Capa | Tecnologías | Rol en el proyecto |
|---|---|---|
| **Frontend** | Angular, Tailwind CSS, Node.js (build) | UI para subir selfies, visualizar paleta y chat con el asistente |
| **Backend** | Java, Spring Boot, Maven | Orquestador de visión, colorimetría, RAG y LLM |
| **Visión artificial** | ONNX Runtime (Java), `mica-ai`, modelo BiSeNet/YuNet en ONNX | Detección y segmentación facial |
| **Colorimetría** | Java (cálculo de espacio CIELAB) | Clasificación de subtono y estación cromática |
| **IA generativa** | **LangChain4j**, `langchain4j-spring-boot-starter` | Orquestación de RAG y asistente conversacional |
| **Embeddings** | `OnnxEmbeddingModel` (LangChain4j) con `all-MiniLM-L6-v2` | Vectorización local de consultas y documentos |
| **LLM** | Ollama (local) o Hugging Face Inference API | Generación de respuestas |
| **Búsqueda semántica** | `PgVectorEmbeddingStore`, pgvector | Persistencia y recuperación de embeddings |
| **Ingesta** | Apache Tika, PDFBox, OCR, Markdown/CommonMark, web scraping | Extracción y limpieza de la base de conocimiento |
| **Base de datos** | PostgreSQL, SQL, índices, pgvector | Datos de usuarios, análisis, documentos y vectores |
| **Testing** | JUnit, Mockito, Testcontainers, testing de integración | Cobertura unitaria e integración real con BD |
| **Calidad de código** | JaCoCo, Checkstyle, PMD | Cobertura y análisis estático |
| **CI/CD** | Git Workflow, GitHub Actions, Docker, Docker Compose | Automatización de build, tests y despliegue |
| **Observabilidad** | Logging estructurado (JSON), OpenTelemetry, Jaeger | Trazas distribuidas, métricas y diagnóstico |

---

## 🗺️ Roadmap de implementación 

**Fecha de Inicio de proyecto: 22/12**

| Fase | Entregable | Duración estimada |
|---|---|---|
| **0. Preparación** | Repositorio, estructura Maven multi-módulo, documentación de colorimetría, selección de modelos ONNX | 1 semana |
| **1. Visión + Colorimetría (MVP)** | Endpoint `POST /analyze` que recibe una selfie y devuelve subtono + estación + confianza | 1–2 semanas |
| **2. Ingesta + RAG** | Pipeline de ingesta a pgvector y endpoint `POST /chat` con contexto | 1-2 semanas |
| **3. Frontend** | UI Angular + Tailwind: subida de imagen, paleta y chat | 2 semanas |
| **4. DevOps + Observabilidad** | CI/CD completo, JaCoCo/Checkstyle/PMD, logs estructurados, trazas OpenTelemetry | 1–2 semanas |
| **5. Pulido y demo** | README, diagramas, video demo, despliegue público | 1 semana |

---

## 🧪 Estrategia de testing

- **Unitarios (JUnit + Mockito)**: lógica de conversión RGB → CIELAB, clasificación de subtono, reglas de estación, chunking de documentos.
- **Integración (Testcontainers)**: PostgreSQL + pgvector real para probar el flujo completo de ingesta → recuperación → generación (LLM mockeado o modelo pequeño en ONNX).
- **Cobertura (JaCoCo)**: umbral mínimo configurado en el pipeline de CI.
- **Calidad estática (Checkstyle + PMD)**: falla el build ante violaciones graves.

---

## 📊 Observabilidad

- **Logs estructurados en JSON** con correlación de peticiones (`trace_id`, `span_id`).
- **Trazas distribuidas** con OpenTelemetry, exportadas a **Jaeger** (levantado en `docker-compose`).
- **Métricas** de latencia del pipeline de visión, tiempo de recuperación RAG y tokens consumidos por el LLM.
- **Health checks** de todos los servicios expuestos vía Spring Boot Actuator.

---

## 🚀 Cómo ejecutar el proyecto

```bash
# 1. Clonar el repositorio
git clone https://github.com/tu-usuario/chromafce.git
cd chromafce

# 2. Levantar infraestructura (PostgreSQL + pgvector + Jaeger)
docker compose up -d postgres jaeger

# 3. Ejecutar el backend (Spring Boot)
cd backend
mvn spring-boot:run

# 4. Ejecutar el frontend (Angular)
cd ../frontend
npm install
npm start
```

Accesos por defecto:
- Frontend: `http://localhost:4200`
- Backend API: `http://localhost:8080`
- Jaeger UI: `http://localhost:16686`

---

## 🎯 Decisiones de diseño destacadas

- **100 % JVM**: se elimina Python del stack usando **LangChain4j** para RAG y embeddings, y **ONNX Runtime for Java** para visión. Esto simplifica el despliegue, reduce la superficie de mantenimiento y demuestra cohesión técnica.
- **CIELAB sobre RGB**: el espacio CIELAB es perceptualmente uniforme, lo que lo hace mucho más fiable para distinguir subtonos de piel que RGB.
- **Embeddings locales** con `OnnxEmbeddingModel`: sin dependencia de APIs externas, coste cero y privacidad total de los datos del usuario.
- **LLM configurable**: Ollama para desarrollo local (privacidad y coste cero) y Hugging Face para demo pública.
- **Prompt Engineering anti-alucinación**: el prompt del asistente incluye instrucciones estrictas para responder **solo** con el contexto recuperado; si no hay información, el asistente lo indica explícitamente.
- **Testing de integración con Testcontainers**: se prueba contra PostgreSQL + pgvector real, no mocks, garantizando que el pipeline RAG funciona en condiciones reales.

---

## ⚠️ Limitaciones y ética

- La colorimetría **no es una ciencia exacta**: la iluminación, la cámara y el maquillaje afectan la clasificación. La UI comunica los resultados como *"colores que tienden a favorecerte"*, no como reglas absolutas.
- Se recomienda al usuario subir **2–3 fotos con iluminación neutra** para reducir el sesgo; el sistema muestra un **nivel de confianza** en la estimación.
- Los modelos de visión pueden presentar sesgos según el dataset de entrenamiento. El proyecto documenta esta limitación y la mitiga mostrando siempre la incertidumbre.

---

## 💼 Qué demuestra este proyecto

- Diseño e implementación de un sistema **RAG completo** en Java con LangChain4j.
- Integración de **modelos de IA generativa** en un backend Spring Boot de producción.
- Visión por computador **sin Python**, ejecutando modelos ONNX en la JVM.
- **Testing de integración real** con Testcontainers sobre PostgreSQL + pgvector.
- **DevOps maduro**: CI/CD, análisis estático, cobertura, Docker Compose.
- **Observabilidad distribuida** con OpenTelemetry y Jaeger.
- Documentación técnica clara con diagramas y trade-offs explícitos.

---

## 📄 Licencia

Este proyecto se distribuye bajo licencia MIT. Consulta el archivo `LICENSE` para más detalles.

---

> **ChromaFace** — *Colorimetría personalizada con IA, 100 % en la JVM.*
