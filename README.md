# QA API Testing Automation

Testes de API REST com Postman e JavaScript, usando a API pública [JSONPlaceholder](https://jsonplaceholder.typicode.com).

## Cenários

| Requisição | Cenário | Status esperado | O que é validado |
|---|---|---|---|
| GET `/users/{id}` | Consultar usuário por ID | 200 | Dados do usuário, incluindo e-mail válido |
| GET `/users/99999` | Usuário inexistente (negativo) | 404 | JSON vazio e tempo de resposta |
| POST `/users` | Criar usuário | 201 | Nome, e-mail, ID e contrato JSON |
| PUT `/users/1` | Atualizar usuário | 200 | Nome, ID, e-mail e campos obrigatórios |
| DELETE `/users/1` | Excluir usuário | 200 | Objeto vazio e tempo de resposta |

## Resultado

Execução local no Collection Runner: **19 testes aprovados, 0 falhas**.

![Resultado no Collection Runner](evidencias/collection-runner.png)

## Evidências por requisição

**GET por ID:** [resposta](evidencias/get-id-resposta.png) · [testes](evidencias/get-id-testes.png)

**GET inexistente:** [resposta](evidencias/get-inexistente-resposta.png) · [testes](evidencias/get-inexistente-testes.png)

**POST:** [resposta](evidencias/post-resposta.png) · [testes](evidencias/post-testes.png)

**PUT:** [resposta](evidencias/put-resposta.png) · [testes](evidencias/put-testes.png)

**DELETE:** [resposta](evidencias/delete-resposta.png) · [testes](evidencias/delete-testes.png)

## Como executar

Com o Node.js instalado:

```bash
npm install -g newman
newman run postman/collection.json -e postman/environment.json
```

Ou importe os dois arquivos da pasta `postman/` no Postman e use o Collection Runner.

## Limitação conhecida

O JSONPlaceholder apenas simula POST, PUT e DELETE: nenhum dado é gravado. Por isso os testes validam a resposta de cada requisição, e não a persistência.

## Tecnologias

Postman · JavaScript · Newman
