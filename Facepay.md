# 1. Descripción del Evento
El proyecto se enmarca en el desarrollo de un sistema de software de Gestión de Nómina y Asistencia Inteligente con Reconocimiento Facial. La idea es automatizar el registro de asistencia de los empleados mediante reconocimiento facial y, con esa información, calcular de manera automática la nómina. El sistema también generará informes periódicos y permitirá la consulta remota desde distintas ubicaciones.

# 2. Diseño Arquitectónico del Proyecto
El sistema se compondrá de los siguientes componentes:

**Backend**: Desarrollado en Django y Django REST Framework. Será responsable de la lógica de negocio, el procesamiento de registros de asistencia y el cálculo de la nómina. Se conectará a una base de datos PostgreSQL alojada en la nube.

**Frontend**: Una web app en React que permitirá a los usuarios (empleados y administradores) consultar la información y generar reportes.

**Integración con Reconocimiento Facial**: Un módulo o API (desarrollado en Flask o FastAPI) que recibe datos del sistema de reconocimiento facial (usando OpenCV) y los envía al backend de Django.


### El flujo general es el siguiente:

1. El sistema de reconocimiento facial captura la imagen del empleado y, al identificarlo, envía un registro (con hora y tipo: entrada/salida) a la API.

2. La API integra esos datos en el backend (Django), que guarda la información en la base de datos.

3. El backend procesa los registros para calcular la nómina (usando tareas automáticas programadas, por ejemplo, con Celery y Redis).

4. El administrador/RRHH puede consultar el historial y generar reportes a través de la web app en React.

# 3. Actividades y Artefactos
## 3.1. Selección del Dominio y Definición del Contexto y Alcance
### Descripción del Dominio:
Gestión de Nómina y Asistencia Inteligente

**Objetivo:**
Automatizar el registro de asistencia mediante reconocimiento facial y, a partir de ello, calcular la nómina de forma automática para mejorar la eficiencia administrativa y la exactitud de los registros laborales.

### Descripción General del Alcance

**Registro de Asistencia:** Captura de entradas y salidas mediante reconocimiento facial.

**Cálculo de Nómina:** Procesamiento de los registros para determinar horas trabajadas y generar la nómina.

**Generación de Informes:** Creación de reportes quincenales y mensuales, y programación de pagos en fechas específicas (por ejemplo, los días 5 y 20 de cada mes).

**Acceso Remoto:** Una web app que permita a empleados y administradores consultar la información desde cualquier lugar.


### Diagrama de Contexto (Descripción textual):

**Actores:**

**Empleado:** Se registra al pasar por el sistema de reconocimiento facial.

**Sistema de Reconocimiento Facial:** Captura imágenes, identifica al empleado y envía el registro a la API.

**Sistema Externo de Notificaciones:** Envía alertas y confirmaciones de pago.

**Administrador de RRHH:** Consulta y valida los registros de asistencia y nómina.

