# Videos
## Tutoriais em vídeo disponíveis:

### ▷ [Node.Js - Utilizando Express, Handlebars e BodyParser](https://youtu.be/YLXOiTG2LKQ) - Felipe Moura

### ▷ [Tutorial BootStrap](https://youtu.be/WLqIIDjjIQU) - Enzo Leal

### ▷ [Tutorial Redux](https://youtu.be/-UVgxvrGG0I) - Enzo Leal

### ▷ [Nextjs e Tailwind](https://drive.google.com/file/d/1N_e2EFm8hRyQRozCqGYsKvja4Y5CFos8/view?usp=sharing) - Jordana França

### ▷ [Swagger, Jest e Insomnia ](https://www.youtube.com/watch?v=Mng-kBoAv2M&ab_channel=JhonnatasRibeiro) - Jhonnatas Ribeiro

### ▷ [Persistência de dados utilizando Prisma ORM](https://youtu.be/ynyaZOELeWI) - Felipe Moura

# Páginas

## Preparação do Ambiente de Trabalho
Inicialmente, para começar a trabalhar no projeto, é necessário instalar o Node.js e o npm. O Node.js é um ambiente runtime para JavaScript que permite o uso desse linguagem tanto no front-end quanto no back-end. Já npm é um gerenciador de pacotes para o Node.js que é responsável por cuidar de todas as dependências do projeto. Com a ferramenta da linha de comando do npm, é possível baixar qualquer pacote publicado no registro e usá-lo no projeto como uma dependência.

Primeiramente, deve-se checar se o Node.js e o npm já estão instalados executando os seguintes comandos na interface de linha de comando:

<pre class="notranslate">
<code>node -v</code>
</pre>
<pre class="notranslate">
<code>npm -v</code>
</pre>
<br/>

A versão do npm deve ser maior ou igual a 4.4.0. Se o Node.js ou o npm não tiver sido instalado, pode-se instalá-los utilizando o link: https://nodejs.org/en/download

E depois, verifica-se se a instalação ocorreu como previsto utilizando os comandos citados anteriormente

É importante ressaltar que as versões estáveis estarão com o identificador  'LTS', as versões com identificador “Current” representam as versões ainda com bugs, mas com as mais recentes funcionalidades. Para download prefira as “LTS”
## Next.js
### Introdução
O Next.js é um framework para React que otimiza o desenvolvimento de aplicações web. Ele oferece diversas funcionalidades como renderização do lado do servidor (SSR), pré-renderização estática. Com sua renderização no servidor, o tempo de carregamento é aprimorado, melhorando a experiência do usuário, enquanto a pré-renderização estática, excelente para SEO e desempenho, gera páginas estáticas no momento da construção. Além disso, o Next.js simplifica o roteamento e oferece suporte a CSS Modules e Styled Components.

### Instalação
Para começar, é necessário instalar o Next.js no projeto. No Visual Studio deve ser aberto o terminal na pasta onde o projeto será criado e executar o seguinte comando:
<pre class="notranslate">
<code>npx create-next-app nome-do-projeto</code>
</pre>

Na instalação, você verá os seguintes prompts:
```
- Would you like to use TypeScript? No / Yes
- Would you like to use ESLint? No / Yes
- Would you like to use Tailwind CSS? No / Yes
- Would you like to use `src/` directory? No / Yes
- Would you like to use App Router? (recommended) No / Yes
- Would you like to customize the default import alias (@/*)? No / Yes
- What import alias would you like configured? @/*
```
### Executando o projeto

Para executar o projeto, deve-se abrir o terminal no diretório do projeto e executa o comando:
<pre class="notranslate">
<code>npm run dev</code>
</pre>
Acessando o link ```http://localhost:3000``` no navegador é possível ver o componente sendo renderizado na página.

Inicialmente essa é a tela que aparece quando acessar o localhost: 

