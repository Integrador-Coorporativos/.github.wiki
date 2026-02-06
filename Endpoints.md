## AcademicService

### Desempenho

| Endpoint           | Método     | Descrição                |Resposta de sucesso        | Resposta de erro |
|--------------------|------------|--------------------------|--------------------------|-------------------|
| /api/performance  | POST | Cadastrar desempenho do aluno    |201| 400, 401, 404, 500 |
| /api/performance/student/{id}  | GET| Obter desempenho individual do aluno    |200| 401, 404, 500 |
| /api/performance/student/all | GET | Listar desempenho de todos os alunos | 200 | 401 |
| /api/performance/class/{id} | PUT | Atualizar desempenho individual de um aluno | 200 | 400, 401, 404, 500 | 
| /api/performance/class/{id}/{year}/bimestre/{bimestre} | GET | Obter desempenho coletivo da turma por período | 200 | 400, 401, 404, 500 |
| /api/performance/class/all  | GET | Listar classificação de todas as turmas    |200 | 401 |

***

### Avaliações
| Endpoint           | Método     | Descrição                |Resposta de sucesso        | Resposta de erro |
|--------------------|------------|--------------------------|--------------------------|-------------------|
| /api/evaluations  | GET | Listar todas as avaliações    |200| 500 |
| /api/evaluations  | POST| Criar nova avaliação para uma turma    |201| 400, 409, 500 |
| /api/evaluations/{id} | GET | Buscar avaliação por ID | 200 | 404, 500 |
| /api/evaluations/{id} | PUT | Atualizar avaliação existente | 200 | 400, 401, 404, 500 | 
| /api/evaluations/{id} | DELETE | Excluir avaliação | 204 | 401, 404, 500 |
| /api/evaluations/class/{id}  | GET | Listar avaliações de uma turma    |200 | 404, 500 |
| /api/evaluations/dashboard/metrics | GET | Retornar métricas do dashboard | 200 | — |

***

### Cursos
| Endpoint           | Método     | Descrição                |Resposta de sucesso        | Resposta de erro |
|--------------------|------------|--------------------------|--------------------------|-------------------|
| /api/courses  | GET | Listar todos os cursos    |200| 401, 500 |
| /api/courses  | POST| Criar novo curso    |201| 400, 401, 409, 500 |
| /api/courses/{id} | GET | Buscar curso por ID | 200 | 401, 404, 500 |
| /api/courses/{id} | PUT | Atualizar curso | 200 | 400, 401, 404, 500 | 
| /api/courses/{id} | DELETE | Remover curso | 204 | 401, 404, 500 |
| /api/courses/panel  | GET | Resumo estatístico dos cursos para painel    |200 | 403, 500 |

***

### Classes
| Endpoint           | Método     | Descrição                |Resposta de sucesso        | Resposta de erro |
|--------------------|------------|--------------------------|--------------------------|-------------------|
| /api/classes  | GET | Listar todas as turmas    |200| 401 |
| /api/classes  | POST| Criar nova turma    |201| 401, 404|
| /api/classes/{id} | GET | Buscar turma por ID | 200 | 401, 404, 500 |
| /api/classes/{id} | PUT | Atualizar turma | 200 | 400, 401, 404| 
| /api/classes/{id} | DELETE | Remover turma | 204 | 404 |
| /api/classes/{id}/professor  | PATCH | Vincular professor logado à turma    |200 | 400, 401, 404|
| /api/classes/panel | GET | Listar turmas para o painel | 200 | 401, 403, 500 |
| /api/classes/my-classes | GET | Listar turmas do professor logado | 200 | 204, 401 |

***

### Comentários
| Endpoint           | Método     | Descrição                |Resposta de sucesso        | Resposta de erro |
|--------------------|------------|--------------------------|--------------------------|-------------------|
| /api/classes/{classId}/comments  | GET | Listar comentários da turma    |200| 401, 404|
| /api/classes/{classId}/comments  | POST| Criar comentário para a turma    |201| 400, 401, 404|
| /api/classes/{classId}/comments/{commentId} | PUT | Editar comentário existente | 200 | 400, 401, 403, 404 |
| /api/classes/{classId}/comments/{commentId} | DELETE | Remover comentário | 204 | 401, 403, 404| 

***

### Painel de Controle
| Endpoint           | Método     | Descrição                |Resposta de sucesso        | Resposta de erro |
|--------------------|------------|--------------------------|--------------------------|-------------------|
| /api/admin-panel/evaluation-periods/start  | POST | Iniciar novo ciclo de avaliação    |200| 400, 422, 500 |
| /api/admin-panel/evaluation-periods/end-current  | PATCH | Encerrar ciclo de avaliação atual    |200| 400, 403, 500|
| /api/admin-panel/evaluation-periods/active | GET | Buscar período de avaliação ativo | 200 | 204, 401 |
| /api/admin-panel/students | GET | Listar todos os alunos | 200 | 401| 
| /api/admin-panel/professor | GET | Listar todos os professores | 200 | 401 |

***

## ImportAndReportService

### Processamento de Planilhas
| Endpoint           | Método     | Descrição                |Resposta de sucesso        | Resposta de erro |
|--------------------|------------|--------------------------|--------------------------|-------------------|
| /api/processing/uploadImage  | POST | Upload de imagem (.jpeg/.png) e salva em bucket com referência    |201| 400, 422, 500 |
| /api/processing/uploadFile  | POST| Upload de planilha (.xlsx/.csv) e processamento para atualizar registros    |201| 400, 422, 500|
| /api/processing/template | GET | Baixar template de planilha (.xlsx/.csv) | 200 | 500 |
| /api/processing/imports | GET | Listar histórico de uploads/importações | 200 | 500| 
| /api/processing/imports/{id} | GET | Buscar detalhes de uma importação específica | 200 | 404, 500|
| /api/processing/imports/{id} | DELETE | Excluir registro do histórico de importação | 204 | 404, 500|