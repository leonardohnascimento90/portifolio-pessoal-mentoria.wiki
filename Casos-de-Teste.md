# Casos de Teste

## 🔐 Autenticação

### CT-001 - Login com sucesso
**Pré-condição:** Usuário cadastrado  
**Passos:**
1. Acessar login
2. Inserir email e senha válidos
3. Clicar em entrar  
**Resultado esperado:** Usuário autenticado

---

### CT-002 - Login com senha inválida
**Resultado esperado:** Mensagem de erro

---

### CT-003 - Login com usuário inexistente
**Resultado esperado:** Acesso negado

---

### CT-004 - Campos obrigatórios não preenchidos
**Resultado esperado:** Validação de campos obrigatórios

---

## 🛠️ Equipamentos

### CT-010 - Cadastro de equipamento
**Resultado esperado:** Equipamento salvo com sucesso

---

### CT-011 - Cadastro sem nome
**Resultado esperado:** Sistema deve impedir cadastro

---

### CT-012 - Valor negativo de diária
**Resultado esperado:** Validação de valor inválido

---

### CT-013 - Edição de equipamento
**Resultado esperado:** Dados atualizados

---

### CT-014 - Desativar equipamento
**Resultado esperado:** Equipamento não aparece para reserva

---

## 📅 Calendário / Disponibilidade

### CT-020 - Visualizar calendário
**Resultado esperado:** Datas exibidas corretamente

---

### CT-021 - Datas já reservadas bloqueadas
**Resultado esperado:** Não permitir seleção

---

### CT-022 - Seleção de período válido
**Resultado esperado:** Período selecionado corretamente

---

### CT-023 - Seleção com data final menor que inicial
**Resultado esperado:** Erro de validação

---

### CT-024 - Seleção de data passada
**Resultado esperado:** Não permitir reserva

---

## 📦 Reservas

### CT-030 - Criar reserva com sucesso
**Resultado esperado:** Reserva criada

---

### CT-031 - Criar reserva em período ocupado
**Resultado esperado:** Bloqueio da operação

---

### CT-032 - Cancelar reserva futura
**Resultado esperado:** Reserva cancelada

---

### CT-033 - Cancelar reserva já iniciada
**Resultado esperado:** Sistema deve impedir ou alertar

---

### CT-034 - Visualizar reservas do usuário
**Resultado esperado:** Lista correta

---

### CT-035 - Dupla submissão de reserva
**Resultado esperado:** Apenas uma reserva criada

---

## 💰 Cálculo de Valores

### CT-040 - Cálculo de diária
**Resultado esperado:** Valor correto por dia

---

### CT-041 - Cálculo semanal aplicado
**Resultado esperado:** Sistema aplica valor semanal quando vantajoso

---

### CT-042 - Período misto (dias + semana)
**Resultado esperado:** Melhor combinação de preço

---

### CT-043 - Período de 1 dia
**Resultado esperado:** Aplicar valor diário

---

### CT-044 - Exibição do valor antes da confirmação
**Resultado esperado:** Valor exibido corretamente

---

## 🔄 Concorrência / Backend

### CT-050 - Duas reservas simultâneas
**Resultado esperado:** Apenas uma deve ser aceita

---

### CT-051 - Falha de conexão ao salvar reserva
**Resultado esperado:** Mensagem de erro + não persistir dados

---

## 🔐 Segurança básica

### CT-060 - Acesso sem login
**Resultado esperado:** Redirecionamento para login

---

### CT-061 - Usuário comum tentando cadastrar equipamento
**Resultado esperado:** Acesso negado

---

## 🧪 Testes exploratórios (charter)

### CT-070 - Explorar fluxo completo de reserva
**Objetivo:** Identificar falhas não previstas  
**Abordagem:** Navegação livre

---