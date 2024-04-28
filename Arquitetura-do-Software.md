# Visão Geral
 O projeto seguirá uma arquitetura em camadas composta por Visualização, Lógica e Dados. Na camada cliente, também conhecida como camada de visualização, será estabelecida a interação com a camada lógica, apresentando as informações das solicitações do usuário. 

A camada lógica, por sua vez, assumirá a responsabilidade pelo processamento das requisições provenientes da camada de visualização. Já na camada de banco de dados, denominada como camada de dados, a camada lógica realizará armazenamento e recuperação de todos os dados do "WannaTalk?".

![2](https://github.com/ES2-UFPI/WannaTalk/assets/106578692/9b4c639e-5692-4d2e-9199-ca3a820ebafa)

# Detalhamento dos módulos

## Camada de Visualização
A camada de visualização será subdividida em três módulos: Navegação, Perfil e Narração com Agentes.

O módulo de navegação, em geral, gerencia a forma como o usuário encontra roteiros. Dada a variedade dessas funcionalidades, ele foi subdividido em três submódulos: Página Inicial, Filtragem e Busca, e Feed de Roteiros. Na página inicial, estarão disponíveis tutoriais de como utilizar as funcionalidades do site, além de recomendar alguns roteiros. Na filtragem e busca, o usuário poderá pesquisar por roteiros específicos com base em seu nome e/ou outras características específicas. No Feed de Roteiros, serão recomendados ao usuário roteiros que se encaixem em seus interesses, além de roteiros que estejam populares no momento.

O módulo de perfil cuida dos perfis individuais de cada usuário, sendo subdividido em dois submódulos: Informações do Perfil e Conquistas. Em Informações do Perfil, serão apresentados os dados pessoais do usuário. No submódulo de Conquistas, serão exibidas as conquistas e recompensas do usuário.

O módulo de narração com agentes gerencia as conversas entre o chatbot e o usuário. Aqui, o usuário poderá selecionar o idioma que deseja treinar, o contexto da conversa e o agente com quem deseja interagir.

![3](https://github.com/ES2-UFPI/WannaTalk/assets/106578692/595d9e66-4610-4058-b8fd-e92963bdc63b)

### Proxy
o padrão de projeto Proxy será aplicado no módulo de navegação na camada de visualização para minimizar o impacto de operações repetitivas nas buscas e filtragens de roteiros e perfis de usuários, evitando, assim, a sobrecarga desnecessária de recursos.

## Camada Lógica
Na estrutura da camada lógica, cada módulo representa uma classe primordial de dados do sistema. Cada um desses módulos é encarregado de manipular a lógica associada à sua classe específica de dados.

Esses módulos operam dentro de uma estrutura lógica mais ampla, que tem a responsabilidade de distribuir tarefas e processos para os módulos pertinentes, além de se comunicar com a camada de visualização ou de dados, ou receber os resultados das operações realizadas pelos módulos. Essa abordagem garante uma organização coesa e eficiente da lógica de negócios do sistema, proporcionando uma separação clara de responsabilidades e promovendo a reutilização de código. 

Além disso, será utilizado o padrão de projeto Prototype para clonar agentes e roteiros, otimizando a criação de novos objetos baseados em modelos existentes.

![4](https://github.com/ES2-UFPI/WannaTalk/assets/106578692/5f46b52a-b993-43ca-a3a5-c054f171cc52)


## Camada de Dados
A aplicação Web ou Mobile (cliente) se comunicará com o servidor (REST API) por meio de requisições. Este servidor de aplicação está implantado em um serviço e irá comunicar-se com o banco de dados, que deve estar separado. Dessa forma, alterações no cliente, servidor de aplicação ou banco de dados não afetam diretamente as outras camadas citadas, desde que as independências sejam bem definidas.

Essa abordagem de arquitetura em camadas e separação de preocupações é fundamental para garantir a escalabilidade, a manutenção e a robustez do sistema como um todo. Cada camada tem sua responsabilidade claramente definida e se comunica de forma padronizada, permitindo que diferentes partes do sistema evoluam de forma independente, sem afetar o funcionamento das outras camadas. Isso proporciona flexibilidade e facilita a implementação de mudanças e melhorias em cada componente da aplicação.

# Diagrama de implantação
A aplicação Web ou Mobile (cliente) se comunicará com o servidor (REST API) através de requisições. Este servidor de aplicação está implantado em um serviço, e irá comunicar-se com o banco de dados, que deve estar separado. Assim, alterações no cliente, servidor de aplicação ou banco de dados não afetam diretamente as outras camadas citadas, desde que bem definidas as independências.

![Imagens para doc Arquitetura](https://github.com/ES2-UFPI/WannaTalk/assets/106578692/a4907868-a666-4634-a3ea-f2ed489ddbe9)

# Definição Tecnológica


|                           | Tecnologias |
|-------------|-------------|
| Editor de código fonte  |  Visual Studio Code |
| Linguagem de Programação  | JavaScript, Typescript |
| Front-End  | React, Next.js, Tailwind, Bootstrap, Redux  |
| Back-End  | Node.js, JSON Web Tokens (JWT), Express, Prisma, HandleBars |
| Documentação  |Swagger, Sphinx |
|Testes | Jest, Insomnia REST  |
