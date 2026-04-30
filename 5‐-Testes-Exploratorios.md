# 5. Testes Exploratórios

Versão: 1.0  
Data: 29 de abril de 2026  
Testador: Leonardo Nascimento  

---

## Introdução

Esta seção documenta as sessões de testes exploratórios realizadas na Tool Rental API, utilizando a abordagem **SBTM (Session-Based Test Management)**.

Objetivo:
- Descobrir comportamentos inesperados
- Identar falhas não cobertas por testes automatizados
- Explorar cenários reais de uso da API

---

# Test Charter 1 – Exploração do Módulo de Autenticação (RN01)

**Data e Hora do Início:** 29/04/2026 – 09:00  
**Módulo:** Autenticação  

### Test Charter

Explorar o endpoint de login  
Com diferentes combinações de credenciais, ausência de dados e manipulação de token  
Para identificar falhas de validação, segurança e mensagens de erro  

**Tamanho da Sessão:** 30 minutos  

### Notas

- (I) Login com credenciais válidas retorna token corretamente  
- (I) Login inválido retorna 401 conforme esperado  
- (I) Login sem dados retorna 400 corretamente  
- (O) Token pode ser enviado sem prefixo "Bearer" e ainda é aceito  

### Defeitos Encontrados

- Nenhum defeito crítico encontrado  

### Perguntas

- O token deveria obrigatoriamente seguir o padrão `Bearer`?  

---

# Test Charter 2 – Exploração do Módulo de Ferramentas (RN02)

**Data e Hora do Início:** 29/04/2026 – 09:40  
**Módulo:** Ferramentas  

### Test Charter

Explorar endpoints de listagem e busca de ferramentas  
Com IDs válidos, inválidos e ausência de token  
Para validar controle de acesso, consistência de dados e respostas da API  

**Tamanho da Sessão:** 30 minutos  

### Notas

- (I) Listagem retorna corretamente array de ferramentas  
- (I) Busca por ID válido retorna objeto esperado  
- (I) ID inexistente retorna 404 corretamente  
- (I) Acesso sem token retorna erro (401/403 dependendo do endpoint)  
- (O) Estrutura de resposta usa nomes em português (nome, categoria, etc.)  

### Defeitos Encontrados

- Defeito #001 – Inconsistência de status HTTP:
  - Alguns endpoints retornam **401**
  - Outros retornam **403** para ausência de token  

### Perguntas

- Deve haver padronização entre 401 e 403?  

---

# Test Charter 3 – Exploração do Módulo de Reservas (RN03)

**Data e Hora do Início:** 29/04/2026 – 10:30  
**Módulo:** Reservas  

### Test Charter

Explorar a criação de reservas  
Com datas inválidas, conflitos e ferramentas inexistentes  
Para identificar falhas de validação, regras de negócio e integridade de dados  

**Tamanho da Sessão:** 40 minutos  

### Notas

- (I) Reserva válida é criada corretamente (201)  
- (I) Datas inválidas são bloqueadas (400)  
- (I) Ferramenta inexistente retorna 404  
- (I) Conflito de reserva é corretamente bloqueado  
- (O) Alta taxa de conflitos sob carga (esperado no teste de performance)  

### Defeitos Encontrados

- Defeito #002 – Mensagem de erro inconsistente em conflitos:
  - Algumas respostas retornam mensagens diferentes para o mesmo erro  

### Perguntas

- O sistema deve retornar um código específico para conflito (ex: 409)?  

---

# Test Charter 4 – Exploração de Segurança (API)

**Data e Hora do Início:** 29/04/2026 – 11:30  
**Módulo:** Segurança / API  

### Test Charter

Explorar vulnerabilidades básicas da API  
Com manipulação de tokens, payloads inválidos e ausência de headers  
Para identificar riscos de segurança e falhas de validação  

**Tamanho da Sessão:** 30 minutos  

### Notas

- (I) Token inválido retorna 401 corretamente  
- (I) Token ausente bloqueia acesso  
- (O) API aceita token sem prefixo Bearer  
- (O) Não há limitação de tentativas de login  

### Defeitos Encontrados

- Defeito #003 – Falta de proteção contra brute force no login  

### Perguntas

- Deve existir limite de tentativas de login?  
- Deve ser implementado rate limiting?  

---

# Test Charter 5 – Exploração de Performance (Observacional)

**Data e Hora do Início:** 29/04/2026 – 12:10  
**Módulo:** Performance (K6)  

### Test Charter

Observar comportamento da API sob carga  
Com múltiplos usuários simulados criando reservas  
Para identificar gargalos, falhas e comportamento sob stress  

**Tamanho da Sessão:** 40 minutos  

### Notas

- (I) Tempo de resposta excelente (< 10ms média)  
- (O) Alta taxa de falhas (~22%) devido a conflitos de reserva  
- (I) Nenhum erro 500 identificado  
- (I) Sistema se mantém estável sob carga  

### Defeitos Encontrados

- Defeito #004 – Métrica de erro inflada por conflitos esperados  

### Perguntas

- Conflitos devem ser considerados erro (4xx) ou comportamento esperado?  

---

# Próximos Test Charters Planejados

- Exploração de criação/edição de ferramentas (CRUD completo)  
- Testes exploratórios focados em concorrência de reservas  
- Testes de segurança avançados (JWT manipulation, replay attack)  
- Testes de consistência de dados (estado das ferramentas após reserva)  
- Testes de integração com banco de dados (futuro)  

---

# Conclusão

Os testes exploratórios permitiram:

- Identificar inconsistências de API (401 vs 403)  
- Validar robustez do fluxo de reservas  
- Detectar oportunidades de melhoria em segurança  
- Entender comportamento real sob carga (K6)  

A abordagem exploratória complementa os testes automatizados e aumenta significativamente a cobertura de riscos do sistema.