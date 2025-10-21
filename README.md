# Laborat-rio-AWS-Lambda-e-S3---Automatiza-o-de-Tarefas

## Descrição do Projeto
Este laboratório tem como objetivo consolidar conhecimentos em **AWS Lambda** e **Amazon S3**, aplicando tarefas automatizadas e registrando insights sobre a prática. O repositório serve como material de referência para futuras implementações de automação em cloud.

## Objetivos de Aprendizagem
Ao concluir este desafio, fui capaz de:
- Aplicar conceitos de **AWS Lambda** para execução de código sem gerenciamento de servidores.
- Automatizar tarefas utilizando eventos do **S3** como gatilho.
- Documentar processos técnicos de forma clara e estruturada.
- Organizar um repositório no **GitHub** como ferramenta de compartilhamento de aprendizado.

## Ferramentas e Serviços Utilizados
- **AWS Lambda**: execução de código serverless acionado por eventos.
- **Amazon S3**: armazenamento de objetos e gatilhos para eventos Lambda.
- **AWS CLI**: configuração e testes de integração entre serviços.
- **GitHub**: versionamento e organização da documentação.

## Passo a Passo da Implementação
1. Criar um **bucket S3** para armazenar arquivos de teste.
2. Criar uma **função Lambda** em Python, configurando a função para ser acionada por eventos do S3 (upload de arquivo).
3. Conceder **permissões IAM** adequadas para Lambda acessar o bucket S3.
4. Testar a função enviando arquivos para o bucket e validando se a Lambda executa corretamente.
5. Documentar os processos, dificuldades e aprendizados no repositório.

## Insights e Aprendizados
- Aprendi a **integrar Lambda e S3**, permitindo automação de tarefas sem intervenção manual.
- Entendi a importância de **policies IAM bem configuradas**, garantindo segurança e funcionalidade.
- Testes automatizados facilitam a identificação de erros rapidamente.
- A documentação do GitHub permite **organizar e compartilhar conhecimento**, útil para revisões futuras ou trabalho em equipe.
- Compreendi que a **serverless architecture** é eficiente para tarefas event-driven, reduzindo custos e manutenção.

## Conclusão
Este laboratório demonstrou como **automatizar tarefas usando AWS Lambda e S3**, proporcionando aprendizado prático em integração de serviços cloud. A prática reforçou conceitos de **event-driven architecture**, **automatização de processos** e **boas práticas de documentação**. Este material pode ser utilizado como referência para projetos futuros, ampliando habilidades em **infraestrutura serverless** na AWS.
