Para poder correr el programa que consume un video de los Simpsons y clasifica a los personajes que aparecen en escenar, seguir los siguientes pasos:

1. Abrir una terminal
2. Moverse con el comando `cd` hasta el repositorio (es decir, la carpeta de los códigos).
3. Ejecutar:

```
$ python3 live_simpsons.py ./videos/simpsons.mp4
```

> Recordar que `$` no forma parte del comando, sino que representa al prompt de la terminal (ustedes solo tienen que tipear "python3 live_simpsons.py ./videos/simpsons.mp4".

Pueden cambiar el parámetro del video en el comando por el video que ustedes quieren. Por ejemplo, si tiene un video en `/video/demo.mp4`, entonces correr `python3 live_simpsons.py /video/demo.mp4`.

4. El programa va a abrir una ventana con el video donde en la esquina superior izquiera aparecerá cada personaje.