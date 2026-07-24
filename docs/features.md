# Funcionalidades

## Catálogo de modelos

Modelos locales y de proveedores cloud en un catálogo unificado con
capacidades, ventana de contexto, precios y requisitos técnicos. Cada modelo
se puntúa en siete dimensiones: razonamiento, conocimiento, código,
escritura, extracción, capacidad multilingüe y velocidad.

Dos propiedades lo distinguen de una lista estática:

- **Es vivo**: los modelos locales instalados se detectan en tiempo real; lo
  que se instala aparece y lo que se elimina desaparece, sin fantasmas.
- **Aprende**: las puntuaciones de cada dimensión se corrigen con las
  mediciones reales acumuladas (perfiles aprendidos), de modo que el catálogo
  converge hacia lo que los modelos hacen de verdad en las tareas del equipo.

## Asistente

El punto de entrada natural de la plataforma:

```mermaid
flowchart LR
    N["'Quiero una IA que revise<br/>tickets y genere un catálogo'"] --> D["Detección del caso de uso<br/>y de las dimensiones que pesan"]
    D --> C["Candidatos de cada gama<br/>(locales y cloud)"]
    C --> U["Umbral de calidad<br/>y criterios propuestos"]
    U --> R["Operación lista<br/>para ejecutar"]
```

Los casos de uso personalizados también se definen en texto libre: la
plataforma los mapea a una tarea base y deriva los pesos de las dimensiones,
siempre con posibilidad de corrección manual.

## Arena de benchmarks

Comparación de varios modelos bajo las mismas pruebas y criterios:

- Estimación de coste previa y confirmación de gasto si supera el umbral
  configurado.
- Progreso en vivo durante la ejecución.
- Mediciones reales de latencia, consumo de tokens y estabilidad sobre los
  runtimes locales.
- Calidad puntuada contra el caso de uso concreto, nunca contra un benchmark
  genérico.

Los resultados combinan cuatro vistas complementarias: radar de capacidades
con el perfil de la tarea superpuesto, calidad frente a coste con frontera de
Pareto, ranking ponderado por los criterios del usuario y tabla accesible con
el origen de cada cifra de calidad.

## Suites de pruebas

Para pasar de "un benchmark" a "una batería rigurosa": colecciones de pruebas
donde cada caso define su criterio de éxito, su peso y sus etiquetas.

| Elemento | Opciones |
|---|---|
| Criterio de éxito | Coincidencia exacta, contiene, expresión regular, validación de JSON, solapamiento de tokens (F1) o juez LLM |
| Rúbrica del juez | Criterios ponderados definibles (por ejemplo exactitud, completitud, estructura, claridad), con puntuación y razonamiento por criterio |
| Peso | Importancia relativa del caso en la nota final |
| Etiquetas | Agrupación libre (dificultad, subtema) para analizar resultados por segmento |

Los resultados de una suite añaden un **heatmap de modelos por casos o por
etiquetas**: de un vistazo se ve dónde acierta y dónde falla cada modelo, y
cada celda da acceso a la respuesta real, la puntuación por criterio y el
razonamiento del juez.

### Generador de casos asistido

Escribir casos es el cuello de botella de cualquier batería de pruebas. El
generador lo alivia: a partir de una descripción y unos ejemplos, un modelo
local propone casos variados por dificultad. La propuesta llega a una tabla
de revisión donde el usuario edita, descarta y aprueba antes de incorporar
nada. El origen de cada lote (generado por IA o por plantillas deterministas)
queda siempre identificado.

## Estudios

El experimento completo: una matriz que cruza modelos, plantillas de prompt y
temperaturas sobre una suite.

```mermaid
flowchart TB
    S["Suite de pruebas"] --> M["Matriz de combinaciones<br/>modelo x plantilla x temperatura"]
    M --> E["Ejecución con repeticiones"]
    E --> IC["Intervalos de confianza<br/>y empates técnicos"]
    IC --> W["Mejor combinación<br/>(desempate por coste y latencia)"]
    W --> CO["Conclusión generada<br/>a partir de los datos"]
    CO --> PDF["Informe imprimible"]
```

Con repeticiones suficientes se calculan intervalos de confianza y, cuando
dos combinaciones se solapan, la plataforma declara **empate técnico** en
lugar de coronar un ganador espurio. La conclusión cuantifica el efecto de la
plantilla frente a la configuración por defecto del mismo modelo.

## Informe de decisión

La respuesta final no es "cuál es mejor" sino **cuál es suficiente**:

- Modelo recomendado y por qué basta para el caso de uso.
- Configuración sugerida lista para producción.
- Coste proyectado a 1.000, 10.000 y 100.000 ejecuciones y estimación
  mensual según el volumen previsto.
- Ahorro frente al modelo de mayor calidad del conjunto.
- Mejor alternativa local y mejor alternativa cloud.
- Condiciones concretas en las que convendría cambiar de modelo.
- Candidatos descartados y el motivo.

## Evaluación con criterio humano

Además de los evaluadores automáticos: comparaciones A/B a ciegas (las
salidas se presentan sin revelar el modelo), veredictos humanos con
comentario y vista de comparación lado a lado con diferencias resaltadas.

## Seguimiento y evolución

- Historial completo de operaciones con exportación de resultados e informes.
- Costes acumulados, desglose por modelo y proyecciones.
- Benchmarks programados por cadencia con alertas de regresión: si una
  actualización degrada la calidad en el caso de uso, el equipo lo sabe antes
  que sus usuarios.
- Comparador de plantillas de prompt para exprimir el modelo ya elegido.

## Gobierno y seguridad

- Control de acceso por roles jerárquicos.
- Límites de gasto por usuario con bloqueo efectivo antes de ejecutar.
- Lista de modelos autorizados que filtra el catálogo.
- Credenciales protegidas en el almacén de secretos del sistema operativo y
  nunca expuestas en claro por la API.
- Anonimización automática de los datos importados.
- Registro de auditoría con redacción de datos sensibles.
- Cuando los datos no pueden salir del entorno, el circuito completo
  (generación de casos, ejecución, evaluación y juez) funciona en local.
