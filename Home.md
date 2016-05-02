# ¡Bienvenidos a ClaySnake Wiki!
Aquí iré escribiendo lo que se debe de hacer del proyecto y quién lo está haciendo (si aplica), también escribiré algunas recomendaciones sobre lo que hay que hacer ya sea pedazos de código o búsquedas que creo les puede guiar a una solución. Claro que cualquier duda me la pueden consultar y si hace falta por tiempo o algo también ayudaré con los scripts.

Liga con los documentos de diseño [aquí](https://drive.google.com/drive/folders/0B0OWdasajXhFTEFiNUgtUzNHRkU).

IMPORTANTE

Recuerden Estructuras de Datos. La serpiente funciona como una lista ligada, la cabeza apunta a la siguiente parte del cuerpo y así sucesivamente hasta llegar a la cola. La variable con la referencia se llama siguienteParte y es de tipo ACuerpo que es una clase donde heredan Cabeza, PartesCuerpo y Cola. (ACuerpo es una clase abstracta).

1. Muerte

   Si la serpiente se muere y se reinicia, todas las partes del cuerpo de eliminan. ¿Entonces a dónde debería apuntar la Cabeza? Entonces tanto la cabeza y la siguiente parte son las que se reinician.
   Tienes que iterar por la serpiente para saber cuál es Cabeza, cuáles son Cuerpo y cuál es Cola.
   Busca la función Destroy.
   
   

1. Crecimiento de la serpiente

    Primero hay que hacer la función para aumentar la serpiente y luego vemos como se debe activar.
    Lo que vas a cambiar con la función son las referencias esencialmente, el único otro cambio que harías (si acaso) es el Transform de la cola.
    Vas a tener que crear una función para Cabeza, PartesCuerpo y Cola, probablemente para hacerlo más práctico tendrás que declararla en ACuerpo.

1. Movimiento
   Es cuestión de jugar con las variables para ver con que configuración se mueve mejor la serpiente.

1. Menú de inicio
    
    No es indispensable pero es importante, necesitamos saber usar la UI de unity.
    
    Videos: https://unity3d.com/es/learn/tutorials/topics/user-interface-ui

Hasta ahora este será el alcance del proyecto para tener un demo jugable.
