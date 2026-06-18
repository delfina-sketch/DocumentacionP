# 📌 Precios sin impuesto por litro o unidad

## Descripción

Este componente calcula el precio del producto sin los impuestos agregados.&#x20;

Adicionalmente, muestra el precio por unidad o litro según corresponda.&#x20;

<figure><img src="../../.gitbook/assets/image - 2025-03-26T160403.536.png" alt=""><figcaption></figcaption></figure>

### Consideraciones

1. En el caso que el producto que se esté visualizando cuente con precio especial, el cálculo que se realice sin impuestos se realizará en base al precio especial. Por ej: Si el valor normal de la pintura es de $131.478 pero con el precio tachado, el valor final es $85.460,70, el cálculo se realizará sobre este último para obtener el precio sin impuestos (Si se tomase el precio sin el descuento, el precio sin impuesto sería más caro que con el descuento e impuestos aplicados, lo que generaría aún más confusión en el usuario final),
2. En el caso de que el producto que se esté visualizando NO cuente con precio especial, el cálculo que se realice sin impuestos se realizará con el precio de base.&#x20;
3.  Para el caso de los precios por unidad o litro, es necesario cargar la cantidad de unidades o litros que corresponda para cada producto. \
    Para el caso de los litros, se creó una especificación en **Pinturas** llamada **Litros**&#x20;

    <figure><img src="../../.gitbook/assets/image (12).png" alt=""><figcaption></figcaption></figure>

y para el caso de las unidades, se creó otra especificación en **Exterior** llamada **Unidad**.&#x20;

<figure><img src="../../.gitbook/assets/image (11).png" alt=""><figcaption></figcaption></figure>

Esta especificación se deberá replicar donde consideren necesario.&#x20;

4. En caso que la especificación de **Litros o Unidades** no contenga ningún valor, tomará 1 como valor por defecto, por lo que únicamente deberán completarlo en los productos que tengan más de un litro o una unidad.&#x20;

<figure><img src="../../.gitbook/assets/image (13).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (93).png" alt=""><figcaption></figcaption></figure>
