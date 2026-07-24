# Arquitectura

ModelScalpel se compone de un backend y un frontend independientes, ambos
construidos sobre arquitectura hexagonal (Ports & Adapters). La regla común es
que las dependencias apuntan hacia dentro: el núcleo de negocio no conoce
frameworks, bases de datos ni protocolos.

## Backend

El backend expone una API REST y se organiza conceptualmente en cuatro anillos:

- **Dominio**: entidades, value objects y servicios puros (motor de benchmark,
  recomendador, evaluadores, estadística, análisis de estudios). Sin I/O, sin
  frameworks y con comportamiento determinista, lo que permite probarlo de
  forma exhaustiva y reproducible.
- **Aplicación**: casos de uso que orquestan el dominio y definen los puertos
  (interfaces) que necesitan: catálogo de modelos, almacenes de resultados,
  ejecutores de inferencia, juez LLM, vault de credenciales, entre otros.
- **Infraestructura**: adaptadores que implementan esos puertos. Cada puerto
  tiene al menos dos implementaciones (por ejemplo, persistencia efímera en
  memoria y persistencia en SQLite), lo que permite intercambiarlas sin tocar
  la lógica de negocio.
- **Interfaces**: la capa HTTP (routers, DTOs de entrada y salida, seguridad)
  y los composition roots donde se decide qué adaptador concreto sirve a cada
  puerto según la configuración.

### El circuito de medición

La pieza central del backend es un circuito que convierte ejecuciones reales
en conocimiento acumulado:

1. Los benchmarks ejecutan peticiones reales contra los runtimes locales y
   miden latencia, consumo y estabilidad.
2. Un juez LLM local puntúa cada salida contra el caso de uso del usuario,
   con rúbricas multi-criterio cuando se definen.
3. Esa calidad medida actualiza el perfil aprendido de cada modelo mediante
   una media móvil exponencial.
4. El catálogo superpone los perfiles aprendidos, de modo que las siguientes
   comparativas parten de datos propios y no solo de estimaciones.

Cada puntuación de calidad declara su origen (medida por juez, evaluada con
reglas sobre salidas reales, estimada de perfil o simulada), de forma que el
usuario siempre sabe qué fiabilidad tiene la cifra que está viendo.

### Ejecución en tiempo real

Las operaciones largas (benchmarks, suites, descargas de modelos) comunican su
progreso mediante Server-Sent Events, con eventos granulares por caso y por
modelo. Un planificador interno ejecuta benchmarks programados y genera
alertas cuando detecta regresiones de calidad.

## Frontend

El frontend replica el mismo espíritu adaptado a una SPA:

- **Dominio**: lógica pura en TypeScript (validaciones, transformaciones para
  gráficos, estadística de presentación, utilidades de diff y ordenación),
  cubierta por tests unitarios sin acceso a red.
- **Aplicación**: puertos de la API segregados por contexto y hooks de datos
  que los consumen, junto a los stores de estado global.
- **Infraestructura**: los adaptadores HTTP que implementan los puertos.
- **UI**: páginas y componentes que consumen los hooks, sin conocer detalles
  de transporte.

Las visualizaciones (radar de capacidades, frontera de Pareto, heatmaps,
rankings con barras de error) usan una paleta categórica validada frente a
daltonismo y contraste, con tema oscuro y claro.

## Calidad

Ambos lados mantienen puertas de calidad automatizadas: análisis estático y
tipado estricto, suites de tests unitarios y de integración con umbral mínimo
de cobertura, pruebas end-to-end sobre la aplicación real y un pipeline de
integración continua que verifica arranque y humo de la API en cada cambio.
