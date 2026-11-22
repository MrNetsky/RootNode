---
id: ajustando-arch
title: "Ajustes en Arch Linux (WSL2): Less y UTF-8"
sidebar_label: Less y UTF-8
sidebar_position: 7
description: Instalación del paginador Less y configuración regional UTF-8 en Arch Linux bajo WSL2.
tags:
  - linux
  - wsl
  - arch-linux
keywords: [pacman, arch, linux, git]
---

# Ajustes en Arch Linux (WSL2): paginador y configuración regional

Durante el uso de mi entorno de trabajo en Arch Linux bajo WSL2 me encontré con dos inconvenientes que, aunque no eran particularmente complejos, afectaban el funcionamiento habitual de la terminal.

El primero estaba relacionado con la ausencia de un paginador que Git utiliza para mostrar resultados extensos. El segundo tenía que ver con la representación de caracteres especiales, como las vocales acentuadas.

## 1. Instalación de Less

### El problema

Al ejecutar comandos como:

```bash title="Bash"
git log --oneline
```

Git mostraba el siguiente error:

```text
error: cannot run less: No such file or directory
fatal: unable to execute pager 'less'
```

El problema era que Arch Linux no tenía instalado `less`, el paginador que Git intenta utilizar por defecto para mostrar determinadas salidas.

### ¿Qué es Less?

Less es un paginador de terminal que permite visualizar contenido extenso de manera interactiva, avanzando y retrocediendo por las páginas sin imprimir toda la salida de una sola vez.

Git lo utiliza habitualmente para mostrar resultados extensos, como historiales de commits, diferencias entre archivos y otros informes.

Entre sus funciones más útiles encontramos:

- `Espacio`: avanzar una página.
- `b`: retroceder una página.
- `Enter`: avanzar una línea.
- `/texto`: buscar una palabra o expresión.
- `q`: salir del paginador.

### Solución

La solución fue bastante sencilla: instalar Less mediante Pacman.

```bash title="Bash"
sudo pacman -S less
```

Una vez finalizada la instalación, Git pudo utilizar el paginador normalmente, sin necesidad de agregar `--no-pager` a cada consulta.

## 2. Configuración de UTF-8 y caracteres especiales

### El problema

Al consultar el historial de Git, algunos caracteres especiales aparecían representados mediante secuencias como:

```text
Reorganizaci<C3><B3>n
```

En lugar de mostrarse correctamente:

```text
Reorganización
```

Esto no era un problema exclusivo de Git, sino que estaba relacionado con la configuración regional (*locale*) del sistema.

### ¿Qué es un locale?

La configuración regional determina diferentes aspectos del comportamiento del sistema, como el idioma, los formatos de fecha y números, y la codificación de caracteres utilizada por los programas.

En nuestro caso, nos interesa particularmente UTF-8, una codificación capaz de representar una gran variedad de caracteres, incluyendo acentos, símbolos y caracteres de diferentes idiomas.

Al revisar la configuración encontré que el entorno intentaba utilizar `en_US.UTF-8`, pero ese locale no estaba generado. Además, en `/etc/locale.conf` tenía configurado:

```bash title="Bash"
LANG=C.UTF-8
```

Al ejecutar:

```bash title="Bash"
locale charmap
```

El sistema devolvía:

```text
ANSI_X3.4-1968
```

Esto indicaba que la sesión estaba utilizando una codificación ASCII básica en lugar de UTF-8.

### Configurar y generar el locale

Para solucionar el problema vamos a realizar tres modificaciones.

**1. Habilitar el locale**

Primero abrimos el archivo `/etc/locale.gen`:

```bash title="Bash"
sudo nvim /etc/locale.gen
```

Dentro buscamos la siguiente línea:

```text
#en_US.UTF-8 UTF-8
```

Y quitamos el comentario inicial, de manera que quede:

```text
en_US.UTF-8 UTF-8
```

Este archivo contiene los locales que queremos generar en nuestro sistema. Al quitar el comentario estamos habilitando el que vamos a utilizar.

**2. Modificar la configuración regional**

Ahora abrimos `/etc/locale.conf`:

```bash title="Bash"
sudo nvim /etc/locale.conf
```

Y establecemos el siguiente contenido:

```bash
LANG=en_US.UTF-8
```

De esta manera indicamos que el idioma y la configuración regional predeterminada del sistema serán los correspondientes a `en_US.UTF-8`.

**3. Generar el locale**

Una vez realizadas las modificaciones, ejecutamos:

```bash title="Bash"
sudo locale-gen
```

Este comando genera los locales que habilitamos anteriormente en `/etc/locale.gen`.

En mi caso, el proceso finalizó correctamente con:

```text
en_US.UTF-8... done
Generation complete.
```

## 3. Resultado y aprendizaje

Ambas intervenciones permitieron corregir aspectos básicos del entorno de trabajo:

- **Less:** proporciona una herramienta para navegar por salidas extensas de la terminal y permite que Git utilice su paginador predeterminado.
- **UTF-8:** permite representar correctamente caracteres especiales, acentos y símbolos utilizados en los archivos y mensajes del proyecto.

Una distinción importante: el *locale* define cómo el sistema interpreta y representa los caracteres, mientras que Less controla cómo se visualiza el contenido extenso. Son componentes independientes, pero ambos contribuyen a una experiencia de terminal más completa.

Son ajustes pequeños, pero que vale la pena realizar cuando estamos preparando un entorno de trabajo desde cero. Pese a que son grandes oportunidades de aprendizaje, mentiría si dijera que no me emociona pensar cuántas situaciones de estas me quedan de cara al futuro, ya que me llevó un tiempo que quería dedicar a otra tarea. No obstante intento mirar el baso medio vacío y estoy contento con lo conseguido. *!A seguir aprendiendo!*