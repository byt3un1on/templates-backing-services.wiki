# Guia de Uso com Docker

## Introdução
Docker é utilizado para subir e gerenciar backing services de forma simples e padronizada.

## Pré-requisitos
- Docker instalado
- Docker Compose recomendado

## Subindo um Backing Service
Exemplo: Subindo o PostgreSQL
```bash
docker run --name postgres -e POSTGRES_PASSWORD=senha123 -p 5432:5432 -d postgres:latest
```

## Usando Docker Compose
Exemplo de arquivo `docker-compose.yml`:
```yaml
version: '3.8'
services:
  postgres:
    image: postgres:latest
    environment:
      POSTGRES_PASSWORD: senha123
    ports:
      - "5432:5432"
```

Para subir:
```bash
docker-compose up -d
```

## Dicas
- Sempre utilize variáveis de ambiente para senhas e configurações
- Consulte a documentação oficial dos serviços para opções avançadas
