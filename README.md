# Agente de refinamento

Refine iniciativas de produto e engenharia em uma conversa no Codex ou no Claude Code. O agente começa confirmando **qual papel deve assumir** e **quem vai receber o artefato**. Depois, faz perguntas em rodadas, consulta fontes acessíveis e produz um documento em Markdown para a decisão esperada.

| Papel → destinatário | O que sai da conversa |
| --- | --- |
| DEV → PM ou PO | Micro refinamento em linguagem de produto, com regras, fluxos, exceções e critérios de aceite. |
| DEV → TM/EM | Micro refinamento técnico, com componentes, contratos, dados, testes e entrega quando aplicáveis. |
| TM/EM → PM ou PO | Roadmap macro com fases, marcos, riscos, dependências, prazo e capacidade do time. |

PO é Product Owner, PM é Product Manager, TM/EM é Tech Manager ou Engineering Manager, e DEV é pessoa desenvolvedora. Outras combinações usam a decisão esperada para escolher entre macro e micro.

## Instalação

Baixe ou clone este repositório. Na raiz do checkout, escolha um destino e copie as três skills. Para instalar em outro projeto, use o caminho absoluto desse projeto no destino.

```sh
# Codex · todos os projetos
destino="$HOME/.agents/skills"
# Codex · um projeto: destino="/caminho/do/projeto/.agents/skills"
# Claude Code · todos os projetos: destino="$HOME/.claude/skills"
# Claude Code · um projeto: destino="/caminho/do/projeto/.claude/skills"

mkdir -p "$destino" && cp -R skills/refinar skills/refinar-contexto skills/refinar-artefato "$destino/"
```

Repita a cópia para cada ferramenta que quiser usar. Para atualizar, copie novamente a partir do checkout atualizado. Abra uma nova conversa no projeto a refinar. [Skills no Codex](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills) · [Skills no Claude Code](https://code.claude.com/docs/en/skills#choose-where-skills-load)

## Uso

- **Codex** use `$refinar` no prompt.
- **Claude Code** use `/refinar` no prompt.

Comece só com o comando para receber as duas perguntas iniciais. Se já souber as respostas, avance com algo como `Atue como TM/EM e refine para um PM a implantação de alertas para falhas na conciliação de pagamentos.`

Para usar em um chat sem suporte a skills, anexe ou cole os três arquivos `SKILL.md` na mesma conversa e peça que siga `refinar` como instrução principal.

## Fontes e estimativas

As skills usam arquivos, repositórios, tickets, roadmap e documentação disponíveis na sessão. A instalação contém apenas instruções e depende das permissões e conexões do usuário para consultar fontes internas. Quando faltar acesso, compartilhe um link acessível, um trecho ou a pessoa que pode confirmar o contexto.

O agente investiga serviços e iniciativas existentes antes de propor novos serviços. Para prazo e capacidade, distingue esforço, disponibilidade confirmada, prazo desejado e compromisso. Quando a evidência for insuficiente, registra `a validar` e explica o que precisa ser confirmado.

## Skills do pacote

- [refinar](skills/refinar/SKILL.md) conduz a conversa e chama as próximas etapas.
- [refinar-contexto](skills/refinar-contexto/SKILL.md) investiga objetivo, fontes, reuso, prazo e capacidade.
- [refinar-artefato](skills/refinar-artefato/SKILL.md) adapta o documento ao destinatário e à decisão.
