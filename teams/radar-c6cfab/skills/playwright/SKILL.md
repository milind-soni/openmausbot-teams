---
name: playwright
description: Automatización de navegador web con Playwright via MCP (mcporter). Navegación, clicks, formularios, screenshots, snapshot de accesibilidad, y más. Usa este skill cuando necesites interactuar con páginas web de forma programática, extraer contenido, hacer scraping, o automatizar flujos web.
---

# Playwright — Automatización de Navegador Web

## Concepto

Playwright drives Chromium, Firefox y WebKit con una API unificada. Lo usamos via MCP (Model Context Protocol) a través de `mcporter`, lo que significa que tengo acceso a 22 herramientas de navegador sin necesidad de screenshots ni modelos de visión.

## Arquitectura

```
Agente → mcporter → playwright-mcp (stdio) → Chromium
```

**Instalación verificada:**
- Playwright npm package ✅
- Chromium (v148.0.7778.96) ✅
- mcporter configurado con playwright ✅

## Herramientas disponibles (22)

### Navegación
- `browser_navigate(url)` — Ir a una URL
- `browser_navigate_back()` — Volver a página anterior

### Interacción
- `browser_click(ref, element?, doubleClick?, button?, modifiers?)` — Click en elemento
- `browser_type(element?, ref, text, submit?, slowly?)` — Escribir texto
- `browser_fill_form(fields)` — Llenar múltiples campos
- `browser_select_option(ref, values)` — Seleccionar en dropdown
- `browser_press_key(key)` — Presionar tecla
- `browser_drag(startRef, endRef)` — Drag and drop

### Captura
- `browser_snapshot(filename?)` — Snapshot de accesibilidad (preferido sobre screenshot)
- `browser_take_screenshot(type?, filename?, element?, ref?, fullPage?)` — Captura visual
- `browser_console_messages(level?, filename?)` — Mensajes de consola
- `browser_network_requests(includeStatic, filename?)` — Requests de red

### Estado del navegador
- `browser_tabs(action, index?)` — list/new/close/select tabs
- `browser_resize(width, height)` — Resize ventana
- `browser_install()` — Instalar browsers
- `browser_close()` — Cerrar página actual
- `browser_evaluate(function, element?, ref?)` — Ejecutar JS en página
- `browser_file_upload(paths?)` — Subir archivos
- `browser_handle_dialog(accept, promptText?)` — Manejar dialogs
- `browser_wait_for(time?, text?, textGone?)` — Esperar por contenido
- `browser_run_code(code)` — Snippet de código Playwright

## Uso con mcporter

```bash
# Navegar
mcporter call playwright.browser_navigate url="https://example.com"

# Click
mcporter call playwright.browser_click ref="e6"

# Snapshot (accesibilidad, preferido)
mcporter call playwright.browser_snapshot

# Screenshot
mcporter call playwright.browser_take_screenshot

# Escribir
mcporter call playwright.browser_type ref="e5" text="Buscar..." submit=true

# Cerrar pestaña actual
mcporter call playwright.browser_close
```

## Flujos de trabajo comunes

### 1. Navegación y extracción
```bash
mcporter call playwright.browser_navigate url="https://sitio.com"
mcporter call playwright.browser_snapshot
# Analizar estructura y refs del snapshot
```

### 2. Formularios
```bash
mcporter call playwright.browser_fill_form fields='[{"ref":"e5","value":"texto"},{"ref":"e7","value":"123"}]'
mcporter call playwright.browser_click ref="boton-enviar"
```

### 3. Screenshots
```bash
mcporter call playwright.browser_take_screenshot filename="pagina.png" fullPage=true
```

### 4. Validación
```bash
mcporter call playwright.browser_click ref="e10"
mcporter call playwright.browser_wait_for text="Éxito"
```

## Notas técnicas

- Los refs (e5, e10, etc.) vienen del snapshot de accesibilidad — son estables
- El snapshot es preferible a screenshot porque no requiere modelo de visión
- Timeout por defecto: 5000ms — algunos sitios lentos pueden necesitar reintentos
- Si el browser se queda colgado, cerrar con `browser_close` y reabrir

## Webwright Agent (code-as-action)

También tenemos el plugin Webwright de microsoft (instalado como plugin OpenClaw). Este sigue un patrón diferente:

**Code-as-action vs MCP:**
- **MCP (este skill):** Yo ejecuto comandos individuales via mcporter → rápido, granular, para tareas simples
- **Webwright (plugin):** Yo escribo scripts Python ejecutables que automatizan flujos completos con screenshots y logging

El plugin Webwright se activa cuando necesitas:
- Tareas web de largo horizonte (multi-step, multi-página)
- Reutilizar scripts con diferentes parámetros
- Evidencia visual (screenshots por paso)
- Validación automática contra plan.md

### Activación del plugin Webwright

El plugin ya está instalado (`webwright@0.1.0`) y listo. Se activa automáticamente cuando detectas tareas web complejas que requieran:
- Múltiples pasos con estado persistente
- Scripts reutilizables via CLI
- Verificación visual con screenshots

## Status

✅ **Operativo** — Instalado y validado el 2026-05-27
- Chromium: 148.0.7778.96
- Playwright npm: installed
- Prueba exitosa: navegación, click, snapshot, screenshot
- Webwright plugin: 0.1.0 instalado y activo