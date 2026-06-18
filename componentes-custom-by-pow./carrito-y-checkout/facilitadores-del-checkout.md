# 📌 Facilitadores del checkout

## Descripción

Este archivo permite modificar los textos de los facilitadores que se encuentran presentes en el checkout.&#x20;

<figure><img src="../../.gitbook/assets/image (132).png" alt=""><figcaption></figcaption></figure>

### Pasos para la configuración

1.  Ingresar al **administrador de VTEX > Configuración de la tienda > Checkout** y hacer click en la ruedita junto a la tienda **Prestigio.**<br>

    <figure><img src="../../.gitbook/assets/checkout.png" alt=""><figcaption></figcaption></figure>
2. Ingresar a la pestaña de **Código** y seleccionar el archivo llamado **checkout-footer.**

<figure><img src="../../.gitbook/assets/checkout-footer.png" alt=""><figcaption></figcaption></figure>

3. Al ingresar al archivo vamos a encontrar diferentes bloques de texto que pueden modificar pero recomendamos no modificar ninguna clase ni tipo de clase, sólo los títulos, subtítulos del footer y/o links del footer. Tampoco se recomienda sumar ningún bloque nuevo, ya que puede afectar a la visualización del footer. \
   Sólo pueden ajustarse los textos que se encuentran entre la apertura de cada etiqueta.&#x20;

<pre class="language-html"><code class="lang-html"> &#x3C;div class="content-text">
                &#x3C;h2 class="title-facilitadores"><a data-footnote-ref href="#user-content-fn-1">Promos bancarias</a>&#x3C;/h2>
                &#x3C;p class="text-facilitadores">Descubrí todas las promociones bancarias
                    que tenemos para vos &#x3C;/p>
                &#x3C;a href="/promociones" class="link-facilitadores">Ver más info&#x3C;/a>
            &#x3C;/div>
</code></pre>

Ejemplo sólo lo resaltado en azul: \
\<h2 class="title-facilitadores">[<mark style="background-color:blue;">Promos bancarias</mark>](#user-content-fn-1)[^1]\
\</h2>\<p class="text-facilitadores"><mark style="background-color:blue;">Descubrí todas las promociones bancarias que tenemos para vos</mark> \</p>\
\<a href="<mark style="background-color:blue;">/promociones</mark>" class="link-facilitadores"><mark style="background-color:blue;">Ver más info</mark>\</a> \
En este último caso para editar el link se debe editar el contenido de la etiqueta href para el link, y el texto del link.&#x20;

[^1]: 
