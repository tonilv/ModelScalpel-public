# ModelScalpel

Documentación técnica de ModelScalpel, una plataforma para analizar, comparar y
seleccionar el modelo de IA más eficiente para cada caso de uso.

> Este repositorio contiene exclusivamente documentación técnica. El código
> fuente del proyecto se desarrolla en un repositorio privado.

## El problema

Elegir modelo de lenguaje suele hacerse por inercia: se contrata el más grande
o el más conocido, sin medir si la tarea concreta lo necesita. El resultado es
pagar capacidades sobrantes en tareas sencillas o, en el extremo contrario,
quedarse corto en tareas críticas. A esto se suma que las cifras de los
proveedores describen benchmarks genéricos, no el caso de uso real de cada
equipo.

ModelScalpel aborda ese problema con una premisa: el modelo exacto no es el
modelo más caro. Cada modelo aporta un valor distinto según la dimensión que se
mire (razonamiento, conocimiento, código, escritura, extracción, capacidad
multilingüe, velocidad), y la única forma fiable de asignar modelo a tarea es
medirlo con las pruebas de cada uno.

## Qué ofrece

- **Catálogo unificado** de modelos locales y de proveedores cloud, puntuados
  en siete dimensiones de capacidad, con precios, contexto y requisitos.
- **Asistente en lenguaje natural**: se describe la necesidad con palabras
  propias y la plataforma propone caso de uso, candidatos y criterios.
- **Arena de benchmarks**: los mismos casos y criterios para todos los
  modelos, con latencia, consumo y estabilidad medidos y progreso en vivo.
- **Suites de pruebas** definidas por el usuario: cada caso con su criterio de
  éxito (reglas objetivas o un juez LLM con rúbrica multi-criterio), su peso y
  sus etiquetas. Incluye un generador de casos asistido por IA con revisión
  humana obligatoria.
- **Estudios**: experimentos que cruzan modelo, plantilla de prompt y
  temperatura sobre una suite, con intervalos de confianza, detección de
  empate técnico y conclusiones generadas a partir de los datos.
- **Informe de decisión**: recomendación explicable del modelo más pequeño y
  económico que alcanza el nivel de calidad exigido, con configuración
  sugerida, proyección de costes y alternativas.
- **Seguimiento continuo**: benchmarks programados con alertas de regresión,
  historial completo y perfiles de modelo que aprenden de cada medición.
- **Gobierno**: control de acceso por roles, límites de gasto, lista de
  modelos autorizados, anonimización de datos importados y auditoría.

## Arquitectura en una frase

Dos aplicaciones con arquitectura hexagonal (Ports & Adapters): un backend
FastAPI cuyo dominio es puro y determinista, y un frontend React cuya lógica
de negocio vive separada de la interfaz. Los detalles están en la
documentación:

- [Arquitectura](docs/architecture.md)
- [Stack tecnológico](docs/tech-stack.md)
- [Funcionalidades](docs/features.md)
- [Decisiones técnicas](docs/technical-decisions.md)
