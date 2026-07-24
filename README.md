# ModelScalpel

Documentación técnica de ModelScalpel, una plataforma para analizar, comparar y
seleccionar el modelo de IA más eficiente para cada caso de uso.

> Este repositorio contiene exclusivamente documentación técnica. El código
> fuente del proyecto se desarrolla en un repositorio privado.

## El problema

Elegir modelo de lenguaje suele hacerse por inercia: se contrata el más grande
o el más conocido, sin medir si la tarea concreta lo necesita. El resultado es
pagar capacidades sobrantes en tareas sencillas o, en el extremo contrario,
quedarse corto en tareas críticas. A esto se suma que las cifras publicadas por
los proveedores describen benchmarks genéricos, no el caso de uso real de cada
equipo, y que los modelos locales rara vez entran en la comparativa en igualdad
de condiciones.

ModelScalpel parte de una premisa: **el modelo exacto no es el modelo más
caro**. Cada modelo aporta un valor distinto según la dimensión que se mire
(razonamiento, conocimiento, código, escritura, extracción, capacidad
multilingüe, velocidad) y la única forma fiable de asignar modelo a tarea es
medirlo con las pruebas de cada uno.

## Cómo funciona, a vista de pájaro

```mermaid
flowchart LR
    A["Necesidad en<br/>lenguaje natural"] --> B["Asistente<br/>(caso de uso + candidatos)"]
    B --> C["Arena / Suites<br/>(benchmark medido)"]
    C --> D["Juez LLM y<br/>evaluadores objetivos"]
    D --> E["Informe de decisión<br/>(modelo suficiente + coste)"]
    D --> F["Perfiles aprendidos"]
    F -->|realimentan| C
    E --> G["Seguimiento<br/>(programados + alertas)"]
```

El usuario describe qué necesita; la plataforma monta la comparativa, ejecuta
las pruebas de verdad, puntúa la calidad contra ese caso concreto y responde
con el modelo más pequeño y económico que alcanza el listón exigido. Cada
medición alimenta los perfiles de los modelos, así que el sistema afina con el
uso.

## Qué ofrece

- **Catálogo unificado** de modelos locales y de proveedores cloud, puntuados
  en siete dimensiones de capacidad, con precios, contexto y requisitos.
- **Asistente en lenguaje natural**: propone caso de uso, candidatos de cada
  gama y criterios a partir de una frase.
- **Arena de benchmarks**: mismos casos y criterios para todos los modelos,
  con latencia, consumo y estabilidad medidos y progreso en vivo.
- **Suites de pruebas** con criterios de éxito por caso (reglas objetivas o
  juez LLM con rúbrica multi-criterio), pesos y etiquetas, más un generador de
  casos asistido por IA con revisión humana obligatoria.
- **Estudios**: experimentos modelo x plantilla de prompt x temperatura con
  intervalos de confianza, empate técnico y conclusiones basadas en datos.
- **Informe de decisión** explicable: qué modelo basta, con qué configuración,
  a qué coste y cuándo convendría cambiar.
- **Seguimiento continuo**: benchmarks programados, alertas de regresión,
  historial, costes con proyecciones y perfiles que aprenden.
- **Gobierno**: roles, límites de gasto, modelos autorizados, anonimización y
  auditoría.

## Documentación

| Documento | Contenido |
|---|---|
| [Arquitectura](docs/architecture.md) | Hexagonal en backend y frontend, circuitos principales y diagramas |
| [Estructura del proyecto](docs/project-structure.md) | Organización conceptual por capas y reglas de dependencia |
| [Stack tecnológico](docs/tech-stack.md) | Tecnologías por capa y su porqué |
| [Funcionalidades](docs/features.md) | Descripción funcional detallada con flujos |
| [Decisiones técnicas](docs/technical-decisions.md) | Decisiones de diseño y su motivación |
