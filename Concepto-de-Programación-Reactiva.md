# Conceptos Previos

Para entender este paradigma de programación se debe saber lo que son "eventos y datos asíncronos", pues son conceptos clave en entornos donde las operaciones no se ejecutan en secuencia o en un orden predecible.

## Eventos Asíncronos:

![image](https://github.com/nahomi2004/Programacion_Reactiva/assets/130590557/cbbd748e-6119-4bac-a5f3-0a264782c07b)

Los eventos asíncronos se refieren a sucesos que ocurren independientemente del flujo principal de ejecución de un programa. En lugar de esperar de manera sincrónica a que una tarea se complete, un programa que maneja eventos asíncronos puede continuar ejecutando otras operaciones mientras espera la finalización del evento.

Ejemplos comunes de eventos asíncronos incluyen:

1. Entrada del Usuario: Por ejemplo, hacer clic en un botón, mover el ratón, o escribir en un campo de texto.

2. Solicitudes de Red: Cuando una aplicación realiza una solicitud a un servidor, la respuesta puede tardar un tiempo en llegar, y durante ese tiempo, la aplicación no se bloquea.

3. Temporizadores: La ejecución de código después de un período de tiempo específico se considera un evento asíncrono.

## Datos Asíncronos:

![image](https://github.com/nahomi2004/Programacion_Reactiva/assets/130590557/00b30f63-ecc5-4e0e-b999-9b6391e155bc)

Los datos asíncronos están relacionados con la forma en que se maneja la información que no está disponible de inmediato. En lugar de esperar bloqueado hasta que los datos estén listos, un programa puede continuar ejecutándose y manejar los datos cuando estén disponibles.

Ejemplos de datos asíncronos incluyen: 

1. Lectura/Escritura de Archivos: Cuando un programa lee o escribe en un archivo, estas operaciones pueden tomar tiempo. El manejo asíncrono permite que el programa continúe ejecutándose mientras espera la operación de entrada/salida.

2. Solicitudes de Bases de Datos: Al realizar consultas a una base de datos, la respuesta puede demorar, y durante ese tiempo, la aplicación puede realizar otras tareas en lugar de quedarse inactiva.

3. Solicitudes de API: Al realizar solicitudes a servicios web o API, la respuesta puede ser asíncrona, y el programa puede seguir ejecutándose mientras espera la respuesta.

# Concepto de Programación Reactiva 

![image](https://github.com/nahomi2004/Programacion_Reactiva/assets/130590557/e963145a-04f1-4f16-b53f-8752670518e4)

Ahora sí, sabiendo los anteriores conceptos, podemos definir a la programación reactiva como un paradigma que se enfoca al trabajo de un flujo de datos y eventos asincrónicos. Trata de analizar estos eventos y generar una respuesta ante ellos. De aquí derivan sus cuatro principios:

## Principios

### Responsivos:
Garantiza que las aplicaciones respondan rápidamente a las acciones del usuario.

Ejemplo: Imagina un videojuego en el que tu personaje responde instantáneamente a tus órdenes de moverse o saltar.

### Resilientes:
Permite que las aplicaciones sigan funcionando incluso si algo sale mal.

Ejemplo: Si estás viendo un video en línea y hay un problema momentáneo con la conexión, la aplicación podría continuar reproduciendo el video cuando la conexión se restablezca.

### Elásticos:
Permite que las aplicaciones manejen más trabajo sin volverse lentas.

Ejemplo: Si una aplicación de chat se vuelve más popular y hay más usuarios, la programación reactiva permite que la aplicación maneje todas las nuevas conversaciones sin volverse más lenta.

### Orientados a mensajes:
Los componentes se comunican enviándose mensajes, como notas, de manera eficiente y sin depender directamente unos de otros.

Ejemplo: Imagina un equipo de trabajo donde todos se comunican a través de notas adhesivas. Cada miembro del equipo puede leer y responder a las notas en su propio tiempo, sin interrupciones directas.

La programación reactiva surge como respuesta a la necesidad de construir sistemas más eficientes, escalables y resilientes en un entorno donde la asincronía y la gestión de eventos son fundamentales. Proporciona un enfoque más claro y declarativo para abordar estos desafíos, facilitando el desarrollo de aplicaciones más responsivas y robustas.

![image](https://github.com/nahomi2004/Programacion_Reactiva/assets/130590557/0f2f7bf2-7f2f-4d2c-987c-c095fb59bf0e)

# Referencias:
Íñigo, A. (2017). _¿Qué es la Programación Reactiva? Una introducción_. Profile. Recuperado el 25 de diciembre de 2023 de https://profile.es/blog/que-es-> la-programacion-reactiva-una-introduccion/