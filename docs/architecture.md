# Arquitectura

ModelScalpel se compone de un backend y un frontend independientes, ambos
construidos sobre arquitectura hexagonal (Ports & Adapters). La regla común:
las dependencias apuntan hacia dentro. El núcleo de negocio no conoce
frameworks, bases de datos ni protocolos, y toda pieza externa entra por un
puerto con al menos una implementación real y una de pruebas.

## Visión de conjunto

```mermaid
flowchart TB
    subgraph FE["Frontend (SPA)"]
        UI["UI<br/>páginas y componentes"] --> HK["Aplicación<br/>hooks + stores"]
        HK --> PF["Puertos de API<br/>(interfaces segregadas)"]
        PF --> AD["Adaptadores HTTP"]
    end

    AD -->|REST + SSE| API

    subgraph BE["Backend (API REST)"]
        API["Interfaces<br/>routers + DTOs + seguridad"] --> UC["Aplicación<br/>casos de uso + puertos"]
        UC --> DOM["Dominio puro<br/>entidades + servicios deterministas"]
        UC --> PORTS["Puertos"]
        PORTS --> INFRA["Infraestructura<br/>adaptadores"]
    end

    INFRA --> DB[("Persistencia")]
    INFRA --> RT["Runtimes de inferencia<br/>locales y cloud"]
    INFRA --> SEC["Almacén de secretos<br/>del sistema operativo"]
```

## Backend

### Capas

- **Dominio**: entidades (modelo de IA, benchmark, suite de pruebas, rúbrica,
  estudio, usuario), value objects (pesos, casos de uso) y servicios puros:
  motor de benchmark, recomendador, evaluadores objetivos, estadística
  (intervalos de confianza, detección de empates), análisis de estudios,
  saneado y anonimización de textos. Sin I/O y con comportamiento
  determinista: cuando hace falta variabilidad reproducible se deriva de
  funciones hash, nunca de aleatoriedad.
- **Aplicación**: casos de uso que orquestan el dominio (ejecutar un
  benchmark, una suite o un estudio; generar casos de prueba; calcular el
  informe de decisión; vigilar límites de gasto; planificar ejecuciones
  recurrentes) y los puertos que declaran lo que necesitan del exterior.
- **Infraestructura**: adaptadores que implementan los puertos: persistencia
  (una implementación en base de datos embebida y otra en memoria para
  pruebas), ejecutores de inferencia para los runtimes locales, juez LLM con
  degradación controlada, vault de credenciales sobre el almacén de secretos
  del sistema operativo, importadores de datos externos y un catálogo
  compuesto que fusiona fuentes.
- **Interfaces**: los routers HTTP, los DTOs de entrada y salida (el dominio
  nunca se serializa directamente), la autenticación con roles y los
  composition roots donde se decide, según configuración, qué adaptador
  concreto sirve a cada puerto.

### El circuito de medición

La pieza central del backend convierte ejecuciones reales en conocimiento
acumulado:

```mermaid
flowchart LR
    B["Benchmark / Suite<br/>peticiones reales al runtime"] --> M["Métricas medidas<br/>latencia · tokens · estabilidad"]
    B --> S["Salidas del modelo"]
    S --> J["Juez LLM local<br/>(rúbrica multi-criterio)"]
    S --> EV["Evaluadores objetivos<br/>exactitud · regex · JSON · F1"]
    J --> Q["Calidad medida"]
    EV --> Q
    Q --> P["Perfil aprendido del modelo<br/>(media móvil exponencial)"]
    P --> C["Catálogo<br/>(superpone perfiles)"]
    C -->|siguiente comparativa| B
```

Cada puntuación de calidad declara su origen: **medida por el juez**,
**evaluada** con reglas objetivas sobre salidas reales, **estimada** del
perfil del modelo o **simulada**. Esa distinción viaja por la API y llega
hasta la interfaz, de modo que el usuario siempre sabe qué fiabilidad tiene
la cifra que está mirando.

### Ejecución en tiempo real

Las operaciones largas (benchmarks, suites, descargas de modelos) comunican su
progreso mediante Server-Sent Events con eventos granulares por caso y por
modelo. La autenticación de esos flujos se resuelve de forma específica porque
EventSource no admite cabeceras personalizadas.

```mermaid
sequenceDiagram
    participant U as Interfaz
    participant A as API
    participant R as Runtime local
    participant J as Juez LLM

    U->>A: iniciar suite (SSE)
    loop por cada modelo x caso x repetición
        A->>R: petición real de inferencia
        R-->>A: salida + métricas
        A->>J: puntuar salida (rúbrica)
        J-->>A: puntuación + razonamiento
        A-->>U: evento case_done (progreso)
    end
    A-->>U: evento model_done (agregados)
    A-->>U: evento completed (resultados + ranking)
```

Un planificador interno, arrancado con el ciclo de vida de la aplicación,
ejecuta los benchmarks programados y genera alertas cuando detecta
regresiones de calidad por encima del umbral configurado.

### Degradación controlada

Todos los caminos que dependen de servicios externos degradan sin romper la
experiencia: si un runtime local está apagado, el sistema lo indica y usa el
camino simulado determinista marcándolo como tal; si el juez LLM no responde
o su salida no es interpretable, se recurre a una puntuación léxica objetiva
dejando constancia en el razonamiento. La honestidad del origen del dato es
parte del contrato.

## Frontend

El frontend replica el mismo espíritu adaptado a una SPA:

- **Dominio**: lógica pura en TypeScript: validaciones de formularios y
  borradores, transformaciones para gráficos (radar, frontera de Pareto,
  heatmaps, matrices de estudio), estadística de presentación, diff de
  textos, ordenación, búsqueda difusa de la paleta de comandos. Todo con
  tests unitarios sin acceso a red.
- **Aplicación**: puertos de la API segregados por contexto (Interface
  Segregation) y hooks de datos que los consumen, junto a stores de estado
  global (sesión, selección de la Arena, tema, notificaciones).
- **Infraestructura**: adaptadores HTTP que implementan los puertos y
  centralizan autenticación, manejo de errores y descargas.
- **UI**: páginas y componentes que consumen los hooks sin conocer el
  transporte. Las visualizaciones usan una paleta categórica validada frente
  a daltonismo y contraste, con tema oscuro y claro, y todo gráfico tiene su
  tabla accesible equivalente.

## Calidad

Ambos lados mantienen puertas automatizadas: tipado estricto y análisis
estático, suites de tests unitarios y de integración con umbral mínimo de
cobertura, pruebas end-to-end sobre la aplicación real y un pipeline de
integración continua que verifica también el arranque y el humo de la API en
cada cambio.
