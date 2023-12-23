# Conceptos claves
## ¿Qué es?

Para entender este paradigma de programación se debe saber lo que son "eventos y datos asíncronos", pues son conceptos clave en entornos donde las operaciones no se ejecutan en secuencia o en un orden predecible.

### Eventos Asíncronos:

Los eventos asíncronos se refieren a sucesos que ocurren independientemente del flujo principal de ejecución de un programa. En lugar de esperar de manera sincrónica a que una tarea se complete, un programa que maneja eventos asíncronos puede continuar ejecutando otras operaciones mientras espera la finalización del evento.

Ejemplos comunes de eventos asíncronos incluyen:

1. Entrada del Usuario: Por ejemplo, hacer clic en un botón, mover el ratón, o escribir en un campo de texto.

2. Solicitudes de Red: Cuando una aplicación realiza una solicitud a un servidor, la respuesta puede tardar un tiempo en llegar, y durante ese tiempo, la aplicación no se bloquea.

3. Temporizadores: La ejecución de código después de un período de tiempo específico se considera un evento asíncrono.

### Datos Asíncronos:

Los datos asíncronos están relacionados con la forma en que se maneja la información que no está disponible de inmediato. En lugar de esperar bloqueado hasta que los datos estén listos, un programa puede continuar ejecutándose y manejar los datos cuando estén disponibles.

Ejemplos de datos asíncronos incluyen: 

1. Lectura/Escritura de Archivos: Cuando un programa lee o escribe en un archivo, estas operaciones pueden tomar tiempo. El manejo asíncrono permite que el programa continúe ejecutándose mientras espera la operación de entrada/salida.

2. Solicitudes de Bases de Datos: Al realizar consultas a una base de datos, la respuesta puede demorar, y durante ese tiempo, la aplicación puede realizar otras tareas en lugar de quedarse inactiva.

3. Solicitudes de API: Al realizar solicitudes a servicios web o API, la respuesta puede ser asíncrona, y el programa puede seguir ejecutándose mientras espera la respuesta.

## Manifiesto Reactivo
## Patrón Observer
## Ventajas y Desventajas
## Frameworks Reactivos
## Operadores