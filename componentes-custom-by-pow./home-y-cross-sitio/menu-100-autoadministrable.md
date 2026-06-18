# 📌 Menú 100% autoadministrable

## Descripción

Este componente permite que el cliente pueda agregar, editar y eliminar categorías y las subcategorías del menú.

{% hint style="info" %}
Las configuraciones que no se vean en el administrador de VTEX pueden darse por dos motivos:

1. Que falten los estilos por CSS para que eso se pueda ver (en este caso tienen que pedir que lo maqueten)
2. Que no aplique al menú esa opción.
{% endhint %}

## **Pasos para la configuración**

1. Acceder al administrador de VTEX.
2. Ingresar por **Storefront** → **Site Editor**.
3.  Una vez allí, debemos hacer click en **Componente Menú - Bloques Header.**<br>

    <figure><img src="../../.gitbook/assets/1 (6).png" alt=""><figcaption></figcaption></figure>
4. Al ingresar, hay dos opciones que se encuentran habilitadas para que al editar, tanto el menú como el sub-menú permanezcan abiertos y no actúe como en producción:\
   ![](<../../.gitbook/assets/2 (6).png>)
5. Debajo podemos empezar a editar entre las distintas opciones:

*   &#x20;**Color del título de la categoría:** Nos permite modificar el color de todos los títulos del menú. Aplica para todos un mismo color. Se puede elegir entre RGB y código hexadecimal. \
    **Esta opción NO está disponible para el menú de Prestigio.** <br>

    <figure><img src="../../.gitbook/assets/3 (4).png" alt=""><figcaption></figcaption></figure>
* **Fondo de la categoría:** Nos permite modificar el color del fondo de todos los títulos del menú. Aplica para todos un mismo color.&#x20;
* **Fondo de la sub/categoría:** Nos permite modificar el color del fondo de todos los títulos del menú. Aplica para todos un mismo color. **Esta opción NO está disponible para el menú de Prestigio.**&#x20;
* **Desea cambiar el color del Hover?:** Esta opción habilita las opciones de fondo y color del texto al hacer Hover. \
  La misma, toma la configuración de los siguientes campos:
  * **Color del texto hover:** Nos permite modificar el color de todos los títulos del menú que se muestran al realizar hover.  Aplica para todos un mismo color.&#x20;
  * **Fondo del bloque hover:** Nos permite modificar el color del fondo de todos los títulos del menú que se muestran al realizar hover. Aplica para todos un mismo color.&#x20;
* **Tamaño de la fuente de las categorías:** Nos permite modificar el tamaño de la fuente de cada opción. Aplica para todos un mismo tamaño. Los tamaños varían del xx-small al xxx-large.
*   **Grosor de la fuente de las categorías:** Permite modificar el grosor de los títulos del menú. Aplica para todos los textos un mismo grosor.<br>

    <figure><img src="../../.gitbook/assets/4.gif" alt=""><figcaption></figcaption></figure>

6.  Luego, comenzamos con la sección para administrar las **“Categoría del Primer nivel.”** en la cual van a poder agregar editar y eliminar categorías principales. Permite además agregar una imagen identificatoria de cada opción del menú.\
    \
    **Agregar:** Permite agregar una nueva categoría en el menú\
    ![](<../../.gitbook/assets/image (54).png>)\
    Para **editar** o **eliminar** una categoría, se debe hacer click en los 3 puntitos ubicados a la derecha de dicha categoría y optar por una de las dos opciones. \
    Por ej para el caso de Prestigio: Si queremos eliminar la categoría **Pinturerías y accesorios,** hacemos click en los 3 puntitos del ícono y elegimos la opción **Eliminar**.<br>

    <figure><img src="../../.gitbook/assets/5 (3).png" alt=""><figcaption></figcaption></figure>
7.  Para modificar la posición de una categoría, se debe hacer click en los 6 puntitos que se encuentran a la izquierda de cada una y arrastrarla a la posición deseada <br>

    <figure><img src="../../.gitbook/assets/6.gif" alt=""><figcaption></figcaption></figure>
8.  Al hacer click en alguna de las categorías podemos editar:<br>

    <figure><img src="../../.gitbook/assets/7 (3).png" alt=""><figcaption></figcaption></figure>

