# API REST com JWT - Exemplo de Uso com Postman

Este documento fornece instruções sobre como executar chamadas para a API REST utilizando o Postman, incluindo autenticação com JWT.

## Pré-requisitos

- Postman instalado
- API em execução no endereço `http://localhost:8081`

## Autenticação

### Login

1. Abra o Postman.
2. Crie uma nova requisição.
3. Configure a requisição conforme abaixo:

   - **Método:** POST
   - **URL:** `http://localhost:8081/auth/login`
   - **Headers:**
     - `Content-Type: application/json`
   - **Body:**
     ```json
     {
         "username": "username@email.com",
         "password": "Admin@123"
     }
     ```

4. Clique em **Send**.
5. A resposta deve conter um campo `access_token`. Copie o valor do token.

### Exemplo de Resposta

```json
{
    "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c",
    "expires_in": 0
}
```

## Chamadas Autenticadas

### Obter Informações do Usuário Autenticado

1. Crie uma nova requisição no Postman.
2. Configure a requisição conforme abaixo:

   - **Método:** GET
   - **URL:** `http://localhost:8081/auth/me`
   - **Headers:**
     - `Authorization: Bearer <seu_access_token>`

3. Substitua `<seu_access_token>` pelo token copiado na etapa de login.
4. Clique em **Send**.

### Exemplo de Resposta

```json
{
    "id": 1,
    "name": "Admin",
    "cpf": "12345678910",
    "email": "username@email.com",
    "status": "ACTIVE",
    "roles": [
        "ADMIN"
    ],
    "createdDate": "2024-08-19 14:30:12",
    "lastModifiedDate": "2024-08-19 14:30:12"
}
```

### Outras Chamadas

Para outras chamadas que exigem autenticação, siga o mesmo procedimento, incluindo o cabeçalho `Authorization` com o token JWT.

#### Exemplo: Atualizar Usuário

1. Crie uma nova requisição no Postman.
2. Configure a requisição conforme abaixo:

   - **Método:** PUT
   - **URL:** `http://localhost:8081/users/1`
   - **Headers:**
     - `Authorization: Bearer <seu_access_token>`
     - `Content-Type: application/json`
   - **Body:**
     ```json
     {
         "name": "Nome do Usuário",
         "email": "username@email.com"
     }
     ```

3. Substitua `<seu_access_token>` pelo token copiado na etapa de login.
4. Clique em **Send**.
