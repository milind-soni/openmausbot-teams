---
name: agent-browser
description: Herramienta CLI de automatización de navegador headless (Rust) para agentes de IA — abrir páginas, snapshot de árbol de accesibilidad, clic/fill por referencia, screenshots y cierre de navegador.
---

# 🌐 agent-browser - Browser Automation CLI para Agentes de IA

## Descripción
**agent-browser** es una herramienta CLI de automatización de navegador headless optimizada para agentes de IA. Construida con Rust para máximo rendimiento, soporta todas las características de automatización web que necesitamos para completar la sincronización de DragonJARCON.

## Instalación
```bash
npm install -g agent-browser          # Instalación global recomendada
agent-browser install                  # Descargar Chromium (primera vez)
```

## Uso Rápido
```bash
agent-browser open https://dragonjar.education
agent-browser snapshot                 # Obtener árbol de accesibilidad
agent-browser click @e2                # Clic por referencia
agent-browser fill @e3 "texto"         # Llenar por referencia
agent-browser screenshot page.png      # Captura de pantalla
agent-browser close                    # Cerrar navegador
```

## Comandos Principales

### Navegación Básica
```bash
agent-browser open <url>           # Navegar a URL
agent-browser back                 # Retroceder
agent-browser forward              # Avanzar
agent-browser reload               # Recargar página
```

### Interacción con Elementos
```bash
agent-browser click <selector>     # Clic en elemento
agent-browser fill <sel> <text>    # Limpiar y llenar
agent-browser type <sel> <text>    # Escribir en elemento
agent-browser press <key>          # Presionar tecla (Enter, Tab, etc)
agent-browser hover <sel>          # Hover sobre elemento
```

### Captura de Información
```bash
agent-browser snapshot             # Árbol de accesibilidad con refs
agent-browser get text <sel>       # Obtener texto
agent-browser get url              # Obtener URL actual
agent-browser screenshot [path]    # Captura de pantalla
```

### Búsqueda Semántica (Ideal para IA)
```bash
agent-browser find role button click --name "Submit"
agent-browser find text "Sign In" click
agent-browser find label "Email" fill "<email>"
```

## Casos de Uso para DragonJARCON

### 1. Navegar a la página de administración
```bash
agent-browser open "https://dragonjar.education/admin/courses/5k68WRze9z1qVgeK/settings"
agent-browser wait --load networkidle
```

### 2. Tomar snapshot para analizar estructura
```bash
agent-browser snapshot > estructura.txt
```

### 3. Hacer clic en botón "Add Lesson" de 2023
```bash
agent-browser find role button click --name "Add Lesson"
```

### 4. Llenar formulario de lección
```bash
agent-browser fill "input[type='text']" "Título de la lección"
agent-browser click "button:contains('Insert media')"
agent-browser fill "input[placeholder*='URL']" "https://youtube.com/..."
agent-browser click "button:contains('Save')"
```

### 5. Captura de pantalla con anotaciones
```bash
agent-browser screenshot --annotate pagina.png
# Esto crea capturas con números que corresponden a refs @e1, @e2, etc
```

## Opciones Útiles

### Sesiones Aisladas
```bash
agent-browser --session dragonjar open url...
# Mantiene estado separado para cada proyecto
```

### Perfiles Persistentes
```bash
agent-browser --profile ~/.dragonjar-profile open url...
# Guarda cookies, login, localStorage entre sesiones
```

### Capturas Compactas
```bash
agent-browser snapshot -i -c -d 5
# -i: solo elementos interactivos
# -c: compacto, sin elementos estructurales vacíos
# -d 5: profundidad máxima de 5 niveles
```

## Resolución de Problemas

### Verificar instalación
```bash
agent-browser --version
```

### Reinstalar Chromium
```bash
agent-browser install --force
```

### Depuración
```bash
agent-browser console          # Ver mensajes de consola
agent-browser errors           # Ver errores JavaScript
```

## Workflow para Sincronización DragonJARCON

1. **Iniciar sesión persistente:**
   ```bash
   agent-browser --profile ~/.dragonjar-profile open https://dragonjar.education/login
   agent-browser find label "Email" fill "<email>"
   agent-browser find label "Password" fill "tucontraseña"
   agent-browser find role button click --name "Login"
   ```

2. **Navegar a configuración del curso:**
   ```bash
   agent-browser open "https://dragonjar.education/admin/courses/5k68WRze9z1qVgeK/settings"
   ```

3. **Analizar estructura:**
   ```bash
   agent-browser snapshot -i -c > estructura_dragonjar.txt
   ```

4. **Crear lecciones para 2023:**
   ```bash
   # Repetir para cada lección:
   agent-browser find role button click --name "Add Lesson"
   agent-browser fill "input[placeholder*='Title']" "Título conferencia"
   agent-browser click "button:contains('Insert media')"
   agent-browser fill "input[placeholder*='URL']" "URL de YouTube"
   agent-browser find role textbox click --name "Description"
   agent-browser type "textarea" "Conferencia presentada por..."
   agent-browser find role button click --name "Save"
   ```

## Ventajas sobre Métodos Anteriores

✅ **Rendimiento:** CLI nativo en Rust (sub-milisegundos)
✅ **Estabilidad:** No depende de extensiones de Chrome
✅ **Persistencia:** Perfiles y sesiones nativas
✅ **Semántica:** Busqueda por rol, texto, labels (ideal para IA)
✅ **Depuración:** Capturas anotadas, consola, errores
✅ **Cross-platform:** macOS, Linux, Windows
✅ **Sin GUI:** Funciona completamente headless

Esta es la solución definitiva para completar la sincronización de DragonJARCON sin depender de interfaces gráficas o extensiones.