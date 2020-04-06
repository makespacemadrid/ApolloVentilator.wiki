(Darle a editar y añadir vuestro resumen del día)

**05-04-2020**
* Añadir socketio para lectura de graficas con pygraph y qt. Parece que se pierden datos, proximos pasos, añadir la logica de alertas, notificaciones y restruturar el codigo. 
* Grafana e influxdb para métricas. (falta detalle)
* Debug de ciclos PID. (falta detalle)



**04-04-2020**
* Búsqueda de ayuda - Intento de contacto con proyectos similares para pedir referencias de válvulas y proveedores con stock
* Múltiples gráficas con PyQt5 y pygraph. Pendiente de probar. 



**03-04-2020**
* Documentación 
* Simplificado el menú lateral de la wiki.
* Mejorado el [listado de materiales](https://github.com/makespacemadrid/ApolloVentilator/wiki/Lista-de-materiales) y añadida la [issue](https://github.com/makespacemadrid/ApolloVentilator/issues/52) para completar el listado y hacer el BOM detallado.
* Actualizadas las páginas de materiales específicas y añadida la página para la caja y el [issue](https://github.com/makespacemadrid/ApolloVentilator/issues/61) para elegirla y comprarla.
* Enviado un correo a Malaga Respira para que nos envíen información sobre su proyecto.

* Conseguidos sensores de presión y caudalimetros en Mouser.

* Pruebas con las servo-válvulas de MUR


**02-04-2020**

* Reunión Contactos médicos
Quién
- Oscar - 
- Javi - Javi de la paz ha 
- Pepe - Respiradores4all, les he escrito estoy pendiente de respuesta.
- Maes - Neumóloga, redactadas preguntas formato sencillo del documento. 

Qué hay que pasarles
 -  Documento de dudas (En revisión - equipo) - https://docs.google.com/document/d/1nfRFYfgiBKaSGKO-Y3W5igNbmBMEbDM7RaoxasZoSUs/edit?usp=sharing
 - Documentos Requisitos /(incluye sección de alarmas) (En revisión - Equipo) https://github.com/makespacemadrid/ApolloVentilator/wiki/1.-Requisitos-del-sistema
 - Casos de uso (sin hacer - Gabi) - https://github.com/makespacemadrid/ApolloVentilator/wiki/1.4-Casos-de-uso

Roadmap
- Funcionamiento modo presión


Equipos:
* PyQtgraph vs QtChart vs Matplotlib con su integración con Qt5. Investigación de actualización de sólo la serie.
* Hardware, descartada valvula de lavadora 1/2"; Mal caudal, mal tiempo de servicio(se calienta y pierde efectividad).
* Arduino, refactor-renaming de la clase ventilator. Más pruebas con el PID,las pruebas fallidas se debían a la mala linealidad del control de válvulas por pulso.Falta investigar más o cambiar de actuador(válvula de pinza 3D?)
* Repositorio, añadida página frontal con github pages


**01-04-2020**

* Repositorio
Añadida Licencia GPL3

* Hardware/Compras.
Gestiones para conseguir caudalímetros y sensores de presión
* Firmware.
Pruebas de bucle PID para gestionar las válvulas.


**31-03-2020**

* Documentación. 
Actualizada la wiki. He añadido varias paǵinas nuevas y editado el sidebar con las páginas más relevantes.
Vamos a hacer una documentación como la de https://e-vent.mit.edu/
Sobre el tema de requisitos del sistema, he incluido las especificaciones de requisitos de UK y el proyecto Event del MIT.


**29-03-2020**

* Prototipo. Añadido display y encoders para controlar los parámetros bácicos.
* Software. Todas las ramas se han integrado en una.
* Documentación. Hemos comenzado a documentar en la wiki.
* Se quieren hacer pruebas de conjunto del prototipo. Hay espectativas de lograr que el prototipo pueda ponerse a funcionar (ciclos inspiración / expiración) y muestre los datos en el display y en el visor de python.


\[![VideoLog](https://img.youtube.com/vi/rqsuxhqOQIo/0.jpg)](https://www.youtube.com/watch?v=rqsuxhqOQIo)