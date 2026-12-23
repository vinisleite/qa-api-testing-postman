# QA API Testing Automation

[![API Tests - Newman](https://github.com/vinisleite/qa-api-testing-postman/actions/workflows/api-tests.yml/badge.svg)](https://github.com/vinisleite/qa-api-testing-postman/actions/workflows/api-tests.yml)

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

## Integração Contínua (CI/CD)

### Evidência da execução no GitHub Actions

A execução automatizada com Newman apresentou
19 assertions aprovadas e nenhuma falha.

![Execução dos testes no GitHub Actions](evidencias/github-actions-results.png)

### Como funciona

1. Uma alteração é enviada para a branch `main`.
2. O GitHub Actions inicia o workflow `API Tests - Newman`.
3. O ambiente é preparado com Node.js.
4. O Newman executa a coleção Postman utilizando o ambiente configurado.
5. Os resultados são apresentados nos logs da execução.
6. Um relatório JUnit é gerado e disponibilizado como artefato.

### Tecnologias utilizadas

- Postman
- JavaScript
- Newman
- GitHub Actions
- Node.js
- JUnit XML

### Resultado da execução

- **5 requisições executadas**
- **19 assertions aprovadas**
- **0 falhas**

O workflow também pode ser executado manualmente pela aba
Actions do repositório.
