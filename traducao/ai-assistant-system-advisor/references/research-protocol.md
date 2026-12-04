> 🌐 **Traduçêo nêo-oficial em português (pt-BR).** Original em inglês: [`ai-assistant-system-advisor/references/research-protocol.md`](https://linnoff88-dev.github.io/arckhe-ai-assistant-decision-kit/kit/ai-assistant-system-advisor/references/research-protocol.md) — em caso de divergência, vale o original.

# Protocolo de Pesquisa Atual

Os fatos sobre assistentes de IA mudam rápido. A pesquisa faz parte da recomendaçêo, nêo é uma lista decorativa de fontes.

## Lock de pesquisa

No início de uma recomendaçêo, registre:

- data e fuso horário atuais
- produtos avaliados
- URLs das fontes abertas
- datas de atualizaçêo das páginas, quando visíveis
- commit do repositório canônico e última release dos produtos open-source
- fatos que nêo puderam ser verificados

Use uma linha com data, como: `Verificado em fontes de primeira parte (first-party) em 23 de agosto de 2026.`

## Escada de fontes

Use as fontes nesta ordem:

1. Documentaçêo atual do produto e central de ajuda.
2. Páginas atuais de preços, planos, disponibilidade, segurança, privacidade e termos.
3. README do repositório canônico, docs, última release e código-fonte marcado por tag.
4. Demonstrações oficiais, posts de lançamento ou gravações do produto.
5. Issues do repositório apenas como relatos atribuídos, nunca como comportamento universal do produto.
6. A experiência direta do usuário, claramente rotulada como observaçêo.
7. Sua análise, claramente rotulada como análise.

Nêo use cobertura de lançamento, posts em redes sociais ou tutoriais de terceiros para sobrepor a documentaçêo oficial do fornecedor atual.

## Checklist de produtos gerenciados

Para Grok Bot, Claude Cowork e ChatGPT Work, verifique:

- planos elegíveis, preço, regiêo, tipo de conta e status de rollout
- superfícies suportadas de desktop, web, mobile e sistemas operacionais
- onde rodam o loop do agente, o código, o navegador e os arquivos
- o que continua quando o notebook é fechado
- como se acessa arquivos locais ou aplicativos locais
- persistência de projeto, arquivo, memória e sessêo
- aplicativos, conectores, plugins, skills, rotinas, agendamentos e gatilhos disponíveis
- comportamento de trabalho paralelo ou de orquestraçêo
- modos de aprovaçêo e fronteiras para ações destrutivas
- fronteira de isolamento entre usuários, bots, projetos, sessões e computadores
- limites de uso, créditos, limites de taxa ou outro tipo de mediçêo
- controles de exportaçêo, exclusêo, recuperaçêo e administraçêo
- modelos suportados e se a escolha de modelo é fixa, selecionável ou nêo especificada

## Checklist open-source

Para Hermes Agent e OpenClaw, verifique:

- repositório canônico e licença
- última release estável, data de publicaçêo e commit atual da branch padrêo
- caminho de instalaçêo e atualizaçêo
- loop principal do agente e montagem de prompts
- design de provedores de modelo e fallback
- camadas de ferramentas, plugins, MCP, navegador e uso do computador
- armazenamento de memória, regras de escrita, recuperaçêo e relaçêo com skills
- modelo de subagentes, orquestraçêo, filas e isolamento
- rotinas, cron, hooks, webhooks e comportamento de entrega
- opções de terminal, container, VPS, serverless e host remoto
- gateway de mensageria e canais suportados
- permissões, manuseio de segredos, sandboxing, auditoria de segurança e postura contra injeçêo de prompt
- backup, rollback, migraçêo, health checks e recuperaçêo
- o que o usuário precisa operar após a instalaçêo

Inspecione a documentaçêo de implementaçêo ou de arquitetura quando uma alegaçêo de marketing for ampla demais. Registre o arquivo ou a página exatos que sustentam a conclusêo.

## Pacote de decisêo da pesquisa comparativa

Monte uma linha por candidato com estes campos:

| Campo | O que registrar |
| --- | --- |
| Categoria | Ficar onde está, gerenciado, open-source ou próprio (DIY) |
| Famoso por | O motivo pelo qual chamou atençêo |
| Padrêo nativo | O que funciona com pouco setup |
| Teto alcançável | O que é possível após configuraçêo ou trabalho personalizado |
| Operador | Fornecedor, usuário, admin de equipe ou misto |
| Execuçêo | Nuvem, local, VPS, container, serverless ou misto |
| Condiçêo de atividade contínua | Condiçêo exata sob a qual o trabalho continua |
| Camada de modelo | Fixo, selecionável, roteável ou do próprio usuário |
| Arquivos e memória | Local de armazenamento, persistência, portabilidade |
| Ferramentas e interfaces | Conectores, navegador, terminal, dispositivos, canais |
| Automaçêo | Agendamentos, gatilhos, monitoramento, passagens de bastêo |
| Fronteira de confiança | Isolamento, aprovações, segredos, manuseio de dados |
| Manutençêo | Atualizações, depuraçêo, backups, recuperaçêo |
| Custo de troca | O que precisará ser reconstruído ou abandonado |
| Verificaçêo | URLs diretas e data |

## Rótulos de alegações

Rotule alegações importantes nas anotações e na saída final:

- **Fato verificado:** diretamente sustentado por uma fonte oficial do fornecedor atual.
- **Observaçêo do usuário:** comportamento que o usuário relatou pessoalmente.
- **Análise:** uma conclusêo extraída de fatos e respostas.
- **Desconhecido:** nêo documentado, conflitante ou indisponível.

Uma incógnita permanece incógnita. Nêo pontue como falha e nêo preencha silenciosamente com um palpite.

## Regras de atualizaçêo

Sempre reverifique antes de citar:

- preço ou plano elegível
- release e versêo
- limites de uso ou créditos
- disponibilidade de modelos
- conectores e plugins
- suporte a plataformas
- termos de privacidade, treinamento e retençêo
- status de beta, preview ou rollout

Se um dossiê e a documentaçêo vigente conflitarem, vence a documentaçêo oficial do fornecedor atual, e a resposta final deve registrar a mudança.
