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
