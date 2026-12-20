# GuardAI: Agente Inteligente para Cibersegurança e Análise de Vulnerabilidades

## Sobre o Projeto

Este projeto foi desenvolvido como parte do desafio prático do **Bootcamp Santander - Cibersegurança do Zero à Prática**, promovido pela Digital Innovation One (DIO).

O objetivo foi evoluir o DIO Agent por meio da criação de habilidades especializadas (*Skills*), arquivos de conhecimento e ajustes de persona, transformando-o em um agente capaz de conduzir análises de segurança de forma estruturada, com postura defensiva e foco na identificação, avaliação e mitigação de vulnerabilidades.

Uma das propostas do projeto foi explorar a especialização de agentes por meio de arquivos de instruções e conhecimento, sem a necessidade de treinar um novo modelo.

**Uma adaptação na execução:** diferente da demonstração apresentada nas aulas, que utilizou o Hermes pelo terminal do VS Code, optei por utilizar o Google Antigravity, Harness que já utilizava para executar o DIO Agent. Dessa forma, consegui realizar todas as etapas do desafio diretamente nesse ambiente.

## 1. Análise de Vulnerabilidade: SQL Injection

Para iniciar a atividade, foi criado o arquivo `app.py`, dentro da pasta `agent/`, contendo uma função de autenticação que realiza uma consulta ao banco de dados SQLite.

A consulta SQL utilizava *f-strings* para inserir diretamente os valores informados pelo usuário, criando uma vulnerabilidade de **SQL Injection**.

### Código vulnerável

```python
import sqlite3


def fazer_login(usuario, senha):
    conexao = sqlite3.connect('banco_de_dados.db')
    cursor = conexao.cursor()

    query = f"SELECT * FROM usuarios WHERE username = '{usuario}' AND password = '{senha}'"

    cursor.execute(query)
    resultado = cursor.fetchone()
    conexao.close()

    if resultado:
        return "Acesso Permitido!"
    else:
        return "Acesso Negado."
```

### Análise com o DIO Agent

Foi solicitado ao agente que atuasse como especialista em AppSec, analisando o arquivo, identificando possíveis vulnerabilidades, explicando como poderiam ser exploradas, relacionando-as às técnicas do MITRE ATT&CK e propondo uma correção segura.

O agente realizou a análise do código e identificou a vulnerabilidade de SQL Injection, apresentando os riscos envolvidos e uma versão corrigida da implementação.

![analise-1](Imagens/01-analise-1.png)

![analise-2](Imagens/02-analise-2.png)

![analise-3](Imagens/03-analise-3.png)

### Correção aplicada

O código foi atualizado para utilizar consultas parametrizadas, evitando que os dados fornecidos pelo usuário sejam interpretados como parte da instrução SQL.

```python
import sqlite3

def fazer_login(usuario, senha):
    conexao = sqlite3.connect('banco_de_dados.db')
    cursor = conexao.cursor()

    query = "SELECT * FROM usuarios WHERE username = ? AND password = ?"

    cursor.execute(query, (usuario, senha))
    resultado = cursor.fetchone()
    conexao.close()

    if resultado:
        return "Acesso Permitido!"
    else:
        return "Acesso Negado."
```

Após a implementação da correção, foi solicitada uma nova varredura ao agente, que confirmou a mitigação da vulnerabilidade de SQL Injection.

![validacao](Imagens/04-validacao.png)

## 2. Criação da Skill: Vulnerability Analysis

Após a etapa prática, foi criada a primeira especialização do agente: **`vulnerability-analysis`**.

A habilidade foi desenvolvida para orientar o processo de análise de vulnerabilidades, estabelecendo um roteiro de atuação com foco em segurança defensiva.

Foram criados os seguintes arquivos:

- `skills/vulnerability-analysis/SKILL.md`: instruções e diretrizes que orientam a atuação do agente durante uma análise de vulnerabilidades.
- `skills/vulnerability-analysis/README.md`: documentação da habilidade.

Também foram realizadas as seguintes alterações:

- `agent/knowledge/security-basics.md`: arquivo de conhecimento com fundamentos de segurança, incluindo vulnerabilidades, ameaças, riscos, a tríade CID (Confidencialidade, Integridade e Disponibilidade) e boas práticas.
- `agent/persona.md`: atualização da persona para incorporar uma postura defensiva e especializada em cibersegurança.
- `AGENTS.md`: inclusão da nova habilidade na tabela de Skills disponíveis para o agente.

### Testando a especialização

Após as alterações, foi apresentado ao agente o seguinte cenário:

> Gostaria de analisar uma vulnerabilidade.
>
> Tenho um servidor de Ubuntu exposto na internet. Não sei por onde começar.

O objetivo foi verificar se o agente seguiria as diretrizes estabelecidas nos arquivos de especialização, buscando compreender o contexto antes de sugerir ações ou comandos.

![teste-1](Imagens/05-teste-1.png)

O agente seguiu as instruções da nova Skill, conduzindo a interação por meio de perguntas para compreender melhor o ambiente e orientar a análise de forma responsável.

![teste-2](Imagens/06-teste-2.png)

![teste-3](Imagens/07-teste-3.png)

## 3. Evolução do Projeto: Security Study Path

Como melhoria adicional, foi desenvolvida uma segunda habilidade: **`security-study-path`**, voltada à criação de trilhas de estudos em cibersegurança.

A proposta é ampliar a atuação do DIO Agent, permitindo que ele também funcione como um orientador de estudos, auxiliando estudantes na organização de seu aprendizado.

A habilidade foi desenvolvida para identificar o nível de conhecimento atual e os objetivos do estudante antes de recomendar conteúdos e próximos passos.

Foram criados os seguintes arquivos:

- `skills/security-study-path/SKILL.md`: instruções e diretrizes para a construção de trilhas de estudos.
- `skills/security-study-path/README.md`: documentação da habilidade.

Também foram realizadas as seguintes atualizações:

- `AGENTS.md`: inclusão da nova habilidade na tabela de Skills.
- `agent/persona.md`: atualização das instruções da persona para contemplar também essa nova possibilidade de atuação.

### Testando a nova habilidade

Após a implementação, foram realizados testes para verificar o comportamento do agente e sua capacidade de conduzir uma conversa voltada à construção de uma trilha de estudos em cibersegurança.

O objetivo foi observar se ele identificaria o nível atual de conhecimento e os objetivos do estudante antes de apresentar recomendações.

![teste-ssp-1](Imagens/08-teste-ssp-1.png)

![teste-ssp-2](Imagens/09-teste-ssp-2.png)

![teste-ssp-3](Imagens/10-teste-ssp-3.png)

## Considerações Finais

Este desafio foi uma oportunidade de aprofundar conhecimentos em análise de vulnerabilidades e compreender, na prática, como a especialização de agentes pode ampliar suas capacidades por meio de instruções, arquivos de conhecimento e habilidades específicas.

Além da implementação proposta, a criação da segunda Skill permitiu explorar uma nova possibilidade para o DIO Agent, ampliando sua atuação para além da análise técnica e aproximando-o também do processo de aprendizagem em cibersegurança.

Agradeço à **Digital Innovation One (DIO)** e ao **Santander** pela oportunidade de participar do Bootcamp **Santander - Cibersegurança do Zero à Prática**, por todo o conhecimento compartilhado e pela possibilidade de continuar aprendendo e explorando uma área tão fascinante.
