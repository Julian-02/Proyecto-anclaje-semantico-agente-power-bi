# Anclaje Semántico para la Reducción de Errores Lógicos Silenciosos en un Agente Conversacional sobre un Modelo Semántico de Power BI

## Resumen

Este repositorio contiene los artefactos académicos desarrollados para el trabajo de grado:

**"Anclaje Semántico para la Reducción de Errores Lógicos Silenciosos en un Agente Conversacional sobre un Modelo Semántico de Power BI: Un Estudio Piloto Exploratorio"**.

El estudio evalúa si la incorporación de un bloque de contexto semántico (Semantic Anchoring) permite disminuir la frecuencia de errores lógicos silenciosos producidos por un agente conversacional que consulta un modelo semántico de Power BI mediante consultas DAX.

Un error lógico silencioso ocurre cuando el agente devuelve un valor aparentemente correcto y coherente con la pregunta, pero corresponde a una medida diferente a la solicitada por el usuario.

## Objetivo General

Evaluar el efecto de un bloque de contexto semántico inyectado al prompt de un modelo de lenguaje sobre la corrección del valor de negocio en respuestas generadas contra un modelo semántico de Power BI.

## Arquitectura de la Solución

La solución implementada integra:

- Power BI Semantic Model
- API Execute Queries de Power BI
- FastAPI
- Google Colab
- Cloudflare Tunnel
- Microsoft Authentication Library (MSAL)
- Google Gemini
- Context Retrieval mediante INFO.VIEW.TABLES
- Context Retrieval mediante INFO.VIEW.COLUMNS
- Context Retrieval mediante INFO.VIEW.MEASURES

## Diseño Experimental

Se evaluaron dos condiciones:

### Condición A: Sin Anclaje

El modelo recibe únicamente:

- Pregunta del usuario
- Metadatos recuperados del modelo semántico

### Condición B: Con Anclaje Semántico

Además de los metadatos, el modelo recibe:

- Descripciones de medidas
- Sinónimos de negocio
- Reglas de desambiguación

## Variables

### Variable Independiente

Presencia de anclaje semántico.

### Variable Dependiente

Corrección del valor de negocio entregado al usuario.

## Resultados Principales

### Corrida 1

| Condición | Aciertos |
|------------|-----------|
| Sin Anclaje | 1/4 |
| Con Anclaje | 4/4 |

Se observó una mejora descriptiva en la exactitud de las respuestas cuando se utilizó el anclaje semántico.

## Hallazgos

- Se identificó el fenómeno denominado Error Lógico Silencioso.
- Las medidas homónimas son una fuente frecuente de ambigüedad semántica.
- El anclaje semántico parece mejorar la selección de métricas en escenarios ambiguos.
- La corrección del valor de negocio constituye una métrica complementaria a la exactitud de ejecución utilizada en Text-to-SQL.

## Estructura del Repositorio

```text
.
├── notebooks/
│   └── Agente_PowerBI_Colab.ipynb
│
├── data/
│   ├── preguntas_evaluacion.csv
│   ├── resultados_corrida1.csv
│   └── resultados_corrida2.csv
│
├── prompts/
│   └── anclaje_semantico.txt
│
├── docs/
│   ├── Proyecto_Grado_Julian_Restrepo_FINAL.pdf
│   └── figuras/
│
├── src/
│   ├── agent/
│   ├── auth/
│   ├── dax/
│   └── evaluation/
│
└── README.md
```

## Requisitos Técnicos

- Python 3.13
- FastAPI
- Uvicorn
- MSAL
- OpenAI SDK
- Google Gemini API
- Power BI REST API
- Cloudflare Tunnel

## Reproducibilidad

El proyecto utiliza:

- Dataset sintético
- Modelo semántico reproducible
- Preguntas de evaluación documentadas
- Registros completos de ejecución
- Configuración experimental documentada

## Limitaciones

- Tamaño muestral reducido.
- Estudio realizado sobre un único dominio de negocio.
- Dependencia de servicios externos de LLM.
- Interrupción de la Corrida 2 por restricciones del proveedor.

## Autor

Julian Camilo Restrepo Angel

Especialización en Ciencia de Datos y Analítica

Universidad Nacional Abierta y a Distancia (UNAD)
