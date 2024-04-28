# Videos
Tutoriais em vídeo disponíveis:

▷ Link1

▷ Link2

▷ Link3

# Páginas

▷ Preparação do Ambiente de Trabalho
Inicialmente, para começar a trabalhar no projeto, é necessário instalar o Node.js e o npm. O Node.js é um ambiente runtime para JavaScript que permite o uso desse linguagem tanto no front-end quanto no back-end. Já npm é um gerenciador de pacotes para o Node.js que é responsável por cuidar de todas as dependências do projeto. Com a ferramenta da linha de comando do npm, é possível baixar qualquer pacote publicado no registro e usá-lo no projeto como uma dependência.

Primeiramente, deve-se checar se o Node.js e o npm já estão instalados executando os seguintes comandos na interface de linha de comando:

<pre class="notranslate">
<code>node -v</code>
</pre>
<pre class="notranslate">
<code>npm -v</code>
</pre>
<br/>


A versão do npm deve ser maior ou igual a 4.4.0. Se o Node.js ou o npm não tiver sido instalado, pode-se instalá-los com o nvm, que constitui um modo mais seguro de gerenciar as versões do Node. Para o Linux e o OSX, o nvm pode ser instalado com o comando:

< curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.38.0/install.sh | bash >

E depois, verifica-se se a instalação ocorreu como previsto com o comando:

< command -v nvm >

Para quaisquer problemas durante a instalação do nvm no Linux ou OSX, favor consultar o repositório oficial do nvm.

A seguir, a instalação do Node e do npm com os seguintes comandos:

< nvm install node
  nvm install-latest-npm >

As versões estáveis estarão listadas na coluna 'LTS'. Em seguida, executa-se o comando nvm install <version> substituindo <version> pelo número da última versão estável do Node. Com o mesmo número de versão, utiliza-se o comando nvm use <version> para especificar a versão a ser usada. A versão corrente do npm pode ser verificada com npm --version.

Para o debugging da instalação usando o nvm-windows, consultar o repositório oficial.


▷ Felipe felipe

▷ N