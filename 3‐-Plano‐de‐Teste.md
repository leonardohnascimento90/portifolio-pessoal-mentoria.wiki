# 3 Plano de Teste

## Tool Rental API

Plano de Teste do Projeto  
**Versão:** 1.0  
**Data:** 29 de abril de 2026  
**Testador:** Leonardo Nascimento  
**Baseado em:** ISO/IEC/IEEE 29119-3  

---

## 1. Introdução

### 1.1 Objetivo

Este documento estabelece o plano geral de testes para a Tool Rental API, definindo escopo, abordagem, recursos, cronograma, riscos e critérios de aceite para garantir a qualidade do sistema.

**Foco principal:**  
Módulo de **Reservas (RN03)**, com cobertura dos principais fluxos da aplicação.

---

### 1.2 Referências

1. Regras de Negócio e Requisitos  
2. Estratégia de Teste  
3. Casos de Teste  
4. Testes de Performance (K6)  

---

## 2. Escopo dos Testes

### Itens a serem testados:

- Autenticação e Login (RN01)  
- Ferramentas (RN02)  
- Reservas (RN03 – prioridade alta)  

---

### Tipos de testes:

- Funcionais  
- Validações e Limites  
- Testes de Exceção  
- Testes de Segurança (JWT)  
- Testes de API (Mocha + Chai + Supertest)  
- Testes de Performance (K6)  
- Testes Exploratórios  

---

### Fora do escopo atual:

- Interface gráfica (frontend)  
- Testes E2E com navegador  
- Integrações externas  
- Persistência em banco de dados  

---

## 3. Abordagem de Teste

**Abordagem combinada:**  
- Baseada em requisitos (RNs)  
- Testes exploratórios  

**Priorização por risco:**  
- Reservas = Crítica  
- Autenticação = Alta  

---

### Técnicas utilizadas:

- Particionamento de Equivalência  
- Análise de Valores Limite  
- Testes Negativos  
- Testes Baseados em Risco  

---

### Ferramentas:

- Mocha (framework de testes)  
- Chai (asserções)  
- Supertest (requisições HTTP)  
- K6 (testes de performance)  
- GitHub Wiki (documentação)  

---

## 4. Recursos

**Testador:**  
Leonardo Nascimento  

**Ambiente:**  
- Local (localhost)  
- Node.js + Express  

**Ferramentas:**  
- Mocha  
- Chai  
- Supertest  
- K6  
- GitHub  

---

## 5. Cronograma

| Atividade | Período | Status |
|----------|--------|--------|
| Análise de Requisitos | Concluída | ✔ |
| Estratégia de Teste | Concluída | ✔ |
| Plano de Teste | 29/04/2026 | ✔ |
| Casos de Teste | 29/04 a 02/05 | Em andamento |
| Testes Automatizados (API) | Concluído | ✔ |
| Testes de Performance (K6) | Concluído | ✔ |
| Testes Exploratórios | Planejado | ⏳ |
| Ajustes e melhorias | Contínuo | 🔄 |

---

## 6. Riscos e Mitigações

| Risco | Probabilidade | Impacto | Mitigação |
|------|-------------|--------|----------|
| Conflito de reservas | Alta | Alta | Testes de sobreposição |
| Falha na validação de datas | Alta | Alta | Testes de limites |
| Problemas com token JWT | Média | Alta | Testes de autenticação |
| Inconsistência de dados em memória | Média | Média | Testes sequenciais |
| Alta taxa de erro em carga (K6) | Média | Alta | Ajuste de thresholds |

---

## 7. Critérios de Entrada e Saída

### Entry Criteria:

- Regras de Negócio documentadas  
- API funcionando localmente  
- Ambiente configurado  
- Casos de teste definidos  

---

### Exit Criteria:

- ✔ 100% dos testes passando (Mocha)  
- ✔ Taxa de erro < 5% (K6)  
- ✔ Tempo de resposta < 500ms  
- ✔ Cobertura funcional > 90%  
- ✔ Nenhum erro crítico em produção  

---

**Elaborado por:** Leonardo Nascimento – 29/04/2026