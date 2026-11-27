# governance-agent em português: definir a regra e implantar a porta

Use este guia quando a conversa for em português. O método é o mesmo do `SKILL.md`. Os blocos de código ficam só no `SKILL.md` e valem nos dois idiomas: o `rg` (seção 1.1), os exemplos de JSON (1.7), a migração SQL (2.1), a porta em TypeScript, o exemplo de uso, o exemplo do endpoint de aprovação e as consultas de referência (2.2). Nomes de campos, tabelas e códigos de nível ficam sempre em inglês, para existir uma implementação só. O documento final em português é `docs/GOVERNANCA.md`.

O trabalho está na **definição**. O código da porta é pequeno e sempre igual. Por isso a ordem é fixa: primeiro o onboarding produz as regras, depois a implantação lê essas regras. Spec ou código sem regra não passa.

A skill tem três partes: o onboarding (Parte 1), a porta no código (Parte 2) e a revisão de uma spec ou PR contra as regras (Parte 3).

A definição tem **duas camadas**:

| Camada | Quem responde | O que define | Onde fica |
|---|---|---|---|
| **Produto** | dono do produto, uma vez | catálogo de ações, alçadas padrão, piso que nenhum cliente afrouxa | `governance/rules.json` no repositório, por pull request |
| **Cliente** | admin de cada cliente (tenant), no início e quando quiser mudar | as alçadas dele (valores e aprovadores), onde aprova, por qual canal cada papel é chamado, onde e quando é informado | tabela `governance_config` (uma versão por cliente, só inserção) |

Cliente sem configuração própria usa o padrão do produto. Nenhuma configuração de cliente fica abaixo do piso do produto.

## Quando usar

- Produto ou agente novo que vai enviar, cobrar, pagar, publicar, apagar ou chamar serviço pago.
- Spec ou PR reprovada porque age sem confirmação, ignora limite, mistura dados de clientes ou envia algo sozinha.
- Pedido do tipo "isso precisa de aprovação", "não pode mandar sozinho", "acima de R$ X quem aprova é o CEO".
- Cliente novo entrando num produto que já tem `rules.json` (só a camada cliente).

## Parte 1 — Onboarding

### 1.1 Inventário antes de perguntar

Não pergunte o que o código responde. Varra o repositório do produto com o `rg` da seção 1.1 do `SKILL.md` (sem ripgrep instalado, use a busca do próprio Claude com os mesmos padrões; ajuste padrões e pastas à stack do projeto) e liste **toda ação com efeito fora do sistema**.

Para cada achado, anote: nome da ação (verbo + objeto, ex. `pay_supplier`), onde está (arquivo:linha), quem dispara (usuário, rotina agendada, agente), o que muda fora (mensagem, dinheiro, dado público, dado apagado, custo) e **o que dá para medir** (valor em centavos, quantidade, número de destinatários). A medida é o que vira alçada.

Leia também as regras e premissas que o projeto já tem (`CLAUDE.md`, `docs/`, arquivo de regras) para não contradizer o que já foi decidido.

### 1.2 Os 4 níveis

| Nível | Código | O que a porta faz |
|---|---|---|
| **Faz sem avisar** | `do` | executa e registra; ninguém é notificado |
| **Faz e informa** | `do_and_inform` | executa, registra e avisa os informados depois |
| **Pede aprovação e faz** | `approve_then_do` | não executa; abre o pedido para os aprovadores da faixa; executa só depois das aprovações registradas |
| **Não faz** | `never_do` | recusa sempre, mesmo com aprovação, e registra a recusa |

### 1.3 Alçadas

Uma ação não tem um nível só: tem **alçadas**, faixas em ordem crescente da medida. Cada faixa define:

| Campo | O que é | Exemplo |
|---|---|---|
| `up_to` | teto da faixa na medida (centavos, quantidade), inclusive. A última faixa não tem teto, e só ela | `500000` (R$ 5.000,00) |
| `level` | um dos 4 níveis | `approve_then_do` |
| `approvers` | papéis que podem aprovar (qualquer um deles); um papel se escreve `role:<nome>` e vem da tabela de papéis do próprio produto | `["role:manager", "role:ceo"]` |
| `required_roles` | papéis que precisam estar entre as pessoas que aprovaram | `["role:ceo"]` |
| `min_approvals` | quantas pessoas diferentes precisam aprovar | `2` |
| `inform` | papéis avisados depois de executar (também em `approve_then_do`) | `["role:finance"]` |
| `on_expire` | o que acontece se ninguém aprova no prazo: `deny` (padrão) ou `escalate` para os aprovadores da faixa seguinte. Escalar pode mudar quem aprova (ex.: gerente → CEO), mas a faixa seguinte não pode pedir menos aprovações nem tirar um papel obrigatório | `escalate` |

