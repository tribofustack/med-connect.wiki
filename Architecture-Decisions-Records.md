<br>

## Uso de Kubernetes para Gerenciamento de Microserviços

<div align="center">
<img height="100" src="https://user-images.githubusercontent.com/25181517/182534006-037f08b5-8e7b-4e5f-96b6-5d2a5558fa85.png" />
</div>

### Contexto
Estamos desenvolvendo um sistema com múltiplos microserviços que precisam ser gerenciados, escalados e monitorados de maneira eficiente. A escolha da plataforma de orquestração de contêineres é crucial para o sucesso do projeto.

### Decisão
Decidimos utilizar o Kubernetes como plataforma de orquestração de contêineres para gerenciar nossos microserviços.

### Justificativa
- **Opções Consideradas**:
  - Kubernetes
  - Docker Swarm
  - Apache Mesos

- **Prós de Kubernetes**:
  - Boa curva de aprendizado.
  - Amplamente adotado e bem suportado pela comunidade.
  - Funcionalidades robustas para gerenciamento de contêineres e escalabilidade.
  - Suporte integrado para deployment, service discovery e auto-scaling.
  - Integração com ferramentas de Cloud.
  - Integração com ferramentas de monitoramento como Prometheus e Grafana.

Após avaliação das opções, decidimos pelo Kubernetes devido à sua robustez, suporte pela comunidade e funcionalidades avançadas que atendem às nossas necessidades.

### Consequências
- A implementação do Kubernetes deve facilitar o gerenciamento e a escalabilidade dos microserviços.
- Potenciais impactos incluem a necessidade de treinamento da equipe.

<hr>

## Uso do NGINX como Web Server

<div align="center">
<img height="100" src="https://user-images.githubusercontent.com/25181517/183345125-9a7cd2e6-6ad6-436f-8490-44c903bef84c.png" />
</div>

### Contexto
Estamos desenvolvendo um sistema com múltiplos microserviços que precisam ser gerenciados, escalados e monitorados de maneira eficiente. A escolha do Web Server para funcionalidades de Reverse Proxy, LoadBalancer, entre outras, é crucial para o sucesso do projeto.

### Decisão
Decidimos utilizar o Nginx como ferramenta para servir de proxy-reverso e LoadBalancer.

### Justificativa
- **Opções Consideradas**:
  - Nginx
  - Apache

- **Prós de Nginx**:
  - Boa curva de aprendizado.
  - Amplamente adotado e bem suportado pela comunidade.
  - Funcionalidades robustas e ao mesmo tempo leves para gerenciamento de requisições.

Após avaliação das opções, decidimos pelo Nginx devido à sua robustez, suporte pela comunidade e funcionalidades avançadas que atendem às nossas necessidades.

### Consequências
- A implementação do Nginx deve facilitar o gerenciamento e a disponibilidade dos microserviços.
- Potenciais impactos incluem a necessidade de treinamento da equipe.

<hr>

## Uso do Kong como API Gateway

<div align="center">
<img height="90" src="https://docs.konghq.com/assets/images/logos/konglogo-dark-theme.svg" />
</div>

### Contexto
Estamos desenvolvendo um sistema com múltiplos microserviços que precisam ser gerenciados, escalados e monitorados de maneira eficiente. A escolha da API Gateway para funcionalidades de Gerenciamento de Tráfego, Segurança, Monitoramento e Logging, Conversão de Protocolos, Cache, Escalabilidade e Alta Disponibilidade, Extensibilidade são cruciais para o sucesso do projeto.

### Decisão
Decidimos utilizar o Kong como nossa API Gateway devido às suas capacidades avançadas em:
  - Gerenciamento de Tráfego: Balanceamento de carga e roteamento inteligente.
  - Segurança: Autenticação e autorização robustas, criptografia TLS.
  - Monitoramento e Logging: Integração com ferramentas como Prometheus e Grafana.
  - Conversão de Protocolos: Suporte a múltiplos protocolos.
  - Cache: Caching eficiente de respostas.
  - Escalabilidade e Alta Disponibilidade: Suporte a escalabilidade horizontal e configurações de alta disponibilidade.
  - Extensibilidade: Arquitetura de plugins flexível para personalização de funcionalidades.

