# Módulo 1: Requirements Refiner

**"De la Ambigüedad a la Precisión"**

Este módulo construye el Agente 1 del pipeline QualityAI: un agente de IA que transforma requerimientos ambiguos en historias de usuario estructuradas con criterios de aceptación verificables.

## Estructura

```
src/
  contract_a.py   - Schema Pydantic (contrato de salida)
  agent.py        - Implementación del agente
  prompts.py      - System prompt y templates

examples/
  input/          - Requerimientos de ejemplo (4 niveles de complejidad)
  output/         - JSON de salida esperada (Contract A)

docs/
  presentacion.pptx         - Diapositivas del módulo
  guia_practica.md          - Guía paso a paso del taller
  guion_presentador.docx    - Discurso por diapositiva
  plan_detallado_modulo1.md - Plan de 8h acompañadas + 8h autónomas
```

## Ejecución rápida

```bash
# Prerequisitos: Ollama + Gemma 4 instalados
ollama pull gemma3:27b

# Configurar entorno
export QUALITYAI_LLM__PROVIDER=openai
export QUALITYAI_LLM__MODEL=gemma3:27b
export OPENAI_API_KEY=ollama
export OPENAI_BASE_URL=http://localhost:11434/v1

# Ejecutar el agente con un requerimiento de ejemplo
python -c "
from modulo1_requirements_refiner.src.agent import RequirementsRefinerAgent, RequirementsInput
from shared.settings import Settings, LLMConfig

settings = Settings(llm=LLMConfig(provider='openai', model='gemma3:27b'))
agent = RequirementsRefinerAgent(settings)
input_data = RequirementsInput(
    requirements_text=open('modulo1_requirements_refiner/examples/input/req_login_simple.txt').read()
)
result = agent.run(input_data, 'test_001')
print(f'Historias generadas: {len(result.user_stories)}')
for s in result.user_stories:
    print(f'  {s.id}: {s.title} ({len(s.acceptance_criteria)} criterios)')
"
```

## Salida → Entrada del Módulo 2

La salida de este agente (JSON validado contra Contract A) es la entrada del Módulo 2 (Test Architect). El archivo se guarda en `pipeline_output/{run_id}/requirements_refiner_output.json`.
