# lambda-s3-desafio
“Desafio DIO – Automatizando tarefas com Lambda e S3”
🧠 Desafio DIO – Automatizando Tarefas com Lambda e S3
🎯 Objetivo

Este desafio teve como objetivo consolidar meus conhecimentos sobre AWS Lambda e Amazon S3, aplicando automação de tarefas na nuvem e documentando todo o processo.

🧩 Passos Realizados

Criação do Bucket S3

Nome do bucket: meu-bucket-lambda-glauce

Região: us-east-1

Configurado para armazenar arquivos de teste do Lambda.

Criação da Função Lambda

Nome: ProcessaS3Glauce

Linguagem: Python 3.11

Função: processar eventos do S3 e exibir no log o nome do arquivo enviado.

Configuração do Gatilho S3 → Lambda

Evento selecionado: PUT

O Lambda é acionado automaticamente ao enviar um arquivo para o bucket.

Permissões configuradas automaticamente pelo console.

Testes

Arquivo enviado: teste.txt

Lambda processou automaticamente, com saída confirmada nos logs do CloudWatch.

📸 Capturas de Tela

As imagens estão na pasta /images:

s3_bucket.png → mostrando o bucket criado

lambda_function.png → mostrando a função Lambda

gatilho_s3.png → mostrando o gatilho S3 configurado

log_test.png → mostrando o teste bem-sucedido no CloudWatch

💭 Conclusão

Com este desafio, aprendi a:

Criar buckets no S3 e enviar arquivos

Criar funções Lambda e configurá-las para rodar automaticamente

Integrar serviços AWS de forma serverless

Registrar logs e validar a execução de funções

Essa prática reforçou minha compreensão de Cloud Computing e automatização de processos na AWS.

📚 Tecnologias Utilizadas

Amazon S3

AWS Lambda

Python 3.11

CloudWatch
