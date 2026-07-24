# Funcionalidades

## Catálogo de modelos

Modelos locales y de proveedores cloud en un catálogo unificado, con
capacidades, ventana de contexto, precios y requisitos técnicos. Cada modelo
se puntúa en siete dimensiones: razonamiento, conocimiento, código,
escritura, extracción, capacidad multilingüe y velocidad. Los modelos locales
instalados se detectan en vivo: lo que se instala aparece y lo que se elimina
desaparece.

## Asistente

El punto de entrada natural: el usuario describe su necesidad con sus
palabras y la plataforma identifica el caso de uso, propone candidatos de
distintas gamas (locales y cloud) y fija criterios y umbral de calidad. Los
casos de uso personalizados también se definen en texto libre.

## Arena de benchmarks

Comparación de varios modelos bajo las mismas pruebas y criterios, con
estimación de coste previa y confirmación de gasto, progreso en vivo,
mediciones reales de latencia, consumo de tokens y estabilidad, y calidad
puntuada contra el caso de uso concreto. Los resultados se presentan con
radar de capacidades, gráfico de calidad frente a coste con frontera de
Pareto, ranking ponderado por los criterios del usuario y tabla accesible.

## Suites de pruebas

Colecciones de pruebas definidas por el usuario donde cada caso lleva su
criterio de éxito (reglas objetivas como coincidencia exacta, expresiones
regulares, validación de JSON o solapamiento de tokens, o bien un juez LLM
con rúbrica multi-criterio), su peso y sus etiquetas. Un heatmap por modelos
y casos muestra dónde acierta y dónde falla cada modelo, con acceso a la
respuesta real y al razonamiento del juez.

Incluye un generador de casos asistido por IA: a partir de una descripción y
unos ejemplos, propone casos variados por dificultad que el usuario revisa,
edita y aprueba antes de incorporarlos.

## Estudios

Experimentos que cruzan modelo, plantilla de prompt y temperatura sobre una
suite. Con repeticiones se calculan intervalos de confianza y se detectan
empates técnicos, para no coronar ganadores cuando la diferencia no es
significativa. Cada estudio termina con una conclusión generada a partir de
los datos y un informe imprimible.

## Informe de decisión

La recomendación final explicada: qué modelo basta para el caso de uso, por
qué, con qué configuración, cuánto costaría en producción a distintos
volúmenes, cuánto se ahorra frente al modelo superior, qué alternativas
locales y cloud existen y en qué circunstancias convendría cambiar.

## Seguimiento y evolución

Historial completo de operaciones con exportación de resultados, costes con
proyecciones, benchmarks programados con alertas de regresión y perfiles de
modelo que aprenden de cada medición real.

## Gobierno y seguridad

Control de acceso por roles, límites de gasto con bloqueo efectivo, lista de
modelos autorizados, credenciales protegidas en el almacén de secretos del
sistema operativo, anonimización de los datos importados y registro de
auditoría. Cuando los datos no pueden salir del entorno, el circuito completo
de evaluación puede ejecutarse en local, juez incluido.
