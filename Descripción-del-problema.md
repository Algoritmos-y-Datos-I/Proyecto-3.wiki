# Documentación del Proyecto Carpooling

## Descripción Concisa del Desafío

Una compañía ha optado por instaurar un sistema para contribuir a resolver la problemática de la disponibilidad de espacios de estacionamiento en su sede principal. Con este propósito, ha iniciado un proyecto que consiste en una aplicación móvil destinada a fomentar el Carpooling entre sus empleados y reducir la cantidad de vehículos en el recinto.

Esta aplicación posibilitará que los empleados que poseen un vehículo para trasladarse a la empresa indiquen si disponen de espacios disponibles y permitirá a los empleados que requieren transporte registrar sus necesidades. Basándose en esta información, el sistema deberá elegir entre dos opciones:
1. La aplicación determina qué empleados estarán en la ruta para que el empleado-conductor pueda recogerlos.
2. El conductor selecciona los pasajeros que trasladará en función de la información que tiene registrada. El sistema calcula la mejor ruta para pasar por los empleados y llegar a la empresa.

Como parte del proyecto, la empresa ha solicitado la implementación de un prototipo que simule el funcionamiento de la aplicación. El objetivo es validar con los empleados aspectos de usabilidad de la versión final del producto.

Este prototipo estará conformado por los siguientes elementos:
➔ EmployeeApp: Aplicación móvil para uso de los empleados sin vehículo.
➔ DriverApp: Aplicación móvil utilizada por los empleados que disponen de vehículos.
➔ CarpoolingServer: Encargado de gestionar toda la lógica del sistema.

La comunicación entre los elementos anteriores deberá realizarse mediante archivos JSON, y toda la información que se almacene deberá emplear archivos XML.
