---
name: ai-forge-security-audit
description: Auditar defensivamente aplicações e APIs a partir do código e das evidências locais. Inventariar endpoints, revisar controles de acesso, injeção e consumo de recursos e priorizar achados verificáveis. Não usar para pentest ativo, teste de carga ou uma revisão geral de estilo.
---

# Auditoria defensiva de aplicações (experimental)

Ao receber apenas o nome da skill ou “audite o projeto”, comece pelo workspace autorizado. Entregue cobertura e achados; uma auditoria não autoriza corrigir, publicar, acessar produção ou sondar serviços. Use código, documentação, esquemas e testes locais conhecidos. Exclua arquivos de ambiente, credenciais e material privado antes das buscas; nunca leia valores do ambiente ou colete dados reais. Não gere payloads, exploits, tráfego de ataque ou carga. Use testes de contrato locais com dados sintéticos; sem ambiente seguro, faça revisão estática e declare o limite.

## Inventário antes de aprofundar

1. Identifique stack, componentes e pontos de entrada pelos registros de rotas, módulos montados e contratos. Reconcilie especificação e implementação, incluindo verbos, prefixos, middleware herdado e exceções por handler. Para GraphQL, considere os resolvers; inclua consumidores assíncronos quando produzirem efeitos da operação. Em frontend isolado, separe caminhos de navegação das APIs chamadas; não presuma acesso ao backend.
2. Para cada operação, registre método/caminho, política esperada (pública por intenção, restrita ou desconhecida), origem da regra, controle observado e estado da revisão. Distinga rota registrada no código de exposição em produção. Agrupe apenas operações com a mesma política e liste os membros. Informe cobertura (inventariadas, aprofundadas, pendentes) e limites de registro dinâmico.
3. Priorize pelo dado, privilégio e efeito: administração, operações entre empresas, exportações, uploads, pagamentos e trabalho caro. Siga o caminho até leitura, escrita, arquivo ou fila. Uma página administrativa que responde 200 pode ser só a estrutura da interface; confira o controle da operação e dos dados.
4. Para as regras de maior impacto, procure casos de permissão e negação nos testes. Compare visitante, usuário sem o papel necessário, titular autorizado e titular de outra empresa, conforme o domínio. Confira a resposta **e o efeito**: nenhum arquivo, evento, job ou alteração deve nascer de uma operação negada. Só declare teste executado quando houver resultado observado.

## Perguntas por controle

| Tema | Evidência a procurar |
|---|---|
| Autorização | A API aplica sessão, papel, titularidade e empresa corretos em detalhe, lista, alteração, download e exportação? A identidade usada na consulta vem do contexto confiável? |
| Sessão e conta | Expiração, logout, remoção de membro e rebaixamento de papel respeitam o prazo de revogação definido? Recuperação e convite são temporários, de uso único e vinculados à conta, empresa e finalidade corretas? |
| Entrada, campos e injeção | Siga valores externos até a operação final. Em SQL, procure parâmetros para valores e seleção fechada para identificadores e ordenação. Verifique APIs estruturadas para comandos e consultas. SQL bruto ou uso de ORM, por si só, não determina o resultado. Confira campos graváveis, dados retornados e validação no servidor. |
| Recursos e disponibilidade | Há limites para upload, página, tempo, concorrência, filas e custo por usuário/empresa? Confira onde são aplicados antes do trabalho caro. Registre controles de CDN/gateway indisponíveis como não verificados. Revisão de limites não comprova resistência a DDoS. |
| Arquivos | A política acompanha o anexo até download ou link temporário? Validade, isolamento, tipo, tamanho e retenção fazem sentido para o dado? |
| Negócio e integrações | Confira transições permitidas, idempotência, concorrência e atomicidade. A autenticidade do webhook é validada antes do efeito? Evento repetido gera apenas um resultado? |
| Navegador | Confira codificação ou sanitização adequada ao contexto de saída, operações que inserem HTML e proteção CSRF onde o navegador envia autenticação automaticamente. |
| Erros e auditoria | Inspecione caminhos de erro, esquemas de log e testes com dados sintéticos. Erros públicos não devem revelar detalhes internos; mudanças administrativas precisam de ator, recurso e resultado, sem dados sensíveis. |
| Dependências e CI | Use manifestos, versões travadas e avisos confiáveis já disponíveis. Distinga presença, alcance e impacto. Confira escopo das permissões e isolamento de contribuições externas sem consultar segredos. |

## Relatório

Abra com os riscos que exigem decisão. Anexe mapa de cobertura e lacunas. Classifique cada conclusão: **falha sustentada**, **controle verificado no recorte**, **indício a confirmar** ou **não verificado**. Identifique se a fonte é código, contrato ou teste executado. Para cada falha: regra esperada, localização, evidência sem dados privados, impacto e pré-condições, prioridade justificada, menor correção e critério de reteste. Ausência de teste não prova falha. Não atribua conformidade global a uma amostra.

Exemplo fictício: na exportação de faturas, o contrato limita o resultado à empresa ativa. O handler protege a sessão, mas a consulta seleciona só por período. Se a política do banco não estiver disponível, reporte o filtro ausente como fato e a exposição entre empresas como indício. Reteste de contrato: o administrador de A recebe só registros sintéticos de A; visitante e membro sem permissão não recebem arquivo nem iniciam job. Se não houver backend neste checkout, registre a API como não verificada e indique o componente necessário.

Referências por necessidade: [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) para requisitos; [OWASP API Security Top 10](https://owasp.org/API-Security/) para priorizar riscos; [Threat Modeling](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html) para fronteiras de confiança; [Cheat Sheet Series](https://cheatsheetseries.owasp.org/) para correções. Registre versão e identificador quando citar um requisito específico.
