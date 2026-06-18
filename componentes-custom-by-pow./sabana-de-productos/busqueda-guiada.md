# 📌 Búsqueda guiada

## Descripción

Este componente permite brindarle un asesoramiento más personalizado al cliente mediante una serie de preguntas configurables desde el admin de VTEX. El mismo sólo se mostrará en la categoría Pinturas

{% hint style="info" %}
Actualmente este componente está configurado para que se visualice únicamente en las sub-categorías Látex y Esmaltes
{% endhint %}

## **Pasos para la configuración**

1. Acceder al administrador de VTEX.
2. Ingresar por **Storefront** → **Site Editor**.
3. Una vez allí, podemos configurarlo desde la home y al ingresar, haremos click en **Seach Guieded - Busqueda Guiada.**

<figure><img src="../../.gitbook/assets/1 (5).png" alt=""><figcaption></figcaption></figure>

4. Al ingresar, vamos a visualizar las siguientes opciones:

<figure><img src="../../.gitbook/assets/2 (5).png" alt=""><figcaption></figcaption></figure>

* **¿Desea mostrar el componente?:** Esta opción nos permite mostrar o no el componente en el sitio.&#x20;
* **Imagen banner:** Desde esta opción podemos cargar la imagen que se visualizará en el componente.
* **Texto principal:** Esta opción nos permite cargar la primer línea de texto del componente
* **Texto secundario:** Esta opción nos permite cargar la segunda línea de texto del componente
* **Texto del botón:** Esta opción nos permite cargar el texto que se visualizará en el botón para comenzar la búsqueda.

5. Estas configuraciones iniciales se verán reflejadas en el componente que se visualizará en el sitio. Actualmente se visualiza así:

<figure><img src="../../.gitbook/assets/image (46).png" alt=""><figcaption></figcaption></figure>

6.  Más abajo, encontraremos el listado de preguntas. Actualmente se encuentran cargadas las preguntas para **Búsqueda guiada en látex y en esmaltes:**<br>

    <figure><img src="../../.gitbook/assets/3 (3).png" alt=""><figcaption></figcaption></figure>
7. Si quisiéramos agregar una nueva búsqueda guiada para otra sub-categoría, debemos ingresar por la opción **Agregar.**

<figure><img src="../../.gitbook/assets/4 (3).png" alt=""><figcaption></figcaption></figure>

8.  En este caso, ingresaremos por la opción de **Búsqueda guiada en látex,** haciendo click en los 3 puntitos y eligiendo la opción de **Editar.**<br>

    <figure><img src="../../.gitbook/assets/5 (2).png" alt=""><figcaption></figcaption></figure>
9. Al ingresar tendremos las opciones de preguntas para este grupo:

* **Nombre identificador:** Aquí deberemos asignar un nombre al grupo de preguntas que se mostrará en esta sub-categoría que refleje de qué se trata la búsqueda.
* **Nombre de la categoría padre:** Aquí debemos cargar la categoría principal de manera que las sub-categorías puedan heredar el componente. Para este ejemplo: Pinturas
* **Nombre de la sub-categoría:**  Aquí debemos cargar la sub-categoría donde se visualizará este conjunto de preguntas. De no cargar este ítem, se tomara de referencia la categoría padre para mostrar el componente. Para este ejemplo: Látex
* **Ingrese la primera pregunta:** Aquí debemos ingresar la primer pregunta que se cargará en este grupo de preguntas. Desde aquí sólo debemos cargar la primera pregunta. Para este ejemplo: ¿Qué superficie desea pintar?

<figure><img src="../../.gitbook/assets/6 (2).png" alt=""><figcaption></figcaption></figure>

10. Más abajo, encontraremos otra sección que nos permite agregar más preguntas o editar las preguntas ya cargadas. <br>

    <figure><img src="../../.gitbook/assets/7 (2).png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
Si bien esto nos permitirá cargar más preguntas, se debe tener en cuenta que estas opciones son las respuestas a la primera pregunta (desde la cual podremos continuar cargando preguntas y respuestas)
{% endhint %}

11. Al ingresar por alguna de ellas, veremos en primer lugar una de las respuestas a la primer pregunta con los datos del nombre del ítem, la imagen, el titulo que se visualizará en la card de la opción y el texto:<br>

    <figure><img src="../../.gitbook/assets/8 (1).png" alt=""><figcaption></figcaption></figure>

    Esto permitirá que en el componente, se vea la respuesta de esta manera:<br>

    <figure><img src="../../.gitbook/assets/9.png" alt=""><figcaption></figcaption></figure>
12. Más abajo, continuaremos cargando la segunda pregunta y sus opciones:<br>

    <figure><img src="../../.gitbook/assets/10.png" alt=""><figcaption></figcaption></figure>

* Pregunta: Cargaremos la segunda pregunta para esta opción que saldrá como resultadofinal
* Link de la redirección: Este link llevará al resultado deseado (sólo debe completarse si no van a cargarse más sub-preguntas).
*   **Campos para agregar sub-preguntas:** En caso de que esté activo, nos permitirá continuar cargando sub-preguntas y respuestas hasta que necesitemos. <br>

    <figure><img src="../../.gitbook/assets/11.png" alt=""><figcaption></figcaption></figure>

11. Así deberemos ir completando hasta finalizar con todas las sub-preguntas de la primera opción. Una vez finalizado, deberemos realizar el mismo proceso para cada una de las opciones.&#x20;

{% hint style="info" %}
Es recomendable que para evitar cometer errores en la carga de las preguntas y respuestas, tengamos preparado un diagrama de flujo que nos permita visualizar todo el camino para cada pregunta y respuesta y poder ir cargando paso por paso.&#x20;
{% endhint %}
