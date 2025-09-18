# Guia de Integração de Aplicações

## Introdução
Este guia mostra como conectar aplicações aos backing services utilizando exemplos práticos.

## Exemplo: Conectando Node.js ao PostgreSQL
```js
const { Client } = require('pg');
const client = new Client({
  host: 'localhost',
  port: 5432,
  user: 'postgres',
  password: 'senha123',
  database: 'postgres'
});
client.connect()
  .then(() => console.log('Conectado ao PostgreSQL!'))
  .catch(err => console.error('Erro:', err));
```

## Exemplo: Conectando Python ao Redis
```python
import redis
r = redis.Redis(host='localhost', port=6379, db=0)
r.set('chave', 'valor')
print(r.get('chave'))
```

## Boas Práticas
- Utilize variáveis de ambiente para credenciais
- Documente configurações específicas de cada serviço
- Teste a conexão localmente antes de subir para produção
