# Escenario y Pruebas de Estrés API REST y Batch para aplicación de Conversión de Video
## 1. Entorno de Prueba
La aplicación se despliega en Docker utilizando docker-compose, que incluye servicios para Flask (la aplicación web), Redis (la base de datos en memoria) y Celery (la cola de tareas).
## 2. Criterios de Aceptación
Los criterios de aceptación para las pruebas de carga incluyen:
* **Tiempo de respuesta:** El tiempo medio de respuesta debe ser inferior a 2 segundos para el 95% de las solicitudes.
* **Rendimiento:** La aplicación debe ser capaz de manejar al menos 100 solicitudes concurrentes.
* **Utilización de recursos:** La utilización de CPU y memoria debe mantenerse por debajo del 70% durante las pruebas.
## 3. Escenarios de Prueba
Los escenarios clave para las pruebas incluyen:
* **Escenario 1:** Un usuario envía una solicitud para convertir un video. Este escenario prueba la funcionalidad principal de la aplicación y su capacidad para manejar múltiples solicitudes simultáneas.
* **Escenario 2:** Un usuario se autentica con JWT. Este escenario prueba la capacidad del sistema para manejar la autenticación bajo carga.
## 4. Parámetros de Configuración
Los parámetros de configuración para JMeter se establecerán para simular el número esperado de usuarios concurrentes durante el funcionamiento normal y los picos de uso.
## 5. Escenarios Clave
Los dos escenarios clave para las próximas entregas son:
* **Escenario Clave 1 (Capa Web):** Un usuario se autentica con JWT y luego envía una solicitud para convertir un video. Este escenario simula una ruta crítica del usuario a través de la capa web.
* **Escenario Clave 2 (Capa de Procesamiento por Lotes):** Varios usuarios envían solicitudes para convertir videos al mismo tiempo. Este escenario simula una carga pesada en la capa de procesamiento por lotes.
## 6. Herramienta e Infraestructura para las Pruebas de Carga
Para llevar a cabo las pruebas de carga, utilizaremos Apache JMeter. JMeter es una herramienta de pruebas de carga de código abierto que puede simular múltiples usuarios concurrentes y recoger una variedad de métricas, lo que la hace ideal para nuestras necesidades.
En cuanto a la infraestructura requerida para ejecutar las pruebas de carga, utilizaremos una instancia de cómputo en Amazon EC2 proporcionada por AWS Academy. Esta instancia actuará como cliente o usuario simulado durante las pruebas.
Para dimensionar adecuadamente la instancia de EC2, debemos tener en cuenta tanto las necesidades de JMeter como las características específicas de nuestras pruebas. JMeter es una aplicación basada en Java, por lo que su uso de recursos puede ser considerable, especialmente cuando se simulan muchos usuarios concurrentes.
Teniendo en cuenta esto, recomendaría al menos lo siguiente para la instancia de EC2:
* **CPU:** Al menos 2 vCPUs. JMeter puede ser bastante intensivo en CPU, especialmente con un gran número de usuarios concurrentes.
* **Memoria:** Al menos 4 GB de RAM. JMeter puede consumir bastante memoria, especialmente si se recogen muchas métricas o si las respuestas del servidor son grandes.
* **Disco:** Al menos 20 GB de espacio en disco. Esto debería ser suficiente para el sistema operativo, JMeter, cualquier script o dato necesario para las pruebas y los resultados de las pruebas.
## 7. Resultados obtenidos en las Pruebas de Carga (Sin autoscaling)
Para la ejecución del plan de pruebas con JMeter, se llevó a cabo una simulación de 100 usuarios concurrentes con un periodo de subida de 50 segundos, en la creación de una tarea de conversión de video. Obteniendo los siguientes resultados.

* **Reporte resumen** 
<img width="1233" alt="Reporte resumen" src="https://github.com/jjpenad/MISW4203-CloudConverter/assets/124089996/d0307bb7-2a2c-4dec-94b7-97bf2769653f">
<br/>

* **Resultados en vista de árbol** 

<img width="1233" alt="Tabla1" src="https://github.com/jjpenad/MISW4203-CloudConverter/assets/124089996/9abc9589-08ac-49db-a75e-48573d39c322">
<img width="1233" alt="Tabla2" src="https://github.com/jjpenad/MISW4203-CloudConverter/assets/124089996/6aa5a212-f9c7-4aa1-80f0-48a3641e232e">
<img width="1233" alt="Tabla3" src="https://github.com/jjpenad/MISW4203-CloudConverter/assets/124089996/1ac919f5-d853-4df7-be17-941be3a5bcd8">

<br/>

* **Gráfico de resultados** 
<img width="1233" alt="Gráfico de Resultados" src="https://github.com/jjpenad/MISW4203-CloudConverter/assets/124089996/d449359f-956d-47f7-8aa7-eb267ed3e67a">

<br/>
<br/>

* **Conclusiones** 

De lo anterior podemos concluir que el microservicio fue capaz de soportar los request de 100 usuarios concurrentes en 50 segundos. Es decir, un request cada 2 segundos y completar las 100 tareas exitosamente, y logramos obtener las métricas que esperabamos


## 8. Resultados obtenidos en las Pruebas de Carga (Con autoscaling)

Para la ejecución del plan de pruebas con JMeter, se llevó a cabo una simulación de 1000 usuarios concurrentes con un periodo de subida de 10 segundos y 2 repeticiones en la creación de una tarea de conversión de video. Obteniendo los siguientes resultados.

* **Reporte resumen** 
<img width="1232" alt="Reporte resumen" src="https://github.com/jjpenad/MISW4203-CloudConverter/assets/124089996/cc3bf2d6-ac0c-46d7-a41f-245fe8d45154">

<br/>

* **Resultados en vista de árbol** 
<img width="1232" alt="Ver Resultados en Árbol" src="https://github.com/jjpenad/MISW4203-CloudConverter/assets/124089996/d9311172-9519-412e-8d2e-2d2270500ea5">

<br/>

* **Gráfico de resultados** 

<img width="1232" alt="Ver Resultados en Árbol" src="https://github.com/jjpenad/MISW4203-CloudConverter/assets/124089996/f067b1ff-f4bc-40ad-a82d-fe3be4f0a84c">

