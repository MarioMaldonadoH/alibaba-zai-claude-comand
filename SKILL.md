---
name: alibaba-zai-claude-command
description: Configura 3 comandos multi-provider (glm, alibaba, claude) para Claude Code en Windows y Linux. Permite alternar entre Z.ai GLM, Alibaba Cloud Coding Plan y Anthropic oficial.
---

# Multi-Provider Claude Code Configuration Skill

Esta skill configura **3 comandos globales** para ejecutar Claude Code con diferentes providers de IA:

| Comando | Provider | Modelos |
|---------|----------|---------|
| `glm` | Z.ai API | GLM-5 (Opus), GLM-4.7 (Sonnet), GLM-4.7-flash (Haiku) |
| `alibaba` | Alibaba Cloud Coding Plan | qwen3.5-plus (Opus), kimi-k2.5 (Sonnet), MiniMax-M2.5 (Haiku) |
| `claude` | Anthropic Oficial | claude-opus-4-6, claude-sonnet-4-6, claude-haiku-4-5 |

---

## Arquitectura de la Solucion

### El Problema

Claude Code (`@anthropic-ai/claude-code`) por defecto se conecta a la API oficial de Anthropic. Para usar providers alternativos, es necesario:

1. **Modificar `ANTHROPIC_BASE_URL`**: Direccion del endpoint API
2. **Modificar `ANTHROPIC_AUTH_TOKEN`**: Clave de autenticacion del provider
3. **Configurar modelos**: Mapear los modelos de Claude a los del provider

### La Diferencia entre Windows y Linux

| Aspecto | Windows (CMD) | Windows (PowerShell) | Linux/WSL |
|---------|---------------|----------------------|-----------|
| Mecanismo | Archivos `.bat` en PATH | Funciones en `$PROFILE` | Aliases en `~/.bashrc` |
| Extension | Requerida (`.bat`) | No aplica | No aplica |
| Ubicacion | `C:\Users\{user}\bin\` | `$PROFILE` script | `~/.bashrc` |

**Problema comun**: Los archivos `.bat` funcionan en CMD y Git Bash, pero **PowerShell no los reconoce** sin la extension `.bat`. Por eso se necesitan funciones en el perfil de PowerShell.

---

## Configuracion Completa

### Requisitos Previos

- **Node.js** v18+ instalado
- **npm/npx** disponible en PATH
- **API Keys** de cada provider que desees usar
- **Claude Code** instalado globalmente (se instala automaticamente via npx)

### Estructura de Archivos Creados

```
WINDOWS:
├── C:\Users\{usuario}\bin\
│   ├── glm.bat              # Comando para CMD/Git Bash
│   ├── alibaba.bat          # Comando para CMD/Git Bash
│   └── claude.bat           # Comando para CMD/Git Bash
│
└── C:\Users\{usuario}\Documents\WindowsPowerShell\
    └── Microsoft.PowerShell_profile.ps1  # Funciones para PowerShell

LINUX/WSL:
└── ~/.bashrc               # Aliases para todos los comandos
```

---

## Implementacion Paso a Paso

### Paso 1: Windows - Crear Directorio bin (si no existe)

```powershell
# En PowerShell
New-Item -ItemType Directory -Path "$env:USERPROFILE\bin" -Force
```

### Paso 2: Windows - Archivos Batch para CMD/Git Bash

Crear 3 archivos en `C:\Users\{usuario}\bin\`:

#### `glm.bat` (Z.ai API)
```batch
@echo off
set ANTHROPIC_BASE_URL=https://api.z.ai/api/anthropic
set ANTHROPIC_AUTH_TOKEN=TU_API_KEY_ZAI
set API_TIMEOUT_MS=3000000
set ANTHROPIC_DEFAULT_OPUS_MODEL=glm-5
set ANTHROPIC_DEFAULT_SONNET_MODEL=glm-4.7
set ANTHROPIC_DEFAULT_HAIKU_MODEL=glm-4.7-flash
set ANTHROPIC_MODEL=glm-5
npx @anthropic-ai/claude-code %*
```

#### `alibaba.bat` (Alibaba Cloud)
```batch
@echo off
set ANTHROPIC_BASE_URL=https://coding-intl.dashscope.aliyuncs.com/apps/anthropic
set ANTHROPIC_AUTH_TOKEN=TU_API_KEY_ALIBABA
set API_TIMEOUT_MS=3000000
set ANTHROPIC_DEFAULT_OPUS_MODEL=qwen3.5-plus
set ANTHROPIC_DEFAULT_SONNET_MODEL=kimi-k2.5
set ANTHROPIC_DEFAULT_HAIKU_MODEL=MiniMax-M2.5
set ANTHROPIC_MODEL=qwen3.5-plus
npx @anthropic-ai/claude-code %*
```

#### `claude.bat` (Anthropic Oficial)
```batch
@echo off
REM Limpiar variables de otros providers
set ANTHROPIC_BASE_URL=
set ANTHROPIC_AUTH_TOKEN=
set ANTHROPIC_MODEL=
set ANTHROPIC_DEFAULT_OPUS_MODEL=
set ANTHROPIC_DEFAULT_SONNET_MODEL=
set ANTHROPIC_DEFAULT_HAIKU_MODEL=
npx @anthropic-ai/claude-code %*
```

### Paso 3: Windows - Agregar bin al PATH

Si el directorio `bin` no esta en PATH:

```powershell
# Verificar PATH actual
$env:PATH -split ';' | Select-String 'bin'

