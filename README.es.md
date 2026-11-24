# AI Assistant Decision Kit

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

Material de **terceros**, descargado en 2026-08-24 para su estudio. Ayuda a decidir **quÃ© modelo de asistente personal de IA adoptar** â€” o a no cambiar de plataforma sin motivo â€” en lugar de reconstruir el mismo asistente cada vez que sale un producto nuevo.

- **Autor:** Mark Kashef
- **Origen:** [`earlyaidopters/gumroad-resources`](https://github.com/earlyaidopters/gumroad-resources/tree/main/resources/the-ai-assistant-decision-kit)
- **Producto:** https://markkashef.gumroad.com/l/ai-assistant-decision-kit (CAD$ 0+)
- **Video:** https://youtu.be/aBdMey9nqcM
- **Mapa interactivo:** https://ai-assistant-house-map.markkashef.chatgpt.site/
- **Licencia:** MIT â€” ver `kit/LICENSE.md` (resumen en portuguÃ©s: `traducao/LICENSE-NOTA.md`)

> **Regla de este repositorio:** el contenido de `kit/`, `origem/` y `zips/` es una copia fiel del upstream y permanece **intacto**. Nuestras adiciones (este README y toda la carpeta `traducao/`) estÃ¡n fuera de esas carpetas. Ver `CLAUDE.md`.


## ðŸ“– GuÃ­a de uso

GuÃ­a completa (landing + paso a paso): **https://linnoff88-dev.github.io/

---

## Estructura completa

```
README.md                      este archivo
CLAUDE.md                      reglas del proyecto para agentes
kit/                           paquete completo, descomprimido (upstream, intacto)
  START-HERE.md                por dÃ³nde empezar (en inglÃ©s)
  WEBSITE.md                   instrucciones del mapa interactivo
  prompts/PASTE-INTO-ANY-AI.md   la opciÃ³n sin instalar nada: pÃ©galo en cualquier IA
  website/OPEN-THE-AI-ASSISTANT-MAP.html   redirecciÃ³n al mapa en lÃ­nea
  ai-assistant-system-advisor/   la skill instalable (SKILL.md + references/ + agents/)
  LICENSE.md Â· WEBSITE.md
origem/                        metadatos de la pÃ¡gina de Gumroad (upstream, intactos)
  README-origem.md             descripciÃ³n original del producto
  content.md                   copia de la pÃ¡gina de ventas
  meta.json                    metadatos sin procesar (precio, archivos, permalink)
zips/                          los dos archivos .zip originales, intactos
traducao/                      NUESTRA traducciÃ³n completa a pt-BR (fuera del upstream)
  README.md                    Ã­ndice de las traducciones + glosario adoptado
  START-HERE.md Â· WEBSITE.md Â· LICENSE-NOTA.md
  prompts/ Â· website/ Â· origem/
  ai-assistant-system-advisor/   skill completa traducida (SKILL.md, agents/, references/, providers/)
```

## Los dos archivos descargados

| zip | contenido |
|---|---|
| `AI-Assistant-Decision-Kit.zip` (42 KB) | el kit completo â€” es el que estÃ¡ extraÃ­do en `kit/` |
| `AI-Assistant-System-Advisor-Skill.zip` (35 KB) | solo la skill |

**Ambos incluyen la misma skill** â€” verificado con `diff -rq`, idÃ©nticas byte a byte. Por eso extrajimos solo el kit completo; los dos archivos .zip originales siguen preservados en `zips/`.

## CÃ³mo usarlo

### 1. Sin instalar nada

Copia el archivo completo `kit/prompts/PASTE-INTO-ANY-AI.md` (o la versiÃ³n en portuguÃ©s en `traducao/prompts/PASTE-INTO-ANY-AI.md`) y pÃ©galo en Claude, ChatGPT o Codex. La entrevista de decisiÃ³n se realiza en la conversaciÃ³n.

### 2. Como skill instalable

La carpeta `kit/ai-assistant-system-advisor/` tiene el formato Agent Skill (frontmatter con `name` y `description`). Para instalar:

```bash
ln -s ~/projetos/ai-assistant-decision-kit/kit/ai-assistant-system-advisor \
      ~/.claude/skills/ai-assistant-system-advisor        # Claude Code
# Codex: ~/.codex/skills/ai-assistant-system-advisor
```

DespuÃ©s, pide: *"Use the AI Assistant System Advisor to help me decide which setup fits my real work."*

**Estado: NO instalada** â€” instalarla es decisiÃ³n del usuario. Instala siempre la **versiÃ³n original en inglÃ©s**, no la traducciÃ³n (la traducciÃ³n es para lectura).

### 3. Mapa interactivo

Abre https://ai-assistant-house-map.markkashef.chatgpt.site/ (o el HTML de redirecciÃ³n en `kit/website/`). El archivo local tiene solo 1,3 KB â€” es una redirecciÃ³n, no la pÃ¡gina; el contenido real depende de internet. El mapa cubre los cinco asistentes destacados, cortes de arquitectura, un cuadro de tiers arrastrable y un mapa combinado de capacidades. InvestigaciÃ³n congelada el 21/08/2026 (`kit/WEBSITE.md`).

## QuÃ© hace la skill

Un consultor de sistemas orientado a la evidencia que **hace una entrevista antes de recomendar** y trabaja en cuatro modos:

| modo | pregunta que responde |
|---|---|
| AuditorÃ­a completa de decisiÃ³n | "Â¿QuÃ© camino es mejor para mÃ­?" (predeterminado cuando se pregunta quÃ© asistente elegir) |
| AuditorÃ­a de cambio | "Â¿Vale la pena dejar mi configuraciÃ³n actual para pasar a X?" |
| AnÃ¡lisis del producto | "Â¿CÃ³mo funciona internamente el asistente X?" |
| Blueprint de sistema propio | "Â¿CÃ³mo serÃ­a una arquitectura DIY para mis requisitos?" |

### MÃ©todo (cinco etapas, un archivo por etapa en `references/`)

1. **Entrevista adaptativa** (`interview-engine.md`) â€” hasta 2 rondas, mÃ¡x. 3 preguntas por ronda; usa `AskUserQuestion` en Claude Code, `request_user_input` en Codex o una conversaciÃ³n normal. Si el usuario no seÃ±ala un problema recurrente real, "quedarse donde estÃ¡" se convierte en la hipÃ³tesis principal.
2. **InvestigaciÃ³n** (`research-protocol.md`) â€” registra fecha y hora, URLs abiertas, releases y commits inspeccionados; sin navegaciÃ³n, usa los expedientes fechados y avisa que los datos volÃ¡tiles deben volver a verificarse.
3. **Modelo de decisiÃ³n** (`decision-model.md`) â€” elige el *camino operativo* antes que la marca: quedarse donde estÃ¡ â†’ asistente administrado â†’ runtime de cÃ³digo abierto â†’ sistema propio (DIY). Compara por separado los valores predeterminados de fÃ¡brica con el potencial mÃ¡ximo, en 10 capas comunes (modelo/enrutamiento, runtime, archivos, herramientas/conectores, memoria, skills, rutinas/triggers, interfaces, permisos/lÃ­mites de confianza, mantenimiento/respaldo).
4. **Expedientes** (`references/providers/`) â€” lee solo los pertinentes al modo; los seis en la auditorÃ­a completa.
5. **Paquete de decisiÃ³n** (`output-contract.md`) â€” 11 elementos obligatorios, entre ellos: veredicto directo que nombra el camino antes que el producto, diagnÃ³stico de lo que falla hoy, tabla de adecuaciÃ³n ponderada con notas de evidencia, segunda opciÃ³n y motivos de exclusiÃ³n, inventario de lo que se conserva/pierde/reconstruye, **prueba reversible de 30â€“60 min** y **piloto de siete dÃ­as** con criterios de Ã©xito y salida.

FilosofÃ­a central: anti-hype. Cambiar por una novedad de redes sociales no es motivo; una funciÃ³n reproducible y barata en la configuraciÃ³n actual es candidata a prueba, no una razÃ³n para migrar; ningÃºn cambio unidireccional sin una prueba previa.

## Expedientes de proveedores

InvestigaciÃ³n congelada el **23/08/2026** â€” las funciones, los precios, los lÃ­mites y la disponibilidad cambian rÃ¡pidamente; la skill vuelve a verificar fuentes primarias cuando hay navegaciÃ³n disponible.

| expediente | tipo | enfoque |
|---|---|---|
| `grok-bot.md` | administrado | bot de xAI/X, integraciÃ³n con el ecosistema X |
| `hermes-agent.md` | cÃ³digo abierto | harness expuesto (bucle, memoria curada, skills, subagentes, cron), multimodelo; repo canÃ³nico NousResearch/hermes-agent, release v0.20.5 / v2026.8.19 |
| `claude-cowork.md` | administrado | entorno de trabajo colaborativo de Anthropic |
| `chatgpt-work.md` | administrado | oferta de OpenAI para trabajo/conectores empresariales |
| `openclaw.md` | cÃ³digo abierto | runtime de cÃ³digo abierto autoalojado |
| `owned-diy.md` | ruta DIY | arquitectura propia independiente del modelo |

## TraducciÃ³n al portuguÃ©s

Toda la documentaciÃ³n se tradujo a pt-BR en **[`traducao/`](traducao/README.md)**, siguiendo la estructura del kit (mismos nombres de archivo). AllÃ­ estÃ¡n el Ã­ndice completo, el glosario adoptado (harness, bloqueo de investigaciÃ³n, paquete de decisiÃ³nâ€¦) y las excepciones documentadas: `meta.json`/`content.md` (datos sin procesar de la plataforma) y el texto legal de la licencia permanecen sin traducir.

## Licencia

MIT Â© 2026 Mark Kashef â€” guÃ­a, prompt y skill. Texto oficial en inglÃ©s: `kit/LICENSE.md`. Resumen no oficial: `traducao/LICENSE-NOTA.md`.
