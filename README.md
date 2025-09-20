# 🍕 Análise de Vendas de Pizzas com SQL

## 📌 Objetivo
Este projeto tem como objetivo explorar um banco de dados de pedidos de pizzas e responder a perguntas de negócio utilizando **consultas SQL**.  
A ideia é mostrar como o SQL pode ser usado para transformar dados brutos em **informações estratégicas** para tomada de decisão.

---

## 📂 Estrutura do Projeto
- `queries.sql` → contém todas as consultas SQL usadas no projeto.
- `README.md` → explicação do projeto, perguntas respondidas e próximos passos.

---

## 🔎 Perguntas Respondidas
1. Quantos pedidos foram realizados no total?  
2. Qual foi a receita total gerada?  
3. Qual é a pizza mais cara do cardápio?  
4. Qual é o tamanho de pizza mais vendido?  
5. Quais são os 5 tipos de pizzas mais pedidos?  
6. Qual a quantidade total de pizzas por categoria?  
7. Como está a distribuição de pedidos por hora do dia?  
8. Qual a média de pizzas vendidas por dia?  
9. Quais são as 3 pizzas que mais geraram receita?  
10. Qual é o percentual de contribuição de cada tipo de pizza para a receita total?  
11. Como evoluiu a receita acumulada ao longo do tempo?  

---

## 📊 Exemplos de Consultas

**Total de pedidos realizados**
```sql
SELECT COUNT(DISTINCT ORDER_ID) AS TOTAL_PEDIDOS
FROM ORDERS;
Receita total gerada

SELECT FORMAT(SUM(P.PRICE * OD.QUANTITY), 'N0') AS RECEITA_TOTAL
FROM ORDER_DETAILS OD
JOIN PIZZAS P ON OD.PIZZA_ID = P.PIZZA_ID;


Top 5 pizzas mais pedidas
SELECT TOP 5 PT.NAME AS NOME_PIZZA, SUM(OD.QUANTITY) AS QUANTIDADE_TOTAL
FROM ORDER_DETAILS OD
JOIN PIZZAS P ON OD.PIZZA_ID = P.PIZZA_ID
JOIN PIZZA_TYPES PT ON P.PIZZA_TYPE_ID = PT.PIZZA_TYPE_ID
GROUP BY PT.NAME
ORDER BY QUANTIDADE_TOTAL DESC;

💡 Insights Gerados
Foram realizados 21.350 pedidos no total.
A receita total ultrapassou R$ XXX.XXX.
O tamanho Médio foi o mais pedido.
O top 5 de pizzas mais pedidas representa uma grande parte do total de vendas.
Existe um pico de pedidos entre 19h e 21h.
A categoria Clássicas contribuiu com a maior parte da receita.

🚀 Próximos Passos:
Construir um dashboard no Power BI com esses mesmos dados.
Aplicar modelos de Machine Learning para prever demanda futura.

🛠️ Tecnologias Utilizadas
SQL Server
GitHub (para versionamento do projeto)

📢 Conecte-se comigo
 [LinkedIn](https://www.linkedin.com/in/osvaldomachado) | [GitHub](https://github.com/osvaldomachado24)















