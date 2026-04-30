# 8. Automação de Testes — Tool Rental API

Versão: 1.0  
Data: 29 de abril de 2026  
Autor: Leonardo Nascimento  

---

## Introdução

Esta página descreve a estratégia e implementação da automação de testes da Tool Rental API.

A automação foi projetada para:

- Validar regras de negócio de forma contínua
- Garantir estabilidade da API
- Detectar regressões rapidamente
- Apoiar evolução segura do sistema

---

# 8.1 Objetivos da Automação

- Cobrir os principais fluxos da API
- Validar contratos HTTP (status + payload)
- Garantir segurança básica (rotas protegidas)
- Simular comportamento real de usuários
- Medir performance sob carga

---

# 8.2 Escopo da Automação

## Incluído:

- Autenticação (login)
- Endpoints de ferramentas
- Endpoints de reservas
- Regras de negócio críticas:
  - Conflito de reservas
  - Validação de datas
  - Validação de existência de recurso
  - Autorização via token

## Não incluído (atual):

- Interface (frontend)
- Testes E2E com navegador
- Integrações externas

---

# 8.3 Stack de Automação

| Camada | Ferramenta | Uso |
|--------|-----------|-----|
| Testes de API | Mocha | Runner de testes |
| Asserções | Chai | Validações |
| HTTP | Chai HTTP | Requisições |
| Performance | k6 | Testes de carga |
| Ambiente | Node.js | Execução |

---

# 8.4 Estrutura de Testes
# 8. Automação de Testes — Tool Rental API

Versão: 1.0  
Data: 29 de abril de 2026  
Autor: Leonardo Nascimento  

---

## Introdução

Esta página descreve a estratégia e implementação da automação de testes da Tool Rental API.

A automação foi projetada para:

- Validar regras de negócio de forma contínua
- Garantir estabilidade da API
- Detectar regressões rapidamente
- Apoiar evolução segura do sistema

---

# 8.1 Objetivos da Automação

- Cobrir os principais fluxos da API
- Validar contratos HTTP (status + payload)
- Garantir segurança básica (rotas protegidas)
- Simular comportamento real de usuários
- Medir performance sob carga

---

# 8.2 Escopo da Automação

## Incluído:

- Autenticação (login)
- Endpoints de ferramentas
- Endpoints de reservas
- Regras de negócio críticas:
  - Conflito de reservas
  - Validação de datas
  - Validação de existência de recurso
  - Autorização via token

## Não incluído (atual):

- Interface (frontend)
- Testes E2E com navegador
- Integrações externas

---

# 8.3 Stack de Automação

| Camada | Ferramenta | Uso |
|--------|-----------|-----|
| Testes de API | Mocha | Runner de testes |
| Asserções | Chai | Validações |
| HTTP | Chai HTTP | Requisições |
| Performance | k6 | Testes de carga |
| Ambiente | Node.js | Execução |

---

# 8.4 Estrutura de Testes
# 8. Automação de Testes — Tool Rental API

Versão: 1.0  
Data: 29 de abril de 2026  
Autor: Leonardo Nascimento  

---

## Introdução

Esta página descreve a estratégia e implementação da automação de testes da Tool Rental API.

A automação foi projetada para:

- Validar regras de negócio de forma contínua
- Garantir estabilidade da API
- Detectar regressões rapidamente
- Apoiar evolução segura do sistema

---

# 8.1 Objetivos da Automação

- Cobrir os principais fluxos da API
- Validar contratos HTTP (status + payload)
- Garantir segurança básica (rotas protegidas)
- Simular comportamento real de usuários
- Medir performance sob carga

---

# 8.2 Escopo da Automação

## Incluído:

- Autenticação (login)
- Endpoints de ferramentas
- Endpoints de reservas
- Regras de negócio críticas:
  - Conflito de reservas
  - Validação de datas
  - Validação de existência de recurso
  - Autorização via token

## Não incluído (atual):

- Interface (frontend)
- Testes E2E com navegador
- Integrações externas

---

# 8.3 Stack de Automação

| Camada | Ferramenta | Uso |
|--------|-----------|-----|
| Testes de API | Mocha | Runner de testes |
| Asserções | Chai | Validações |
| HTTP | Chai HTTP | Requisições |
| Performance | k6 | Testes de carga |
| Ambiente | Node.js | Execução |

---

# 8.4 Estrutura de Testes

tests/
├── auth.test.js
├── equipment.test.js
├── reservation.test.js

performance/
└── tool-rental-api-test.js


---

# 8.5 Automação de API (Mocha + Chai)

## Execução
npm test


---

## Cobertura atual

### Autenticação

- Login válido
- Login inválido
- Campos obrigatórios

---

### Ferramentas

- Listagem de ferramentas
- Busca por ID
- Recurso inexistente (404)
- Proteção de rota (token)

---

### Reservas

- Listagem de reservas
- Criação de reserva válida
- Datas inválidas
- Ferramenta inexistente
- Conflito de reservas
- Acesso sem token

---

## Padrões utilizados

- Testes independentes
- Uso de `before()` para autenticação
- Validação de status HTTP
- Validação de estrutura de resposta

---

## Exemplo de teste

```javascript
it('deve criar uma reserva válida', (done) => {
  chai.request(app)
    .post('/reservations')
    .set('Authorization', token)
    .send({
      toolId: 1,
      startDate: '2023-01-01',
      endDate: '2023-01-02'
    })
    .end((err, res) => {
      expect(res).to.have.status(201);
      expect(res.body).to.have.property('id');
      done();
    });
});


---

# 8.6 Testes de Performance (k6)

## Objetivo
Simular carga real de usuários e validar:
- Tempo de resposta
- Estabilidade da API
- Comportamento sob concorrência


---

## Execução
BASE_URL=http://localhost:3000 k6 run performance/tool-rental-api-test.js
``` id="2ntd9g"

---

## Cenários implementados

### 1. Browse Tools
- Listagem de ferramentas

### 2. Get Tool by ID
- Consulta individual

### 3. Create Reservation Flow
- Fluxo completo:
  - Login
  - Listar ferramentas
  - Escolher ferramenta
  - Criar reserva

---

## Métricas monitoradas

- http_req_duration
- http_req_failed
- tempo de resposta (p95)
- throughput

---

## Resultados

- Tempo médio: ~2.7ms
- p95: ~6ms
- Alta performance geral

---

## Observação importante

Conflitos de reserva (400) são contabilizados como erro no k6.

Isso gera:

- Falso positivo na taxa de erro
- Necessidade de ajuste nos thresholds

---

# 8.7 Boas Práticas Aplicadas

- Separação por domínio (auth, tools, reservations)
- Reutilização de token
- Uso de variáveis de ambiente (BASE_URL)
- Testes rápidos e independentes
- Validação de contratos de API

---

# 8.8 Limitações Atuais

- Uso de banco em memória
- Falta de isolamento completo entre testes
- Ausência de mocks
- Falta de testes E2E

---

# 8.9 Próximos Passos

- Implementar testes E2E (Cypress)
- Adicionar CI/CD (GitHub Actions)
- Melhorar cobertura de testes
- Criar testes negativos mais robustos
- Ajustar métricas do k6
- Implementar testes de segurança

---

# 8.10 Integração com Qualidade

A automação está integrada com:

- Regras de Negócio
- Casos de Teste
- Testes Exploratórios
- Relatórios de Execução

Garantindo:

- Rastreabilidade
- Cobertura
- Confiabilidade

---

## Conclusão

A automação da Tool Rental API garante:

- Alta confiabilidade
- Detecção rápida de falhas
- Base sólida para evolução
