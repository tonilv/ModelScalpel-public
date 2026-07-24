# Stack tecnológico

Tecnologías por capa y el motivo de cada elección.

## Backend

| Tecnología | Papel | Por qué |
|---|---|---|
| Python 3.12 + FastAPI | API REST y SSE | Tipado moderno, rendimiento asíncrono y OpenAPI generado |
| Pydantic + pydantic-settings | Validación, DTOs y configuración por entorno | La frontera de la API valida todo lo que entra y sale; el dominio queda libre de frameworks |
| SQLite | Persistencia por defecto | Cero operación para un despliegue personal o de equipo; vive tras un puerto y es sustituible |
| JWT | Autenticación con roles jerárquicos | Sesiones sin estado en el servidor, renovables |
| httpx | Cliente HTTP asíncrono | Conexión con los runtimes de inferencia, con transporte simulable en tests |
| pytest + mypy (estricto) + ruff | Puertas de calidad | Cobertura mínima obligatoria, tipado estricto y estilo uniforme |

## Frontend

| Tecnología | Papel | Por qué |
|---|---|---|
| React 18 + TypeScript + Vite | SPA | Tipado estricto de extremo a extremo y arranque de desarrollo instantáneo |
| Tailwind CSS + design tokens | Estilo con tema oscuro y claro | Los tokens por tema permiten cambiar de apariencia sin tocar componentes |
| Recharts | Visualizaciones | Radar, dispersión con frontera de Pareto, rankings con barras de error |
| TanStack Query | Estado de servidor | Caché, invalidación y estados de carga declarativos contra los puertos |
| Zustand | Estado global de cliente | Sesión, selección de trabajo, tema y notificaciones con mínima ceremonia |
| Vitest + Testing Library | Tests unitarios | Dominio y hooks probados con dobles, sin red |
| Playwright | Pruebas end-to-end | Flujos completos contra la aplicación real |
| ESLint + Prettier | Estilo | Cero warnings como política |

## Inferencia de modelos

| Pieza | Papel |
|---|---|
| Ollama | Runtime local: detección de modelos instalados, descargas con progreso, ejecución de benchmarks y juez LLM |
| LM Studio | Segundo runtime local tras el mismo puerto de adaptadores |
| Conectores cloud | OpenAI, Anthropic, OpenRouter y endpoints compatibles, bajo el mismo contrato que los locales |

La decisión estructural: locales y cloud comparten puerto. Ninguna
comparativa privilegia a un mundo sobre el otro y añadir un proveedor nuevo
es escribir un adaptador.

## Operación

| Pieza | Papel |
|---|---|
| Podman | Contenedores del servidor web y la API en un mismo pod, con volumen para la persistencia |
| GitHub Actions | Integración continua: análisis estático, tests con umbral de cobertura, arranque y humo de la API, build y pruebas end-to-end |
| Atkinson Hyperlegible | Tipografía base de la interfaz, elegida por legibilidad |
