# Histórias de Usuário

## Aluno / Usuário Geral

### Login Nativo

| Campo                  | Descrição                                                                                                                                 |
|------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| **Título**             | Login Nativo                                                                                                                              |
| **Prioridade**         | Alta                                                                                                                                      |
| **Estimativa**         | 3                                                                                                                                         |
| **História de Usuário**| Como usuário, eu quero realizar login com e-mail/matrícula e senha cadastrados no sistema, para acessar as funcionalidades de acordo com meu perfil. |
| **Critério de Aceitação** | O sistema deve validar as credenciais contra a base de dados do Keycloak. Usuários não cadastrados devem ter a opção de se registrar. |

## Reputação das Turmas

| Campo                   | Descrição                                                                                                                                                                                                 |
|-------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Título**              | Reputação das Turmas                                                                                                                                                                                       |
| **Prioridade**          | Baixa                                                                                                                                                                                                     |
| **Estimativa**          | 3                                                                                                                                                                                                         |
| **História de Usuário** | Como estudante, eu quero visualizar a média de avaliações das turmas e cursos, para entender o desempenho coletivo e o ambiente das turmas que pretendo cursar.                                        |
| **Critério de Aceitação** | O sistema deve permitir a busca por curso/turma e exibir o placar de notas (comportamento, participação, etc.). O estudante não deve ver os comentários privados feitos por professores nem nomes de alunos vinculados às notas. |

<br><br>

## Professor

### Selecionar Turmas

| Campo                   | Descrição                                                                                                                                                                                                 |
|-------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Título**              | Selecionar Turmas                                                                                                                                                                                         |
| **Prioridade**          | Alta                                                                                                                                                                                                      |
| **Estimativa**          | 2                                                                                                                                                                                                         |
| **História de Usuário** | Como professor, eu quero selecionar as turmas nas quais irei dar aula durante o semestre, para que eu possa avaliá-las e acompanhar seus desempenhos. |
| **Critério de Aceitação** | O sistema deve apresentar ao professor uma lista de turmas disponíveis para o semestre, permitindo a seleção de uma ou mais. Após a seleção, o sistema deve salvar a associação entre o professor e as turmas escolhidas. Somente as turmas selecionadas devem aparecer no dashboard e nas funcionalidades de avaliação. O professor não deve conseguir avaliar ou acessar turmas que não tenha selecionado. |


### Visualizar Turmas

| Campo                   | Descrição                                                                                                                                                                                                 |
|-------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Título**              | Visualizar Turmas                                                                                                                                                                                         |
| **Prioridade**          | Alta                                                                                                                                                                                                      |
| **Estimativa**          | 3                                                                                                                                                                                                         |
| **História de Usuário** | Como professor, eu quero poder visualizar as turmas de todos os cursos do IFRN, assim como suas avaliações.                                                                                               |
| **Critério de Aceitação** | O sistema deve exibir uma lista com todos os cursos disponíveis e, ao selecionar um curso, deve mostrar suas turmas associadas. Para cada turma, o sistema deve exibir as notas e avaliações públicas de forma clara e acessível. |


### Avaliar Turmas

| Campo                   | Descrição                                                                                                                                                                                                 |
|-------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Título**              | Avaliar Turmas                                                                                                                                                                                           |
| **Prioridade**          | Média                                                                                                                                                                                                     |
| **Estimativa**          | 5                                                                                                                                                                                                         |
| **História de Usuário** | Como professor, eu quero atribuir notas às turmas com base em critérios como comportamento, uso de celular, frequência, participação e cumprimento de prazos, para gerar uma avaliação coletiva da turma. |
| **Critério de Aceitação** | O sistema deve oferecer um formulário com fatores avaliativos para que o professor registre as notas da turma, salve a avaliação e atualize a média pública da turma. |

### Gerenciar Avaliações

| Campo                   | Descrição                                                                                                                                                                  |
|-------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Título**              | Gerenciar Avaliações                                                                                                                                                       |
| **Prioridade**          | Média                                                                                                                                                                      |
| **Estimativa**          | 5                                                                                                                                                                          |
| **História de Usuário** | Como professor, eu quero poder editar uma avaliação de turma feita incorretamente, para manter os dados precisos.                                                         |
| **Critério de Aceitação** | O sistema deve permitir que o professor visualize suas avaliações anteriores e realize edição ou exclusão, mantendo o registro da última atualização da avaliação. |

### Comentar Turmas

| Campo                   | Descrição                                                                                                                                                                                                 |
|-------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Título**              | Comentar Turmas                                                                                                                                                                                           |
| **Prioridade**          | Média                                                                                                                                                                                                     |
| **Estimativa**          | 5                                                                                                                                                                                                         |
| **História de Usuário** | Como professor, eu quero registrar comentários sobre as turmas nas quais leciono durante o semestre, para anotar observações gerais sobre comportamento, andamento das aulas ou desempenho coletivo da turma. Esses comentários devem ser visíveis apenas para professores. |
| **Critério de Aceitação** | O sistema deve permitir que o professor crie, visualize, edite e exclua comentários associados às turmas que ele leciona. Apenas o professor autor pode gerenciar seus comentários. Os comentários devem estar vinculados à turma correspondente, não serem visíveis para alunos ou usuários não professores, e o sistema deve registrar a data de criação e da última atualização. |

### Visualizar desempenho individual

| Campo                   | Descrição                                                                                                                                                                                                 |
|-------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Título**              | Visualizar desempenho individual                                                                                                                                                                          |
| **Prioridade**          | Alta                                                                                                                                                                                                      |
| **Estimativa**          | 8                                                                                                                                                                                                         |
| **História de Usuário** | Como professor, eu quero visualizar o desempenho individual de cada aluno através de um dashboard, para identificar situações positivas ou críticas com base em notas, reprovações e frequência. |
| **Critério de Aceitação** | O professor deve poder visualizar a lista de alunos da turma e, para cada aluno, ver o I.R.A., a frequência e a situação (bem, atenção ou crítica) em um painel consolidado. |

<br><br>

## Administrador

### Importar Dados de Turmas, Cursos e Alunos  

| Campo                   | Descrição                                                                                                                                                                           |
|-------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Título**              | Importar Dados de Turmas, Cursos e Alunos                                                                                                                                            |
| **Prioridade**          | Alta                                                                                                                                                                                |
| **Estimativa**          | 8                                                                                                                                                                                   |
| **História de Usuário** | Como administrador, eu quero poder importar uma lista de turmas e cursos (via XLSX ou JSON), para que os professores não precisem cadastrar cada turma manualmente. |
| **Critério de Aceitação** | O sistema deve processar o arquivo importado e popular a base de dados com as turmas do semestre atual. |

### Iniciar período de avaliações 

| Campo                   | Descrição                                                                                                                                                                           |
|-------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Título**              | Iniciar período de avaliações                                                                                                                                                       |
| **Prioridade**          | Alta                                                                                                                                                                                |
| **Estimativa**          | 8                                                                                                                                                                                   |
| **História de Usuário** | Como administrador, eu quero poder iniciar o período de avaliações (bimestres) para critérios de turmas no sistema. |
| **Critério de Aceitação** | O sistema deve permitir que o administrador inicie uma nova etapa de avaliações a partir do bimestre informado pelo usuário. |

