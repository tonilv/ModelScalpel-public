# Stack tecnológico

## Backend

- **Python 3.12** con **FastAPI** como framework HTTP.
- **Pydantic** para validación y DTOs en la frontera de la API, y
  pydantic-settings para configuración por entorno.
- **SQLite** como persistencia por defecto, tras puertos que admiten también
  una implementación en memoria para pruebas.
- **JWT** para autenticación, con control de acceso por roles jerárquicos.
- **httpx** como cliente HTTP asíncrono hacia los runtimes de inferencia.
- **pytest** con mypy en modo estricto y ruff como puertas de calidad.

## Frontend

- **React 18** con **TypeScript** estricto y **Vite**.
- **Tailwind CSS** sobre un sistema de design tokens con tema oscuro y claro.
- **Recharts** para las visualizaciones de datos.
- **TanStack Query** para el estado de servidor y **Zustand** para el estado
  global de cliente.
- **Vitest** y Testing Library para tests unitarios; **Playwright** para las
  pruebas end-to-end; ESLint y Prettier como puertas de estilo.

## Inferencia de modelos

- **Ollama** y **LM Studio** como runtimes locales, detectados en vivo y
  usados tanto para ejecutar benchmarks como para el juez LLM y la
  generación asistida de casos de prueba.
- Conectores para proveedores cloud (OpenAI, Anthropic, OpenRouter y
  endpoints compatibles) tras un puerto común de adaptadores.

## Operación

- Contenedores gestionados con **Podman** (servidor web y API en un mismo
  pod, con volumen para la persistencia).
- **GitHub Actions** como integración continua: análisis estático, tests con
  umbral de cobertura, arranque y humo de la API, build y pruebas end-to-end.
- Tipografía **Atkinson Hyperlegible** como fuente base de la interfaz por
  su legibilidad.
