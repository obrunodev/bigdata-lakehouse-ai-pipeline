# ⚡ Big Data & Cloud Lakehouse Pipeline (Em Desenvolvimento 🛠️)

Este repositório conterá a evolução arquitetural do pipeline tradicional de dados, migrando o processamento local para uma arquitetura de alta escala (**Big Data**), utilizando processamento distribuído, armazenamento em formato de **Lakehouse** e integração com **Inteligência Artificial**. 

> 📌 **Nota de Portfólio:** Este projeto representa o passo seguinte ao repositório `ecommerce-analytics-pipeline`. O objetivo aqui é tratar volumes massivos de dados (escala de Gigabytes/Terabytes) onde ferramentas locais como Pandas e PostgreSQL não possuem performance escalável.

---

## 🏗️ Arquitetura Proposta

O fluxo de dados foi desenhado para eliminar gargalos de hardware local, utilizando computação em nuvem e processamento distribuído:

```text
[ API Externa / Logs ] 
          │
          ▼
[ FastAPI Ingestion + IA ] ──> Classificação/Enriquecimento via LLM
          │
          ▼
   [ Cloud Storage ] ─────────> Camada Bronze (Dados Brutos / JSON)
          │
          ▼ (Orquestração via Databricks Workflows / Airflow)
   [ Apache Spark ] ──────────> Processamento Distribuído (PySpark)
          │
          ├───► [ Camada Silver ] ──> Limpeza e Desduplicação (Delta Lake)
          │
          └───► [ Camada Gold ] ──> Agregações e Regras de Negócio (Delta Lake)
                                         │
                                         ▼
                             [ Data Lakehouse Analytics ]
```

## 🛠️ Stack Tecnológica (Alvo)

Ingestão e Enriquecimento: FastAPI + OpenAI API / LangChain (IA para categorização)

- **Processamento de Big Data:** Apache Spark (PySpark)
- **Formato de Armazenamento:** Delta Lake (ACID Compliance em Data Lakes)
- **Plataforma de Dados:** Databricks (Community Edition / Cloud)
- **Camada de Nuvem:** AWS (S3 para Storage / Glue para Catálogo) ou equivalente em GCP/Azure

## 📂 Organização Planejada do Repositório

```text
├── api_ingestion_ai/     # FastAPI modificado para enriquecer dados com IA na entrada
│   ├── app/
│   │   ├── main.py
│   │   └── ai_agent.py   # Integração com LLM para análise de dados brutos
│   └── Dockerfile
├── databricks_notebooks/ # Notebooks Spark exportados (ou scripts .py de produção)
│   ├── 01_bronze_to_silver.py # Limpeza pesada via PySpark
│   └── 02_silver_to_gold.py   # Criação do modelo analítico em tabelas Delta
├── infrastructure/       # Scripts de IaC (Terraform) ou guias de setup Cloud (AWS/GCP)
└── README.md             # Documentação técnica da evolução do projeto
```

## 🎯 Objetivos Técnicos de Aprendizado (O que este projeto valida)

- **Substituição do Pandas pelo PySpark:** Migração do processamento single-node para processamento distribuído na nuvem, lidando com grandes volumes de dados de forma performática.
- **Arquitetura Medalhão (Bronze, Silver, Gold):** Organização do Data Lakehouse em camadas de maturidade de dados usando o formato de arquivo Delta Lake.
- **Uso de IA no Pipeline:** Aplicação prática de Engenharia de Prompt e LLMs para enriquecer os dados antes de salvá-los (ex: análise de sentimentos ou categorização automática de produtos).
- **Governança e Nuvem:** Entendimento prático de permissões de arquivos, partições de dados no AWS S3 e execução de jobs no Databricks.
