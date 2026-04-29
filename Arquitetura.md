# 🏗️ Arquitetura

## Estrutura do projeto

controllers/
routes/
tests/
utils/
server.js


## Padrão utilizado

- REST API
- Separação por camadas:
  - Routes → entrada HTTP
  - Controllers → regras de negócio
  - Utils → helpers e normalização

## Armazenamento

Atualmente em memória (in-memory), sem banco de dados.