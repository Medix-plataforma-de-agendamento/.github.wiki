## 1. Visão Geral

Esta wiki descreve as **funcionalidades administrativas do Medix**, responsáveis pela gestão de usuários, médicos, especialidades, agendas e configurações operacionais do sistema.

O foco deste documento é **funcional e de negócio**, descrevendo responsabilidades, regras e limites de atuação do perfil **Administrador**.

---

## 2. Aprovação de Cadastro de Médicos

### 2.1 Modelo de Aprovação

* A aprovação de médicos é **100% manual**
* Apenas usuários com perfil **Administrador** podem realizar a análise

### 2.2 Estados do Perfil Médico

* **Aguardando aprovação**
* **Aprovado**
* **Reprovado**

### 2.3 Ações do Administrador

O administrador pode:

* **Aprovar** o cadastro do médico
* **Reprovar** o cadastro do médico

#### Reprovação

* A reprovação **exige justificativa obrigatória**
* A justificativa deve ser:

  * Texto livre
  * Mínimo de **50 caracteres**
* O perfil é atualizado para **Reprovado**

Após reprovação:

* O médico pode **editar seus dados**
* Reenviar para análise
* O status retorna para **Aguardando aprovação**

### 2.4 Notificações

* Em ambos os casos (aprovação ou reprovação):

  * Um **e-mail é enviado ao médico**
* Em caso de reprovação:

  * O **motivo da reprovação** é incluído no e-mail

### 2.5 SLA de Análise

* O prazo máximo para análise administrativa é de **10 dias úteis**
* A lista de médicos pendentes deve ser exibida ao administrador:

  * Ordenada do **mais antigo para o mais recente**
  * Exibindo o **prazo restante** para conclusão da análise

---

## 3. Gerenciamento de Usuários

### 3.1 Permissões do Administrador

O administrador pode:

* Criar usuários
* Editar dados de qualquer perfil
* Resetar senha de usuários
* Desativar perfis individualmente

### 3.2 Desativação de Perfis

* A desativação:

  * É realizada por perfil (Paciente, Médico ou Administrador)
  * Impede novos logins naquele perfil
* Não existe exclusão de usuários

### 3.3 Visualização por CPF

* O administrador pode visualizar **todos os perfis vinculados ao mesmo CPF**
* A visualização ocorre:

  * Em uma única consulta
  * Com **abas separadas por perfil**

### 3.4 Auditoria

* **Todas as ações administrativas** devem gerar auditoria, incluindo:

  * Criação de usuários
  * Edição de dados
  * Reset de senha
  * Desativação de perfil

---

## 4. Gerenciamento de Especialidades

### 4.1 Criação e Manutenção

* Especialidades são **criadas exclusivamente pelo administrador**
* Cada especialidade possui obrigatoriamente:

  * Nome
  * Descrição
  * Duração padrão da consulta

### 4.2 Edição e Desativação

* O administrador pode:

  * Editar especialidades
  * Alterar a duração padrão
  * Desativar especialidades

### 4.3 Impacto das Alterações

* Alteração do **nome**:

  * Reflete automaticamente em todos os médicos vinculados
* Alteração da **duração padrão**:

  * Não altera médicos já cadastrados
  * Serve apenas como **sugestão para novos vínculos**

### 4.4 Regras de Vínculo

* Não pode existir médico sem especialidade vinculada
* Um médico pode possuir **múltiplas especialidades**

---

## 5. Gerenciamento de Agendas

### 5.1 Permissões Administrativas

O administrador pode:

* Criar agenda para médicos
* Editar agendas existentes
* Bloquear horários específicos

### 5.2 Bloqueios

* Bloqueios podem ser aplicados a horários específicos da agenda
* Horários bloqueados não ficam disponíveis para agendamento

### 5.3 Cancelamento Administrativo

* O administrador pode **cancelar consultas em nome do médico**
* O cancelamento exige:

  * Justificativa obrigatória
* A justificativa é apresentada ao paciente

### 5.4 Agendamentos com Regras Diferenciadas

* O administrador pode realizar agendamentos:

  * Com menos de **12 horas de antecedência**
* Essa permissão é exclusiva do perfil administrador

---

## 6. Auditoria e Rastreabilidade

Devem gerar auditoria obrigatoriamente:

* Aprovação e reprovação de médicos
* Justificativas administrativas
* Alterações de usuários
* Alterações de especialidades
* Alterações de agendas
* Cancelamentos realizados pelo administrador

Cada registro de auditoria deve conter:

* Data e hora
* Usuário administrador responsável
* Ação realizada

---

Esta wiki deve ser mantida atualizada sempre que houver alteração nas regras administrativas do sistema.
