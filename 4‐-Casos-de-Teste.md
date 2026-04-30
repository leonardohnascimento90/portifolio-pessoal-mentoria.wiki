# 4. Casos de Teste – Tool Rental API

Versão: 1.0  
Data: 29 de abril de 2026  
Testador: Leonardo Nascimento  
Baseado em: ISO/IEC/IEEE 29119-3  

---

## Introdução

Esta seção contém os casos de teste detalhados para os principais módulos da Tool Rental API.

Todos os casos seguem o padrão da ISO 29119-3, garantindo:
- Rastreabilidade com Regras de Negócio
- Cobertura funcional
- Clareza para automação (Mocha + Chai + Supertest)

---

## Tabela de Rastreabilidade Geral (Resumo)

| Módulo        | RNs Cobertas | Quantidade de Casos | Prioridade | Status |
|---------------|-------------|---------------------|------------|--------|
| Autenticação  | RN01        | 3                   | Alta       | Concluído |
| Ferramentas   | RN02        | 4                   | Alta       | Concluído |
| Reservas      | RN03        | 6                   | Crítica    | Concluído |

---

# 4.1 Autenticação (RN01)

## Tabela de Rastreabilidade - RN01

| ID Caso     | Título                                   | Prioridade | RN Rastreada |
|------------|------------------------------------------|------------|-------------|
| CT-RN01-01 | Login com credenciais válidas            | Alta       | RN01.01     |
| CT-RN01-02 | Login com credenciais inválidas          | Alta       | RN01.02     |
| CT-RN01-03 | Login sem envio de dados                 | Alta       | RN01.03     |

---

## Casos Detalhados

### CT-RN01-01
Título: Login com credenciais válidas  
Prioridade: Alta  
Rastreabilidade: RN01.01  

Pré-condição: Usuário admin existente  

| Passo | Ação | Resultado Esperado |
|------|------|------------------|
| 1 | Enviar POST /auth/login | Endpoint acessado |
| 2 | Informar username e password válidos | Dados aceitos |
| 3 | Executar requisição | Login realizado |
| 4 | Validar resposta | Status 200 + token |

Pós-condição: Token JWT gerado  

---

### CT-RN01-02
Título: Login com credenciais inválidas  
Resultado esperado: Status 401 + mensagem "Credenciais inválidas"  

---

### CT-RN01-03
Título: Login sem envio de dados  
Resultado esperado: Status 400 + erro de validação  

---

# 4.2 Ferramentas (RN02)

## Tabela de Rastreabilidade - RN02

| ID Caso     | Título                                 | Prioridade | RN |
|------------|----------------------------------------|------------|----|
| CT-RN02-01 | Listar ferramentas com token válido     | Alta       | RN02.01 |
| CT-RN02-02 | Buscar ferramenta por ID                | Alta       | RN02.02 |
| CT-RN02-03 | Buscar ferramenta inexistente           | Média      | RN02.03 |
| CT-RN02-04 | Acesso sem token                       | Alta       | RN02.04 |

---

## Casos Detalhados

### CT-RN02-01
Título: Listar ferramentas  

| Passo | Ação | Resultado |
|------|------|----------|
| 1 | GET /tools com token | Autorizado |
| 2 | Executar requisição | Status 200 |
| 3 | Validar retorno | Array de ferramentas |

---

### CT-RN02-02
Título: Buscar ferramenta por ID  
Resultado esperado: Status 200 + objeto com id válido  

---

### CT-RN02-03
Título: Buscar ferramenta inexistente  
Resultado esperado: Status 404  

---

### CT-RN02-04
Título: Acesso sem token  
Resultado esperado: Status 401 Unauthorized  

---

# 4.3 Reservas (RN03)

## Tabela de Rastreabilidade - RN03

| ID Caso     | Título                                      | Prioridade | RN |
|------------|---------------------------------------------|------------|----|
| CT-RN03-01 | Criar reserva válida                         | Crítica    | RN03.01 |
| CT-RN03-02 | Criar reserva com datas inválidas            | Alta       | RN03.02 |
| CT-RN03-03 | Criar reserva para ferramenta inexistente    | Alta       | RN03.03 |
| CT-RN03-04 | Conflito de reservas                         | Crítica    | RN03.04 |
| CT-RN03-05 | Listar reservas                              | Média      | RN03.05 |
| CT-RN03-06 | Acesso sem token                             | Alta       | RN03.06 |

---

## Casos Detalhados

### CT-RN03-01
Título: Criar reserva válida  

| Passo | Ação | Resultado |
|------|------|----------|
| 1 | POST /reservations com token | Autorizado |
| 2 | Enviar toolId válido | Aceito |
| 3 | Enviar datas válidas | Aceitas |
| 4 | Executar requisição | Status 201 |
| 5 | Validar retorno | ID da reserva gerado |

---

### CT-RN03-02
Título: Datas inválidas  
Resultado esperado: Status 400  

---

### CT-RN03-03
Título: Ferramenta inexistente  
Resultado esperado: Status 404  

---

### CT-RN03-04
Título: Conflito de reservas  
Resultado esperado: Status 400  

---

### CT-RN03-05
Título: Listar reservas  
Resultado esperado: Status 200 + array  

---

### CT-RN03-06
Título: Acesso sem token  
Resultado esperado: Status 403 Forbidden  

---

# Conclusão

Esta suíte de testes garante:

- Cobertura dos fluxos principais da API  
- Validação de regras críticas (reservas e autenticação)  
- Base sólida para automação com Mocha + Chai + Supertest  