![image](https://github.com/user-attachments/assets/94d13d9a-3c9f-48f4-b445-3f9db368255d)



### Sistema Central:

API REST en Django: Gestiona la recepción de registros, cálculo de nómina y generación de reportes.

### Sistemas Externos:

Módulo de Reconocimiento Facial (Flask/FastAPI).

**Clientes Web:** Acceso a través de la web app en React.


## 3.2. Definición de Funcionalidades (Requisitos Funcionales)
### Listado de Funcionalidades (Historias de Usuario)
**HU1:** Registro Automático de Asistencia
Como empleado,
Quiero que mi entrada y salida se registren automáticamente mediante reconocimiento facial,
Para asegurar que mi horario se capture sin intervención manual.

**HU2:** Consulta de Historial de Asistencia y Nómina
Como administrador,
Quiero acceder a un panel donde pueda ver la asistencia y la nómina de los empleados,
Para validar los registros y gestionar los pagos.

**HU3:** Cálculo Automático de Nómina
sistema de nómina,
Calculará automáticamente el salario basado en las horas trabajadas,
Para agilizar el proceso de pago quincenal y mensual.

**HU4:** Generación de Reportes
Como administrador,
Quiero generar informes en PDF/Excel,
Para contar con documentación y análisis de la información procesada.

**HU5:** Notificaciones de Pagos
Como empleado,
Quiero recibir notificaciones cuando se realice un pago,
Para estar informado sobre mi nómina.

![image](https://github.com/user-attachments/assets/b5630d6a-b9d0-4877-add6-20796b5ac778)


### Vista Arquitectónica de Descomposición y Breve Descripción de Módulos/Submódulos
**Vista Arquitectónica:**

**Módulo Backend:**

**Gestión de Usuarios y Autenticación:** Registro de empleados, inicio de sesión y permisos.

**Módulo de Asistencia**: Recepción y almacenamiento de registros de entrada/salida.

**Módulo de Nómina:** Cálculo automático basado en la información de asistencia, generación de informes y registro de pagos.

**API REST:** Exposición de endpoints para que el frontend y otros sistemas consuman la información.

**Tareas Programadas:** Uso de Celery y Redis para cálculos periódicos (quincenal, mensual).

### Módulo Frontend (React):

**Dashboard de Administración:** Visualización de reportes y consulta de nómina.

**Módulo de Asistencia:** Panel para consultar registros de entrada y salida.

**Módulo de Reportes:** Interfaz para generar y descargar informes en PDF/Excel.

### Módulo de Integración:

**API de Reconocimiento Facial**: Servicio (en Flask o FastAPI) que recibe y valida los datos de asistencia enviados por el sistema de reconocimiento facial y los reenvía a Django.

### Contenerización y Despliegue:

Docker: Contenedores para cada servicio (backend, frontend, base de datos, servicios auxiliares).

## 3.3. Selección del Lenguaje de Programación y Framework


![image](https://github.com/user-attachments/assets/6c984dcf-66bd-4cd6-a63a-89e1353f7003)


**Lenguaje de Programación:** Python

Python es un lenguaje de alto nivel, fácil de aprender y con una sintaxis limpia. Su amplia comunidad y gran cantidad de librerías lo hacen ideal para el desarrollo rápido de aplicaciones complejas y escalables.


**Framework: Django + Django REST Framework**

**Django:** Es un framework web robusto y maduro que facilita la creación de aplicaciones seguras y escalables mediante el uso de un ORM integrado, administración automática, y un enfoque modular.

**Django REST Framework (DRF):** Extiende Django para facilitar la construcción de APIs RESTful, permitiendo que el frontend en React y otros servicios se comuniquen de forma sencilla y segura con el backend.

### 3.4. Selección de la Base de Datos

**Base de Datos:** PostgreSQL

### Diseño General de la Base de Datos

**a) Tabla de Empleados**
Esta tabla contendrá la información esencial de cada empleado. Se guardarán datos como el nombre, correo electrónico, y un identificador único para el reconocimiento facial. Además, se incluirán detalles laborales como el cargo y el salario base. Esta información permitirá relacionar cada registro de asistencia y nómina con un empleado específico.

**b) Tabla de Asistencia**
Esta tabla registrará cada evento de entrada y salida de los empleados. Cada registro incluirá:

Fecha: El día en el que se realizó el registro.

Hora de Entrada: La hora en la que se detecta al empleado al ingresar.

Hora de Salida: La hora en la que se detecta al empleado al salir. Cada registro de asistencia estará vinculado a un empleado de la tabla de Empleados. Si un empleado registra dos veces el mismo día, se actualizará el registro para reflejar tanto la entrada como la salida.

**c) Tabla de Nómina**
Aquí se almacenarán los cálculos de nómina correspondientes a un período determinado (por ejemplo, quincenal o mensual). En esta tabla se guardarán datos como:

El rango de fechas del período de cálculo.

El total de horas trabajadas durante ese período.

El salario calculado aplicando el salario base (y considerando bonificaciones o descuentos, si los hubiera). Esta tabla permite consolidar la información de asistencia para generar la nómina de cada empleado.

**d) Tabla de Pagos**
Esta tabla llevará un historial de los pagos efectuados a los empleados. Cada registro de pago incluirá:

La fecha en la que se realizó el pago (por ejemplo, los días 5 o 20 del mes).

El monto pagado.

El estado del pago (por ejemplo, pendiente o completado).

La referencia al período de nómina al que corresponde el pago. Esto facilita el seguimiento y auditoría de los pagos realizados.

### 2. Relación entre las Tablas y Flujo de Datos
**Vinculación entre Empleados y Asistencia:**
Cada registro de asistencia se relaciona con un empleado específico, utilizando el identificador del empleado. Esto permite saber quién ha registrado su entrada y salida en un día determinado.

**Conexión entre Asistencia y Nómina:**
Los registros de asistencia se utilizan para calcular el total de horas trabajadas en un período. Con esa información se genera un registro en la tabla de Nómina, que consolida el total de horas y determina el salario a pagar.

**Integración de Nómina y Pagos:**
Una vez calculada la nómina, se utiliza la tabla de Pagos para registrar cuándo se efectúa el pago a cada empleado. Esto incluye la fecha de pago y el monto, permitiendo llevar un control del historial de pagos.

### 3. Funcionamiento General del Sistema
**Registro de Asistencia:**

Cuando un empleado pasa por el sistema de reconocimiento facial, se registra su hora de entrada (y, al volver, su hora de salida) en la tabla de Asistencia.

**Cálculo de la Nómina:**

De forma periódica (por ejemplo, quincenal o mensual), se procesan los registros de Asistencia para sumar las horas trabajadas. Con esa suma se genera un registro en la tabla de Nómina, en el cual se calcula el salario basado en el salario base y cualquier ajuste necesario.

**Registro de Pagos:**

En las fechas establecidas (como el 5 y el 20 de cada mes), se crea un registro en la tabla de Pagos para reflejar que se ha efectuado el pago correspondiente al período de nómina.

![image](https://github.com/user-attachments/assets/07531718-1eeb-4430-b26a-0e9756ed610d)




Integrantes del Proyecto:

Miguel Fuentes ID - 815538
