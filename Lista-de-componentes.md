## Lista de componentes
- **tabela aluno** – armazenará as informações dos estudantes, dentre elas: nome, data de nascimento, cpf, matricula, curso, semestre etc;
- **tabela professor** – armazenará informações dos docentes, dentre elas: nome, data de nascimento, cpf, formação, carga horário etc;
- **tabela cadeira** – armazenará as informações das disciplinas de cada curso, dentre elas: nome, código, pré-requisitos etc;
- **tabela turma** – armazenará as informações de cada turma, dentre elas: nome, capacidade, horário, professor etc;
- **tabela curso** – armazenará as informações de cada curso, dentre elas: nome, semestres, carga horária etc;
- **triggers**:
    - tabela turma – definirá a capacidade máxima de alunos matriculados;
    - tabela cadeira – definirá apenas um professor como ministrante;