# Agregar permanentemente (requiere admin o edicion manual)
# Metodo 1: Via GUI
# Settings > System > About > Advanced system settings > Environment Variables

# Metodo 2: Via PowerShell (solo sesion actual)
$env:PATH += ";$env:USERPROFILE\bin"
```

### Paso 4: Windows - Perfil de PowerShell

**Ubicacion**: `C:\Users\{usuario}\Documents\WindowsPowerShell\Microsoft.PowerShell_profile.ps1`

Crear el directorio si no existe:
```powershell
New-Item -ItemType Directory -Path "$env:USERPROFILE\Documents\WindowsPowerShell" -Force
```

Contenido del perfil:
```powershell
# ═══════════════════════════════════════════════════════════════════════════════
# Claude Code Multi-Provider Configuration for PowerShell
# ═══════════════════════════════════════════════════════════════════════════════

# Z.ai GLM Configuration
function glm {
    $env:ANTHROPIC_BASE_URL = "https://api.z.ai/api/anthropic"
    $env:ANTHROPIC_AUTH_TOKEN = "TU_API_KEY_ZAI"
    $env:API_TIMEOUT_MS = "3000000"
    $env:ANTHROPIC_DEFAULT_OPUS_MODEL = "glm-5"
    $env:ANTHROPIC_DEFAULT_SONNET_MODEL = "glm-4.7"
    $env:ANTHROPIC_DEFAULT_HAIKU_MODEL = "glm-4.7-flash"

    Write-Host ""
    Write-Host "  Claude Code - Z.ai GLM-5 / GLM-4.7" -ForegroundColor Cyan
    Write-Host ""

    & npx @anthropic-ai/claude-code @args
}

# Alibaba Cloud Coding Plan Configuration
function alibaba {
    $env:ANTHROPIC_BASE_URL = "https://coding-intl.dashscope.aliyuncs.com/apps/anthropic"
    $env:ANTHROPIC_AUTH_TOKEN = "TU_API_KEY_ALIBABA"
    $env:API_TIMEOUT_MS = "3000000"
    $env:ANTHROPIC_MODEL = "qwen3.5-plus"
    $env:ANTHROPIC_DEFAULT_OPUS_MODEL = "qwen3.5-plus"
    $env:ANTHROPIC_DEFAULT_SONNET_MODEL = "kimi-k2.5"
    $env:ANTHROPIC_DEFAULT_HAIKU_MODEL = "MiniMax-M2.5"

    Write-Host ""
    Write-Host "  Claude Code - Alibaba Cloud Coding Plan" -ForegroundColor Cyan
    Write-Host "  Opus: qwen3.5-plus | Sonnet: kimi-k2.5 | Haiku: MiniMax-M2.5" -ForegroundColor Gray
    Write-Host ""

    & npx @anthropic-ai/claude-code @args
}

# Official Anthropic Claude (Plan Pro)
function claude {
    # Limpiar variables de otros providers
    Remove-Item Env:ANTHROPIC_BASE_URL -ErrorAction SilentlyContinue
    Remove-Item Env:ANTHROPIC_AUTH_TOKEN -ErrorAction SilentlyContinue
    Remove-Item Env:ANTHROPIC_MODEL -ErrorAction SilentlyContinue
    Remove-Item Env:ANTHROPIC_DEFAULT_OPUS_MODEL -ErrorAction SilentlyContinue
    Remove-Item Env:ANTHROPIC_DEFAULT_SONNET_MODEL -ErrorAction SilentlyContinue
    Remove-Item Env:ANTHROPIC_DEFAULT_HAIKU_MODEL -ErrorAction SilentlyContinue

    Write-Host ""
    Write-Host "  Claude Code - Official Anthropic (Plan Pro)" -ForegroundColor Green
    Write-Host ""

    & npx @anthropic-ai/claude-code @args
}
```

### Paso 5: Linux/WSL - Configurar Aliases

Editar `~/.bashrc` y agregar al final:

```bash
# ═══════════════════════════════════════════════════════════════════════════════
# Claude Code Multi-Provider Configuration
# ═══════════════════════════════════════════════════════════════════════════════

# Z.ai GLM Configuration
alias glm='ANTHROPIC_BASE_URL=https://api.z.ai/api/anthropic ANTHROPIC_AUTH_TOKEN=TU_API_KEY_ZAI API_TIMEOUT_MS=3000000 ANTHROPIC_DEFAULT_OPUS_MODEL=glm-5 ANTHROPIC_DEFAULT_SONNET_MODEL=glm-4.7 ANTHROPIC_DEFAULT_HAIKU_MODEL=glm-4.7-flash npx @anthropic-ai/claude-code'

