# Configuração do ambiente de desenvolvimento

Este guia tem por objetivo fornecer instruções de como configurar o ambiente de desenvolvimento para o projeto _Nanogram_. Apresentado as ferramentas utilizadas, os requisitos de sistema, os processos de obtenção e instalação, exemplos de utilização, entre outras coisas.

## Visual Studio Code

O Visual Studio Code, também conhecido como VSCode, é um editor de código, ele oferece suporte a diversas linguagens de programação. Sua principal vantagem é a vasta biblioteca de extensões disponíveis que os desenvolvedores podem configurar para atender suas necessidades específicas. Além disso, o VSCode possibilita a integração com recursos de depuração, controle de versão, realce de sintaxe, entre outras ferramentas.

### Requisitos de Sistema

Para utilizar o VSCode no projeto é necessário satisfazer alguns [requisitos](https://code.visualstudio.com/docs/supporting/requirements), são eles:
- **Sistema Operacional:** Linux, Mac OS, Window;
- **Armazenamento:** 500 MB ou mais livre;
- **Processador:** 1.6 GHz ou mais;
- **Memória:** 1 GB de RAM ou mais;

### Download e instalação

#### Window

- Faça o download do instalador da ferramenta no [site](https://code.visualstudio.com/Download);
- Execute o instalador, seguindo os passos apresentados no pop-up aberto e preserve as configurações padrões.

#### Ubuntu

- Faça o download do pacote .deb no [site](https://code.visualstudio.com/Download);
- Execute o comando a seguir no diretório do download;
    ```
    sudo apt install ./<file>.deb
    ```

### Configuração

- Abra o VSCode e selecione _Go > Go to File_ ou use o atalho (Ctrl + P)
- Digite os comandos a seguir na paleta de comandos para instalar as extensões utilizadas no projeto;
    ```
    ext install ritwickdey.LiveServer 
    ext install naumovs.color-highlight
    ext install esbenp.prettier-vscode
    ext install humao.rest-client
    ```

## Git e Github

Git é um sistema de controle de versão distribuído amplamente utilizado na colaboração e gerenciamento de projetos de software. Ele permite que várias pessoas trabalhem simultaneamente em um mesmo código-fonte, rastreando e gerenciando mudanças eficientemente.

### Download e instalação

#### Window

- Faça o download do instalador da ferramenta no [site](https://git-scm.com/downloads);
- Execute o instalador, seguindo os passos apresentados no pop-up aberto e preserve as configurações padrões.

#### Ubuntu

- Execute no terminal os seguintes comandos:
    ```bash
    sudo apt update
    sudo apt install git
    ```

### Configuração

- Acesse o git bash (no window) ou o terminal (no ubuntu).
- Execute os seguintes comandos;
    ```
    git config --global user.name <username>
    git config --global user.email <email>
    ```
- Abra o VScode e selecione Accounts > Backup and Sync Settings > Sing In > GitHub;
- Autorize na página aberta no navegador padrão a sincronização entre o VScode e sua conta no github;

## Node.js

Node.js é um ambiente de execução de JavaScript no lado do servidor. Ele permite desenvolvimento de aplicativos web usando JavaScript, tradicionalmente uma linguagem de programação do lado do cliente. Node.js é não bloqueante e assíncrono, sendo especialmente eficaz em lidar com operações intensivas de entrada/saída.

### Download e instalação

#### Window

- Faça o download do instalador da ferramenta disponível no [site oficial](https://nodejs.org/en/download);
- Inicialize o instalador e aceite o acordo de licença. É recomendado manter as configurações padrões já selecionadas pelo próprio instalador.

#### Ubuntu
- Acesse o terminal e execute os seguintes comandos:
    ```bash
    curl -fsSL https://deb.nodesource.com/setup_14.x | sudo -E bash -
    sudo apt install -y nodejs
    ```

## MySQL

O MySQL é um sistema de gerenciamento de banco de dados (SGBD), que utiliza a linguagem SQL (Linguagem de Consulta Estruturada, do inglês Structured Query Language) como interface.

### Download e instalação

#### Window
- Faça o download do instalador no [site oficial](https://dev.mysql.com/downloads/installer/)
- Execute o instalador e seleciona a opção ‘install mysql products’;
- Entre as opções, selecione a opção ‘full’ para instalar todos os produtos e recursos do MySQL
- Deixe as outras configurações no modo padrão e finalize a instalação.

#### Ubuntu
- Acesse o terminal e execute o seguinte comando para instalar o MySQL:
    ```
    apt install mysql-server mysql-client
    ```
- Execute o próximo comando para download e instalação da ferramenta mysql workbench:
    ```
    apt-get install mysql-workbench-community
    ```

### Configuração



## Prisma

O Prisma ORM (Object-Relational Mapping) é uma ferramenta para lidar com bancos de dados em aplicações web. Ele simplifica a interação entre a aplicação e o banco de dados, fornecendo uma camada de abstração que permite manipular dados de forma mais intuitiva, utilizando a linguagem de programação JavaScript. Ele oferece uma abordagem moderna para a interação com bancos de dados, simplificando o desenvolvimento, melhorando a legibilidade do código, garantindo a segurança e proporcionando flexibilidade para diferentes tipos de aplicativos.

### Requisitos de Sistema

Para utilizar o Prisma ORM no projeto é necessário satisfazer alguns [requisitos](https://www.prisma.io/docs/orm/reference/system-requirements), são eles:
- Node.js
- MySQL

### Download e instalação

- Acesse o prompt de comando (no window) ou termanal (no ubuntu)
- Execute o seguinte comando para instalar o Prisma ORM globalmente:
    ```
    npm install -g prisma
    ```

### Configuração

- Acesse o diretório do projeto (Nest.js) e navegue até a pasta que contém `package.json` pelo prompt ou terminal;
- Execute o seguinte comando para adicionar o prisma como dependência do projeto:
    ```
    npm install prisma --save-dev
    ```
- Inicialize o Prisma com o comando abaixo, o resultado dessa operação são dois arquivos, .env (associado a configuração da conexão com banco de dados) e schema.prisma (modelo relacional a ser criado).
    ```
    npx prisma init
    ```
- Para registrar modificações nos arquivos anteriores, execute o comando: 
    ```
    npx prisma migrate dev 
    ```

## Nest.js

O Nest.js é um framework desenvolvido para facilitar a criação de aplicações backend, utilizando JavaScript progressivo e oferecendo suporte total ao TypeScript, a linguagem na qual foi construído. O Nest combina elementos de Programação Orientada a Objetos (POO), Programação Funcional (PF) e Programação Funcional Reativa (PFR).

### Requisitos de Sistema

Para utilizar o Prisma ORM no projeto é necessário satisfazer alguns [requisitos](https://docs.nestjs.com/first-steps), são eles:

- Node.js

### Download e instalação
- Acesse o prompt de comando (no window) ou termanal (no ubuntu)
- Execute o seguinte comando para instalar o Prisma ORM globalmente:
    ```
    npm i -g @nestjs/cli
    ```
### Configuração
- Crie um diretório para o projeto e navegue até ele pelo prompt ou terminal;
- Crie um projeto Nestjs com o comando:
    ```
    nest new <nome-projeto> 
    ```
- Execute o comando abaixo para facilitar a criação de estruturas para manipulação de entidades, selecione a opção 'REST API';
    ```
    nest g resource <nome-projeto>
    ```
