# Módulo 1 — Guía Práctica del Taller
## Agente 1: Requirements Refiner

**Duración:** 4 horas de taller acompañado + 8 horas de trabajo autónomo
**Prerequisitos:** Python 3.11+, Ollama instalado, editor de código

---

## Parte 0: Preparación del Entorno (antes del taller)

### Instalar Ollama

```bash
# Linux/macOS
curl -fsSL https://ollama.com/install.sh | sh

# Windows: descargar desde https://ollama.com/download
```

### Descargar Gemma 4

```bash
# Descargar el modelo (puede tomar varios minutos según tu conexión)
ollama pull gemma3:27b

# Si tu máquina tiene menos de 16GB RAM, usa la versión ligera:
ollama pull gemma3:12b
```

### Verificar que funciona

```bash
# Debe responder con un JSON
ollama run gemma3:27b "Responde SOLO con un JSON válido: {\"nombre\": \"tu nombre\", \"rol\": \"tu rol\"}"
```

### Verificar la API REST

```bash
# Ollama expone una API compatible con OpenAI en localhost:11434
curl http://localhost:11434/api/generate -d '{
  "model": "gemma3:27b",
  "prompt": "Hola, responde solo con JSON: {\"status\": \"ok\"}",
  "stream": false
}'
```

### Clonar el repositorio del curso

```bash
git clone https://github.com/katary-software/qualityai.git
cd qualityai
python -m venv .venv
source .venv/bin/activate  # Linux/macOS
# .venv\Scripts\activate   # Windows

pip install -e ".[dev]"
```

---

## Parte 1: Análisis Grupal de Requerimientos Ambiguos (30 min)

### Ejercicio 1.1: Detectar ambigüedades

Lee el siguiente requerimiento real (adaptado del SGC de Katary):

> "El sistema de gestión de proyectos debe permitir a los líderes de proyecto
> crear y administrar proyectos de forma eficiente. Los usuarios deben poder
> asignar tareas a los miembros del equipo y hacer seguimiento del progreso.
> El sistema debe generar reportes adecuados para la gerencia. La interfaz
> debe ser intuitiva y el sistema debe responder rápidamente."

**Instrucciones:**
1. Individualmente, subraya cada palabra o frase ambigua (2 minutos)
2. En parejas, comparen sus hallazgos y discutan (3 minutos)
3. En grupo, completen esta tabla:

| # | Texto Ambiguo | Tipo de Ambigüedad | ¿Por qué es ambiguo? | Propuesta de resolución |
|---|---------------|--------------------|-----------------------|-------------------------|
| 1 | "eficiente"   | Léxica             | No define métricas    | "Crear proyecto en < 5 clicks, < 30 segundos" |
| 2 | "adecuados"   | ?                  | ?                     | ? |
| 3 | "intuitiva"   | ?                  | ?                     | ? |
| 4 | "rápidamente" | ?                  | ?                     | ? |
| 5 | ?             | ?                  | ?                     | ? |

**Pista:** Hay al menos 8 palabras/frases ambiguas en este texto.

### Ejercicio 1.2: Transformar a Given/When/Then

Toma una de las ambigüedades resueltas y escribe un criterio de aceptación completo:

```
GIVEN (Dado): [estado inicial del sistema]
WHEN (Cuando): [acción del usuario]
THEN (Entonces): [resultado esperado verificable]
```

**Ejemplo:**
```
GIVEN un líder de proyecto autenticado en el sistema
WHEN crea un nuevo proyecto ingresando nombre, fecha inicio, fecha fin y equipo
THEN el sistema crea el proyecto en menos de 2 segundos
  AND muestra la confirmación "Proyecto [nombre] creado exitosamente"
  AND el proyecto aparece en la lista de proyectos activos
```

**Pregunta para discusión:** ¿Podría una máquina verificar automáticamente
si este criterio se cumple? Si no, ¿qué le falta?

---

## Parte 2: Diseño Colaborativo del Contract A (45 min)

### Ejercicio 2.1: ¿Qué necesita el Agente 2?

Antes de ver el schema que ya existe, diseñemos uno desde cero.

**Contexto:** El Agente 2 (Test Architect) va a recibir la salida del Agente 1
y va a generar escenarios de prueba en Gherkin. ¿Qué información necesita?

**Instrucciones:**
1. En equipos de 2-3 personas, discutan y propongan los campos del JSON
   de salida del Agente 1 (15 minutos)
2. Cada equipo presenta su propuesta (2 min por equipo)
3. Discusión grupal: ¿qué campos son esenciales? ¿cuáles son opcionales?

**Guía para la discusión:**
- ¿El Agente 2 necesita ver el texto original del requerimiento? ¿Para qué?
- ¿Cómo se identifica cada historia de usuario? ¿Necesita un ID?
- ¿Los criterios de aceptación necesitan datos de ejemplo? ¿Por qué?
- ¿Debemos registrar las ambigüedades que encontramos? ¿Para qué sirve eso?
- ¿Qué pasa si el Agente 1 asume algo? ¿Cómo lo marcamos?