A **medida** e o **período** são da ação:
- `measure`: `amount_cents`, `quantity`, `recipients` ou nenhuma. Ação sem medida tem exatamente uma faixa. A medida nunca é presumida: precisa estar no `data`. Para `recipients`, use `measure_from` com a lista de destino (ex. `"to"`), e a porta conta a lista em vez de confiar num número; para `amount_cents`, use `currency`, porque as faixas são numa moeda só, e a porta recusa pedido em outra.
- `per`: `request` (só o pedido atual) ou `day` / `week` / `month` (soma dos pedidos abertos no período que estão liberados, executados ou ainda aguardando aprovação, + o atual, lida do registro). Com `per: month`, dez pagamentos de R$ 1.000 contam como R$ 10.000, mesmo enquanto aguardam aprovação.

Exemplo de alçadas de `pay_supplier`:

| Faixa | Nível | Aprova | Mínimo | Informa |
|---|---|---|---|---|
| até R$ 1.000 | faz e informa | — | — | financeiro (na hora) |
| até R$ 10.000 | pede aprovação e faz | gerente ou CEO | 1 | financeiro |
| até R$ 100.000 | pede aprovação e faz | CEO | 1 | financeiro, sócios |
| acima | pede aprovação e faz | CEO + um sócio (CEO obrigatório) | 2 | financeiro, sócios |

**Piso do produto** (no `rules.json`, por ação), o que nenhum cliente afrouxa:
- `min_level`: nenhuma faixa de nenhum cliente abaixo deste nível. Ordem do mais solto ao mais restrito: `do` < `do_and_inform` < `approve_then_do` < `never_do`.
- `floor`: piso por valor. Cada item `{ "from", "min_level", "min_approvals", "required_roles" }` diz que, a partir daquele valor medido, toda faixa de todo cliente tem no mínimo aquele nível e, se pede aprovação, no mínimo aquele número de aprovações, com aqueles papéis obrigatórios. Ex.: acima de R$ 100.000,00, sempre dois aprovadores, entre eles o CEO; mais de 50 destinatários, nunca.
- As faixas do produto são só o padrão: o cliente pode trocá-las. O que precisa valer para todo cliente fica em `min_level`, `floor` ou `never_global`.
- `never_global` (do produto inteiro): ações que são sempre `never_do`; nenhum cliente libera. Aqui entram só nomes de ação (ex. `delete_customer_data`). Princípios que não são ação, como "segredo nunca no git" ou "IA nunca calcula valor", ficam nas regras do projeto e na Parte 2, não aqui.

### 1.4 Onde aprovar e onde ser informado (por cliente)

Separação fixa: **o lugar onde se aprova é uma tela autenticada; os canais só chamam a pessoa até lá.**
- A aprovação é um clique numa tela com a sessão do próprio aprovador e o papel conferido no servidor, que grava a linha `approved`. Nunca vale "SIM" respondido no WhatsApp ou no e-mail, nem link que aprova sozinho: o link só abre a tela.
- O aviso nunca pede ação; se pede, é aprovação.

Cada cliente escolhe as próprias opções. O produto define só quais opções oferece (`client_defaults.options` no `rules.json`) e o padrão.

**Onde aprovar** (o cliente escolhe um; pode mudar por ação):

| Opção | Código | Observação |
|---|---|---|
| Tela Aprovações do produto | `product` | padrão de produto com clientes; fila de pedidos com o que será feito, valor, quem pediu, faixa e prazo |
| Painel interno do dono | `internal` | só quando o produto é usado apenas pela equipe do próprio dono e as decisões já vão para um back-office ou ferramenta interna que ele usa; o card de lá chama o endpoint de aprovação do produto como o aprovador. Um produto só de uso interno põe `internal` em `options.approval`; um produto com clientes de fora deixa de fora, e por isso não aparece na pergunta C4 |
| Sistema do próprio cliente | `external` | quando o cliente aprova no sistema dele (ERP, portal): o produto expõe `POST /governance/approve` autenticado, que esse sistema chama com o token do próprio aprovador (login por usuário ou OAuth delegado), nunca com uma credencial de serviço que aprova em nome de outro; a conferência de papel continua no servidor do produto |

**Como chamar cada papel** (o cliente escolhe por papel; cada pessoa pode restringir nas configurações dela, dentro do que o cliente liberou):

