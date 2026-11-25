> 🌐 **Traduçêo nêo-oficial em português (pt-BR).** Original em inglês: [`ai-assistant-system-advisor/references/providers/hermes-agent.md`](../../../../kit/ai-assistant-system-advisor/references/providers/hermes-agent.md) — em caso de divergência, vale o original.

# Dossiê Hermes Agent

Lock de pesquisa: 23 de agosto de 2026.

- Repositório canônico: https://github.com/NousResearch/hermes-agent
- Última release estável no momento do lock: `v2026.8.19`, Hermes Agent v0.20.5, publicada em 21 de agosto de 2026
- Commit da branch padrêo inspecionado: `f293e7206b4ddd66042329442c6afebc19a8808d`
- Licença: MIT no lock de pesquisa

Verifique novamente a release, o commit, a licença, os provedores e as orientações de segurança antes de recomendá-lo.

## Por que se tornou notável

O Hermes é posicionado como um runtime de agente autodesenvolvente (self-improving) e flexível quanto a modelos. Seu diferencial nêo é uma tela nem um modelo. É o harness (arcabouço de execuçêo) operacional exposto: loop do agente, montagem de prompt, ferramentas, memória, skills, delegaçêo, automaçêo, gateways, backends de execuçêo e controles de recuperaçêo que um operador pode inspecionar e modificar.

O projeto divulga um ciclo de aprendizado fechado no qual o agente pode persistir memória curada, converter trabalho bem-sucedido em skills, aprimorar procedimentos reutilizáveis e pesquisar sessões anteriores. Ele também combina isso com amplo suporte a provedores de modelo, múltiplas superfícies de mensageria, cron, subagentes e execuçêo local ou em nuvem.

## Anatomia do harness

### Pontos de entrada e loop

O Hermes aceita trabalho por meio de sua interface de terminal, gateway de mensageria, servidor de API, executor em lote, adaptador ACP e biblioteca Python. Esses pontos de entrada convergem no runtime principal do agente.

O loop executa a montagem de contexto e de prompt, chamadas a provedores de modelo, seleçêo e execuçêo de ferramentas, transmissêo de resultados em streaming, atualizações de memória e de sessêo e verificações de conclusêo. A implementaçêo expõe subsistemas separados para roteamento de provedores, runtime de ferramentas, armazenamento de sessões, compressêo de contexto, provedores de memória, delegaçêo, gateways e plugins.

### Prompt e contexto

O Hermes monta o contexto de sistema a partir de instruções centrais, contexto de modelo e de provedor, ferramentas, skills, memória, contexto do usuário e histórico de sessêo. A compressêo de contexto e o cache de prompt junto ao provedor sêo partes explícitas do harness, o que importa para assistentes de longa duraçêo com prefixos grandes de skills e memória.

### Modelos e roteamento

O Hermes pode usar Nous Portal, OpenRouter, OpenAI, serviços compatíveis com Anthropic, endpoints locais e outros provedores documentados pelo projeto. Os usuários podem trocar de modelo sem reescrever a camada operacional. Roteamento de provedores, cadeias de fallback, proxies de assinatura e configuraçêo de modelo por perfil podem elevar o teto, mas também acrescentam carga de configuraçêo e de depuraçêo.

Nêo reduza isto a `any model works`. Verifique o provedor exato, a rota de autenticaçêo, os recursos do modelo e os termos que o usuário pretende usar.

### Ferramentas e backends de execuçêo

O runtime suporta ferramentas nativas, conjuntos de ferramentas agrupados, integrações MCP, provedores de navegador e de busca, execuçêo de código, operações de arquivos e ferramentas contribuídas por plugins. A execuçêo de terminal pode ser local ou rodar por meio de Docker, SSH, Singularity, Modal, Daytona ou Vercel Sandbox, conforme a documentaçêo atual do projeto.

Essa é uma distinçêo importante entre padrêo e teto. Uma instalaçêo local básica e uma implantaçêo em nuvem endurecida sêo duas formas do Hermes, mas nêo têm o mesmo perfil de persistência, segurança, custo ou manutençêo.

### Skills e ciclo de aprendizado

Skills sêo instruções procedurais reutilizáveis compatíveis com o formato Agent Skills. O Hermes pode carregar skills embutidas, opcionais, instaladas e criadas pelo usuário. O produto atual também permite aprender ou destilar procedimentos a partir de trabalho concluído e iterar sobre eles ao longo do tempo.

Avalie a qualidade da skill resultante, nêo a existência de um comando de aprendizado. Uma skill aprendida ainda precisa de entradas explícitas, regras de decisêo, validaçêo, tratamento de falhas e fronteiras de aprovaçêo.

### Memória

O Hermes separa memória curada, contexto do usuário, histórico de sessêo, skills e plugins opcionais de provedores de memória. O ferramental de memória incluído permite adicionar, substituir e remover entradas, enquanto a busca em sessões oferece um caminho de volta para conversas anteriores. Provedores opcionais podem agregar comportamentos diferentes de armazenamento ou recuperaçêo.

Pergunte ao usuário qual camada precisa ser portátil. `It has memory` nêo basta. Verifique autoridade de escrita, capacidade de ediçêo, escopo, local de armazenamento, backup, comportamento de recuperaçêo e defesas contra envenenamento para a configuraçêo planejada.

### Delegaçêo e orquestraçêo

O Hermes pode criar subagentes para fluxos de trabalho separados e executar a delegaçêo em primeiro ou em segundo plano. O teto inclui múltiplos perfis, tarefas isoladas, trabalhadores especializados e resultados coordenados. Confirme se o design desejado pelo usuário exige paralelismo, isolamento estrito, estado compartilhado ou apenas alguns papéis nomeados. Sêo requisitos diferentes.

