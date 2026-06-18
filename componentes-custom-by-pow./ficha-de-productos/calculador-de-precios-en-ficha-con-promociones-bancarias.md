# 📌 Calculador de precios en ficha con promociones bancarias

## Descripción

Este componente permite mostrar, de forma rápida y sencilla, los precios finales de los productos, teniendo en cuenta las promociones bancarias vigentes. En el mismo podremos visualizar:

* Banco que realiza la promoción
* Cuotas disponibles
* Leyenda descriptiva de la promoción
* % de Reintegro
* % de Descuentos

{% hint style="info" %}
El componente únicamente realizará el cálculo del precio final, teniendo en cuenta las cuotas y los porcentajes cargados, siendo estos campos administrables desde el Site Editor por Prestigio
{% endhint %}

{% hint style="warning" %}
Este componente se visualizará únicamente en los productos de Prestigio y no así en los productos de sellers.&#x20;
{% endhint %}

## **Pasos para la configuración**

1. Acceder al administrador de VTEX.
2. Ingresar por **Storefront** → **Site Editor**.
3.  Ingresar a través de la barra de navegación a la ficha de cualquier producto Prestigio.<br>

    <figure><img src="../../.gitbook/assets/1 (1).png" alt=""><figcaption></figcaption></figure>
4.  Con la herramienta del puntero, vamos a seleccionar el bloque de promociones<br>

    <figure><img src="../../.gitbook/assets/q.gif" alt=""><figcaption></figcaption></figure>

    También se puede ingresar abriendo el bloque **Fila** e ingresando por **Promociones bancarias**<br>

    <figure><img src="../../.gitbook/assets/image (85).png" alt=""><figcaption></figcaption></figure>
5. Al ingresar al bloque, visualizaremos estas opciones:\
   ![](<../../.gitbook/assets/image (22).png>)

* ¿Encender / apagar componente?: El slider quedará en azul cuando esté encendido o en gris cuando esté apagado.&#x20;

6.  Si hacemos click y arrastramos en los 6 puntos que se encuentran a la izquierda de cada promoción, podremos reacomodar la posición de cada una de las promociones. <br>

    <figure><img src="../../.gitbook/assets/w.gif" alt=""><figcaption></figcaption></figure>
7. Si hacemos click en **AGREGAR**, podremos cargar una nueva promoción.&#x20;
8.  Al ingresar, nos pedirá los siguientes datos para cada promoción:<br>

    <figure><img src="../../.gitbook/assets/image (23).png" alt=""><figcaption></figcaption></figure>

* Mostrar promoción: Aplica únicamente para la promoción que se está configurando. En caso de estar en azul, la promoción se mostrará y en caso de estar en gris, no lo hará.
* Nombre: Aquí se cargará el nombre de la promoción / banco. Esto no será visible en la ficha.&#x20;
* Logo - SVG: Desde aquí podrán cargar el logo de cada banco en formato SVG.&#x20;
* Cantidad de cuotas: Número de cuotas disponibles en la promoción.
* Texto a mostrar: Leyenda que acompañará al texto de la promoción. Por defecto están todos configurados con la misma leyenda: **"s/int (total c/reintegro incluido)"** pero es modificable.&#x20;
* Reintegro: Porcentaje de reintegro que le realizará el banco. Este porcentaje se sumará al de descuento para realizar el cálculo del precio final.&#x20;
* Descuento: Porcentaje de descuento que le realizará el banco. Este porcentaje se sumará al de reintegro para realizar el cálculo del precio final.&#x20;

9.  Una vez cargados todos los campos, hacemos click en aplicar para que se guarde la promoción y al regresar al modal anterior, deberemos hacer click en **Guardar** para que impacten todos los cambios en producción. <br>

    <figure><img src="../../.gitbook/assets/e.png" alt=""><figcaption></figcaption></figure>