| Canal | Código | Observação |
|---|---|---|
| Notificação push | `push` | web push do produto |
| Selo na tela | `badge` | contador de pendentes no menu; sempre ligado (o código acrescenta) |
| E-mail | `email` | só resumo + link para a tela |
| WhatsApp | `whatsapp` | só resumo + link |
| Slack / Teams | `slack`, `teams` | webhook do cliente; só resumo + link |

**Lembrete e prazo** (por cliente, pode mudar por ação): lembrete em `remind_hours` (padrão: metade do prazo), pelos mesmos canais; vencido `expire_hours` (padrão 48 h), aplica o `on_expire` da faixa e avisa quem pediu. O vencimento nunca aprova nada.

**Onde e quando é informado** (por cliente, por ação ou por papel):

| Quando | Código | Uso |
|---|---|---|
| Na hora | `immediately` | ação relevante isolada (pagamento, mensagem a cliente) |
| Resumo diário | `daily_digest` | volume alto e baixo risco |
| Resumo semanal | `weekly_digest` | rotina |

Onde: os mesmos canais da tabela de chamada (`push`, `email`, `whatsapp`, `slack`, `teams`) mais `product` (tela de atividade).

Para chamar um papel: regra do cliente para o papel, padrão do cliente, regra do produto para o papel, padrão do produto; o selo é sempre acrescentado.

Para informar, precedência da primeira para a última: regra do cliente para a ação, regra do cliente para o papel, regra do produto para a ação, regra do produto para o papel, padrão do cliente, padrão do produto. Assim, um cliente que só muda o padrão dele não perde sem perceber uma regra do produto por ação (ex.: pagamento avisado na hora).

Falha de execução ou de aviso não é aviso: vai para o log de erros / alertas, nunca para a fila de aprovação.

**Padrões propostos** (só sugestão: quem define é o dono ou o cliente; nada vale sem a resposta dele):
- Uso interno (só a equipe do dono): aprovação `internal` + `push`; aviso `daily_digest`.
- Produto com clientes: aprovação `product`; chamar com `push`, `badge`, `email`; aviso `immediately` para dinheiro e mensagem a terceiro, `daily_digest` para o resto.

### 1.5 Perguntas da camada produto (com o dono do produto, uma rodada)

Monte **uma única** pergunta com a tabela do inventário já preenchida e uma proposta em cada linha. O dono só corrige.

**A. Ações**

| # | Pergunta | Exemplo de resposta |
|---|---|---|
| A1 | A lista de ações está completa? Falta alguma que o produto vai ter? | falta `refund_payment` |
| A2 | Qual a medida de cada ação e em que período ela soma? | pagamento: valor em centavos, soma no mês |
| A3 | Qual o piso que nenhum cliente pode afrouxar (`min_level` e `floor` por valor)? | mensagem a cliente final: no mínimo pede aprovação; pagamento acima de R$ 100 mil: sempre 2 aprovadores |
| A4 | Quais ações nunca acontecem, em nenhum cliente (`never_global`)? | `delete_customer_data`, `export_all_tenants` |

**B. Alçadas padrão** (para cada ação com medida)

| # | Pergunta | Exemplo de resposta |
|---|---|---|
| B1 | Quais as faixas e o nível de cada uma? | até R$ 1 mil faz e informa; até R$ 10 mil pede aprovação; acima pede aprovação de duas pessoas |
| B2 | Em cada faixa, quais papéis aprovam, quais são obrigatórios e quantos precisam aprovar? | até R$ 100 mil: CEO, 1; acima: CEO + um sócio, 2 |
| B3 | Em cada faixa, quem é informado? | financeiro sempre; sócios acima de R$ 10 mil |
| B4 | Se ninguém aprovar no prazo: nega ou sobe para a faixa seguinte? | sobe |
| B5 | O que mais precisa ficar registrado como prova, além de quem pediu, faixa, nível, decisão, aprovadores e hora? | o id do fornecedor |

### 1.6 Perguntas da camada cliente (com o admin de cada cliente)

Mesma regra: uma rodada, com o padrão do produto já preenchido. Pode ser feita pelo agente em conversa (o admin confirma) ou pela tela **Governança** do produto (Configurações), que grava a mesma coisa.

