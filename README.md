ï»¿# AI Assistant Decision Kit

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

Material de **terceiro**, baixado em 2026-08-24 para estudo. Ajuda a decidir **qual modelo de assistente de IA pessoal adotar** ê¢â¬â ou a nêÂ£o trocar de plataforma êÂ  toa ê¢â¬â em vez de reconstruir o mesmo assistente cada vez que sai um produto novo.

- **Autor:** Mark Kashef
- **Origem:** [`earlyaidopters/gumroad-resources`](https://github.com/earlyaidopters/gumroad-resources/tree/main/resources/the-ai-assistant-decision-kit)
- **Produto:** https://markkashef.gumroad.com/l/ai-assistant-decision-kit (CAD$ 0+)
- **VêÂ­deo:** https://youtu.be/aBdMey9nqcM
- **Mapa interativo:** https://ai-assistant-house-map.markkashef.chatgpt.site/
- **LicenêÂ§a:** MIT ê¢â¬â ver `kit/LICENSE.md` (resumo em portuguêÂªs: `traducao/LICENSE-NOTA.md`)

> **Regra deste repositêÂ³rio:** o conteêÂºdo de `kit/`, `origem/` e `zips/` êÂ© cêÂ³pia fiel do upstream e fica **intacto**. Nossas adiêÂ§êÂµes (este README e toda a pasta `traducao/`) vivem fora dessas pastas. Ver `CLAUDE.md`.


## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/

---

## Estrutura completa

```
README.md                      este arquivo
CLAUDE.md                      regras do projeto para agentes
kit/                           pacote completo, descompactado (upstream, intacto)
  START-HERE.md                por onde comeêÂ§ar (em inglêÂªs)
  WEBSITE.md                   instruêÂ§êÂµes do mapa interativo
  prompts/PASTE-INTO-ANY-AI.md   o caminho sem instalar nada: cola em qualquer IA
  website/OPEN-THE-AI-ASSISTANT-MAP.html   redirect para o mapa online
  ai-assistant-system-advisor/   a skill instalêÂ¡vel (SKILL.md + references/ + agents/)
  LICENSE.md êÂ· WEBSITE.md
origem/                        metadados da pêÂ¡gina Gumroad (upstream, intacto)
  README-origem.md             descriêÂ§êÂ£o original do produto
  content.md                   cêÂ³pia da pêÂ¡gina de vendas
  meta.json                    metadados brutos (preêÂ§o, arquivos, permalink)
zips/                          os dois .zip originais, intactos
traducao/                      NOSSA traduêÂ§êÂ£o completa em pt-BR (fora do upstream)
  README.md                    êÂ­ndice das traduêÂ§êÂµes + glossêÂ¡rio adotado
  START-HERE.md êÂ· WEBSITE.md êÂ· LICENSE-NOTA.md
  prompts/ êÂ· website/ êÂ· origem/
  ai-assistant-system-advisor/   skill inteira traduzida (SKILL.md, agents/, references/, providers/)
```

## Os dois arquivos baixados

| zip | conteêÂºdo |
|---|---|
| `AI-Assistant-Decision-Kit.zip` (42 KB) | o kit completo ê¢â¬â êÂ© o que estêÂ¡ extraêÂ­do em `kit/` |
| `AI-Assistant-System-Advisor-Skill.zip` (35 KB) | sêÂ³ a skill |

**Os dois trazem a mesma skill** ê¢â¬â conferido com `diff -rq`, byte a byte idêÂªntica. Por isso extraêÂ­mos sêÂ³ o kit completo; os dois zips originais continuam preservados em `zips/`.

## Como usar

### 1. Sem instalar nada

Copie `kit/prompts/PASTE-INTO-ANY-AI.md` inteiro (ou a versêÂ£o em portuguêÂªs em `traducao/prompts/PASTE-INTO-ANY-AI.md`) e cole no Claude, ChatGPT ou Codex. A entrevista de decisêÂ£o roda na conversa.

### 2. Como skill instalêÂ¡vel

A pasta `kit/ai-assistant-system-advisor/` estêÂ¡ no formato Agent Skill (frontmatter com `name` e `description`). Para instalar:

```bash
ln -s ~/projetos/ai-assistant-decision-kit/kit/ai-assistant-system-advisor \
      ~/.claude/skills/ai-assistant-system-advisor        # Claude Code
# Codex: ~/.codex/skills/ai-assistant-system-advisor
```

Depois peêÂ§a: *"Use the AI Assistant System Advisor to help me decide which setup fits my real work."*

**Estado: NêÆO instalada** ê¢â¬â instalar êÂ© decisêÂ£o do usuêÂ¡rio. Instale sempre o **original em inglêÂªs**, nêÂ£o a traduêÂ§êÂ£o (a traduêÂ§êÂ£o êÂ© para leitura).

### 3. Mapa interativo

Abra https://ai-assistant-house-map.markkashef.chatgpt.site/ (ou o HTML de redirect em `kit/website/`). O arquivo local tem sêÂ³ 1,3 KB ê¢â¬â êÂ© um redirect, nêÂ£o a pêÂ¡gina; o conteêÂºdo real depende de internet. O mapa cobre os cinco assistentes destacados, cortes de arquitetura, quadro de tiers arrastêÂ¡vel e mapa combinado de capacidades. Pesquisa travada em 21/08/2026 (`kit/WEBSITE.md`).

## O que a skill faz

Um consultor de sistemas orientado a evidêÂªncia que **entrevista antes de recomendar** e trabalha em quatro modos:

| modo | pergunta que responde |
|---|---|
| Auditoria completa de decisêÂ£o | "Qual caminho êÂ© melhor para mim?" (padrêÂ£o quando se pergunta qual assistente escolher) |
| Auditoria de troca | "Vale a pena sair do meu setup atual para o X?" |
| Mergulho no produto | "Como funciona por dentro o assistente X?" |
| Blueprint de sistema prêÂ³prio | "Como seria uma arquitetura DIY para meus requisitos?" |

### MêÂ©todo (cinco etapas, um arquivo por etapa em `references/`)

1. **Entrevista adaptativa** (`interview-engine.md`) ê¢â¬â atêÂ© 2 rodadas, mêÂ¡x. 3 perguntas por rodada; usa `AskUserQuestion` no Claude Code, `request_user_input` no Codex ou conversa normal. Se o usuêÂ¡rio nêÂ£o aponta uma falha recorrente real, "ficar onde estêÂ¡" vira a hipêÂ³tese principal.
2. **Pesquisa** (`research-protocol.md`) ê¢â¬â registra data/hora, URLs abertas, releases e commits inspecionados; sem navegaêÂ§êÂ£o, usa os dossiêÂªs datados e avisa que fatos volêÂ¡teis precisam reverificaêÂ§êÂ£o.
3. **Modelo de decisêÂ£o** (`decision-model.md`) ê¢â¬â escolhe o *caminho operacional* antes da marca: ficar onde estêÂ¡ ê¢â â assistente gerenciado ê¢â â runtime open-source ê¢â â sistema prêÂ³prio (DIY). Compara separadamente padrêÂµes de fêÂ¡brica vs. teto alcanêÂ§êÂ¡vel, sobre 10 camadas comuns (modelo/roteamento, runtime, arquivos, ferramentas/conectores, memêÂ³ria, skills, rotinas/triggers, interfaces, permissêÂµes/fronteira de confianêÂ§a, manutenêÂ§êÂ£o/backup).
4. **DossiêÂªs** (`references/providers/`) ê¢â¬â lêÂª apenas os relevantes ao modo; todos os seis na auditoria completa.
5. **Pacote de decisêÂ£o** (`output-contract.md`) ê¢â¬â 11 itens obrigatêÂ³rios, entre eles: veredito direto nomeando o caminho antes do produto, diagnêÂ³stico do que falha hoje, tabela de aderêÂªncia ponderada com notas de evidêÂªncia, runner-up e motivos das exclusêÂµes, inventêÂ¡rio do que se mantêÂ©m/perde/reconstrêÂ³i, **teste reversêÂ­vel de 30ê¢â¬â60 min** e **piloto de sete dias** com critêÂ©rios de sucesso e saêÂ­da.

Filosofia central: anti-hype. Trocar por novidade de rede social nêÂ£o êÂ© motivo; feature reproduzêÂ­vel barata no setup atual êÂ© candidato a teste, nêÂ£o razêÂ£o para migrar; nenhum movimento unidirecional sem ensaio prêÂ©vio.

## DossiêÂªs de provedores

Pesquisa travada em **23/08/2026** ê¢â¬â features, preêÂ§os, limites e disponibilidade mudam rêÂ¡pido; a skill reverifica fontes de primeira parte quando hêÂ¡ navegaêÂ§êÂ£o disponêÂ­vel.

| dossiêÂª | tipo | foco |
|---|---|---|
| `grok-bot.md` | gerenciado | bot da xAI/X, integraêÂ§êÂ£o com ecossistema X |
| `hermes-agent.md` | open-source | harness exposto (loop, memêÂ³ria curada, skills, subagentes, cron), multi-modelo; repo canêÂ´nico NousResearch/hermes-agent, release v0.20.5 / v2026.8.19 |
| `claude-cowork.md` | gerenciado | ambiente Anthropic de trabalho colaborativo |
| `chatgpt-work.md` | gerenciado | oferta OpenAI para trabalho/conectores corporativos |
| `openclaw.md` | open-source | runtime open-source self-hosted |
| `owned-diy.md` | rota DIY | arquitetura prêÂ³pria model-agnostic |

## TraduêÂ§êÂ£o em portuguêÂªs

Toda a documentaêÂ§êÂ£o foi traduzida para pt-BR em **[`traducao/`](traducao/README.md)**, espelhando a estrutura do kit (mesmos nomes de arquivo). LêÂ¡ estêÂ£o o êÂ­ndice completo, o glossêÂ¡rio adotado (harness, lock de pesquisa, pacote de decisêÂ£oê¢â¬Â¦) e as exceêÂ§êÂµes documentadas: `meta.json`/`content.md` (dados brutos de plataforma) e o texto legal da licenêÂ§a permanecem sem traduêÂ§êÂ£o.

## LicenêÂ§a

MIT êÂ© 2026 Mark Kashef ê¢â¬â guia, prompt e skill. Texto oficial em inglêÂªs: `kit/LICENSE.md`. Resumo nêÂ£o-oficial: `traducao/LICENSE-NOTA.md`.

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>