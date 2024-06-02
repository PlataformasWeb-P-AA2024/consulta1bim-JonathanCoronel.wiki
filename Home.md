# Mongo DB
## ¿Que es?
MongoDB (del inglés humongous, "enorme") es un sistema de base de datos NoSQL orientado a documentos de código abierto y escrito en C++, que en lugar de guardar los datos en tablas lo hace en estructuras de datos BSON (similar a JSON) con un esquema dinámico. Al ser un proyecto de código abierto, sus binarios están disponibles para los sistemas operativos Windows, GNU/Linux, OS X y Solaris y es usado en múltiples proyectos o implementaciones en empresas como MTV Network, Craigslist, BCI o Foursquare.

<div>
<p style = 'text-align:center;'>
<img src="https://mma.prnewswire.com/media/384058/MongoDB_Logo.jpg?p=facebook" width="800px">
</p>
</div>

La razón de esto es que MongoDB, al estar escrito en C++, cuenta con una más que notoria capacidad para aprovechar los recursos de la máquina y, al estar licenciado bajo una licencia GNU AGPL 3.0, es posible adaptarlo a nuestras necesidades.
## Características
Características principales:
* **Consultas ad hoc.** Con MongoDb podemos realizar todo tipo de consultas. Podemos hacer búsqueda por campos, consultas de rangos y expresiones regulares. Además, estas consultas pueden devolver un campo específico del documento, pero también puede ser una función JavaScript definida por el usuario.
* **Indexación.** El concepto de índices en MongoDB es similar al empleado en bases de datos relacionales, con la diferencia de que cualquier campo documentado puede ser indexado y añadir múltiples índices secundarios.
* **Replicación.** Del mismo modo, la replicación es un proceso básico en la gestión de bases de datos. MongoDB soporta el tipo de replicación primario-secundario. De este modo, mientras podemos realizar consultas con el primario, el secundario actúa como réplica de datos en solo lectura a modo copia de seguridad con la particularidad de que los nodos secundarios tienen la habilidad de poder elegir un nuevo primario en caso de que el primario actual deje de responder.
* **Balanceo de carga.** Resulta muy interesante cómo MongoDB puede escalar la carga de trabajo. MongoDB tiene la capacidad de ejecutarse de manera simultánea en múltiples servidores, ofreciendo un balanceo de carga o servicio de replicación de datos, de modo que podemos mantener el sistema funcionando en caso de un fallo del hardware.
* **Almacenamiento de archivos.** Aprovechando la capacidad de MongoDB para el balanceo de carga y la replicación de datos, Mongo puede ser utilizado también como un sistema de archivos. Esta funcionalidad, llamada GridFS e incluida en la distribución oficial, permite manipular archivos y contenido.
* **Ejecución de JavaScript del lado del servidor.** MongoDB tiene la capacidad de realizar consultas utilizando JavaScript, haciendo que estas sean enviadas directamente a la base de datos para ser ejecutadas.

## Ventajas
Algunas ventajas que tenemos son:
* Validación de documentos
* Motores de almacenamiento integrado
* Menor tiempo de recuperación ante fallos
## Desventajas
* No es una solución adecuada para aplicaciones con transacciones complejas
* No tiene un reemplazo para las soluciones de herencia
* Aún es una tecnología joven
## Como instalar
**Importar la clave pública utilizada por el sistema de gestión de paquetes**

Desde un terminal, instalar gnupgy curlsi no están ya disponible:
* sudo apt-get install gnupg curl


Para importar la tecla GPG pública de MongoDB, ejecute el siguiente comando:


curl -fsSL https://www.mongodb.org/static/pgp/server-7.0.asc | \
   sudo gpg -o /usr/share/keyrings/mongodb-server-7.0.gpg \
   --dearmor

**Crear un archivo de lista para MongoDB**

Crear el archivo de la lista /etc/apt/sources.list.d/mongodb-org-7.0.listpara tu versión de Ubuntu.

echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-7.0.gpg ] https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/7.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-7.0.list

**Recarga de la base de datos de paquetes locales**
* sudo apt-get update

**Instalar los paquetes MongoDB**
* sudo apt-get install -y mongodb-org

Opcional. Aunque puede especificar cualquier versión disponible de MongoDB, apt-getactualizará los paquetes cuando se vuelva una versión más nueva disponible. Para evitar actualizaciones no deseadas, puede fijar el paquete en la versión actualmente instalada:

echo "mongodb-org hold" | sudo dpkg --set-selections

echo "mongodb-org-database hold" | sudo dpkg --set-selections

echo "mongodb-org-server hold" | sudo dpkg --set-selections

echo "mongodb-mongosh hold" | sudo dpkg --set-selections

echo "mongodb-org-mongos hold" | sudo dpkg --set-selections

echo "mongodb-org-tools hold" | sudo dpkg --set-selections

## Activar Mongo DB
* sudo systemctl start mongod
* sudo systemctl status mongod

<div>
<p style = 'text-align:center;'>
<img src="https://github.com/PlataformasWeb-P-AA2024/consulta1bim-JonathanCoronel/blob/main/imagenes/mogodb.png" width="800px">
</p>
</div>

## Bibliografias
Haridas, S. (2024, 11 febrero). How to install MongoDB on Ubuntu 22.04 - Shrihari Haridas - Medium. Medium. https://shrihariharidas73.medium.com/how-to-install-mongodb-on-ubuntu-22-04-f511237ec2c3

How to Install MongoDB on Ubuntu 22.04. (s. f.). Cherry Servers. https://www.cherryservers.com/blog/install-mongodb-ubuntu-22-04

Install MongoDB Community Edition on Ubuntu - MongoDB Manual v7.0. (s. f.). https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-ubuntu/

Robledano, A. (2023, 14 abril). Qué es MongoDB. OpenWebinars.net. https://openwebinars.net/blog/que-es-mongodb/