| # | Pergunta | Exemplo de resposta |
|---|---|---|
| C1 | Quais ações o cliente usa? (desligar uma = `never_do` para ele) | não usa mensagem por WhatsApp |
| C2 | Os valores das faixas servem? (só dentro do piso) | aprovação a partir de R$ 5 mil, não R$ 1 mil |
| C3 | Quem ocupa cada papel? (pessoas do cliente; no código, papel, nunca nome) | CEO = pessoa A; sócios = pessoas A e B; financeiro = pessoa C |
| C4 | Onde aprova? (as opções que o produto oferece, ex. `product`, `external`) | na tela do produto |
| C5 | Como chamar cada papel? | CEO por WhatsApp e push; financeiro por e-mail |
| C6 | Onde e quando cada papel é informado, por ação? | pagamentos na hora por push; resto no resumo diário por e-mail |
| C7 | Prazo para aprovar e lembrete? | 24 h, lembrete em 8 h |

Ao gravar, o `validateClientConfig` (Parte 2) confere a configuração contra o piso e as opções do produto; o que ficar abaixo do piso ou não for oferecido é recusado na hora, com o motivo.

Regras para as propostas:
- Faixas, valores, aprovadores e canais são decisão do dono do produto ou do cliente. O agente só sugere; nenhuma faixa entra sem a resposta dele.
- Limites, aprovadores e canais são **configuração por cliente**, nunca constante no código. Nada de nome de empresa ou valor fixo no código.
- Dinheiro como inteiro na menor unidade da moeda (centavos para real ou dólar; o campo continua se chamando `amount_cents`).
- Na dúvida entre dois níveis, proponha o mais restrito e diga isso na linha.
- Cálculo de valor e escolha da faixa são sempre código determinístico; IA só redige texto.

### 1.7 Saída do onboarding

**Camada produto**, por pull request no repositório do produto:
- `docs/GOVERNANCA.md` — as tabelas finais, legíveis, com a data e quem aprovou.
- `governance/rules.json` no formato do primeiro exemplo da seção 1.7 do `SKILL.md`.
- Cada ação vira uma regra com código (`GOV-<NOME_DA_ACAO>`, com o nome da ação em inglês) e um responsável, nas regras do projeto (por exemplo no `CLAUDE.md` ou em `docs/REGRAS.md`), para qualquer agente ou revisor conferir. Ex.: `GOV-PAY-SUPPLIER: faixas por valor somado no mês, piso faz e informa, dois aprovadores acima de R$ 100 mil; aprovadores e valores vêm da governance_config do cliente; nunca executa antes das aprovações da faixa`.

**Camada cliente**: uma linha nova em `governance_config`, com `approved_by` = o admin que confirmou, no formato do segundo exemplo da seção 1.7 do `SKILL.md`. Só entra o que muda em relação ao padrão do produto.

Quem ocupa cada papel fica na tabela de usuários/papéis do próprio produto (por tenant), não nesta configuração. Depois de gravar, mostre ao admin um resumo legível da configuração dele (tela Governança ou documento).

## Parte 2 — Implantação: a porta no código

Uma porta só, chamada **imediatamente antes** de cada ação do inventário. Nenhuma ação do `rules.json` pode ser chamada por outro caminho (inclusive as de nível `do`, para ficar no registro).

### 2.1 Banco

A migração aditiva da seção 2.1 do `SKILL.md`, escrita para Supabase (Postgres 15+), com a troca indicada no próprio arquivo para Postgres puro:
- `governance_decisions`: registro de decisões, só inserção.
- `governance_config`: configuração por cliente, só inserção; vale a linha mais recente.
- Índices únicos: uma execução por pedido e um voto por pessoa.
- RLS de leitura por tenant.
- Gatilhos que bloqueiam UPDATE, DELETE e TRUNCATE.
- Hash encadeado feito pelo próprio banco, na ordem de um `seq` por tenant, com `governance_verify` para conferir a cadeia e `governance_head` para a âncora.

O `governance_verify` acha uma linha alterada ou removida no meio da cadeia. Remoção do fim, ou uma cadeia recalculada do zero por quem é dono da tabela, só aparece contra uma âncora guardada fora do banco: guarde todo dia o `governance_head(tenant)` (último `seq` e `hash`) num lugar que o dono do banco não reescreve, e compare. As duas funções são só para o servidor.

O `<schema>` é trocado pela ferramenta de migração ou pelo template. O código da aplicação lê o mesmo nome da configuração dele (ex. `<PRODUCT>_DB_SCHEMA`), nunca fixo. Mudar a configuração de um cliente é sempre uma linha nova.

Se o seu linter ou revisor acusar `TRUNCATE` ou `DELETE`, os gatilhos são de proteção (bloqueiam essas operações); marque como exceção.

### 2.2 A porta

