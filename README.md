# governance-agent — a Claude Code skill

Defines and builds the approval rules of a product or AI agent: which actions that affect the outside world (sending, charging, paying, publishing, deleting, calling a paid service) need a gate, at which approval bands, who approves, who is informed, and how to prove the rule was checked before the action. Works in English and Portuguese.

It has three parts:
- **Onboarding in two layers.** Product: the actions, the default approval bands and the floor no client can loosen. Client: their own bands, approvers, where they approve and where they get notified.
- **The gate in the code.** A single TypeScript gate called right before each action, 4 levels (do / do and inform / approve then do / never do), bands by amount or quantity summed over a period, required approvers and a minimum number of them, approved requests that can't be changed afterwards, escalation on timeout, an insert-only decision log with a chained hash, an insert-only client config, and the list of 20 tests the pull request must include.
- **Spec and pull request review.** A checklist any agent or reviewer can use to check a spec or PR against the rules.

> 🇧🇷 Em português: define e implanta as regras de aprovação de um produto ou agente de IA (o que precisa de porta, em quais alçadas, quem aprova, quem é informado) e a porta no código. Instruções abaixo, em "Como usar".

**Requirements:** Claude Code installed and signed in. The example code uses TypeScript with zod, and a Postgres migration written for Supabase (with the change for plain Postgres noted in it); with another stack, Claude adapts it.

## How to use

1. Download and unzip the package (on GitHub: green **Code** button → **Download ZIP**), then copy the `governance-agent` folder (with `SKILL.md`, `guia-pt.md` and a copy of the `LICENSE`) to:
   - `~/.claude/skills/` to use it in any project (on Windows: `C:\Users\<your user>\.claude\skills\`; create the folder if it doesn't exist); or
   - `.claude/skills/` inside your project folder, to use it only there.

   On Mac, the `.claude` folder is hidden: in Finder press `Cmd+Shift+.` to show it, or run `mkdir -p ~/.claude/skills` in Terminal.
2. Open Claude Code in your project folder (if it was already open, close it and open it again).
3. Ask, for example: *"Set up the governance rules for this product: who approves payments and messages to customers?"*
   Or call it directly: `/governance-agent`.
4. Claude scans the code, proposes the actions and bands, and you only correct. At the end you'll have `docs/GOVERNANCE.md`, `governance/rules.json` and a `GOV-*` rule per action in your project's rules, ready to ask: *"Implement the gate following the governance rules."*

## Como usar (português)

**Requisito:** Claude Code instalado e com login feito. O código de exemplo usa TypeScript com zod e uma migração Postgres escrita para Supabase (com a troca para Postgres puro indicada nela); em outra stack, o Claude adapta.

1. Baixe e descompacte o pacote (no GitHub: botão verde **Code** → **Download ZIP**) e copie a pasta `governance-agent` (com o `SKILL.md`, o `guia-pt.md` e uma cópia do `LICENSE`) para:
   - `~/.claude/skills/` para usar em qualquer projeto (no Windows: `C:\Users\<seu usuário>\.claude\skills\`; crie a pasta se não existir); ou
   - `.claude/skills/` dentro da pasta do seu projeto, para usar só nele.

   No Mac a pasta `.claude` fica oculta: no Finder aperte `Cmd+Shift+.` para mostrá-la, ou rode `mkdir -p ~/.claude/skills` no Terminal.
2. Abra o Claude Code na pasta do projeto (se já estava aberto, feche e abra de novo).
3. Peça, por exemplo: *"Define as regras de governança deste produto: quem aprova pagamentos e mensagens para clientes?"*
   Ou chame direto: `/governance-agent`.
4. O Claude varre o código, propõe as ações e as alçadas, e você só corrige. No final você terá `docs/GOVERNANCA.md`, `governance/rules.json` e uma regra `GOV-*` por ação nas regras do seu projeto, prontos para pedir: *"Implante a porta seguindo as regras de governança."*

## License

You may use this skill, including in your own or your company's commercial projects, and modify it for your own use or your company's internal use. You may not sell, resell, sublicense, rent, give away, redistribute or publish it, original or modified, alone or in a bundle, in any marketplace, store, repository, website or other channel. The documents and code you produce with it are yours. Provided as is, without warranty. Full terms in [LICENSE](LICENSE).

**Licença (resumo em português):** você pode usar a skill, inclusive em projetos comerciais seus ou da sua empresa, e modificá-la para uso próprio ou uso interno da sua empresa. Não pode vender, revender, sublicenciar, alugar, dar, redistribuir nem publicar a skill (original ou modificada), sozinha ou em pacote, em nenhum marketplace, loja, repositório, site ou outro canal. Os documentos e o código que você produzir com ela são seus. Sem garantia. Termos completos (em inglês) em [LICENSE](LICENSE).

## Support / Suporte

Questions or problems: leandro@veriddan.com

Dúvidas ou problemas: leandro@veriddan.com
