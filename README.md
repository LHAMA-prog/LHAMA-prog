<div align="center">

```
██╗███████╗ █████╗  ██████╗
██║██╔════╝██╔══██╗██╔════╝
██║███████╗███████║██║     
██║╚════██║██╔══██║██║     
██║███████║██║  ██║╚██████╗
╚═╝╚══════╝╚═╝  ╚═╝ ╚═════╝
```

**Sistemas de Informação · UFU · Minas Gerais**

*Aprendendo um pouco sobre tudo.*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/isac8alves)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:isacalves209@gmail.com)

</div>

---

## Sobre mim

Estudante de Sistemas de Informação na UFU com foco em desenvolvimento back-end. Também estou explorando o front-end, para entender as aplicações de ponta a ponta, da interface ao banco de dados. Também dou aulas de programação para iniciantes na Techers. Busco uma oportunidade de estágio na área de desenvolvimento.

Atualmente explorando:

- HTML semântico e CSS (Box Model, Google Fonts)
- Git e GitHub Pages
- JavaScript e React
- Banco de dados com PostgreSQL

---

## Stack

<div align="center">

**Linguagens**

![C](https://img.shields.io/badge/C-A8B9CC?style=flat&logo=c&logoColor=black)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat&logo=dotnet&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat)
![PL/pgSQL](https://img.shields.io/badge/PL%2FpgSQL-336791?style=flat&logo=postgresql&logoColor=white)

**Web**

![HTML](https://img.shields.io/badge/HTML-E34F26?style=flat&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-663399?style=flat&logo=css&logoColor=white)

**Back-end e desktop**

![Java Swing](https://img.shields.io/badge/Java%20Swing-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat&logo=apachemaven&logoColor=white)
![JUnit 5](https://img.shields.io/badge/JUnit%205-25A162?style=flat&logo=junit5&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)

**Banco de dados**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![DBeaver](https://img.shields.io/badge/DBeaver-382923?style=flat&logo=dbeaver&logoColor=white)

**Ambiente**

![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?style=flat)

</div>

---

## Projetos

### 🗄️ Sistema de Evento Científico (SEC)
Projeto final de **Banco de Dados I** (UFU), feito em grupo. Modela o banco de um evento científico (participantes, empresas, palestras, minicursos, inscrições e serviços) e percorre todas as etapas: diagrama EER, mapeamento para o modelo relacional, análise de dependências funcionais e 3FN, e implementação em PostgreSQL.

- Esquema com FKs compostas, `CHECK`, gatilho de restrição adiado (verificado no `COMMIT`) e função para atributo derivado
- 23 testes que provam que cada restrição barra dados inválidos
- Consultas com junções, agregação, `HAVING` e subconsultas aninhadas
- Visões de confidencialidade, disponibilidade e integridade (`WITH CHECK OPTION`)
- Simulação de transações concorrentes, bloqueio e deadlock

`PostgreSQL` `PL/pgSQL` `DBeaver` · [Código](https://github.com/LHAMA-prog/sec-banco-de-dados)

### 🎓 Gestão Universitária
Projeto final de **Programação Orientada a Objetos** (UFU), feito em grupo. Sistema desktop em que a secretaria gerencia alunos, professores, departamentos, cursos, disciplinas, turmas, matrículas e notas.

- Herança, classes abstratas, polimorfismo, interfaces, composição e agregação
- Exceções customizadas exibidas na interface
- Persistência dos dados em arquivo (serialização) e testes com JUnit 5
- Interface gráfica com Swing

`Java 17` `Swing` `Maven` `JUnit 5` · [Código](https://github.com/LHAMA-prog/ProjetoPOO-Gestao-Universidade)

### 🌐 Módulos Techers
Repositório com os projetos que desenvolvi nos módulos da Techers, cada um em sua pasta e com todo o histórico de commits preservado. Publicado no GitHub Pages, com uma página inicial que leva a cada módulo.

[Ver online](https://lhama-prog.github.io/MODULOSTECHERS/) · [Código](https://github.com/LHAMA-prog/MODULOSTECHERS)

- **Módulo 1 · Página "Sobre mim":** página em HTML semântico, com formulário de contato acessível (labels ligados aos campos), validada no W3C e versionada com Git desde o primeiro arquivo. [Ver online](https://lhama-prog.github.io/MODULOSTECHERS/Modulo1-sobre-mim/)
- **Módulo 2 · Cartão de visitas digital:** cartão pessoal em HTML e CSS, com paleta de cores própria, fonte do Google Fonts e espaçamentos com Box Model. Adaptado para celular. [Ver online](https://lhama-prog.github.io/MODULOSTECHERS/Modulo2-cartao/)

### 👨‍🏫 Aulas Techers
Material das aulas de programação que dou para alunos iniciantes na Techers, cada aula com seu próprio README explicando o conteúdo.

- **Oráculo da Sorte:** aula de back-end básico com Python e FastAPI, para alunos de 13 a 17 anos. Um servidor com rotas e parâmetros que responde previsões aleatórias.
- **Loops em JavaScript:** do `for` ao `while`, com exercícios que juntam loops e `if/else`.
- **Estude++:** app escolar (cronômetro Pomodoro, calculadora de notas, controle de faltas) construído na aula de apps com IA.

`Python` `FastAPI` `JavaScript` `HTML` · [Código](https://github.com/LHAMA-prog/AULASTECHERS)