### Ejercicio 2.2: Comparar con el schema real

Ahora veamos el Contract A que ya está implementado:

```bash
# Abrir el archivo del contrato
cat src/models/contract_a.py
```

**Preguntas de reflexión:**
1. ¿Qué campos no se les ocurrieron y por qué son importantes?
2. ¿Propusieron algo que el schema actual no tiene? ¿Debería incluirse?
3. ¿Entienden las validaciones de Pydantic (min_length, pattern, etc.)?

### Ejercicio 2.3: Crear un modelo Pydantic básico

Escriban un modelo Pydantic simplificado para una historia de usuario:

```python
# archivo: ejercicio_contract.py
from pydantic import BaseModel, Field
from typing import Optional

class MiCriterioAceptacion(BaseModel):
    """Definan los campos que crean necesarios."""
    # id: str = ...
    # given: str = ...
    # when: str = ...
    # then: str = ...
    pass  # <-- reemplazar con sus campos

class MiHistoriaUsuario(BaseModel):
    """Definan los campos que crean necesarios."""
    pass  # <-- reemplazar con sus campos

# Probar con datos
if __name__ == "__main__":
    # Crear una instancia con datos de ejemplo
    criterio = MiCriterioAceptacion(
        # ... sus datos aquí
    )
    print(criterio.model_dump_json(indent=2))
```

---

## Parte 3: Construcción del Prompt (60 min)

### Ejercicio 3.1: Escribir el System Prompt

El prompt es el "cerebro" del agente. Vamos a construirlo iterativamente.

**Paso 1: Definir el rol (5 min)**

```python
system_prompt_v1 = """
Eres un Analista de Requerimientos.
Tu trabajo es transformar requerimientos ambiguos en historias de usuario.
"""
```

**Paso 2: Probar con Ollama**

```python
import requests
import json

def call_ollama(system_prompt: str, user_message: str, model: str = "gemma3:27b") -> str:
    """Llamar a Ollama usando su API REST."""
    response = requests.post(
        "http://localhost:11434/api/chat",
        json={
            "model": model,
            "messages": [
                {"role": "system", "content": system_prompt},
                {"role": "user", "content": user_message},
            ],
            "stream": False,
        },
    )
    return response.json()["message"]["content"]

# Probar
resultado = call_ollama(
    system_prompt_v1,
    "El sistema debe permitir login de usuarios de forma segura y rápida"
)
print(resultado)
```

**Paso 3: Evaluar y mejorar (iterativo)**

Evalúa la respuesta con estas preguntas:
- ¿Retornó JSON o texto libre?
- ¿Incluyó Given/When/Then?
- ¿Detectó ambigüedades?
- ¿Incluyó casos negativos?

Mejora el prompt y vuelve a probar. Repite al menos 3 veces.

**Paso 4: Agregar formato de salida**

```python
system_prompt_v2 = """
Eres un Analista de Requerimientos Senior con 20 años de experiencia.
Tu trabajo es transformar requerimientos ambiguos en historias de usuario
con criterios de aceptación verificables.

FORMATO DE SALIDA: Responde ÚNICAMENTE con un JSON válido.
No incluyas explicaciones, solo el JSON.

Estructura esperada:
{
  "user_stories": [
    {
      "id": "US-001",
      "title": "...",
      "as_a": "...",
      "i_want": "...",
      "so_that": "...",
      "acceptance_criteria": [
        {
          "id": "AC-001",
          "given": "...",
          "when": "...",
          "then": "..."
        }
      ]
    }
  ]
}
"""
```

**Paso 5: Agregar reglas de calidad**

Agrega reglas para detección de ambigüedades, datos de ejemplo,
valores límite, y casos negativos. Compara con el prompt completo
en `src/agents/requirements_refiner/prompts.py`.

### Ejercicio 3.2: Probar con requerimientos reales

Usa estos 3 requerimientos de complejidad creciente:

**Nivel 1 (simple):**
> "El sistema debe permitir a los usuarios registrarse con email y contraseña"

**Nivel 2 (medio):**
> "El módulo de inventario debe permitir gestionar productos con control
> de stock. Cuando un producto esté por agotarse, el sistema debe alertar
> al administrador."

**Nivel 3 (complejo):**
> "El sistema de evaluación de desempeño debe permitir a los líderes
> evaluar a sus equipos trimestralmente usando competencias configurables.
> El proceso debe ser transparente y los resultados deben ser accesibles
> para RRHH. El sistema debe generar planes de mejora automáticamente."

