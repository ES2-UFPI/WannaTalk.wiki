# Videos
Tutoriais em vídeo disponíveis:

▷ Link1

▷ Link2

▷ Link3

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
