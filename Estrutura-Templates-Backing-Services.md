# Estrutura dos Templates e Backing Services

## O que são Templates?
Templates são aplicações modelo que servem como base para projetos, facilitando o aprendizado e a padronização de práticas.

## O que são Backing Services?
Backing services são componentes externos essenciais para aplicações modernas, como bancos de dados, sistemas de mensageria, cache, autenticação, entre outros.

## Organização do Repositório
- Cada backing service possui um manifesto próprio
- Os manifestos descrevem como subir o serviço com Docker
- Exemplos de integração são fornecidos para cada serviço

## Exemplos de Backing Services
- PostgreSQL
- Redis
- RabbitMQ
- MongoDB
- MinIO

## Estrutura Recomendada
```
/backing-services/
  ├── postgres/
  ├── redis/
  ├── rabbitmq/
  ├── ...
/templates/
  ├── app-nodejs/
  ├── app-python/
  ├── ...
```

Cada pasta contém documentação, manifestos e exemplos de uso.
