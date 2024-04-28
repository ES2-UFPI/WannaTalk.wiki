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



▷ Felipe felipe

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
<code>jest
</code>
</pre>

![testeExe](https://github.com/ES2-UFPI/WannaTalk/assets/97709889/28135e00-7296-4964-9ac4-fdd5d7f41324)

### Configuração Adicional (opcional)
Jest vem com uma ampla gama de opções de configuração, mas geralmente é configurado automaticamente para a maioria dos casos de uso. No entanto, se você precisar de configuração personalizada, pode criar um arquivo de configuração jest.config.js na raiz do seu projeto e especificar suas opções de configuração lá.

<pre class="notranslate">
<code>module.exports = {
  // Configurações personalizadas do Jest
};
</code>
</pre>


### Cobertura de Testes (opcional)
Jest também pode gerar relatórios de cobertura de código, que mostram quantas linhas de código foram testadas. Para gerar um relatório de cobertura, você pode executar o Jest com a opção --coverage.
<pre class="notranslate">
<code>
jest --coverage

</code>
</pre>