O TypeScript da seção 2.2 do `SKILL.md` (zod 3 ou 4, Node): `effectiveRule`, `validateClientConfig`, `clientChannels`, `gate` (antes de cada ação), `vote` (o miolo do endpoint de aprovação), `expire` (a rotina agendada) e `settle` (para uma execução de resultado desconhecido), mais o exemplo de uso na linha anterior à ação, o exemplo do endpoint e as consultas de referência para as dependências (`deps`). O `rules.json` é conferido ao carregar o módulo: faixa inválida, ação ao mesmo tempo em `actions` e em `never_global`, ou padrão que o produto não oferece impedem o app de subir. No exemplo de uso, o `data` leva tudo o que define o efeito (valor, moeda, fornecedor, conta), entra na impressão digital, e a chamada ao provedor é montada só a partir dele. Em outra stack, mantenha os mesmos passos e conferências.

Pontos obrigatórios:
- **Idempotência:** `requestId` estável, enviado também ao provedor como chave de idempotência. A porta recusa pedido que já tem linha `executed`, e o índice único `governance_one_execution` recusa no banco. Enquanto uma execução está `allowed` sem `executed` ou `failed`, uma segunda execução do mesmo pedido é recusada: "in progress" por `IN_PROGRESS_MINUTES`, depois "outcome unknown" até alguém conferir no provedor e chamar `settle` com o que aconteceu de fato. Só o tempo nunca libera de novo, para mensagem ou e-mail sem chave de idempotência não sair duas vezes.
- **Resultado só quando liberado:** `markExecuted` e `markFailed` só funcionam num resultado `allowed`; em qualquer outra decisão lançam erro. Resultados são gravados sem o caractere NUL, e `data` com ele é recusado.
- **Trava:** `gate`, `vote`, `expire` e `settle` rodam numa transação READ COMMITTED cujo primeiro comando pega uma trava por tenant e ação (`withLock`; no Postgres, `pg_advisory_xact_lock`). Em REPEATABLE READ ou SERIALIZABLE a foto do banco seria tirada antes da trava, e dois pedidos poderiam ler a mesma soma. Com a trava, para dois pedidos simultâneos não lerem a soma do período antes de um deles ser gravado, e para um voto não cruzar com uma expiração ou um escalonamento.
- **Alçada:** as faixas são as do onboarding (produto e cliente); o código só enquadra o pedido numa delas pela medida. A faixa aplicada, o valor medido e o valor do próprio pedido ficam na linha do registro. A soma do período junta o `request_value` dos pedidos abertos no período que foram executados, ou estão liberados, com falha (podem ser tentados de novo) ou ainda aguardando, uma vez por pedido; recusados, vencidos e negados que nunca rodaram não contam. Os pendentes contam para que dez pedidos logo abaixo de um teto não sejam aprovados, cada um, na faixa baixa.
- **Um pedido, uma identidade:** a identidade do pedido vem da primeira linha dele no registro: quem pediu, a pessoa em nome de quem um agente agiu, e uma impressão digital do que foi pedido (`action` + `data`, normalizado para JSON simples, então uma data conta). Toda chamada seguinte com o mesmo `requestId`, de quem for (uma rotina de nova tentativa, uma nova execução depois da aprovação), mantém essa identidade, e uma chamada com outro valor ou outros dados dá `denied`: ninguém muda um pedido depois de feito ou aprovado. O estado vem da última linha (`requestState`).
- **Pedido aberto:** quando o pedido pede aprovação (ou é escalado), ele fica com aquela faixa, os aprovadores dela, as faixas seguintes e o prazo (`band_snapshot`, `next_bands`, `expire_at`), mesmo que o cliente mude a configuração ou a soma do período mude. Um pedido que nunca pediu aprovação é enquadrado de novo pela soma atual quando tentado de novo. Pedido `rejected`, `expired` ou `denied` é final: chamar a porta de novo dá `denied`; nova tentativa precisa de novo `requestId`. Votos e expiração só agem em pedido que ainda aguarda e não foi executado.
- **Chamadas recusadas:** uma chamada recusada porque o pedido mudou, já é final ou está em execução é gravada como `refused`. Ela não muda o estado do pedido, então não tira um pedido pendente da soma do período nem da fila de aprovação.
- **Agentes e rotinas:** pedido feito por um agente (`requester: "agent:<nome>"`) ou por uma rotina que uma pessoa iniciou ou agendou (`"job:<nome>"`) precisa trazer `onBehalfOf`, a pessoa por trás dele; nem o requerente nem essa pessoa podem aprovar, também quando uma rotina tenta de novo. Só as rotinas listadas em `rules.json` → `system_jobs`, que nenhuma pessoa inicia, dispensam.
- **Chamado uma vez:** os aprovadores são chamados quando o pedido abre, depois de gravado, não a cada nova chamada da porta; os lembretes vêm da rotina agendada.
- **Vários aprovadores:** cada aprovação é uma linha `approved` com um aprovador, gravada pelo `vote`. Contam só pessoas distintas, com um dos papéis da faixa, do mesmo tenant, diferentes de quem pediu; todo papel de `required_roles` precisa estar entre elas. Uma recusa (`rejected`) encerra o pedido.
- **Configuração do cliente:** lida da linha mais recente de `governance_config` do tenant. Toda leitura passa pelo `validateClientConfig`: uma configuração gravada que não passa mais (gravada sem validação, ou depois de o produto apertar o piso) falha fechada, a porta lança erro e nada roda para aquele tenant. Ao mudar o `rules.json`, revalide na CI a configuração mais recente de cada tenant. Gravar config nova passa por `validateClientConfig`, que recusa: campo ou ação desconhecidos, faixa abaixo do piso ou fora de ordem, aprovação sem aprovador, lugar ou canal que o produto não oferece.
- **Faz e informa / informados da faixa:** o aviso sai depois da execução, com o resultado, para cada papel de `inform`, no canal e no momento que o cliente escolheu. Falha no aviso não desfaz a ação: vira alerta.
- **Aprovação:** `awaiting_approval` abre o pedido no `approval.where` do cliente e chama cada papel de `approvers` pelos canais que o cliente definiu para esse papel (ver 1.4).
  - `product`: tela **Aprovações** = pedidos cujo último estado é `awaiting_approval` ou `escalated` (última consulta de referência), mostrando faixa, valor, quantas aprovações e quais papéis obrigatórios faltam. Botões Aprovar / Recusar.
  - `internal`: card na ferramenta interna do dono mostrando exatamente o que será feito; o card chama o endpoint de aprovação como o aprovador.
  - `external`: o sistema do cliente chama o mesmo endpoint com o token do próprio aprovador.
  - Endpoint único `POST /governance/approve` (e `/reject`), montado sobre o `vote`. Exige a sessão do aprovador e confere no servidor:
    - que o usuário tem um papel da faixa no mesmo tenant (quem tem vários papéis vota com um papel obrigatório que ainda falta);
    - que não é quem pediu originalmente nem a pessoa em nome de quem um agente pediu;
    - que ainda não votou nesta faixa do pedido;
    - que o pedido ainda está aguardando e dentro do prazo congelado.

    Grava `approved` (ou `rejected`) com a faixa, o aprovador e `data.role`. Depois de um escalonamento, a mesma pessoa pode votar de novo, na faixa nova.
  - E-mail, WhatsApp, Slack e Teams levam só o resumo e o link da tela; o link não aprova.
  - Quando o `vote` devolve `complete`, o endpoint enfileira uma nova execução da mesma ação (mesmo `requestId` e mesmos dados); essa execução passa pela porta e executa.
