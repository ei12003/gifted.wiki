# GiftEd

O _GiftEd_ nasceu do desejo de criar uma plataforma educativa que estendesse mecânicas de jogo à realização de exercícios, que fosse algo para além da simples atribuição de _badges_ ou pontos, ou seja, algo que ajudasse os professores a dinamizar as aulas e incentivasse ainda mais os estudantes a realizar exercícios.

#### Membros da Equipa

| Nome              | Código de Aluno | Email                   | Função        | 
| ----------------- |:---------------:| ----------------------- | ------------- |
| Diogo Almeida     | 201004211       | ei12003@fe.up.pt        | Scrum Master  |
| José Ferreira     | 200702566       | josemcf89@gmail.com     | N/D           |
| Maria João Araújo | 200900688       | ei09034@fe.up.pt        | N/D           |
| Pedro Fernandes   | 200903025       | ei11008@fe.up.pt        | N/D           |
| Rui Carvalho      | 201106874       | ruievcarvalho@gmail.com | N/D           |
| Vasco Conde       | 201402675       | vc@vascoconde.com       | Product Owner |

## Mecânicas de Jogo aplicadas à Educação

A aplicação de mecânicas de jogo à educação consiste na aplicação de elementos de jogos, como por exemplo, pontuação, competição, regras de jogo, à área da educação, como forma de encorajar a aprendizagem dos estudantes.
 
As mecânicas de jogo baseiam-se nas necessidades e desejos básicos dos impulsos das pessoas, tentando aproveitar os seus desejos naturais pela competição, satisfação com a realização de determinadas tarefas, estatuto e colaboração com a comunidade.

No caso da sua aplicação à educação, o objectivo é encontrar novas e melhores maneiras de fazer com que os estudantes se interessem por aprender coisas novas, aumentar a interacção do aluno com a aula, promover o conhecimento das matérias leccionadas e facilitar, por outro lado, nesse sentido, o trabalho do professor.

Existem algumas aplicações actualmente no mercado que se dedicam à dinamização das aulas, de forma a ajudar professores e motivar alunos, sendo de destacar a plataforma _ClassDojo_, que tem actualmente mais de 35 milhões de utilizadores, incluindo professores, estudantes e encarregados de educação, mas nenhuma se dedica de forma tão inovadora à realização de exercícios, nem à existência de uma loja virtual de compra de items com os pontos ganhos.

Para além da _ClassDojo_, existem plataformas como a _Socrative_, onde os estudantes podem realizar exercícios rápidos, ou questionários, e os professores podem visualizar as respostas de uma turma em tempo real e a _iActionable_, uma plataforma que utiliza mecânicas de jogo, adaptável para a educação, de acordo com determinadas necessidades.

## Visão

O _GiftEd_ é uma plataforma pensada para ser utilizada por professores e alunos, de forma a motivar a realização de exercícios por diferentes turmas. O objectivo é, por um lado, tornar mais simples a criação de exercícios por parte dos professores, e por outro tornar a realização de exercícios mais motivadora e prática para os estudantes. Isto é conseguido através de uma interface simples de utilizar e com design responsivo. 

Pretende-se motivar os estudantes à realização dos exercícios através do uso de incentivos como a existência de uma loja virtual, onde é possível o estudante comprar items e também oferecer items a outros estudantes, com os pontos que ganha a realizar exercícios ou pontos atribuídos pelo professor por bom comportamento nas aulas ou por boas notas nos trabalhos para casa, bem como duelos de exercícios entre alunos, e blocos de exercícios que podem ser realizados individualmente. 

Existe também um histórico de eventos, que permite visualizar que blocos de exercícios é que os alunos realizaram, que alunos realizaram duelos e quem foi o vencedor, os items especiais oferecidos a outros alunos e os pontos atribuídos por um professor. Pretende também ser uma plataforma de auxílio às aulas para os professores, e também de facilitação da gestão das mesmas, que permite ao professor facilmente adicionar, eliminar e visualizar alunos das suas turmas.

