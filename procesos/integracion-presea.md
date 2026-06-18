---
layout:
  width: default
  title:
    visible: true
  description:
    visible: false
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
---

# 🧩 Integración Presea

## Descripción

A continuación se detalla el proceso de integración entre Vtex | Link Up | Presea, el cual utilizaremos para actualizar el stock y precio de los diferentes productos así como también informar las órdenes/pedidos realizados en VTEX a Presea e informar la facturación a VTEX.



{% hint style="info" %}

{% endhint %}



### **1. Actualización de Stock y Precios**

Para realizar esta integración se habilitó un FTP en el cual Presea deja 2 archivos (Archivo de Stock y Archivo de Precios) para realizar actualizaciones. Link-Up se encarga de procesar los archivos para luego impactarlos.&#x20;

**Stock:**&#x20;

* Link Up busca los archivos que deja Presea en el FTP correspondiente > el archivo lleva el nombre de “prestigio\_stock.csv”.
* La actualización se hace sobre el total de stock&#x20;
* El rango horario dentro del cual se hacen las actualizaciones es desde las 7am hasta las 11pm.
* La búsqueda de los archivos se realizada cada 3hs.

**Precios:**

* Link Up busca los archivos que deja Presea en el FTP correspondiente > el archivo lleva el nombre de “prestigio\_precios.csv”.
* Esta actualización corre una sola vez al día, a las 7am.

### 2. Actualización de Stock y Precios en Vtex

Una vez procesados los CSV, Link-Up comienza a impactar mediante API a Vtex las actualizaciones indicadas en el CSV para cada SKU.

### 3. Buscar Órdenes en Vtex

Link-Up es el responsable de buscar las nuevas órdenes que generan en VTEX para que luego sean normalizadas para su futuro procesamiento al ser informadas al ERP (Presea). Esta integración está realizada por API, haciendo llamadas a las APIs de Vtex.

* Vtex manda la notificación de la orden (ID solamente).
* Link Up busca la orden por API a Vtex con ese ID.
* Se guarda y se informa por API a Presea.

### 4. Informar Ventas

Link-Up luego de tener procesada una venta en VTEX, crea un archivo con todas las ventas que debe informar.

* El rango horario dentro del cual se hacen las actualizaciones es desde las 5am hasta las 8pm.
* El envío de los archivos se realizada cada 1h.

### 5. Facturación Presea <> Link Up

Presea deja en un archivo información sobre las órdenes que ya han sido facturadas en el ERP:

* Link Up busca los archivos que deja Presea en el FTP correspondiente > el archivo lleva el nombre de “prestigio\_facturados.csv”.
* El rango horario dentro del cual se hacen las actualizaciones es desde las 9am hasta las 8pm.
* La búsqueda de los archivos se realizada cada 2hs.

### 6. Cambio de estado de la orden en Vtex

Con esta información Link Up vía API genera el cambio de estado de cada orden a “Facturado” (no se adjuntan archivos con la factura. Únicamente se genera el cambio de estado de la orden).

