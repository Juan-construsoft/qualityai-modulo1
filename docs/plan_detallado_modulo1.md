# Módulo 1: Requirements Refiner — Plan Detallado (v2)
## "De la Ambigüedad a la Precisión"

**Duración total:** 16 horas (8h acompañadas + 8h autónomas)

**Objetivo terminal:** El estudiante construye un agente de IA con base de conocimiento institucional (RAG) que transforma requerimientos ambiguos en historias de usuario verificables según estándares IEEE 830 e ISO 25010, usando Ollama + Gemma 4 y embeddings de Hugging Face.

**Tres capas del módulo:**
- Capa 1 — Calidad de Software (el POR QUÉ): IEEE 830, ISO 25010, CMMI-DEV
- Capa 2 — Ingeniería de Requerimientos (el QUÉ): ambigüedades, historias de usuario, Given/When/Then
- Capa 3 — IA Aplicada a Calidad (el CÓMO): LLMs, embeddings, RAG, Pydantic

---

## SESIÓN ACOMPAÑADA (8 horas)

### BLOQUE 1: Calidad en Requerimientos + Fundamentos IA (2 horas)
**Hora: 0:00 — 2:00**

#### 1.1 Apertura: ¿Por qué Calidad desde los Requerimientos? (25 min)
**Teoría — Estándares de calidad**

Contenido:
- El dato: 56% de los defectos se originan en requerimientos (Boehm & Basili, 2001)
- Regla de Boehm: costo de corrección 1x→5x→10x→20x→100x por fase
- IEEE 830 / ISO 29148: las 8 características de un buen requerimiento
  - Correcta, No ambigua, Completa, Consistente, Priorizada, Verificable, Modificable, Trazable
  - Énfasis: el Agente 1 automatiza la verificación de 4 de estas 8
- ISO 25010: modelo de calidad del producto
  - Palabras ambiguas mapean a categorías ISO: "rápido" → rendimiento, "seguro" → seguridad
- CMMI-DEV y la puerta de calidad en requerimientos
  - El agente ES una puerta de calidad automatizada
  - Conexión con Katary: "esto es lo que hacemos manualmente en cada proyecto, ahora lo automatizamos"

Actividad: pregunta al grupo — "¿Quién ha tenido un bug en producción que se pudo haber evitado con un mejor requerimiento?"

#### 1.2 Agentes de IA: Conceptos Fundamentales (20 min)
**Teoría — IA aplicada**

Contenido:
- Definición de agente: percibe, razona, actúa para lograr un objetivo
- Diferencia con chatbots (reactivos) y pipelines estáticos (sin razonamiento)
- Taxonomía: reactivos, con estado, BDI, basados en LLM
- Nuestros agentes: LLM como motor + prompts como instrucciones + Pydantic como contrato
- El pipeline QualityAI: 4 agentes, cada uno es una puerta de calidad especializada

#### 1.3 La Visión Completa: De Texto a Reporte de Calidad (15 min)
**Teoría — Arquitectura**

Contenido:
- Pipeline: Texto → [Agente 1 + KB] → JSON → [Agente 2] → .feature → [Agente 3] → código → [Agente 4] → reporte
- ¿Por qué 4 agentes? Responsabilidad única, depuración, evolución independiente
- La base de conocimiento como memoria institucional
  - 120+ historias del SGC de Katary como referencia de calidad
  - Embeddings + ChromaDB para búsqueda semántica
  - RAG: el agente "recuerda" cómo Katary ha resuelto casos similares
- Anticipar: "Hoy construimos el Agente 1. Cada módulo construye uno hasta tener el pipeline completo."

#### 1.4 LLMs Locales + Embeddings: El Stack Tecnológico (20 min)
**Teoría — Herramientas de IA**

Contenido:
- LLMs Locales: Ollama + Gemma 4
  - Ventajas: costo $0, privacidad, sin internet, velocidad
  - Trade-off: menos capaz que GPT-4/Claude → prompts más cuidadosos
  - API compatible con OpenAI en localhost:11434
