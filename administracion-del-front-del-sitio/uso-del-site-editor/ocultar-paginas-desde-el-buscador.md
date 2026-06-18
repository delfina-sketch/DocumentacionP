# Ocultar páginas desde el buscador

## Descripción

En esta sección se detalla cómo crear páginas desde el administrador de VTEX utilizando el template creado por POW para que las mismas NO puedan encontrarse mediante el buscador. Para este ejemplo se utilizará el template llamado **"prestigio.store@3.x:store.custom#informativa-ciudades"** pero es replicable a cualquier otro template.&#x20;

{% hint style="info" %}
En caso que SI queramos que las landings se puedan encontrar mediante el buscador, seguir el paso a paso de [Administrar estáticas](administrar-estaticas.md)
{% endhint %}

## Pasos para la configuración

1. Acceder al administrador de VTEX.
2.  Ingresar por **Storefront** → **Páginas**.<br>

    <figure><img src="../../.gitbook/assets/prest1 (5).png" alt=""><figcaption></figcaption></figure>
3.  Desde la sección de Páginas, ingresamos por la opción **Crear Nueva**<br>

    <figure><img src="../../.gitbook/assets/prest2 (3).png" alt=""><figcaption></figcaption></figure>
4.  Una vez que ingresamos, nos va a pedir que completemos el **Título** de la nueva landing. Esto autocompletará de forma automática la URL con el mismo nombre. <br>

    <figure><img src="../../.gitbook/assets/prestvideo.gif" alt=""><figcaption></figcaption></figure>
5.  Sin embargo, para poder evitar que las landings puedan encontrarse a través del buscador, debemos anteponer **"/l/"** al comienzo de la URL.<br>

    <figure><img src="../../.gitbook/assets/image (26).png" alt=""><figcaption></figcaption></figure>


6.  Por último, debemos seleccionar el template desde el selector de **"Predeterminado"** y **Guardar.** <br>

    <figure><img src="../../.gitbook/assets/image (27).png" alt=""><figcaption></figcaption></figure>