## Temas, epics e user stories

#### Epics:
* Autenticação e Perfil
* Turmas
* Exercícios
* Loja

#### Testes de Aceitação

**US01 -** Como visitante, quero poder registar-me.
* **1.2)** Clicar no botão "Log in";
* **1.1)** Clicar no botão "Registar"; é apresentado um formulário de registo;
* **1.2)** Preencher o formulário de registo com os campos pedidos (Type: _Student_ ou _Teacher_, _First name, Last name, Birthday, Gender: Male or Female, Email, Username, Password, Confirm Password.)_
* **1.3)** Clicar no botão "Register"; se algum dos campos for introduzido de forma errada é apresentada uma mensagem com essa indicação, e volta-se ao passo 1.2; no caso de o registo ser efectuado com sucesso é redirecionado para a página inicial já com a sessão activa.

**US02 -** Como visitante pré-registado, quero poder entrar em sessão.
* **2.1)** Clicar no botão "Log In"; é apresentado um formulário de início de sessão;
* **2.2)** Preencher o formulário de início de sessão com os campos pedidos (swoods7:5Qg94GkvS);
* **2.3)** Clicar no botão "Log In"; se se verificar um erro com os campos inseridos para início de sessão, é apresentada uma mensagem com essa indicação, se não é redirecionado para a página.

**US03 -** Como utilizador com sessão iniciada, quero poder sair de sessão.
* **3.1)** Clicar no botão com o username; é apresentado um dropdown: clicar no botão "Logout".
* **3.2)** É retornado para a página inicial.

**US04 -** Como utilizador com sessão iniciada, quero poder visualizar as turmas onde estou inscrito.
* **4.1)** Clicar no botão "Classes"; é aberta uma nova página que apresenta a lista de turmas do utilizador.

**US05 -** Como utilizador registado como professor e sessão iniciada, quero poder apagar uma das minhas turmas.
* **5.1)** Clicar no botão "Classes"; é aberta uma nova página que apresenta a lista de turmas do professor e um conjunto de opções;
* **5.2)** Clicar na sigla ou nome de uma das turmas; é aberta uma página flutuante com a lista de alunos dessa turma e outras opções;
* **5.3)** Clicar no botão "Delete Class"; a turma é eliminada da lista de turmas se for eliminada com sucesso.

**US06 -** Como utilizador registado como aluno e sessão iniciada, quero poder visualizar a tabela classificativa dos alunos de uma turma.
* **6.1)** Clicar no botão "Classes"; é aberta uma nova página que apresenta a lista de turmas do professor e um conjunto de opções;
* **6.2)** Clicar na sigla ou nome de uma das turmas; é aberta uma página flutuante com a lista de alunos dessa turma;
* **6.3)** Clicar no botão "Tabela de Classificações"; é apresentada a tabela de classificações da turma.

**US07 -** Como utilizador registado como professor e sessão iniciada, quero poder visualizar a tabela classificativa dos alunos de uma turma.
* **7.1)** Clicar no botão "Classes"; é aberta uma nova página que apresenta a lista de turmas do professor e um conjunto de opções;
* **7.2)** Clicar na sigla ou nome de uma das turmas; é aberta uma página flutuante com a lista de alunos dessa turma;
* **7.3)** Clicar no botão "Tabela de Classificações"; é apresentada a tabela de classificações da turma.

**US08 -** Como utilizador registado como professor e sessão iniciada, quero poder criar uma turma.
* **8.1)** Clicar no botão "Classes"; é aberta uma nova página que apresenta a lista de turmas do professor e um conjunto de opções;
* **8.2)** Clicar na opção "Create Class"; aparece um campo para introduzir o nome da turma e um botão para confirmar ou cancelar a criação da turma;
* **8.3)** Introduzir o nome da turma, e clicar no botão "Create Class"; no caso de se querer cancelar a criação da turma, clicar em "Cancel"; é apresentada uma mensagem de confirmação ou falha da criação da turma.