- Embeddings: representación numérica del significado
  - Analogía: "coordenadas en un espacio de significado"
  - Similitud coseno: textos similares en significado → vectores cercanos
  - Modelos de Hugging Face: MiniLM (rápido), e5-large (mejor español), bge-m3 (estado del arte)
- ChromaDB: base de datos vectorial local
  - Almacena vectores + metadatos, busca los más similares
- RAG: busca contexto relevante en KB → enriquece el prompt → LLM genera con contexto institucional

#### 1.5 Setup en Vivo (40 min)
**Práctica guiada — TODOS siguen en sus máquinas**

Paso 1: Instalar y verificar Ollama + Gemma 4 (15 min)
```bash
ollama pull gemma3:27b
ollama run gemma3:27b "Responde SOLO con JSON: {\"status\": \"ok\"}"
curl http://localhost:11434/api/generate -d '{"model":"gemma3:27b","prompt":"JSON: {\"ok\":true}","stream":false}'
```

Paso 2: Clonar repositorio y entorno Python (10 min)
```bash
git clone https://github.com/katary-software/qualityai.git
cd qualityai && python -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
```

Paso 3: Instalar dependencias de IA (10 min)
```bash
pip install sentence-transformers chromadb
```

Paso 4: Verificar embeddings (5 min)
```python
from sentence_transformers import SentenceTransformer
model = SentenceTransformer('sentence-transformers/all-MiniLM-L6-v2')
v = model.encode("historia de usuario de prueba")
print(f"Embedding generado: {len(v)} dimensiones")  # 384
```

**Punto de control:** TODOS deben tener Ollama + embeddings funcionando.

---

### BLOQUE 2: El Problema — Ambigüedad en Requerimientos (2 horas)
**Hora: 2:00 — 4:00**

#### 2.1 Tipos de Ambigüedad (20 min)
**Teoría — Ingeniería de requerimientos**

- Léxica: una palabra, múltiples significados ("rápido", "grande", "eficiente")
- Sintáctica: estructura gramatical permite múltiples lecturas
- Semántica: palabras claras, significado conjunto ambiguo
- Pragmática: falta contexto para interpretar

Cada tipo se ejemplifica con requerimientos reales adaptados del SGC de Katary.

#### 2.2 Ejercicio Grupal: Detectar Ambigüedades (40 min)
**Práctica — Trabajo en equipos**

Requerimiento 1 (del SGC de Katary):
> "El sistema de gestión de proyectos debe permitir a los líderes crear y administrar proyectos de forma eficiente..."

Dinámica: individual (5 min) → parejas (5 min) → grupo (15 min) → discusión (15 min)
Meta: encontrar las 8+ ambigüedades, clasificarlas por tipo, proponer resoluciones.

#### 2.3 Historias de Usuario: El Formato (15 min)
**Teoría — Estructura y anti-patrones**

- Formato: Como [ROL], quiero [ACCIÓN], para que [BENEFICIO]
- Criterios INVEST (énfasis en T: Testable)
- Anti-patrones: historias épicas, sin criterios negativos, criterios vagos

#### 2.4 Criterios de Aceptación: Given/When/Then (20 min)
**Teoría — El corazón del módulo**

- Formato y origen (BDD, Dan North, 2006)
- Buenos vs Malos criterios: la regla "si no tiene números, es ambiguo"
- Casos negativos y valores límite: el 80% de los bugs
- Conexión con IEEE 830: Given/When/Then garantiza "verificable" y "no ambiguo"

#### 2.5 Ejercicio: Transformar Ambigüedades en Historias (25 min)
**Práctica — Trabajo en equipos**

Cada equipo toma 2 ambigüedades del ejercicio anterior y las transforma en:
- Historia de usuario completa (As a / I want / So that)
- 2 criterios Given/When/Then (positivo + negativo)
- Datos de ejemplo y valores límite

---

### BLOQUE 3: La Herramienta — Prompt Engineering + Contrato (2 horas)
**Hora: 4:00 — 6:00**

#### 3.1 Diseño Colaborativo del Contract A (30 min)
**Práctica — Los estudiantes diseñan ANTES de ver el real**

