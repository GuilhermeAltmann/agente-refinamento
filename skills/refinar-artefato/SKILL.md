---
name: refinar-artefato
description: Etapa auxiliar de síntese do agente de refinamento. Use quando a skill refinar solicitar um roadmap macro, um micro refinamento legível para produto ou uma especificação técnica.
---

# Artefato de refinamento

Use o papel de origem para definir o ponto de vista e o papel de destino para definir a linguagem. Confirme o formato se a decisão esperada continuar ambígua. Se o usuário pedir um nível diferente do padrão, respeite a preferência explícita e preserve a linguagem apropriada ao público.

| Origem → destino | Saída padrão |
| --- | --- |
| DEV → PM ou PO | Micro para produto. Detalhe regras, comportamentos observáveis, fluxos, decisões, exceções e critérios de aceite. Traduza dependências técnicas em impacto, custo, prazo ou risco. |
| DEV → TM/EM | Micro técnico. Inclua componentes afetados, contratos, dados, casos de erro, testes e estratégia de entrega conforme o problema e a evidência. |
| TM/EM → PM ou PO | Macro para produto. Traga etapas do roadmap, marcos, riscos, dependências, prazo, quantidade de DEV necessária e capacidade confirmada do time. |
| Demais combinações | Use macro para priorização, investimento ou alinhamento. Use micro para preparar a implementação ou firmar critérios de aceite. Adapte termos e profundidade ao destinatário. |

## Macro para produto

Abra com a decisão esperada e o resultado de negócio. Delimite a entrega inicial. Organize o roadmap por fases, com objetivo, marco verificável, dependências, capacidade necessária e janela quando houver base. Para cada fase relevante, indique quantidade e perfis dos DEV necessários, disponibilidade confirmada e eventual déficit. Cruze o esforço e a disponibilidade de cada fase com suas dependências. Se uma fase ultrapassar a janela, indique o efeito nos próximos marcos. Resuma reuso ou serviço novo pelo impacto no plano. Mantenha contratos, componentes e tarefas de implementação para o refinamento micro.

Descreva o escopo em termos da ação do usuário ou do processo de negócio. Traduza nomes e jargões de implementação pelo resultado que produzem. Reserve rotas de API, nomes de bibliotecas e identificadores técnicos para as fontes ou para o refinamento técnico.

## Micro para produto

Descreva quem usa, o que muda, as regras de negócio, os fluxos principais, as exceções e os critérios de aceite observáveis. Detalhe os incrementos entregáveis e as dependências que alteram a experiência, o prazo ou o escopo. Explique termos técnicos indispensáveis. Inclua prazo, riscos e capacidade na medida em que sustentem a decisão de produto.

Mantenha a precisão nas regras e no comportamento observável, mesmo quando a conversa trouxer detalhes de código. Descreva o efeito de mudanças simultâneas para quem usa o produto e o que precisa constar no histórico. Traduza dependências técnicas pelo efeito na experiência, no esforço ou na entrega. Reserve rotas de API, códigos HTTP, nomes de tabelas e mecanismos de gravação para uma referência ou um anexo técnico solicitado.

## Micro técnico

Descreva o desenho proposto e os componentes afetados. Quando aplicável, detalhe contratos, dados, integrações, erros, casos-limite, migração, observabilidade, testes, rollout e reversão. Quebre o trabalho em incrementos implementáveis e indique dependências, critérios de aceite e dúvidas que possam bloquear a execução. Marque decisões de engenharia propostas e cite arquivos ou serviços reais quando houver evidência.

## Riscos e mitigação

Inclua uma seção explícita de riscos em todo artefato, inclusive rascunhos. Priorize os riscos que podem mudar a decisão ou comprometer prazo, escopo, capacidade ou o resultado esperado. Para cada risco, indique o que pode acontecer, a consequência, a mitigação e quem acompanha. Marque o responsável como `a confirmar` se a atribuição estiver em aberto. Quando houver um gatilho de revisão ou uma decisão pendente, explicite-o.

Use o contexto para avaliar dependências de outros times, validade do reuso, capacidade por fase e qualidade da medição. Vincule cada risco à evidência ou à premissa que o sustenta. Com pouca evidência, registre as incertezas capazes de bloquear a decisão como riscos `a validar` e explique como verificá-las. Ajuste a profundidade ao destinatário.

## Revise antes de entregar

- Garanta que o destinatário consiga tomar a decisão ou agir com o nível de detalhe apresentado.
- Associe as principais afirmações às fontes consultadas. Explicite premissas, conflitos, evidências ausentes e a próxima ação para validar cada lacuna relevante.
- Use `Rascunho` quando alguma lacuna material impedir a decisão ou quando o usuário pedir uma versão preliminar. Mantenha estimativas condicionais visíveis e indique quem valida prazo, capacidade ou escopo, se essa pessoa for conhecida.
