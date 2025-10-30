# Especificação Funcional – Sistema de Controle de Escalas Ministeriais
1. Objetivo

Desenvolver uma API REST para gerenciar escalas ministeriais de uma igreja, garantindo que uma mesma pessoa não seja escalada em mais de um evento no mesmo dia.
A aplicação permitirá o controle de ministérios, eventos e pessoas, com autenticação de líderes responsáveis por gerenciar suas escalas.

2. Escopo do Sistema

O sistema tem como objetivo principal:

Cadastrar ministérios, líderes, pessoas e eventos.

Gerenciar calendário mensal com os eventos e escalas associadas.

Controlar disponibilidade das pessoas, impedindo conflito de escalas no mesmo dia.

Fornecer visualização pública (somente leitura) das escalas e eventos.

Funcionalidades Principais:

Autenticação e Controle de Acesso

Login de líderes de ministério (usuários administradores por ministério).

Pessoas comuns (não líderes) apenas visualizam suas escalas.

Cadastro de Entidades

Ministérios: nome, descrição, líder responsável.

Pessoas: nome, telefone e ministério ao qual pertencem.

Eventos: nome, data, horário, descrição, ministério vinculado.

Escalas: associação entre pessoas e eventos.

Calendário

Exibição do calendário mensal, mostrando os eventos cadastrados.

Possibilidade de criar, editar e excluir eventos (apenas para líderes).

Indicação visual de conflitos (quando tentativa de escalar pessoa em mais de um evento no mesmo dia).

Regras de Negócio

Uma pessoa não pode estar em mais de um evento no mesmo dia.

Apenas líderes autenticados podem cadastrar/editar escalas e eventos.

Pessoas não líderes só podem visualizar suas escalas (sem edição).

Cada evento pertence a um único ministério.

Interface Home (Front-end)

Exibe lista dos ministérios cadastrados.

Lista das pessoas vinculadas a cada ministério.

Visualização do calendário mensal com eventos.

Botão para criar novos eventos (restrito a líderes).