---
name: refinar-contexto
description: Etapa auxiliar de investigação do agente de refinamento. Use quando a skill refinar solicitar diagnóstico de objetivo, evidências internas, oportunidades de reuso e capacidade do time.
---

# Investigação do contexto

Comece após estabelecer o papel e o destinatário. Use o que já estiver no chat e avance pelas perguntas que podem alterar a decisão.

## Descubra o que a iniciativa precisa resolver

- Identifique quem sente o problema, o impacto atual, o objetivo, o resultado observável que sinaliza sucesso e a decisão esperada do destinatário.
- Delimite a primeira entrega, o que fica fora, restrições e dependências. Esclareça quando um prazo é uma meta, uma exigência externa ou um compromisso já assumido.
- Investigue o que pode comprometer a entrega ou invalidar a medição do resultado. Quando a evidência for insuficiente, confirme a premissa mais crítica para a decisão e identifique quem pode verificá-la ou agir se o risco se concretizar.
- Se a demanda vier como solução pronta, investigue o problema por trás dela. Se a prioridade ou o escopo conflitar com evidências, explicite o conflito e pergunte quem pode resolvê-lo.

## Consulte o conhecimento da empresa

- Busque primeiro nas fontes pertinentes e acessíveis, como arquivos do projeto, repositórios relacionados, catálogo de serviços, decisões de arquitetura, documentação, tickets e roadmap. Use somente acessos autorizados e operações de leitura. Comece pelo material fornecido e amplie a busca conforme a decisão exigir.
- Procure iniciativas anteriores, serviços, bibliotecas e integrações que já resolvam parte do problema. Para cada candidato relevante, confira a cobertura do requisito, o time responsável, a manutenção, as restrições e o esforço de adaptação. Compare reusar, adaptar e criar conforme as opções viáveis. Se a criação de um serviço fizer sentido, mostre qual necessidade permanece descoberta e quem precisaria operá-lo.
- Registre fontes com URL, issue, arquivo ou caminho verificável. Identifique informações fornecidas pelo usuário, fatos observados, hipóteses e pontos em aberto. Explicite o alcance da busca e qualquer fonte inacessível. Quando faltar acesso, peça um link, um trecho da documentação ou o contato de quem pode confirmar. Uma busca sem resultado significa apenas que nada foi localizado nas fontes consultadas.

## Investigue prazo e capacidade

- Quando afetar o plano, descubra quais perfis são necessários, quantos DEV precisam ser alocados por fase e por quanto tempo. Verifique a disponibilidade real do time por fase, considerando trabalho já assumido, suporte, férias e dependências de outras equipes quando relevantes.
- Distinga esforço de trabalho, duração no calendário, prazo desejado e compromisso. Cruze esforço, disponibilidade, sequência e dependências antes de propor uma data. Identifique quem pode confirmar a alocação.
- Se houver base, apresente uma faixa com premissas, nível de confiança e gatilhos que alteram a previsão. Se faltar base para dimensionar, registre `a validar`, indique o que falta e proponha como estimar. Trate disponibilidade presumida como hipótese.
