<h1 align="center">SPRINT 01</h1>
<h3 align="center">📅 09/09/2024 - 29/09/2024</h3>

[Go back to home](https://github.com/manolito-fatec/geo-iot-2024-1/wiki)

<h2>🎯Objetivos da Sprint 01:</h2>

Nesta sprint tivemos como objetivo principal desenvolver as funcionalidades básicas iniciais para visualização do mapa, plotagem da rota e filtro de rota a ser selecionado. Dessa forma conseguimos atender as expectativas do cliente para que conseguisse visualizar as rotas filtradas e desenhadas no mapa. Pensando na experiência do usuário e em uma melhor organização das informações dispostas.

<h2>📈Product Backlog Sprint 01</h2>

| ID | 12 |
| --- | --- |
| User Story | Processamento de Dados IoT |
| Descrição | Como administrador do sistema, quero que os dados de latitude, longitude, velocidade, direção e tempo de dispositivos IoT sejam processados, para que eu possa acompanhar continuamente a movimentação e trajetória de pessoas e objetos, identificando padrões de deslocamento e possíveis anomalias. |
|Critério de aceitação | 1. O sistema deve processar dados com latência inferior a 100ms - 2. Análises de trajetórias devem identificar padrões de movimento. |
| Definition of ready (DoR) | 1. API implementada com autenticação para garantir acesso autorizado - 2. Dados de localização devem ser processados e armazenados - 3. Banco de dados NoSQL (MongoDB) ou SQL (Oracle) configurado para armazenar os dados de localização. |
| Valor para o negócio | A capacidade de monitorar a movimentação em tempo real com baixa latência e identificar padrões de movimento permitirá uma resposta rápida a incidentes e otimização de rotas, o que pode resultar em uma redução nos custos operacionais relacionados à logística e rastreamento, além de melhorar a eficiência no uso de recursos. |
<br>

| ID | 26 |
| --- | --- |
| User Story | Implementação de Cache para Melhoria de Performance |
| Descrição | Como administrador do sistema, quero que as informações que consulto frequentemente sejam carregadas rapidamente, para que eu possa navegar pelo sistema de forma ágil e eficiente, sem atrasos nas respostas ao realizar consultas. |
|Critério de aceitação | 1. O sistema deve armazenar e disponibilizar rapidamente os resultados de consultas frequentes, minimizando o tempo de resposta - 2. O sistema deve garantir que as informações exibidas estejam sempre atualizadas, mesmo quando há mudanças recentes nos dados. |
| Definition of ready (DoR) | 1. Configuração de um sistema de cache (como Redis) para armazenar os resultados de consultas frequentes - 2. Lógica de cache invalidation implementada para garantir a consistência e atualização dos dados |
| Valor para o negócio | A implementação de cache para consultas frequentes trará uma redução significativa no tempo de resposta, melhorando a performance do sistema para dados acessados regularmente, dessa forma não haverá gargalos e nem travamentos ao ponteiro que seguirá a rota ou na hora de filtrar alguma rota. Isso proporcionará uma experiência de usuário mais ágil, além de reduzir a carga no banco de dados principal, permitindo uma maior escalabilidade e diminuindo os custos de infraestrutura. |
<br>

| ID | 11 |
| --- | --- |
| User Story | Recepção de Dados de Geolocalização |
| Descrição | Como administrador do sistema, quero que os dados de localização dos dispositivos sejam capturados automaticamente, para que eu possa visualizar e monitorar essas informações em tempo real, garantindo que a movimentação de pessoas e objetos seja acompanhada de forma precisa e confiável. |
|Critério de aceitação | 1. A API deve aceitar dados de múltiplos tipos de dispositivos (wearables, tags, smartphones) - 2. Os dados recebidos devem incluir latitude, longitude, altitude, timestamp, velocidade, direção e status, distância de um ponto de referência. |
| Definition of ready (DoR) | 1. Suporte para diferentes tipos de dados (coordenadas GPS, velocidade, direção, etc.) devidamente configurado - 2. Banco de dados relacional configurado para armazenar e processar os dados recebidos. |
| Valor para o negócio | A implementação dessa API para a recepção de dados de geolocalização permitirá monitoramento em tempo real e armazenamento confiável dos dados, melhorando a eficiência operacional em áreas como logística e transporte. Isso reduzirá o tempo necessário para a tomada de decisões críticas, melhorando o rastreamento de veículos e ativos, e possibilitará a otimização de rotas e o uso mais eficiente de recursos, resultando em custos operacionais reduzidos e maior precisão no planejamento logístico. |
<br>

| ID | 28 |
| --- | --- |
| User Story | Implementação de Processamento em Lote e Streaming |
| Descrição | Como administrador do sistema, quero acessar facilmente dados históricos e informações, para que eu possa monitorar eventos atuais e analisar padrões passados, obtendo insights detalhados para tomar decisões mais informadas. |
|Critério de aceitação | 1. O sistema deve exibir dados em tempo real de forma contínua, permitindo monitoramento imediato de eventos e ações - 2. O sistema deve permitir o acesso e a análise de dados históricos, garantindo uma visão detalhada e precisa de informações passadas. |
| Definition of ready (DoR) | 1. Configuração de pipelines de streaming para fornecer dados em tempo real de forma contínua e sem interrupções - 2. Implementação de processamento em lote para lidar com grandes volumes de dados históricos e realizar análises |
| Valor para o negócio | A implementação do processamento em lote e streaming permitirá uma resposta imediata a eventos críticos, ao mesmo tempo em que facilita a análise retroativa de dados históricos. Isso pode resultar em melhorias na eficiência operacional, possibilitando uma resposta proativa a padrões detectados e uma tomada de decisão mais rápida e embasada, além de permitir a otimização de recursos e redução nos custos operacionais com base na análise de dados passados e atuais. |
<br>

| ID | 29 |
| --- | --- |
| User Story | Design de Interface Intuitiva |
| Descrição | Como administrador do sistema, quero que a interface seja clara e fácil de navegar, para que eu possa realizar minhas atividades de forma rápida e sem complicações, encontrando as informações e ferramentas de que preciso com facilidade. |
|Critério de aceitação | 1. Desenvolver wireframes e protótipos com base em boas práticas de design de interface de usuário (UI) e experiência do usuário (UX) - 2. Os wireframes devem ser aprovados pelo time de design e stakeholders antes de prosseguir para o desenvolvimento - 3. Realizar testes de usabilidade com usuários reais, identificando pontos de fricção e oportunidades de melhoria - 4. Implementar mudanças com base no feedback dos testes de usabilidade - 5. A interface deve seguir princípios de consistência, minimizando a curva de aprendizado para novos usuários. |
| Definition of ready (DoR) | 1. Wireframes e protótipos desenvolvidos e validados com stakeholders - 2. Testes de usabilidade conduzidos com usuários representativos - 3. Testes de design realizados para garantir que os princípios de design intuitivo, consistência e eficiência estejam presentes - 4. Testes de acessibilidade realizados para assegurar que a interface funcione para todos os usuários. |
| Valor para o negócio | A criação de uma interface intuitiva reduzirá a curva de aprendizado e o tempo necessário para que novos usuários se adaptem ao sistema, resultando em um aumento na produtividade dos administradores e operadores. Além disso, uma interface bem projetada diminui a necessidade de suporte técnico e treinamento, o que pode reduzir os custos de atendimento ao cliente e suporte, enquanto melhora a satisfação e eficiência no uso diário da aplicação. |
<br>

| ID | 32 |
| --- | --- |
| User Story | Implementação de Mapas Interativos |
| Descrição | Como administrador do sistema, quero visualizar as coordenadas de latitude e longitude de pessoas e objetos em um mapa interativo, para que eu possa monitorar em tempo real a movimentação e trajetória desses indivíduos e itens, verificando seu status e deslocamento ao longo do tempo. |
|Critério de aceitação | 1. Integrar bibliotecas de mapas (como Leaflet, Google Maps, OpenLayers ou OpenStreetMap) com Vue.js - 2. Permitir a plotagem automática de pontos de parada e trajetórias no mapa. |
| Definition of ready (DoR) | 1. API de geolocalização configurada para fornecer dados que já estão inseridos no banco de dados - 2. Integração com Oracle Cloud utilizando um banco de dados relacional para consulta dos dados - 3. Implementação de funcionalidades básicas de mapa (arrasto e zoom) para navegação eficiente. |
| Valor para o negócio | A implementação de mapas interativos permitirá um monitoramento visual em tempo real da localização de pessoas e objetos, resultando em decisões mais rápidas e informadas para a equipe de administração, por exemplo em caso de acidente que podemos detectar rapidamente ou se o combustível do veículo acabou e está parado em uma estrada. Esse recurso pode aumentar a eficiência operacional e proporcionar uma visão clara das rotas percorridas, ajudando a reduzir o tempo de resposta para eventos críticos e possíveis falhas de segurança. Além disso, a visualização de trajetórias e pontos de parada pode melhorar o gerenciamento logístico. |
<br>

| ID | 39 |
| --- | --- |
| User Story | Documentação do Sistema |
| Descrição | Como administrador do sistema, quero ter acesso a uma documentação completa que abranja APIs, arquitetura e manuais de usuário, para que eu possa garantir a integração eficiente, a manutenção e a capacitação dos usuários do sistema. |
|Critério de aceitação | 1. Documentação de APIs: Todas as APIs RESTful devem ser documentadas utilizando Swagger ou Postman Collections. Incluir exemplos de requisições e respostas para cada endpoint. 2. Documentação Técnica: A arquitetura geral do sistema deve ser documentada, incluindo diagramas de componentes. Guias de configuração e instalação devem ser fornecidos para todos os ambientes (desenvolvimento, staging, produção). 3. Manuais de Usuário e Treinamento: Manuais de usuário detalhados devem ser desenvolvidos, contendo capturas de tela e instruções passo a passo. Sessões de treinamento devem ser organizadas para demonstrar as principais funcionalidades do sistema e permitir que os usuários tirem dúvidas. |
| Valor para o negócio | A documentação completa do sistema proporciona maior eficiência na integração, manutenção e capacitação dos usuários, resultando em economia de tempo e recursos. Com a documentação de APIs e exemplos de uso, a equipe de desenvolvimento pode acelerar a integração de novos módulos ou sistemas externos, garantindo uma implementação sem falhas. A documentação técnica detalhada, incluindo guias e diagramas, facilita a manutenção e a escalabilidade do sistema, reduzindo o tempo de resposta a problemas e a dependência de especialistas. Os manuais de usuário e sessões de treinamento capacitam a equipe, melhorando a autonomia e a produtividade dos usuários finais, minimizando o tempo necessário para dominar o sistema. Isso contribui para a continuidade das operações e para uma melhor experiência dos usuários. |
<br>

| ID | 33 |
| --- | --- |
| User Story | Implementação de Funcionalidades de Filtro e Pesquisa |
| Descrição | Como administrador do sistema, quero filtrar, pesquisar e visualizar dados de geolocalização por colaborador, dispositivo e período, para que eu possa localizar rapidamente as informações que preciso, facilitando a análise e o monitoramento de eventos. |
|Critério de aceitação | 1. Implementar menus suspensos para filtragem por: tipo de objeto (ex.: pessoas), origem dos dados (ex.: wearables, tags, smartphones), Período da pesquisa, permitindo definir datas específicas ou intervalos (ex.: hoje, últimos 3 dias, último mês) - 2. A interface de filtro e pesquisa deve ser de fácil acesso e uso em todas as resoluções de tela (responsiva) - 3. O sistema deve apresentar os resultados filtrados e pesquisados de forma clara e sem atrasos perceptíveis. |
| Definition of ready (DoR) | 1. Tela de Filtros e Pesquisa deve estar integrada ao mapa interativo, permitindo que os resultados sejam plotados conforme os critérios selecionados - 2. Testes de usabilidade realizados para garantir que a filtragem e a pesquisa sejam intuitivas e eficientes - 3. Testes de performance conduzidos para garantir que os filtros e a pesquisa rápida retornem resultados com tempos de resposta adequados. |
| Valor para o negócio | A implementação de funcionalidades de filtro e pesquisa permitirá ao administrador localizar informações específicas com rapidez e precisão, resultando em economia de tempo e aumento da eficiência operacional. Essa funcionalidade pode reduzir o tempo de busca por dados críticos, permitindo que decisões sejam tomadas de maneira mais ágil, como alocação de recursos( se aquele usuário necessita de alguma funcionalidade a mais, como verificar nível da bateria do IoT ), identificação de anomalias ( se está parado por muito tempo ou parou derrepentemente ) , otimização de rotas, respostas a incidentes, análise de desempenho e planejamento estratégico. Além disso, a interface responsiva e a integração com o mapa interativo melhoram a experiência do usuário, facilitando o gerenciamento de múltiplas fontes de dados e aumentando a produtividade da equipe. |

<h2>✏️Diagrama de entidade e relacionamento:</h2>

![DER](https://github.com/manolito-fatec/docs/blob/4045157194a5d4f6f2e97fcb96363dd5a8208369/assets/modelagem_ITO1.png)

<h2>🖥Protótipos de telas:</h2>

* Tela 01: Tela sem o filtro de seleção da rota e sem rota exibida

![Tela01](https://github.com/manolito-fatec/docs/blob/main/assets/TelaInicial1.png)

* Tela 02: Tela com o filtro de seleção da rota e sem rota exibida

![Tela02](https://github.com/manolito-fatec/docs/blob/main/assets/TelaFiltroExpandidoLimpo.png)

* Tela 03: Tela com o filtro de seleção da rota e com rota exibida

![Tela03](https://github.com/manolito-fatec/docs/blob/main/assets/TelaRotaComFiltro.png)

* Tela 04: Tela sem o filtro de seleção da rota e com a rota exibida

![Tela04](https://github.com/manolito-fatec/docs/blob/main/assets/TelaRotaSemFiltro.png)

<h2>📝Conclusão da Sprint 01:</h2>
Nesta sprint conseguimos concluir todas funcionalidades básicas iniciais da aplicação e iniciarmos a documentação do projeto (documentação técnica, por sprint e descrição e documentação geral). Com o objetivo de visualizar todas as funcionalidades da aplicação e para podermos seguir com a próxima etapa de desempenho e melhorias de processos.

<h2>📉 Gráfico de Burndown:</h2>

![BurndownS1](https://github.com/manolito-fatec/docs/blob/main/assets/BurndownS1.png)

