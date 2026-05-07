## Vídeo de Apresentação

//

---
# Arquitetura de Dados

Este projeto utiliza dois bancos de dados com propósitos distintos e complementares: **PostgreSQL** para dados relacionais e **Cassandra** para dados de alta escala.

## Por que dois bancos?

Cada banco foi escolhido para resolver um problema específico. Usar um único banco significaria sacrificar performance em algum dos dois lados — ou ter um banco relacional sobrecarregado com milhões de eventos de clique, ou perder integridade e controle sobre os dados dos usuários.

## PostgreSQL — dados relacionais e transacionais

Responsável por tudo que envolve o usuário diretamente: autenticação, sessões, pastas e catálogo de tags.

Esses dados têm características que se encaixam naturalmente no modelo relacional: são fortemente estruturados, possuem relacionamentos entre si (um usuário tem muitas pastas, uma pasta pertence a um usuário), exigem integridade referencial via foreign keys e precisam de suporte a transações ACID — por exemplo, garantir que um usuário não seja criado com e-mail duplicado.

**Tabelas:** `users`, `user_sessions`, `folders`, `tags`

<img width="912" height="650" alt="A4 - 1(1)" src="https://github.com/user-attachments/assets/a27522f2-46e7-4dff-92c2-871fd42f2544" />


## Cassandra — dados de alta escala e escrita intensiva

Responsável pelos links, eventos de clique e estatísticas de acesso.

Cada vez que alguém acessa um link encurtado, um evento de clique é registrado com informações de localização, dispositivo e navegador. Em uma aplicação com muitos usuários, isso gera um volume de escrita muito superior ao que um banco relacional consegue absorver de forma eficiente.

O Cassandra foi projetado exatamente para esse cenário: **escrita massiva, leitura rápida por chave e alta disponibilidade**. Os dados são distribuídos automaticamente entre nós do cluster, e cada tabela é modelada para responder uma query específica, sem necessidade de JOINs.

**Tabelas:** `links_by_user`, `links_by_shortcode`, `click_events`, `click_stats_by_day`

<img width="912" height="650" alt="A4 - 2(1)" src="https://github.com/user-attachments/assets/0997f62f-0776-4ede-a3d0-efe79f0f387f" />


## Comunicação entre os bancos

Não existe conexão direta entre PostgreSQL e Cassandra. A integração acontece na **camada de serviço da aplicação**, que consulta os dois bancos de forma independente e monta o objeto de resposta. O `user_id` gerado no PostgreSQL é usado como partition key no Cassandra, sendo a aplicação a responsável por garantir essa consistência.

## Resumo

| | PostgreSQL | Cassandra |
|---|---|---|
| **Usado para** | Usuários, sessões, pastas, tags | Links, cliques, analytics |
| **Ponto forte** | Integridade, transações, relações | Escrita em escala, disponibilidade |
| **Modelo** | Normalizado com foreign keys | Desnormalizado por query |
| **Integração** | — | Recebe `user_id` do PostgreSQL |


## Navegação

← [3 ‐ Diagrama de Atividades](https://github.com/estudantegomes/MyLink/wiki/3-%E2%80%90-Diagrama-de-atividades) &nbsp;&nbsp;|&nbsp;&nbsp; [Home](https://github.com/estudantegomes/MyLink/wiki)