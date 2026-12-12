---
id: presentacion-custonvim
title: "Nuevo proyecto: Custonvim"
sidebar_label: "Presentación"
sidebar_position: 1
description: Presentación del proyecto.
tags:
  - windows
  - linux
  - arch
  - neovim
keywords: [neovim, arch, linux]
---

La idea de este proyecto es porque me encuentro poseido por Arch y su filosofía de acomodar todo a como uno quiere. Razón por la cual he decidido crear mi propia "distribución" de NeoVim. Mi idea es que sea funcional, minimalista pero mi objetivo principal es que quien quiera hacer uso, pueda configurarlo de manera sencilla a como le quede cómodo. Que la gente se anime a dar el salto de entornos como Visual Studio Code a la terminal con NeoVim de manera rápida y práctica. 

*Al menos esa es la idea... ¿Lo lograremos? No lo sé, pero al menos lo intentaremos.*

Para llevar adelante esta tarea, obviamente estoy en Arch, pero ejecutado desde WSL2. Lo primero es consultar qué versión tengo instalada y es la v0.12.6. También cree un repositorio en GitHub para que esta herramienta quede disponible a todo el mundo, puedes consultarlo [acá](https://github.com/MrNetsky/Custonvim)

Entonces ahora comienza el trabajo. Cloné mi repo en una carpeta donde tengo todos mis proyectos. Hice un backup de la configuración actual, por si rompo algo y hay que comenzar de nuevo

```bash title="Bash"
mv ~/.config/nvim ~/.config/nvim-backup
```

Hice un link simbólico entre el proyecto clonado en mi carpeta personal y la carpeta de configuraciones de NeoVim:

```bash title="Bash"
ln -s ~/Proyectos/Custonvim ~/.config/nvim
ls -l ~/.config/ # Comprobación.
```

Luego comencé con la estructura de directorios del proyecto:

```bash title="Bash"
mkdir -p ~/.config/nvim/lua/core
mkdir -p ~/.config/nvim/lua/plugins
```

# Custonvim

## 1. ¿Por qué este proyecto?

Creo que estoy un poco poseído por Arch Linux y su filosofía de adaptar el sistema a las necesidades y preferencias de cada usuario. Por esa razón, decidí trasladar esa misma idea a Neovim y comenzar a construir mi propia configuración desde cero.

Mi objetivo es crear un entorno funcional, minimalista y modular, pero, sobre todo, personalizable. Quiero que cualquier persona que decida utilizarlo pueda adaptarlo fácilmente a sus preferencias, activando o desactivando funcionalidades según sus necesidades, sin tener que modificar múltiples archivos ni comprender toda la configuración interna.

También me gustaría que Custonvim sirva como una puerta de entrada para quienes utilizan editores como Visual Studio Code y tienen curiosidad por dar el salto a la terminal con Neovim. La intención es ofrecer una experiencia de configuración sencilla, práctica y accesible, sin obligar al usuario a incorporar herramientas o complementos que no necesita.

*Al menos esa es la idea... ¿Lo lograremos? No lo sé, pero al menos lo intentaremos.*

## 2. Objetivos y alcance

Antes de comenzar con el desarrollo, definí algunas ideas que van a orientar las decisiones técnicas del proyecto:

- **Modularidad:** separar las funcionalidades para que puedan administrarse independientemente.
- **Personalización:** permitir que cada usuario adapte el editor a sus preferencias.
- **Simplicidad:** evitar incorporar plugins y herramientas innecesarias.
- **Flexibilidad:** permitir activar o desactivar funcionalidades sin tener que modificar múltiples archivos.
- **Accesibilidad:** facilitar la instalación y configuración para personas que vienen de otros editores.
- **Mantenimiento:** mantener una estructura organizada, documentada y sencilla de ampliar.

## 3. Entorno de desarrollo

Para llevar adelante este proyecto estoy utilizando Arch Linux ejecutado mediante WSL2 en Windows 11. Antes de comenzar, comprobé la versión de Neovim instalada:

```bash title="Bash"
nvim --version
```

La salida indicó:

```text
NVIM v0.12.6
Build type: RelWithDebInfo
LuaJIT 2.1.179519671
```

## 4. Repositorio y control de versiones

Decidí alojar el proyecto en GitHub para que esté disponible públicamente, pueda seguir su evolución y cualquier persona interesada tenga la posibilidad de utilizarlo, estudiarlo o contribuir.

El repositorio creado es:

**[MrNetsky/Custonvim](https://github.com/MrNetsky/Custonvim)**

## 5. Preparación del directorio de configuración de Neovim

Neovim busca su configuración personal en:

```text
~/.config/nvim/
```

Antes de comenzar, comprobé que tenía instalada la versión de Neovim, pero no existía un directorio de configuración personalizado. Para trabajar directamente sobre el repositorio de GitHub y evitar mantener dos copias de la configuración, decidí utilizar un enlace simbólico.

Primero preparé un respaldo del directorio de configuración existente:

```bash
mv ~/.config/nvim ~/.config/nvim-backup
```

El comando `mv` permite mover o renombrar archivos y directorios. En este caso, utilicé la ruta `nvim-backup` para conservar el contenido original como medida de seguridad.

A continuación, cloné el repositorio de GitHub dentro de mi directorio de proyectos:

```bash
cd ~/Proyectos
git clone https://github.com/MrNetsky/Custonvim.git
```

Esto creó el directorio:

```text
~/Proyectos/Custonvim/
```

Dentro de él se encuentran los archivos iniciales del repositorio y el directorio oculto `.git`, que contiene la información necesaria para administrar el historial y la conexión con GitHub.

### Enlace simbólico

Una vez clonado el repositorio, creé un enlace simbólico entre su ubicación y el directorio de configuración de Neovim:

```bash
ln -s ~/Proyectos/Custonvim ~/.config/nvim
```

El comando `ln` permite crear enlaces entre archivos y directorios. El parámetro `-s` indica que se trata de un enlace simbólico.

Los argumentos representan:

- `~/Proyectos/Custonvim`: ubicación real del repositorio.
- `~/.config/nvim`: ubicación donde Neovim espera encontrar su configuración.

Comprobé el resultado mediante:

```bash
ls -l ~/.config/
```

La salida mostró:

```text
nvim -> /home/pablo/Proyectos/Custonvim
nvim-backup/
```

Esto significa que `~/.config/nvim` apunta directamente al repositorio Custonvim.

De esta manera, cualquier modificación que realice sobre la configuración estará afectando los archivos del repositorio y podrá registrarse mediante Git.

Esta decisión también facilita trabajar desde diferentes computadoras: cada equipo tendrá su propia copia local del repositorio y podrá sincronizar los cambios con GitHub.

## 6. Diseño de la arquitectura

Una vez preparado el repositorio y vinculado con Neovim, comencé a definir cómo organizar los archivos de configuración.

La intención es evitar concentrar todas las opciones en un único archivo y separar las responsabilidades de cada componente.

Decidí utilizar una estructura modular, organizada en directorios según su función.

### Estructura inicial

Dentro de `Custonvim` preparé los siguientes directorios:

```text
Custonvim/
├── lua/
│   ├── custonvim/
│   │   ├── config/
│   │   ├── core/
│   │   ├── features/
│   │   └── plugins/
│   └── user/
├── .gitignore
├── LICENSE
└── README.md
```
Para ello ejecuté:

```bash title="Bash"
mkdir -p lua/custonvim/{config,core,plugins,features}
mkdir -p lua/user
```

La estructura se organiza de la siguiente manera:

| Directorio | Responsabilidad |
|---|---|
| `lua/custonvim/config/` | Opciones generales, atajos de teclado y automatizaciones. |
| `lua/custonvim/core/` | Inicialización y funcionamiento interno de Custonvim. |
| `lua/custonvim/features/` | Funcionalidades independientes que podrán activarse o desactivarse. |
| `lua/custonvim/plugins/` | Declaración y configuración de los plugins utilizados. |
| `lua/user/` | Preferencias personales y opciones particulares de cada usuario. |

Esta separación permitirá mantener el funcionamiento general de Custonvim independiente de las preferencias individuales.

Por ejemplo, un usuario podrá desactivar el explorador de archivos, la integración con Git o el autocompletado sin tener que modificar la configuración de otros módulos.

### Configuración general y preferencias personales

Una de las decisiones más importantes del proyecto es separar las opciones generales de mis preferencias personales. La intención es que exista un lugar claro donde cada usuario pueda decidir qué funcionalidades desea utilizar.

Entre las opciones que contemplo se encuentran:

- Tema y apariencia.
- Explorador de archivos.
- Buscador de archivos y contenido.
- Autocompletado.
- LSP (Language Server Protocol).
- Treesitter.
- Formateo y análisis de código.
- Integración con Git.
- Herramientas para Markdown y MDX.

La idea es que estas funcionalidades puedan activarse o desactivarse mediante opciones sencillas, sin tener que intervenir directamente en la implementación interna de cada módulo.

También quiero que la configuración tenga valores predeterminados razonables, de manera que una persona pueda instalar Custonvim y comenzar a utilizarlo sin tener que personalizar todo desde el primer momento.

## 7. Gestor de plugins y dependencias

Para administrar los complementos de Neovim todavía no tomé una decisión definitiva. Como estoy utilizando Neovim 0.12.6, una posibilidad a evaluar es `vim.pack`, el gestor de plugins incorporado en Neovim. También existen alternativas externas, como `lazy.nvim`.

La elección deberá responder a los objetivos del proyecto: mantener una configuración sencilla, modular y con la menor cantidad posible de dependencias innecesarias.

No quiero incorporar un gestor externo solamente por popularidad si las herramientas nativas de Neovim pueden cubrir nuestras necesidades. Tampoco vamos a instalar todos los servidores de lenguaje, formatters o linters desde el principio. Los incorporaremos progresivamente, según las funcionalidades que desarrollemos.

---

## Estado actual del proyecto

Hasta este punto, hemos completado la creación del repositorio, la preparación del entorno de trabajo y la estructura inicial de directorios.

El repositorio está alojado en GitHub y vinculado mediante un enlace simbólico al directorio de configuración de Neovim.

La estructura está preparada, pero todavía no hemos comenzado a escribir código Lua ni a instalar plugins.

**El próximo paso será desarrollar `init.lua`, que funcionará como punto de entrada de Custonvim y se encargará de iniciar nuestra configuración.**