# Alex Alves Inácio

### Engenharia de Dados | AWS | Databricks | Python | SQL | PySpark | Terraform | ETL/ELT | Data Lakehouse

Atuo com integração de sistemas, pipelines ETL/ELT, modelagem dimensional e BI, conectando dados da operação a informações úteis para a gestão. Meu foco profissional é Engenharia de Dados, com experiência corporativa em SQL Server, PostgreSQL, Python, dbt, Microsoft Fabric e AWS, e laboratórios validados em Azure Data Factory, Databricks, PySpark e Delta Lake.

[LinkedIn](https://linkedin.com/in/alex-alves-inacio) · [Projetos públicos](https://github.com/AlexAlvesInacio?tab=repositories)

## Sobre mim

Sou Analista de Dados e Automação na **Alumitre Esquadrias**, pós-graduando em **Engenharia de Dados** (FACINT / Data Science Academy) e estudante de **Inteligência Artificial na UNINOVE**. Sou responsável pela área de TI e dados de um grupo de seis empresas do setor de esquadrias e alumínio.

Estruturei a área de dados da empresa, da qualidade das informações no ERP até a integração de sistemas, a transformação de dados, os modelos analíticos e os dashboards. Trabalho próximo à diretoria, aos gestores e à operação para entender regras de negócio e definir indicadores.

Minha trajetória em infraestrutura, suporte e sistemas corporativos contribui para a operação dos ambientes que sustentam essas soluções. Uso SQL, Python, SQL Server, PostgreSQL, dbt, Microsoft Fabric, Power BI e n8n, com Git, Docker e Linux no ambiente de trabalho.

## Atuação em dados

- **Integração e pipelines:** estruturação de fluxos entre ERP Faktory, SQL Server, PostgreSQL, dbt, Power BI e monday.com, com apoio de Python e n8n. Pipeline diário de SQL Server para PostgreSQL em VPS Linux com Python, SSH, n8n e dbt.
- **Nuvem AWS:** pipeline do ERP on-premises para Amazon S3 com AWS DMS, Lambda, Glue Crawler e Athena, com controles de acesso por linha e coluna e mascaramento via Lake Formation, criptografia com KMS, auditoria no CloudTrail e monitoramento no CloudWatch.
- **Modelagem analítica:** organização dos dados em camadas, tabelas fato, dimensões, tabelas ponte e marts para consumo operacional e gerencial.
- **Microsoft Fabric:** integração de dados do ERP Faktory e do sistema técnico de orçamentos, com arquitetura Medalhão, modelagem dimensional e consumo no Power BI.
- **BI corporativo:** dashboards, medidas DAX e indicadores para financeiro, compras, RH, estoque, comercial, PCP/fábrica, expedição e instalação.
- **Infraestrutura e automação:** configuração de serviços em VPS Linux com Docker, Docker Compose, Nginx, SSL, backups e monitoramento.

## Tecnologias e ferramentas

| Área | Tecnologias e práticas |
| --- | --- |
| Consultas e programação | SQL, Python, SQLAlchemy, pyodbc e Jupyter Notebook |
| Bancos de dados | SQL Server e PostgreSQL |
| Transformação e modelagem | dbt, ETL/ELT, modelagem dimensional, tabelas fato e dimensão e marts analíticos |
| Plataforma de dados | Microsoft Fabric e organização em camadas Bronze, Silver e Gold |
| Nuvem AWS | S3, DMS, Lambda, Glue, Athena, Lake Formation, KMS, CloudTrail e CloudWatch |
| Business Intelligence | Power BI, Power Query, DAX, Power BI Service e KPIs |
| Integração e automação | n8n, monday.com e integração com ERP Faktory |
| Ambiente de trabalho | Git, Docker, Docker Compose, Linux via WSL, VPS e VS Code |
| Laboratórios de portfólio | Azure Data Factory, Azure SQL, Databricks, PySpark, Delta Lake, Kinesis, EventBridge, SNS, Terraform e GitHub Actions (CI/CD) |

## Laboratórios de Engenharia de Dados

Projetos de portfólio, desenvolvidos e validados em ambiente de laboratório. Não representam experiência profissional de produção com essas ferramentas.

| Projeto | O que está documentado | Stack |
| --- | --- | --- |
| [AdventureWorks Lakehouse](https://github.com/AlexAlvesInacio/adventureworks-lakehouse) | Pipeline de SQL Server local para Azure Data Factory, Azure SQL e Databricks; ingestão incremental de 71 tabelas orientada por metadados, com watermark e upsert; arquitetura Medalhão e modelo estrela financeiro; validação automática de 121.317 linhas na fato e reconciliação de totais; CI/CD com bundles dev/prod | Azure Data Factory, Azure SQL, Databricks, PySpark, Delta Lake e GitHub Actions |
| [Pipeline de clima na AWS](https://github.com/AlexAlvesInacio/pipeline-clima-aws) | Ingestão da API Tomorrow.io a cada cinco minutos, streaming, alertas, ETL com PySpark, Parquet particionado na camada Gold e consultas validadas | EventBridge, Lambda (Python), Kinesis, SNS, S3, Glue e Athena |
| [Laboratório AWS e Terraform de risco de recebíveis](https://github.com/AlexAlvesInacio/aws-ml-risco-recebiveis) | API Flask implantada em EC2 com S3 e Docker, com toda a infraestrutura criada por código com Terraform; modelos de machine learning validados em 20 mil registros sintéticos (ROC AUC 0,758), que não representam dados reais de clientes | Terraform, Python, Flask, EC2, S3 e Docker |
| [Ingestão incremental com Azure Data Factory](https://github.com/AlexAlvesInacio/adventureworks-adf-ingestion) | Ingestão incremental de SQL Server local para Azure SQL, com upsert e controle de carga | Azure Data Factory, SQL Server e Azure SQL |

## Projetos de SQL, BI e integração

Repositórios que documentam fundamentos de SQL, modelagem, consumo de dados e automação.

| Projeto | O que está documentado | Stack |
| --- | --- | --- |
| [Modelagem e dashboard comercial](https://github.com/AlexAlvesInacio/dashboard-comercial-powerbi) | Modelo dimensional e indicadores de vendas, clientes e margem | Power BI, DAX e Star Schema |
| [SQL e Python com AdventureWorks](https://github.com/AlexAlvesInacio/dashboard-vendas-sql-python-matplotlib) | Conexão ao SQL Server, joins entre fatos e dimensões, construção de dataset analítico e KPIs em notebook | SQL Server, Python, Pandas, pyodbc e Matplotlib |
| [SQL e análise de vendas](https://github.com/AlexAlvesInacio/sql-excel-sales-analysis-adventure-works) | Consulta, extração, criação de view, validação de dados e análise de vendas | SQL Server e Excel |
| [Integração e automação com n8n](https://github.com/AlexAlvesInacio/n8n-whatsapp-automation-stack) | Integração de sistemas, persistência de dados, automação de processos e infraestrutura em VPS | n8n, PostgreSQL, Redis, Docker, Chatwoot e Evolution API |

## Projetos profissionais

No LinkedIn, apresento o contexto e o escopo das iniciativas em que atuo:

- **Pipeline de dados corporativo:** SQL Server do ERP Faktory, PostgreSQL, Python, n8n e dbt, com organização em marts analíticos.
- **Rastreabilidade de esquadrias:** acompanhamento do processo da fábrica à instalação, integrando dados do ERP, monday.com e indicadores no Power BI. Em desenvolvimento.
- **Power BI corporativo:** indicadores e KPIs por departamento, consumindo bases analíticas estruturadas. O BI financeiro tem escopo de 19 visões em 6 frentes: contas a receber, contas a pagar, resultado, compras, caixa e bancos e tributos.

[Conheça minha experiência e meus projetos no LinkedIn](https://linkedin.com/in/alex-alves-inacio).

## Formação

- **Pós-graduação em Engenharia de Dados**, FACINT / Data Science Academy, 424 h: em andamento, de 11/2026 a 11/2027 (previsão).
- **Tecnologia em Inteligência Artificial**, UNINOVE: em andamento, com previsão de conclusão em 06/2027.
- **Tecnologia em Redes de Computadores**, UNINOVE: 2007 a 2009.

## Cursos e aprofundamento

- **Databricks:** curso Databricks Developer - Spark, SQL e Python para Análise de Dados concluído e aplicado no laboratório AdventureWorks Lakehouse.
- **Azure Data Factory:** curso concluído e aplicado nos laboratórios de ingestão incremental.
- **Microsoft Fabric e dbt:** cursos Microsoft Fabric - A Formação Completa 2026 e DBT Core Completo - Modelagem e automação de dados concluídos, com uso na rotina profissional.
- **Apache Airflow:** curso concluído, com aprofundamento em orquestração de pipelines.
- **Terraform:** curso Infraestrutura como Código com Terraform, AWS, Azure e Databricks (Data Science Academy) em andamento, com aplicação no laboratório de risco de recebíveis.
- **Data Warehouse e nuvem:** aprofundamento em arquitetura, armazenamento e processamento de dados.

## Outros estudos

Também mantenho projetos de Inteligência Artificial e Machine Learning ligados à minha formação, como [classificação de imagens com VGG16](https://github.com/AlexAlvesInacio/transfer-learning-vgg16) e [recomendação de imagens por similaridade](https://github.com/AlexAlvesInacio/recomendador-imagens-similaridade).

## English overview

I am a Data and Automation Analyst at Alumitre Esquadrias in Brazil, focused on Data Engineering. My professional work covers ERP data integration, SQL, Python, dbt, Microsoft Fabric, Power BI and AWS. My portfolio labs cover Azure Data Factory, Databricks, PySpark, Delta Lake and CI/CD with GitHub Actions. I read technical English.
