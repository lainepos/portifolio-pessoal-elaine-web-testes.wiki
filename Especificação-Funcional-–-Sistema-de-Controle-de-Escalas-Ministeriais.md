# 🛠️ Especificação Funcional – Sistema de Controle de Escalas Ministeriais

## 📌 1. Objetivo

Desenvolver uma API REST para gerenciar escalas ministeriais de uma igreja, garantindo que uma mesma pessoa não seja escalada em mais de um evento no mesmo dia.

A aplicação permitirá o controle de ministérios, eventos e pessoas, com autenticação de líderes responsáveis por gerenciar suas escalas.

---

## 🎯 2. Escopo do Sistema

O sistema tem como objetivos principais:

- Cadastrar ministérios, líderes, pessoas e eventos
- Gerenciar um calendário mensal com os eventos e escalas associadas
- Controlar a disponibilidade das pessoas, impedindo conflitos de escala no mesmo dia
- Fornecer visualização pública (somente leitura) das escalas e eventos

---

## ⚙️ Funcionalidades Principais

### 🔐 Autenticação e Controle de Acesso

- Login de líderes de ministério (usuários administradores por ministério)
- Pessoas comuns (não líderes) apenas visualizam suas escalas

### 🧱 Cadastro de Entidades

#### Ministérios

- Nome
- Descrição
- Líder responsável

#### Pessoas

- Nome
- Telefone
- Ministério ao qual pertencem

#### Eventos

- Nome
- Data e horário
- Descrição
- Ministério vinculado

#### Escalas

- Associação entre pessoas e eventos

### 📅 Calendário

- Exibição do calendário mensal, mostrando todos os eventos cadastrados
- Possibilidade de criar, editar e excluir eventos (restrito a líderes)
- Indicação visual de conflitos, quando há tentativa de escalar uma pessoa em mais de um evento no mesmo dia

---

## 📏 Regras de Negócio

- Uma pessoa não pode estar em mais de um evento no mesmo dia
- Apenas líderes autenticados podem cadastrar ou editar escalas e eventos
- Pessoas não líderes só podem visualizar suas escalas (sem permissão de edição)
- Cada evento pertence a um único ministério

---

## 🏠 Interface Home (Front-end)

A tela inicial do sistema deve conter:

- Lista de todos os ministérios cadastrados
- Lista das pessoas vinculadas a cada ministério
- Visualização do calendário mensal com os eventos agendados
- Botão para criar novos eventos (acesso restrito a líderes)