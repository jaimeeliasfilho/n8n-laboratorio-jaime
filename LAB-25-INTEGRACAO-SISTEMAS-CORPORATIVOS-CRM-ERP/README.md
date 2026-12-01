LAB25 — Integração entre Sistemas Corporativos (CRM → ERP)

Visão geral

Este projeto demonstra a integração automatizada entre dois sistemas corporativos: um CRM simulado e um ERP representado por um banco de dados PostgreSQL.

A solução utiliza o n8n como camada de integração, automatizando a consulta, padronização, persistência e atualização de dados de clientes.

O objetivo é demonstrar como reduzir tarefas manuais, evitar cadastros duplicados e manter informações sincronizadas entre sistemas distintos.

Problema de negócio

Em muitas empresas, CRM e ERP operam de maneira independente.

Essa separação pode gerar:

- Retrabalho no cadastro de clientes.
- Informações divergentes entre sistemas.
- Registros duplicados.
- Falta de rastreabilidade das atualizações.
- Dependência de processos manuais.

Solução desenvolvida

Foi construído um workflow no n8n que recebe uma solicitação de sincronização, consulta os dados do cliente em uma API externa, padroniza as informações e realiza a gravação no PostgreSQL.

A operação de UPSERT permite inserir novos clientes ou atualizar registros existentes, utilizando o identificador "crm_id" como chave de correspondência.

Um trigger no PostgreSQL atualiza automaticamente o campo "sincronizado_em" sempre que um registro é modificado.

Arquitetura do workflow

Webhook (POST)
     |
     v
Consulta CRM
(DummyJSON API)
     |
     v
Padronização dos dados
     |
     v
PostgreSQL
(INSERT / UPDATE)
     |
     v
Resposta HTTP

Tecnologias utilizadas

- n8n: orquestração e automação dos processos.
- HTTP Request: comunicação com API REST.
- Webhook: recebimento de solicitações externas.
- DummyJSON API: simulação da origem dos dados do CRM.
- PostgreSQL: persistência e atualização dos registros.
- Neon: infraestrutura PostgreSQL em nuvem.
- SQL / PLpgSQL: criação de tabela, função e trigger.

Estrutura dos dados

A tabela "lab25_clientes" possui os seguintes campos:

Campo| Descrição
id| Identificador interno
crm_id| Identificador do cliente no CRM
cliente_nome| Nome completo
email| E-mail
telefone| Telefone
empresa| Empresa do cliente
cargo| Cargo profissional
cidade| Cidade
estado| Estado
pais| País
sincronizado_em| Data e hora da última sincronização

Fluxo de execução

1. O Webhook recebe uma requisição HTTP POST.
2. O n8n identifica o "crm_user_id".
3. O HTTP Request consulta o cliente na API DummyJSON.
4. O nó de padronização organiza os dados recebidos.
5. O PostgreSQL executa a operação UPSERT utilizando "crm_id".
6. O trigger atualiza automaticamente a data e hora da modificação.
7. O Webhook devolve uma resposta JSON confirmando a sincronização.

Exemplo de requisição

Método: POST

Payload:

{
  "crm_user_id": 1,
  "origem": "crm"
}

Resposta esperada:

{
  "sucesso": true,
  "mensagem": "Cliente sincronizado com sucesso no ERP",
  "crm_id": 1,
  "cliente_nome": "Emily Johnson"
}

Testes realizados

Cenário| Resultado
Primeira sincronização do cliente| Aprovado
Atualização de registro existente| Aprovado
Prevenção de duplicidade| Aprovado
Atualização automática do timestamp| Aprovado
Resposta do Webhook| Aprovado

Evidências dos testes

- Cliente sincronizado com sucesso no PostgreSQL.
- Registro existente atualizado sem gerar duplicidade.
- Consulta SQL confirmou apenas um registro para "crm_id = 1".
- Trigger PostgreSQL validado diretamente e durante uma nova sincronização pelo n8n.
- Campo "sincronizado_em" atualizado automaticamente.

Resultado alcançado

O laboratório demonstra uma integração funcional entre sistemas corporativos, com persistência de dados, atualização de registros existentes e controle automático da última sincronização.

A arquitetura permite aplicar o mesmo conceito em cenários reais de integração entre CRM, ERP, sistemas comerciais e plataformas de gestão.

Segurança e observações

- O arquivo JSON disponibilizado no repositório foi sanitizado.
- Credenciais PostgreSQL não são disponibilizadas.
- Para executar o workflow em outro ambiente, é necessário configurar uma credencial PostgreSQL válida.
- O Webhook utiliza autenticação desabilitada na versão demonstrativa. Em produção, recomenda-se implementar autenticação e controles de acesso.
- A API DummyJSON é utilizada apenas como fonte simulada de dados; não representa um CRM com persistência de alterações.

Competências demonstradas

- Automação de processos com n8n.
- Integração entre sistemas corporativos.
- Consumo de APIs REST.
- Webhooks e comunicação HTTP.
- PostgreSQL e SQL.
- Operações UPSERT.
- Funções e triggers em PL/pgSQL.
- Tratamento e padronização de dados.
- Sincronização de informações entre sistemas.

---

Projeto desenvolvido para demonstração técnica e composição de portfólio profissional em Automação e Integração de Sistemas.

Autor: Jaime Filho