### Justificativa
- **Opções Consideradas**:
  - Kong
  - Traefik
  - NGINX
  - Desenvolver própria API Gateway

- **Prós de Kong**:
  - Open source.
  - Altamente extensível.
  - Suporte a plugins.
  - Gerenciamento de tráfego, logging e monitoramento.
  - Amplamente adotado e bem suportado pela comunidade.
  - Funcionalidades robustas e ao mesmo tempo leves para gerenciamento de requisições.

Após avaliação das opções, decidimos pelo Kong devido à sua robustez, suporte pela comunidade e funcionalidades avançadas e extensiveis que atendem às nossas necessidades.

### Consequências
- A implementação do Kong deve facilitar o gerenciamento e a segurança dos microserviços.
- Potenciais impactos incluem a necessidade de treinamento da equipe.

<hr>

## Uso do RabbitMQ como Message Broker

<div align="center">
<img height="100" src="https://github.com/marwin1991/profile-technology-icons/assets/136815194/50342602-8025-4030-b492-550f2eaa4073" />
</div>

### Contexto
Estamos desenvolvendo um sistema com múltiplos microserviços que precisam se comunicar de maneira eficiente. A escolha do Message Broker 
e ferramentas que implementem o protocolo Advanced Message Queuing Protocol(AMQP) para comunicação entre os serviços com escalabilidade e robustez são cruciais para o sucesso do projeto.

### Decisão
Decidimos utilizar o RabbitMQ como ferramenta para servir de mensageria.

### Justificativa
- **Opções Consideradas**:
  - RabbitMQ
  - Apache Kafka
  - Amazon Simple Queue Service
  - GCP Cloud Tasks

- **Prós de RabbitMQ**:
  - Open source.
  - Facil adoção e utilização.
  - Amplamente adotado e bem suportado pela comunidade.
  - Funcionalidades robustas e ao mesmo tempo leves para gerenciamento de mensagens.

Após avaliação das opções, decidimos pelo RabbitMQ devido à sua robustez, suporte pela comunidade e funcionalidades avançadas que atendem às nossas necessidades.

### Consequências
- A implementação do RabbitMQ deve facilitar o gerenciamento e escalabilidade dos microserviços.
- Potenciais impactos incluem a necessidade de treinamento da equipe.

<hr>

## Uso do ElasticSearch como Observabilidade

<div align="center">
<img height="100" src="https://static-00.iconduck.com/assets.00/elasticsearch-icon-460x512-qo0buxso.png" />
</div>

### Contexto
Estamos desenvolvendo um sistema com múltiplos microserviços que precisam de observabilidade. A escolha de uma busca distribuida 
e ferramentas que implementem auxiliem no registro de logs e visualização dos dados para observabilidade são cruciais para o sucesso do projeto.

### Decisão
Decidimos utilizar o ElasticSearch como ferramenta para servir Observability.

### Justificativa
- **Opções Consideradas**:
  - ElasticSearch
  - Datadog
  - CloudWatch

- **Prós de ElasticSearch**:
  - Versão Open source.
  - Integração com ferramenta de logs (Logstash) e visualização (Kibana).
  - Amplamente adotado e bem suportado pela comunidade.
  - Funcionalidades robustas para alto gerenciamento de dados.

Após avaliação das opções, decidimos pelo ElasticSearch devido à sua robustez, suporte pela comunidade e funcionalidades avançadas que atendem às nossas necessidades.

### Consequências
- A implementação do ElasticSearch deve facilitar o gerenciamento da saúde da arquitetura e microserviços.
- Potenciais impactos incluem a necessidade de treinamento da equipe.
- A futura alteração de ferramenta pode gerar complexidades, adoção do Open Telemetry está sendo avaliada.

<hr>

## Uso do Redis como Cache

<div align="center">
<img height="100" src="https://user-images.githubusercontent.com/25181517/182884894-d3fa6ee0-f2b4-4960-9961-64740f533f2a.png" />
</div>

