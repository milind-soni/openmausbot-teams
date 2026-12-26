---
name: browser-os
description: Control BrowserOS browser via MCP. Use when you need to control a real browser with full capabilities, take screenshots, extract content, fill forms, or automate web tasks. BrowserOS provides 31 browser tools including tabs, navigation, interaction, content extraction, and screenshots.
---

# BrowserOS - Control de Navegador via MCP

BrowserOS es un navegador especializado para agentes AI con un servidor MCP integrado. Permite controlar el navegador directamente desde agentes como OpenClaw.

## Cuándo Usar BrowserOS

✅ **Usar BrowserOS cuando:**
- Necesitas control completo del navegador (no sandbox)
- Tomar screenshots de alta calidad
- Extraer contenido de páginas web autenticadas
- Automatizar tareas web (llenar formularios, clicks, navegación)
- 31 herramientas de navegador disponibles
- Ejecutar JavaScript en páginas
- Bookmarks e historial

❌ **NO usar BrowserOS cuando:**
- Solo necesitas浏览网页 básico (usar browser tool regular)
- Necesitas modo sandbox por seguridad
- Solo extraer texto de URLs públicas (usar web_fetch)

## Configuración

### MCP Server URL (Configurado)
```
http://127.0.0.1:9000/mcp
```

### Iniciar BrowserOS

```bash
open -a BrowserOS
```

Si no está corriendo, abrir primero antes de usar las herramientas MCP.

## Herramientas Disponibles (31 tools)

###Tabs (Gestión de pestañas)
- `browseros_open` - Abrir nueva pestaña
- `browseros_close` - Cerrar pestaña
- `browseros_switch` - Cambiar de pestaña
- `browseros_list` - Listar pestañas
- `browseros_group` - Agrupar pestañas
- `browseros_ungroup` - Desagrupar pestañas

###Navigation (Navegación)
- `browseros_navigate` - Navegar a URL
- `browseros_scroll_up` - Scroll arriba
- `browseros_scroll_down` - Scroll abajo
- `browseros_scroll_to_element` - Scroll a elemento

###Interaction (Interacción)
- `browseros_click` - Click en elemento
- `browseros_type` - Escribir en campo
- `browseros_clear_input` - Limpiar input
- `browseros_send_keys` - Enviar teclas especiales

###Content (Contenido)
- `browseros_get_page_content` - Obtener contenido de página
- `browseros_get_interactive_elements` - Obtener elementos interactivos
- `browseros_execute_javascript` - Ejecutar JavaScript

###Screenshots (Capturas)
- `browseros_capture_page` - Capturar página completa
- `browseros_capture_with_pointer` - Capturar con puntero

###Bookmarks (Marcadores)
- `browseros_list_bookmarks` - Listar marcadores
- `browseros_create_bookmark` - Crear marcador
- `browseros_remove_bookmark` - Eliminar marcador

###History (Historial)
- `browseros_search_history` - Buscar en historial
- `browseros_get_recent` - Obtener recientes

## Ejemplos de Uso

### Ejemplo 1: Abrir página y extraer contenido

```
Usuario: "Abre amazon.com y dime los productos en oferta"
```

Acción:
1. `browseros_navigate` a amazon.com
2. `browseros_get_page_content` para extraer productos
3. Resumir para el usuario

### Ejemplo 2: Autenticación y extracción

```
Usuario: "Extrae mi perfil de LinkedIn"
```

Acción:
1. `browseros_navigate` a linkedin.com
2. Si requiere login, pedir al usuario que auth
3. `browseros_get_page_content` para extraer datos del perfil

### Ejemplo 3: Automatización de formularios

```
Usuario: "Busca vuelos de Miami a Orlando para mañana"
```

Acción:
1. `browseros_navigate` al sitio de vuelos
2. `browseros_type` en campos de origen/destino
3. `browseros_click` en botón buscar
4. `browseros_capture_page` o `browseros_get_page_content` para resultados

### Ejemplo 4: Screenshots

```
Usuario: "Toma una captura de la página actual"
```

Acción:
1. `browseros_capture_page` para screenshot completo
2. Guardar y enviar al usuario

### Ejemplo 5: JavaScript personalizado

```
Usuario: "Ejecuta este script en la página actual"
```

Acción:
1. `browseros_execute_javascript` con el código proporcionado
2. Retornar resultado

## Workflow de Uso

```
1. Verificar si BrowserOS está corriendo
   - SI: Usar directamente via MCP
   - NO: `open -a BrowserOS` primero

2. Usar herramientas MCP según necesidad
```

## Diferencia vs Browser Tool Regular

| Característica | BrowserOS | Browser Tool Regular |
|---------------|-----------|---------------------|
| Sandbox | ❌ No | ✅ Sí |
| Screenshots | ✅ Alta calidad | ✅ Básica |
| JavaScript | ✅ Completo | ✅ Limitado |
| Autenticación | ✅ Total | ✅ Limitado |
| 31 herramientas | ✅ Sí | ✅ Básicas |
| Velocidad | ✅ Rápido | ✅ Rápido |

## Errores Comunes

### "BrowserOS not running"
```bash
# Solución: Abrir BrowserOS primero
open -a BrowserOS
```

### "MCP connection failed"
```bash
# Verificar que BrowserOS esté corriendo
ps aux | grep BrowserOS | grep -v grep

# Verificar que el puerto 9000 esté escuchando
lsof -i :9000
```

### "Permission denied"
```bash
# BrowserOS puede requerir permisos
# Ir a Settings → Privacy
# Habilitar permisos necesarios
```

## Comandos Rápidos

```bash
# Abrir BrowserOS
open -a BrowserOS

# Ver si está corriendo
ps aux | grep BrowserOS | grep -v grep
```

## Recursos

- Docs: https://docs.browseros.com/
- Repo: https://github.com/browseros/browseros
- YouTube: https://youtu.be/vcSxzIIkg_0 (demo)

## Activación

Para usar BrowserOS:
1. **Cuando el usuario lo pida explícitamente**: "usa BrowserOS", "abre en BrowserOS"
2. **Cuando necesites**: 
   - Autenticación en páginas
   - Screenshots de alta calidad
   - Extracción de contenido complejo
   - JavaScript personalizado
   - Automatización de formularios

**Nota**: BrowserOS debe estar instalado en `/Applications/BrowserOS.app`
