# Estructura del proyecto

Organización conceptual de las dos aplicaciones. No se describe la estructura
literal de carpetas del repositorio privado, sino el modelo de organización
que la gobierna, que es lo que un equipo necesita para razonar sobre el
sistema.

## Backend: cuatro anillos

```mermaid
flowchart TB
    subgraph anillo4["Interfaces (frontera HTTP)"]
        R["Routers REST y SSE"]
        DTO["DTOs de entrada/salida"]
        SEC["Autenticación y roles"]
        CR["Composition roots"]
    end
    subgraph anillo3["Aplicación"]
        UC["Casos de uso"]
        P["Puertos (interfaces)"]
    end
    subgraph anillo2["Dominio"]
        E["Entidades y value objects"]
        SV["Servicios puros"]
    end
    subgraph anillo1["Infraestructura"]
        PERS["Persistencia"]
        EXEC["Ejecutores de inferencia"]
        JUE["Juez LLM"]
        VLT["Vault de credenciales"]
    end
    R --> UC
    UC --> E
    UC --> P
    PERS -.implementa.-> P
    EXEC -.implementa.-> P
    JUE -.implementa.-> P
    VLT -.implementa.-> P
```

Reglas de dependencia:

1. El **dominio** no importa nada de fuera: ni framework web, ni cliente
   HTTP, ni persistencia. Sus servicios son funciones deterministas.
2. La **aplicación** conoce el dominio y define puertos; no conoce ninguna
   implementación concreta.
3. La **infraestructura** implementa los puertos. Cada puerto tiene como
   mínimo dos implementaciones: la real y una en memoria que usa la suite de
   tests, lo que garantiza que los contratos se mantienen sustituibles.
4. Las **interfaces** adaptan HTTP al lenguaje de la aplicación. La elección
   de adaptadores concretos ocurre solo en los composition roots, guiada por
   la configuración por entorno.

## Frontend: el mismo patrón en una SPA

```mermaid
flowchart TB
    UI2["UI (páginas, componentes, gráficos)"] --> APP2["Aplicación (hooks de datos, stores)"]
    APP2 --> PORT2["Puertos de API (interfaces por contexto)"]
    PORT2 -.implementados por.-> HTTP2["Adaptadores HTTP"]
    APP2 --> DOM2["Dominio (lógica pura TypeScript)"]
```

- El **dominio** concentra la lógica testeable: validaciones, transformación
  de datos para visualizaciones y utilidades. No hay lógica de negocio en los
  componentes.
- Los **puertos** están segregados por contexto funcional, de modo que cada
  pantalla depende solo de las operaciones que usa.
- Los **hooks** encapsulan el ciclo de vida de los datos (caché, invalidación,
  estados de carga y error) contra los puertos, nunca contra el transporte.
- La **UI** compone hooks y dominio. En los tests, los puertos se sustituyen
  por dobles y ninguna prueba unitaria toca la red.

## Qué gana el proyecto con esta organización

- **Sustituibilidad**: cambiar la persistencia, añadir un runtime de
  inferencia o incorporar un juez distinto es añadir un adaptador y cablearlo,
  sin tocar casos de uso ni pantallas.
- **Testabilidad**: el dominio se prueba de forma exhaustiva sin
  infraestructura; la integración se prueba con adaptadores en memoria; los
  flujos completos se cubren con pruebas end-to-end sobre la aplicación real.
- **Legibilidad**: cualquier funcionalidad se lee siempre en el mismo orden
  (entrada, orquestación, dominio, salida), lo que reduce el coste de
  incorporación de nuevas personas al proyecto.