**Para cada requerimiento, documenta:**
1. ¿Cuántas historias de usuario generó?
2. ¿Los criterios son verificables? ¿Cuáles no lo son?
3. ¿Detectó ambigüedades? ¿Cuáles se le escaparon?
4. ¿Generó casos negativos?
5. ¿El JSON es válido contra el Contract A?

---

## Parte 4: Implementación del Agente (45 min)

### Ejercicio 4.1: Integrar con la clase BaseAgent

Ahora que tienen un prompt que funciona, intégrenlo en la arquitectura
del proyecto:

```bash
# Revisar la clase base
cat src/agents/base.py

# Revisar la implementación del Agente 1
cat src/agents/requirements_refiner/agent.py
```

### Ejercicio 4.2: Configurar para Ollama

Modifiquen `src/config/settings.py` para usar Ollama como proveedor.
La API de Ollama es compatible con OpenAI, así que:

```python
# En .env o como variables de entorno:
QUALITYAI_LLM__PROVIDER=openai
QUALITYAI_LLM__MODEL=gemma3:27b

# La URL de Ollama se configura así:
OPENAI_API_KEY=ollama  # cualquier string, Ollama no requiere key
OPENAI_BASE_URL=http://localhost:11434/v1
```

### Ejercicio 4.3: Ejecutar el pipeline

```bash
# Ejecutar solo el Agente 1 con el ejemplo de biblioteca
python -c "
from src.agents.requirements_refiner import RequirementsRefinerAgent
from src.agents.requirements_refiner.agent import RequirementsInput
from src.config.settings import Settings, LLMConfig

settings = Settings(
    llm=LLMConfig(provider='openai', model='gemma3:27b')
)

agent = RequirementsRefinerAgent(settings)
input_data = RequirementsInput(
    requirements_text=open('examples/input/sample_requirements.txt').read()
)
result = agent.run(input_data, 'test_run_001')
print(f'Historias generadas: {len(result.user_stories)}')
for story in result.user_stories:
    print(f'  {story.id}: {story.title} ({len(story.acceptance_criteria)} criterios)')
"
```

---

## Parte 5: Testing con Requerimientos Reales (60 min)

### Ejercicio 5.1: Requerimientos del SGC de Katary

El profesor proporcionará 3 requerimientos reales del SGC de Katary.
Para cada uno:

1. Ejecuta el Agente 1
2. Valida el output contra el Contract A
3. Evalúa la calidad con esta rúbrica:

| Criterio | 1 (Deficiente) | 3 (Aceptable) | 5 (Excelente) |
|----------|----------------|----------------|---------------|
| Cobertura | Falta > 50% de funcionalidad | Cubre funcionalidad principal | Cubre todo incluyendo edge cases |
| Verificabilidad | > 50% criterios ambiguos | Mayoría verificables | Todos verificables con datos concretos |
| Casos negativos | Ninguno | Algunos | Al menos 1 por cada caso positivo |
| Valores límite | Ninguno | Algunos identificados | Todos los campos numéricos/texto cubiertos |
| Ambigüedades | No detecta ninguna | Detecta las obvias | Detecta y resuelve todas |

### Ejercicio 5.2: Comparar entre equipos

Cada equipo ejecuta el mismo requerimiento con su versión del prompt.
Comparen resultados:

- ¿Quién obtuvo más historias de usuario?
- ¿Quién obtuvo mejor cobertura de casos negativos?
- ¿Qué diferencias en el prompt causaron las diferencias en el output?

---

## Trabajo Autónomo (8 horas)

### Entregable

Un reporte en formato Markdown o Word que contenga:

1. **Proyecto seleccionado** (30 min)
   - Nombre y descripción del proyecto
   - 3 requerimientos escritos deliberadamente ambiguos

2. **Ejecución del Agente 1** (2 horas)
   - Output completo del agente para cada requerimiento
   - Capturas de la ejecución

3. **Evaluación de calidad** (2 horas)
   - Rúbrica aplicada a cada output
   - Análisis: ¿dónde acertó el agente? ¿dónde falló?
   - ¿El JSON es válido contra el Contract A?

4. **Mejoras propuestas** (2 horas)
   - Al menos 2 mejoras al prompt con justificación
   - Antes/después de cada mejora (evidencia)

5. **Reflexión** (1.5 horas)
   - ¿Qué tan confiable es el agente para reemplazar a un analista humano?
   - ¿Qué limitaciones del modelo local (Gemma) encontraste?
   - ¿Qué información adicional debería incluir el Contract A para
     facilitar el trabajo del Agente 2?

### Criterios de evaluación

| Criterio | Peso |
|----------|------|
| Calidad de los requerimientos ambiguos (deliberados y realistas) | 20% |
| Análisis crítico del output del agente | 30% |
| Mejoras propuestas con evidencia | 30% |
| Reflexión fundamentada | 20% |

### Fecha de entrega
Siguiente sesión presencial.