- Pregunta: "¿Qué campos necesita el Agente 2 para generar tests Gherkin?"
- Equipos proponen campos del JSON de salida
- Revelación: comparar con contract_a.py real
- Discusión: ¿qué faltó? ¿qué sobra? ¿entienden las validaciones Pydantic?

#### 3.2 Prompt Engineering: Conceptos y Técnicas (15 min)
**Teoría**

- System prompt con rol experto
- Few-shot examples (ahora dinámicos con RAG)
- Output formatting (forzar JSON)
- Chain of thought (analizar → resolver → estructurar)

#### 3.3 Design by Contract para Agentes (15 min)
**Teoría**

- Bertrand Meyer, 1986: precondición, postcondición, invariante
- Aplicado al Agente 1: texto no vacío → JSON válido Contract A → trazabilidad
- Pydantic como implementación ejecutable del contrato

#### 3.4 Construcción Iterativa del Prompt (40 min)
**Práctica guiada — 4 iteraciones con Ollama**

Iteración 1: prompt mínimo → evaluar output (10 min)
Iteración 2: agregar formato JSON → evaluar mejora (10 min)
Iteración 3: agregar reglas de calidad + IEEE 830 → evaluar (10 min)
Iteración 4: comparar con prompt real del proyecto → discutir mejoras (10 min)

#### 3.5 La Base de Conocimiento y RAG (20 min)
**Teoría + Demo en vivo**

- Concepto: la KB como "memoria institucional de Katary"
- Demo: cargar katary_stories.json en ChromaDB
- Demo: buscar historias similares dado un requerimiento nuevo
- Demo: cómo el prompt cambia con el contexto de la KB
- Mostrar la diferencia de output: sin RAG vs con RAG

---

### BLOQUE 4: Integración — El Agente Completo (2 horas)
**Hora: 6:00 — 8:00**

#### 4.1 Anatomía del Agente con RAG (20 min)
**Revisión de código guiada**

- shared/base_agent.py: conexión LLM, validación, persistencia
- src/knowledge_base.py: embeddings, ChromaDB, búsqueda semántica
- src/agent_rag.py: cómo integra KB + LLM + Contract A
- src/prompts_rag.py: prompt dinámico con contexto institucional

#### 4.2 Ejecutar el Agente con los 3 Niveles de Complejidad (30 min)
**Práctica — Ejecución y evaluación**

Nivel 1 (simple): req_login_simple.txt
Nivel 2 (medio): req_inventario_medio.txt
Nivel 3 (complejo): req_evaluacion_complejo.txt

Para cada uno: ejecutar con RAG, evaluar output, comparar con lo que generaron a mano en el Bloque 2.

#### 4.3 Evaluación del Output con Rúbrica IEEE 830 (30 min)
**Práctica — Evaluación crítica**

Rúbrica alineada a IEEE 830:

| Criterio (IEEE 830) | 1 (Deficiente) | 3 (Aceptable) | 5 (Excelente) |
|---------------------|---------------|---------------|---------------|
| No ambiguo | > 50% criterios ambiguos | Mayoría claros | Todos con datos concretos |
| Completo | Falta > 50% funcionalidad | Cubre lo principal | Todo + negativos + límites |
| Verificable | > 50% no testeables | Mayoría verificables | Todos con Given/When/Then y datos |
| Trazable | Sin vínculo al original | Parcialmente trazable | Cada criterio rastreable |
| Calidad KB (RAG) | No usa contexto | Usa contexto parcialmente | Refleja estilo y profundidad Katary |

#### 4.4 Comparar: Sin RAG vs Con RAG (20 min)
**Práctica — El momento "aha"**

Ejecutar el MISMO requerimiento con el agente básico (sin KB) y con RAG (con KB).
Comparar outputs lado a lado. Discutir:
- ¿Cuántas más ambigüedades detectó?
- ¿Los criterios son más específicos al dominio?
- ¿Los datos de ejemplo son más realistas?

#### 4.5 Cierre y Preparación para Trabajo Autónomo (20 min)
**Discusión grupal**

- ¿Qué nota le ponen al agente como analista de requerimientos?
- ¿Lo contratarían? ¿Con qué supervisión?
- ¿Qué le mejorarían?
- Explicar el trabajo autónomo y entregables

