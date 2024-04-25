# Visão Geral
O projeto seguirá uma arquitetura em camadas composta por Visualização, Lógica e Dados. Na camada cliente, também conhecida como camada de visualização, será estabelecida a interação com a camada lógica, apresentando as informações das solicitações do usuário. A camada lógica, por sua vez, assumirá a responsabilidade pelo processamento das requisições provenientes da camada de visualização. Já na camada de banco de dados, denominada como camada de dados, a camada lógica realizará armazenamento e recuperação de todos os dados do “WannaTalk?”.
# Detalhamento dos módulos
## Camada de Visualização
A camada de visualização será subdividida em três módulos: Navegação, Perfil e Narração com Agentes. 
O módulo de navegação, em geral, gerencia a forma como o usuário encontra roteiros. Dada a variedade dessas funcionalidades, ele foi subdividido em três submódulos: Página Inicial, Filtragem e Busca, e Feed de Roteiros.  Na página inicial, estarão disponíveis tutoriais de como utilizar as features do site, além de recomendar alguns roteiros. Na filtragem e busca, o usuário poderá pesquisar por roteiros específicos com base em seu nome e/ou outras características específicas. No Feed de Roteiros, serão recomendados ao usuário roteiros que se encaixem em seus interesses, além de roteiros que estão populares no momento.
O módulo de perfil cuida dos perfis individuais de cada usuário, sendo subdividido em dois submódulos: Informações do Perfil e Conquistas. Em Informações do Perfil, serão apresentados os dados pessoais do usuário. No submódulo de Conquistas, serão exibidas as conquistas e recompensas do usuário.
O módulo de narração com agentes gerencia as conversas entre o chatbot e o usuário. Aqui, o usuário poderá selecionar o idioma que deseja treinar, o contexto da conversa e o agente com quem deseja interagir.
### Proxy
O padrão de projeto Proxy é uma solução que visa evitar a sobrecarga desnecessária de recursos, como requisições frequentes ao banco de dados, ao fornecer um substituto ou representante para outro objeto. No contexto do seu projeto, o Proxy será aplicado para minimizar o impacto de operações intensivas, como buscas e filtragens de roteiros e usuários no módulo de navegação.


