> 🌐 **Traduçêo nêo-oficial em português (pt-BR).** Original em inglês: [`ai-assistant-system-advisor/references/interview-engine.md`](https://linnoff88-dev.github.io/arckhe-ai-assistant-decision-kit/kit/ai-assistant-system-advisor/references/interview-engine.md) — em caso de divergência, vale o original.

# Motor de Entrevista Adaptativa

A entrevista precisa trazer informaçêo suficiente para mudar a decisêo. Ela nêo é um teste de personalidade e nêo deve fazer todas as perguntas possíveis.

## Adaptador de interaçêo

### Claude Code

Use `AskUserQuestion`. Faça no máximo três perguntas em uma única chamada. Ofereça escolhas concretas mais uma válvula de escape em texto livre que seja realmente útil. Use seleçêo múltipla apenas quando mais de uma resposta puder ser verdadeira, como tipos de trabalho ou interfaces exigidas. Aguarde a resposta antes da próxima chamada.

### Codex

Use `request_user_input` quando exposto no modo atual. Faça de uma a três perguntas curtas por chamada e coloque primeiro a opçêo neutra mais provável. Converta diagnósticos abertos em escolhas forçadas honestas, use a opçêo de texto livre disponibilizada automaticamente para nuances e nêo invente uma falsa dicotomia. Se a ferramenta nêo estiver disponível, faça um bloco numerado compacto na conversa e pare até o usuário responder.

### ChatGPT e outras interfaces de chat

Faça uma rodada curta numerada em uma conversa normal. Diga explicitamente que a recomendaçêo virá depois das respostas. Nêo acrescente um vencedor provisório abaixo das perguntas.

## Rodada 1: diagnosticar a mudança

Primeiro, extraia as respostas já presentes na mensagem do usuário. Nunca refaça uma pergunta já respondida. Faça no máximo três perguntas sem resposta por vez e adapte os exemplos ao contexto do usuário.

1. **Sistema atual:** O que você usa hoje, e o que já construiu em torno disso?
2. **Falha e consequência:** Que trabalho recorrente específico está nêo confiável, impossível ou caro demais hoje, e o que isso custa em tempo, dinheiro, risco ou entregas perdidas?
3. **Teste do hype:** Se as redes sociais parassem de falar dos novos assistentes por 30 dias, você ainda iria querer mudar? Por quê?

Se o usuário nêo conseguir identificar uma falha recorrente ou uma consequência relevante, torne `stay put` (ficar onde está) a hipótese principal. Continue a entrevista, porque ainda pode existir um requisito futuro válido.

## Rodada 2: resolver a arquitetura

Pergunte apenas o que permanece sem resposta e pode mudar o caminho.

### Trabalho e interfaces

- Quais três fluxos de trabalho importam mais?
- A saída principal é pesquisa, decisões, mensagens, documentos, planilhas, apresentações, código, trabalho no navegador, operações com arquivos ou monitoramento?
- Por onde o assistente precisa estar acessível: desktop, web, telefone, terminal, Slack, Telegram, e-mail ou outro canal?
- Precisa continuar funcionando com o notebook fechado? Em caso afirmativo, o trabalho pode depender de arquivos locais ou aplicativos locais?

### Gravidade existente

- Qual ecossistema já está pago e inspira confiança: Claude, ChatGPT, Grok e Cursor, Google, Microsoft, ferramentas open-source ou nenhum?
- Quais arquivos, projetos, memórias, skills, conectores, permissões, trabalhos agendados e hábitos de equipe precisariam migrar?
- Quem, além do usuário, depende do setup atual?

### Adequaçêo do operador

- O usuário usa terminal e GitHub com conforto?
- Essa pessoa consegue implantar e proteger um VPS ou container?
- Quem será o responsável por atualizações, rotinas que falharem, backups, rotaçêo de segredos, logs e recuperaçêo daqui a três meses?
- Quantas horas por mês serêo dedicadas realisticamente à manutençêo do sistema?

### Controle e confiança

- A escolha de modelo é um requisito ou apenas uma preferência?
- Memória, prompts, skills e logs precisam ser inspecionáveis e editáveis?
- Sêo exigidos dados exclusivamente locais, controles regionais, políticas de administrador, logs de auditoria ou compromissos de retençêo de dados?
- Quais ações o assistente pode tomar sem aprovaçêo?

### Economia

- Qual é o teto mensal de orçamento?
- O usuário busca o menor custo financeiro, o menor tempo de operador ou a maior alavancagem de longo prazo?
- O que tornaria um teste bem-sucedido o suficiente para justificar a migraçêo?

## Rodada 3: checagens de contradiçêo

Use uma terceira rodada apenas quando as respostas entrarem em conflito. Exemplos:

- Quer manutençêo zero e roteamento de modelos irrestrito.
- Quer execuçêo com o notebook fechado, mas exige arquivos locais fora de sincronizaçêo e um desktop off-line.
- Quer isolamento forte, mas planeja dar a todos os agentes um único login e sistema de arquivos compartilhados.
- Quer propriedade completa, mas nêo consegue alocar um operador.
- Quer uma migraçêo rápida, mas tem anos de memórias, skills e processos de equipe insubstituíveis.

Nomeie o conflito de forma direta e pergunte qual lado tem prioridade.

## Escolhas forçadas de alta informaçêo

Use estas perguntas quando o usuário der respostas vagas:

- **Qual dor você pagaria para eliminar?** Tempo de setup, manutençêo, limites de taxa, lock-in de modelo, lacunas de conectores, memória fraca, canais ausentes ou entregas nêo confiáveis.
- **Qual carga você prefere herdar?** Limites do fornecedor, custo de assinatura, manutençêo de infraestrutura ou manutençêo de um sistema próprio (DIY).
- **Qual falha é a menos aceitável?** Trabalho parado, açêo errada, exposiçêo de dados, lock-in, custo inesperado ou um sistema difícil de reparar.
- **Qual ativo precisa sobreviver a uma troca de provedor?** Arquivos, memória, skills, rotinas, interfaces, ou nada por enquanto.

## Teste de conclusêo da entrevista

Nêo recomende até conseguir enunciar todos os itens abaixo:

- o sistema atual do usuário
- o trabalho recorrente que importa
- a falha concreta ou o requisito nêo atendido
- o local de execuçêo e as interfaces exigidos
- a gravidade do ecossistema do usuário
- a capacidade de manutençêo do usuário
- a fronteira de confiança ou privacidade do usuário
- o custo de troca do usuário
- a prioridade de orçamento ou de custo do usuário
- o limiar de sucesso para um teste reversível
