# Chatbot MVP - Clasificador de Intenciones + RAG

Chatbot para un gimnasio que entiende qué quiere el usuario y responde con información real. Usa BERT en español para clasificar intenciones, RAG para buscar en la base de conocimiento y Mistral para generar respuestas.

## Cómo funciona

```
Usuario escribe → BERT detecta intención → RAG busca info → Mistral responde
```

Ejemplo:

- Usuario: "cuánto cuesta apuntarse"
- BERT: intención = `consulta_precio`
- RAG: encuentra tarifas en la base de conocimiento
- Mistral: "La Tarifa Libre cuesta 49,90€/mes sin permanencia..."

## Stack técnico

- **Clasificador**: `bert-base-spanish-wwm-cased`
- **Embeddings**: `paraphrase-multilingual-MiniLM-L12-v2` (sentence-transformers)
- **Búsqueda**: FAISS
- **Generación**: `Mistral-7B-Instruct-v0.2` (cuantizado 4-bit)
- **Framework**: Hugging Face Transformers

## Intenciones que detecta

10 categorías para un gimnasio:

| Intención | Ejemplos |
|-----------|----------|
| `inscribirse` | "quiero hacerme socio", "cómo me inscribo" |
| `consulta_precio` | "cuánto cuesta al mes", "precio matrícula" |
| `clases_grupales` | "horario de spinning", "tenéis yoga" |
| `entrenador_personal` | "quiero un PT", "precio entrenador" |
| `consulta_horario` | "a qué hora abrís", "abiertos domingos" |
| `consulta_financiacion` | "se puede pagar a plazos" |
| `cancelar_baja` | "quiero darme de baja" |
| `problema_acceso` | "no funciona mi pulsera" |
| `info_general` | "tenéis parking", "dónde estáis" |
| `cambiar_plan` | "quiero pasar a premium" |

## Base de conocimiento

Información estructurada en JSON para que el RAG pueda buscar:

```
knowledge_base/
├── 01_datos_generales.json    → Contacto, horarios, ubicación
├── 02_tarifas_precios.json    → Cuotas, PT, nutrición, fisio
├── 03_equipo_profesional.json → Entrenadores, monitores
├── 04_clases_colectivas.json  → 13 clases con horarios
├── 05_pagos_financiacion.json → Métodos de pago
├── 06_alta_reservas.json      → Proceso de alta
├── 07_bajas_cancelaciones.json → Política de bajas
└── 08_faq.json                → 40 preguntas frecuentes
```

## Estructura del proyecto

```
├── Chatbot_MVP_Intent_Classification_+_RAG.ipynb
├── knowledge_base/
│   └── (8 archivos JSON)
├── gimnasio atlas fitness.pdf
└── README.md
```

## Para probarlo

Abre el notebook en Google Colab o Jupyter. Ejecuta celda a celda.

Necesitas:
- Python 3.8+
- GPU (para Mistral cuantizado)

## Pipeline del notebook

1. **Celdas 1-6**: Clasificador de intenciones (BERT)
2. **Celdas 7-12**: Sistema RAG (embeddings + FAISS)
3. **Celdas 13-17**: Generación de respuestas (Mistral-7B)

## Modelos utilizados

| Modelo | Uso | Parámetros |
|--------|-----|------------|
| `bert-base-spanish-wwm-cased` | Clasificar intención | 110M |
| `paraphrase-multilingual-MiniLM-L12-v2` | Embeddings RAG | 118M |
| `Mistral-7B-Instruct-v0.2` | Generar respuesta | 7B (4-bit) |

---

MVP funcional.
