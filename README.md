### Escuela Colombiana de Ingeniería
### Arquitecturas de Software - ARSW

## Escalamiento en Azure con Maquinas Virtuales, Sacale Sets y Service Plans

#### Isaac David Palomo Peralta - Sebastian Duque Ceballos

### Escalabilidad Serverless

Creación de Function App.

![](images/part2/creacion%20recurso.png)

Despliegue de la function de Fibonacci a Azure usando Visual Studio Code.

![](images/part2/despliegue%20azure.png)

Prueba de la función desde Azure

![](images/part2/Prueba.png)

#### Envío de 10 peticiones concurrentes.

Al ejecutar la colección de Postman con Newman configurada para enviar 10 peticiones concurrentes, se observó que los tiempos de respuesta fueron bastante rápidos y consistentes. No hubo diferencias significativas entre una petición y otra, lo que indica que la función respondió de manera estable bajo carga simultánea. Los resultados obtenidos muestran que el servicio mantuvo un buen desempeño, sin degradación notable en la latencia ni errores adicionales, lo cual evidencia que la aplicación puede manejar múltiples solicitudes concurrentes de forma eficiente.

#### Si crearamos una Function que calcula Fibonacci recursivamente con memoización, la llamamos varias veces, esperamos 5 minutos sin usarla y la volvemos a llamar con los mismos valores, ¿qué ocurre?

Al implementar la función Fibonacci con un enfoque recursivo y memoization, las primeras pruebas mostraron que las respuestas eran rápidas y consistentes, ya que los cálculos previos quedaban guardados en memoria y se reutilizaban en las siguientes llamadas. Sin embargo, después de dejar la función sin uso por unos minutos, al volver a invocarla se notó que la caché ya no estaba disponible: la aplicación tuvo que recalcular desde cero y el tiempo de respuesta inicial fue un poco mayor. En otras palabras, mientras la función está activa el memoization funciona muy bien, pero al entrar en reposo la memoria se pierde y se reinicia el proceso.

## Preguntas

1. ¿Qué es un Azure Function?

Un Azure Function es un servicio de computación sin servidor dentro de la plataforma Microsoft Azure que permite ejecutar fragmentos de código en respuesta a eventos o solicitudes, sin necesidad de administrar infraestructura. Estas funciones se activan mediante disparadores (por ejemplo, una petición HTTP, un mensaje en una cola o un temporizador) y se ejecutan bajo demanda, consumiendo recursos únicamente durante su ejecución. Gracias a este modelo, ofrecen escalabilidad automática y eficiencia en costos, lo que las hace adecuadas para tareas específicas, procesos ligeros y escenarios de integración en aplicaciones distribuidas.

2. ¿Que es serverless?

Un enfoque serverless es un modelo de computación en la nube donde el desarrollador no necesita preocuparse por administrar servidores ni infraestructura. En este esquema, el proveedor de nube (como Azure) se encarga de asignar automáticamente los recursos necesarios para ejecutar el código en respuesta a eventos o solicitudes, y dichos recursos solo se consumen mientras la función está activa. Esto permite escalar de manera automática, optimizar costos y simplificar el desarrollo, ya que el equipo se concentra únicamente en la lógica de la aplicación sin tener que gestionar el hardware o la configuración del servidor.

3. ¿Qué es el runtime y que implica seleccionarlo al momento de crear el Function App?

El runtime en Azure Functions es el entorno de ejecución que define cómo se interpreta y ejecuta el código de tu aplicación (por ejemplo, .NET, Node.js, Python, Java). Seleccionarlo al momento de crear el Function App implica decidir el lenguaje y las librerías base que estarán disponibles, así como las características de compatibilidad y mantenimiento que tendrá la función.

4. ¿Por qué es necesario crear un Storage Account de la mano de un Function App?

Es necesario crear un Storage Account junto con un Function App porque las funciones en Azure requieren un espacio de almacenamiento para manejar archivos internos y configuraciones críticas. El Storage se utiliza para guardar los logs de ejecución, las colas de mensajes, los triggers y los checkpoints que permiten que la función se ejecute correctamente y mantenga su estado entre invocaciones.


5. ¿Cuáles son los tipos de planes para un Function App?, ¿En qué se diferencias?, mencione ventajas y desventajas de cada uno de ellos.

| Plan                  | Características principales                                                                 | Ventajas                                                                                  | Desventajas                                                                 |
|----------------------------|-------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------|
| Flex Consumption       | Escalado automático hasta 1,000 instancias, pago por ejecución, integración con VNET, opciones de memoria (512 MB, 2 GB, 4 GB). | - Costos bajos: solo pagas por uso.<br>- Escalabilidad rápida.<br>- Menos “cold starts”.<br>- Ideal para cargas variables. | - Ejecuciones limitadas en duración.<br>- No apto para cargas continuas.<br>- Persistencia limitada de estado. |
| Consumption (legado)   | Escalado automático, pago por ejecución, ejecución máxima de 5–10 min.                          | - Muy económico.<br>- Ideal para pruebas o proyectos pequeños.                                 | - “Cold starts” frecuentes.<br>- Limitaciones de tiempo de ejecución.<br>- Menor flexibilidad que Flex Consumption. |
| Premium                | Instancias más potentes, escalado automático con “pre-warmed workers”, soporte para VNET, ejecución hasta 60 min. | - Sin “cold starts”.<br>- Ejecuciones largas.<br>- Integración avanzada con redes.<br>- Ideal para funciones críticas. | - Costos más altos (mensual fijo + ejecución).<br>- Puede ser excesivo para cargas pequeñas. |
| Dedicated (App Service)| Corre sobre App Service Plan, control total del entorno, escalado manual.                       | - Control completo.<br>- Sin “cold starts”.<br>- Ideal para cargas constantes y aplicaciones empresariales. | - Costos elevados y fijos.<br>- Escalado manual, menos flexible. |
| Container Apps         | Funciones empaquetadas en contenedores, ejecutadas en Azure Container Apps.                     | - Flexibilidad de despliegue.<br>- Ideal para microservicios y entornos híbridos.<br>- Pago por recursos usados. | - Mayor complejidad de configuración.<br>- No siempre necesario para funciones simples. |


6. ¿Por qué la memoization falla o no funciona de forma correcta?

La memoization falla o deja de funcionar correctamente en Azure Functions porque la memoria donde se guardan los resultados previos no es persistente: se mantiene solo mientras la instancia de la función está activa. Cuando la aplicación entra en reposo (idle) o se reinicia por un cold start, esa caché se pierde y la función debe recalcular desde cero.

7. ¿Cómo funciona el sistema de facturación de las Function App?

El sistema de facturación de Azure Functions depende del plan elegido. En el plan de consumo, se cobra únicamente por las ejecuciones y el tiempo de uso medido en gigabyte-segundos, lo que lo hace económico para cargas variables. En los planes Premium y Dedicated/App Service, además de las ejecuciones, se paga un costo fijo mensual por las instancias reservadas, ofreciendo mayor rendimiento y disponibilidad. 