<h1 align="center">SPRINT 01</h1>
<h3 align="center">📅 09/09/2024 - 29/09/2024</h3>

<h2>📉 Gráfico de Burndown:</h2>

![BurndownS1]()

<h2>Product Backlog Sprint 01</h2>
<h3>User Story: Processamento de Dados IoT</h3>

*Descrição*
<p>Como administrador do sistema,
quero que os dados de latitude, longitude, velocidade, direção e tempo de dispositivos IoT sejam processados,
para que eu possa acompanhar continuamente a movimentação e trajetória de pessoas e objetos, identificando padrões de deslocamento e possíveis anomalias.

*Critério de aceitação*
<p>

* O sistema deve processar dados com latência inferior a 100ms.
* Análises de trajetórias devem identificar padrões de movimento.


*Definition of Ready (DoR)*
<p>

* API implementada com autenticação para garantir acesso autorizado.
* Dados de localização devem ser processados e armazenados.
* Banco de dados NoSQL (MongoDB) ou SQL (Oracle) configurado para armazenar os dados de localização.

*Valor para o Negócio*
<p>

* A capacidade de monitorar a movimentação em tempo real com baixa latência e identificar padrões de movimento permitirá uma resposta rápida a incidentes e otimização de rotas, o que pode resultar em uma redução nos custos operacionais relacionados à logística e rastreamento, além de melhorar a eficiência no uso de recursos.

1. Task: Configurar Conexão do Spring Boot com o Oracle Cloud
Objetivo Específico:

Estabelecer uma conexão entre a aplicação Spring Boot e o banco de dados Oracle hospedado no Oracle Cloud, garantindo o correto funcionamento das operações de leitura e escrita no banco.

Mensurável:

* A aplicação deve ser capaz de se conectar ao banco de dados Oracle Cloud com sucesso, realizando operações de CRUD em 100% dos testes de conexão.
* O tempo de resposta para as operações de leitura e escrita deve ser inferior a 500ms.

Atingível:

* Utilizando as dependências do Oracle JDBC Driver conforme arquivo disponibilizado pelo Garcia.

Relevante:

* A conexão entre o Spring Boot e o Oracle Cloud é essencial para que a aplicação possa realizar consultas e persistir dados no banco de dados de forma eficiente.