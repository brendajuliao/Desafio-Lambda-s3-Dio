# Desafio-Lambda-s3-Dio

## Descrição do Desafio
Este repositório foi criado para documentar o desafio **"Executando Tarefas Automatizadas com Lambda Function e S3"** do bootcamp da **DIO**.  
O objetivo é consolidar conhecimentos sobre **funções serverless**, **armazenamento em nuvem** e **automação com AWS Lambda** e **Amazon S3**.

---

## Objetivos de Aprendizagem
- Aplicar os conceitos de automação com AWS Lambda.
- Entender a integração entre Lambda e S3.
- Documentar um processo técnico de forma clara.
- Utilizar o GitHub para compartilhamento de documentação técnica.

---

## Conceitos Envolvidos

### 🔹 AWS Lambda
Serviço **serverless** que permite executar código sem gerenciar servidores.  
A função Lambda é acionada (trigger) por eventos — neste caso, um upload no **Amazon S3**.

### 🔹 Amazon S3
Serviço de **armazenamento de objetos** da AWS.  
Pode ser configurado para acionar uma função Lambda automaticamente ao ocorrer um evento (ex: upload de arquivo).

### 🔹 Integração Lambda + S3
Fluxo comum:
1. Um arquivo é enviado para um bucket S3.
2. O evento de upload aciona a função Lambda.
3. A função processa o arquivo (ex: redimensiona imagem, gera log, move para outro bucket, etc).

---

## Arquitetura Simulada

```text
[Usuário] 
   │
   ▼
[S3 Bucket] --- (Evento: upload) ---> [AWS Lambda Function]
                                         │
                                         ▼
                                   [Processamento do Arquivo]
