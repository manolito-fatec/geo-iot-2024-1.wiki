<h1 align="center">SPRINT 04</h1>
<h3 align="center">📅 11/11/2024 - 01/12/2024</h3>

[Go back to home](https://github.com/manolito-fatec/geo-iot-2024-1/wiki)

<h2>🎯Objetivos da Sprint 04:</h2>

Nessa sprint, focaremos na implementação de uma funcionalidade de pesquisa que permitirá selecionar e visualizar dados de múltiplos usuários simultaneamente.

<h2>📈Product Backlog Sprint 04</h2>

| ID | 33 |
| --- | --- |
| User Story | Implementação de Funcionalidades de Filtro e Pesquisa |
| Descrição | Como administrador do sistema, quero filtrar, pesquisar e visualizar dados de geolocalização por colaborador, dispositivo e período, podendo selecionar mais de um usuário para que eu possa localizar rapidamente as informações que preciso, facilitando a análise e o monitoramento de eventos. |
|Critério de aceitação | 1. Implementar menus suspensos para filtragem por: tipo de objeto (ex.: pessoas), origem dos dados (ex.: wearables, tags, smartphones), Período da pesquisa, permitindo definir datas específicas ou intervalos (ex.: hoje, últimos 3 dias, último mês) - 2. A interface de filtro e pesquisa deve ser de fácil acesso e uso em todas as resoluções de tela (responsiva) - 3. O sistema deve apresentar os resultados filtrados e pesquisados de forma clara e sem atrasos perceptíveis. |
| Definition of ready (DoR) | 1. Tela de Filtros e Pesquisa deve estar integrada ao mapa interativo, permitindo que os resultados sejam plotados conforme os critérios selecionados - 2. Testes de usabilidade realizados para garantir que a filtragem e a pesquisa sejam intuitivas e eficientes - 3. Testes de performance conduzidos para garantir que os filtros e a pesquisa rápida retornem resultados com tempos de resposta adequados. |
| Valor para o negócio | A implementação de funcionalidades de filtro e pesquisa permitirá ao administrador localizar informações específicas com rapidez e precisão, resultando em economia de tempo e aumento da eficiência operacional. Essa funcionalidade pode reduzir o tempo de busca por dados críticos, permitindo que decisões sejam tomadas de maneira mais ágil, como alocação de recursos( se aquele usuário necessita de alguma funcionalidade a mais, como verificar nível da bateria do IoT ), identificação de anomalias ( se está parado por muito tempo ou parou derrepentemente ) , otimização de rotas, respostas a incidentes, análise de desempenho e planejamento estratégico. Além disso, a interface responsiva e a integração com o mapa interativo melhoram a experiência do usuário, facilitando o gerenciamento de múltiplas fontes de dados e aumentando a produtividade da equipe. |

| ID | 10 |
| --- | --- |
| User Story | Cadastro e Login de Usuários |
| Descrição | Como administrador do sistema, quero poder cadastrar novos usuários com diferentes níveis de acesso (administradores e usuários comuns), para que possam acessar a aplicação com suas credenciais e permissões definidas, garantindo que cada um tenha acesso apenas às informações e funcionalidades necessárias, evitando riscos de segurança e promovendo a responsabilidade na gestão de dados. |
|Critério de aceitação | 1. O administrador deve poder definir o nível de acesso (admin ou usuário comum) no momento do cadastro. 2. O sistema deve validar os dados do usuário, garantindo que o e-mail seja único. 3. Tanto o administrador quanto o usuário comum devem poder realizar login no sistema com suas credenciais (e-mail e senha). 4. O administrador deve ser redirecionado para um painel de administração após o login, com acesso total para gerenciar usuários, controlar permissões e configurar a aplicação. 5. O usuário comum deve ser redirecionado para um painel limitado, com acesso apenas às funcionalidades de acompanhamento e consulta de dados. 6. O sistema deve verificar as credenciais durante o login e fornecer mensagens de erro claras em caso de falha (senha incorreta, e-mail inexistente, etc.). 7. Tela de Cadastro de Usuários deve permitir a entrada de dados do usuário, a seleção do nível de acesso e exibir mensagens de validação. 8. Tela de Login deve permitir a inserção das credenciais (e-mail e senha) e redirecionar o usuário ao painel adequado de acordo com o seu nível de acesso. |
| Definition of ready (DoR) | 1. API RESTful configurada para criar novos usuários, definir o nível de acesso e gerenciar autenticação via credenciais (e-mail e senha). 2. Validação de unicidade de e-mail implementada no backend. 3. Integração com serviço de e-mail para envio de confirmação de cadastro ao novo usuário. 4. Tela de Cadastro de Usuários finalizada, testada e integrada ao backend. 5. Tela de Login finalizada, testada e integrada ao backend. 6. Painel administrativo com funcionalidades de gestão de usuários e configuração do sistema disponível após login de administrador. 7. Painel de usuário comum com funcionalidades limitadas disponível após login. 8. Mensagens claras de erro implementadas para cenários de login inválido. |
| Valor para o negócio | A implementação desse cadastro de usuários com níveis de acesso diferenciados trará uma redução significativa de erros operacionais e de segurança, permitindo que apenas usuários autorizados acessem determinadas áreas e funcionalidades. Isso pode resultar em uma redução no tempo gasto para gerenciar permissões manualmente, além de aumentar a segurança do sistema ao limitar o acesso a usuários comuns, protegendo áreas críticas da aplicação. |


|10|Baixa||3|1, 14|

<h2>📉 Gráfico de Burndown:</h2>

![BurndownS3](https://github.com/manolito-fatec/docs/blob/main/assets/BurndownS4.png)