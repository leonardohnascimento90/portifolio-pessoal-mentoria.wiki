# 🔐 Autenticação

A API utiliza autenticação baseada em token.

## Login

POST /auth/login

### Request

```json
{
  "username": "admin",
  "password": "password"
}

{
  "autenticado": true,
  "token": "JWT_TOKEN"
}


---

## 🧰 Ferramentas

```md
# 🧰 Ferramentas

## Endpoints

- GET /tools
- GET /tools/{id}
- POST /tools
- PATCH /tools/{id}/status

## Status possíveis

- available
- unavailable
- maintenance