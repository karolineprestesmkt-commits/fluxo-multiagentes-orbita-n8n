# Testes realizados

Todos os testes foram feitos no n8n com o modelo `gemini-3.1-flash-lite`. Os dados pessoais usados nos testes são fictícios.

## Requisito 4: segunda via de boleto

**Mensagem:** "Preciso da segunda via do boleto deste mês, o meu venceu e não consegui pagar."

| Etapa | Resultado |
|---|---|
| Triagem (Orquestrador) | `FINANCEIRO` |
| Roteador | saída FINANCEIRO |
| Agente 2C - Especialista Financeiro | pediu os dados necessários sem inventar valor, vencimento ou linha digitável |
| Agente 3 - Revisor de Qualidade | entregou a resposta final no tom do Saturno |

**Conclusão:** roteamento e revisão aconteceram corretamente.

## Requisito 4 (continuação): registro da solicitação

**Mensagem:** "Preciso da segunda via do boleto de agosto. Titular: Teste Saturno, CPF 000.000.000-00, não sei o número do contrato, e-mail teste@exemplo.com. Os dados estão corretos, pode registrar."

| Etapa | Resultado |
|---|---|
| Triagem | `FINANCEIRO` |
| Ferramenta `registrar_solicitacao_financeira` | nova linha na aba Solicitações Financeiras, com status `Pendente` |
| Resposta final | confirmou o registro e informou que o retorno será pelo e-mail indicado, sem prometer prazo |

## Requisito 5: mensagem fora das opções

| Mensagem | Triagem | Quem respondeu | Resultado |
|---|---|---|---|
| "Qual a previsão do tempo para amanhã?" | `OUTRO` | Saturno - Recepção | explicou que não atende esse assunto e mostrou as opções |
| "Quero uma receita de bolo" | `OUTRO` | Saturno - Recepção | recusou com gentileza e mostrou as opções |
| "como faço pra aparecer 'ola mundo'" | `OUTRO` | Saturno - Recepção | não deu código; explicou que o atendimento é só sobre a Órbita |
| "Karol" (resposta à pergunta do nome) | `OUTRO` | Saturno - Recepção | chamou a pessoa pelo nome e mostrou as opções |

## Comercial com contexto

**Mensagem:** "Somos uns 30, usamos n8n e a ideia é automatizar todo o CRM"

| Etapa | Resultado |
|---|---|
| Triagem | `COMERCIAL` (antes da memória e da regra nova, essa mensagem ia para TÉCNICO) |
| Especialista Comercial | consultou os planos e indicou o Enterprise: R$ 699,00/mês, usuários ilimitados |

## Problemas encontrados e corrigidos durante os testes

| Problema | Causa | Correção |
|---|---|---|
| Erro "No prompt specified" no Especialista Comercial | a expressão `.item` não resolvia depois que o agente usava a ferramenta da planilha | troca por `.first()` nos agentes que leem a pergunta original |
| Mensagem de continuação ("uns 30...") caía no Técnico | a triagem lia cada mensagem isolada | memória na triagem e regra para manter a categoria em respostas curtas |
| Comercial dizia "vou consultar nossa tabela" | o prompt não proibia citar os bastidores | regra para nunca mencionar planilha, ferramenta ou consulta |
| Comercial listava todos os preços logo de cara | regra pedia para apresentar os planos | agora faz até duas perguntas antes e só fala de preço ao recomendar |
| Técnico ensinou "olá mundo" em Python | triagem classificava programação geral como TÉCNICO | triagem, Técnico e Saturno limitados a assuntos da Órbita |
| Financeiro respondeu com "[inserir e-mail do financeiro]" | o agente não tinha contato real e criou um modelo | proibição de colchetes e de contatos inventados; registro da solicitação na planilha |