- **Lembrete e expiração:** uma rotina agendada lista os pedidos que aguardam, com o `remind_at` e o `expire_at` congelados (última consulta de referência), reenvia o chamado depois de `remind_at` e, passado `expire_at`, chama `expire`.
  - Se o pedido já tem as aprovações suficientes, devolve `complete`: enfileire a execução em vez de vencer.
  - `deny`: grava `expired`.
  - `escalate`: grava `escalated` com a próxima faixa congelada e o que foi pedido (os dados e o valor do primeiro pedido), e abre o pedido para os aprovadores dela, que veem o mesmo pedido.
  - Sem faixa seguinte, ou se a seguinte não é de aprovação, escalar = negar.
  - Avise quem pediu nos dois casos. Nada é apagado, e o vencimento nunca aprova.
- **Resumos:** `daily_digest` / `weekly_digest` são lidos do registro (`decision='executed'` no período, por papel informado) por quem monta o resumo, sem fila separada.
- **Hash encadeado:** calculado pelo gatilho do banco (`governance_chain`), por tenant, com trava, na ordem do `seq` (atribuído sob a mesma trava); `governance_verify(tenant)` devolve as linhas em que a cadeia quebrou; `governance_head(tenant)` é a âncora para guardar fora do banco.
- **Agente de IA:** o agente nunca chama o provedor direto; a ferramenta que ele recebe é a função já com a porta. IA pode redigir o texto, não decide valor, faixa nem aprovação.
- **Uma saída só:** todos os SDKs de provedor são importados num único módulo, e uma regra de lint (ex. `no-restricted-imports` do ESLint) proíbe importá-los em outro lugar.

