# governance-agent em português: definir a regra e implantar a porta

Use este guia quando a conversa for em português. O método é o mesmo do `SKILL.md`. Os blocos de código (JSON, SQL e TypeScript) ficam só no `SKILL.md`, nas seções 1.7, 2.1 e 2.2, e são os mesmos nos dois idiomas. Nomes de campos, tabelas e códigos de nível ficam sempre em inglês, para existir uma implementação só. O documento final em português é `docs/GOVERNANCA.md`.

O trabalho está na **definição**. O código da porta é pequeno e sempre igual. Por isso a ordem é fixa: primeiro o onboarding produz as regras, depois a implantação lê essas regras. Spec ou código sem regra não passa.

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

Não pergunte o que o código responde. Varra o repositório do produto com o `rg` da seção 1.1 do `SKILL.md` (ajuste padrões e pastas à stack do projeto) e liste **toda ação com efeito fora do sistema**.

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
| `up_to` | teto da faixa na medida (centavos, quantidade). A última faixa não tem teto | `500000` (R$ 5.000,00) |
| `level` | um dos 4 níveis | `approve_then_do` |
| `approvers` | papéis que podem aprovar (qualquer um deles) | `["role:manager", "role:ceo"]` |
| `min_approvals` | quantas pessoas diferentes precisam aprovar | `2` |
| `inform` | papéis avisados depois de executar (também em `approve_then_do`) | `["role:finance"]` |
| `on_expire` | o que acontece se ninguém aprova no prazo: `deny` (padrão) ou `escalate` para os aprovadores da faixa seguinte | `escalate` |

A **medida** e o **período** são da ação:
- `measure`: `amount_cents`, `quantity`, `recipients` ou nenhuma (ação sem medida tem uma faixa só).
- `per`: `request` (só o pedido atual) ou `day` / `week` / `month` (soma do executado no período + o pedido atual, lida do registro). Com `per: month`, dez pagamentos de R$ 1.000 contam como R$ 10.000.

Exemplo de alçadas de `pay_supplier`:

| Faixa | Nível | Aprova | Mínimo | Informa |
|---|---|---|---|---|
| até R$ 1.000 | faz e informa | — | — | financeiro (resumo diário) |
| até R$ 10.000 | pede aprovação e faz | gerente ou CEO | 1 | financeiro |
| até R$ 100.000 | pede aprovação e faz | CEO | 1 | financeiro, sócios |
| acima | pede aprovação e faz | CEO e sócio | 2 | financeiro, sócios |

**Piso do produto:** em `rules.json`, cada ação pode ter `min_level` (o cliente não configura nada abaixo dele) e o produto tem `never_global` (sempre `never_do`, nenhum cliente libera). Ordem do mais solto ao mais restrito: `do` < `do_and_inform` < `approve_then_do` < `never_do`.

### 1.4 Onde aprovar e onde ser informado (por cliente)

Separação fixa: **o lugar onde se aprova é uma tela autenticada; os canais só chamam a pessoa até lá.**
- A aprovação é um clique numa tela com sessão do aprovador e papel conferido no servidor, que grava a linha `approved`. Nunca vale "SIM" respondido no WhatsApp ou no e-mail, nem link que aprova sozinho: o link só abre a tela.
- O aviso nunca pede ação; se pede, é aprovação.

Cada cliente escolhe as próprias opções. O produto define só quais opções oferece e o padrão.

**Onde aprovar** (o cliente escolhe um; pode mudar por ação):

| Opção | Código | Observação |
|---|---|---|
| Tela Aprovações do produto | `product` | padrão de produto com clientes; fila de pedidos com o que será feito, valor, quem pediu, faixa e prazo |
| Painel interno do dono | `internal` | quando o produto é usado só pela equipe do próprio dono e as decisões já vão para um painel interno; a resposta do painel chama o endpoint de aprovação do produto |
| Sistema do próprio cliente | `external` | quando o cliente aprova no sistema dele (ERP, portal): o produto expõe `POST /governance/approve` autenticado para esse sistema chamar; a conferência de papel continua no servidor do produto |

**Como chamar cada papel** (o cliente escolhe por papel; cada pessoa pode restringir nas configurações dela, dentro do que o cliente liberou):

