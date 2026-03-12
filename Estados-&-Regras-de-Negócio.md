## 1. Visão Geral

Esta wiki define os **estados operacionais das principais entidades do sistema** e as regras que controlam suas transições.

Seu objetivo é garantir:

- Comportamento previsível do sistema  
- Padronização de fluxos  
- Clareza nas regras de bloqueio  
- Base para validações de backend e frontend  

---

## 2. Estados de Usuário

Representa a situação global do usuário no sistema (vinculada ao CPF).

| Estado | Descrição |
|--------|-----------|
| **Ativo** | Usuário pode acessar normalmente o sistema |
| **Suspenso** | Usuário temporariamente impedido de acessar o sistema |
| **Desativado** | Usuário removido logicamente do sistema |

### 2.1 Regras de Transição

**Ativo → Suspenso**
- Violação de regras críticas  
- Inconsistência de identidade (ex.: responsável diferente do informado)  
- Ação administrativa  

**Suspenso → Ativo**
- Após análise administrativa  
- Liberação manual do administrador  

**Ativo/Suspenso → Desativado**
- Quando o usuário solicita exclusão da própria conta  
- Login deixa de ser permitido  
- Usuário passa a ser tratado como inexistente para fins operacionais  

### 2.2 Recriação de Conta Excluída

Caso um usuário que solicitou exclusão realize novo cadastro:

- O CPF pode ser reutilizado  
- O novo cadastro **sobrescreve integralmente** os dados anteriores  
- Histórico operacional anterior não é restaurado automaticamente  
- O sistema passa a considerar apenas o novo registro como válido  

---

## 3. Estados de Perfil

Cada usuário pode possuir **múltiplos perfis independentes**.

### 3.1 Perfil de Paciente

| Estado | Descrição |
|--------|-----------|
| **Ativo** | Pode utilizar o sistema normalmente |
| **Suspenso** | Login bloqueado temporariamente |
| **Desativado** | Perfil permanentemente desativado |

---

### 3.2 Perfil de Médico

| Estado | Descrição |
|--------|-----------|
| **Em análise** | Aguardando aprovação administrativa |
| **Ativo** | Pode atender e visualizar agenda |
| **Reprovado** | Cadastro negado pelo administrador |
| **Suspenso** | Temporariamente impedido de atuar |
| **Desativado** | Perfil permanentemente desativado |

---

### 3.3 Perfil de Administrador

| Estado | Descrição |
|--------|-----------|
| **Ativo** | Pode operar o sistema |
| **Suspenso** | Acesso temporariamente bloqueado |
| **Desativado** | Acesso permanentemente bloqueado |

---

## 4. Estados de Consulta

| Estado | Descrição |
|--------|-----------|
| **Criada** | Consulta registrada no sistema |
| **Aguardando confirmação** | Aguardando confirmação de comparecimento |
| **Confirmada** | Comparecimento confirmado |
| **Cancelada** | Consulta cancelada por paciente, médico ou admin |
| **Reagendada** | Consulta substituída por novo agendamento |
| **Realizada** | Consulta concluída pelo médico |
| **Expirada** | Não comparecimento *(regra futura)* |

### 4.1 Equivalência Operacional

Para regras de negócio:

> **Criada** e **Aguardando confirmação** são tratadas como  
> ➜ **Consulta Agendada**

---

## 5. Regras de Transição de Estados

### 5.1 Consulta

| De | Para | Condição |
|----|------|----------|
| Criada | Aguardando confirmação | Agendamento concluído |
| Aguardando confirmação | Confirmada | Paciente confirma presença |
| Criada / Aguardando confirmação | Cancelada | Cancelamento ≥ 12h antes |
| Criada / Aguardando confirmação | Cancelada | Menor sem confirmação de responsável em 12h |
| Criada / Aguardando confirmação | Reagendada | Paciente altera data |
| Confirmada | Realizada | Médico encerra atendimento |
| Qualquer estado ativo | Cancelada | Cancelamento administrativo |
| Criada / Aguardando confirmação | Expirada | Não comparecimento |

---

### 5.2 Perfil de Médico

| De | Para | Condição |
|----|------|----------|
| Em análise | Ativo | Aprovação administrativa |
| Em análise | Reprovado | Reprovação com justificativa |
| Reprovado | Em análise | Médico corrige dados e reenvia |
| Ativo | Suspenso | Mais de 10 cancelamentos em 30 dias |
| Suspenso | Ativo | Liberação administrativa |
| Ativo / Suspenso | Desativado | Ação administrativa |

---

### 5.3 Perfil de Paciente

| De | Para | Condição |
|----|------|----------|
| Ativo | Suspenso | Inconsistência de responsável em atendimento |
| Suspenso | Ativo | Liberação administrativa |
| Ativo / Suspenso | Desativado | Ação administrativa |

---

## 6. Exceções e Bloqueios de Fluxo

### 6.1 Bloqueios de Agendamento

Não é permitido agendar quando:

- Já existe consulta ativa com o mesmo profissional  
- Intervalo entre consultas é inferior a 30 minutos  
- Agendamento com menos de 12h de antecedência  
- Médico está suspenso  
- Usuário está suspenso ou desativado  

**Exceção:**  
Administrador pode agendar com menos de 12h de antecedência.

---

### 6.2 Bloqueios de Cancelamento

- Cancelamento permitido apenas com **≥ 12h de antecedência**  
- Médico deve justificar cancelamento (mín. 50 caracteres)  

---

### 6.3 Bloqueios por Suspensão

#### Médico suspenso
- Mantém consultas já agendadas  
- Novos horários ficam bloqueados  
- Aviso fixo de conta suspensa no topo do sistema  
- E-mails diários informativos  

#### Paciente suspenso
Após 48h:
- Consultas futuras são canceladas automaticamente  
- E-mails diários informativos  

---

## 7. Auditoria de Estados

Todas as mudanças de estado devem registrar:

- Usuário responsável pela ação  
- Data e hora  
- Estado anterior  
- Novo estado  
- Justificativa (quando aplicável)  