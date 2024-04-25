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
![3](https://github.com/ES2-UFPI/WannaTalk/assets/106578692/a921b3b9-680b-480c-a9f0-6c51b86b5c7f)


### Proxy
O padrão de projeto Proxy tem como finalidade evitar a sobrecarga desnecessária de recursos, como requisições frequentes ao banco de dados, ofornecendo um substituto/representante para a camada de dados. No contexto do projeto, o Proxy será aplicado para minimizar o impacto de operações intensivas nas buscas e filtragens de roteiros e usuários no módulo de navegação.

## Camada Lógica
Na estrutura da camada lógica, cada módulo representa uma classe primordial de dados do sistema. Cada um desses módulos é encarregado de manipular a lógica associada à sua classe específica de dados. Esses módulos operam dentro de uma estrutura lógica mais ampla, encarregada de distribuir as tarefas e processos para os módulos pertinentes, bem como de comunicar-se com a camada de visualização ou de dados, ou então, de receber os resultados das operações realizadas pelos módulos. Essa abordagem garante uma organização coesa e eficiente da lógica de negócios do sistema, proporcionando uma separação clara das responsabilidades e promovendo a reutilização de código. Será utilizado o padrão de projeto Prototype para clonar agentes, roteiros.

![1](https://github.com/ES2-UFPI/WannaTalk/assets/106578692/383b25c1-067c-4a8a-beb3-ca969087a5e9)

## Camada de Dados
Na arquitetura em camadas, possui natureza atômica. Ao contrário das outras camadas, ela se concentra exclusivamente na gestão dos dados brutos. Enquanto a camada lógica pode ter uma estrutura semelhante à divisão dos dados, a interação com o banco de dados é simplificada para o front-end da aplicação, que se comunica com ele por meio de uma interface única. Essa abordagem simplifica a comunicação entre o front-end e a camada de dados, garantindo uma interação consistente e direta. Ao centralizar toda a comunicação com o banco de dados em uma interface padronizada, a arquitetura promove uma estrutura mais clara e modular. Essa clareza facilita a compreensão do sistema e sua manutenção, além de permitir a implementação eficaz de estratégias de otimização de desempenho.

# Diagrama de implantação
A aplicação Web ou Mobile (cliente) se comunicará com o servidor (REST API) através de requisições. Este servidor de aplicação está implantado em um serviço, e irá comunicar-se com o banco de dados, que deve estar separado. Assim, alterações no cliente, servidor de aplicação ou banco de dados não afetam diretamente as outras camadas citadas, desde que bem definidas as independências.

![1](https://github.com/ES2-UFPI/WannaTalk/assets/106578692/2378c195-8161-4c14-9e5a-b68ed8e905f7)


# Definição Tecnológica


|                           | Tecnologias |
|-------------|-------------|
| Editor de código fonte  |  Visual Studio Code |
| Linguagem de Programação  | Python |
| Front-End  | React, Next.JS, Tailwind, Bootstrap, Redux  |
| Back-End  | Django, JSON Web Tokens (JWT)|
| Documentação  |Swagger, Sphinx |
|Testes | Pytest, Insomnia REST  |