---

## TRABAJO AUTÓNOMO (8 horas)

### Parte A: Fundamentos (4 horas)

#### Actividad 1: Proyecto y Requerimientos (1h)
- Seleccionar proyecto real (propio o proporcionado)
- Escribir 3 requerimientos DELIBERADAMENTE ambiguos (realistas, al menos 3 ambigüedades c/u)
- Clasificar cada ambigüedad según IEEE 830 (qué característica viola)

#### Actividad 2: Ejecución y Evaluación (1.5h)
- Ejecutar Agente 1 (con RAG) con cada requerimiento
- Guardar los 3 JSONs de salida
- Evaluar con rúbrica IEEE 830 (tabla del Bloque 4)
- Validar JSONs contra Contract A con Pydantic

#### Actividad 3: Mejoras al Prompt (1.5h)
- Proponer e implementar 2 mejoras al prompt
- Ejecutar antes/después con evidencia
- Documentar: qué problema resuelve, por qué funciona

### Parte B: Avanzada — Base de Conocimiento Propia (4 horas)

#### Actividad 4: Construir KB de Dominio (2h)
- Recopilar 10-15 historias de usuario de su proyecto (o del dominio que eligieron)
- Formatear como JSON siguiendo la estructura de katary_stories.json
- Cargar en ChromaDB usando knowledge_base.py
- Verificar que la búsqueda semántica funcione con sus datos

#### Actividad 5: Comparar RAG vs Sin RAG (1h)
- Ejecutar los 3 requerimientos de la Actividad 2 SIN RAG (agente básico)
- Ejecutar los mismos CON su KB personalizada
- Comparar outputs lado a lado
- Documentar: ¿qué mejoró? ¿qué no cambió? ¿por qué?

#### Actividad 6: Reflexión Fundamentada (1h)
Ensayo 600-1000 palabras:
1. ¿El agente cumple IEEE 830? ¿En qué características es fuerte/débil?
2. ¿El RAG con KB propia mejoró significativamente el output? ¿Por qué?
3. ¿Qué modelo de embeddings usó? ¿Probó alternativas? ¿Cuál fue mejor para español?
4. ¿Qué información adicional debería incluir el Contract A para el Agente 2?
5. Propuesta: ¿cómo integraría esto en el proceso de calidad de su empresa/proyecto?

### Criterios de Evaluación

| Criterio | Peso |
|----------|------|
| Requerimientos ambiguos realistas + clasificación IEEE 830 | 15% |
| Evaluación crítica del output con rúbrica | 20% |
| Mejoras al prompt con evidencia | 20% |
| Base de conocimiento propia funcional | 25% |
| Reflexión con argumentos técnicos | 20% |

---

## ESTRUCTURA DE ARCHIVOS DEL MÓDULO

```
modulo1_requirements_refiner/
├── src/
│   ├── contract_a.py           # Schema Pydantic (Contract A)
│   ├── agent.py                # Agente básico (sin RAG)
│   ├── agent_rag.py            # Agente con RAG (versión avanzada)
│   ├── prompts.py              # Prompt básico
│   ├── prompts_rag.py          # Prompt con contexto dinámico (RAG)
│   ├── knowledge_base.py       # Embeddings + ChromaDB + búsqueda semántica
│   └── __init__.py
├── tests/
│   └── test_contract_a.py
├── examples/
│   ├── input/                  # Requerimientos de ejemplo (4 niveles)
│   ├── output/                 # JSON esperado (Contract A)
│   └── knowledge_base/         # Historias del SGC para la KB
│       └── katary_stories.json # 15 historias de referencia CMMI-DEV L3
├── docs/
│   ├── presentacion.pptx
│   ├── guia_practica.md
│   ├── guion_presentador.docx
│   └── plan_detallado_modulo1.md  # Este documento
└── README.md
```

## DEPENDENCIAS PYTHON

```
# requirements.txt del Módulo 1
pydantic>=2.0
pydantic-settings>=2.0
openai>=1.0            # Cliente compatible con Ollama
rich>=13.0             # Console output
sentence-transformers  # Embeddings de Hugging Face
chromadb               # Base de datos vectorial
```
