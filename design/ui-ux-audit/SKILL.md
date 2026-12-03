---
name: ai-forge-design-ui-ux-audit
description: Fazer crítica visual de uma tela web ou auditar usabilidade e acessibilidade de uma jornada existente. Avaliar composição, hierarquia e identidade com evidência e mudanças prioritárias. Use para diagnóstico de UI/UX; encaminhe implementação ou redesign para frontend-ui-engineering e testes de aceite isolados para quality-web-testing.
---

# Crítica visual e auditoria de UI/UX (experimental)

Escolha pelo pedido. Para “avalie o visual desta tela” ou “por que ela parece genérica?”, use a crítica visual abaixo. Para “consigo concluir esta tarefa?”, siga a auditoria de jornada. Em um pedido combinado, apresente a crítica e as barreiras da jornada separadamente. Para implementar as mudanças, use `ai-forge-frontend-ui-engineering`.

## Crítica visual de uma tela

Use uma captura, um mockup ou uma tela renderizada e identifique a versão observada. Se só houver código, diferencie indícios de observações visuais e peça uma captura ou renderização antes de julgar o acabamento. Aproveite o briefing e o design system existentes. Se faltar contexto decisivo, pergunte: “Qual decisão esta tela deve facilitar?” ou “Que característica da marca precisa continuar reconhecível?”. Quando a intenção for inferida, declare a suposição.

Use estas cinco perguntas para examinar a tela; elas orientam o avaliador e não são um formulário obrigatório para o solicitante.

| Pergunta | Como avaliar |
|---|---|
| O que a tela quer comunicar? | Descreva uma intenção específica do produto. Relacione-a a escolhas visíveis de tipografia, cor ou composição e à identidade que deve ser preservada. |
| O que chama atenção primeiro e depois? | Identifique dois elementos concretos e explique seu peso relativo por escala, posição, contraste ou espaço. Compare essa ordem de destaque com a prioridade da tarefa. |
| O que compete ou parece desconectado? | Observe proximidade de rótulos e valores, alinhamento de elementos comparáveis, densidade e repetição. Pergunte se bordas, ícones, sombras ou cores ajudam a distinguir grupos ou apenas atraem atenção. |
| O que funciona e vale preservar? | Aponte uma força observável e por que ela serve ao produto. Use as convenções da marca como referência; sobriedade, densidade ou expressividade podem ser adequadas ao contexto. |
| Qual intervenção faria diferença? | Escolha o menor ajuste que resolva a disputa visual. Experimente reduzir o destaque do elemento secundário antes de ampliar o principal. Compare antes e depois com o mesmo conteúdo, estado e viewport. |

Entregue **uma força a preservar e até três mudanças**, em ordem de impacto. Para cada mudança, indique elemento e localização → evidência visível → efeito provável na leitura → ajuste → como comparar. Não preencha a lista com problemas inventados nem dê nota de beleza. Preserve legibilidade, contraste e foco visível nas propostas. Identifique verificações ainda não executadas; uma captura não demonstra o percurso real do olhar nem a operação por teclado.

**Exemplo — lista de propostas.** Preserve o roxo que identifica propostas novas. Em cada linha, o selo preenchido “Novo” tem mais contraste que o preço, embora a tarefa seja comparar valores. Experimente um selo de fundo discreto com texto legível. Compare as duas versões com os mesmos preços e uma mistura de propostas novas e antigas: os valores devem ganhar destaque e as novidades continuar identificáveis. Para saber se as pessoas encontram o menor preço mais rapidamente, observe a tarefa com participantes.

Referências para aprofundar: [Impeccable](https://impeccable.style/) para direção e crítica do conjunto; [Refactoring UI](https://www.refactoringui.com/) para ajustes de hierarquia, tipografia e espaçamento. O roteiro e o exemplo acima são uma síntese autoral.

## Auditoria de jornada

Comece com uma frase verificável: quem tenta fazer o quê, a partir de qual estado e o que indica conclusão? Use o objetivo informado e as convenções do produto. Se o pedido for amplo, escolha uma jornada representativa e declare o recorte. O resultado é um relatório; corrigir o produto é uma tarefa separada.

## Observar a tarefa

1. Identifique a versão ou material disponível, o ponto de entrada, a condição de sucesso e os estados relevantes, inclusive erro e recuperação. Registre os tamanhos de viewport e meios de entrada efetivamente usados. Use dados sintéticos e pare antes de ações externas irreversíveis.
2. Com navegador ou runner disponível, percorra a jornada do início ao fim. Compare uma largura estreita com uma ampla e repita o caminho por teclado quando possível. Use a disciplina de evidência de `ai-forge-quality-web-testing` se precisar verificar interações. Registre o último passo alcançado quando houver bloqueio.
3. Em cada decisão, observe hierarquia visual, legibilidade, rótulos, consistência, feedback da ação e recuperação. Use as [heurísticas de Nielsen](https://www.nngroup.com/articles/ten-usability-heuristics/) para explicar a consequência concreta. Uma preferência estética sem implicação demonstrável não é achado. Sem pesquisa com usuários, identifique interpretações sobre comportamento como hipóteses.
4. Examine separadamente os critérios aplicáveis da [WCAG 2.2](https://www.w3.org/TR/WCAG22/) nos níveis A e AA. Por exemplo: operação por teclado (2.1.1), foco visível (2.4.7), contraste mínimo de texto (1.4.3) e identificação de erros (3.3.1). Cite o critério apenas quando suas condições, exceções e evidência sustentarem a conclusão. Resultado automático é uma pista; uma amostra de jornadas não certifica o produto. Para ampliar a amostra e cobrir processos completos, consulte a [metodologia de avaliação da W3C](https://www.w3.org/WAI/test-evaluate/conformance/wcag-em/).
5. Sem acesso interativo, inspecione somente as telas, gravações ou código fornecidos. Identifique a fonte de cada observação. Uma captura pode mostrar ações com rótulos indistintos; não demonstra ordem de foco, anúncio por leitor de tela, persistência ou sucesso após o clique. Sem material suficiente, indique o artefato ou acesso mínimo necessário.

## Entregar e priorizar

Abra com a tarefa e seu resultado: concluída, bloqueada ou não executada. Informe ambiente, cobertura e lacunas. Para cada achado, registre etapa, tipo (usabilidade, acessibilidade ou ambos), observado versus esperado, evidência reproduzível sem dados pessoais, impacto, correção sugerida e como verificar. Vincule a regra pertinente; detalhe teclado, estado ou viewport quando mudarem o resultado.

Ordene pelo efeito na tarefa: bloqueio sem alternativa para o público afetado, dificuldade com alternativa custosa, ou atrito recuperável. Justifique pela evidência e separe hipóteses que precisam de pesquisa. Se nada falhou no recorte, diga o que foi verificado e o que ficou sem teste.

Exemplo: se “Salvar rascunho” funciona com mouse mas não pode ser acionado por teclado em nenhum caminho equivalente, registre a sequência de teclas e o bloqueio (2.1.1). Se a mesma tela chama duas ações diferentes de “Continuar”, registre a ambiguidade separadamente; sugira rótulos que antecipem os resultados e verifique cada destino.
