
# Antivirus LSJ

El presente trabajo fue elaborado por Steven Naranjo Mora, Luis Brenes Sanabria, Jasson Romero Ureña para el primer proyecto Proyecto de investigación y desarrollo del curso IF-6000 Redes en los negocios de la carrera Bachillerato en Informática Empresarial, Sede del Atlántico, Universidad de Costa Rica. El proyecto simula una  sistema antivirus, el cual está desarrollado usando Python versión 3.5. Dicho sistema esta elaborado siguiendo una arquitectura cliente servidor. 

**Servidor:** El servidor cuenta con la base de datos con las firmas de archivos registrados como peligrosos, y se mantiene esperando por peticiones. Se utilizará MD5 para calcular la firma de los archivos. Además, mantiene una base de datos con el registro de los clientes activos y los archivos que ha detectado cada uno de los clientes como peligrosos. El servidor funciona de forma centralizada.

**Cliente:** El cliente se conecta al servidor al iniciar y registra su dirección IP, y el servidor le envía la base de datos de firmas. Asimismo, el cliente envía la información de los virus detectados al servidor. El cliente funciona de forma residente en cada computadora cliente y es un proceso que se ejecuta de forma indefinida. 


***

# Interfaz grafica
![](https://github.com/sNaranjoM/ProyectoAntivirusRedesIILuisJassonSteven/blob/img/WhatsApp%20Image%202020-11-13%20at%2006.06.37.jpeg)
Como se puede observar, tanto el cliente como el servidor cuentan con su interfaz grafica. En la parte del servidor se pueden visualizar los usuarios disponibles, y los archivos que han sido identificados como contagiados. Por otra parte el cliente cuenta con la opción de agendar un análisis, identificar un archivo como malicioso, y realizar un análisis a una carpeta destino. Así como la visualización de los resultados, en los cuales se puede observar cuales archivos están contagiados y cuales están libres, además de la lista de citas agendadas.

***
# IDE's y herramientas:

**1. PyCharm 2020.2 (Professional Edition)** entorno de desarrollo para programación en el lenguaje python por la empresa JetBrains

**2. MySQL Workbench 8.0.2** gestor de bases de datos SQL. Nombre de la base de datos: Antivirus_Proyecto_Redes2_LSJ. Alojada en el servidor de UCR - Turrialba

***

# Librerías:

**1. pymysql** para la conexión con la bases de datos MySql. La versión implementada es 0.10.1 

**2. PySimpleGUI** para el manejo del GUI. Versión 

**3. socket ** para crear un canal de conexión o socket.

**4. threading ** Para el manejo de hilo demonios para la verificación y actualización de datos en la interfaz grafica