### 2.3 Testes que a PR precisa ter

Rode contra um Postgres de verdade (banco de teste ou embutido), não só com mocks, para testar também os índices, os gatilhos e a RLS.

1. Ação sem regra em `rules.json` lança erro; `rules.json` inválido (schema ou faixas) falha na inicialização.
2. `do` → `allowed`, linha registrada, ninguém informado.
3. `do_and_inform` → `allowed`, executa e informa cada papel da faixa uma vez, **depois** da execução.
4. `approve_then_do` sem aprovação → `awaiting_approval`, pedido aberto, provedor **não** chamado; uma segunda chamada não reabre nem chama os aprovadores de novo.
5. `approve_then_do` com aprovações suficientes → o `vote` devolve `complete`, e a nova execução (mesmo por outro chamador, como uma rotina) → `allowed`.
6. Faixa `never_do`, ação de `never_global` ou desligada pelo cliente → `denied`, registrada com o motivo (não exceção); pedido negado continua negado quando chamado de novo com valor menor.
7. Alçadas e medida: valor no teto de uma faixa fica nela; um centavo acima cai na seguinte; valor não inteiro, vazio, texto ou ausente lança erro; com `measure_from`, a lista é contada e um número diferente é recusado; outra moeda é recusada; config com teto na última faixa, ou cujo escalonamento pede menos aprovações ou tira um papel obrigatório, é recusada.
8. Período: com `per: month`, a soma dos pedidos do mês (liberados, executados, com falha ou pendentes) + o pedido muda de faixa; pedidos que aguardam aprovação contam; recusado não conta; o mês anterior não conta; o mesmo pedido não conta duas vezes; uma chamada recusada (ex.: o mesmo `requestId` com outros dados) não tira um pedido pendente da soma nem da fila; valores que o driver devolve como texto são somados como números.
9. Vários aprovadores:
   - com `min_approvals: 2`, uma aprovação → continua aguardando;
   - a mesma pessoa não vota duas vezes na mesma faixa;
   - quem pediu não vota;
   - duas pessoas sem o papel obrigatório → continua aguardando;
   - quem tem o papel obrigatório e outro papel conta com o obrigatório;
   - com o papel obrigatório → `allowed`.
10. Config do cliente:
    - sem config, usa o padrão do produto;
    - config inválida gravada sem validação faz a porta recusar rodar para aquele tenant;
    - prazo maior que um ano é recusado;
    - com config, usa as faixas e os canais dela;
    - é recusada ao gravar a config abaixo do `min_level` ou do `floor` por valor (nível, número de aprovações, papéis obrigatórios ou um piso `never_do`), fora de ordem, com aprovação sem aprovador, com campo desconhecido, com lugar ou canal que o produto não oferece, ou com o lembrete depois do prazo.
11. Canais por cliente:
    - o cliente A chama o CEO por WhatsApp e o cliente B por e-mail, para a mesma ação;
    - papel sem canal próprio usa o padrão do cliente e depois o do produto;
    - o selo está sempre lá;
    - o lembrete padrão é metade do prazo;
    - o padrão do cliente não passa por cima do aviso por ação do produto.
12. Pedido aberto: depois de o cliente mudar a configuração, o pedido aberto mantém a faixa e o prazo; um pedido novo usa a nova; chamar de novo com outro valor, outros dados ou outra data → `denied`; pedido `rejected` dá `denied` e não aceita mais votos; recusa depois de o pedido ser liberado ou executado é recusada, e o pedido executado continua contando no período.
13. Expiração: antes do `expire_at` nada acontece; o pedido escalado leva os dados e o valor do primeiro pedido aos novos aprovadores; `deny` grava `expired` e a porta passa a dar `denied`; `escalate` grava `escalated` a partir das faixas congeladas, só os papéis da faixa seguinte votam, e as aprovações deles liberam (`allowed`); pedido já todo aprovado não vence (`complete`); voto depois do prazo é recusado.
14. O mesmo `requestId` executado duas vezes → a segunda é recusada, pela porta e pelo índice único; uma segunda execução enquanto a primeira está em andamento → recusada, e depois de `IN_PROGRESS_MINUTES` continua recusada ("outcome unknown") até o `settle`; `markExecuted`/`markFailed` num resultado que não é `allowed` → erro.
15. O tenant B não lê decisões nem config do tenant A, não insere e não chama o `governance_verify` (RLS e permissões).
16. O `vote` e o endpoint recusam a aprovação quando ela vem:
    - sem sessão;
    - de papel fora da faixa;
    - de outro tenant;
    - do próprio pedido (ou do pedido que um agente fez em nome da pessoa);
    - de quem já votou nesta faixa;
    - para pedido vencido.

    Pedido de agente, ou de rotina fora de `system_jobs`, sem `onBehalfOf` também é recusado. Quando uma rotina tenta de novo um pedido que falhou e ele agora precisa de aprovação, o primeiro requerente (e a pessoa do agente) continua sem poder aprovar.
