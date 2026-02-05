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
