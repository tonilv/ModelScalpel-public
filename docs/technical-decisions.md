# Decisiones técnicas

Decisiones de diseño relevantes, con su contexto y su motivación. El formato
es deliberadamente breve: qué se decidió, por qué y qué alternativa se
descartó.

## Arquitectura hexagonal en ambos lados

**Decisión**: separar núcleo de negocio e infraestructura mediante puertos,
tanto en el backend como en el frontend.

**Motivación**: el proyecto integra piezas muy cambiantes (runtimes de
inferencia, proveedores, persistencia, jueces LLM). Con puertos, cada
incorporación es un adaptador nuevo cableado en un único lugar, sin tocar
casos de uso ni pantallas. La suite de tests ejercita el dominio con dobles y
no depende de red ni de servicios externos.

**Alternativa descartada**: arquitectura en capas clásica acoplada al
framework; se descartó porque cada cambio de proveedor habría atravesado
todo el código.

## Dominio determinista

**Decisión**: los servicios de dominio son funciones puras; la variabilidad
reproducible se deriva de funciones hash, nunca de generadores aleatorios.

**Motivación**: resultados reproducibles (una misma comparativa con los
mismos datos produce el mismo resultado), tests estables y posibilidad de
ofrecer un modo simulado honesto cuando no hay ejecución real disponible.

## La calidad declara su origen

**Decisión**: toda puntuación de calidad lleva su procedencia: medida por el
juez LLM, evaluada con reglas objetivas sobre salidas reales, estimada del
perfil del modelo o simulada. La distinción viaja por la API y se muestra en
la interfaz.

**Motivación**: mezclar cifras de fiabilidad distinta con la misma apariencia
es la forma más rápida de tomar malas decisiones. Se prefirió exponer la
incertidumbre a esconderla.

## Medición local primero

**Decisión**: los benchmarks, las evaluaciones y el juez LLM se ejecutan de
forma real sobre los runtimes locales disponibles; los conectores cloud
comparten el mismo puerto y compiten bajo las mismas reglas.

**Motivación**: medir de verdad sin coste por token y sin que los datos
salgan del entorno, y garantizar que la comparación local frente a cloud es
justa por construcción.

## Ranking relativo con estadística honesta

**Decisión**: las señales del ranking (calidad, coste, latencia) se
normalizan dentro del conjunto comparado; con repeticiones suficientes se
calculan intervalos de confianza y los solapes se declaran empate técnico.

**Motivación**: sin normalizar, las señales de magnitud pequeña quedaban
aplastadas y los pesos del usuario no gobernaban el resultado (defecto
detectado con mediciones reales y corregido). Sin intervalos, diferencias no
significativas coronaban ganadores espurios.

## El juez LLM degrada, nunca bloquea

**Decisión**: si el juez no responde o su salida no es interpretable, la
puntuación cae a una métrica léxica objetiva y el razonamiento deja
constancia de la degradación.

**Motivación**: una batería de pruebas no puede depender de la disponibilidad
de un modelo auxiliar; la trazabilidad de la degradación mantiene la
honestidad del resultado.

## Humano en el punto de decisión

**Decisión**: la generación asistida de casos nunca publica nada por sí
sola: el usuario revisa, edita y aprueba. Las comparaciones a ciegas y los
veredictos humanos complementan a los evaluadores automáticos.

**Motivación**: los generadores producen volumen, no criterio; el criterio es
del equipo.

## Persistencia embebida y sustituible

**Decisión**: base de datos embebida por defecto, tras un puerto con
implementación gemela en memoria.

**Motivación**: el despliegue objetivo es personal o de equipo pequeño, sin
operación de base de datos; el puerto garantiza que crecer hacia un motor
cliente-servidor no exige reescribir la lógica.

## Seguridad por defecto

**Decisión**: autenticación con roles jerárquicos, limitación de intentos de
acceso, límites de gasto por usuario, lista de modelos autorizados,
anonimización de datos importados, credenciales en el almacén de secretos del
sistema operativo y auditoría con redacción de datos sensibles.

**Motivación**: la plataforma maneja credenciales de terceros y datos de
casos reales; el coste de estas medidas es bajo y el de su ausencia no.

## Accesibilidad como requisito

**Decisión**: paleta de visualización validada con herramientas automáticas
frente a deficiencias de visión del color y contraste, en tema oscuro y
claro; tabla accesible equivalente para todo gráfico; los estados nunca se
comunican solo con color; la interfaz respeta la preferencia de movimiento
reducido.

**Motivación**: una herramienta de decisión que no puede leerse con
fiabilidad por cualquier persona del equipo no cumple su función.
