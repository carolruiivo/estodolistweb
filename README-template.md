# EsToDoList

Sistema web para organizar sua rotina de forma simples e eficiente.


**Autor(a):** Caroline Ruivo Pereira Rolim
**Turma:** Técnico em Desenvolvimento de Sistemas, 2026/2
**Unidades curriculares:** Projetos de Software I - Programação Back-end - Banco de Dados
**Professores:** João Paulo Lepinsk de Macedo | Rafael Ribas de Lima
**Escola:** SENAI/SESI Itapeva

\---

## Sobre o projeto

O sistema ajuda o usuário a se organizar com suas tarefas e prazos, resolvendo problemas com uma solução simples. É um software fácil de usar e intuitivo, podendo ser utilizado por usuários de diferentes idades e de diferentes contextos. O consumidor pode adicionar uma tarefa, excluir uma tarefa, editar uma tarefa, entre outras funcionalidades. 

## Funcionalidades

* \[x] Entrar no sistema com login e sair (logout)
* \[x] Proteger as páginas: sem login, o sistema manda para a tela de entrada
* \[x] Cadastrar tarefa, com nome, descrição, categoria, prazo e prioridade
* \[x] Listar as tarefas, com a prioridade e o status de cada uma
* \[x] Validar o formulário (campos obrigatórios e prazo válido)
* \[x] Concluir tarefa
* \[x] Editar tarefa
* \[x] Excluir tarefa, com tela de confirmação
* \[x] Reabrir tarefa concluída (desafio da Aula 19)
* \[ ] Publicar o sistema na internet (deploy), previsto para a próxima aula
* \[ ] \[Outra funcionalidade que você criou, se houver]

## Telas

|Login|Lista de tarefas|
|-|-|
|![Tela de login](docs/tela_login.png)|![Lista de tarefas](docs/lista.png)|

|Nova tarefa|Tarefa concluída e botão Reabrir|
|-|-|
|![Formulário de nova tarefa](docs/formulario.png)|![Tarefa concluída com o botão Reabrir](docs/reabrir.png)|

## Tecnologias usadas

|Parte|Tecnologia|
|-|-|
|Linguagem|Python 3|
|Framework web|Flask|
|Páginas (templates)|HTML com Jinja|
|Estilo|Tailwind CSS (pela CDN) e um `style.css`|
|Banco de dados|MySQL|
|Conexão com o banco|mysql-connector-python|
|Controle de versão|Git e GitHub|

## Como rodar no seu computador

### O que você precisa ter instalado

* Python 3 (confira com `python --version`)
* MySQL Server e MySQL Workbench
* Git

### Passo a passo

**1. Baixe o projeto**

```
git clone https://github.com/carolruiivo/estodolistweb.git
```

**2. Instale as bibliotecas**

```
pip install flask mysql-connector-python
```

**3. Crie o banco de dados**

Abra o arquivo `scriptbd.sql` no MySQL Workbench e clique no raio para executar.

> \*\*Atenção:\*\* esse script apaga o banco `estodolist` e todas as tarefas cadastradas toda vez que é executado.

**4. Confira a conexão com o banco**

No arquivo `database.py`, na função `conectar`, confira se `host`, `user`, `password` e `database` são os do **seu** MySQL.

**5. Ligue o sistema**

```
python app.py
```

**6. Abra no navegador**

Acesse `http://localhost:5000`. O login de teste está definido no início do `app.py` (`ADMIN\_EMAIL` e `ADMIN\_SENHA`).


## Estrutura do projeto

```
EsToDoList/
├── app.py                 # Rotas do site (o "cérebro")
├── database.py            # Funções que conversam com o banco (SQL)
├── scriptbd.sql           # Cria o banco e a tabela
├── static/
│   └── style.css          # Estilos próprios
├── templates/
│   ├── base.html          # Molde de todas as páginas
│   ├── \_mensagens.html    # Mensagens (flash) de aviso
│   ├── index.html         # Lista de tarefas
│   ├── formulario.html    # Cadastrar e editar tarefa
│   ├── confirmar\_exclusao.html
│   └── login.html
└── README.md
```

## Rotas do sistema

|Rota|Método|O que faz|
|-|-|-|
|`/`|GET|Mostra a lista de tarefas|
|`/login`|GET e POST|Mostra o formulário e confere e-mail e senha|
|`/logout`|GET|Encerra o acesso e volta para o login|
|`/adicionar`|GET e POST|Mostra o formulário e cadastra a tarefa|
|`/editar/<id>`|GET e POST|Mostra o formulário preenchido e salva a alteração|
|`/concluir/<id>`|POST|Muda o status da tarefa para Concluída|
|`/reabrir/<id>`|POST|Volta a tarefa concluída para Pendente|
|`/excluir/<id>`|GET e POST|Pede a confirmação e apaga a tarefa|

## Banco de dados

Tabela `tarefa`:

|Coluna|Tipo|Observação|
|-|-|-|
|`idTarefa`|INT|Chave primária, numerada sozinha pelo MySQL|
|`nomeTarefa`|VARCHAR(30)|Obrigatório|
|`descricao`|VARCHAR(100)|Opcional|
|`categoria`|VARCHAR(30)|Obrigatório|
|`dataPrazo`|DATE|Obrigatório|
|`prioridade`|ENUM|`ALTA`, `MEDIA` ou `BAIXA`|
|`status`|ENUM|`Pendente`, `Concluída` ou `Não realizada` (padrão: Pendente)|

## Desafio da Aula 19: reabrir tarefa

**O problema:** \ Quando uma tarefa era concluída, não era possível reabrir a mesma. Caso o usuário tenha se confundido e concluído a tarefa equivocada, ele teria que adicionar a tarefa novamente 

**Como resolvi:**

* Em `database.py`: Adicionei a função "reabrir_tarefa" com a mesma estrutura da função "concluir_tarefa"
* Em `app.py`: A rota confere se a tarefa está pendente ou concluída. Caso esteja pendente, ela não reabre a tarefa. 
* Em `index.html`: Ele aparece no lugar do botão "Concluir" como um botão azul escrito "Reabrir"

**O que aprendi / maior dificuldade:** tive dificuldade em identificar como fazer a função e idenificar padrões

## Limitações conhecidas

* A chave secreta da sessão, a senha do MySQL e o login de teste ainda estão escritos **dentro do código**. Isso é aceitável só no seu computador. Antes de publicar o sistema na internet, esses segredos vão para variáveis de ambiente (assunto da próxima aula).
* Existe um único usuário de teste; não há cadastro de usuários.
* Não existe a possbilidade de mudar o layout (como cor, tamanho da letra, ou outras ferramentas de acessibilidade)

## Próximos passos

* \[ ] Publicar o sistema na internet (deploy)
* \[ ] Mover os segredos do código para variáveis de ambiente
* \[ ] \[Uma ideia sua: filtrar por categoria, ordenar por prazo, buscar por nome...]

## Autor(a)

**Caroline Ruivo Pereira Rolim**

* GitHub: https://github.com/carolruiivo 
* E-mail: carol.ruivo.senai@gmail.com

<!-- Projeto desenvolvido para fins de estudo na disciplina de Projetos de Software I. -->

