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

Authorization: Bearer <token>


**Resultado Atual:**  
- API aceita token puro sem "Bearer"

**Impacto:**  
- Falta de padronização
- Possível risco de segurança

**Prioridade:** Média  
**Severidade:** Baixa  

**Evidências:**  
- Requisições com `.set('Authorization', token)` funcionam  

**Rastreabilidade:**
- Teste Exploratório – Segurança  
- Middleware de autenticação  

**Status:** Aberto  

---

## Defeito #004 – Alta taxa de erro em teste de performance (falso positivo)

**Identificador:** DEF-004  
**Título:** Métrica de erro inflada devido a conflitos esperados  

**Resultado Esperado:**  
- Apenas falhas reais (5xx ou erros inesperados) devem impactar taxa de erro  

**Resultado Atual:**  
- Conflitos de reserva (400) são contabilizados como erro no K6  
- Taxa de erro atingiu ~22%  

**Impacto:**  
- Falso alerta de instabilidade  
- Métrica distorcida  

**Prioridade:** Média  
**Severidade:** Baixa  

**Evidências:**  
- Relatório K6:
  - http_req_failed: 22.24%  
  - maioria devido a conflitos de reserva  

**Rastreabilidade:**
- Testes de Performance (K6)  
- Fluxo de reservas  

**Status:** Aberto  

---

## Defeito #005 – Falta de Rate Limiting no Login

**Identificador:** DEF-005  
**Título:** Ausência de proteção contra múltiplas tentativas de login  

**Resultado Esperado:**  
- Sistema deve limitar tentativas (ex: 3 tentativas)  
- Bloqueio temporário ou captcha  

**Resultado Atual:**  
- Login pode ser tentado infinitamente  

**Impacto:**  
- Vulnerabilidade a brute force  

**Prioridade:** Alta  
**Severidade:** Alta  

**Evidências:**  
- Múltiplas requisições de login sem bloqueio  

**Rastreabilidade:**
- Teste Exploratório – Segurança  
- Endpoint: POST /auth/login  

**Status:** Aberto  

---

## Defeito #006 – Inconsistência de mensagens de erro

**Identificador:** DEF-006  
**Título:** Mensagens de erro variam para o mesmo tipo de falha  

**Resultado Esperado:**  
- Padrão único de resposta de erro:

{
  "message": "mensagem",
  "code": "ERROR_CODE"
}

**Resultado Atual:**  
- Algumas respostas usam:
  - `message`
  - `mensagem`
  - formatos diferentes  

**Impacto:**  
- Dificulta integração com frontend  

**Prioridade:** Média  
**Severidade:** Média  

**Evidências:**  
- Endpoints de autenticação e reservas  

**Rastreabilidade:**
- Testes automatizados  
- Normalização de respostas  

**Status:** Aberto  

---

# Template de Defeito (ISO 29119-3)

Copie este modelo para novos registros:

---

### Defeito #[ID] - [Título breve]

**Identificador:** DEF-[ID]  
**Título:** [Descrição clara]

**Resultado Esperado:**  
[Comportamento esperado]

**Resultado Atual:**  
[Comportamento observado]

**Prioridade:** [Alta / Média / Baixa]  
**Severidade:** [Crítica / Alta / Média / Baixa]

**Evidências:**  
[Logs, endpoints, prints, outputs]

**Rastreabilidade:**
- Caso de Teste: [ID]
- Regra de Negócio: [RN]

**Status:** Aberto  

---

# Conclusão

Os defeitos identificados mostram que:

- A API está funcional e estável  
- Existem oportunidades claras de melhoria em:
  - Padronização (HTTP e mensagens)
  - Segurança
  - Observabilidade (métricas)

