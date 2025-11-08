🎓 Seminário — Banco de Dados (PostgreSQL - Grupo 11)
📌 Tema
FUNÇÕES DE AGREGAÇÃO + GROUP BY

Disciplina: Banco de Dados
Grupo 05 — Caio Gomes de Siqueira, Josué de Oliveira Silva e Guilherme Garcez Santana

🧠 Sobre o Projeto

Este repositório contém a parte teórica e prática do seminário sobre o uso dos comandos SELECT e WHERE no PostgreSQL, com demonstrações diretas realizadas no terminal psql.

Durante o trabalho, foram explorados:

Operadores lógicos e condicionais;

Filtros práticos com o uso de Flags (TRUE, FALSE, NULL);

Consultas combinadas com AND / OR / BETWEEN.

🧩 Estrutura do Repositório
Arquivo	Descrição
scripts.sql:
CREATE TABLE vendas (
  id SERIAL PRIMARY KEY,
  produto VARCHAR (100),
  categoria VARCHAR (50),
  quantidade INT,
  valor_total NUMERIC(10,2),
  pago BOOLEAN,
  data_venda DATE
);

INSERT INTO vendas (produto, categoria, quantidade, valor_total, pago, data_venda)
VALUES 
('Notebook', 'Eletrônicos', 2, 5500.00, TRUE, '2025-11-01'),
('Mouse', 'Acessórios', 5, 250.00, TRUE, '2025-11-02'),
('Cadeira Gamer', 'Móveis', 1, 1200.00, FALSE, '2025-11-03'),
('Monitor', 'Eletrônicos', 3, 2100.00, TRUE, '2025-11-04'),
('Teclado', 'Acessórios', 4, 800.00, FALSE, '2025-11-05'),
('Mesa Gamer', 'Móveis', 1, 900.00, TRUE, '2025-11-05');

SELECT * FROM vendas;

SELECT categoria, SUM(valor_total) FROM vendas GROUP BY categoria;

SELECT categoria, AVG(valor_total) FROM vendas GROUP BY categoria;

SELECT categoria, COUNT(*) FROM vendas WHERE pago = TRUE GROUP BY categoria;

SELECT categoria, SUM(valor_total)
FROM vendas
GROUP BY categoria
HAVING SUM(valor_total) > 1000;

SELECT categoria, SUM(valor_total)
FROM vendas
GROUP BY ROLLUP(categoria);

SELECT
  SUM(CASE WHEN pago = TRUE THEN 1 ELSE 0 END) AS total_pagos,
  SUM(CASE WHEN pago = FALSE THEN 1 ELSE 0 END) AS total_nao_pagos
FROM vendas;

roteiro.md	1️⃣ Abertura (30s–1min)

"Olá! Nós somos o Grupo 5 componentes Josué, Caio e Josué e o tema do nosso seminário é Funções de Agregação e Agrupamentos com GROUP BY.
Vamos usar o PostgreSQL via terminal para demonstrar como gerar estatísticas e resumos de dados em um banco de dados.
Esse tema é muito importante porque as funções de agregação são usadas para analisar informações, calcular médias, somas, totais, e agrupar resultados de forma organizada."


  Demonstração Prática (3–6 min)

2- Criar tabela :


CREATE TABLE vendas (
  id SERIAL PRIMARY KEY,
  produto VARCHAR (100),
  categoria VARCHAR (50),
  quantidade INT,
  valor_total NUMERIC(10,2),
  pago BOOLEAN,
  data_venda DATE
);

3- Inserir dados:

INSERT INTO vendas (produto, categoria, quantidade, valor_total, pago, data_venda)
VALUES 
('Notebook', 'Eletrônicos', 2, 5500.00, TRUE, '2025-11-01'),
('Mouse', 'Acessórios', 5, 250.00, TRUE, '2025-11-02'),
('Cadeira Gamer', 'Móveis', 1, 1200.00, FALSE, '2025-11-03'),
('Monitor', 'Eletrônicos', 3, 2100.00, TRUE, '2025-11-04'),
('Teclado', 'Acessórios', 4, 800.00, FALSE, '2025-11-05'),
('Mesa Gamer', 'Móveis', 1, 900.00, TRUE, '2025-11-05');

4- Consultas:

-- Todas as vendas
SELECT * FROM vendas;

-- Soma total por categoria
SELECT categoria, SUM(valor) FROM vendas GROUP BY categoria;

-- Média de valor por vendedor
SELECT vendedor, AVG(valor) FROM vendas GROUP BY vendedor;

-- Quantidade de vendas pagas por categoria
SELECT categoria, COUNT(*) FROM vendas WHERE pago = TRUE GROUP BY categoria;

-- Agrupamento com HAVING (somente categorias com soma > 1000)
SELECT categoria, SUM(valor)
FROM vendas
GROUP BY categoria
HAVING SUM(valor) > 1000;

-- ROLLUP (subtotais + total geral)
SELECT categoria, SUM(valor)
FROM vendas
GROUP BY ROLLUP(categoria);

-- Agregação condicional: total de pagos e não pagos
SELECT
  SUM(CASE WHEN pago = TRUE THEN 1 ELSE 0 END) AS total_pagos,
  SUM(CASE WHEN pago = FALSE THEN 1 ELSE 0 END) AS total_nao_pagos
FROM vendas;

5- Questão Final

Pergunta:
Qual consulta exibe a soma total de vendas por categoria apenas para categorias com valor acima de 1500?

a) SELECT categoria, SUM(valor) FROM vendas WHERE SUM(valor) > 1500 GROUP BY categoria;
b) SELECT categoria, SUM(valor) FROM vendas GROUP BY categoria HAVING SUM(valor) > 1500;
c) SELECT categoria, valor FROM vendas WHERE valor > 1500;

✅ Resposta correta: b)
O HAVING é o correto para aplicar condições após o agrupamento.

6- Créditos e Referências

• Documentação oficial PostgreSQL — https://www.postgresql.org/docs/current/sql-select.html

• Materiais da disciplina de Banco de Dados — “Tamo Junto ROMES!!!”
• Testes realizados no PostgreSQL 16 via terminal (psql)

7- Encerramento

"Agradecemos por assistir!
Este foi o seminário do Grupo 05 sobre Funções de Agregação e GROUP BY no PostgreSQL.
Esperamos que tenha ficado claro como usar COUNT, SUM, AVG, MIN, MAX, HAVING, ROLLUP e agregações condicionais para gerar relatórios e análises profissionais."
link_video.txt	https://youtu.be/XSuPlnFp7i4
💻 Tecnologias Utilizadas

PostgreSQL 16

Terminal psql

Sistema Operacional: Arch Linux

🧾 Exemplos de Consultas
-- Mostrar todos os usuários
SELECT * FROM usuarios;

-- Filtrar usuários ativos
SELECT nome, idade FROM usuarios WHERE ativo = TRUE;

-- Filtro combinado com operadores lógicos
SELECT nome FROM usuarios WHERE idade BETWEEN 20 AND 30 AND ativo = TRUE;

-- Verificar valores nulos
SELECT nome FROM usuarios WHERE idade IS NULL;

📚 Referências

📘 Documentação Oficial do PostgreSQL — SELECT

👥 Integrantes do Grupo 05

Caio Gomes de Siqueira

Josué de Oliveira Silva

Guilherme Garcez Santana

🧾 Projeto Acadêmico

Centro Universitário do Planalto Central Apparecido dos Santos (UNICEPLAC)
Tema: SELECT, WHERE e Flags (Filtros Práticos)
Banco de Dados: PostgreSQL