![next1](https://github.com/ES2-UFPI/WannaTalk/assets/128807465/fa39790b-2067-4f12-8905-87d93bcd1b75)


### Criando um Componente Simples
Dentro da pasta do projeto, deve-se acessar o diretório src. Lá, dentro da pasta app, será criado um arquivo chamado App.js para criar um componente simples:
```
import React from 'react';

function App() {
  return (
    <div>
      <h1>Meu Componente React</h1>
      <p>Bem-vindo ao mundo do React!</p>
    </div>
  );
}

export default App;
```

### Renderizando o Componente
Abrir arquivo src/app/page.js e importar o componente App na página inicial:
```
import React from 'react';
import AppComponent from './App';

export default function Home() {
  return (
    <main >
      <div>
      <h1>Bem-vindo à minha aplicação!</h1>
    
      <p>Esta é a página inicial.</p>
      </div>
      <div>
      <AppComponent />
      </div>
      
    </main>
  );
}
```
O resultado na tela será:

![next2](https://github.com/ES2-UFPI/WannaTalk/assets/128807465/a92589eb-e0ad-4f59-8113-d57851547e6a)


## Tailwind
### Introdução
O Tailwind CSS é um framework de estilo CSS de código aberto que oferece uma abordagem diferenciada para o desenvolvimento web. Em vez de depender de classes CSS pré-definidas dentro do HTML, o Tailwind CSS permite a construção de estilos diretamente no código HTML usando classes utilitárias. Isso significa os estilos podem ser aplicados de forma mais granular e personalizada, sem a necessidade de escrever CSS separado. 

### Instalação
Na criação do projeto Next o tailwind já é instalado. 
### Configuração dos caminhos dos templates:
Adicionar os caminhos para todos os arquivos de template no arquivo tailwind.config.js. 
```
// tailwind.config.js
module.exports = {
  content: [
    "./app/**/*.{js,ts,jsx,tsx,mdx}",
    "./pages/**/*.{js,ts,jsx,tsx,mdx}",
    "./components/**/*.{js,ts,jsx,tsx,mdx}",
  ],
  theme: {
    extend: {},
  },
  plugins: [],
};

```
### Adição das diretivas do Tailwind ao seu CSS global:
No arquivo globals.css, deve ter as diretivas @tailwind para cada uma das camadas do Tailwind:
CSS
```
/* globals.css */
@tailwind base;
@tailwind components;
@tailwind utilities;
```
### Utilização do Tailwind no projeto:
Utilização das classes utilitárias do Tailwind para estilizar conteúdo.
 Por exemplo, no arquivo App.js:
```
import React from 'react';
function App() {
  return (
    <div className='text-center text-red-500'>
      <h1>Meu Componente React</h1>
      <p>Bem-vindo ao mundo do React!</p>
    </div>
  );
}
export default App;
```
 O texto será estilizado através do text-, de forma que ele deverá ficar centralizado e com a cor vermelha quando for executado ```className='text-center text-red-500'```.
No arquivo Page.js, todo o texto será estilizado através do text-,```className='text-3xl font-bold underline'``` o tamanho do texto como 3 vezes maior do que o tamanho padrão```3xl```, a fonte do texto como negrito e terá uma linha de sublinhado sob ele.

```
import App from "./App";


export default function Home() {
  return (
    <div > 

   {/* <main className="text-3xl font bold underline"> */}
    
    <main className="text-3xl font bold underline">
      <div>
        <h1>Bem-vindo a minha aplicação </h1>
        <p>Esta é a página inicial</p>
      </div>
      <div>
        <App/>
      </div>
    </main>
    </div>
    
  );
}
```
O resultado após a estilização será:

![next3](https://github.com/ES2-UFPI/WannaTalk/assets/128807465/64b8d621-b4c2-49b8-ba7e-3b46ba340e29)



## Bootstrap
### Introdução
Bootstrap é um framework front-end que fornece estruturas de CSS para a criação de sites e aplicações responsivas de forma rápida e simples. Além disso, pode lidar com sites de desktop e páginas de dispositivos móveis da mesma forma. Originalmente foi criado para o Twitter, atualmente é um dos projetos open source mais populares do mundo. Os nossos motivos para utilizar este framework são a facilidade de criação de componentes que ele oferece, além de sua enorme popularidade no mercado.

### Instalação
Para instalar o BootStrap, você precisa ter o Node.js em seu sistema. Uma maneira de baixá-lo é pelo terminal, com o comando “npm install bootstrap”.

### Importando BootStrap
Com o BootStrap instalado no seu projeto, tudo que precisamos para importá-lo é de um arquivo chamado index.html. Nele, depois da tag head devemos escrever:
```
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.0.2/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-EVSTQN3/azprG1Anm3QDgpJLIm9Nao0Yz1ztcQTwFspd3yD65VohhpuuCOmLASjC" crossorigin="anonymous">
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.0.2/dist/js/bootstrap.bundle.min.js" integrity="sha384-MrcW6ZMFYlzcLA8Nl+NtUVF0sA7MsXsP1UyJoMp4YLEuNSfAP+JcXn/tWtIaxVXM" crossorigin="anonymous"></script>
```
E pronto, agora já podemos usar componentes BootStrap à vontade.

### Exemplo de BootStrap
Rodando esse html:
```
<!DOCTYPE html>
<html lang="en">

<head>
	<meta charset="UTF-8">
	<meta http-equiv="X-UA-Compatible" content="IE=edge">
	<meta name="viewport" content="width=device-width, initial-scale=1.0">
	<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.0.2/dist/css/bootstrap.min.css" rel="stylesheet"
    	integrity="sha384-EVSTQN3/azprG1Anm3QDgpJLIm9Nao0Yz1ztcQTwFspd3yD65VohhpuuCOmLASjC" crossorigin="anonymous">
	<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.0.2/dist/js/bootstrap.bundle.min.js"
    	integrity="sha384-MrcW6ZMFYlzcLA8Nl+NtUVF0sA7MsXsP1UyJoMp4YLEuNSfAP+JcXn/tWtIaxVXM"
    	crossorigin="anonymous"></script>
	<title>Exemplo Bootstrap</title>
</head>

<body>
	<nav class="navbar navbar-expand-lg navbar-light bg-light navbar-dark bg-dark">
    	<a class="navbar-brand mx-4" href="#">Hello</a>

    	<div class="collapse navbar-collapse " id="navbarSupportedContent">
        	<ul class="navbar-nav mr-auto">
            	<li class="nav-item">
                	<a class="nav-link" href="#">Home</a>
            	</li>
            	<li class="nav-item">
                	<a class="nav-link" href="#">Quem somos?</a>
            	</li>
        	</ul>
    	</div>
	</nav>

	<div class="container">
    	<div class="mt-3">
        	<h1>Olá mundo</h1>
    	</div>
    	<div class="mb-3">
        	<label for="exampleFormControlInput1" class="form-label">Email</label>
        	<input type="email" class="form-control" id="exampleFormControlInput1" placeholder="name@example.com">
    	</div>
    	<div class="mb-3">
        	<label for="exampleFormControlTextarea1" class="form-label">O que mais gostou no Bootstrap?</label>
        	<textarea class="form-control" id="exampleFormControlTextarea1" rows="4"></textarea>
    	</div>
    	<div class="mb-3">
        	<button type="button" class="btn btn-primary">Enviar</button>
        	<button type="button" class="btn btn-danger">Voltar</button>
    	</div>

	</div>
</body>

</html>
```
Podemos ter um site com componentes de BootStrap. Entre eles estão: o navbar, que é o cabeçalho do site; o label, que serve para guardar os espaços onde o usuário escreve; button, que trabalha com botões.

Imagem do resultado final:
![BootStrap](https://github.com/ES2-UFPI/WannaTalk/assets/146346649/c2c78038-e5cb-4c11-ab25-e787585e8278)

## Redux
### Introdução
O Redux é uma biblioteca que foi criada baseada na arquitetura Flux, do Facebook, para resolver problemas de prop drilling (usar os props para compartilhar informações entre um componente muito acima e um muito abaixo na cadeia de componentes) do React. Apesar disso, ele também pode ser usado com outras aplicações Js. Ele possui alguns termos principais: a View, as Actions, os Dispatcher, os Reducers e o Store. Em resumo, a View é onde todos os componentes React são adicionados; As Actions são ações que devem ser disparadas quando algo deva ser mudado no estado global;  Os Reducers são 'pedaços' do estado, nos permitindo saber o valor atual do estado e também saber o que deve ser mudado de acordo com cada Action; o Store é o estado; Os Dispatcher permitem enviar ações.

![redux](https://github.com/ES2-UFPI/WannaTalk/assets/146346649/e8bfa905-a5df-4f2f-9373-bc6aa7d0d895)

### Instalação
Para instalar o Redux, é necessário ter o Node.js em seu sistema. Uma maneira de baixá-lo é pelo terminal, com o comando “npm install redux react-redux”. Além disso, como vamos usá-lo integrado com o React, vamos precisar que ele esteja instalado também.

### Exemplo de Código com Redux
Para exemplificar o funcionamento do redux, vamos criar um código para um contador. No terminal, vamos rodar o comando “npx create-react-app contador-redux”, que vai criar um app React. Depois disso, vamos rodar o comando “npm install redux react-redux”. 
Agora, vamos implementar os primeiros componentes do redux. Como a view é onde adicionamos os componentes React, vamos colocá-las no arquivo “src/App.js”.
```
import './App.css';

function App({ contador }) {
  return (
	<div className="App">
  	Contador: {contador}
	</div>
  );
}

export default App;
```
Para implementar as actions, deveremos criar uma pasta “actions” e lá dentro criar um arquivo chamado “contador.js”. Neste arquivo escreveremos nossas actions, que funcionam como funções que retornam um objeto contando um type e, caso precisássemos passar um valor nessa ação, poderíamos adicionar um payload nesse objeto.
```
export const INCREMENTAR = 'CONTADOR::INCREMENTAR';
export const DECREMENTAR = CONTADOR::'DECREMENTAR';

export const incrementarContador = () => ({
  type: INCREMENTAR
});

export const decrementarContador = () => ({
  type: DECREMENTAR
})
```
Para implementar os reducers, deveremos criar uma pasta “reducer” e lá dentro criar um arquivo chamado “contador.js”. Nela vamos colocar nossos reducers, funções que recebem 2 valores, um é o estado atual dessa parte do estado global, o que chamamos de state, e o outro é a Action que vamos enviar para ele, que chamamos de action mesmo. O retorno do Redux Sempre deve ser o estado atual, pois é o retorno que o estado global utiliza para poder concatenar essas partes dos estados. Também precisamos dar um valor inicial ao estado, pois o valor inicial dele não pode ser undefined, por isso criamos uma constante initialState, pois caso o state não tenha um valor inicial, ele terá o valor dessa constante.
```
import { INCREMENTAR, DECREMENTAR } from '../actions/contador';

const initialState = {
  contador: 0
}

const contadorReducer = (state = initialState, action) => {
  switch (action.type) {
	case INCREMENTAR:
  	return {
    	...state,
    	contador: state.contador + 1,
  	};
	case DECREMENTAR:
  	return {
    	...state,
    	contador: state.contador - 1,
  	};
	default:
  	return state;
  }
};

export default contadorReducer;
```
Para criarmos o Store, precisaremos criar uma pasta chamada store e criar um arquivo “index.js” nela. Lá, importaremos algumas funções do redux, O createStore, que cria o nosso estado global, e o combineReducers , que concatena quantos Reducers quisermos em um só estado global. Nosso estado global agora está criado e será exportado dentro dessa constante store, mas para que a nossa aplicação fique ciente dela, precisamos prover esse Store. Para isso, adicionaremos algumas linhas de código em “src/index.js”.
```
import React from 'react';
import ReactDOM from 'react-dom';
import './index.css';
import App from './App';
import reportWebVitals from './reportWebVitals';
import { Provider } from "react-redux";
import store from "./store";

ReactDOM.render(
  <React.StrictMode>
	<Provider store={store}>
  	<App />
	</Provider>
  </React.StrictMode>,
  document.getElementById("root")
);

// If you want to start measuring performance in your app, pass a function
// to log results (for example: reportWebVitals(console.log))
// or send to an analytics endpoint. Learn more: https://bit.ly/CRA-vitals
reportWebVitals();
```
Por fim, para trabalharmos com os Dispatchers, usaremos mais algumas funções do redux em “src/App.js”: A função connect, que conecta os estados e os dispatchers ao componente; A função mapDispatchToProps, que recebe como parâmetro a função dispatch, que nos permite enviar a ação como falamos anteriormente. As duas funções normalmente retornam um objeto e ele pode ser recuperado via props no próprio componente que utilizamos dentro do connect, ou seja, como temos o contador dentro do objeto do retorno do mapStateToProps e incrementar e decrementar dentro do objeto de retorno do mapDispatchToProps, todos eles estão disponíveis via props no componente.
```
import './App.css';
import { connect } from 'react-redux'
import { decrementarContador, incrementarContador } from './actions/contador';

function App({ contador, incrementar, decrementar }) {
  return (
	<>
  	<div className="App">Contador: {contador}</div>
  	<button onClick={incrementar}>Incrementar</button>
  	<button onClick={decrementar}>Decrementar</button>
	</>
  );
}

const mapStateToProps = state => ({
  contador: state.contadorReducer.contador,
});

const mapDispatchToProps = (dispatch) => ({
  incrementar: () => dispatch(incrementarContador()),
  decrementar: () => dispatch(decrementarContador()),
});

export default connect(mapStateToProps, mapDispatchToProps)(App);
```

## [Express](https://www.npmjs.com/package/express)
### O que é?
Express é um framework web para Node.js, projetado para criar aplicativos da web e APIs de forma rápida e fácil. Ele fornece um conjunto robusto de recursos para lidar com rotas, middleware, manipulação de solicitações e respostas, gerenciamento de sessões, renderização de visualizações, entre outros.

### Middlewares
São funções que têm acesso ao objeto de solicitação (request), ao objeto de resposta (response) e à próxima função de middleware no ciclo de solicitação-resposta do aplicativo. São de extrema importância para tratamento de requisições e manipulações erros.

### Instalando express:
Basta iniciar um projeto node.js e instalar o módulo express utilizando:
<pre class="notranslation">
<code>
npm install express
</code></pre>

## [Handlebars](https://www.npmjs.com/package/express-handlebars)
### O que é?
Handlebars é um mecanismo de modelo para JavaScript que permite a geração dinâmica de HTML. Ele é usado principalmente em aplicativos da web para renderizar visualizações do lado do servidor. Sua maior vantagem é a simplicidade de reutilizar códigos em várias partes do projeto sem a adição de várias linhas de código repetitivas.

### Instalando handlebars:
Basta iniciar um projeto node.js e instalar o módulo express-handlebars
<pre class="notranslation">
<code>npm install express handlebars
</code></pre>

## Criação de servidor local
### Código:
<pre>
<code>const express = require('express');
const app = express();

// Middleware para fazer o parse do corpo da solicitação
app.use(express.json()); // para JSON
app.use(express.urlencoded({ extended: true })); // para dados de formulário

// Middleware personalizado
app.use((req, res, next) => {
    console.log('Middleware personalizado executado');
    next();
});

// Rota para lidar com solicitações POST
app.post('/api/dados', (req, res) => {
    const { nome, idade } = req.body; // Processa os dados recebidos
    console.log(`Nome: ${nome}, Idade: ${idade}`);
    res.send('Dados recebidos com sucesso!');
});

// Rota de teste
app.get('/api/teste', (req, res) => {
    res.send('Rota de teste GET');
});

// Rota de erro para lidar com rotas não encontradas
app.use((req, res, next) => {
    res.status(404).send('Rota não encontrada');
});

// Middleware de tratamento de erros
app.use((err, req, res, next) => {
    console.error(err.stack);
    res.status(500).send('Erro interno do servidor');
});

// Inicia o servidor na porta 3000
app.listen(3000, () => {                                  // É importante que essa seja a última linha de comando
    console.log('Servidor Express iniciado na porta 3000');
});
</code></pre>

## PostgreSQL

### O que é?
![postgres-sql](https://github.com/ES2-UFPI/WannaTalk/assets/106578692/cf86eafa-3100-4b08-98ab-e2f94a2e1515)

PostgreSQL é um sistema de gerenciamento de banco de dados relacional de código aberto que utiliza a linguagem SQL (Structured Query Language) para consultar e manipular dados. Ele é altamente respeitado por sua robustez, confiabilidade e recursos avançados. Aqui estão alguns fundamentos:

### Vantagens:
• Rico em recursos: Oferece uma ampla gama de recursos avançados, como suporte a JSON, XML, replicação, particionamento e índices avançados.

• Confiabilidade e robustez: Conhecido por sua estabilidade e capacidade de lidar com grandes volumes de dados e cargas de trabalho complexas.

### Instalação do PostgreSQL na máquina
[ para integração com Node.js só é necessário o PostgresSQL server e PgAdmin ]
 link da documentação: https://www.postgresql.org/download/

### Criação de servidor local com PgAdmin
1ª Inicie o PgAdmin

2º Adicione um Servidor

3º Preencha em Geral o nome do servidor

4º Em Conexões no campo:

  ⁃ "Nome do Host/Endereço", insira localhost.

  ⁃ "Porta", insira a porta desejada (padrão: 5432)

5º Em "Autenticação", insira as credenciais de usuário (padrão: postgres) e senha.

### Integração com Node.js
Instale o módulo node-postgres: Comece instalando o pacote pg no seu projeto Node.js. Você pode fazer isso usando o npm ou yarn.

<pre class="notranslate">
<code>npm install pg
</code></pre>
ou
<pre class="notranslate">
yarn add pg</code>
</pre>

### Criando uma conexão com o PostgreSQL

<pre>
<code>const { Pool } = require('pg');

const pool = new Pool({
    user: 'seu_usuario',
    host: 'localhost',
    database: 'sua_database',
    password: 'sua_senha',
    port: 5432, // Porta padrão do PostgreSQL
}); </code>
</pre>
 

### Gerenciamento de Conexões:
O node-postgres gerencia a abertura e o fechamento das conexões automaticamente usando um pool de conexões para evitar vazamentos de recursos.

### Lidando com requisições:
<pre>

<code>pool.query('SELECT * FROM sua_tabela')
    .then(results => {
        console.log('Resultado da consulta:', results.rows);
    })
    .catch(error => {
        console.error('Erro ao executar a consulta:', error);
    });</code>
</pre>

### Comandos básicos
<pre>
<code>\l  // Lista → Lista todas as bases de dados disponíveis
</code></pre>

<pre>
<code>Create DATABASE nome_da_base_de_dados; // Cria uma base de dados
</code></pre>

<pre>
<code>\c nome_da_base_de_dados; // Conecta-se à base de dados
</code></pre>

<pre>
<code>\dt // Listagem de tabela
</code></pre>

<pre>
<code>Create table nome_tabela ( coluna tipo, coluna tipo, ... ,coluna tipo); // Cria uma tabela
</code></pre>

<pre>
<code>\d nome_tabela // Descreve a tabela
</code></pre>

### Comandos básicos da linguagem SQL e tipos se mantêm os mesmos
<pre>
<code>CREATE TABLE nome_da_tabela ( coluna1 tipo1, coluna2 tipo2, coluna3 tipo3);  // Criação de tabela
</code></pre>

<pre>
<code>INSERT INTO nome_da_tabela (coluna1, coluna2, coluna3, ...) VALUES (valor1, valor2, valor3, ...); // Adição de dados
</code></pre>

<pre>
<code>SELECT coluna1, coluna2, ... FROM nome_da_tabela WHERE condição; // Seleção de dados
</code></pre>

<pre>
<code>UPDATE nome_da_tabela SET coluna1 = novo_valor1, coluna2 = novo_valor2, ... WHERE condição; // Atualização de dados
</code></pre>

<pre>
<code>DELETE FROM nome_da_tabela WHERE condição;  // Deleção de dados
</code></pre>

<pre>
<code>ALTER TABLE nome_da_tabela ADD coluna_nova tipo_novo;                 // Atualização de tabela ( adição de coluna)
</code></pre>

<pre>
<code>ALTER TABLE nome_da_tabela DROP COLUMN nome_da_coluna;                 // Atualização de tabela (remoção de coluna)
</code></pre>

<pre>
<code>ALTER TABLE nome_da_tabela ALTER COLUMN nome_da_coluna TYPE novo_tipo; // Atualização de tabela(mudança de tipo de coluna)
</code></pre>

<pre>
<code>DROP TABLE nome_da_tabela;   // Deleção de tabela
</code></pre>

<pre>
<code>CREATE INDEX nome_do_indice ON nome_da_tabela (coluna1, coluna2, ...); // Criação de índice
</code></pre>

<pre>
<code>ALTER INDEX nome_do_indice RENAME TO novo_nome_do_indice;   // Atualização de índice
</code></pre>

<pre>
<code>DROP INDEX nome_do_indice; // Deleção de índice
</code></pre>

## Swagger 
![swaggerLOgo](https://github.com/ES2-UFPI/WannaTalk/assets/97709889/30267173-dc46-4db1-a6df-00d16982ce33)
### Introdução
O Swagger é uma ferramenta popular para documentar APIs RESTful de uma forma clara e fácil de entender. Ele permite que desenvolvedores, clientes e outras partes interessadas compreendam rapidamente como usar sua API, quais endpoints estão disponíveis, quais parâmetros são necessários e quais respostas esperar.

![petEndpoint](https://github.com/ES2-UFPI/WannaTalk/assets/97709889/fedd05ca-be95-4452-ba14-23bd7bb1b94b)

### Instalação e Configuração do Swagger
Comece instalando a ferramenta Swagger adequada ao seu ambiente de desenvolvimento. Por exemplo, se estiver desenvolvendo em Java, pode integrar o Swagger usando o Swagger Core. Para Node.js, o Swagger Node é uma opção popular. Além disso, você pode optar por usar o Swagger Editor para editar seus arquivos de especificação diretamente no navegador ou o Swagger UI para visualizar a documentação gerada.
### Definição da API com o Swagger (OpenAPI)
Utilize a especificação OpenAPI para descrever sua API de forma detalhada e precisa. Isso inclui definir o título da API, descrição, versão, caminhos (endpoints), métodos HTTP suportados, parâmetros, esquemas de resposta e qualquer outra informação relevante. Certifique-se de incluir exemplos de solicitação e resposta sempre que possível, para fornecer uma compreensão clara de como usar a API.
### Exemplo de arquivo de especificação do Swagger (OpenAPI)

<pre class="notranslate">
<code>openapi: 3.0.0
info:
  title: Minha API
  description: Descrição da minha API
  version: 1.0.0
paths:
  /users:
    get:
      summary: Lista todos os usuários
      responses:
        '200':
          description: OK</code>
</pre>
<img src="https://uploaddeimagens.com.br/images/004/776/869/original/swagger.PNG?1714343618" alt="Descrição da imagem">



### Visualização da Documentação
Após definir sua API usando a especificação OpenAPI, você pode gerar automaticamente a documentação da API em um formato legível para humanos. O Swagger UI é uma ferramenta popular que permite visualizar a documentação diretamente no navegador. Ele exibe uma interface interativa que permite explorar os endpoints, enviar solicitações HTTP e ver as respostas correspondentes.
### Manutenção da Documentação
Uma das vantagens do Swagger é que ele mantém a documentação sincronizada com sua API. Sempre que você fizer alterações na sua API, basta atualizar o arquivo de especificação do Swagger e a documentação será atualizada automaticamente. Isso garante que a documentação esteja sempre atualizada e precisa.


## Jest
![jest](https://github.com/ES2-UFPI/WannaTalk/assets/97709889/eb40ce68-9140-47ad-b30b-8825fc67de9b)

O Jest é um framework de teste de JavaScript amplamente utilizado para testar aplicações e bibliotecas JavaScript, incluindo aplicações Node.js, React, Vue.js e muito mais. Aqui está uma visão geral de como usar o Jest para escrever e executar testes em um projeto JavaScript.

### Instalação do Jest
Comece instalando o Jest em seu projeto JavaScript. Você pode instalar o Jest usando npm (Node Package Manager) ou yarn. Por exemplo:

<pre class="notranslate">
<code>npm install --save-dev jest</code>
</pre>
ou
<pre class="notranslate">
<code>yarn add --dev jest</code>
</pre>

### Estrutura de Pastas de Teste
É uma prática comum organizar os testes em uma pasta separada, por exemplo, __tests__, test ou tests. Dentro dessa pasta, você pode ter subpastas para diferentes partes do seu código, e os arquivos de teste geralmente têm o sufixo .test.js ou .spec.js.
## Escrevendo Testes
Com o Jest instalado e a estrutura de pastas configurada, você pode começar a escrever seus testes. Jest fornece funções como test() e expect() para criar e executar testes. Aqui está um exemplo simples de teste em um arquivo math.test.js:
<pre class="notranslate">
<code>const { sum } = require('./math');
test('adds 1 + 2 to equal 3', () => {
expect(sum(1, 2)).toBe(3);
});
</code>
</pre>

### Executando Testes
Após escrever seus testes, você pode executá-los executando o comando jest no terminal na raiz do seu projeto. Jest procurará automaticamente por arquivos de teste com os sufixos .test.js ou .spec.js dentro da sua estrutura de pastas de teste e os executará.

<pre class="notranslate">
<code>jest</code>
</pre>

![testeExe](https://github.com/ES2-UFPI/WannaTalk/assets/97709889/28135e00-7296-4964-9ac4-fdd5d7f41324)

### Configuração Adicional (opcional)
Jest vem com uma ampla gama de opções de configuração, mas geralmente é configurado automaticamente para a maioria dos casos de uso. No entanto, se você precisar de configuração personalizada, pode criar um arquivo de configuração jest.config.js na raiz do seu projeto e especificar suas opções de configuração lá.

<pre class="notranslate">
<code>module.exports = {
  // Configurações personalizadas do Jest
};</code>
</pre>


### Cobertura de Testes (opcional)
Jest também pode gerar relatórios de cobertura de código, que mostram quantas linhas de código foram testadas. Para gerar um relatório de cobertura, você pode executar o Jest com a opção --coverage.
<pre class="notranslate">
<code>
jest --coverage

</code>
</pre>


## Prisma
![0_VLLYS8MznQJXq-1_](https://github.com/ES2-UFPI/WannaTalk/assets/97709889/a8c8fad5-416a-4a75-bf85-6618b72f57ef)


O Prisma é uma ferramenta moderna de mapeamento objeto-relacional (ORM) e camada de banco de dados para Node.js e TypeScript. Ele simplifica o acesso e a manipulação de bancos de dados relacionais, oferecendo uma interface de programação de aplicativos (API) intuitiva e tipada para interagir com o banco de dados. Aqui está uma visão geral do uso do Prisma e da persistência de dados:

### Definição de Modelo de Dados
Antes de começar a usar o Prisma, você precisa definir o modelo de dados da sua aplicação. Isso inclui a estrutura das tabelas do banco de dados, os tipos de dados de cada coluna e os relacionamentos entre as tabelas. O Prisma usa uma linguagem de modelagem de dados chamada Prisma Schema Language para definir o modelo de dados.

### Configuração do Prisma 
Após definir o modelo de dados, você precisa configurar o Prisma para conectar-se ao seu banco de dados. Isso envolve a configuração de um arquivo `schema.prisma`, onde você especifica os detalhes de conexão do banco de dados, como o tipo de banco de dados, a URL de conexão e outras opções de configuração.

### Geração de Prisma Client
 Com o modelo de dados definido e o Prisma configurado, você pode gerar o Prisma Client, que é uma biblioteca de cliente gerada automaticamente pelo Prisma com base no seu modelo de dados. O Prisma Client fornece métodos e consultas tipadas para acessar e manipular os dados do banco de dados de forma segura e eficiente.

``Exemplos de Uso do Prisma para Persistência de DadoS``

### Definição do Modelo de Dados
  

<pre class="notranslate">
<code>
prisma
   model User {
     id        Int      @id @default(autoincrement())
     email     String   @unique
     name      String?
     posts     Post[]
   }

   model Post {
     id        Int      @id @default(autoincrement())
     title     String
     content   String
     author    User     @relation(fields: [authorId], references: [id])
     authorId  Int
   }
</code>
</pre>


2. **Configuração do Prisma**:
   
<pre class="notranslate">
<code>
prisma
   datasource db {
     provider = "postgresql"
     url      = env("DATABASE_URL")
   }

   generator client {
     provider = "prisma-client-js"
   }
</code>
</pre>


### Geração do Prisma Client
   
   Após definir o modelo de dados e configurar o Prisma, você pode gerar o Prisma Client executando o seguinte comando no terminal:

   <pre class="notranslate">
<code>
npx prisma generate
</code>
</pre>
   
### Operações CRUD com o Prisma Client
   

<pre class="notranslate">
<code>
javascript
   const { PrismaClient } = require('@prisma/client');
   const prisma = new PrismaClient();

   // Criar um novo usuário
   const newUser = await prisma.user.create({
     data: {
       email: 'example@example.com',
       name: 'John Doe'
     }
   });

   // Consultar todos os usuários
   const allUsers = await prisma.user.findMany();

   // Atualizar um usuário existente
   const updatedUser = await prisma.user.update({
     where: { id: 1 },
     data: { name: 'Jane Doe' }
   });

   // Excluir um usuário
   const deletedUser = await prisma.user.delete({
     where: { id: 1 }
   });
</code>
</pre>

5. **Migrações de Banco de Dados com Prisma Migrate**:
   
<pre class="notranslate">
<code>
npx prisma migrate dev
</code>
</pre>

### Tratamento de Relacionamentos


<pre class="notranslate">
<code>
javascript
   // Consultar todos os posts de um usuário específico
   const userWithPosts = await prisma.user.findUnique({
     where: { id: 1 },
     include: { posts: true }
   });

   // Criar um novo post para um usuário existente
   const newPost = await prisma.post.create({
     data: {
       title: 'New Post',
       content: 'This is a new post',
       authorId: 1
     }
   });
</code>
</pre>
   
### Operações CRUD (Create, Read, Update, Delete)
 Com o Prisma Client gerado, você pode realizar operações CRUD no banco de dados usando métodos fornecidos pelo Prisma Client. Por exemplo, você pode criar novos registros, consultar dados existentes, atualizar registros existentes e excluir registros do banco de dados de forma simples e intuitiva.

### Migrações de Banco de Dados
À medida que sua aplicação evolui e o modelo de dados muda, você pode precisar atualizar o esquema do banco de dados para refletir essas alterações. O Prisma oferece suporte a migrações de banco de dados, permitindo que você versione e aplique alterações no esquema do banco de dados de forma controlada e segura.

### Tratamento de Relacionamentos
O Prisma simplifica o tratamento de relacionamentos entre tabelas do banco de dados, fornecendo métodos para acessar e manipular dados relacionados de forma fácil e segura. Ele oferece suporte a relacionamentos um-para-um, um-para-muitos e muitos-para-muitos, permitindo que você modele relações complexas entre os dados da sua aplicação.
