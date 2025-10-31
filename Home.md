# 🙌 Sistema de Controle de Escalas Ministeriais

Este projeto tem como objetivo facilitar a organização das escalas ministeriais da minha igreja, garantindo que nenhuma pessoa seja escalada em mais de um evento no mesmo dia.

APIS: https://github.com/lainepos/portifolio-pessoal-elaine

WEB: https://github.com/lainepos/portifolio-pessoal-elaine-web

Automação de Testes: https://github.com/lainepos/portifolio-pessoal-elaine-web-testes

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



-----------------------
# 🚀 Instruções de Execução do Projeto

## ✅ Pré-requisitos

- O front-end deve estar em execução na porta `4000`: [http://localhost:4000](http://localhost:4000)

---

## 🖥️ Iniciar o Front-end

No diretório do projeto front-end (separado), execute os comandos:

```bash
npm install
npm start

🛠️ Iniciar o Back-end
Instalar dependências:
bash
npm install
Iniciar o servidor:
bash
npm start

⚠️ Por padrão, o back-end está configurado para permitir CORS somente para http://localhost:4000. 
Se o front-end estiver em outra origem, ajuste o arquivo src/index.js ou utilize origin: '*' durante o desenvolvimento.

-----------------------

📚 Documentação da API
Swagger UI: http://localhost:3000/api-docs

Endpoint da API: http://localhost:3000/api

-----------------------

🧪 Observações
Usuário seed inicial disponível:

Usuário: leader1

Senha: password

A persistência de dados é feita em memória:

Reiniciar o servidor zera todos os dados.

Para uso em produção, recomenda-se migrar para um banco de dados persistente.