**US09 -** Como utilizador registado como professor e sessão iniciada, quero poder adicionar um aluno para uma turma.
* **9.1)** Clicar no botão "Classes"; é aberta uma nova página que apresenta a lista de turmas do professor e um conjunto de opções;
* **9.2)** Clicar na sigla ou nome de uma das turmas; é aberta uma página flutuante com a lista de alunos dessa turma.
* **9.3)** É apresentada uma caixa de texto para submeter o email, nome ou id do aluno que quer adicionar;
* **9.4)** Clicar no botão "Add Student"; é apresentada uma mensagem de confirmação ou falha da adição do aluno à turma.

**US10 -** Como utilizador registado como professor e sessão iniciada, quero poder adicionar exercícios à turma.
* **10.1)** Clicar no botão "Exercises"; é aberta uma nova página que apresenta a página dos exercícios;
* **10.2)** Clicar na sigla ou nome de um dos conjuntos de exercícios e é aberta uma página flutuante; se nenhum conjunto de exercícios existir seguir a US12.
* **10.3)** Clicar no botão "Create Exercise"; é apresentado um formulário para preencher: _Question_, _Option 1, Option 2, Option 3, Option 4_, e qual a opção correcta.
* **10.4)** Clicar no botão "Create"; é apresentada uma mensagem de confirmação ou falha da adição dos exercícios.

**US11 -** Como utilizador registado como professor e sessão iniciada, quero poder dar pontos a um aluno.
* **11.1)** Efectuar os passos 6.1 a 6.3 ou 7.1 a 7.2;
* **11.2)** Clicar no botão "Adicionar Pontos";
* **11.3)** Introduzir o número de pontos que se quer atribuir ao aluno;
* **11.4)** Escolher qual dos alunos se quer adicionar os pontos;
* **11.5)** Clicar no botão "Submeter"; no caso de serem atribuídos com sucesso, os pontos são adicionados à tabela de classificações.

**US12 -** Como utilizador registado como professor e sessão iniciada, quero poder criar conjuntos de exercícios.
* **12.1)** Clicar no botão "Exercícios"; é aberta uma nova página que apresenta a página dos exercícios;
* **12.2)** Escolher os exercícios que quer adicionar ao conjunto de exercícios;
* **12.3)** Clicar no botão "Criar Conjunto de Exercícios"; é apresentado um campo para inserir o nome do conjunto de exercícios;
* **12.4)** Introduzir o nome do conjunto e clicar no botão "Submeter"; é apresentada uma mensagem de confirmação ou falha da criação do conjunto de exercícios.

**US13 -** Como utilizador registado como aluno e com sessão iniciada, quero poder visualizar o meu perfil.
* **13.1)** Clicar no seu nome ou avatar; é aberto um dropdown com um botão "Edit Profile". Clicar e será redirecionado para a página de perfil.

**US14 -** Como aluno, quero poder visualizar o perfil de outro aluno.
* **14.1)** Clicar no nome ou avatar de um aluno; é aberta uma nova página que apresenta o perfil desse aluno.

**US15 -** Como aluno, quero poder visualizar o histórico de eventos da minha turma.
* **15.1)** Clicar no nome ou avatar de um aluno; é aberta uma nova página que apresenta o perfil desse aluno; o histórico de eventos do aluno encontra-se no seu perfil.

**US16 -** Como aluno, quero poder resolver exercícios individualmente.
* **16.1)** Clicar no botão "Exercícios"; é aberta uma nova página que apresenta a página dos exercícios;
* **16.2)** Escolher os exercícios que quer resolver da lista de exercícios;
* **16.3)** Clicar no botão "Adicionar Exercícios";
* **16.4)** Escolher a opção "Resolução Individual";
* **16.5)** Clicar em "Resolver"; é aberta uma nova página para a resolução dos exercícios escolhidos.

