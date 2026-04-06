## Vídeo de Apresentação

//link

## Visão Geral

Esta página apresenta os diagramas de atividade do **MyLink+**, modelando os principais fluxos do sistema com notação UML. Cada diagrama é dividido em três raias (_swim lanes_) que representam os atores e camadas envolvidos:

| Raia | Responsabilidade |
|---|---|
| **Sistema** | Lógica de apresentação e validação |
| **Usuário** | Ações realizadas pelo usuário na interface |
| **Banco de Dados** | Operações de persistência e consulta |

> Os diagramas foram construídos com base nos requisitos funcionais do sistema e refletem o uso das duas bases de dados adotadas: **PostgreSQL** (dados de usuários) e **Cassandra** (URLs e QR codes).

--- 
## Diagramas de Atividade

### DA01 — Cadastro de Usuário

Representa o fluxo de criação de conta por um novo usuário, desde o acesso ao formulário até a confirmação do cadastro. O banco **PostgreSQL** é responsável por verificar duplicidade e persistir os dados.

Pré-condição:  usuário não possui conta cadastrada  
Pós-condição:  conta criada e confirmada no sistema  
Banco:         PostgreSQL

**Fluxo principal:**

1. Usuário seleciona a opção de cadastro
2. Sistema exibe o formulário de cadastro
3. Usuário preenche e submete o formulário
4. Sistema valida os dados informados
5. Sistema consulta o banco para verificar se o usuário já existe
6. Banco retorna o resultado da consulta
7. Caso não exista, o sistema persiste os dados e confirma o cadastro

**Fluxos alternativos:**

- **FA01 — Dados inválidos:** se os dados não passarem na validação, o sistema exibe mensagem de erro e retorna ao formulário
- **FA02 — Usuário já cadastrado:** se o banco retornar que o e-mail já está registrado, o sistema exibe mensagem de erro e retorna ao formulário

![Diagrama de Atividade — Cadastro de Usuário](https://github.com/user-attachments/assets/02dde223-171e-47fc-ac8a-f02b3e70be47)

---

### DA02 — Registro de URL

Representa o fluxo de salvamento de uma nova URL pelo usuário autenticado. O banco **Cassandra** é utilizado para verificar duplicidade e persistir a URL com os metadados associados.

Pré-condição:  usuário autenticado na aplicação  
Pós-condição:  URL registrada e disponível na lista do usuário  
Banco:         Cassandra

**Fluxo principal:**

1. Usuário seleciona a opção de registro de URL
2. Sistema exibe o formulário de registro
3. Usuário preenche a URL e submete o formulário
4. Sistema valida o formato da URL
5. Sistema consulta o banco para verificar se a URL já foi registrada
6. Banco retorna o resultado da consulta
7. Usuário seleciona categoria e pasta (opcional)
8. Sistema persiste a URL e confirma o registro

**Fluxos alternativos:**

- **FA01 — URL inválida:** se o formato da URL não for válido, o sistema exibe mensagem de erro e retorna ao formulário
- **FA02 — URL já registrada:** se a URL já existir no banco, o sistema exibe mensagem de erro e retorna ao formulário

![Diagrama de Atividade — Registro de URL](https://github.com/user-attachments/assets/d5c49e60-dcfc-43f5-b601-9021b86b66ab)

---

### DA03 — Geração de URL Curta

Representa o fluxo de encurtamento de uma URL previamente registrada. O sistema verifica se já existe uma URL curta associada; caso contrário, gera um identificador único e o converte para shortcode em Base62. O banco **Cassandra** persiste o resultado.

Pré-condição:  usuário autenticado; URL já registrada no sistema  
Pós-condição:  URL curta gerada, persistida e exibida ao usuário  
Banco:         Cassandra

**Fluxo principal:**

1. Usuário acessa a lista de URLs registradas e seleciona uma para encurtamento
2. Sistema consulta o banco para verificar se já existe uma URL curta associada
3. Banco retorna o resultado da consulta
4. **Se não existir:** sistema gera um identificador único e o converte para shortcode (Base62)
5. Sistema persiste a URL curta no banco
6. Sistema confirma a geração e exibe a URL curta ao usuário

**Fluxo alternativo:**

- **FA01 — URL curta já existe:** o sistema recupera a URL curta existente e a exibe diretamente, sem gerar um novo shortcode

![Diagrama de Atividade — Geração de URL Curta](https://github.com/user-attachments/assets/2d5631e3-eabd-4cf9-982f-167eef789baa)

---

### DA04 — Geração de QR Code

Representa o fluxo de criação de um QR code a partir de uma URL registrada. O sistema aciona a biblioteca de geração e persiste os dados no banco **Cassandra**, exibindo o código ao usuário ao final.

Pré-condição:  usuário autenticado; URL já registrada no sistema  
Pós-condição:  QR code gerado, persistido e exibido ao usuário  
Banco:         Cassandra


**Fluxo principal:**

1. Usuário acessa a lista de URLs registradas e seleciona uma para geração de QR code
2. Sistema aciona a biblioteca de geração de QR code
3. Biblioteca gera o QR code
4. Sistema persiste os dados do QR code no banco
5. Sistema confirma a geração e exibe o QR code ao usuário

> Este fluxo não possui desvios condicionais — a geração é sempre executada ao ser acionada, desde que a URL de origem seja válida e o usuário esteja autenticado.

![Diagrama de Atividade — Geração de QR Code](https://github.com/user-attachments/assets/8bb6544f-e59e-4e59-b5ee-18c26e3c7eb7)

---

## Navegação

← [2 ‐ Mantenedor](https://github.com/estudantegomes/MyLink/wiki/2-%E2%80%90-Mantenedor) &nbsp;&nbsp;|&nbsp;&nbsp; [Home](https://github.com/estudantegomes/MyLink/wiki)