17. `UPDATE`, `DELETE` e `TRUNCATE` em `governance_decisions` e `governance_config` falham.
18. `governance_verify` não devolve nada num registro íntegro, mesmo com inserções de ações diferentes do mesmo tenant e ids fora de ordem; devolve a linha quando uma foi alterada; remover a última linha muda o `governance_head`, comparado com a âncora guardada.
19. Falha no provedor grava `failed` e alerta; o pedido que falhou continua contando no período; nova tentativa com o mesmo `requestId` passa pela porta de novo e é enquadrada pela soma atual; falha no aviso não desfaz a ação.
20. Lint: importar SDK de provedor fora do módulo de provedores quebra o build.

## Parte 3 — Revisar uma spec ou um pull request

Para qualquer agente ou revisor humano, em cada spec, tarefa ou PR, conferindo contra `governance/rules.json`:
- Toda ação com efeito externo citada na spec existe em `rules.json`? Se não, a spec volta para o onboarding (não inventar a regra na spec).
- As ações de `never_global` e as desligadas pelo cliente são recusadas e registradas?
- A spec usa as alçadas (definidas no onboarding; o código só enquadra o pedido pela medida) em vez de um limite único fixo?
- Faixas, aprovadores, papéis obrigatórios, quantidade de aprovações, canais e informados vêm da `governance_config` do cliente com o padrão do produto, não de constante? O piso é conferido ao gravar a config?
- O nível implementado em cada faixa é o do `rules.json` / config? Spec que executa sozinha algo de faixa `approve_then_do` é violação.
- A spec chama a porta antes da ação, trata `awaiting_approval` e `denied`, grava `executed` ou `failed` e informa os papéis da faixa depois de executar?
- Uma nova chamada confere que o pedido é o mesmo que foi aprovado (impressão digital), e o `data` leva tudo o que define o efeito (valor, moeda, favorecido, conta), com a chamada ao provedor montada só a partir dele?
- A soma do período inclui os pedidos que ainda aguardam, e as chamadas recusadas deixam o estado do pedido como está?
- O requerente (e a pessoa em nome de quem um agente age) fica fora da aprovação, com pessoas distintas, papéis obrigatórios, prazo congelado e escalonamento a partir das faixas congeladas?
- `gate`, `vote`, `expire` e `settle` rodam sob a mesma trava por tenant e ação, em READ COMMITTED?
- A medida sai dos próprios dados (`measure_from`, `currency`), e uma execução sem resultado é resolvida com `settle` em vez de rodar de novo?
- O que precisa valer para todo cliente está em `min_level`, `floor` ou `never_global`, e não só nas faixas padrão do produto?
- O topo do registro de decisões é ancorado fora do banco?
- Aprovação só em tela autenticada ou pelo endpoint de aprovação, nunca por resposta num canal nem por link que aprova? Aviso nunca pede ação?
- `requestId` estável e chave de idempotência enviada ao provedor? Isolamento por tenant em toda consulta?
- Valor em centavos, entrada validada por schema (zod ou equivalente na sua stack), cálculo determinístico?
- Registro e config só de inserção, sem update em histórico? Falhas vão para alertas, não para a fila de aprovação?
- Agente de IA chega ao provedor só pela porta?

Cada "não" é uma violação, nomeada pela regra `GOV-*` correspondente.

## Não fazer

- Não escrever regra que o dono não aprovou; o onboarding do produto termina com o ok dele e o do cliente com o ok do admin do cliente.
- Não pôr limite, faixa, nome de empresa, schema, aprovador ou canal fixo no código.
- Não deixar o cliente configurar abaixo do piso do produto.
- Não apagar nem reescrever linhas do registro ou da config; correção é uma linha nova.
- Não pôr segredo no código nem no git, e não deixar IA calcular valor nem escolher a faixa.
- Não ligar envio automático nenhum como parte da implantação: comece com os níveis exatamente como aprovados no onboarding; qualquer envio automático só é ligado pelo dono ou pelo cliente, depois que a porta estiver no ar.