# Alibaba Cloud Coding Plan Configuration
alias alibaba='ANTHROPIC_BASE_URL=https://coding-intl.dashscope.aliyuncs.com/apps/anthropic ANTHROPIC_AUTH_TOKEN=TU_API_KEY_ALIBABA API_TIMEOUT_MS=3000000 ANTHROPIC_DEFAULT_OPUS_MODEL=qwen3.5-plus ANTHROPIC_DEFAULT_SONNET_MODEL=kimi-k2.5 ANTHROPIC_DEFAULT_HAIKU_MODEL=MiniMax-M2.5 npx @anthropic-ai/claude-code'

# Official Anthropic Claude (limpia variables de entorno)
alias claude='unset ANTHROPIC_BASE_URL ANTHROPIC_AUTH_TOKEN ANTHROPIC_MODEL ANTHROPIC_DEFAULT_OPUS_MODEL ANTHROPIC_DEFAULT_SONNET_MODEL ANTHROPIC_DEFAULT_HAIKU_MODEL 2>/dev/null; npx @anthropic-ai/claude-code'
```

Recargar configuracion:
```bash
source ~/.bashrc
```

---

## Variables de Entorno Explicadas

| Variable | Proposito | Ejemplo |
|----------|-----------|---------|
| `ANTHROPIC_BASE_URL` | Endpoint del provider | `https://api.z.ai/api/anthropic` |
| `ANTHROPIC_AUTH_TOKEN` | API Key del provider | `sk-xxx` o token especifico |
| `API_TIMEOUT_MS` | Timeout en milisegundos | `3000000` (50 min) |
| `ANTHROPIC_MODEL` | Modelo por defecto | `glm-5` |
| `ANTHROPIC_DEFAULT_OPUS_MODEL` | Modelo para rol Opus | `glm-5` |
| `ANTHROPIC_DEFAULT_SONNET_MODEL` | Modelo para rol Sonnet | `glm-4.7` |
| `ANTHROPIC_DEFAULT_HAIKU_MODEL` | Modelo para rol Haiku | `glm-4.7-flash` |

---

## Verificacion de Instalacion

### Windows (PowerShell)
```powershell
# Verificar que el perfil existe
Test-Path $PROFILE

# Verificar funciones definidas
Get-Command glm, alibaba, claude -CommandType Function

# Probar comandos
glm --version
alibaba --version
claude --version
```

### Windows (CMD/Git Bash)
```cmd
where glm
where alibaba
where claude
```

### Linux/WSL
```bash
# Verificar aliases
alias glm
alias alibaba
alias claude

# Probar comandos
glm --version
alibaba --version
claude --version
```

---

## Solucion de Problemas

### Problema: "El termino 'X' no se reconoce" (PowerShell)

**Causa**: PowerShell no ejecuta `.bat` sin extension.

**Solucion**: Usar funciones en `$PROFILE` (ver Paso 4).

### Problema: "command not found" (Linux)

**Causa**: Alias no cargado.

**Solucion**: Ejecutar `source ~/.bashrc` o reiniciar terminal.

### Problema: API Key invalida

**Causa**: Token incorrecto o expirado.

**Solucion**: Verificar API key en la consola del provider:
- Z.ai: https://open.bigmodel.cn/
- Alibaba: https://bailian.console.aliyun.com/
- Anthropic: https://console.anthropic.com/

### Problema: Timeout / Connection refused

**Causa**: `API_TIMEOUT_MS` muy bajo o red bloqueada.

**Solucion**: Aumentar timeout a `3000000` (50 min) y verificar firewall.

---

## Cambio de Modelo en Sesion

Una vez dentro de Claude Code, puedes cambiar de modelo con:

```
/model glm-5          # Cambiar a GLM-5
/model qwen3.5-plus   # Cambiar a Qwen
/model claude-sonnet-4-6  # Cambiar a Claude Sonnet
/status               # Ver modelo actual
```

---

## Recursos Adicionales

- Templates completos en `resources/`:
  - `glm.bat.template` - Template para Z.ai en Windows
  - `alibaba.bat.template` - Template para Alibaba en Windows
  - `claude.bat.template` - Template para Anthropic en Windows
  - `setup_linux.sh` - Script de instalacion para Linux/WSL
  - `setup_powershell.ps1` - Script de instalacion para PowerShell

---

## Notas de Seguridad

- **NUNCA** commitear API keys a repositorios
- Considera usar variables de entorno del sistema para API keys
- Rota las keys periodicamente
- El archivo `$PROFILE` de PowerShell puede contener secrets - protege su acceso

---

## Referencias

- [Claude Code Documentation](https://docs.anthropic.com/claude-code)
- [Z.ai API Documentation](https://open.bigmodel.cn/dev/api)
- [Alibaba Cloud Coding Plan](https://www.alibabacloud.com/help/en/model-studio/coding-plan)
- [Anthropic API Reference](https://docs.anthropic.com/claude/reference)
