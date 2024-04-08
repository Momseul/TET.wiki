# Arquitectura para DFS minimalista - TET

El Sistema de Archivos Distribuidos TET utiliza una arquitectura basada en el modelo leader-follower para el NameNode Leader y NameNode Follower y una estructura descentralizada para la gestión de datos entre los DataNodes. Utiliza gRPC como el protocolo de comunicación subyacente para todas las interacciones, aprovechando su eficiencia, baja latencia y soporte para comunicaciones bidireccionales en tiempo real.

## Cliente <-> NameNode

- **Comunicación:** gRPC se emplea para intercambiar metadatos y localizaciones de DataNode, permitiendo al cliente obtener información necesaria para la lectura o escritura directa de archivos en los DataNodes.
- **Operaciones:** Solicitudes de creación de archivos, solicitudes de localización de bloques para lectura y escritura, y notificaciones de cambios en el estado de los archivos.

## NameNode <-> NameNode

- **Modelo de Consistencia:** Implementa un modelo (Leader-Follower) donde el NameNode líder gestiona las actualizaciones y el NameNode seguidor (Shadow Master) sincroniza su estado con el líder. Esto proporciona una capa adicional de redundancia y favorece la tolerancia de fallos.
- **Sincronización:** La sincronización entre el líder y el seguidor se realiza a través de gRPC, garantizando que cualquier cambio en la metadata se propague de manera eficiente y segura.

## NameNode <-> DataNode / DataNode <-> NameNode

- **Heartbeats y Estado:** Los DataNodes envían periódicamente "heartbeats" al NameNode para informar sobre su estado y capacidad. Esto permite al NameNode tomar decisiones informadas y brindar instrucciones sobre la distribución y replicación de bloques.
- **Gestión de Bloques:** El NameNode dirige la replicación de bloques y la asignación de espacio en los DataNodes, mientras que los DataNodes notifican al NameNode sobre operaciones de lectura/escritura exitosas y el estado de los bloques.

## DataNode <-> DataNode

- **Replicación Asíncrona:** Para garantizar la disponibilidad y tolerancia a fallos, los DataNodes se comunican entre sí para replicar bloques de datos. Este proceso se gestiona de manera asincrónica, con el NameNode coordinando las réplicas para mantener la consistencia y durabilidad de los datos.

## Cliente <-> DataNode

- **Lectura y Escritura Directa:** Los clientes interactúan directamente con los DataNodes para operaciones de lectura y escritura de archivos, basándose en la información proporcionada por el NameNode. Esto reduce la latencia y el cuello de botella potencial en el NameNode, distribuyendo la carga de trabajo directamente entre los nodos de datos.

### Arquitectura de alto nivel
![Arquitectura_DFS_](https://github.com/Momseul/TET/assets/14111169/772514b7-6b8c-4e58-aa3c-473a090dad03)

# Marco teórico

 
[Marco_teorico_DFS.pdf](https://github.com/Momseul/TET/files/14910768/Marco_teorico_DFS.pdf)



