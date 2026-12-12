---
id: init-lua
title: "Configuracion de init.lua"
sidebar_label: "init.lua"
sidebar_position: 1
description: Configuración primaria del archivo.
tags:
  - windows
  - linux
  - arch
  - neovim
keywords: [neovim, arch, linux]
---

`init.lua` es el archivo de configuraciones principal de NeoVim, que en mi caso se aloja en `~/.config/nvim/init.lua`. La idea es que sea pequeño y sencillo. Su responsabilidad será iniciar la configuración, no contener todas las opciones, atajos y plugins.

Para editarlo escribimos:

```bash title="Bash"
nvim init.lua
```

Una vez dentro comenzamos escribiendo lo siguiente:

```lua title="Lua"

-- Custonvim
-- Modular and customizable Neovim configuration.

-- Load user preferences.
require("user")

-- Load core configuration.
require("custonvim")

```

- `--`: En Lua, permite escribir comentarios.
- require() es una función de Lua que carga un módulo.

Una vez modificado el `init.lua`, nos vamos a modificar los módulos que éste cargará. Para ello comenzamos primero con `lua/user/init.lua`, lo abrimos con NeoVim y escribimos lo siguiente:

```lua title="Lua"
-- User preferences for Custonvim.

local M = {}

M.appearance = {
    theme = "tokyonight",
    style = "storm",
    transparent = false,
}

M.features = {
    file_explorer = true,
    fuzzy_finder = true,
    autocomplete = true,
    lsp = true,
    treesitter = true,
    formatting = true,
    git = true,
    markdown = true,
}

return M
```

Lo que hice fue crear una tabla donde se habiliten o deshabiliten las funcionalidades y poner una apariencia predeterminda, misma que aún no he cargado.

Ahora configuramos el otro módulo, `lua/custonvim/init.lua`, y también lo abirmos con NeoVim, una vez dentro escribimos lo siguiente:

```lua title="Lua"

-- Custonvim core initialization.

local M = {}

-- Load core configuration.
require("custonvim.config.options")
require("custonvim.config.keymaps")
require("custonvim.config.autocmds")

return M

```

Acá hemos creado otra tabla cuyos módulos son: `options` que contiene las configuraciones generales del editor (números de línea, indentación, búsqueda, etc.), `keymaps` que contiene los atajos de teclado personalizados y `autocmds` que son las acciones automáticas ante determinados eventos de Neovim.

Más adelante podremos agregar funciones para inicializar componentes, consultar preferencias o cargar funcionalidades.

Ahora bien, luego del primer archivo `.lua` modificado empieza a darme errores antes de iniciar y esto es porque intenta cargar módulos que no existen. No es grave, le damos al enter y continua funcionando. También podría usar VSC para editar cada archivo, por si no quisiera ver los errores o si me molestasen. Pero para saltear esto, he creado un cargador de módulos, para ello abrí en Neovim `lua/custonvim/core/loader.lua` con el siguiente contenido:

```lua title="Lua"

-- Custonvim module loader.

local M = {}

-- Load a module safely.
function M.load(module)
    local success, result = pcall(require, module)

    if not success then
        vim.notify(
            "Failed to load module: " .. module .. "\n" .. result,
            vim.log.levels.ERROR
        )

        return false
    end

    return true
end

return M

```

`pcall()` ejecuta una función de manera protegida y devuelve dos resultados:

- success: indica si la ejecución terminó correctamente.
- result: contiene el resultado de la función o el error producido.

Si require() carga correctamente el módulo, success será true. Si falla, será false.

`vim.notify()` es una función de la API de Neovim que muestra notificaciones.

Luego de esto, volvemos a `lua/custonvim/init.lua`, lo abrimos con NeoVim y modificamos su contenido por: 

```lua title="Lua"

-- Custonvim core initialization.

local M = {}

-- Load module loader.
local loader = require("custonvim.core.loader")

-- Load core configuration.
loader.load("custonvim.config.options")
loader.load("custonvim.config.keymaps")
loader.load("custonvim.config.autocmds")

return M

```

Ahora quedan configurar los módulos de options, keymaps y autocmds. Comenzando con el primero lo abrimos en NeoVim y ponemos lo siguiente:

```lua title="Lua"

-- Custonvim general editor options.

local opt = vim.opt

-- Line numbers.
opt.number = true
opt.relativenumber = true

-- Indentation.
opt.tabstop = 4
opt.shiftwidth = 4
opt.softtabstop = 4
opt.expandtab = true
opt.smartindent = true

-- Search.
opt.ignorecase = true
opt.smartcase = true
opt.hlsearch = true
opt.incsearch = true

-- Clipboard.
opt.clipboard = "unnamedplus"

-- Interface.
opt.mouse = "a"
opt.cmdheight = 1
opt.showmode = true
opt.termguicolors = true

-- Editing.
opt.swapfile = false
opt.undofile = true
opt.updatetime = 250

-- Notifications and messages.
opt.errorbells = false
opt.visualbell = false

```