**US17 -** Como aluno, quero poder desafiar outros alunos para duelos de exercícios.
* **17.1)** Clicar no botão "Exercícios"; é aberta uma nova página que apresenta a página dos exercícios;
* **17.2)** Escolher os exercícios que quer resolver da lista de exercícios;
* **17.3)** Clicar no botão "Adicionar Exercícios";
* **17.4)** Escolher a opção "Desafiar Aluno";
* **17.5)** Escolher qual o aluno que se quer desafiar para fazer os exercícios;
* **17.6)** Clicar em "Resolver"; é aberta uma nova página para a resolução dos exercícios escolhidos.

**US18 -** Como aluno, quero poder visualizar o meu inventário.
* **18.1)** Clicar no nome ou avatar do aluno para ir para o seu perfil; é aberta uma nova página que apresenta o perfil do aluno;
* **18.2)** Na página de perfil do aluno, clicar no botão "Inventário"; é aberta uma nova página que apresenta o inventário do aluno.

**US19 -** Como aluno, quero poder customizar o meu avatar com itens comprados na loja.
* **19.1)** Clicar no nome ou avatar do aluno para ir para o seu perfil; é aberta uma nova página que apresenta o perfil do aluno;
* **19.2)** Clicar no botão "Editar Avatar"; é aberta uma nova página onde o aluno pode adicionar ou remover items ao seu avatar; é apresentada uma mensagem de confirmação ou falha da edição do avatar.

**US20 -** Como aluno, quero poder oferecer presentes a outros alunos.
* **20.1)** Clicar no botão "Loja"; é aberta uma nova página que apresenta a loja virtual onde se podem comprar ou oferecer items.
* **20.2)** Clicar num dos items disponíveis; é aberta uma página flutuante com a descrição do item e a opção disponível;
* **20.3)** Se o item escolhido for um item especial, escolher qual o aluno a que se vai oferecer o item;
* **20.4)** Clicar no botão "Comprar" para finalizar a compra e oferta do item ao aluno escolhido; é apresentada uma mensagem de confirmação ou falha da oferta do item.

**US21 -** Como aluno, quero poder comprar itens na loja utilizando os meus pontos virtuais.
* **21.1)** Clicar no botão "Loja"; é aberta uma nova página que apresenta a loja virtual onde se podem comprar ou oferecer items.
* **21.2)** Clicar num dos items disponíveis; é aberta uma página flutuante com a descrição do item e a opção disponível;
* **21.3)** Se o item escolhido não for um item especial, é apenas possível comprá-lo para si próprio;
* **21.4)** Clicar no botão "Comprar" para efectuar a compra do item; é apresentada uma mensagem de confirmação ou falha da compra do item.

**US22 -** Como aluno, quero poder visualizar o histórico dos meus eventos.
* **22.1)** Clicar no nome ou avatar do aluno para ir para o seu perfil; é aberta uma nova página que apresenta o perfil do aluno, onde se encontra o seu histório de eventos.

**US23 -** Como utilizador registado como professor e sessão iniciada, quero poder remover um aluno de uma turma minha.
* **23.1)** Clicar no botão "Classes"; é aberta uma nova página que apresenta a lista de turmas do professor e um conjunto de opções;
* **23.2)** Clicar na sigla ou nome de uma das turmas; é aberta uma página flutuante com a lista de alunos dessa turma.
* **23.3)** Escolher aluno para remover da turma da lista de alunos dada;
* **23.4)** Clicar no botão "Remover Aluno"; é apresentada uma mensagem de confirmação ou falha da remoção do aluno da turma.

**US24 -** Como utilizador registado como professor e sessão iniciada, quero poder ver as minhas turmas.
* **24.1)** Clicar no botão "Classes"; é aberta uma nova página que apresenta a lista de turmas do professor.

**US25 -** Como utilizador registado como professor e sessão iniciada, quero ver os alunos de uma das minhas turmas.
* **25.1)** Clicar no botão "Classes"; é aberta uma nova página que apresenta a lista de turmas do professor.
* **25.2)** Clicar na sigla ou nome de uma das turmas; é aberta uma página flutuante com a lista de alunos dessa turma.

