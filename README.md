# Chatbot MVP - Clasificador de Intenciones

Un chatbot sencillo que entiende qué quiere decir el usuario. Usamos BERT en español para clasificar mensajes en categorías.

## Explicación

La idea es simple: alguien escribe "quiero darme de alta en el gym" y el bot entiende que quiere **inscribirse**. Alguien pregunta "cuánto cuesta la cuota mensual" y detecta que es una **consulta de precio**.

Esto es la base de cualquier chatbot decente. Primero entender la intención, después responder.

## Stack técnico

- **Modelo base**: `bert-base-spanish-wwm-cased` (BERT entrenado específicamente en español)
- **Framework**: Hugging Face Transformers
- **Tipo de tarea**: Clasificación de secuencias (sequence classification)

## Intenciones que detecta

El bot clasifica mensajes en 10 categorías pensadas para un gimnasio/centro fitness:

| Intención | Ejemplos |
|-----------|----------|
| `inscribirse` | "quiero hacerme socio", "cómo me inscribo" |
| `consulta_precio` | "cuánto cuesta al mes", "precio matrícula" |
| `clases_grupales` | "horario de spinning", "tenéis yoga" |
| `entrenador_personal` | "quiero un personal trainer", "precio entrenador", "plan personalizado" |
| `consulta_horario` | "a qué hora abrís", "abiertos domingos" |
| `consulta_financiacion` | "se puede pagar a plazos", "financiación" |
| `cancelar_baja` | "quiero darme de baja", "cancelar suscripción" |
| `problema_acceso` | "no funciona mi pulsera", "problema con la app" |
| `info_general` | "tenéis parking", "dónde estáis" |
| `cambiar_plan` | "quiero pasar a premium", "upgrade membresía" |

## Cómo funciona

1. **Tokenización**: El texto se convierte en números que el modelo entiende
2. **BERT procesa**: El modelo analiza el contexto de cada palabra
3. **Clasificación**: Una capa final decide la intención más probable

```python
# Ejemplo básico
texto = "quiero apuntarme al gym"
→ tokenizar → BERT → softmax → "inscribirse" (87% confianza)
```

## Dataset

80 ejemplos escritos a mano, 8 por cada intención. Es poco, pero suficiente para un MVP. En producción habría que meter más datos y más variados.

Split:

- Train: 64 ejemplos (80%)
- Test: 16 ejemplos (20%)

## Hiperparámetros del entrenamiento

```
Épocas: 10
Batch size: 8
Learning rate: 2e-5
Scheduler: cosine
Weight decay: 0.01
```

## Estructura del proyecto

```
├── P010226_Chatbot_MVP_Intent_Classification_+_RAG.ipynb   # Todo el código
└── README.md
```

## Para probarlo

Abre el notebook en Google Colab o Jupyter. Todo está pensado para ejecutarse celda a celda.

Necesitas:

- Python 3.8+
- GPU recomendada (aunque funciona en CPU, va más lento)

## Próximos pasos

- [ ] Ampliar el dataset con más ejemplos reales
- [ ] Añadir la parte de RAG para respuestas contextuales
- [ ] Probar con otros modelos (RoBERTa, DistilBERT)
- [ ] Crear una API para integrarlo en un frontend

## Notas

Este es un MVP, no está pensado para producción directa. El objetivo es demostrar el concepto de clasificación de intenciones como primer paso de un chatbot.

---

Seguiré actualizando el README con más información.
