
# Antivirus LSJ

El presente trabajo fue elaborado por Steven Naranjo Mora, Luis Brenes Sanabria, Jasson Romero Ureña para el primer proyecto Proyecto de investigación y desarrollo del curso IF-6000 Redes en los negocios de la carrera Bachillerato en Informática Empresarial, Sede del Atlántico, Universidad de Costa Rica. El proyecto simula una  sistema antivirus, el cual está desarrollado usando Python versión 3.5. Dicho sistema esta elaborado siguiendo una arquitectura cliente servidor. 

**Servidor:** El servidor cuenta con la base de datos con las firmas de archivos registrados como peligrosos, y se mantiene esperando por peticiones. Se utilizará MD5 para calcular la firma de los archivos. Además, mantiene una base de datos con el registro de los clientes activos y los archivos que ha detectado cada uno de los clientes como peligrosos. El servidor funciona de forma centralizada.

**Cliente:** El cliente se conecta al servidor al iniciar y registra su dirección IP, y el servidor le envía la base de datos de firmas. Asimismo, el cliente envía la información de los virus detectados al servidor. El cliente funciona de forma residente en cada computadora cliente y es un proceso que se ejecuta de forma indefinida.
![](https://github.com/sNaranjoM/ProyectoAntivirusRedesIILuisJassonSteven/issues/1)

[https://github.com/sNaranjoM/ProyectoAntivirusRedesIILuisJassonSteven/issues/1](https://github.com/sNaranjoM/ProyectoAntivirusRedesIILuisJassonSteven/issues/1)