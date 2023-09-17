# Actividades del experimento
1. Crear/configurar cuenta y proyecto en GCP
2. Crear base de datos MySQL llamada "Candidatos"
   1. Crear tablas para experimento
   2. Cargar registros de prueba en tablas
3. Crear micro de consulta desplegable en docker
4. Crear micro de creación desplegable en docker
5. Configurar contenedores en GCP para despliegue de micros
6. Desplegar micros en GCP
7. Realizar pruebas con Jmeter

# Entidades/tablas para el experimento
Se ha realizado una revisión del enunciado del proyecto y posteriormente un análisis sobre el modelo de clases de alto nivel de la vista de información de la arquitectura propuesta para identificar las entidades/tablas necesarias para desarrollar el experimento. A continuación, se presenta modelo en el que se identifican las entidades:
![image](https://github.com/CharlyMoraUA/ProyectoFinal-C2JD/assets/98658179/615f3096-5644-4e35-998a-a250981fcd38)

# Proyecto GCP
Se ha creado un proyecto en GCP en el cual se desplegarán los componentes para la prueba:

