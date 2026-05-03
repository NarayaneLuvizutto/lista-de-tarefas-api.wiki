
| Código | Caso de Teste | Resultado esperado |
|---|---|---|
| CT-USU-001 | Cadastrar usuário com nome, email e senha válidos | Deve retornar `201 Created` e os dados do usuário cadastrado, sem retornar a senha |
| CT-USU-002 | Cadastrar usuário sem informar nome | Deve retornar `400 Bad Request` com mensagem indicando que o nome deve ter pelo menos 2 caracteres |
| CT-USU-003 | Cadastrar usuário com nome maior que 300 caracteres | Deve retornar `400 Bad Request` com mensagem indicando limite máximo do nome |
| CT-USU-004 | Cadastrar usuário sem informar email | Deve retornar `400 Bad Request` com mensagem de email inválido |
| CT-USU-005 | Cadastrar usuário com email em formato inválido | Deve retornar `400 Bad Request` com mensagem de email inválido |
| CT-USU-006 | Cadastrar usuário com email maior que 300 caracteres | Deve retornar `400 Bad Request` com mensagem indicando limite máximo do email |
| CT-USU-007 | Cadastrar usuário sem informar senha | Deve retornar `400 Bad Request` com mensagem indicando que a senha deve ter pelo menos 6 caracteres |
| CT-USU-008 | Cadastrar usuário com senha maior que 100 caracteres | Deve retornar `400 Bad Request` com mensagem indicando limite máximo da senha |
| CT-USU-009 | Cadastrar usuário com email já existente | Deve retornar `409 Conflict` com mensagem informando que o email já está cadastrado |
| CT-LOG-001 | Realizar login com email e senha válidos | Deve retornar `200 OK`, token, tipo `Bearer` e tempo de expiração |
| CT-LOG-002 | Realizar login com email inválido | Deve retornar `401 Unauthorized` com mensagem de não autorizado |
| CT-LOG-003 | Realizar login com senha inválida | Deve retornar `401 Unauthorized` com mensagem de não autorizado |
| CT-LOG-004 | Realizar login sem informar email | Deve retornar `400 Bad Request` informando que email e senha são obrigatórios |
| CT-LOG-005 | Realizar login sem informar senha | Deve retornar `400 Bad Request` informando que email e senha são obrigatórios |
| CT-LOG-006 | Realizar login sem informar email e senha | Deve retornar `400 Bad Request` informando que email e senha são obrigatórios |
| CT-LOG-007 | Realizar login com usuário inexistente | Deve retornar `401 Unauthorized` com mensagem de não autorizado |
| CT-TAR-001 | Criar tarefa com token válido e dados obrigatórios preenchidos | Deve retornar `201 Created` com os dados da tarefa e status inicial `Em aberto` |
| CT-TAR-002 | Criar tarefa sem token | Deve retornar `401 Unauthorized` com mensagem de não autorizado |
| CT-TAR-003 | Criar tarefa com token inválido | Deve retornar `401 Unauthorized` com mensagem de não autorizado |
| CT-TAR-004 | Criar tarefa sem descrição | Deve retornar `400 Bad Request` informando que descrição é obrigatória |
| CT-TAR-005 | Criar tarefa sem detalhes | Deve retornar `400 Bad Request` informando que detalhes são obrigatórios |
| CT-TAR-006 | Criar tarefa sem data | Deve retornar `400 Bad Request` informando que a data deve estar no formato `YYYY-MM-DD` |
| CT-TAR-007 | Criar tarefa com descrição maior que 300 caracteres | Deve retornar `400 Bad Request` |
| CT-TAR-008 | Criar tarefa com detalhes maiores que 500 caracteres | Deve retornar `400 Bad Request` |
| CT-TAR-009 | Criar tarefa com data em formato inválido | Deve retornar `400 Bad Request` informando o formato esperado da data |
| CT-TAR-010 | Listar tarefas em aberto | Deve retornar `200 OK` com lista de tarefas filtrada pelo status `Em aberto` |
| CT-TAR-011 | Listar tarefas concluídas | Deve retornar `200 OK` com lista de tarefas filtrada pelo status `Concluído` |
| CT-TAR-012 | Listar tarefas sem token | Deve retornar `401 Unauthorized` |
| CT-TAR-013 | Listar tarefas com token inválido | Deve retornar `401 Unauthorized` |
| CT-TAR-014 | Buscar tarefa existente por ID | Deve retornar `200 OK` com os dados da tarefa |
| CT-TAR-015 | Buscar tarefa concluída por ID | Deve retornar `200 OK` com os dados da tarefa concluída |
| CT-TAR-016 | Buscar tarefa com ID inexistente | Deve retornar `404 Not Found` com mensagem de tarefa não encontrada |
| CT-TAR-017 | Buscar tarefa por ID sem token | Deve retornar `401 Unauthorized` |
| CT-TAR-018 | Buscar tarefa por ID com token inválido | Deve retornar `401 Unauthorized` |
| CT-TAR-019 | Alterar tarefa existente com dados válidos | Deve retornar `200 OK` com descrição, detalhes e data atualizados |
| CT-TAR-020 | Alterar tarefa sem token | Deve retornar `401 Unauthorized` |
| CT-TAR-021 | Alterar tarefa com token inválido | Deve retornar `401 Unauthorized` |
| CT-TAR-022 | Alterar tarefa com ID inexistente | Deve retornar `404 Not Found` |
| CT-TAR-023 | Alterar tarefa com descrição vazia | Deve retornar `400 Bad Request` informando que descrição é obrigatória |
| CT-TAR-024 | Alterar tarefa com detalhes vazios | Deve retornar `400 Bad Request` informando que detalhes são obrigatórios |
| CT-TAR-025 | Alterar tarefa com data vazia | Deve retornar `400 Bad Request` informando o formato esperado da data |
| CT-TAR-026 | Alterar tarefa com descrição maior que 300 caracteres | Deve retornar `400 Bad Request` |
| CT-TAR-027 | Alterar tarefa com detalhes maiores que 500 caracteres | Deve retornar `400 Bad Request` |
| CT-TAR-028 | Alterar tarefa com data em formato inválido | Deve retornar `400 Bad Request` informando o formato esperado da data |
| CT-TAR-029 | Alterar status de tarefa de `Em aberto` para `Concluído` | Deve retornar `200 OK` com o status atualizado |
| CT-TAR-030 | Alterar status de tarefa de `Concluído` para `Em aberto` | Deve retornar `200 OK` com o status atualizado |
| CT-TAR-031 | Alterar status sem token | Deve retornar `401 Unauthorized` |
| CT-TAR-032 | Alterar status com token inválido | Deve retornar `401 Unauthorized` |
| CT-TAR-033 | Alterar status de tarefa inexistente | Deve retornar `404 Not Found` |
| CT-TAR-034 | Alterar status com valor inválido | Deve retornar `400 Bad Request` com mensagem de status inválido |
| CT-TAR-035 | Alterar status com valor vazio | Deve retornar `400 Bad Request` com mensagem de status inválido |
| CT-TAR-036 | Excluir tarefa existente | Deve retornar `204 No Content` e a tarefa não deve mais ser encontrada |
| CT-TAR-037 | Excluir tarefa sem token | Deve retornar `401 Unauthorized` |
| CT-TAR-038 | Excluir tarefa com token inválido | Deve retornar `401 Unauthorized` |
| CT-TAR-039 | Excluir tarefa com ID inexistente | Deve retornar `404 Not Found` |

