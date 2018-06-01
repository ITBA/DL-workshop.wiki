# Instalación

> Para completar este tutorial deberán tener una mínima noción de cómo usar una terminal *bash*. Si nunca usaron una terminal, proponemos el siguiente [link](https://ryanstutorials.net/linuxtutorial/) con un tutorial simple acerca de la terminal.

Sigan los siguientes pasos para completar los requisitos.

## 1. Bajar el código

Para empezar, deberán bajar todo los códigos del repositorio (o bien, clonar el repositorio, para usuarios más expertos). Para esto, dirigirse al *tab* `Code` que podrán observar en la barra superior de la página.

Una vez en el `Code`, localizar un botón **Clone or download**. Click ahí y luego en **Download ZIP**.

Debería comenzar la descarga del repositorios (es decir, del conjunto de códigos).

## 2. Descomprimir el código

Luego, deberán descomprimir el código en una carpeta de su preferencia. Por ejemplo, en `/usuario/mi_carpeta/DL-workshop`.

Los que clonaron el proyecto, deben evitar este paso.

## 3. Abrir una terminal y dirigirse a la carpeta descomprimida

Deben abrir una terminal y con el comando `cd`, moverse hasta la carpeta descomprimida. Una vez allí, si ejecutan `ls`, deberán ver una lista con el contenido del repositorio.

## 4. Instalar las dependencias

En la terminal, ejecutar:

```
$ pip3 install -r requirements.txt
```

*Notar que el caracter `$` no forma parte del comando, es simplemente para representar el *prompt* de la terminal.*

Si este paso fue completado exitosamente, ya estan listos para ejecutar todos los programas!

> PARA USUARIO EXPERTOS: siéntanse libre de utilizar alguna herramienta como `virtualenv` para encapsular las dependencias.