# Entregable

## 1.ALCANCE

Para la planificación del alcance del proyecto debemos tener en cuenta los siguientes factores.


![WhatsApp Image 2022-02-18 at 7 55 54 PM](https://user-images.githubusercontent.com/45807912/154829797-6cd78adc-09fa-437d-bab6-7baaa82c84a7.jpeg)


A partir de esto se podrá determinar cual será el punto de progreso hasta el cual se llegará y para esto se creará un MVP que cumpla con lo siguiente:

* Navegación agradable para el usuario final, donde este encuentre fácilmente solución a sus necesidades.
* Arquitectura detallada y ordenada que permita la adecuada escalabilidad del proyecto.
* Se manejará persistencia de datos a pequeña escala.
* La aplicación será totalmente funcional en los siguientes aspectos:
* Ingreso a la plataforma.
* Manejo del dinero.
* Almacenamiento de registros.


A manera de resumen y precisando detalles, La Billetera Virtual realizada por TOPI en alianza con Tuya, será un aplicativo Web totalmente funcional de la parte del usuario y el FrontEnd, donde se podrá realizar con éxito el registro de usuarios, su reconocimiento adecuado y almacenada en bases de datos, este a su vez podrá navegar por la plataforma y a través de un saldo imaginario podrá interactuar con todas las bondades del programa teniendo total control de este. 

La plataforma manejará todo el branding de la compañía, sus modelos, su ideología, colores, estilos, todo se visualizará en la Billetera Virtual.

En el apartado de bajo nivel, base de datos y estructura la plataforma se adecuará a un modelo ejecutable en un hosting local, que bien si pueda escalarse, pero su grado de seguridad, tiempos de respuesta, volumen de datos será algo trabajado en una posterior continuación del proyecto



## 2.DESCRIPCIÓN DE COMPONENTES

* **Página web**: interfaz donde se encontrarán las diferentes opciones disponibles para los usuarios relacionadas con la billetera universitaria.
Control parental: interfaz especial en la cual los padres de los estudiantes podrán estar al tanto de las transacciones que se hacen en las cuentas de sus respectivos hijos.
* **Empresas**: interfaz por la cual se le realizará el pago a las empresas a la hora de comprar un producto o servicio.
* **Pagos**: componente donde se le dará manejo a todo lo relacionado con los pagos de los usuarios al momento de hacer una compra o uso de un servicio a través de la billetera universitaria.
* **Clave dinámica**: componente en el cual se manejará el algoritmo que permite la obtención y generación de una clave dinámica que se le otorgará a los usuarios con fines de seguridad.
* **Recargas**: componente donde se controlará el tema de las recargas de dinero a la billetera virtual, ya sea en plataformas como PSE, Mercado Pago u otras o mediante otras alternativas.
* **Promociones**: componente que se encargará de gestionar las promociones que se obtengan por el uso de la billetera universitaria, informándoles constantemente a los usuarios.
* **Destinar gastos**: componente que permitirá a el usuario definir en que va a destinar sus gastos, con el fin de que pueda tener un mayor control de sus finanzas. Ejemplo: 50% comida, 30% gimnasio y 20% otros.
* **Historial**: componente que controlará todo el historial de las transacciones hechas por el usuario, bien sea por pagos o por recargas que haya realizado.
* **Base de datos**: componente fundamental encargado de gestionar toda la información del sistema, ya sea para guardar datos nuevos, eliminarlos, actualizarlos o leerlos.

## 3.DIMENSIÓN DEL SISTEMA

* **Despliegue**: Inicialmente en Antioquia
* **Cantidad de usuarios que lo usarán inicialmente**:1500 personas
* aproximadamente
* **Cantidad de usuarios en la página simultáneamente**: 100 personas
aproximadamente
* **Tiempo de carga página principal**: Menos de 2 segundos
* **Tiempo de carga entre páginas**: Menos de 0.8 segundos
* **Cantidad de peticiones**: Menos de 50 por segundo


## 4.OTROS REQUISITOS NO FUNCIONALES

* EL sistema debe de dejar al usuario el correcto uso por un tiempo continuo de al menos 15 minutos.
* La página debe poder ser abierta en cualquier navegador, sea de escritorio o mobil.
* La base de datos debe de estar normalizada y bien estructurada para un funcionamiento agíl y rapido.
* La página debe de tener constancia en todas las vistas.
* La página debe de tener una UX y UI amigable y eficiente ante el usuario.
* El software debe ser desarrollado con React, Nest.js y SQL.
* El sistema debe ser fácil de usar.
* El sistema debe ser responsive.
* El programa contará con un botón ayuda el cual explicará las funciones implementadas en la app hasta esa versión.
* En caso de errores, la aplicación debe notificar al usuario de forma clara, que datos está ingresando mal.
* Actualizaciones periódicas de MVP.

## 5.DIAGRAMA DE CLASES

![P2 drawio](https://user-images.githubusercontent.com/45807912/154830086-1263854c-888b-44bb-800c-4f4233c1d39d.png)

## 6.DIAGRAMA DE COMPONENTES DEL SISTEMA

![WhatsApp Image 2022-02-18 at 4 33 12 PM](https://user-images.githubusercontent.com/45807912/154830128-75e97ca4-c971-4538-b151-166f5bee3e01.jpeg)

## Enlace del documento de arquitectura

**https://docs.google.com/document/d/1q6iBaW7IVJdWWTXKT0VBhomnCHJ3byV1r9fPe53g86Y/edit?usp=sharing**