| Canal | Código | Observação |
|---|---|---|
| Notificação push | `push` | web push do produto |
| Selo na tela | `badge` | contador de pendentes no menu; sempre ligado |
| E-mail | `email` | só resumo + link para a tela |
| WhatsApp | `whatsapp` | só resumo + link |
| Slack / Teams | `slack`, `teams` | webhook do cliente; só resumo + link |

**Lembrete e prazo** (por cliente, pode mudar por ação): lembrete em `remind_hours` (padrão: metade do prazo), pelos mesmos canais; vencido `expire_hours` (padrão 48 h), aplica o `on_expire` da faixa e avisa quem pediu. Nada roda por omissão.

**Onde e quando é informado** (por cliente, por ação ou por papel):

| Quando | Código | Uso |
|---|---|---|
| Na hora | `immediately` | ação relevante isolada (pagamento, mensagem a cliente) |
| Resumo diário | `daily_digest` | volume alto e baixo risco |
| Resumo semanal | `weekly_digest` | rotina |

Onde: os mesmos canais da tabela de chamada (`push`, `email`, `whatsapp`, `slack`, `teams`) mais `product` (tela de atividade).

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
| A3 | Qual o piso (`min_level`) que nenhum cliente pode afrouxar? | mensagem a cliente final: no mínimo pede aprovação |
| A4 | O que nunca acontece, em nenhum cliente (`never_global`)? | apagar dado; cruzar dados de clientes; IA calcular valor |

**B. Alçadas padrão** (para cada ação com medida)

| # | Pergunta | Exemplo de resposta |
|---|---|---|
| B1 | Quais as faixas e o nível de cada uma? | até R$ 1 mil faz e informa; até R$ 10 mil pede aprovação; acima pede aprovação de dois |
| B2 | Em cada faixa, quais papéis aprovam e quantos precisam aprovar? | até R$ 100 mil: CEO, 1; acima: CEO e sócio, 2 |
| B3 | Em cada faixa, quem é informado? | financeiro sempre; sócios acima de R$ 10 mil |
| B4 | Se ninguém aprovar no prazo: nega ou sobe para a faixa seguinte? | sobe |
| B5 | O que fica registrado como prova? | quem pediu, faixa, nível, decisão, aprovadores, hora |

### 1.6 Perguntas da camada cliente (com o admin de cada cliente)

Mesma regra: uma rodada, com o padrão do produto já preenchido. Pode ser feita pelo agente em conversa (o admin confirma) ou pela tela **Governança** do produto (Configurações), que grava a mesma coisa.

| # | Pergunta | Exemplo de resposta |
|---|---|---|
| C1 | Quais ações o cliente usa? (desligar uma = `never_do` para ele) | não usa mensagem por WhatsApp |
| C2 | Os valores das faixas servem? (só dentro do piso) | aprovação a partir de R$ 5 mil, não R$ 1 mil |
| C3 | Quem ocupa cada papel? (pessoas do cliente; no código, papel, nunca nome) | CEO = pessoa A; sócios = pessoas A e B; financeiro = pessoa C |
| C4 | Onde aprova? (`product`, `external`) | na tela do produto |
| C5 | Como chamar cada papel? | CEO por WhatsApp e push; financeiro por e-mail |
| C6 | Onde e quando cada papel é informado, por ação? | pagamentos na hora por push; resto no resumo diário por e-mail |
| C7 | Prazo para aprovar e lembrete? | 24 h, lembrete em 8 h |

Ao gravar, a porta confere cada faixa contra o piso do produto; o que ficar abaixo é recusado na hora, com o motivo.

Regras para as propostas:
- Faixas, valores, aprovadores e canais são decisão do dono do produto ou do cliente. O agente só sugere; nenhuma faixa entra sem a resposta dele.
- Limites, aprovadores e canais são **configuração por cliente**, nunca constante no código. Nada de nome de empresa ou valor fixo no código.
- Dinheiro em centavos (inteiro).
- Na dúvida entre dois níveis, proponha o mais restrito e diga isso na linha.
- Cálculo de valor e escolha da faixa são sempre código determinístico; IA só redige texto.

### 1.7 Saída do onboarding

