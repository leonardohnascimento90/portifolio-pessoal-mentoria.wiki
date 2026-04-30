# 2 Estrategia de Teste

## Tool Rental API – Estratégia de Teste  
**Versão:** 1.0  
**Data:** 29 de abril de 2026  
**Testador:** Leonardo Nascimento  
**Contexto:** API REST de aluguel de ferramentas  

---

## Introdução

A Estratégia de Teste define como os testes serão realizados na Tool Rental API.

Ela serve como guia técnico e metodológico para todas as atividades de teste, desde o planejamento até a automação.

**Objetivo principal:**  
Garantir cobertura eficiente, detecção precoce de defeitos e estabilidade da API, maximizando a qualidade com os recursos disponíveis.

---

## 2.1 Abordagem Geral de Teste

**Abordagem Híbrida:**  
Combinação entre testes baseados em requisitos (Regras de Negócio) e testes exploratórios.

**Testes orientados a risco:**  
O módulo de **Reservas (RN03)** possui prioridade máxima por ser o core business da aplicação.

**Testes preventivos:**  
Validação antecipada de:
- Regras de negócio
- Contratos de API (Swagger)
- Estrutura de dados

**Testes reativos:**  
Sessões exploratórias para identificar:
- Conflitos de reservas
- Comportamentos inesperados
- Falhas de validação

---

### Níveis de Teste

- Testes de API (principal foco)
- Testes de Integração
- Testes Exploratórios
- Testes de Performance (K6)

---

## 2.1.1 Auditoria de API (Heurística VADER)

A API é validada utilizando a heurística **VADER** para garantir qualidade e resiliência:

**V (Verbs):**  
Validação de métodos HTTP corretos (GET, POST, PATCH)

**A (Authorization):**  
- Validação de JWT  
- Rotas protegidas  
- Respostas corretas (401 / 403)

**D (Data):**  
- Validação de payloads  
- Campos obrigatórios  
- Tipos de dados  
- Datas válidas  

**E (Errors):**  
- Padronização de erros  
- Evitar erro 500  
- Retornos consistentes (400, 404)

**R (Responsiveness):**  
- Tempo de resposta < 500ms  
- Monitorado via K6  

---

## 2.2 Tipos de Testes

| Tipo de Teste | Objetivo | Ferramenta | Prioridade | Cobertura |
|---------------|----------|-----------|------------|-----------|
| Funcional | Validar regras de negócio (RNs) | Mocha + Chai | Alta | 90%+ |
| API | Validar endpoints | Supertest | Alta | 100% |
| Não Funcional | Validação de performance | K6 | Alta | 80% |
| Segurança | Autenticação e autorização | Manual + API | Alta | 85% |
| Exploratórios | Descobrir falhas ocultas | Manual | Alta | Contínuo |
| Regressão | Garantir estabilidade | Mocha (auto) | Média | 80% |
| Validação de Dados | Testar limites e regras | Automatizado | Alta | 90% |

---

## 2.3 Stack Técnica

### Ferramentas Utilizadas

| Camada | Ferramenta | Propósito |
|--------|-----------|----------|
| Testes de API | Supertest | Requisições HTTP |
| Framework de Teste | Mocha | Estrutura dos testes |
| Asserções | Chai | Validação dos resultados |
| Performance | K6 | Testes de carga |
| Autenticação | JWT | Segurança da API |
| Dados | In-memory | Simulação de persistência |
| Documentação | Swagger | Contrato da API |
| Gestão de Testes | GitHub Wiki | Documentação |

---

### Ambiente de Execução

- Ambiente: Local
- Node.js
- Express
- Porta: 3000
- Execução de testes: `npm test`
- Execução performance: `k6 run`

---

## 2.4 Critérios de Risco e Priorização

### Riscos Principais

- Conflito de reservas
- Falha na validação de datas
- Falhas de autenticação (JWT)
- Inconsistência de status de ferramentas
- Alta taxa de erro em carga (K6)

---

### Matriz de Priorização

| Funcionalidade | Impacto | Probabilidade | Prioridade |
|---------------|--------|--------------|------------|
| Autenticação (RN01) | Alto | Média | Alta |
| Ferramentas (RN02) | Médio | Média | Média |
| Reservas (RN03) | Alto | Alta | Crítica |
| Conflito de reservas | Alto | Alta | Crítica |
| Performance (K6) | Alto | Média | Alta |

---

## 2.5 Cobertura de Testes

- Cobertura baseada em Regras de Negócio (RNs)
- Todos os endpoints protegidos testados
- Validação de:
  - Sucesso (200/201)
  - Erros (400/401/403/404)
- Performance validada com K6

---

## 2.6 Métricas de Sucesso

- ✔ 100% dos testes automatizados passando (Mocha)
- ✔ Tempo de resposta médio < 500ms
- ✔ Taxa de erro < 5% (K6)
- ✔ Cobertura funcional > 90%
- ✔ Nenhum erro 500 em execução normal

---

## Referências

1. Regras de Negócio e Requisitos  
3. Plano de Teste  
4. Casos de Teste  

---

**Última atualização:** 29 de abril de 2026  
**Elaborado por:** Leonardo Nascimento