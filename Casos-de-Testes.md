<html>
<body>
<!--StartFragment--><google-sheets-html-origin><style type="text/css"><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}--></style>
ID | Casos de testes | Pré-condição | Passos (resumido) | Resultado Esperado
-- | -- | -- | -- | --
BE01 | Validar login com usuário e senha válidos | Usuário cadastrado; endpoint /api/auth/login disponível | Enviar requisição POST com usuário e senha válidos | Autenticação bem-sucedida; retorno de token JWT; código HTTP 200
BE02 | Validar login com usuário ou senha inválidos | Credenciais inválidas | Enviar POST /api/auth/login com credenciais erradas | Rejeição da autenticação; mensagem de erro; código HTTP 401
BE03 | Incluir novo ministério (POST /api/ministries) | Usuário autenticado; backend em execução | Enviar POST com name válido | Ministério criado; payload de resposta contém id e name; código HTTP 201
BE04 | Visualizar lista de ministérios (GET /api/ministries) | Existem ministérios cadastrados | Enviar GET /api/ministries | Retorna lista de ministérios com id e name; código HTTP 200
BE05 | Incluir novo evento (POST /api/events) | Usuário autenticado; ministérios e pessoas existentes | Enviar POST com title, date, ministryId e assignments | Evento criado; campos válidos; código HTTP 201
BE06 | Visualizar evento criado (GET /api/events ou /api/events/:id) | Evento existente | Enviar GET para listar ou buscar pelo id | Retorna evento com dados corretos; assignments incluem personName; código HTTP 200
BE07 | Listar ministérios e eventos agregados (Home) | Dados existentes no banco | Enviar requisição GET /api/home (ou endpoint equivalente) | Retorna ministérios e eventos agregados; dados consistentes; código HTTP 200
BE08 | Criar novo líder (POST /api/people com role=leader) | Usuário autenticado | Enviar POST com name, phone, role=leader | Pessoa criada com role leader; resposta inclui id; código HTTP 201
BE09 | Criar novo membro (POST /api/people com role=member) | Usuário autenticado | Enviar POST com name, phone, role=member | Pessoa criada com role member; telefone salvo; código HTTP 201
BE10 | Atribuir membro a evento (incluir em assignments) | Evento e pessoa existentes | Enviar PUT /api/events/:id incluindo personId em assignments | Pessoa atribuída ao evento; persistência confirmada; código HTTP 200/201
BE11 | Impedir mesma pessoa duplicada em um mesmo evento | Evento existente com um membro já atribuído | Tentar incluir novamente o mesmo personId no assignment | Retornar erro 400; mensagem de validação indicando duplicidade
BE12 | Impedir membro em mais de um evento no mesmo dia | Membro já atribuído a outro evento com mesma data | Criar/editar evento atribuindo o mesmo membro | Backend retorna erro 400 informando conflito de data
BE13 | Editar evento (PUT /api/events/:id) | Evento existente | Enviar PUT com alterações válidas | Evento atualizado com sucesso; validações aplicadas; código HTTP 200
BE14 | Excluir evento (DELETE /api/events/:id) | Evento existente | Enviar DELETE no endpoint do evento | Evento removido; não aparece em listagens; código HTTP 204/200
BE15 | Excluir membro (DELETE /api/people/:id) | Pessoa existente | Enviar DELETE para o endpoint da pessoa | Pessoa removida e desvinculada; código HTTP 204/200
BE16 | Editar cadastro de membro (PUT /api/people/:id) | Pessoa existente | Enviar PUT com novos dados (name, phone, role, ministries) | Dados atualizados; validações aplicadas; código HTTP 200
BE17 | Promover membro para líder (alterar role para leader) | Pessoa existente com role=member | Enviar PUT alterando role=leader | Role alterada; permissões e visibilidade atualizadas; código HTTP 200

<!--EndFragment-->
</body>
</html>