**US26 -** Como utilizador registado como professor e sessão iniciada, quero poder criar um exercício.
* **26.1)** Clicar no botão "Exercícios"; é aberta uma nova página que apresenta a página dos exercícios;
* **26.2)** Clicar no botão "Criar Exercício"; é aberta uma nova página para a criação de um exercício;
* **26.3)** Preencher os campos pedidos e clicar no botão "Submeter"; é apresentada uma mensagem de confirmação ou falha da criação do exercício.

**US27 -** Como utilizador registado como professor e sessão iniciada, quero poder editar um exercício.
* **27.1)** Clicar no botão "Exercícios"; é aberta uma nova página que apresenta a página dos exercícios;
* **27.2)** Escolher o exercício que quer editar da lista de exercícios;
* **27.3)** Clicar no botão "Editar Exercício"; é aberta uma nova página para a edição de um exercício; só é possível editar um exercício de cada vez; no caso de o utilizador tentar editar mais do que um exercício de cada vez, é mostrada uma mensagem de erro;
* **27.4)** Editar os campos pedidos e clicar no botão "Guardar"; é apresentada uma mensagem de confirmação ou falha da edição do exercício.

**US28 -** Como utilizador registado como professor e sessão iniciada, quero poder apagar um exercício.
* **28.1)** Clicar no botão "Exercícios"; é aberta uma nova página que apresenta a página dos exercícios;
* **28.2)** Escolher o(s) exercício(s) que quer apagar da lista de exercícios;
* **28.3)** Clicar no botão "Apagar"; é apresentada uma mensagem de confirmação ou falha da eliminação do(s) exercício(s).

**US29 -** Como utilizador registado como professor e sessão iniciada, quero poder ver os conjuntos de exercícios.
* **29.1)** Clicar no botão "Exercícios"; é aberta uma nova página que apresenta a página dos exercícios;
* **29.2)** Clicar no botão "Ver Conjuntos de Exercícios"; é apresentada uma página com o conjunto de exercícios existente.

**US30 -** Como utilizador registado como professor e sessão iniciada, quero poder eliminar conjuntos de exercícios.
* **12.1)** Clicar no botão "Exercícios"; é aberta uma nova página que apresenta a página dos exercícios;
* **12.3)** Clicar no botão "Ver Conjuntos de Exercícios";  é apresentada uma página com o conjunto de exercícios existente;
* **28.2)** Escolher o(s) conjunto(s) de exercícios que se quer apagar da lista de conjuntos de exercícios;
* **12.4)** Clicar no botão "Apagar"; é apresentada uma mensagem de confirmação ou falha da eliminação do(s) conjunto(s) de exercícios.

## Protótipo de Interface de Utilizador

* [Mockups](https://moqups.com/LDSO/H5w5sFtm/p:a8d1e2d26)

## Arquitectura

_Frameworks_/Liguagens escolhidas para _Front-End Development_:
* HTML
* CSS
* JavaScript
* Bootstrap
* Smarty

_Frameworks_/Liguagens escolhidas para _Back-End Development_:
* PHP
* SQLite

Plataforma escolhida para o _hosting_ da aplicação web:
* Heroku

## Protótipo Funcional Vertical 

* [Video](http://youtu.be/qLwHA_zaX6M)

## Referências

* Repositório Git: [GiftEd](https://github.com/vascoconde/LDSO)
* Pivotal Tracker: [LDSO-2014-T3.4](https://www.pivotaltracker.com/s/projects/1172792)
* [Oxford Dictionaries - Definition of Gamification in English](http://www.oxforddictionaries.com/definition/english/gamification )
* [BadgeVille - Gamification] (http://badgeville.com/wiki/Gamification)
* [ClassDojo](https://www.classdojo.com)
* [Socrative](http://www.socrative.com/index.php)
* [iActionable](http://iactionable.com)