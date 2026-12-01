ï»¿# AI Assistant Decision Kit

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

Material de **terceros**, descargado en 2026-08-24 para su estudio. Ayuda a decidir **quêÂ© modelo de asistente personal de IA adoptar** ê¢â¬â o a no cambiar de plataforma sin motivo ê¢â¬â en lugar de reconstruir el mismo asistente cada vez que sale un producto nuevo.

- **Autor:** Mark Kashef
- **Origen:** [`earlyaidopters/gumroad-resources`](https://github.com/earlyaidopters/gumroad-resources/tree/main/resources/the-ai-assistant-decision-kit)
- **Producto:** https://markkashef.gumroad.com/l/ai-assistant-decision-kit (CAD$ 0+)
- **Video:** https://youtu.be/aBdMey9nqcM
- **Mapa interactivo:** https://ai-assistant-house-map.markkashef.chatgpt.site/
- **Licencia:** MIT ê¢â¬â ver `kit/LICENSE.md` (resumen en portuguêÂ©s: `traducao/LICENSE-NOTA.md`)

> **Regla de este repositorio:** el contenido de `kit/`, `origem/` y `zips/` es una copia fiel del upstream y permanece **intacto**. Nuestras adiciones (este README y toda la carpeta `traducao/`) estêÂ¡n fuera de esas carpetas. Ver `CLAUDE.md`.


## ê°Å¸ââ GuêÂ­a de uso

GuêÂ­a completa (landing + paso a paso): **https://linnoff88-dev.github.io/arckhe-ai-assistant-decision-kit/

---

## Estructura completa

```
README.md                      este archivo
CLAUDE.md                      reglas del proyecto para agentes
kit/                           paquete completo, descomprimido (upstream, intacto)
  START-HERE.md                por dêÂ³nde empezar (en inglêÂ©s)
  WEBSITE.md                   instrucciones del mapa interactivo
  prompts/PASTE-INTO-ANY-AI.md   la opciêÂ³n sin instalar nada: pêÂ©galo en cualquier IA
  website/OPEN-THE-AI-ASSISTANT-MAP.html   redirecciêÂ³n al mapa en lêÂ­nea
  ai-assistant-system-advisor/   la skill instalable (SKILL.md + references/ + agents/)
  LICENSE.md êÂ· WEBSITE.md
origem/                        metadatos de la pêÂ¡gina de Gumroad (upstream, intactos)
  README-origem.md             descripciêÂ³n original del producto
  content.md                   copia de la pêÂ¡gina de ventas
  meta.json                    metadatos sin procesar (precio, archivos, permalink)
zips/                          los dos archivos .zip originales, intactos
traducao/                      NUESTRA traducciêÂ³n completa a pt-BR (fuera del upstream)
  README.md                    êÂ­ndice de las traducciones + glosario adoptado
  START-HERE.md êÂ· WEBSITE.md êÂ· LICENSE-NOTA.md
  prompts/ êÂ· website/ êÂ· origem/
  ai-assistant-system-advisor/   skill completa traducida (SKILL.md, agents/, references/, providers/)
```

## Los dos archivos descargados

| zip | contenido |
|---|---|
| `AI-Assistant-Decision-Kit.zip` (42 KB) | el kit completo ê¢â¬â es el que estêÂ¡ extraêÂ­do en `kit/` |
| `AI-Assistant-System-Advisor-Skill.zip` (35 KB) | solo la skill |

**Ambos incluyen la misma skill** ê¢â¬â verificado con `diff -rq`, idêÂ©nticas byte a byte. Por eso extrajimos solo el kit completo; los dos archivos .zip originales siguen preservados en `zips/`.

## CêÂ³mo usarlo

### 1. Sin instalar nada

Copia el archivo completo `kit/prompts/PASTE-INTO-ANY-AI.md` (o la versiêÂ³n en portuguêÂ©s en `traducao/prompts/PASTE-INTO-ANY-AI.md`) y pêÂ©galo en Claude, ChatGPT o Codex. La entrevista de decisiêÂ³n se realiza en la conversaciêÂ³n.

### 2. Como skill instalable

La carpeta `kit/ai-assistant-system-advisor/` tiene el formato Agent Skill (frontmatter con `name` y `description`). Para instalar:

```bash
ln -s ~/projetos/arckhe-ai-assistant-decision-kit/kit/ai-assistant-system-advisor \
      ~/.claude/skills/ai-assistant-system-advisor        # Claude Code
# Codex: ~/.codex/skills/ai-assistant-system-advisor
```

DespuêÂ©s, pide: *"Use the AI Assistant System Advisor to help me decide which setup fits my real work."*

**Estado: NO instalada** ê¢â¬â instalarla es decisiêÂ³n del usuario. Instala siempre la **versiêÂ³n original en inglêÂ©s**, no la traducciêÂ³n (la traducciêÂ³n es para lectura).

### 3. Mapa interactivo

Abre https://ai-assistant-house-map.markkashef.chatgpt.site/ (o el HTML de redirecciêÂ³n en `kit/website/`). El archivo local tiene solo 1,3 KB ê¢â¬â es una redirecciêÂ³n, no la pêÂ¡gina; el contenido real depende de internet. El mapa cubre los cinco asistentes destacados, cortes de arquitectura, un cuadro de tiers arrastrable y un mapa combinado de capacidades. InvestigaciêÂ³n congelada el 21/08/2026 (`kit/WEBSITE.md`).

## QuêÂ© hace la skill

Un consultor de sistemas orientado a la evidencia que **hace una entrevista antes de recomendar** y trabaja en cuatro modos:

| modo | pregunta que responde |
|---|---|
| AuditorêÂ­a completa de decisiêÂ³n | "êÂ¿QuêÂ© camino es mejor para mêÂ­?" (predeterminado cuando se pregunta quêÂ© asistente elegir) |
| AuditorêÂ­a de cambio | "êÂ¿Vale la pena dejar mi configuraciêÂ³n actual para pasar a X?" |
| AnêÂ¡lisis del producto | "êÂ¿CêÂ³mo funciona internamente el asistente X?" |
| Blueprint de sistema propio | "êÂ¿CêÂ³mo serêÂ­a una arquitectura DIY para mis requisitos?" |

### MêÂ©todo (cinco etapas, un archivo por etapa en `references/`)

1. **Entrevista adaptativa** (`interview-engine.md`) ê¢â¬â hasta 2 rondas, mêÂ¡x. 3 preguntas por ronda; usa `AskUserQuestion` en Claude Code, `request_user_input` en Codex o una conversaciêÂ³n normal. Si el usuario no seêÂ±ala un problema recurrente real, "quedarse donde estêÂ¡" se convierte en la hipêÂ³tesis principal.
2. **InvestigaciêÂ³n** (`research-protocol.md`) ê¢â¬â registra fecha y hora, URLs abiertas, releases y commits inspeccionados; sin navegaciêÂ³n, usa los expedientes fechados y avisa que los datos volêÂ¡tiles deben volver a verificarse.
3. **Modelo de decisiêÂ³n** (`decision-model.md`) ê¢â¬â elige el *camino operativo* antes que la marca: quedarse donde estêÂ¡ ê¢â â asistente administrado ê¢â â runtime de cêÂ³digo abierto ê¢â â sistema propio (DIY). Compara por separado los valores predeterminados de fêÂ¡brica con el potencial mêÂ¡ximo, en 10 capas comunes (modelo/enrutamiento, runtime, archivos, herramientas/conectores, memoria, skills, rutinas/triggers, interfaces, permisos/lêÂ­mites de confianza, mantenimiento/respaldo).
4. **Expedientes** (`references/providers/`) ê¢â¬â lee solo los pertinentes al modo; los seis en la auditorêÂ­a completa.
5. **Paquete de decisiêÂ³n** (`output-contract.md`) ê¢â¬â 11 elementos obligatorios, entre ellos: veredicto directo que nombra el camino antes que el producto, diagnêÂ³stico de lo que falla hoy, tabla de adecuaciêÂ³n ponderada con notas de evidencia, segunda opciêÂ³n y motivos de exclusiêÂ³n, inventario de lo que se conserva/pierde/reconstruye, **prueba reversible de 30ê¢â¬â60 min** y **piloto de siete dêÂ­as** con criterios de êÂ©xito y salida.

FilosofêÂ­a central: anti-hype. Cambiar por una novedad de redes sociales no es motivo; una funciêÂ³n reproducible y barata en la configuraciêÂ³n actual es candidata a prueba, no una razêÂ³n para migrar; ningêÂºn cambio unidireccional sin una prueba previa.

## Expedientes de proveedores

InvestigaciêÂ³n congelada el **23/08/2026** ê¢â¬â las funciones, los precios, los lêÂ­mites y la disponibilidad cambian rêÂ¡pidamente; la skill vuelve a verificar fuentes primarias cuando hay navegaciêÂ³n disponible.

| expediente | tipo | enfoque |
|---|---|---|
| `grok-bot.md` | administrado | bot de xAI/X, integraciêÂ³n con el ecosistema X |
| `hermes-agent.md` | cêÂ³digo abierto | harness expuesto (bucle, memoria curada, skills, subagentes, cron), multimodelo; repo canêÂ³nico NousResearch/hermes-agent, release v0.20.5 / v2026.8.19 |
| `claude-cowork.md` | administrado | entorno de trabajo colaborativo de Anthropic |
| `chatgpt-work.md` | administrado | oferta de OpenAI para trabajo/conectores empresariales |
| `openclaw.md` | cêÂ³digo abierto | runtime de cêÂ³digo abierto autoalojado |
| `owned-diy.md` | ruta DIY | arquitectura propia independiente del modelo |

## TraducciêÂ³n al portuguêÂ©s

Toda la documentaciêÂ³n se tradujo a pt-BR en **[`traducao/`](traducao/README.md)**, siguiendo la estructura del kit (mismos nombres de archivo). AllêÂ­ estêÂ¡n el êÂ­ndice completo, el glosario adoptado (harness, bloqueo de investigaciêÂ³n, paquete de decisiêÂ³nê¢â¬Â¦) y las excepciones documentadas: `meta.json`/`content.md` (datos sin procesar de la plataforma) y el texto legal de la licencia permanecen sin traducir.

## Licencia

MIT êÂ© 2026 Mark Kashef ê¢â¬â guêÂ­a, prompt y skill. Texto oficial en inglêÂ©s: `kit/LICENSE.md`. Resumen no oficial: `traducao/LICENSE-NOTA.md`.
