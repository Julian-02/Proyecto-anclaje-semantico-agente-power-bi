# Proyecto de Grado II — UNAD

**Autor:** Julián Camilo Restrepo Ángel
**Director:** Luis Ángel Anillo Arrieta
**Tutora revisora:** Mireya García
**Universidad:** Universidad Nacional Abierta y a Distancia (UNAD)
**Especialización:** Ciencia de Datos y Analítica
**Fecha:** diciembre de 2026

## Descripción

Repositorio académico del piloto exploratorio sobre un **agente conversacional
que consulta un modelo semántico de Power BI** y el efecto del **anclaje
semántico** en la reducción de errores lógicos silenciosos.

El estudio se ejecuta sobre un **MVP (Minimum Viable Product) con datos
sintéticos** de estructura equivalente a un tablero empresarial real de
seguimiento presupuestal. No se emplean cifras operativas de ninguna
organización.

## Estructura del repositorio

```
.
├── notebooks/
│   └── Agente_PowerBI_Colab.ipynb        # Cuaderno Google Colab con el agente
├── data/
│   ├── preguntas_evaluacion.csv          # Conjunto de evaluación (12 preguntas)
│   ├── resultados_corrida1.csv           # Corrida 1 — línea base (septiembre)
│   └── resultados_corrida2.csv           # Corrida 2 — con anclaje (diciembre)
├── prompts/
│   └── anclaje_semantico.txt             # Bloque literal de anclaje
├── docs/
│   ├── Proyecto_Grado_Julian_Restrepo_FINAL.pdf
│   └── figuras/                          # Figuras del documento
├── src/
│   ├── agent/                            # Módulos del agente (FastAPI)
│   ├── auth/                             # Autenticación MSAL Device Code Flow
│   ├── dax/                              # Medidas y consultas DAX
│   └── evaluation/                       # Rutinas de evaluación
└── README.md
```

## Reproducción

1. Clonar el repositorio.
2. Abrir `notebooks/Agente_PowerBI_Colab.ipynb` en Google Colab.
3. Configurar las credenciales MSAL y las claves de Google Gemini.
4. Ejecutar las celdas de configuración y luego la celda de evaluación.
5. Los resultados se escriben en `data/resultados_corridaN.csv`.

## Instrucciones de autenticación

El cuaderno usa **Device Code Flow (MSAL)**. Al ejecutar la celda de
autenticación, Colab muestra un código y una URL; abrir la URL en el
navegador, pegar el código y autorizar con la cuenta institucional con
permisos sobre el modelo semántico del MVP.

## Modelo de lenguaje

- **Modelo actual:** `gemini-flash-latest` (API Gemini de Google).
- **Modelo anterior:** `gemini-2.5-flash` (descontinuado en septiembre de 2026).
- **Nivel:** gratuito (15 req/min, cuota diaria limitada).
- **Manejo de rate limit:** `time.sleep(5)` entre llamadas y reintentos con
  backoff al recibir HTTP 429.

## Taxonomía de errores

Dos ejes de codificación:
- **Eje de manifestación:** silencioso (sí / no).
- **Eje de causa técnica:** interpretación errónea de métrica, falla de enlace
  de esquema, otros.

En la Corrida 1 sin anclaje, P02, P03 y P09 son errores silenciosos en el
eje de manifestación (tres, no dos; ver documento final para la discusión).

## Limitaciones declaradas

- Tamaño muestral reducido (cuatro preguntas pareadas en la Corrida 1).
- Codificación por un único evaluador (sin kappa de Cohen).
- Repeticiones no independientes (misma sesión del modelo).
- Cuota diaria del nivel gratuito de Gemini agotada tras 13 ejecuciones.
- Dos salidas crudas de la Corrida 1 (P01 y P09 con anclaje) no fueron
  conservadas; declaradas honestamente en la columna *Evidencia* de la
  Tabla 3 del documento.

## Licencia y uso

Material académico del Proyecto de Grado II de Julián Restrepo en la UNAD.
Uso con fines evaluativos por parte del asesor y la tutora revisora.

## Contacto

- **Autor:** Julián Camilo Restrepo Ángel
- **Correo institucional:** jcrestrepo (UNAD)
- **Correo laboral:** juliancamilorestrepo@gmail.com
