# 📌 Encender/apagar componente Whatsapp

## **Descripción**

Este componente redirige al usuario a un chat de Whatsapp con un representante de la marca. El mismo puede encenderse/apagarse desde el site editor.

## **Pasos para la configuración**

1. Acceder al administrador de VTEX.
2. Ingresar por **Storefront** → **Site Editor**.

<figure><img src="../../.gitbook/assets/prest.png" alt=""><figcaption></figcaption></figure>

3.  Al ingresar, debemos localizar el bloque llamado **Componente Menú - Bloques header** e hacer click en el bloque llamado **\[SHOW/NO SHOW] chat whatsapp.**<br>

    <figure><img src="../../.gitbook/assets/presti2.png" alt=""><figcaption></figcaption></figure>
4. Una vez adentro, vamos a visualizar un switch que nos indicará si el componente se encuentra o no visible. En caso que el switch esté en color **AZUL** se encontrará activo

<figure><img src="../../.gitbook/assets/image (44).png" alt=""><figcaption></figcaption></figure>

5.  En caso de querer dejarlo inactivo, debemos tocar el switch hasta que quede de color **GRIS** y **Guardar** los cambios para que impacten en producción (puede demorar en actualizarse unos minutos). <br>

    <figure><img src="../../.gitbook/assets/presti3.png" alt=""><figcaption></figcaption></figure>



### Update Enero 2026 - Fixed position

Se envolvió el bloque de Whatsapp en un componente llamado **Fixed Position**. \
Este componente permite elegir en qué posición de la pantalla van a aparecer este componente.&#x20;\
Estas son todas las posiciones disponibles:

<figure><img src="../../.gitbook/assets/image - 2026-01-12T102022.952.png" alt=""><figcaption></figcaption></figure>

A su vez, el componente posee una opción para cargar márgenes de forma personalizada, con el fin de moverla posición del elemento a partir de la posición elegida. Va un ejemplo del uso en caso real:

<figure><img src="../../.gitbook/assets/demo fixed wrapper.gif" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
El componente cuenta con la posibilidad de cargar márgenes en Desktop y Mobile de forma diferenciada.\
Tener en cuenta que, si el componente se carga en un bloque que tenga un Responsive Layout (ejemplo un header, como el caso del botón de whatsapp), hay que cargar esta configuración tanto en un bloque Desktop como un bloque Mobile.

<img src="../../.gitbook/assets/image - 2026-01-12T102203.222.png" alt="" data-size="original">


{% endhint %}
