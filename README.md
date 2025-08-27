# Projeto Banco de Dados - E-commerce

Este repositório contém o modelo conceitual de banco de dados para um sistema de E-commerce, desenvolvido como parte de um desafio de projeto.

---

## Modelo Conceitual (ERR)

O modelo foi construído levando em conta os principais processos de um sistema de comércio eletrônico, contemplando:

- Cadastro de clientes (Pessoa Física e Jurídica)
- Cadastro de produtos e relação com fornecedores
- Controle de estoque
- Emissão de pedidos
- Registro de pagamentos
- Gerenciamento de entregas

---

## Estrutura das Entidades

- Cliente: dados gerais de clientes (PF ou PJ)  
- Cliente_PF / Cliente_PJ: detalhes específicos de pessoas físicas e jurídicas  
- Endereço: múltiplos endereços por cliente  
- Produto: cadastro de produtos e preços  
- Fornecedor: fornecedores de produtos  
- Estoque: controle de localização e quantidade disponível  
- Pedido: pedidos realizados por clientes  
- Pagamento: formas de pagamento e valores pagos  
- Entrega: status e prazos de entrega  

---

## 🚀 Próximos Passos

- Implementar o script SQL (`CREATE TABLE`) com base no DER.  
- Popular o banco com dados de teste.  
- Criar consultas SQL para análise de vendas e clientes.

---

Responsável: Fernando Silva Andrade
Projeto desenvolvido como parte de um desafio Refinando um Projeto Conceitual de Banco de Dados – E-COMMERCE
