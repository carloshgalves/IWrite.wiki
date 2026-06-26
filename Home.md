# IWrite

O IWrite é uma aplicação para planejamento, organização e escrita de livros, desenvolvida como projeto da disciplina de Desenvolvimento de Sistemas Corporativos da UFPB.

## Tecnologias

* Java 21 e Spring Boot
* PostgreSQL e Flyway
* Next.js e TypeScript
* Docker
* Spring AI
* API externa de modelo de linguagem compatível com OpenAI

## Funcionalidade de IA

O sistema possui uma funcionalidade opcional de análise de cenas que:

* analisa o conteúdo da cena sem alterá-lo;
* retorna resumo, tom, ritmo, pontos fortes, problemas e sugestões;
* utiliza saída estruturada;
* trata falhas do provedor de forma segura;
* mantém o acesso ao modelo isolado atrás de uma interface;
* não registra manuscritos, prompts, respostas ou credenciais nos logs.

## Qualidade

* 359 testes automatizados
* 90,3% de cobertura de linhas
* 74,43% de cobertura de branches
* testes unitários, de integração, autorização e contexto Spring
* smoke test real com API externa

## Documentação

Esta Wiki reúne informações sobre arquitetura, configuração, execução, testes e funcionalidades do projeto.
