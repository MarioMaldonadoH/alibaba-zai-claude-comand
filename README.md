<p align="center">
  <img src="repogithub.png" alt="Claude Code Multi-Provider Banner" width="100%">
</p>

# Claude Code Multi-Provider Configuration

Configura **3 comandos multi-provider** (`glm`, `alibaba`, `claude`) para Claude Code en Windows y Linux. Permite alternar facilmente entre Z.ai GLM, Alibaba Cloud Coding Plan y Anthropic oficial.

| Comando | Provider | Modelos |
|---------|----------|---------|
| `glm` | Z.ai API | GLM-5 (Opus), GLM-4.7 (Sonnet), GLM-4.7-flash (Haiku) |
| `alibaba` | Alibaba Cloud Coding Plan | qwen3.5-plus (Opus), kimi-k2.5 (Sonnet), MiniMax-M2.5 (Haiku) |
| `claude` | Anthropic Oficial | claude-opus-4-6, claude-sonnet-4-6, claude-haiku-4-5 |

## Instalacion Rapida

### Windows (PowerShell)
```powershell
# Crear directorio bin
New-Item -ItemType Directory -Path "$env:USERPROFILE\bin" -Force

# Copiar los archivos .bat.template a tu directorio bin
# Renombrarlos quitando .template y editando las API keys
```

### Linux/WSL
```bash
chmod +x resources/setup_linux.sh.template
./resources/setup_linux.sh.template
source ~/.bashrc
```

## Requisitos

- Node.js v18+
- npm/npx disponible en PATH
- API Keys de los providers que desees usar

## Obtener API Keys

| Provider | Link | Detalles |
|----------|------|----------|
| **Z.ai GLM** | [https://z.ai/subscribe](https://z.ai/subscribe?ic=QOSLP0DEGW) | GLM Coding Plan desde $10/mes |
| **Alibaba Cloud** | [https://www.alibabacloud.com/campaign/benefits](https://www.alibabacloud.com/campaign/benefits?referral_code=A92LUF) | Coding Plan Lite $3/mes, Pro $15/mes |
| **Anthropic Claude** | [https://claude.ai/acquired](https://claude.ai/acquired) | **Oferta:** $10/mes x 3 meses (despues $20/mes) |

## Uso

```bash
# Usar Z.ai GLM
glm

# Usar Alibaba Cloud
alibaba

# Usar Anthropic oficial
claude
```

## Seguridad

- NUNCA commitear API keys a repositorios
- Usa variables de entorno del sistema para las keys
- Rota las keys periodicamente

## Licencia

MIT License - Libre para usar y modificar.
