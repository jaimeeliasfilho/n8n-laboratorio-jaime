LAB24 — Automação Comercial Resiliente

1. Objetivo

Desenvolver uma automação comercial capaz de receber pedidos por meio de um Webhook, validar os dados recebidos, impedir registros duplicados e armazenar os pedidos em um banco de dados PostgreSQL.

O fluxo também trata erros de processamento e devolve respostas HTTP adequadas para cada situação.

O laboratório demonstra conceitos importantes para integrações entre sistemas e automações de processos comerciais.

2. Tecnologias utilizadas

- n8n: construção e orquestração do workflow.
- PostgreSQL: armazenamento dos pedidos.
- Neon: hospedagem do banco de dados PostgreSQL.
- JavaScript: validação dos dados e cálculo do valor total.
- Webhook HTTP: recebimento das requisições externas.

3. Arquitetura do workflow

O processamento segue estas etapas:

1. 01 — Receber pedidos: recebe os pedidos por uma requisição HTTP POST.
2. 02 — Validar pedidos: verifica os campos obrigatórios, valida o e-mail, confere quantidade e valor unitário e calcula o valor total.
3. 03 — Pedido validado: direciona o fluxo conforme o resultado da validação.
4. 05 — Mapeamento dos campos: prepara e envia os dados para a tabela "lab24_pedidos" no PostgreSQL.
5. 06 — Confirmar pedido: prepara a resposta de sucesso após o registro.
6. 07 — Rejeitar pedido: prepara a resposta quando os dados não passam pela validação.
7. 08 — Tratar erro banco: identifica falhas de persistência e trata especificamente a ocorrência de identificadores duplicados.
8. 04 — Responder requisição: devolve a resposta HTTP ao sistema que enviou o pedido.

Fluxo resumido

"Webhook → Validação → Decisão"

- Dados válidos → PostgreSQL → Confirmação.
- Dados inválidos → Rejeição.
- Erro no banco → Tratamento de erro.

As três saídas convergem para a resposta da requisição.

4. Regras de negócio implementadas

A automação verifica:

- Identificador do pedido obrigatório.
- Nome do cliente obrigatório.
- E-mail em formato válido.
- Produto obrigatório.
- Quantidade inteira e maior que zero.
- Valor unitário maior que zero.
- Origem do pedido obrigatória.
- Cálculo automático do valor total.

A tabela PostgreSQL utiliza uma restrição "UNIQUE" para impedir que o mesmo identificador de pedido seja registrado mais de uma vez.

Tratamento das respostas

Situação| HTTP
Pedido registrado| 201
Dados inválidos| 400
Pedido duplicado| 409
Erro de processamento no banco| 500

O tratamento do erro genérico de banco está implementado no workflow, mas o cenário HTTP 500 ainda não foi homologado por um teste específico.

5. Estrutura do banco de dados

Tabela: "public.lab24_pedidos"

CREATE TABLE IF NOT EXISTS lab24_pedidos (
    id BIGSERIAL PRIMARY KEY,
    pedido_id VARCHAR(50) NOT NULL UNIQUE,
    cliente VARCHAR(150) NOT NULL,
    email VARCHAR(150) NOT NULL,
    produto VARCHAR(150) NOT NULL,
    quantidade INTEGER NOT NULL CHECK (quantidade > 0),
    valor_unitario NUMERIC(12,2) NOT NULL CHECK (valor_unitario > 0),
    valor_total NUMERIC(12,2) NOT NULL,
    origem VARCHAR(50) NOT NULL,
    status VARCHAR(30) NOT NULL DEFAULT 'recebido',
    criado_em TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

O banco gera automaticamente o identificador interno ("id") e a data de criação ("criado_em").

6. Exemplo de requisição

Método: "POST"

Endpoint de teste do Webhook:

"/webhook-test/lab24-pedidos"

Payload:

{
  "pedido_id": "PED-LAB24-001",
  "cliente": "Marina Alves",
  "email": "marina.teste@example.com",
  "produto": "Notebook",
  "quantidade": 2,
  "valor_unitario": 3500.00,
  "origem": "site"
}

O workflow calcula o valor total automaticamente:

"2 × 3500,00 = 7000,00"

7. Testes realizados

Teste| Resultado esperado| Resultado
Pedido válido| Registro e HTTP 201| Aprovado
Dados inválidos| Rejeição e HTTP 400| Aprovado
Pedido duplicado| Rejeição e HTTP 409| Aprovado

Evidências dos testes

Teste 1 — Pedido válido

- Pedido registrado no PostgreSQL.
- Valor total calculado corretamente.
- Resposta de sucesso com HTTP 201.

Teste 2 — Dados inválidos

- Nome do cliente vazio.
- E-mail inválido.
- Identificação dos erros de validação.
- Pedido rejeitado com HTTP 400.

Teste 3 — Pedido duplicado

- Reutilização de um identificador já registrado.
- Restrição "UNIQUE" do PostgreSQL acionada.
- Erro identificado pelo workflow.
- Resposta HTTP 409.
- Nenhum segundo registro criado para o mesmo pedido.

Observação: o tratamento de erro genérico HTTP 500 está configurado, mas permanece sem teste específico nesta versão.

8. Como importar

1. Importe o arquivo JSON sanitizado no n8n.
2. Abra o nó 05 — Mapeamento dos campos.
3. Selecione novamente a credencial PostgreSQL correspondente ao seu banco.
4. Confira a existência da tabela "lab24_pedidos".
5. Configure o Webhook para receber requisições POST.
6. Execute os testes utilizando o endpoint de teste ou de produção, conforme a configuração do workflow.

O arquivo disponibilizado no repositório não contém credenciais de acesso nem identificadores internos da instância original.

9. Aprendizados técnicos

Este laboratório consolida conhecimentos sobre:

- Integração entre Webhooks e bancos de dados.
- Validação de dados com JavaScript.
- Estruturação de fluxos condicionais.
- Persistência de informações em PostgreSQL.
- Restrições de integridade e prevenção de duplicidade.
- Tratamento de erros em integrações.
- Padronização de respostas HTTP.
- Construção de automações comerciais resilientes.

10. Status do projeto

Implementação: concluída.

Testes homologados: 3 cenários.

Teste pendente: falha genérica de processamento no banco (HTTP 500).

Workflow: salvo e desativado após os testes.

Arquivo: JSON sanitizado, pronto para documentação e versionamento no GitHub.

Autor: Jaime Filho
