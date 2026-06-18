# 📌 Categorías en carrito vacío

## Descripción

Este componente nos permite mostrar distintas categorías en el carrito desplegable en caso que el cliente no haya agregado productos al carrito. Estas categorías son configurables desde el site editor.&#x20;

### Pasos para la configuración

1. Acceder al administrador de VTEX.
2.  Antes de comenzar a editar el archivo, es importante que carguemos todas las imágenes desde **Storefront > Multimedia** y copiemos las URLs de las imágenes:<br>

    <figure><img src="../../.gitbook/assets/pres3.png" alt=""><figcaption></figcaption></figure>
3.  Luego, ingresamos por **Configuración de la Tienda > Storefront > Checkout > Código**<br>

    <figure><img src="../../.gitbook/assets/pres1.png" alt=""><figcaption></figcaption></figure>
4.  Al ingresar a esa pestaña, debemos buscar el archivo **context-components.json** y hacerle click para poder editarlo<br>

    <figure><img src="../../.gitbook/assets/pres2.png" alt=""><figcaption></figcaption></figure>


5. Al abrir el archivo, nos encontraremos con este archivo:

```json
{
    "freeShippingContext":{
      "props":{
        "minValueForFreeShipping": 180000
      }
    },
    "powSliderCategoryOptions": {
        "title":"categorias en minicart desde checkout",
        "props": {
            "blockClass": "category-options-minicart",
            "display":true,
            "isScrollDesktop":false,
            "itemsPerPage":{
              "desktop": 1,
              "tablet": 1,
              "phone": 1
            },
            "showNavigationArrows":"always",
            "showPaginationDots":"never",
            "usePagination":true,
            "usePaginationMobile":true,
            "usePaginationDesktop":true,
            "items": [
                {
                  "visible": true,
                  "name": "Paletas",
                  "link": "/pinturas",
                  "text": "Paletas desde checkout",
                  "showText": true,
                  "image": "/arquivos/imagen_prueba.png"
                },
                {
                  "visible": true,
                  "name": "Paletas",
                  "link": "/pinturas",
                  "text": "Paletas desde checkout",
                  "showText": true,
                  "image": "/arquivos/imagen_prueba.png"
                },
                {
                  "visible": true,
                  "name": "Paletas",
                  "link": "/pinturas",
                  "text": "Paletas desde checkout",
                  "showText": true,
                  "image": "/arquivos/imagen_prueba.png"
                },
                {
                  "visible": true,
                  "name": "Paletas",
                  "link": "/pinturas",
                  "text": "Paletas desde checkout",
                  "showText": true,
                  "image": "/arquivos/imagen_prueba.png"
                }
            ]
        }
      }
  }
```

5. Para este desarrollo, modificaremos algunos de los campos desde **powSliderCategoryOptions**:
   1. "**title**": Será el título del carrusel de categorías que se visualiza en el carrito vacío. Debe ir entre comillas.&#x20;
   2. "**display**": Desde este campo podremos elegir mostrar (true) o no (false) el carrusel. El valor no debe ir entre comillas.
   3. "**items**": Contiene las opciones de cada una de las categorías y se divide en:
      1. "**visible**": Podrá ser <mark style="color:blue;">true</mark> o <mark style="color:red;">false</mark>, dependiendo si queremos que el item se visualice o no respectivamente. _El valor debe estar sin comillas_.&#x20;
      2. "**name**": Es la identificación del ítem/categoría pero no se visualizará en el carrusel. Debe ir entre comillas. Por ej: **"Paletas"**
      3. "**link**": Es el link al que redirigirá la imagen al hacerle click. Debe ir entre comillas. Al ser un link interno, se completará evitando [https://www.prestigio.com.ar/](https://www.prestigio.com.ar/). Por ej: **"/paletas"**&#x20;
      4. "**text**": Es el texto que se visualizará por debajo del banner con el nombre. Debe completarse entre comillas. Por ej: **"Las mejores paletas"**
      5. "**showText**": Podrá ser <mark style="color:blue;">true</mark> o <mark style="color:red;">false</mark>, dependiendo si queremos que el texto que completamos en el paso anterior se visualice o no respectivamente. _El valor debe estar sin comillas_.&#x20;
      6. "**image**": Se deberá completar con la URL donde se encuentra alojada la imagen (La/s url que copiamos en el paso 2).&#x20;
6.  Una vez editado el archivo, debemos hacer click en **Guardar** para que los cambios impacten en producción

    <figure><img src="../../.gitbook/assets/pres4.png" alt=""><figcaption></figcaption></figure>





