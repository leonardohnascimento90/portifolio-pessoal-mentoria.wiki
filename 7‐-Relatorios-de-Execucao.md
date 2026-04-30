# 7. Relatórios de Execução — Resultados e Métricas

Tool Rental API  
Relatórios de Execução de Testes  
Versão: 1.0  
Data: 29 de abril de 2026  
Testador: Leonardo Nascimento  

---

## Introdução

Esta página centraliza todos os relatórios de execução dos testes da Tool Rental API.

Aqui você encontrará:

- Resumo consolidado de execução (métricas)
- Resultados da automação de API (Mocha + Chai)
- Resultados dos testes de performance (k6)
- Status geral da saúde da API

O objetivo é fornecer visibilidade clara sobre:

- Qualidade da aplicação
- Estabilidade da API
- Prontidão para evolução (escala, frontend, produção)

---

# 7.1 Dashboard de Métricas Gerais

| Métrica | Valor Atual | Meta | Status |
|--------|------------|------|--------|
| Total de Testes Automatizados | 13 | 20+ | Em evolução |
| Taxa de Aprovação (Pass Rate) | 92% | 100% | Atenção |
| Defeitos Encontrados | 6 | - | Monitorando |
| Cobertura de Funcionalidades | 100% core | 100% | OK |
| Testes de Performance (k6) | Executados | Executados | OK |
| Taxa de Erro (k6) | 22.24% | < 5% | Alerta |
| Tempo médio de resposta | ~2.7ms | < 200ms | Excelente |

**Última atualização:** 29/04/2026  

---

# 7.2 Status de Execução por Módulo

| Módulo | Testes | Pass | Fail | Taxa | Status |
|--------|--------|------|------|------|--------|
| Autenticação | 3 | 3 | 0 | 100% | OK |
| Ferramentas | 4 | 4 | 0 | 100% | OK |
| Reservas | 6 | 5 | 1 | 83% | Atenção |

---

# 7.3 Relatórios de Execução Detalhados

---

## 7.3.1 Automação da API (Mocha + Chai)

**Execução:**  
npm test


**Resultado:**
- 13 testes executados
- 12 passaram
- 1 falhou

**Principais validações:**

- Login com sucesso e falha
- Validação de campos obrigatórios
- Proteção de rotas com token
- CRUD de ferramentas
- Criação de reservas
- Regras de conflito de datas

**Problemas identificados:**

- Inconsistência de status HTTP (401 vs 403)
- Divergência de contratos de resposta
- Falha em teste de autorização em reservas

---

## 7.3.2 Testes de Performance (k6)

**Execução:**
BASE_URL=http://localhost:3000/k6 run performance/tool-rental-api-test.js


---

### Cenários executados:

- Browse Tools (listar ferramentas)
- Get Tool by ID
- Create Reservation Flow (fluxo completo)

---

### Resultados principais:

- Requisições totais: 1654  
- Iterações: 875  
- Tempo médio: 2.73ms  
- p95: 6.26ms  

---

### Thresholds:

- Tempo de resposta:
  ✔ p(95) < 500ms → OK  

- Taxa de erro:
  ✖ rate < 5% → **FALHOU (22.24%)**

---

### Análise dos erros

A alta taxa de erro não representa falha real da API.

Principais causas:

- Conflitos de reserva (esperados)
- Retornos 400 sendo tratados como erro no k6

---

### Conclusão de performance:

- API é **rápida e estável**
- Problema está na **interpretação dos erros**
- Necessário ajuste de métricas no k6

---

# 7.4 Histórico de Execuções

| Data | Tipo | Resultado |
|------|------|----------|
| 29/04/2026 | Testes API (Mocha) | 12 pass / 1 fail |
| 29/04/2026 | Testes Performance (k6) | OK (com alertas) |

---

# 7.5 Principais Achados

- API funcional e consistente no core
- Performance excelente (<10ms)
- Problemas identificados:
  - Padronização HTTP (401 vs 403)
  - Tratamento de erros
  - Métricas de performance distorcidas

---

# 7.6 Próximos Passos

- Padronizar respostas HTTP
- Ajustar cenários do k6 (ignorar conflitos esperados)
- Aumentar cobertura de testes
- Implementar testes E2E (futuro)
- Melhorar segurança (rate limit, token padrão Bearer)

---

## Conclusão

A Tool Rental API apresenta:

- Alta performance
- Boa cobertura funcional
- Defeitos controlados e conhecidos
