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
