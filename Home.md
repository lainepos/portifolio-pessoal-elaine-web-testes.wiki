# 🙌 Sistema de Controle de Escalas Ministeriais

Este projeto tem como objetivo facilitar a organização das escalas ministeriais da minha igreja, garantindo que nenhuma pessoa seja escalada em mais de um evento no mesmo dia.

---

## 📌 Escopo Inicial

- Criar um sistema de escalas ministeriais com controle de conflitos de datas.
- Exibir um calendário com todos os dias da semana e eventos cadastrados.
- Permitir que líderes de ministério escalem pessoas para eventos, respeitando a regra de não duplicidade por dia.

---

## 🗓️ Visão Geral do Funcionamento

1. O sistema possui um **calendário mensal** com todos os dias da semana.
2. Os **principais eventos** da semana são inseridos no calendário.
3. Cada evento é vinculado a um **ministério específico**.
4. As **pessoas cadastradas** em cada ministério são listadas para seleção.
5. Os **líderes** escolhem quem será escalado para cada evento.
6. O sistema **impede que uma mesma pessoa seja escalada em mais de um evento no mesmo dia**.

---

## 📋 Dados Necessários

Para o funcionamento correto do sistema, é necessário cadastrar:

- ✅ Todos os **ministérios** da igreja
- ✅ Um **calendário mensal** com os dias disponíveis
- ✅ Os **nomes das pessoas** vinculadas a cada ministério

---

## 🏠 Página Inicial (Home)

A interface principal do sistema apresenta:

- Lista de todos os **ministérios cadastrados**
- Lista de **pessoas** vinculadas a cada ministério
- Visualização do **calendário mensal** com os eventos agendados
- Botão para **criar novos eventos** (acesso restrito a líderes)

---

-----------------------
Pré-requisito: o front-end deve estar em execução na porta 4000 (http://localhost:4000).

0. Iniciar o front-end (exemplo)

No diretório do projeto front-end (separado), rode:

```powershell
npm install
npm start
```

1. Instalar dependências do backend:

```powershell
npm install
```

2. Iniciar o servidor backend:

```powershell
npm start
```

Observação: por padrão o backend está configurado para permitir CORS somente para `http://localhost:4000`. Se o seu front estiver em outra origem, ajuste `src/index.js` ou use `origin: '*'` em desenvolvimento.

O Swagger UI ficará disponível em `http://localhost:3000/api-docs` e a API em `http://localhost:3000/api`.

Observações
-----------
- Há um usuário seed inicial: `leader1` / `password`.
- A persistência atualmente é em memória (reiniciar o servidor zera os dados). Para produção, migrar para um banco persistente.

> Este projeto é voltado para uso interno da igreja e busca promover organização, clareza e eficiência na gestão das escalas ministeriais.