**Camada produto**, por pull request no repositório do produto:
- `docs/GOVERNANCA.md` — as tabelas finais, legíveis, com a data e quem aprovou.
- `governance/rules.json` no formato do exemplo da seção 1.7 do `SKILL.md`.
- Cada ação vira uma regra numerada, com dono, nas regras do projeto (por exemplo no `CLAUDE.md` ou em `docs/REGRAS.md`), para qualquer agente ou revisor conferir. Ex.: `GOV-PAY-SUPPLIER: faixas por valor somado no mês, piso faz e informa; aprovadores e valores vêm da governance_config do cliente; nunca executa antes das aprovações da faixa`.

**Camada cliente**: uma linha nova em `governance_config`, com `approved_by` = o admin que confirmou, no formato do segundo exemplo da seção 1.7 do `SKILL.md`. Só entra o que muda em relação ao padrão do produto.

Quem ocupa cada papel fica na tabela de usuários/papéis do próprio produto (por tenant), não nesta configuração. Depois de gravar, mostre ao admin um resumo legível da configuração dele (tela Governança ou documento).

## Parte 2 — Implantação: a porta no código

Uma porta só, chamada **imediatamente antes** de cada ação do inventário. Nenhuma ação do `rules.json` pode ser chamada por outro caminho (inclusive as de nível `do`, para ficar no registro).

- **Banco:** a migração aditiva da seção 2.1 do `SKILL.md` (Postgres com RLS): `governance_decisions` (registro de decisões, só inserção) e `governance_config` (configuração por cliente, só inserção; vale a linha mais recente). Os gatilhos `BEFORE TRUNCATE` são proteção; uma checagem automática de "nunca apagar" pode acusá-los por causa da palavra TRUNCATE, e isso é falso positivo. O schema vem de variável de ambiente, nunca fixo. Mudar a configuração de um cliente é sempre uma linha nova.
- **Porta:** o TypeScript da seção 2.2 do `SKILL.md` (`effectiveRule`, `clientChannels`, `gate`) e o exemplo de uso na linha anterior à ação.

Pontos obrigatórios:
- **Idempotência:** `requestId` estável; a mesma ação executada duas vezes é recusada se já há `executed` para o mesmo `requestId`. `openApproval` não duplica o pedido da mesma faixa.
- **Alçada:** as faixas são as do onboarding (produto e cliente); o código só enquadra o pedido numa delas pela medida (somada no período quando `per` não é `request`). A faixa aplicada e o valor medido ficam na linha do registro.
- **Vários aprovadores:** cada aprovação é uma linha `approved` com um aprovador. Contam só pessoas distintas, com um dos papéis da faixa, do mesmo tenant, diferentes de quem pediu. Uma recusa (`rejected`) encerra o pedido.
- **Configuração do cliente:** lida da linha mais recente de `governance_config` do tenant. Gravar config nova passa por `effectiveRule` para cada ação (recusa faixa abaixo do piso, fora de ordem ou sem aprovador). Pedido já aberto continua com a faixa e os aprovadores do momento em que abriu.
- **Faz e informa / informados da faixa:** o aviso sai depois da execução, com o resultado, para cada papel de `inform`, no canal e no momento que o cliente escolheu para aquela ação. Falha no aviso não desfaz a ação: vira linha de registro e alerta.
- **Aprovação:** `awaiting_approval` abre o pedido no `approval.where` do cliente e chama cada papel de `approvers` pelos canais que o cliente definiu para esse papel (ver 1.4).
  - `product`: tela **Aprovações** = pedidos com `awaiting_approval` sem decisão final depois (consulta em `governance_decisions`, sem tabela nova), mostrando faixa, valor e quantas aprovações faltam. Botões Aprovar / Recusar.
  - `internal`: card no painel interno do dono mostrando exatamente o que será feito; a resposta do card chama o endpoint de aprovação do produto.
  - `external`: o sistema do cliente chama o mesmo endpoint, autenticado como o aprovador.
  - Endpoint único `POST /governance/approve` (e `/reject`): exige sessão, confere no servidor que o usuário tem um papel da faixa no mesmo tenant, que não é quem pediu, que ainda não aprovou este pedido e que o pedido ainda está aguardando; grava `approved` (ou `rejected`).
  - E-mail, WhatsApp, Slack e Teams levam só o resumo e o link da tela; o link não aprova.
  - A ação só roda numa nova chamada da porta, que agora encontra as aprovações suficientes.
