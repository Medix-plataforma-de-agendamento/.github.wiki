## 1. Visão Geral
Esta wiki as diretrizes de segurança da plataforma, garantindo proteção de dados, controle de acesso e conformidade com normas de privacidade.
O foco deste documento é regra de negócio e comportamento funcional, sem considerar decisões técnicas ou de arquitetura.

---

## 2. Política de Senhas

### 2.1 Requisitos mínimos
As senhas dos usuários devem conter:

- Mínimo de 8 caracteres  
- Pelo menos 1 letra maiúscula  
- Pelo menos 1 letra minúscula  
- Pelo menos 1 número  
- Pelo menos 1 caractere especial  

---

### 2.2 Regras de segurança
- Senhas armazenadas com hash criptográfico
- Senhas nunca são exibidas em texto aberto
- Token de redefinição de senha:
  - Uso único
  - Possui prazo de expiração
- Bloqueio temporário após múltiplas tentativas inválidas de login

---

## 3. Controle de Permissões

### 3.1 Conceito
O sistema utiliza **controle de acesso baseado em perfil**.

Cada ação disponível na plataforma é restrita conforme o tipo de usuário.

Perfis do sistema:
- Paciente
- Médico
- Administrador

---

## 4. Tabela Oficial de Permissões (MVP)

### 4.1 Paciente
**Pode:**
- Criar conta
- Editar próprios dados
- Agendar consultas
- Reagendar consultas
- Cancelar consultas dentro das regras
- Confirmar presença
- Visualizar histórico de consultas

**Não pode:**
- Acessar dados de outros usuários
- Alterar agendas médicas
- Emitir documentos médicos
- Acessar painel administrativo

---

### 4.2 Médico
**Pode:**
- Acessar agenda própria
- Visualizar dados do paciente atendido
- Iniciar e encerrar consultas
- Registrar anotações clínicas
- Emitir prescrições e documentos
- Cancelar consultas com justificativa

**Não pode:**
- Acessar agenda de outros médicos
- Editar dados administrativos do sistema
- Aprovar cadastros

---

### 4.3 Administrador
**Pode:**
- Gerenciar usuários
- Aprovar ou reprovar médicos
- Suspender e desativar contas
- Gerenciar especialidades
- Gerenciar agendas médicas
- Realizar agendamentos administrativos
- Cancelar consultas administrativamente
- Acessar painel de auditoria

---

## 5. Logs e Auditoria

### 5.1 Objetivo
Garantir rastreabilidade de ações críticas dentro do sistema.

---

### 5.2 Eventos auditáveis
Devem gerar registro de log:

- Login no sistema
- Tentativas de login inválidas
- Alteração de dados cadastrais
- Mudanças de estado (usuário, perfil, consulta)
- Agendamentos, cancelamentos e reagendamentos
- Encerramento de consultas
- Ações administrativas

---

### 5.3 Dados registrados em log
Cada evento deve armazenar:

- Usuário responsável
- Perfil utilizado
- Data e hora
- Tipo de ação executada
- Entidade afetada
- Estado anterior e novo estado (quando aplicável)

---

## 6. LGPD e Privacidade de Dados

### 6.1 Diretrizes de conformidade
O sistema deve seguir princípios de proteção de dados:

- Coleta mínima de dados necessários
- Uso de dados apenas para finalidade assistencial e operacional
- Transparência sobre tratamento de dados
- Proteção contra acessos não autorizados

---

### 6.2 Direitos do titular (paciente e usuários)
O usuário pode:

- Solicitar exclusão da conta
- Atualizar dados cadastrais
- Solicitar acesso aos próprios dados

---

### 6.3 Exclusão de conta
Quando solicitada pelo usuário:

- Conta é desativada
- Login é bloqueado permanentemente
- Usuário passa a ser tratado como inexistente no sistema
- Novo cadastro com mesmo CPF sobrescreve dados anteriores

---

## 7. Sigilo e Acesso a Documentos Sensíveis

### 7.1 Documentos sensíveis incluem:
- Anotações clínicas
- Prescrições médicas
- Documentos anexados ao prontuário
- Dados pessoais e de saúde

---

### 7.2 Regras de acesso
- Pacientes acessam apenas seus próprios documentos
- Médicos acessam apenas documentos de pacientes atendidos por eles
- Administradores não acessam conteúdo clínico, apenas metadados operacionais

---

### 7.3 Proteções adicionais
- Armazenamento seguro
- Acesso autenticado
- Controle por perfil e vínculo com atendimento