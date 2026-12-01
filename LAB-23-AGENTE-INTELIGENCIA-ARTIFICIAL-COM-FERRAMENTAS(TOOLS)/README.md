LAB23 — Agente de Inteligência Artificial com Ferramentas (Tools)

1. Cenário de negócio

Imagine uma empresa cuja equipe comercial e operacional precisa responder diariamente a solicitações que envolvem cálculos, consultas de informações externas e dados de data e horário.

Embora sejam tarefas relativamente simples, elas exigem que os profissionais alternem entre diferentes ferramentas, realizem consultas manuais e consolidem informações antes de responder.

Esse processo consome tempo e fragmenta a rotina operacional.

A proposta deste projeto é demonstrar como um agente de Inteligência Artificial pode interpretar uma solicitação, decidir quais ferramentas utilizar e executar as operações necessárias de maneira coordenada.

2. Objetivo da solução

Desenvolver um agente de IA capaz de receber solicitações em linguagem natural, identificar a necessidade apresentada, selecionar ferramentas específicas e consolidar os resultados em uma resposta organizada.

O objetivo é demonstrar uma arquitetura que pode servir de base para assistentes operacionais inteligentes em empresas.

3. Como funciona

O workflow recebe uma solicitação por meio de um disparo manual e encaminha o conteúdo ao Agente Inteligente.

A partir das instruções de sistema, o agente interpreta a demanda e decide quais ferramentas precisa acionar.

Ferramentas disponíveis

- Calculator: executa operações matemáticas, como multiplicações, somas, divisões e cálculos percentuais.
- HTTP Request Tool: consulta informações de países por meio da API pública Countries.dev, incluindo capital, moeda e população.
- Date & Time Tool: obtém informações atuais de data e horário, considerando o fuso de São Paulo.

O modelo de linguagem coordena o processo e o agente apresenta os resultados de forma organizada.

4. Exemplo de aplicação

Uma solicitação pode reunir diferentes necessidades operacionais:

- Consultar a capital, a moeda e a população de um país.
- Obter a data e o horário atuais de São Paulo.
- Calcular o valor total de um conjunto de produtos a partir da quantidade e do preço unitário.

Em vez de realizar cada tarefa separadamente, o usuário envia uma única solicitação ao agente.

O agente identifica as necessidades e aciona as ferramentas correspondentes.

5. Tecnologias utilizadas

- n8n
- AI Agent
- OpenRouter
- Modelo de linguagem "openrouter/free"
- Calculator Tool
- HTTP Request Tool
- Date & Time Tool
- API pública Countries.dev

6. Validação prática

O workflow foi submetido a um teste integrado com três demandas simultâneas.

Resultados observados:

- Consulta de informações do Brasil: capital, moeda e população.
- Consulta de data e horário de São Paulo.
- Cálculo de 15 unidades de um produto com preço unitário de R$ 38,90.

Resultado matemático: R$ 583,50.

A execução confirmou o acionamento do agente, do modelo de linguagem e das três ferramentas conectadas.

7. Aplicações empresariais e possibilidades de expansão

A arquitetura apresentada pode servir como ponto de partida para soluções como:

- Assistentes internos para equipes comerciais e operacionais.
- Consultas automatizadas a APIs corporativas.
- Apoio a cálculos e verificações operacionais.
- Agentes capazes de coordenar múltiplas ferramentas.
- Integrações futuras com CRM, ERP, bancos de dados e canais de atendimento.

Essas integrações representam possibilidades de evolução, não funcionalidades já implementadas neste laboratório.

8. Aprendizados técnicos

O LAB23 demonstra um passo importante na construção de soluções com IA: sair de um modelo que apenas responde perguntas e avançar para um agente capaz de utilizar ferramentas externas para executar tarefas.

O foco não está somente na geração de texto, mas na interpretação da demanda, na escolha dos recursos adequados e na coordenação das operações.

---

Projeto: Laboratório 23 — Agente de IA com Ferramentas (Tools)
Desenvolvimento: Jaime Elias Filho
Plataforma: n8n