- **Lembrete e expiração:** uma rotina agendada reenvia o chamado em `remind_hours` e, além de `expire_hours`, aplica o `on_expire` da faixa: `deny` grava `expired` e avisa quem pediu; `escalate` grava `escalated` e abre o pedido para os aprovadores da faixa seguinte (na última faixa, escalar = negar). Nada é apagado e nada roda por omissão.
- **Resumos:** `daily_digest` / `weekly_digest` são lidos do registro (`decision='executed'` no período, por papel informado) por quem monta o resumo, sem fila separada.
- **Hash encadeado:** `hash = sha256(prev_hash + json da linha)` por tenant, calculado no servidor dentro de uma transação com lock por tenant.
- **Agente de IA:** o agente nunca chama o provedor direto; a ferramenta que ele recebe é a função já com a porta. IA pode redigir o texto, não decide valor, faixa nem aprovação.

### Testes que a PR precisa ter

1. Ação sem regra em `rules.json` lança erro.
2. `do` → `allowed`, linha registrada, ninguém informado.
3. `do_and_inform` → `allowed`, executa e informa cada papel da faixa uma vez, **depois** da execução.
4. `approve_then_do` sem aprovação → `awaiting_approval`, pedido aberto, provedor **não** chamado (o mock conta zero chamadas).
5. `approve_then_do` com aprovações suficientes → `allowed`.
6. `never_do` → `denied` mesmo com aprovação registrada; ação de `never_global` ou desligada pelo cliente → `denied`.
7. Alçadas: valor no teto de uma faixa fica nela; um centavo acima cai na seguinte; acima da última faixa com teto cai na faixa sem teto; valor não inteiro lança erro.
8. Período: com `per: month`, a soma do executado no mês + o pedido muda de faixa; executado do mês anterior não conta.
9. Vários aprovadores: com `min_approvals: 2`, uma aprovação → continua aguardando; a mesma pessoa duas vezes conta uma; quem pediu não conta; duas pessoas distintas com papel da faixa → `allowed`.
10. Config do cliente: sem config usa o padrão do produto; com config usa as faixas e os canais dele; config com faixa abaixo do `min_level`, fora de ordem ou `approve_then_do` sem aprovador é recusada ao gravar.
11. Canais por cliente: o cliente A chama o CEO por WhatsApp e o cliente B por e-mail, para a mesma ação; papel sem canal próprio usa o padrão do cliente e depois o do produto.
12. Expiração: `deny` grava `expired`; `escalate` grava `escalated` e abre para os aprovadores da faixa seguinte.
13. Mesmo `requestId` duas vezes → a segunda é recusada.
14. O tenant B não lê decisões nem config do tenant A (RLS).
15. Aprovar sem sessão, com papel fora da faixa, de outro tenant, o próprio pedido ou pedido expirado → recusado.
16. `UPDATE` / `DELETE` em `governance_decisions` e `governance_config` falha.
17. Varredura: o `rg` do inventário 1.1 não acha chamada ao provedor fora de um ponto precedido pela porta.

## Parte 3 — Revisar uma spec ou um pull request

Para qualquer agente ou revisor humano, em cada spec, tarefa ou PR, conferindo contra `governance/rules.json`:
- Toda ação com efeito externo citada na spec existe em `rules.json`? Se não, a spec volta para o onboarding (não inventar a regra na spec).
- A spec usa as alçadas (definidas no onboarding; o código só enquadra o pedido pela medida) em vez de um limite único fixo?
- Faixas, aprovadores, quantidade de aprovações, canais e informados vêm da `governance_config` do cliente com o padrão do produto, não de constante?
- O nível implementado em cada faixa é o do `rules.json` / config? Spec que executa sozinha algo de faixa `approve_then_do` é violação.
- A spec chama a porta antes da ação, trata `awaiting_approval` e `denied` e informa os papéis da faixa depois de executar?
- Valor em centavos, entrada validada com zod, cálculo determinístico?
- Registro e config só de inserção, sem update em histórico?

Cada "não" é uma violação, nomeada pela regra `GOV-*` correspondente.

## Não fazer

- Não escrever regra que o dono não aprovou; o onboarding do produto termina com o ok dele e o do cliente com o ok do admin do cliente.
- Não pôr limite, faixa, nome de empresa, schema, aprovador ou canal fixo no código.
- Não deixar o cliente configurar abaixo do piso do produto.
- Não apagar nem reescrever linhas do registro ou da config; correção é uma linha nova.
- Não ligar envio automático nenhum como parte da implantação: a porta entra com as ações no nível mais restrito aprovado.
