# 📌 Banner en sábana de producto

El **Banner en sábana de producto** es un componente desarrollado para enriquecer la experiencia de navegación en la grilla de productos de las categorías. Permite insertar banners publicitarios o comunicacionales dentro de la sábana, intercalados entre los productos, para destacar promociones, campañas o mensajes de marca.

Este componente brinda flexibilidad a nivel visual y de configuración, asegurando que los banners se adapten tanto a **desktop** como a **mobile**, con control sobre su tamaño, posición y frecuencia de repetición.

<figure><img src="../../.gitbook/assets/image (105).png" alt=""><figcaption></figcaption></figure>

#### Funcionalidades configurables <a href="#funcionalidades-configurables" id="funcionalidades-configurables"></a>

1. **Posición del banner**
   * Se puede elegir en qué parte de la sábana de productos aparecerá el banner
   * Ejemplo: Posición 3 (aparecerá el banner en la 3ra card), Posición 5 (aparecerá el banner en la 5ta card)
2. **Repetición del banner**
   * Opción de habilitar o deshabilitar la repetición.
   * Si está habilitada, el banner se repetirá con el intervalo definido en el punto anterior. Es decir, si la posición elegida fue "Posición 3" entonces **se imprimirá el mismo** banner cada 2 cards.
   * Ejemplo: Aparecerá el primer banner en la card nº 3 y luego en la card nº 6, nº 9, nº 12, etc.
3. **Cantidad de cards que ocupa el banner**
   * **Desktop:** se puede configurar para que el banner ocupe el espacio de **1, 2, 3 o 4 cards**.
   * **Mobile:** se puede configurar para que el banner ocupe el espacio de **1 o 2 cards**.
4. **Secuencia de banners por URL o template**
   * Es posible armar una **secuencia de banners específica para una URL en particular**, logrando así un layout diferenciado para cada landing de producto o campaña.
   * Alternativamente, se puede aplicar la configuración al **template general**, de modo que todas las landings que hereden ese template muestren el mismo diseño armado.
   * Esto se gestiona a través de la funcionalidad de **Versiones de VTEX Site Editor**, que permite guardar y aplicar diferentes configuraciones de banners.

#### Paso a paso para su configuración desde Site editor <a href="#paso-a-paso-para-su-configuracion-desde-site-editor" id="paso-a-paso-para-su-configuracion-desde-site-editor"></a>

1. Acceder al administrador de VTEX.
2. Ingresar a **Storefront** → **Site Editor**.
3. Dirigirse a una sábana de productos. Por ejemplo, colocando "/pinturas" en el buscador del site editor
4.  Seleccionar el bloque llamado **"Gallery Banners"**<br>

    <figure><img src="../../.gitbook/assets/1 (27).png" alt=""><figcaption></figcaption></figure>
5.  Al ingresar se verán todos los banners configurados. En caso de querer crear uno nuevo, hacer click en **"Agregar"**<br>

    <figure><img src="../../.gitbook/assets/2 (23).png" alt=""><figcaption></figcaption></figure>
6.  Para crear uno nuevo se deben completar los siguientes campos:<br>

    <figure><img src="../../.gitbook/assets/image (106).png" alt=""><figcaption></figcaption></figure>

    <figure><img src="../../.gitbook/assets/image (107).png" alt=""><figcaption></figcaption></figure>

* **Banner a mostrar:** Imagen para cargar en Desktop
* **Banner a mostrar en mobile:** Imagen para cargar en Mobile
* **URL de redirección:** URL en caso de requerir redirección
* **Texto alternativo del banner:** Alt text de la imagen. No se visualiza en el front.
* **Posición del banner:** Define en que nº de card se imprimirá por primera vez el banner dentro de la sábana en Desktop, y por lo tanto, si la funcionalidad de repetición está activa, cada cuánto se volverá a imprimir el banner a lo largo de la sábana.
* **Posición del banner en mobile:** Idem campo anterior para modalidad Mobile

{% hint style="warning" %}
**Importante:** Específicamente en **Mobile**, las posiciones en las que se puede elegir un banner que ocupe **2 cards son posiciones impares** (Ej, 1, 3, 5, etc). Al tener como máximo 2 cards por linea en mobile, si elijo comenzar un banner de 2 cards en la posición 2 no se mostrará ya que se requiere pasar a la siguiente línea para cumplir esa configuración, y no es posible.
{% endhint %}

* **Tamaño que ocupa el banner:** Cantidad de cards que ocupará el banner en Desktop
* **Tamaño que ocupa el banner en mobile:** Cantidad de cards que ocupará el banner en Mobile

{% hint style="success" %}
En **Desktop** los banner pueden ocupar el lugar de 1, 2, 3 y hasta 4 cards de productos en sábana, mientras que en **Mobile** solo pueden ocupar el lugar de 1 o 2 cards de productos.
{% endhint %}

* **Repetir el banner:** Si se enciende, el banner configurado se repite a lo largo de la sábana respetando la posición elegida en el campo "Posición del banner". Si se encuentra apagado, solo aparecerá una sola vez y no se volverá a imprimir en la sábana
  * Ejemplo: Si la posición elegida fue "Posición 5" entonces **se imprimirá el mismo** banner cada 4 cards.
  * Es decir, aparecerá el primer banner en la card nº 5 y luego en la card nº 10, nº 15, nº 20, etc.<br>
* No olvidar seleccionar "**Guardar**" para aplicar cambios

#### Configuración de banner por URL <a href="#configuracion-de-banner-por-url" id="configuracion-de-banner-por-url"></a>

Para armar una **secuencia de banners específica para una URL en particular** (teniendo así un layout diferenciado para cada landing de producto o campaña) se deben seguir los siguientes pasos:

1.  Ingresar en la URL correspondiente, ejemplo "/new-in" > Seleccionar **"Versiones"**<br>

    <figure><img src="../../.gitbook/assets/3 (18).png" alt=""><figcaption></figcaption></figure>
2.  Seleccionar **"Nueva versión"**<br>

    <figure><img src="../../.gitbook/assets/4 (15).png" alt=""><figcaption></figcaption></figure>
3.  Completar la configuración correspondiente:<br>

    <figure><img src="../../.gitbook/assets/image (108).png" alt=""><figcaption></figcaption></figure>

* **Banners:** Agregar banners, posiciones, repetición etc, según se explicó en el paso 5 y 6 del punto anterior.
* **Visibilidad:** Definir Visibilidad de la versión creada
  * Activar ahora: queda activa a partir de que se selecciona "Guardar"
  * Programar una fecha de inicio: Se debe seleccionar día y horario a partir del cual comienza a regir la nueva versión
  * Programar una fecha de fin: Se debe seleccionar día y horario en el que dejará de mostrarse la versión creada
*   **Aplica a:**

    * <mark style="background-color:blue;">Esta URL: solamente se visualizarla el layout de banner creado en la URL sobre la que se armó la configuración</mark>
    * Este template: se aplicará el layout de banner creado en todas las landings que pertenezcan a ese template.



4. No olvidar seleccionar "Guardar" para aplicar cambios.

#### Tamaños de banner a utilizar <a href="#tamanos-de-banner-a-utilizar" id="tamanos-de-banner-a-utilizar"></a>

**Desktop**

* Banner que ocupa 1 card: 480px x 894px
* Banner que ocupa 2 cards: 1012px x 894px
* Banner que ocupa 3 cards: 1544px x 894px
* Banner que ocupa 4 cards: 2076px x 894px

#### Mobile <a href="#mobile" id="mobile"></a>

* Banner que ocupa 1 card: 350px x 686px
* Banner que ocupa 2 cards: 722px x 686px
