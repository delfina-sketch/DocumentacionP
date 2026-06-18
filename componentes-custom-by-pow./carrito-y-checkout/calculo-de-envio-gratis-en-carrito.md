# 📌 Cálculo de envío gratis en carrito

## Descripción

Le permite al usuario visualizar cuánto dinero le falta para obtener el envío gratis.

{% hint style="info" %}
El componente cuenta con una barra que se va completando a medida que se acerca al valor del mínimo de compra. La misma es opcional pero debe comentarla o no el desarrollador, no lo puede administrar el cliente.&#x20;

Se puede modificar el monto mínimo para el envío gratis desde el componente.
{% endhint %}

## **Pasos para la configuración**

1. Acceder al administrador de VTEX.
2. Ingresar por **Configuración de la tienda > Storefront > Checkout**\
   ![](<../../.gitbook/assets/image (84).png>)
3.  Al ingresar, debemos hacer click en la ruedita ubicada al lado del nombre de la tienda: Prestigio<br>

    <figure><img src="../../.gitbook/assets/p1.png" alt=""><figcaption></figcaption></figure>
4.  Una vez allí, nos dirigimos a la pestaña **Código** y hacemos click en el archivo llamado **context-components.json**<br>

    <figure><img src="../../.gitbook/assets/p2.png" alt=""><figcaption></figcaption></figure>


5. Al ingresar al archivo nos encontraremos con este pedazo de código:

```json
{
  "freeShippingContext":{
    "props":{
      "minValueForFreeShipping": 100000
    }
  }
}
```

6. De dicho código, únicamente debemos editar el valor del campo "minValueForFreeShipping". Por ejemplo, si quisiéramos que el monto mínimo sea $200.000, deberá quedar así:

```json
{
  "freeShippingContext":{
    "props":{
      "minValueForFreeShipping": 200000
    }
  }
}
```

7. Una vez modificado, sólo debemos hacer click en Guardar

<figure><img src="../../.gitbook/assets/p3.png" alt=""><figcaption></figcaption></figure>
