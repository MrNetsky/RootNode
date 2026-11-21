---
slug: crear-usb-booteable-ventoy
title: Crear un USB booteable multiboot con Ventoy
sidebar_label: Ventoy (USB Booteable)
description: Guía para instalar Ventoy en una unidad USB desde Linux o Windows y utilizarla para iniciar diferentes imágenes ISO.
tags:
  - linux
  - windows
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import useBaseUrl from '@docusaurus/useBaseUrl';

## ¿Qué es Ventoy?

Existen una gran variedad de aplicaciones que pueden llevar a cabo este trabajo. Yo, sin embargo, elegí **Ventoy**. ¿Por qué? Porque está disponible tanto en Windows como en Linux y, además, permite almacenar más de una imagen ISO en un mismo pendrive.

A diferencia de otras herramientas, Ventoy no necesita grabar una imagen ISO cada vez que queremos utilizar una distribución diferente. Una vez instalado en nuestra unidad USB, simplemente tendremos que copiar las imágenes que queramos utilizar y seleccionarlas desde su menú de arranque.

Para poder usar esta herramienta, primero tenemos que descargarla desde su [página oficial](https://www.ventoy.net/en/download.html).

## 1. Descargar e instalar Ventoy

La instalación es bastante sencilla y el procedimiento varía dependiendo del sistema operativo que utilicemos.

<Tabs>
  <TabItem
    value="linux"
    label={
      <div style={{ display: 'flex', alignItems: 'center', gap: '8px' }}>
        <img src={useBaseUrl('/img/linux-brands-solid-full.svg')} width="20" height="20" />
        <span>Linux</span>
      </div>
    }
  >
    Descargaremos el archivo cuya extensión sea `.tar.gz`. Una vez descargado, abrimos una terminal y nos desplazamos hasta la ubicación del archivo.

    Primero descomprimimos el paquete:

    ```bash title="Bash"
    tar -xzf ventoy-x.x.xx-linux.tar.gz
    ```

    Reemplazá `x.x.xx` por la versión que hayas descargado.

    Una vez descomprimido, ingresamos en el directorio generado:

    ```bash title="Bash"
    cd ventoy-x.x.xx
    ```

    Para ejecutar la interfaz gráfica utilizamos:

    ```bash title="Bash"
    sudo ./VentoyGUI.x86_64
    ```

    Nos solicitará la contraseña de administrador para poder realizar las operaciones necesarias sobre la unidad USB.

    Si utilizás una arquitectura diferente de x86_64, tendrás que ejecutar el archivo correspondiente a tu equipo.

  </TabItem>

  <TabItem
    value="windows"
    label={
      <div style={{ display: 'flex', alignItems: 'center', gap: '8px' }}>
        <img src={useBaseUrl('/img/windows-brands-solid-full.svg')} width="20" height="20" />
        <span>Windows</span>
      </div>
    }
    default
  >
    Descargaremos el archivo cuya extensión sea `.zip`. También podemos identificarlo porque incluye la palabra `windows` en el nombre.

    Una vez descargado, extraemos el contenido del archivo comprimido y ejecutamos `Ventoy2Disk.exe`. Windows puede solicitar permisos de administrador para continuar.

  </TabItem>
</Tabs>

## 2. Preparar la unidad USB

Ya teniendo disponible nuestra herramienta, solamente queda instalar Ventoy en la unidad USB.

Primero conectamos el pendrive y seleccionamos el dispositivo correspondiente dentro de la aplicación. Generalmente aparecerá seleccionado por defecto, pero si no es así, tendremos que buscarlo en la lista.

**¡Atención!** Este procedimiento elimina los datos de la unidad USB seleccionada. Antes de continuar, asegurate de elegir el dispositivo correcto y de realizar una copia de seguridad de cualquier archivo que quieras conservar.

Una vez seleccionado el dispositivo, presionamos **Install** y esperamos a que finalice el proceso. Es posible que aparezcan advertencias solicitando confirmación, ya que se modificarán las particiones de la unidad.

Cuando termine, tendremos nuestro USB preparado para utilizar Ventoy.

## 3. Copiar las imágenes ISO

Ya teniendo listo nuestro USB booteable, solamente debemos copiar las imágenes ISO desde su ubicación actual a la unidad USB.

No es necesario utilizar nuevamente Ventoy para incorporar cada imagen. Simplemente copiamos los archivos y, cuando terminemos, podremos utilizar el pendrive para iniciar cualquiera de los sistemas operativos que hayamos agregado.

Una de las ventajas de Ventoy es que podemos organizar las imágenes en diferentes carpetas. La herramienta las buscará y las mostrará en su menú de arranque.

¡Y eso es todo! Ahora solo queda conectar nuestro USB al equipo donde queremos instalar el sistema operativo, iniciar desde él y seleccionar la imagen ISO correspondiente.

Si querés conocer más sobre sus funcionalidades y opciones, podés consultar la [documentación oficial de Ventoy](https://www.ventoy.net/en/doc_start.html).