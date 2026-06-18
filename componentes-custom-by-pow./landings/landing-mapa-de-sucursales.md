# 📌 Landing "Mapa de sucursales"

## Descripción

Este componente permite mostrar un listado con las sucursales de Prestigio filtrando por Provincia, Localidad, Pickup disponible o Sucursales abiertas en feriado.

Al seleccionar una sucursal, el cliente podrá visualizar una foto del mapa de dicha sucursal.&#x20;

Adicionalmente, se mostrará dentro de la información de la sucursal los siguientes datos:&#x20;

* Nombre de la sucursal
* Dirección
* Horarios de lunes a viernes
* Horarios sábado
* Posee o no estacionamiento
* Posee o no pickup in store
* Posee o no retiro en 2 horas
* Link a maps con indicaciones para llegar

<figure><img src="../../.gitbook/assets/image (127).png" alt=""><figcaption></figcaption></figure>

### Pasos para la configuración

#### Puntos de retiro

1.  Para agregar los puntos de retiro que se visualizarán en el mapa, debemos dirigirnos a **Envío > Puntos de recogida > +Agregar punto de recogida.** Para este ejemplo ingresaremos a editar un punto ya creado: **CABALLITO Rivadavia.** <br>

    <figure><img src="../../.gitbook/assets/pre1.png" alt=""><figcaption></figcaption></figure>
2.  Para que el punto se muestre en el mapa de sucursales, es necesario que el mismo NO se encuentre marcado como punto de retiro de terceros.<br>

    <figure><img src="../../.gitbook/assets/pre2.png" alt=""><figcaption></figcaption></figure>
3.  En la sección **Dirección del punto de recogida**, debemos verificar que la **Dirección, Localidad y Provincia** se encuentren correctamente cargadas. Para este caso, deberíamos modificar la localidad de **CIUDAD DE BS AS** a **Ciudad Autónoma de Buenos Aires** para que se muestre correctamente en el mapa (sino se creará una nueva localidad con ese nombre). <br>

    <figure><img src="../../.gitbook/assets/image.png" alt=""><figcaption></figcaption></figure>
4.  En información adicional, tendremos que completar los tags **Pickup** y/o **Pickup2hs** según corresponda para que en el mapa se visualicen los tags dentro de la sucursal.<br>

    <figure><img src="../../.gitbook/assets/pre3.png" alt=""><figcaption></figcaption></figure>
5.  Por último, debemos verificar que los horarios de atención corresponden con los horarios configurados en la sucursal. <br>

    <figure><img src="../../.gitbook/assets/image (3).png" alt=""><figcaption></figcaption></figure>
6. Una vez finalizados los cambios en el punto de retiro, hacemos click en **Guardar cambios** para que apliquen los cambios.&#x20;

<figure><img src="../../.gitbook/assets/pre4.png" alt=""><figcaption></figcaption></figure>

#### Datos extras

1.  Para cargar los datos adicionales de las sucursales, debemos dirigirnos a **/admin/app/store-locator-extras** donde visualizaremos todos los puntos de retiro de Prestigio.<br>

    <figure><img src="../../.gitbook/assets/image (1).png" alt=""><figcaption></figcaption></figure>
2. Al ingresar, debemos hacer click en el botón EDITAR sobre la sucursal que queramos modificar. Continuando con el ejemplo, hacemos click en la sucursal de CABALLITO.&#x20;
3.  Al hacer click, se mostrarán los datos a editar: **Teléfono, Whatsapp, URL de la foto** (debe ser un enlace público), **URL de ¿cómo llegar?** y el switch de **Estacionamiento** (si es está en verde posee, si está en rojo, no posee).<br>

    <figure><img src="../../.gitbook/assets/image (2).png" alt=""><figcaption></figcaption></figure>
4. Una vez completa la información, hacemos click en **Guardar** y ya se mostrará la información en el componente y en el mapa.&#x20;
5. Repetimos este proceso con todas las sucursales hasta completar todo el mapa.&#x20;

