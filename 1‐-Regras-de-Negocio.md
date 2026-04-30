# 1‐Regras‐de‐Negocio

## 1. Regras de Negócio e Requisitos

Este documento centraliza todas as regras de negócio, limites do sistema e comportamentos esperados da Tool Rental API. Ele serve como a Fonte da Verdade (Source of Truth) para a automação de testes (Mocha, Chai, K6) e para sessões de testes exploratórios.

---

## 1. Autenticação e Login

O acesso ao sistema é restrito e gerenciado via tokens JWT.

RN01.01: Os campos username e password são obrigatórios.

RN01.02: A tentativa de login com campos vazios deve retornar a mensagem:
"Username e password são obrigatórios."

RN01.03: O sistema não deve autorizar o acesso com credenciais inválidas, retornando:
"Credenciais inválidas"

RN01.04: Após login com sucesso, o sistema deve retornar:
- autenticado: true
- token JWT válido

RN01.05 (API): O token deve ser enviado no header Authorization para acesso aos endpoints protegidos.

RN01.06 (Segurança): Requisições sem token devem retornar erro:
HTTP 401 ou 403 (dependendo do endpoint)

RN01.07: Tokens inválidos ou adulterados devem retornar:
"Token inválido."

---

## 2. Ferramentas

Gerenciamento de ferramentas disponíveis para aluguel.

RN02.01: O sistema deve permitir listar todas as ferramentas cadastradas.

RN02.02: O sistema deve permitir buscar uma ferramenta por ID.

RN02.03: Caso a ferramenta não exista, deve retornar:
"Ferramenta não encontrada"

RN02.04: O cadastro de ferramenta deve exigir:
- name (nome)
- category (categoria)
- dailyRate ≥ 0
- weeklyRate ≥ 0

RN02.05: Uma ferramenta deve possuir status válido:

- available
- unavailable
- maintenance

RN02.06: O sistema deve permitir atualizar o status da ferramenta.

RN02.07 (Disponibilidade): Apenas ferramentas com status "available" podem ser reservadas.

RN02.08 (Acesso): O acesso aos endpoints de ferramentas deve exigir autenticação.

RN02.09: Requisições sem token devem retornar erro HTTP 401.

---

## 3. Reservas (Core Business)

Este é o módulo principal do sistema e possui regras críticas.

RN03.01: Uma reserva deve conter:
- toolId válido
- startDate
- endDate

RN03.02 (Validação de Datas): A data final deve ser maior que a data inicial.

RN03.03: Reservas com datas inválidas devem retornar erro:
"Datas inválidas"

RN03.04: Não deve ser possível criar reserva para ferramenta inexistente.

RN03.05 (Conflito): O sistema não deve permitir reservas com sobreposição de datas.

Exemplo:
- Reserva 1: 01/02 → 05/02
- Reserva 2: 03/02 → ❌ inválida

RN03.06: Ao criar uma reserva válida, o sistema deve retornar:
- id
- ferramentaId
- dataInicio
- dataFim
- status

RN03.07: O status da reserva deve ser:

- reserved
- completed
- cancelled

RN03.08 (Integridade): O sistema deve garantir que reservas não sejam parcialmente criadas em caso de erro.

RN03.09 (Acesso): O acesso às reservas deve exigir autenticação.

RN03.10: Requisições sem token devem retornar HTTP 403.

RN03.11 (Consistência): Uma ferramenta não deve estar disponível para múltiplas reservas simultâneas no mesmo período.

---

## 4. Regras Gerais do Sistema

RN04.01: Todas as respostas da API devem estar no formato JSON.

RN04.02: O sistema deve retornar mensagens claras para:
- erros de validação
- recursos não encontrados
- falhas de autenticação

RN04.03: Os códigos HTTP devem seguir o padrão:

- 200 → sucesso
- 201 → recurso criado
- 400 → erro de validação
- 401 → não autenticado
- 403 → acesso proibido
- 404 → recurso não encontrado

RN04.04: O sistema deve garantir consistência dos dados em memória.

RN04.05: Operações devem ser atômicas (sem estados inconsistentes).

---

## 5. Performance e Qualidade

RN05.01: O tempo de resposta esperado deve ser inferior a 500ms.

RN05.02: A taxa de erro aceitável deve ser inferior a 5%.

RN05.03: O sistema deve suportar múltiplas requisições simultâneas (testado via K6).

RN05.04: O sistema deve manter estabilidade mesmo sob carga moderada.

---

## 6. Fluxo Principal do Sistema

Fluxo: Criar reserva

1. Usuário realiza login
2. Recebe token JWT
3. Lista ferramentas disponíveis
4. Seleciona uma ferramenta
5. Informa datas
6. Sistema valida:
   - datas
   - conflito
   - existência da ferramenta
7. Reserva é criada
8. Sistema retorna confirmação

---

## 7. Evoluções Futuras

RN07.01: Persistência em banco de dados

RN07.02: Cadastro de múltiplos usuários

RN07.03: Histórico completo de reservas

RN07.04: Sistema de notificações

RN07.05: Dashboard administrativo