## 1. Visão Geral
Definir como o sistema realiza comunicações com usuários por meio de e-mails e notificações internas, garantindo entrega de informações essenciais do fluxo de agendamento e uso da plataforma.

---

## 2. Envio de E-mails Transacionais

### 2.1 Conceito
E-mails enviados automaticamente pelo sistema após eventos importantes.

---

## 2.2 Eventos que disparam e-mail

### 2.2.1 Cadastro de Usuário
- Disparado após criação de conta
- Objetivo: confirmação de e-mail e liberação de acesso

**Conteúdo:**
- Nome do usuário  
- Mensagem de boas-vindas  
- Link/token de confirmação  

---

### 2.2.2 Aprovação de Cadastro de Médico

**Quando aprovado:**
- E-mail informando aprovação  
- Conta liberada para uso  

**Quando reprovado:**
- E-mail informando reprovação  
- Motivo da reprovação incluído no corpo  
- Orientação para correção e reenvio  

---

### 2.2.3 Agendamento de Consulta

**Enviado para:**
- Paciente

**Conteúdo:**
- Data  
- Horário  
- Especialidade  
- Nome do profissional  
- Local (se aplicável)  
- Código/ID do agendamento  

---

### 2.2.4 Confirmação de Consulta (Comparecimento)

- Enviado **24 horas antes** do atendimento  
- Enviado para: **Paciente**

#### 2.2.4.1 E-mail de confirmação
Solicita que o paciente confirme presença.

#### 2.2.4.2 Notificação no sistema
Exibida dentro da plataforma com a mesma finalidade.

> 📌 Ambos (e-mail e notificação) possuem o **mesmo objetivo e conteúdo**.

**Conteúdo:**
- Data e horário da consulta  
- Nome do profissional  
- Botão de confirmação de presença  

**Regra de status:**
- Se confirmado → status da consulta = **Confirmada**  
- Se não houver resposta → status permanece inalterado  
  - Médico visualiza alerta na agenda  

---

### 2.2.5 Cancelamento de Consulta

**Enviado para:**
- Paciente

**Conteúdo:**
- Informação de cancelamento  
- Quem cancelou (paciente, médico ou admin)  
- Data e horário da consulta cancelada  

---

### 2.2.6 Envio de Agenda do Médico (Resumo Diário)

- Enviado automaticamente para o médico  
- Horário de envio: todos os dias às **22h**  
- Condição de envio: existir **pelo menos 1 consulta agendada** para o dia seguinte  

**Conteúdo:**
- Lista completa de consultas do dia seguinte  
- Horários  
- Nome dos pacientes  
- Especialidades  
- Identificação de cada atendimento  

---

### 2.2.7 Reset de Senha
- Enviado quando usuário solicita redefinição

**Contém:**
- Link seguro com token  
- Prazo de validade  

---
## 2.3 Templates de E-mail

### 2.3.1 Padrão Visual
Todos os e-mails devem seguir identidade visual única:

- Logo da plataforma  
- Cabeçalho padronizado  
- Corpo com:
  - Saudação com nome do usuário  
  - Mensagem objetiva  
  - Informações principais destacadas  
- Rodapé com:
  - Nome da plataforma  
  - Contato de suporte  

---

## 3 Notificações do Sistema (In-App)

### 3.1 Conceito
Alertas exibidos dentro da plataforma para usuários logados.

---

## 3.2 Tipos de Notificação (MVP)

### 3.2.1 Para Pacientes
- Consulta agendada com sucesso  
- Consulta cancelada  
- Lembrete de consulta próxima  
- Solicitação de confirmação de presença (24h antes)  

---

### 3.2.2 Para Médicos
- Consulta cancelada com **1 hora ou menos** para sua realização  

---

### 3.2.3 Para Administradores
- Novo cadastro de médico aguardando aprovação  
- Solicitações administrativas pendentes  

---

## 3.3 Exibição das Notificações
- Ícone de notificações no topo da interface  
- Lista ordenada da mais recente para a mais antiga  
- Status:
  - Não lida  
  - Lida  

---

### 4. Padronização de Conteúdo
- Linguagem clara e formal moderada  
- Sem termos técnicos  
- Datas e horários no padrão brasileiro  
- Não expor dados sensíveis  