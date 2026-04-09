# Informe de Experimentación: Protocolos y Puertos

---

## b. Análisis de Funcionamiento: Inicio y Detención

### i. Detener el servidor y ejecutar el cliente, ¿qué pasó?
Al ejecutar el cliente sin el servidor activo, se queda esperando la conexion hasta que el servidor se levante 

### ii. Luego ejecutar el servidor. ¿Qué pasó con el cliente?
Luego cuando levantamos el servidor,el cliente se conecto automaticamente y se procedio al paso paquetes

### iii. ¿Esto es lo mismo en otros protocolos conocidos?
**No siempre.** Depende de si el protocolo está orientado a la conexión o no:
* **TCP (HTTP, SSH):** Sí, es igual. Si el servidor no responde, la conexión falla.
* **UDP (DNS, Streaming):** No. UDP envía los paquetes sin verificar si el receptor está listo. El cliente podría "funcionar" (enviar datos), pero estos se perderían en la red sin que el cliente reciba un aviso inmediato de error.

### iv. ¿Por qué cree que pasa esto?
Esto ocurre debido al modelo **Síncrono** y a las reglas del protocolo **TCP**. TCP busca garantizar que los datos lleguen a su destino.

---

## c. Investigación de Puertos Abiertos

Para listar los puertos, se utiliza comúnmente el comando netstat o ss o nmap -p- -O localhost.


### Diferencia entre Cliente y Servidor

1.  **En el Servidor:**
    * El puerto está en estado **LISTEN** (Escuchando).
    * Utiliza un **puerto estático** (definido por el programado 3000).
    * Está preparado para aceptar múltiples conexiones entrantes.

2.  **En el Cliente:**
    * El puerto está en estado **ESTABLISHED** (mientras dura la conexión).
    * Utiliza un **puerto efímero** (un puerto aleatorio asignado por el sistema operativo, usualmente en el rango 49152–65535).
    * El puerto se libera inmediatamente después de que el proceso del cliente termina.



# Análisis de Modelo Publish/Subscribe

## 1. Iniciando y deteniendo Publisher y Subscriber

### a. ¿Qué pasa si detengo solo el subscriber?
El **Publisher** continúa funcionando y enviando mensajes sin notar la ausencia de subscribers.

### b. ¿Qué pasa con los mensajes publicados?
El Publisher publica pero al no haber nadie subscripto los mensajes se pierden.

### c. ¿Y si lo vuelvo a ejecutar el subscriber, que pasó con los mensajes enviados?
El **Subscriber** solo comenzará a recibir los mensajes publicados a partir del momento exacto en que se vuelve a conectar. Los mensajes enviados mientras estuvo fuera no aparecerán.

### d. ¿Qué pasa si detengo solo el publisher?
El **Subscriber** permanece en espera activa. No recibe errores ni se cierra, simplemente se queda escuchando el tópico de forma indefinida hasta que vuelvan a llegar datos o se cierre el proceso manualmente.

### e. ¿Y si vuelvo a ejecutar el publisher después de detenerlo que pasa en el subscriber?
El **Subscriber** comenzará a recibir los nuevos mensajes de forma inmediata y automática. La conexión lógica nunca se rompió para el suscriptor, por lo que la reanudación es transparente.

### f. ¿Hay algo que te llame la atención?
A diferencia del modelo Cliente-Servidor (donde el cliente falla si el servidor no está), aquí ninguno de los dos procesos necesita saber si el otro existe o está encendido para cumplir su función.

---

## 2. Probando múltiples procesos

### a. Ejecutando dos o más subscribers en distintas consolas. ¿Funciona?
Sí, funciona. Una de las ventajas del modelo Pub/Sub un solo mensaje publicado llega simultáneamente a todos los suscriptores que estén escuchando ese mismo tópico.

### b. Ejecutar dos publishers en el servidor. ¿Funciona? ¿Por qué no?
No funciona porque ambos publishers intentaran usar el mismo puerto.

### c. ¿Qué pasa si cambio el tópico en el cliente o en el servidor?
La comunicación se corta.

### d. ¿Puede un pub tener más de un tópico en ejecución?
**Sí.** Un mismo proceso Publisher puede estar programado para enviar mensajes a diferentes tópicos.

### e. ¿Y un subscriber atender múltiples tópicos?
**Sí.** La mayoría de los clientes permiten suscribirse a varios tópicos a la vez