### Rotinas e entrega

O cron embutido pode executar tarefas em linguagem natural ou baseadas em script e entregar resultados às plataformas configuradas. No lock de pesquisa atual, as tarefas do cron podem carregar memória persistente e configurações de raciocínio por tarefa. O gateway de mensageria suporta um conjunto grande e em mudança de plataformas.

O comportamento sempre ativo depende de onde o Hermes e seu gateway rodam. Um VPS, um contêiner persistente, uma nuvem gerenciada ou um backend serverless pode continuar funcionando sem o notebook do usuário. Um processo local nêo.

## Segurança e recuperaçêo

O Hermes documenta controles em camadas, incluindo aprovações para comandos perigosos, bloqueios rígidos para comandos extremos, regras de negaçêo definidas pelo usuário, autorizaçêo e pareamento do gateway, proteções de gravaçêo de arquivos, mascaramento de segredos, filtragem de credenciais, isolamento de contêiner e restrições de sites.

Nuances importantes:

- A execuçêo local de terminal nêo é uma fronteira de contençêo.
- Backends Docker, remotos e serverless alteram o modelo de isolamento.
- O cron headless precisa de uma política explícita para comandos que normalmente exigiriam aprovaçêo.
- Skills, MCPs, conteúdo de navegador, memória e saída de ferramentas podem introduzir risco de injeçêo de prompt ou de cadeia de suprimentos.
- Checkpoints e rollback sêo opt-in e protegem arquivos, nêo todos os efeitos colaterais externos.
- O operador continua responsável por patches, segredos, backups, controle de acesso, logs e testes de recuperaçêo.

O Hermes pode importar do OpenClaw configurações selecionadas, memória, skills, allowlists, configuraçêo de mensageria e credenciais. Use um dry run e um backup. Nêo presuma equivalência semântica entre os dois sistemas.

## Padrões de fábrica vs. teto alcançável

| Camada | Padrêo típico | Teto alcançável |
| --- | --- | --- |
| Setup | Instalaçêo local guiada ou caminho pelo Nous Portal | Múltiplos perfis, provedores personalizados, implantaçêo remota endurecida |
| Modelos | Um provedor e um modelo configurados | Roteamento, fallbacks, modelos locais, proxies de assinatura |
| Runtime | Terminal e arquivos locais | VPS, Docker, SSH, ambientes serverless ou GPU |
| Memória | Memória curada mais sessões | Provedores personalizados, modelos de usuário explícitos, camada de skills portátil |
| Ferramentas | Recursos embutidos e integrações selecionadas | MCPs, plugins, ferramentas personalizadas, controle de navegador e do computador |
| Automaçêo | Cron e entrega pelo gateway | Rotinas multiagente, trabalho em segundo plano, sistemas orientados a eventos |
| Segurança | Padrões de aprovaçêo e de gateway | Isolamento, regras de negaçêo, gerenciador de segredos, checkpoints, políticas auditadas |

## Encaixe forte

- Operador técnico que quer inspecionar e modificar o harness.
- Usuário que precisa de roteamento de modelos ou quer que a camada operacional sobreviva a trocas de modelo.
- Equipe que precisa de canais de mensageria personalizados, hospedagem em nuvem ou skills reutilizáveis.
- Construtor que aceita manutençêo em troca de propriedade e de teto.
- Operador atual do OpenClaw que quer um caminho de migraçêo documentado e um modelo diferente de aprendizado ou de ferramentas.

## Encaixe fraco

- Usuário que quer zero setup e nenhum responsável pelo sistema.
- Equipe que nêo consegue operar patches, segredos, backups ou resposta a incidentes.
- Comprador cujos requisitos já sêo atendidos por um assistente gerenciado.
- Organizaçêo que precisa de compromissos de conformidade gerenciados pelo fornecedor que o stack auto-hospedado escolhido nêo oferece.

## Verificar antes de recomendar

- última release estável e notas de release
- SO suportado e caminho de instalaçêo
- rota exata de provedor e de modelo
- termos de assinatura ou de API
- backend de terminal escolhido e comportamento de persistência
- adaptadores de mensageria necessários
- procedência de skills e plugins
- política de aprovaçêo para trabalho interativo e agendado
- responsável por backup, restauraçêo, monitoramento e atualizaçêo
- custo mensal total de infraestrutura e do operador

## Fontes primárias

- Repositório e README: https://github.com/NousResearch/hermes-agent
- Releases: https://github.com/NousResearch/hermes-agent/releases
- Arquitetura: https://hermes-agent.nousresearch.com/docs/developer-guide/architecture
- Loop do agente: https://hermes-agent.nousresearch.com/docs/developer-guide/agent-loop
- Montagem de prompt: https://hermes-agent.nousresearch.com/docs/developer-guide/prompt-assembly
- Skills: https://hermes-agent.nousresearch.com/docs/user-guide/features/skills
- Memória: https://hermes-agent.nousresearch.com/docs/user-guide/features/memory
- Delegaçêo: https://hermes-agent.nousresearch.com/docs/user-guide/features/delegation
- Cron: https://hermes-agent.nousresearch.com/docs/user-guide/features/cron
- Roteamento de provedores: https://hermes-agent.nousresearch.com/docs/user-guide/features/provider-routing
- Mensageria: https://hermes-agent.nousresearch.com/docs/user-guide/messaging
- Segurança: https://hermes-agent.nousresearch.com/docs/user-guide/security
- Migraçêo do OpenClaw: https://hermes-agent.nousresearch.com/docs/guides/migrate-from-openclaw

