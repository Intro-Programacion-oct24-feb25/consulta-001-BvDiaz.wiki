# CONSULTA
## 1. Investigar sobre Entornos de virtualización para pruebas y desarrollo – Docker.

## 2. Crear una wiki con la información investigada

## 3. Agregar la bibliografía

Docker es una tecnología para la visualización de aplicaciones de software basada en contenedores, con su fin relacionado con contenedores ha modificado el evolucionamiento de apps en los últimos años. Varias áreas se han visto afectadas en las cuales entran la evolución de aplicaciones y sus partes, adicionando el como se arman estas apps y sus componentes, como se reparten los servicios de software y como se transforma del desarrollo a la produccion. Con esta herramienta todos estos procesos se ejecutan de una manera muy distinta.

![image](https://github.com/user-attachments/assets/8c5644cc-9bc1-4840-ba1e-d77539478e8a)

Una de las múltiples funciones de estos contenedores docker es el aislamiento de la app o programa que se este ejecutando, pero existe tal diferencia con las maquinas virtuales (VM) y es el hecho de que docker no virtualiza un sistema operativo en su totalidad, si no que esta herramienta asigna ciertas partes del sistema y el hardware a estos contenedores y de esta forma tambien poder hacerlos trabajar en paralelo. 
Docker suena como una sola pieza de sofware pero en realidad estamos hablando de muchos componentes los cuales se conectan por medio de la **API DOCKER engine**, el cual es su medio de comunicación.  

![image](https://github.com/user-attachments/assets/edf18bd4-161a-4363-933a-2e22f5c958bc)

El DOCKER ENGINE es en otras palabras el nucleo o el centro de nuestro sistema docker, y al momento de nosotros instalar docker a nuestro dispositivo tenemos que tomar en cuenta 2 componentes la interfaz de línea de comandos (CLI) de Docker y Docker Daemon.

![image](https://github.com/user-attachments/assets/6fc2d6e3-bae1-49de-a249-caa1eb0bca20)

# ¿Cómo interactúa el cliente Docker con el servicio Docker?

![image](https://github.com/user-attachments/assets/2d206f3d-0293-4ae9-9e17-a55c38250d36)

Cuando el cliente docker ejecuta comandos como `run`, `stop` o `deployment`, estos se envían al Docker daemon. El daemon se encarga de interpretar estos comandos y llevar a cabo las acciones correspondientes. A su vez, el daemon responde con un mensaje HTTP que contiene toda la información pertinente.

En otras palabras docker es un herramienta muy interesante y demasiado efectiva para nosotros poder administrar de mejor manera nuestras aplicaciones aprovechando todos los recursos y ayudas que nos brinda esta herramienta 

DZone. (n.d.). How do the Docker client and Docker servers work? Recuperado de https://dzone.com/articles/how-do-the-docker-client-and-docker-serves-work

IONOS. (n.d.). Docker tools: el ecosistema Docker de cerca. Recuperado de https://www.ionos.mx/digitalguide/servidores/know-how/docker-tools-el-ecosistema-docker-de-cerca/

IONOS. (n.d.). ¿Qué es Docker? Recuperado de https://www.ionos.com/es-us/digitalguide/servidores/know-how/que-es-docker/