# Decisiones técnicas

Decisiones de alto nivel adoptadas en el proyecto y su motivación.

## Arquitectura hexagonal en ambos lados

Tanto el backend como el frontend separan el núcleo de negocio de la
infraestructura mediante puertos e interfaces. La consecuencia práctica:
cambiar de persistencia, añadir un runtime de inferencia o incorporar un juez
LLM no toca los casos de uso; solo se añaden adaptadores y se cablean en el
composition root. La suite de tests ejerce el dominio con dobles de los
puertos y no depende de red ni de servicios externos.

## Dominio determinista

Los servicios de dominio (motor de benchmark, evaluadores, estadística) son
funciones puras y deterministas. Cuando se necesita variabilidad reproducible
se deriva de funciones hash, nunca de generadores aleatorios. Esto hace los
resultados reproducibles y los tests estables.

## La calidad declara su origen

Toda puntuación de calidad lleva asociado su origen: medida por el juez LLM,
evaluada con reglas objetivas sobre salidas reales, estimada del perfil del
modelo o simulada. Se prefirió exponer esta distinción en la API y en la
interfaz antes que presentar todas las cifras con la misma aparente
fiabilidad.

## Medición local primero

Los benchmarks y evaluaciones se ejecutan de forma real sobre los runtimes
locales disponibles, incluido el juez LLM, sin coste por token y sin que los
datos salgan del entorno. Los conectores cloud comparten el mismo puerto de
adaptadores, de modo que ambos mundos compiten bajo las mismas reglas.

## Ranking relativo con estadística honesta

Las señales del ranking (calidad, coste, latencia) se normalizan dentro del
conjunto comparado para que los pesos del usuario gobiernen el resultado
independientemente de las magnitudes absolutas. Con repeticiones suficientes
se calculan intervalos de confianza y, cuando el primero y el segundo se
solapan, la plataforma lo declara empate técnico en lugar de proclamar un
ganador espurio.

## Humano en el punto de decisión

La generación asistida de casos de prueba nunca publica nada por sí sola: el
usuario revisa, edita y aprueba. Las comparaciones a ciegas y los veredictos
humanos complementan a los evaluadores automáticos.

## Seguridad por defecto

Autenticación con roles jerárquicos, limitación de intentos de acceso,
límites de gasto por usuario, lista de modelos autorizados, anonimización de
datos importados, credenciales en el almacén de secretos del sistema
operativo y auditoría con redacción de datos sensibles.

## Accesibilidad como requisito

La paleta de visualización se validó con herramientas automáticas frente a
deficiencias de visión del color y contraste, en tema oscuro y claro. Todo
gráfico tiene su tabla accesible equivalente, los estados nunca se comunican
solo con color y la interfaz respeta las preferencias de movimiento reducido.
