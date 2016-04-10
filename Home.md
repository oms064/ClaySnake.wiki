# ¡Bienvenidos a ClaySnake Wiki!
Aquí iré escribiendo lo que se debe de hacer del proyecto y quién lo está haciendo (si aplica), también escribiré algunas recomendaciones sobre lo que hay que hacer ya sea pedazos de código o búsquedas que creo les puede guiar a una solución. Claro que cualquier duda me la pueden consultar y si hace falta por tiempo o algo también ayudaré con los scripts.

Liga con los documentos de diseño [aquí](https://drive.google.com/drive/folders/0B0OWdasajXhFTEFiNUgtUzNHRkU).


1. Movimiento de la serpiente (Rodrigo)

     El problema principal no es en el movimiento de la cabeza sino que el resto del cuerpo lo siga correctamente, sobre todo cuando la serpiente gira. Buscar lo que son las corrutinas en Unity (cómo se declaran, qué es el yield y cómo funciona) y la función StartCourtine().

     La otra opción es con las mismas corutinas usar el WaitForSeconds para que el movimiento sea cada X cantidad de tiempo y así la posición de una parte del cuerpo se iguala a la posición de la parte que le sigue. Creo esta es la forma más fácil, pero se requiere que la cabeza funcione igual o se pueda sincronizar de otra manera. Esto también haría muy lento a la hora de jugar el juego.

1. Generación de la comida

     Se puede usar la función Instance para generar la comida; sin embargo esta función es muy cara computacionalmente entonces lo mejor sería tener una sola instancia de comida y cada vez que la serpiente lo alcance sólo cambie a una posición válida. Buscar la función OnTriggerEnter() y  UnityEngine.Random.Range(). También se requiere saber sobre RigidBody.

1. Crecimiento de la serpiente

     Si se tiene bien definido el movimiento de la serpiente, el crecimiento es sólo agregar un objeto al final de la fila con sus respectivas referencias. Existe un detalle, y es que esta parte del cuerpo se genera después de que la última parte del cuerpo haya pasado por el lugar donde estaba originalmente la comida. Esto está muy ligado con el movimiento de la serpiente.

    EXTRA: Que la nueva parte de la serpiente se genere con un color diferente. Buscar Renderer.material.Color o MeshRenderer.Material.Color


1. Muerte de la serpiente

     La serpiente muere cuando choca con otro objeto, en este caso puede ser ella misma o una pared, cuando se muere la serpient regresa a su posición inicial. Buscar OnCollisionEnter().  También se requiere saber sobre RigidBody.

     EXTRA: Idealmente debería abrirse un menú para preguntar el jugador si desea intentar de nuevo en lugar de reiniciar automáticamente. Buscar sobre la UI de Unity, qué es un canvas, qué es un textbox y qué es un botón y cómo se utilizan con los scripts.

1. Menú de inicio
    
    No es indispensable pero es importante, necesitamos saber usar la UI de unity.
    
    Videos: https://unity3d.com/es/learn/tutorials/topics/user-interface-ui

Hasta ahora este será el alcance del proyecto para tener un demo jugable.