### Contexto
Estamos desenvolvendo um sistema com múltiplos microserviços que precisam de memória cache. A escolha de banco de dados em memória distribuído de chave-valor é crucial para o sucesso do projeto.

### Decisão
Decidimos utilizar o Redis como ferramenta para servir memória cache.

### Justificativa
- **Opções Consideradas**:
  - Redis
  - Memória da aplicação - in memory

- **Prós de Redis**:
  - Amplamente adotado e bem suportado pela comunidade.
  - Flexibilidade de Dados com suporte a diversas estruturas de dados (strings, hashes, listas, sets), permitindo o cache eficiente de diferentes tipos de informações.
  - Funcionalidades robustas para alto gerenciamento de dados.

Após avaliação das opções, decidimos pelo Redis devido à sua robustez, suporte pela comunidade e funcionalidades avançadas que atendem às nossas necessidades.

### Consequências
- A implementação do Redis deve facilitar o gerenciamento de dados distribuidos.
- Potenciais impactos incluem a necessidade de treinamento da equipe.

<hr>

## Uso do Google Cloud Platform como Cloud

<div align="center">
<img height="100" src="https://user-images.githubusercontent.com/25181517/183911547-990692bc-8411-4878-99a0-43506cdb69cf.png" />
</div>

### Contexto
Estamos desenvolvendo um sistema com múltiplos microserviços que precisam estar disponíveis em nuvem. A escolha de da cloud provider correta é crucial para o sucesso do projeto.

### Decisão
Decidimos utilizar o Google Cloud Platform(GCP) como ferramenta para prover recursos em nuvem.

### Justificativa
- **Opções Consideradas**:
  - Google Cloud Platform
  - Azure - Microsoft
  - AWS - Amazon Web Services

- **Prós do GCP**:
  - Serviços facilmente identificáveis.
  - Interface da plataforma amigável.
  - Preços competitivos e modelo de faturamento flexivel.
  - Integração nativa e suporte avançado a Kubernetes - GKE.
  - Funcionalidades robustas para alto processamento de dados.

Após avaliação das opções, decidimos pelo GCP como provedor de cloud devido à sua infraestrutura global de alta performance, integração nativa com Kubernetes (GKE), e um robusto conjunto de ferramentas e serviços complementares. A GCP oferece escalabilidade eficiente, segurança avançada, e uma estrutura de preços competitiva. Além disso, a forte comunidade de suporte e a documentação abrangente facilitam a implementação e manutenção dos serviços, tornando-a uma escolha estratégica e econômica para projetos de qualquer escala.

### Consequências
- A implementação do GCP deve facilitar o gerenciamento de serviços em nuvem.
- Potenciais impactos incluem a necessidade de treinamento da equipe.

<hr>

## Uso do Anchore como segurança de CI/CD

<div align="center">
<img height="100" src="https://anchore.com/wp-content/uploads/2021/12/Anchore_Logo_Blue-500.png" />
</div>

### Contexto
Estamos desenvolvendo um sistema com múltiplos microserviços que precisam estar disponíveis e seguros. A escolha de uma plataforma que reforçe a segurança das imagens em ambientes Docker e Kubernetes é crucial para o sucesso do projeto.

### Decisão
Decidimos utilizar o Anchore como ferramenta para prover segurança das imagens utilizadas, através dos pipelines.

### Justificativa
- **Opções Consideradas**:
  - Anchore 
  - Falco
  - Orca Security
  - Clair  

- **Prós do Anchore**:
  - Open Source.
  - Detecção de Vulnerabilidades.
  - Visibilidade e Controle.
  - Monitoramento Contínuo + Resposta a Incidentes.
  - Integração avançada com Docker.
  - Compliance.
  - Automação de Segurança.

Após avaliação das opções, decidimos pelo Anchore como ferramenta de análise e compliance de contêineres, para escanear imagens de contêineres e detectar vulnerabilidades, garantir conformidade com políticas de segurança e fornecer relatórios detalhados sobre o estado de segurança das imagens.

### Consequências
- Potenciais impactos incluem a necessidade de treinamento da equipe.

<br>