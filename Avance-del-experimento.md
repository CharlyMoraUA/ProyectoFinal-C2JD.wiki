# Actividades del experimento
1. Crear/configurar cuenta y proyecto en GCP (Completado)
2. Crear base de datos MySQL llamada "Candidatos" (Completado)
   1. Crear tablas para experimento (Completado)
   2. Cargar registros de prueba en tablas (En proceso)
3. Crear micro de consulta desplegable en docker (Completado)
4. Crear micro de creación desplegable en docker (En proceso)
5. Configurar contenedores en GCP para despliegue de micros (En proceso)
6. Desplegar micros en GCP (En proceso)
7. Realizar pruebas con Jmeter (Pendiente)

# Entidades/tablas para el experimento
Se ha realizado una revisión del enunciado del proyecto y posteriormente un análisis sobre el modelo de clases de alto nivel de la vista de información de la arquitectura propuesta para identificar las entidades/tablas necesarias para desarrollar el experimento. A continuación, se presenta modelo en el que se identifican las entidades:
![image](https://github.com/CharlyMoraUA/ProyectoFinal-C2JD/assets/98658179/615f3096-5644-4e35-998a-a250981fcd38)

# Proyecto GCP
Se ha creado un proyecto en GCP en el cual se desplegarán los componentes para la prueba:
![image](https://github.com/CharlyMoraUA/ProyectoFinal-C2JD/assets/98658179/11a34cf2-3896-42fc-b717-f273334b7be6)

## Base de datos
Si bien, en el diseño del experimento se definió que se usaría una base de datos Postgresql, durante las fases de preparación se identificó que la configuración de dicho motor usando el ORM SQLAlchemy podría ser relativamente más complejo que usando MySQL, por lo tanto, se decidió cambiar a este motor y se creo una instancia y BD en GCP:
![image](https://github.com/CharlyMoraUA/ProyectoFinal-C2JD/assets/98658179/d2a24728-8689-4f09-8580-f11bc9cf6ee9)
![image](https://github.com/CharlyMoraUA/ProyectoFinal-C2JD/assets/98658179/56681cff-5be6-43e3-9cf7-0197cbf6ca95)

## Artifact Registry
Se creo el registro de contenedores de google y se subieron ya contenedores de prueba con una version base del microservicio de creación
![image](https://github.com/CharlyMoraUA/ProyectoFinal-C2JD/assets/99044401/1296493d-a451-463b-b74b-48a6ced9eb6c)

## Cloud Run
Se realizaron despliegues del contenedor de prueba, despliegues no exitosos al momento de generar el presente reporte
![image](https://github.com/CharlyMoraUA/ProyectoFinal-C2JD/assets/99044401/f2054652-4278-4eef-bd9d-ed1df9354686)

# Microservicios
Se ha creado un repositorio en GitHub en el cual se encuentra el código de los microservicios: 
https://github.com/JEnriqueS/ExperimentoProyectoFinal.git

El repositorio presenta 3 ramas
- La rama main que es sobre la cual se dejara el código final
- Develop que es donde se desarrollo el micro de consulta
- Registro que es donde se esta desarrollando el micro de registro
Una vez se haya comprobado que ambos micros funcionan correctamente se moveran los dos a la rama main, en este momento naturalmente ambos micros comparten los mismos modelos

![image](https://github.com/CharlyMoraUA/ProyectoFinal-C2JD/assets/99044401/6808ec7a-09a1-4903-941d-8756529a21e1)

## Microservicio consulta de pruebas
Este micro es bastante sencillo, consta de una petición basada en id de una prueba, se esta considerando realizar la consulta basada en el id del candidato también o en lugar de la de la prueba y que esta entregue las pruebas del candidato.
![image](https://github.com/CharlyMoraUA/ProyectoFinal-C2JD/assets/99044401/d1168c28-3b33-4ba6-9193-136fb56e3438)

## Microservicio creación de pruebas
En este momento solo presenta la creación de candidato, necesaria para poder crear después las pruebas asociadas al candidato, sin embargo su funcionamiento permite hacer pruebas con los contenedores en GCP conectados la base de datos al tiempo que se continua el desarrollo de los endpoints necesarios para la creación de pruebas
![image](https://github.com/CharlyMoraUA/ProyectoFinal-C2JD/assets/99044401/2395a9b1-0037-41f1-85f2-67767830eeee)
