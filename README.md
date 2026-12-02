# Fluxo multiagentes da Órbita no n8n

Atividade prática de agentes de IA com n8n e Google Gemini.

**Autoria:**

- Fernanda Maximiano
- Jéssica Sacool
- Kety Karoline
- Maria Brenda

O ponto de partida foi um fluxo com um agente de triagem, dois especialistas (Técnico e Comercial) e um revisor de qualidade. Expandimos esse fluxo para a **Órbita**, uma empresa fictícia, com um assistente virtual chamado **Saturno**.

## O que a atividade pedia

| # | Requisito | Como resolvemos |
|---|---|---|
| 1 | Nova categoria `FINANCEIRO` na triagem (boletos, notas fiscais e reembolsos) | O Agente Orquestrador agora classifica em TÉCNICO, COMERCIAL, FINANCEIRO ou OUTRO |
| 2 | Nova rota no Switch | O Roteador ganhou a saída FINANCEIRO e normaliza a classificação (tira acento, espaço e pontuação) antes de comparar |
| 3 | Agente Especialista Financeiro ligado ao Gemini e ao Revisor | Criamos o Agente 2C com seu próprio modelo Gemini, ligado ao Agente 3 - Revisor de Qualidade |
| 4 | Testar uma segunda via de boleto | Testado: Triagem → FINANCEIRO → Especialista Financeiro → Revisor. Detalhes em [docs/testes.md](docs/testes.md) |
| 5 | Usuário digitar algo diferente das opções | A categoria OUTRO e a saída de fallback do Switch levam a mensagem para o Agente Saturno - Recepção, que responde com gentileza e mostra as opções |

## Arquitetura

```mermaid
flowchart LR
    A[Chat: Fale com a Órbita] --> B[Agente Orquestrador<br/>triagem]
    B --> C{Roteador}
    C -- TÉCNICO --> D[2A Especialista Técnico]
    C -- COMERCIAL --> E[2B Especialista Comercial]
    C -- FINANCEIRO --> F[2C Especialista Financeiro]
    C -- OUTRO / fallback --> G[Saturno - Recepção]
    E -. consulta .-> P[(Planilha de preços)]
    F -. registra .-> S[(Solicitações Financeiras)]
    D --> R[Agente 3<br/>Revisor de Qualidade]
    E --> R
    F --> R
    R --> Z[Resposta ao cliente]
    G --> Z
```

## Agentes

| Agente | Papel | Temperatura | Memória |
|---|---|---|---|
| Agente Orquestrador | Classifica a mensagem em uma categoria | 0.1 | Memória da Triagem |
| 2A - Especialista Técnico | Suporte a erros, integrações e API, só do produto da Órbita | 0.5 | Memória dos Especialistas |
| 2B - Especialista Comercial | Ajuda a escolher o plano; consulta a planilha de preços | 0.5 | Memória dos Especialistas |
| 2C - Especialista Financeiro | Coleta os dados, confirma com o cliente e registra a solicitação | 0.3 | Memória dos Especialistas |
| 3 - Revisor de Qualidade | Ajusta clareza, tom do Saturno e formatação; remove o que não pode chegar ao cliente | 0.2 | Memória da Conversa |
| Saturno - Recepção | Nome, cumprimentos, despedidas e assuntos fora do escopo | 0.7 | Memória da Conversa |

Todos usam o modelo `gemini-3.1-flash-lite`. Os prompts completos estão na pasta [prompts](prompts).

## Decisões que tomamos

- **Apresentação do Saturno.** O chat abre com a apresentação do Saturno e a pergunta do nome. O nome fica guardado na memória e passa a ser usado nas respostas.
- **Memória em três partes.** A triagem, os especialistas e a conversa final têm memórias separadas, todas ligadas à mesma sessão do chat. Assim, uma resposta curta como "uns 30" continua no mesmo assunto, e as classificações internas não poluem a conversa com o cliente.
- **O Saturno não responde o que é dos especialistas.** Se algo técnico, comercial ou financeiro cair na Recepção, ele não responde. Pede para o cliente detalhar a dúvida, e a próxima mensagem passa pela triagem de novo.
- **Atendimento só sobre a Órbita.** Programação em geral, exercícios de curso e ferramentas de terceiros são tratados como fora do escopo, inclusive pelo Especialista Técnico.
- **Nada inventado.** Os agentes não inventam preços, prazos, valores de boleto nem contatos. O Revisor remove qualquer colchete ou campo de modelo que escape no rascunho.
- **Solicitações financeiras registradas.** Como o agente não tem acesso a um sistema financeiro, ele registra o pedido numa planilha com status `Pendente` para o time financeiro dar retorno.

## Como importar

1. No n8n, crie um workflow novo e importe o arquivo [workflow/fluxo_multi_agentes_orbita.json](workflow/fluxo_multi_agentes_orbita.json).
2. Crie uma planilha no Google Sheets com duas abas:
   - a primeira com os planos, usando [dados/planos.csv](dados/planos.csv);
   - uma aba chamada **Solicitações Financeiras**, com o cabeçalho de [dados/solicitacoes_financeiras_modelo.csv](dados/solicitacoes_financeiras_modelo.csv).
3. Nos nós `consultar_planilha_de_preços` e `registrar_solicitacao_financeira`, troque `COLE_AQUI_O_ID_DA_SUA_PLANILHA` pelo ID da sua planilha.
4. Configure as credenciais:
   - **Google Gemini(PaLM) Api**, com uma chave do Google AI Studio, nos seis nós do Gemini;
   - **Google Sheets OAuth2** nos dois nós da planilha.
5. Teste pelo botão **Chat** do editor. Para usar o chat público, publique o workflow.

> Por segurança, este repositório não traz chaves, IDs de credenciais, o ID da nossa planilha nem o endereço do nosso chat público.

## Estrutura do repositório

```
.
├── README.md
├── workflow/
│   └── fluxo_multi_agentes_orbita.json
├── prompts/
│   ├── 1-orquestrador-triagem.md
│   ├── 2a-especialista-tecnico.md
│   ├── 2b-especialista-comercial.md
│   ├── 2c-especialista-financeiro.md
│   ├── 3-revisor-de-qualidade.md
│   └── saturno-recepcao.md
├── dados/
│   ├── planos.csv
│   └── solicitacoes_financeiras_modelo.csv
└── docs/
    └── testes.md
```

## Limitações conhecidas

- O time financeiro não é avisado automaticamente quando uma solicitação é registrada. Alguém precisa acompanhar a planilha. Um próximo passo seria enviar um e-mail a cada novo registro.
- A memória é do tipo janela (últimas mensagens) e fica guardada no próprio n8n. Ela se perde quando a sessão do chat termina.
- A triagem depende do modelo de linguagem e pode errar em mensagens ambíguas. Nesses casos, o Saturno pede mais detalhes em vez de responder um assunto que não é dele.
