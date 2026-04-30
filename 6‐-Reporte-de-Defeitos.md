# 6. Reporte de Defeitos – Tool Rental API

Registro de Defeitos / Bugs  
Versão: 1.0  
Data: 29 de abril de 2026  
Testador: Leonardo Nascimento  

Baseado em: ISO/IEC/IEEE 29119-3  

---

## Introdução

Esta página centraliza todos os defeitos identificados durante:

- Testes automatizados (Mocha + Chai)
- Testes exploratórios (SBTM)
- Testes de performance (K6)

Cada defeito é documentado seguindo boas práticas para facilitar:
- Reprodução
- Análise
- Correção

Status atual: **Em andamento**

---

# Defeitos Registrados

---

## Defeito #001 – Inconsistência de Status HTTP (401 vs 403)

**Identificador:** DEF-001  
**Título:** Divergência no retorno de status para requisições sem token  

**Resultado Esperado:**  
Todas as rotas protegidas devem retornar um padrão consistente:
- 401 Unauthorized → quando não autenticado  

**Resultado Atual:**  
- Algumas rotas retornam **401**
- Outras retornam **403**

Isso gera inconsistência na API e dificulta consumo por clientes.

**Prioridade:** Alta  
**Severidade:** Média  

**Evidências:**  
- GET /tools → 401  
- GET /reservations → 403  

**Rastreabilidade:**
- Casos de Teste: CT-AUTH-03, CT-TOOLS-04, CT-RES-06  
- Regra de Negócio: Segurança de API  

**Status:** Aberto  

---

## Defeito #002 – Conflito de Reserva tratado como erro genérico (400)

**Identificador:** DEF-002  
**Título:** Conflitos de reserva retornam 400 ao invés de status semântico  

**Resultado Esperado:**  
Conflitos de reserva devem retornar:
- **409 Conflict**

**Resultado Atual:**  
- API retorna **400 Bad Request**

Isso dificulta análise e tratamento correto pelo cliente.

**Prioridade:** Média  
**Severidade:** Média  

**Evidências:**  
- POST /reservations com datas sobrepostas retorna 400  

**Rastreabilidade:**
- Caso de Teste: CT-RES-05  
- Regra de Negócio: RN03 (conflito de reservas)  

**Status:** Aberto  

---

## Defeito #003 – Aceitação de Token sem padrão Bearer

**Identificador:** DEF-003  
**Título:** API aceita token sem prefixo "Bearer"  

**Resultado Esperado:**  
Header Authorization deve seguir padrão: