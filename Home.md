# Welcome to the retoPractico wiki
Para el primer punto se exponen un diagrama entidad relación el cual permite tener toda la informacíon acerca del esquema relacional que se plantea:
!![](https://github.com/danielLopezRendon/retoPractico/blob/main/diagramaEntidadRelacion.png)

Para el caso puntual se opta por un mini proyecto de Cuentas bancarias.

Adicional a esto anexo los scripts para la ejecución en una base de datos Oracle 11g:

https://github.com/danielLopezRendon/retoPractico/blob/main/scripts.sql

Allí se encontrara toda la informacion relacionada al esquema de las bases de datos,se opto por el uso de esta version del motor debido a las instalaciones que se tenian,adicional a esto cabe resaltar que dentro del codigo en las entidades se hace relación a las secuencias,esto debido a que esta version no tenia implementado el auto incrmental que las porteriores versiones de oracle si lo tienen.


Punto 2.
En esta estapa se optó por una arqutectura de capas(debido al tamaño de la estructura de datos y demas)adicional a esto tambien se hace referencia al ecosystema completo, no solo del crud si no a la propuesta  planteda para todo un esquema de microservios con ese pruducto de banco.
![](https://github.com/danielLopezRendon/retoPractico/blob/main/ArquitecturaMicroService.png)

Nota:No se monta toda la arquitectura debido a la solicitud  del crud ,pero se deja plateada para implementar posteriormente.

Punto 3.
Para las pruebas unitarias se usa junit y mokito
![](https://github.com/danielLopezRendon/retoPractico/blob/main/pruebasUnitarias.png)

Punto 4.
Para el consumo de la documentación se puede realizar por http://localhost:9122/client/swagger-ui/index.html

Para el proceso de despliegue en un ambiente  local,se deben tener parametrizadas la base de datos oracle correspondiente version 11g,allí se deberan crear las tablas pasadas en el script del punto 3.

Para el proceso de despligue en docker se realizará de la sigueinte manera:
El proyecto ya tiene parametrizada un dokerfile.
Se deberan ejecutar los siguientes comandos en un servidor docker :


crear la imagen 
Docker build -t client-0.0.1

Generar el contenedor 

Docker run -P -d --name client --memory 1g  client-0.0.1

esto sin usar docker hub,en caso de relizarlo con este poner lo siguiente


Crear la imagen 
Docker build -t userDockerHub/client-0.0.1

Generar el contenedor 

Docker run -P -d --name client --memory 1g  userDockerHub/client-0.0.1



Punto 6 .

-Para el despliegue lo realicé en una red privada debido a alguna limitaciones,sin embargo en caso de ser necesario se puede revisar.
-el docker file y el docker compose estan en el proyecto en : https://github.com/danielLopezRendon/retoPractico/blob/main/Dockerfile y https://github.com/danielLopezRendon/retoPractico/blob/main/docker-compose.yml

-Mi conocimiento con nubes no es tan alto debido a que siempre he trabajado onPremisse sin embargo este año comence a estudiar para la primer certificacion de aws ,por ende para el despliegue en el a nube puedo indicar que por medio de : crear una Elastick Beanstalk ,donde se le definen que tipo de proyecto se va a subir allí ,cuando se crean ese espacio de trabajo se pueden generar pipelines y asociarlos a github , asi para que cuando se realice un commit en github este llame a aws para que realice la construcción y despliegue del proyecto.


PD:A nivel de experiencia de uso  de las apis se generó un cuerpo de respuesta,para lo acertado y para los errores.

Anexos ![](https://github.com/danielLopezRendon/retoPractico/blob/main/estructuraEnBD.png)