* Nombre categoría principal
*   Link de esta categoría<br>

    <figure><img src="../../.gitbook/assets/8 (2).png" alt=""><figcaption></figcaption></figure>
* Una sección que permite configurar que ese link abra en una pestaña externa del navegador.
*   También un campo que permite agregar el link en caso que haya una opción de VER TODOS.<br>

    <figure><img src="../../.gitbook/assets/9 (1).png" alt=""><figcaption></figcaption></figure>
*   Una opción que permite subir una imagen para que la misma se muestre como ícono de la categoría. Desde los 3 puntitos podemos reemplazar o eliminar la imagen cargada. <br>

    <figure><img src="../../.gitbook/assets/10 (1).png" alt=""><figcaption></figcaption></figure>
* En caso de querer modificar el color de esta categoría (y que no aplique al resto) se podrá realizar desde estas opciones:
  * **Color del título de la categoría:** Modifica el color del título de la categoría. (Aplica solo a este elemento)
*   Para dejar la categoría sin fondo es requerido tildar la opción:<br>

    <figure><img src="../../.gitbook/assets/13.png" alt=""><figcaption></figcaption></figure>
* &#x20;**Fondo de la categoría:** Modifica el color de fondo de la categoría (Aplica solo a este elemento)
* Para aplicar cambios al posicionar el mouse sobre el menú, es requerido tildar la opción:

<figure><img src="../../.gitbook/assets/12.png" alt=""><figcaption></figcaption></figure>

* **Color del fondo al hacer hover:** Modifica el color del fondo al posicionar el mouse en la categoría (Aplica solo a este elemento)
* **Color del texto hover:** Modifica el color del texto al posicionar el mouse en la categoría  (Aplica solo a este elemento)

<figure><img src="../../.gitbook/assets/11.gif" alt=""><figcaption></figcaption></figure>

*   Las subcategorías se encuentran dentro de la categoría, al final del bloque:<br>

    <figure><img src="../../.gitbook/assets/18.png" alt=""><figcaption></figcaption></figure>
*   Al ingresar por una Sub-Categoría, se podrá editar el nombre, agregar una imagen y el link. En caso de no hacer esto último, **no redirigirá a ninguna categoría**.<br>

    <figure><img src="../../.gitbook/assets/14.png" alt=""><figcaption></figcaption></figure>
*   Para algunas categorías como **Pinturas y accesorios**, también podremos encontrar Categorías de la sub-categoría:<br>

    <figure><img src="../../.gitbook/assets/15.png" alt=""><figcaption></figcaption></figure>
* Al ingresar por alguna de ellas, encontraremos estas opciones:

<figure><img src="../../.gitbook/assets/16 (1).png" alt=""><figcaption></figcaption></figure>

* **ID del grupo:** Este campo debe ser usado solo cuando se quieran crear grupos de sub-categorias, Ej: Por tipo, Por textura, etc. Debe completarse con el nombre del sub-grupo.
* **Nombre de la categoría dentro de la Sub-categoría:** Se debe completar con el nombre de la categoría dentro de la sub-categoría. En este caso: Látex
* **Link de esta categoría:** Se debe completar con el link al cual deberá redirigir esta cetgoría dentro de la sub-categoría. En este caso: /pinturas-y-accesorios
* **Suba el ícono a mostrar:** En caso de querer sumar un ícono, se debe arrastrar la imagen hasta allí o hacer click para seleccionarla del dispositivo.
  * **Medidas íconos:** 21x21px (formato SVG)
* **¿Desea destacar esta categoría?:** Esto habilita las siguientes opciones:
  * **Fondo del destaque:** Modifica el color del fondo de esta categoría dentro de las sub-categorías
  *   **Color del destaque:** Modifica el color del texto de esta categoría dentro de las sub-categoría**s**<br>

      <figure><img src="../../.gitbook/assets/17.gif" alt=""><figcaption></figcaption></figure>

9. Al finalizar las configuraciones, es importante hacer click en **Aplicar (en categorías y subcategorías)** y **Guardar (en el Componente Menú - Bloques Header)**, de manera que los cambios queden guardados.&#x20;



