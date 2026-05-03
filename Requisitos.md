# 1. Requisitos Funcionais (RF)

RF01 - Cadastro de Usuários: O sistema deve permitir o cadastro de novos usuários informando “nome”, “email” e “senha”;

RF02 - Autenticação: O sistema deve permitir o login de usuários via email e senha;

RF03 - Inclusão de Tarefas: A API deve permitir incluir uma nova tarefa;

RF04 - Exclusão de Tarefas: A API deve permitir excluir uma tarefa;

RF05 - Edição de Tarefas: A API deve permitir editar uma tarefa;

RF06 - Detalhes da Tarefa: Cada tarefa deve ter os campos "Descrição", "Detalhes", "Data";

RF07 - Status da Tarefa: Ao incluir uma tarefa, a mesma deve possuir o status "Em aberto" e o usuário pode mudar a mesma para “Concluído”;

RF08 - Lista de Tarefas em Aberto: O usuário deve conseguir ver uma lista com todas as tarefas em aberto;

RF09 - Lista de Tarefas Concluídas: O usuário deve conseguir ver uma lista com todas as tarefas em concluídas;

# 2. Requisitos Não Funcionais (RNF)

RNF01 - Stack e Framework: O backend deve ser desenvolvido exclusivamente em JavaScript utilizando a framework Express;

RNF02 - Estrutura de Código: A aplicação deve obrigatoriamente seguir a arquitetura dividida em Controllers, Services e Models;

RNF03 - Documentação Viva: A API deve ser integralmente documentada via Swagger, acessível em uma rota específica (ex: /api-docs), detalhando schemas de requisição e resposta;

RNF04 - Persistência de Dados: O banco de dados deve ser implementado em memória local (estruturas de dados da própria linguagem/framework);

RNF05 - Segurança de Sessão: O sistema de login deve utilizar tokens JWT (JSON Web Token) para gerenciar a autenticação e autorização das requisições;

RNF06 - Formato de Comunicação: A API deve receber e retornar dados exclusivamente no formato JSON;

