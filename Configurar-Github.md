#Tutorial de como configurar o GITHUB no linux

* Abra o terminal
* Instale o git: <strong>sudo apt-get install git
* O primeiro passo é iniciar o projeto dentro de uma pasta;

##1. Criando seu próprio repositório:
* Crie um repositório no site do GitHub e digite no terminal do linux:
* <strong>mkdir github </strong>(criando a pasta github);
* <strong>cd gitbhub</strong> (entrando na pasta github);
* <strong>mkdir projetoledi</strong> (criando a pasta projetoledi dentro da pasta github);
* <strong>cd projetoledi</strong> (entrando na pasta projetoledi);
* <strong>git init</strong>  (iniciando seu projeto dentro da pasta projetoledi).

##2. Mova os arquivos do seu projeto para a pasta projetoledi e no terminal digite:
* <strong>git add .</strong> (esse comando vai incluir todos os arquivos da pasta para o projeto);
* <strong>git commit -m "Meu primeiro commit" </strong>(agora você estará “salvando” as alterações do seu projeto e adicionando um comentário a ele);
* <strong> git remote add origin https://github.com/usuario/repositorio.git </strong>(aqui você vai definir qual o repositório que você vai trabalhar);
* <strong> git push -u origin master </strong>(fazendo upload da sua pasta local para a pasta remota (repositório) do github).
O git vai perguntar seu nome de usuário e senha em seguida, é só preencher e pressionar Enter.
Agora sempre que quiser adicionar as mudanças para seu repositório é só repetir o passo 2.1, 2.2 e 2.4.

##3. Importando um repositório:
* Crie um repositório no site do GitHub e digite no terminal do linux:
* <strong>mkdir github</strong> (criando a pasta github);
* <strong>cd gitbhub</strong> (entrando na pasta github);
* <strong>mkdir projetoledi</strong> (criando a pasta projetoledi dentro da pasta github);
* <strong>cd projetoledi</strong> (entrando na pasta projetoledi);
* <strong>git init </strong> (iniciando seu projeto dentro da pasta projetoledi);
* <strong>git add . </strong>(esse comando vai incluir todos os arquivos da pasta para o projeto);
* <strong>git remote add origin https://github.com/usuario/repositorio.git </strong>(aqui você vai definir qual o repositório que você vai trabalhar);
* <strong>git pull</strong> (fazendo download da sua pasta remota (repositório) do github para sua pasta local).
* Agora sempre que quiser adicionar as mudanças para seu repositório é só repetir o passo 1.6
* <strong>git commit -m "Meu primeiro commit"</strong> (agora você estará “salvando” as alterações do seu projeto e adicionando um comentário a ele);
* <strong>git push -u origin master </strong>(fazendo upload da sua pasta local para a pasta remota (repositório) do github).
** O git vai perguntar seu nome de usuário e senha em seguida, é só preencher e pressionar Enter.