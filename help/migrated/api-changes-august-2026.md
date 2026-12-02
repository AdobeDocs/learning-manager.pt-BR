---
description: Alterações de API no ALM
jcr-language: en_us
title: Alterações na API na versão de agosto de 2026 do Adobe Learning Manager
product_v2:
  - id: ed12e5b7-96e3-45e7-a17f-de222065ebcb
    internal-label: Learning Manager
source-git-commit: f00d2be7e631c4c16cde39f504897731a12acd37
workflow-type: tm+mt
source-wordcount: '4879'
ht-degree: 2%
---

# Alterações na API na versão de agosto de 2026 do Adobe Learning Manager

## API do administrador de grupos de usuários no Adobe Learning Manager

Esta versão adiciona três novos endpoints de API públicos com escopo de administrador para gerenciar grupos de usuários personalizados de forma programática. Você pode criar, renomear e excluir grupos de usuários personalizados sem usar o aplicativo Admin, permitindo automatizar o gerenciamento de grupos como parte de sua identidade ou fluxos de trabalho de provisionamento.

Esses endpoints funcionam apenas com grupos de usuários personalizados. Os grupos gerenciados pelo sistema, como o grupo Todos os usuários e os grupos de usuários gerados automaticamente, têm somente leitura: true na resposta da API e não pode ser modificado nem excluído por meio desses endpoints.

Para obter os requisitos de autenticação da API, consulte [Autenticação da API do Adobe Learning Manager](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/integration/developer-manual#authentication-using-oauth-20).

### Pontos finais de API de grupos de usuários

Todos os três pontos de extremidade exigem um token de acesso de administrador com permissões de gravação (ROLE_ADMIN).

| **Método** | **Caminho** | **Operação** | **Código de êxito** |
|---|---|---|---|
| POST | /primeapi/v2/userGroups | Criar um grupo de usuários personalizado | 201 Criado |
| PUT | /primeapi/v2/userGroups/{id} | Atualizar o nome ou a descrição de um grupo | 200 OK |
| DELETE | /primeapi/v2/userGroups/{id} | Excluir um grupo de usuários personalizado | 204 Sem conteúdo |

### **Cabeçalhos de solicitação comuns**

Todos os três pontos de extremidade exigem os seguintes cabeçalhos.

```
Authorization: Bearer \<access-token\>
X-acap-user: \<user-id\>
X-acap-account: \<account-id\>
X-acap-caller-role: ROLE_ADMIN
Content-Type: application/vnd.api+json
Accept: application/vnd.api+json
```

### **Criar um grupo de usuários**

```
POST /primeapi/v2/userGroups
```

Cria um novo grupo de usuários personalizado com uma lista inicial de membros. O grupo fica imediatamente disponível para uso no aplicativo do administrador.

#### **Corpo da solicitação**

```
{
  "name": "Marketing Team",
  "description": "Custom user group for marketing onboarding",
  "data": [
    { "type": "user", "id": "11282373" },
    { "type": "user", "id": "11282374" }
  ]
}
```

#### **Parâmetros de solicitação**

| **Parâmetro** | **Obrigatório** | **Tipo** | **Descrição** |
|---------------|--------------|----------|-------------------------------------------------------------------------------------|
| nome | Sim | cadeia de caracteres | Nome de exibição do grupo. Não pode estar em branco ou conter apenas espaços em branco. |
| descrição | Não | cadeia de caracteres | Descrição opcional da finalidade do grupo. |
| dados | Sim | matriz | Lista inicial de membros. Mínimo de 1 item, máximo de 100 itens. |
| data[].type | Sim | cadeia de caracteres | Deve ser “user”. Nenhum outro tipo de recurso é aceito. |
| data[].id | Sim | cadeia de caracteres | Cadeia de caracteres numérica de ID de usuário. O usuário deve pertencer à conta e ter o status ATIVO. |

>[!NOTE]
>
>A matriz de dados só é usada na criação para definir a lista de membros inicial. Para adicionar ou remover membros após a criação, use os endpoints de associação ao grupo de usuários existente.

#### **Resposta 201 Criada**

```
{
  "links": {
    "self": "https://<host>/primeapi/v2/userGroups"
  },
  "data": {
    "id": "2769204",
    "type": "userGroup",
    "attributes": {
      "dateCreated": "2026-06-04T14:19:53.000Z",
      "description": "Custom user group for marketing onboarding",
      "name": "Marketing Team",
      "readOnly": false,
      "userCount": 2
    }
  }
}
```

#### **POST de regras de validação**

| **#** | **Validação** | **Código de erro** | **Acionador** |
|-------|-------------------------------------------------------|----------------------------------------------------------|------------------------------------------------|
| 1 | o nome está presente e não está em branco | USERGROUP_CREATE_NAME_REQUIRED | Nome omitido ou somente espaço em branco |
| 2 | os dados contêm pelo menos um usuário | USERGROUP_CREATE_USERS_REQUIRED | dados ausentes ou matriz vazia |
| 3 | os dados contêm 100 usuários ou menos | USERGROUP_USERS_MAX_LIMIT_EXCEEDED | Mais de 100 entradas nos dados[] |
| 4 | Todas as IDs de usuário são sequências numéricas | INVALID_USER_IDS | Cadeia de caracteres não numérica encontrada em data[].id |
| 5 | Todos os usuários existem na conta e têm o status ATIVO | INVALID_USER_IDS / USERGROUP_CREATE_USERS_NOT_IN_ACCOUNT | Usuário não encontrado ou não ativo |
| 6 | A conta não atingiu o limite de grupos personalizados | 400 | Limite em nível de conta para grupos personalizados excedido |

### **Atualizar um grupo de usuários**

```
PUT /primeapi/v2/userGroups/{id}
```

Atualiza o nome e/ou a descrição de um grupo de usuários personalizado existente. Este ponto de extremidade não pode adicionar ou remover membros do grupo.

Qualquer um dos campos pode ser omitido; a omissão de um campo deixa seu valor atual inalterado. Passar nulo para descrição limpa-o. A transmissão de uma sequência em branco para o nome foi rejeitada.

#### **Corpo da solicitação**

```json
{
  "name": "Updated Group Name",
  "description": "Updated description text"
}
```

#### **Parâmetros de solicitação**

| **Parâmetro** | **Obrigatório** | **Tipo** | **Descrição** |
|---------------|--------------|----------|---------------------------------------------------------------------------|
| nome | Sim | cadeia de caracteres | Novo nome para exibição. Não deve ficar em branco se fornecido. Omita para deixar inalterado. |
| descrição | Não | cadeia de caracteres | Nova descrição. Passar nulo para limpar. Omita para deixar inalterado. |

#### **Resposta 200 OK**

```
{
  "data": {
    "type": "userGroup",
    "id": "2767870",
    "attributes": {
      "name": "Updated Group Name",
      "description": "Updated description text",
      "readOnly": false,
      "state": "Active",
      "userCount": 3
    }
  }
}
```

#### **PUT de regras de validação**

| **#** | **Validação** | **Código de erro** | **Acionador** |
|-------|-------------------------------------|----------------------------------------|----------------------------------------------------------|
| 1 | dados nulos ou ausentes | USERGROUP_UPDATE_USERS_NOT_ALLOWED | O chamador passou dados não nulos tentando alterar a associação |
| 2 | o nome, se fornecido, não está em branco | USERGROUP_UPDATE_NAME_BLANK | nome enviado como cadeia de caracteres somente de espaço em branco |
| 3 | O grupo existe nesta conta | INVALID_USER_GROUP_ID | Parâmetro de caminho {id} desconhecido |
| 4 | O grupo ainda não foi excluído | DELETED_USERGROUP | O grupo foi excluído anteriormente |
| 5 | O grupo readOnly é falso | READ_ONLY_USERGROUP | Grupo gerenciado pelo sistema |
| 6 | Grupo é um tipo personalizado (não sistema) | USERGROUP_UPDATE_OPERATION_NOT_ALLOWED | Tipo de grupo interno do sistema |

### **Excluir um grupo de usuários**

```
DELETE /primeapi/v2/userGroups/{id}
```

Marca o grupo de usuários personalizado especificado como excluído. O registro do grupo não é removido permanentemente; seu estado é definido como EXCLUÍDO, o que o torna invisível no aplicativo do administrador e inelegível para uso em novas configurações. A ID do grupo não pode ser reutilizada.

#### **Exemplo de solicitação**

```
DELETE /primeapi/v2/userGroups/2767870
Authorization: Bearer <access-token>
X-acap-user: <user-id>
X-acap-account: <account-id>
X-acap-caller-role: ROLE_ADMIN
```

#### **Resposta 204 Sem Conteúdo**

O corpo da resposta está vazio.

>[!NOTE]
>
>DELETE não é idempotente. O envio de uma segunda solicitação de DELETE para o mesmo ID de grupo retorna um erro 400 com o código DELETED_USERGROUP — não 204. Tratar uma resposta 400 DELETED_USERGROUP como confirmação de que o grupo já foi excluído. Não há suporte para exclusão em massa; cada grupo requer uma solicitação DELETE separada.

#### **DELETE de regras de validação**

| **#** | **Validação** | **Código de erro** | **Acionador** |
|-------|-------------------------------------|----------------------------------------|---------------------------------------------------|
| 1 | O grupo existe nesta conta | INVALID_USER_GROUP_ID | Parâmetro de caminho {id} desconhecido |
| 2 | O grupo ainda não foi excluído | DELETED_USERGROUP | Repita o DELETE em um grupo que já esteja no estado DELETED |
| 3 | O grupo readOnly é falso | READ_ONLY_USERGROUP | Grupo gerenciado pelo sistema |
| 4 | Grupo é um tipo personalizado (não sistema) | USERGROUP_UPDATE_OPERATION_NOT_ALLOWED | Tipo de grupo interno do sistema |

## API de aprendizado externa no Adobe Learning Manager

Esta versão adiciona cinco novos endpoints de API com escopo de aluno para o recurso de aprendizado externo. Esses endpoints permitem que os alunos criem, recuperem e atualizem envios de aprendizado externos de forma programática, por exemplo, a partir de um aplicativo móvel, um sistema de RH integrado ou um portal de aprendizado personalizado.

O fluxo de trabalho de aprendizado externo por meio da API espelha o fluxo de trabalho no aplicativo do aluno: um aluno envia detalhes de treinamento e um documento de prova opcional, seu gerente direto recebe uma notificação para revisar o envio e, na aprovação, o registro aparece na transcrição do aluno.

Todos os cinco pontos de extremidade têm escopo do aluno. Um aluno só pode acessar seus próprios envios — a API retorna um erro se um aluno tentar acessar os dados de outro aluno.

Para obter os requisitos de autenticação da API, consulte [Autenticação da API do Adobe Learning Manager](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/integration/developer-manual#authentication-using-oauth-20).

### Pontos de extremidade da API de aprendizado externos

Todos os pontos de extremidade exigem um token de acesso do aluno (ROLE_LEARNER).

| **Método** | **Caminho** | **Operação** | **Código de êxito** |
|------------|---------------------------------------|----------------------------------|------------------|
| GET | /primeapi/v2/externalLearningSettings | Buscar configuração do formulário da conta | 200 OK |
| GET | /primeapi/v2/externalLearnings | Listar os envios do chamador | 200 OK |
| GET | /primeapi/v2/externalLearnings/{id} | Buscar um único envio | 200 OK |
| POST | /primeapi/v2/externalLearnings | Criar um novo envio | 201 Criado |
| PUT | /primeapi/v2/externalLearnings/{id} | Atualizar um envio pendente | 200 OK |

### Cabeçalhos de solicitação comuns

```
Authorization: Bearer <access-token>
X-acap-user: <user-id>
X-acap-account: <account-id>
X-acap-caller-role: ROLE_LEARNER
Accept: application/vnd.api+json
Content-Type: application/vnd.api+json (POST and PUT only)
```

### Ciclo de vida do status do envio

| **Status** | **Definido por** | **Significado** | **O aluno pode atualizar?** |
|------------|------------------|-----------------------------------------|-----------------------------|
| PENDENTE | Sistema ao criar | Aguardando revisão do gerente | Sim- via PUT |
| APROVADO | Gerente | Aceito; aparece na transcrição do aluno | No- PUT retorna 409 |
| REJEITADO | Gerente | Recusado; comentário de revisão anexado | Não - criar um novo envio |

APROVADO e REJEITADO são estados terminais. Um envio rejeitado não pode ser reaberto; o aluno deve criar um novo envio.

### Buscar configuração do formulário da conta

```
GET /primeapi/v2/externalLearningSettings
```

Retorna a configuração do formulário no nível da conta. Chame esse ponto de extremidade antes de renderizar um formulário de envio. A resposta define quais campos exibir, quais são obrigatórios, seus tipos de dados e quaisquer campos personalizados configurados pelo administrador.

Verifique o atributo de nível superior ativado antes de continuar, se falso, o recurso Aprendizado externo não está ativo para esta conta e os pontos de extremidade de envio retornarão erros.

#### Resposta 200 OK

```
{
  "data": {
    "id": "8627",
    "type": "externalLearningSettings",
    "attributes": {
      "enabled": true,
      "updatedAt": "2026-06-05T06:51:20.000Z",
      "coreFields": [
        { "id": "title", "type": "TEXT", "mandatory": true, "editable": false, "order": 0 },
        { "id": "description_notes", "type": "TEXT", "mandatory": false, "editable": true, "order": 1 },
        { "id": "date", "type": "TIMESTAMP", "mandatory": false, "editable": true, "order": 2 },
        { "id": "score", "type": "NUMBER", "mandatory": true, "editable": true, "order": 3 },
        { "id": "duration", "type": "TEXT", "mandatory": false, "editable": true, "order": 4 },
        { "id": "attachments", "type": "FILE_UPLOAD", "mandatory": true, "editable": true, "order": 5 }
      ],
      "customFields": [
        {
          "id": "960369b2-...",
          "type": "NUMBER",
          "mandatory": true,
          "order": 0,
          "label": { "en_US": "Employee Code" }
        },
        {
          "id": "3c6cc6d9-...",
          "type": "DROPDOWN",
          "mandatory": true,
          "order": 1,
          "label": { "en_US": "Department" },
          "options": [
            { "option_id": "opt_1", "label": { "en_US": "IT" } },
            { "option_id": "opt_2", "label": { "en_US": "HR" } },
            { "option_id": "opt_3", "label": { "en_US": "FIN" } }
          ]
        }
      ]
    }
  }
}
```

#### Referência de campo principal

| **ID do campo** | **Tipo** | **Padrão obrigatório** | **Notas** |
|-------------------|-------------|-----------------------|----------------------------------------------------------------------------------------------------------|
| título | TEXTO | Sim | Nome do treinamento. Sempre presente. Não pode ser desabilitado pelo administrador. |
| description_notes | TEXTO | Não | Descrição ou observações de texto livre. |
| data | CARIMBO DE DATA/HORA | Não | Intervalo de datas. Forma de valor: { “start_date”: &quot;<ISO-Z>“, “end_date”: &quot;<ISO-Z>&quot; }. Qualquer valor pode ser nulo. |
| pontuação | NÚMERO | Sim | Forma de valor: { “completed_score”: <number>, “max_score”: <number> }. Ambos os valores devem ser numéricos.  max_score não pode ser negativo. |
| duração | OBJETO | Não | Por exemplo, { “timeSpan”: 8, “period”: “HOURS” }. |
| anexos | FILE_UPLOAD | Sim | Prova de conclusão. **Não** passado dentro de campos[] — use o atributo submissionUrl de nível superior. |

Os campos personalizados são definidos pelo administrador e retornados em customFields[]. Suas IDs, tipos, sinalizadores obrigatórios, etiquetas e opções suspensas variam de acordo com a configuração da conta.

### Listar envios

```
GET /primeapi/v2/externalLearnings
```

Retorna uma lista paginada dos próprios envios do aluno autenticado, classificada por modifiedAt decrescente (modificado mais recentemente primeiro).

#### **Parâmetros de consulta**

| **Parâmetro** | **Padrão** | **Máximo** | **Descrição** |
|---------------|-------------|-------------|-------------------------------------------------------------------------------------------------------|
| página[deslocamento] | 0 | 5000 | Deslocamento de registro com base em zero. |
| página[limite] | 10 | 100 | Registros por página. Valores acima de 100 são silenciosamente fixados em 100. |
| ls_qp_status | — | — | Filtrar por status. Omitir para todos os resultados. Valores válidos: PENDING, APPROVED, REJECTED (não diferencia maiúsculas de minúsculas). |

#### **Resposta 200 OK**

```
{
  "links": {
    "next": "/primeapi/v2/externalLearnings?page[offset]=10&page[limit]=10"
  },
  "data": [
    { "id": "1001", "type": "externalLearning", "attributes": { "status": "PENDING", ... } },
    { "id": "1002", "type": "externalLearning", "attributes": { "status": "APPROVED", ... } }
  ]
}
```

### Buscar um envio

```
GET /primeapi/v2/externalLearnings/{id}
```

Retorna o registro completo de um único envio pertencente ao aluno autenticado.

#### **Resposta 200 OK

```
{
  "data": {
    "id": "1001",
    "type": "externalLearning",
    "attributes": {
      "submissionUrl": "https://<cdn-url>/cert.pdf",
      "title": "Java Fundamentals Certification",
      "status": "PENDING",
      "creationSource": "LEARNER",
      "createdAt": "2026-04-14T08:30:00.000Z",
      "modifiedAt": "2026-04-16T11:45:00.000Z",
      "fields": [ "...resolved against live settings..." ]
    },
    "relationships": {
      "reviewerUser": { "data": null }
    }
  }
}
```

### Criar um envio

```
POST /primeapi/v2/externalLearnings
```

Cria um novo envio de aprendizado externo no estado PENDENTE. Todos os campos obrigatórios definidos nas configurações da conta devem ser incluídos. Após um POST bem-sucedido, o gerente do aluno recebe uma notificação na plataforma para revisar o envio.

### **Carregamento de arquivo**

O campo de anexos é tratado separadamente dos outros campos. Não o inclua dentro de campos[]. Em vez disso:

&#x200B;1. Obtenha um URL de upload S3 pré-assinado no ponto de extremidade de upload de arquivos do ALM.

&#x200B;2. Faça upload do arquivo nesse URL.

&#x200B;3. Transmita o URL resultante como o atributo submissionUrl de nível superior em sua solicitação POST.

#### **Corpo da solicitação**

```
{
  "data": {
    "type": "externalLearning",
    "attributes": {
      "submissionUrl": "<pre-signed-upload-url>",
      "fields": [
        { "id": "title", "type": "TEXT", "value": "Java Fundamentals Certification" },
        { "id": "description_notes", "type": "TEXT", "value": "Completed via online course platform." },
        { "id": "date", "type": "TIMESTAMP", "value": { "start_date": "2026-05-01T00:00:00.000Z", "end_date": "2026-05-15T00:00:00.000Z" } },
        { "id": "score", "type": "NUMBER", "value": { "achieved_score": 88, "max_score": 100 } },
        { "id": "duration", "type": "TEXT", "value": "40 hours" },
        { "id": "960369b2-...", "type": "NUMBER", "value": "1225" },
        { "id": "3c6cc6d9-...", "type": "DROPDOWN", "value": "opt_3" }
      ]
    }
  }
}
```

#### Formas de valor do campo

| **Tipo de campo** | **Forma de valor** | **Exemplo** |
|----------------|---------------------------------------------------------|----------------------------------------------------------------|
| TEXTO | String | “Fundamentos do Java” |
| NÚMERO | Objeto com reach_score e max_score | { “completed_score”: 88, “max_score”: 100 } |
| CARIMBO DE DATA/HORA | Objeto com start_date e end_date (ISO 8601 ou null) | { “start_date”: “2026-05-01T00:00:00.000Z”, “end_date”: null } |
| MENU SUSPENSO | sequência de caracteres option_id das configurações da conta | “opt_3” |
| FILE_UPLOAD | Não permitido dentro de campos[] — use submissionUrl | — |

#### POST de regras de validação

| **#** | **Validação** | **Acionador** |
|-------|-----------------------------------------------------------------|----------------------------------------------------------|
| 1 | O aprendizado externo está ativado para a conta | Sinalizador de recurso desabilitado |
| 2 | Todos os campos obrigatórios estão presentes nos campos[] | Campo obrigatório omitido |
| 3 | Cada ID de campo, tipo e forma de valor correspondem às configurações da conta | Tipo incorreto ou objeto de valor malformado |
| 4 | O tipo FILE_UPLOAD não está presente nos campos[] | Anexo enviado dentro de campos[] em vez de submissionUrl |
| 5 | submissionUrl é um URL pré-assinado S3 válido | URLs CDN e URLs não S3 rejeitadas no momento da criação |
| 6 | submissionUrl presente quando attachments.mandatory é true | Anexos são necessários, mas submissionUrl está ausente |

### Atualizar um envio

```
PUT /primeapi/v2/externalLearnings/{id}
```

Atualiza um envio PENDENTE existente. Somente envios PENDING podem ser atualizados. A tentativa de PUT de um envio APPROVED ou REJECTED retorna um erro 409.

**Este ponto de extremidade usa semântica de substituição completa.** Forneça a matriz completa fields[] em cada solicitação PUT, não apenas os campos que você está alterando. Os campos omitidos da matriz são apagados.

#### Campos que o aluno pode atualizar

| **Campo/atributo** | **O aluno pode atualizar** | **Notas** |
|-----------------------|------------------------|----------------------------------------------------------------------------|
| campos[] | Sim | Substituição completa — inclua todos os campos, não apenas os alterados |
| submissionUrl | Sim | URLs CDN são aceitas no PUT; URLs pré-assinadas S3 são necessárias somente no POST |
| reviewerUserId | Não | Definir por ação do gerente; somente leitura para o aluno |
| reviewedAt | Não | Definir por ação do gerente; somente leitura para o aluno |
| reviewerComment | Não | Definir por ação do gerente; somente leitura para o aluno |
| status | Não | Controlado pelo gerente: PENDENTE → APROVADO ou REJEITADO |
| creationSource | Não | Sempre aluno para envios criados por API |
| createdAt | Não | Definir no momento da criação; imutável |

#### Corpo da solicitação

```
{
  "data": {
    "type": "externalLearning",
    "attributes": {
      "submissionUrl": "<cdn-url>/cert-v2.pdf",
      "fields": [
        { "id": "title", "type": "TEXT", "value": "Java Fundamentals — Updated" },
        { "id": "description_notes", "type": "TEXT", "value": "Updated notes." },
        { "id": "date", "type": "TIMESTAMP", "value": { "start_date": null, "end_date": null } },
        { "id": "score", "type": "NUMBER", "value": { "achieved_score": 92, "max_score": 100 } },
        { "id": "duration", "type": "TEXT", "value": "42 hours" },
        { "id": "960369b2-...", "type": "NUMBER", "value": "1227" },
        { "id": "3c6cc6d9-...", "type": "DROPDOWN", "value": "opt_2" }
      ]
    }
  }
}
```

## API para ID de certificação relevante para o aluno e ID de certificação raiz no LT

Quando uma certificação recorrente é renovada, o Adobe Learning Manager cria uma nova versão da certificação e inscreve automaticamente os alunos ativos nela. Se a integração consultar dados de certificação diretamente em vez de depender da experiência do aluno do Adobe Learning Manager, você pode usar essa API para determinar exatamente qual versão de uma certificação recorrente é relevante para um aluno específico a qualquer momento.

### Finalidade da API

As certificações recorrentes geram uma nova ID de certificação toda vez que são renovadas. Na experiência nativa do aluno do Adobe Learning Manager, somente a versão relevante para cada aluno é exibida. As versões mais antigas são ocultadas automaticamente assim que um aluno passa para uma mais recente.

Se a sua integração recuperar dados de certificação independentemente, por exemplo, para exibir informações de certificação em um portal externo, ela pode não aplicar automaticamente essa filtragem. Sem ela, um aluno podia ver cada versão histórica de uma certificação recorrente, incluindo aquelas que não eram mais relevantes para ele, sem nenhuma indicação sobre a qual agir.

Essa API resolveu essa lacuna. Dado o ID de certificação raiz, ele retorna a versão de certificação específica que se aplica a um determinado aluno, contabilizando seu histórico de inscrição e quaisquer recorrências.

### Entender a recorrência da certificação

Quando uma certificação é configurada para recorrência, cada renovação cria uma nova versão de certificação com sua própria ID exclusiva. Todas as versões retornam a uma única **ID de certificação raiz**, a ID da certificação original quando ela foi criada pela primeira vez.

Por exemplo, uma certificação que se repete todos os meses pode produzir uma sequência de versões ao longo do tempo, onde cada nova versão é gerada automaticamente quando o intervalo de recorrência é atingido. Os alunos que estão inscritos ativamente quando ocorre uma recorrência são inscritos automaticamente na nova versão.

Como cada versão tem uma ID distinta, a versão relevante de um aluno depende de sua linha do tempo de inscrição individual:

- Um aluno que se inscreveu antes de uma recorrência e concluiu a certificação antes da próxima recorrência terá percorrido várias versões ao longo do tempo.

- Um aluno que se inscreve parcialmente em um ciclo de recorrência é inscrito diretamente na versão atual no momento da inscrição.

### Determinar a versão de certificação relevante

Use a API da versão de certificação para identificar qual versão de uma certificação recorrente é relevante para um aluno específico.

Forneça a **ID de certificação raiz** como entrada. A API avalia o histórico de inscrição do aluno e retorna a versão apropriada com base nas seguintes regras:

| **Estado do aluno** | **O que a API retorna** |
|--------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| O aluno ainda não está inscrito na certificação | A versão mais recente disponível da certificação |
| O aluno está inscrito no momento | A versão específica na qual o aluno está inscrito no momento, contabilizando todas as recorrências que ocorreram desde a sua inscrição original |

Isso significa que dois alunos que consultam a mesma ID de certificação raiz ao mesmo tempo podem receber resultados diferentes, dependendo do histórico de inscrição individual de cada aluno.

>[!NOTE]
>
>Pode haver uma breve janela durante uma recorrência, enquanto a nova versão está sendo criada e as inscrições estão sendo migradas, na qual a API pode retornar a versão que está prestes a ser substituída, em vez da versão recém-criada.

**Exemplo**

Considere uma certificação que se repete mensalmente, onde quatro versões foram criadas ao longo do tempo devido a recorrências sucessivas:

- Um aluno que se inscreveu na primeira versão e progrediu em cada recorrência à medida que ocorreu será retornado para a versão, ele está atualmente ativo em, o que reflete seu próprio histórico de conclusão e recorrência, não necessariamente a versão mais recente que existe.

- Um aluno que ainda não se inscreveu será retornado para a versão criada mais recentemente, pois essa é a versão na qual novas inscrições devem ingressar.

Isso permite que a integração sempre direcione um aluno para a versão de certificação que é relevante para ele, em vez de mostrar cada versão histórica ou adivinhar qual se aplica.

### Referência da API

**Obter a certificação aplicável para uma certificação raiz**

```
GET /primeapi/v2/learningObjects/{loId}/applicableCertification
```

Resolve a versão de certificação que se aplica ao aluno atual, dada a ID de uma certificação raiz. Para alunos inscritos, isso retorna a versão na qual eles estão inscritos no momento. Para alunos não inscritos, isso retorna a versão ativa mais recente.

| **Propriedade** | Valor **1&rbrace;** |
|----------------------------------------------------------|--------------------------|
| **Escopo** | Acesso de leitura do aluno |
| **Limite de taxa (chamadas padrão de aluno)** | 70 solicitações por minuto |
| **Limite de taxa (credenciais de API elevadas ou de nível de administrador)** | 500 solicitações por hora |
| **Formato de resposta** | application/vnd.api+json |

>[!NOTE]
>
>Essa API retorna as informações da versão de um único aluno por vez. Ela não retorna uma lista de todas as versões de uma certificação.

**Parâmetros de caminho**

| **Parâmetro** | **Obrigatório** | **Tipo** | **Descrição** |
|---------------|--------------|----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| loID | Sim | cadeia de caracteres | A ID do objeto de aprendizado, especificamente, a certificação raiz, para a qual a versão aplicável está sendo solicitada. Isso está sujeito às permissões de acesso padrão. |

**Parâmetros de consulta**

| **Parâmetro** | **Obrigatório** | **Tipo** | **Descrição** |
|---------------|--------------|----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| incluir | Não | cadeia de caracteres | Uma lista separada por vírgulas de modelos relacionados a serem incluídos na resposta junto com a certificação resolvida, como subLOs ou inscrição. Usa a mesma sintaxe de inclusão de outros pontos de extremidade de objeto de aprendizado do Adobe Learning Manager. |

**Exemplo de solicitação**

```
GET /primeapi/v2/learningObjects/certification%3A167658/applicableCertification?include=subLOs
Accept: application/vnd.api+json
Authorization: oauth <access-token>
```

```
curl -X GET --header 'Accept: application/vnd.api+json' \
--header 'Authorization: oauth <access-token>' \
'https://<host>/primeapi/v2/learningObjects/certification%3A167658/applicableCertification?include=subLOs'
```

**Observação**: o valor loId deve ser codificado por URL. Dois-pontos em uma ID de certificação, como certification:167658, está codificado como %3A.

**Exemplo de resposta 200 OK**

A resposta usa a mesma estrutura de uma resposta de Objeto de aprendizado padrão, retornando a certificação resolvida.

>[!IMPORTANT]
>
>O campo de ID na resposta é a ID da certificação **resolvida**, a versão específica aplicável a este aluno. Normalmente, ela será diferente da ID de certificação raiz transmitida como loId, uma vez que o objetivo dessa API é traduzir uma ID raiz para a versão atual correta.

```
{
  "data": {
    "id": "string",
    "type": "string",
    "attributes": {
      "authorNames": [
        "string"
      ],
      "bannerUrl": "string",
      "catalogs": [
        ...
      ]
    }
  }
}
```

**Códigos de resposta**

| **Status** | **Significado** |
|------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 200 | A certificação aplicável foi resolvida com êxito e é retornada em resposta. |
| 400 | A loId fornecida não é uma certificação ou não é uma certificação raiz. Passe a ID da certificação original, não uma versão de recorrência, como o loId. |
| 401 / 403 | A solicitação não tem credenciais de aluno válidas ou as credenciais não têm o acesso necessário. |
| 404 | Nenhuma certificação ativa pôde ser resolvida para esta certificação raiz. Por exemplo, porque cada versão na cadeia foi desativada ou excluída ou porque a certificação não tem nenhuma referência de certificação raiz registrada. Uma 404 também pode ocorrer se uma versão for resolvida com êxito, mas o aluno que está chamando não tiver acesso ao catálogo para ela. |
| 500 | Erro inesperado do servidor ao resolver a certificação. Repita a solicitação. Se o erro persistir, entre em contato com o suporte. |

**Exemplo de resposta de erro**

```
{
  "meta": {
    "error": "string",
    "detail": "string"
  }
}
```

>[!NOTE]
>
>Essa API resolve a versão para um aluno por chamada. Ele não retorna uma lista de todas as versões existentes para uma certificação raiz.

**Pontos importantes**

* **Certificações não recorrentes: I** se o loId passado for uma certificação que não está configurada para recorrência, a API retornará a própria certificação.
* **Versões intermediárias ignoradas: se a inscrição ativa de um aluno for movida diretamente de uma versão anterior para uma posterior sem uma inscrição ativa entre, a API ainda será resolvida corretamente para a versão atual do aluno.** A presença de versões intermediárias com as quais o aluno não interagiu ativamente não afeta a resolução.
* **Certificações excluídas versus retiradas:** uma versão de certificação que foi excluída foi totalmente excluída da resolução. Uma certificação desativada ainda pode ser considerada dependendo de seu estado; se você estiver confiando em uma versão específica que permaneça resolvível, confirme seu estado atual em vez de assumir que a desativação sozinha a remove de consideração.
* **A resolução é determinística:** se os dados de inscrição de um aluno estiverem em um estado inconsistente (por exemplo, mais de uma inscrição estiver marcada como atual), a API será resolvida para a versão criada mais recentemente em vez de retornar um resultado imprevisível ou um erro.

>[!NOTE]
>
>Um equivalente no escopo do administrador desta API não está disponível no momento e está sendo avaliado para uma versão futura.

### Usar esta API na integração

Um caso de uso comum é uma página ou portal externo que lista certificações que um aluno pode acessar. Em vez de vincular diretamente a uma ID de certificação específica, que pode ficar desatualizada após uma recorrência. Vincule usando a ID de certificação raiz e resolva a versão correta no momento em que o aluno a selecionar.

* Armazene ou referencie certificações em sua integração usando a **ID de certificação raiz**, a ID da certificação como ela foi criada pela primeira vez, antes de qualquer recorrência.
* Quando um aluno seleciona uma certificação para exibir ou agir, chame GET /primeapi/v2/learningObjects/{loId}/appliedCertification, transmitindo a ID de certificação raiz como loId.
* Use a versão de certificação retornada na resposta para direcionar o aluno para o destino correto, seja uma ação de inscrição ou uma exibição de seu progresso atual.
* Isso garante que os alunos sempre tenham acesso à versão da certificação que corresponde à sua inscrição real e ao progresso, mesmo que a certificação ocorra novamente com o tempo e gere novas versões.

## Relatório: ID de treinamento raiz na transcrição do aluno

A coluna **ID de treinamento raiz** está disponível por padrão na transcrição do aluno para todas as contas.

| **Tipo de linha** | **Valor de ID de treinamento raiz** |
|-----------------------------------------------------------------|--------------------------------------------------------------------------------|
| Certificação configurada para recorrência | A ID de certificação raiz que esta versão rastreia |
| Certificação não configurada para recorrência | O mesmo valor da ID de treinamento para essa linha |
| Um curso incorporado em uma certificação | A ID da certificação raiz da certificação pai, não a própria ID do curso |
| Um curso ou caminho de aprendizado que não faz parte de nenhuma certificação | O mesmo valor da ID do treinamento ou da ID do curso incorporado para essa linha |

>[!NOTE]
>
>Para contas muito grandes com um alto volume de certificações, os valores de ID de treinamento raiz na transcrição do aluno são resolvidos em lotes. Isso não altera a precisão dos dados, mas transcrições muito grandes podem demorar mais para serem geradas.

Essa coluna permite agrupar e relatar o histórico completo de um aluno em todas as versões de uma certificação recorrente, em vez de tratar cada recorrência como um registro independente e não relacionado. Cada recorrência ainda aparece como sua própria linha na transcrição do aluno. A coluna ID do treinamento raiz simplesmente identifica quais linhas pertencem à mesma certificação subjacente.

>[!NOTE]
>
>Use a coluna ID do treinamento raiz quando precisar rastrear o histórico completo de participação de um aluno em uma certificação recorrente.

## Relatório de Usuário Incremental (API de trabalho) {#incremental-user-report}

### Visão geral

O Relatório de usuário incremental do Adobe Learning Manager é um novo recurso de API de trabalho que permite que os administradores e desenvolvedores de integração exportem apenas os usuários cujos dados foram alterados em uma janela de data e hora especificada. Em vez de obter a lista de usuários completa sempre, você pode solicitar uma fatia direcionada que abranja apenas usuários novos ou modificados.

Este documento abrange:

- Por que existem relatórios incrementais e quando usá-los
- Como o recurso funciona - incluindo o modelo de controle de alterações
- A nova API de trabalho para relatórios incrementais de usuários (carga, parâmetros, paginação)
- Como lidar com contas grandes (mais de 5 milhões de usuários)
- Campos rastreados vs. não rastreados
- Limitações e não-metas

### Por que usar relatórios incrementais?

Esta seção explica a motivação para o recurso e deve ajudar você a decidir se as exportações incrementais ou completas atendem melhor à sua integração.

### O problema com exportações completas de usuários

A exportação de usuário completa atual (tipo de trabalho generateUsers) retorna cada usuário em uma conta com cada execução. Para contas de grandes empresas, isso cria dois problemas significativos:

| Cliente | Volume do usuário |
|----------|-------------|
| Cliente A | 2,1 milhões de usuários |
| Cliente B | 7 milhões de usuários |
| Cliente C | Mais de 1 milhão de usuários |
| Cliente D | 7,7 milhões de usuários (migração) |

* Nessas escalas, o pipeline de exportação é executado em aproximadamente 90% de utilização da CPU ao buscar, processar e armazenar dados.
* Os painéis de controle downstream (PowerBI, Salesforce, integrações personalizadas) assimilam novamente os registros de usuário inalterados em cada execução, desperdiçando largura de banda e tempo de processamento.
* Não há como perguntar “quais usuários mudaram desde a última exportação?” usando a API atual.

### Quando usar o Relatório Incremental

Use a exportação incremental quando precisar manter um sistema externo sincronizado com os dados do usuário do Adobe Learning Manager. Casos de uso típicos:

* Manter um painel corporativo (PowerBI, Tableau, SFDC) atualizado com as alterações do perfil do usuário.
* Alimentando sistemas de gerenciamento de identidade downstream com alterações de função, estado ou metadados.
* Execução de pipelines delta-sync noturnos ou por hora em vez de recarregamentos completos.
* Redução da carga de API e dos custos de transferência de dados para contas com milhões de usuários.

Use a exportação completa (generateUsers) quando precisar de uma linha de base autoritativa, por exemplo, na primeira configuração ou após um longo intervalo entre as sincronizações.

| Modo de exportação | Usar quando... |
|-------------|-----------|
| Exportação completa (generateUsers) | Inicialização inicial; contas com menos de 50 mil usuários; recuperação após uma janela de sincronização perdida. |
| Exportação incremental (generateUserIncrementalReport) | Sincronização delta normal; contas grandes; pipelines que precisam apenas de registros alterados |

### Relatório de usuário completo atual

(generateUsers) Esta seção documenta o relatório de usuário da API de trabalho existente para referência. Se já estiver familiarizado com ele, pule para a próxima seção.

### Como funciona

O relatório CSV do usuário atual é enviado como um trabalho por meio da API de trabalhos. Um pipeline do Snaplogic seleciona a tarefa, executa uma consulta MySQL no banco de dados CAPTIVATE (tabelas user, usergroup, usergroup_user) e gera um arquivo CSV.

### Filtros disponíveis

A carga suporta três filtros opcionais:

* `expandMetadata` - Passar true para exportar metadados como uma coluna separada.
* `fetchActiveUsers` - Passagem true para exportar somente usuários ativos.
* `peerAccountId` - Para gerar o relatório de usuário para uma conta entre parceiros.

### Colunas CSV

O CSV exportado contém as seguintes colunas:

```
internalUserID, userEmail, customerDefinedUniqueUserId, name, managerEmail,

userType, state, excludedFromGamification, pointsEarned, profile, roles,

dateCreated, lastLoginDate, dateDeleted, uiLocale, contentLocale,

timeZoneCode, userSource, group, AF_location, AF_login, AF_externalaf,

lastSocialActivityDate
```

### Carga da Solicitação

Tipo de trabalho: generateUsers. Somente função de administrador.

```
{

  "data": {

    "type": "job",

    "attributes": {

      "description": "<description of your choice>",

      "jobType": "generateUsers",

      "payload": {

        "expandMetadata": "<true to export metadata as separate column>",

        "fetchActiveUsers": "<true to export ACTIVE users only>",

        "peerAccountId": "<peerAccountId for peer account report>"

      }

    }

  }

}
```

### Limitações

* Sem filtragem com base em data - cada execução exporta todos os usuários.
* Inviável para contas grandes - esgotamento de recursos do pipeline acima de ~1 milhão de usuários.
* Sem capacidade incremental ou delta.

### Relatório de Usuário Incremental (generateUserIncrementalReport)

Esta seção documenta o recurso recém-introduzido: Relatório de Usuário Incremental.

### O que é uma exportação incremental?

Uma exportação incremental retorna somente usuários cujos dados controlados tenham sido alterados dentro de uma janela de data e hora de início e término especificadas. O back-end armazena um carimbo de data/hora da última modificação para os campos controlados de cada usuário. Quando você solicita um relatório para uma determinada janela, somente os usuários cuja alteração mais recente esteja nessa janela são incluídos.

### Como funciona o modelo de controle de alterações

O Adobe Learning Manager mantém um carimbo de data e hora da última modificação que é atualizado sempre que qualquer campo controlado de um usuário é alterado.

Quando você solicita um relatório incremental com start_date_time e end_date_time, o sistema retorna os usuários cujo carimbo de data/hora da última modificação esteja entre [start_date_time, end_date_time]. Se um usuário foi modificado dentro e depois da janela (ou seja, ele foi alterado novamente após end_date_time), esse usuário não é incluído no relatório - porque seu carimbo de data/hora modificado por último agora está fora da janela.

>[!NOTE]
>
>Isso significa que uma exportação incremental captura os usuários cuja alteração mais recente esteja na janela especificada, e não todos os usuários que foram tocados em qualquer ponto durante a janela.

### Campos monitorados para alterações

Um usuário será incluído em um relatório incremental se qualquer um dos seguintes campos for alterado:

| Campo | Notas |
|---|---|
| userEmail | Endereço de email do usuário |
| nome | Nome do usuário |
| managerId | A tabela Usuário armazena managerId. Se managerId for alterado, o campo será sinalizado como alterado. Se apenas o e-mail do gerente for alterado (mesma ID do gerente), esse campo NÃO será considerado alterado. |
| type | Classificação de usuário interno ou externo |
| estado | Ativo ou excluído |
| perfil | Atribuição de perfil de usuário |
| funções | Adições ou exclusões de funções |
| uiLocale | Localidade da interface do usuário |
| contentLocale | Localidade do conteúdo |
| timeZoneCode | Fuso horário do usuário |
| Campos ativos (AF_*) | Todos os campos ativos configurados, por exemplo AF_location, AF_login |
| metadados | Todos os campos de metadados configurados |

### Campos não rastreados para alterações

Os campos a seguir aparecem na saída CSV, mas não acionam a inclusão em uma exportação incremental quando são alterados:

* deletedFromGamification
* pointsEarned
* lastLoginDate
* dateDeleted
* dateCreated
* userSource
* lastSocialActivityDate

### Formato de saída

O relatório CSV incremental tem as mesmas colunas e formato do relatório CSV completo do usuário. Todas as colunas são exibidas na mesma ordem, incluindo todas as colunas de campo e metadados ativas - independentemente dos campos alterados para os usuários exportados.

>[!NOTE]
>
>Se um novo campo ativo for adicionado ou um existente for removido, todos os usuários afetados por essa alteração aparecerão na próxima exportação incremental. As novas colunas dos novos campos ativos são anexadas ao final do relatório para que as integrações existentes chaveadas na posição da coluna não sejam quebradas.

### Novo API de trabalho para relatório de usuário incremental

O relatório de usuário incremental usa a API de trabalho para gerar um arquivo CSV que contém usuários cujos dados rastreados foram alterados na janela de data e hora especificada. Para conjuntos de resultados grandes, use o mesmo modelo de paginação descrito posteriormente neste documento: envie a mesma janela de data em cada solicitação e transmita a última userId recebida na resposta anterior como fromUserId para recuperar a próxima parte.

### Tipo de trabalho

Tipo de trabalho: generateUserIncrementalReport

### Carga de solicitação

```
{

    "data": {

        "type": "job",

        "attributes": {

            "description": "description of your choice",

            "jobType": "generateUserIncrementalReport",

            "payload":{

                 "fullExport": <Pass true to export all users. If fullExport is true, fromDate and toDate are ignored>,

                 "expandMetadata": <Pass true to export metadata as separate columns>,

                 "fromDate": <Start of the change window in ISO format, for example 2020-01-01T18:30:00.000Z>,

                 "toDate": <End of the change window in ISO format, for example 2020-01-31T18:30:00.000Z>,

                 "fromUserId": <For paginated requests, pass the last userId received in the previous response>

            }

        }

   }

}
```

### Parâmetros de carga

| Parâmetro | Tipo | Descrição |
|---|---|---|
| fromDate | String (ISO 8601) | Necessário para exportação incremental. Início da janela de alteração. Use o formato ISO 8601. |
| toDate | String (ISO 8601) | Necessário para exportação incremental. Fim da janela de alteração. Use o formato ISO 8601. |
| fromUserId | String | Opcional. Para solicitações paginadas, passe a última userId recebida na resposta anterior como fromUserId. Omita esse parâmetro para a primeira solicitação. |
| expandMetadata | Booleano | Opcional. Se verdadeiro, exporta metadados como colunas separadas. |

Para exportação incremental, passe `fromDate` e `toDate` para definir a janela de alteração. Se o conjunto de resultados for maior do que uma parte, continue a paginação enviando os mesmos `fromDate` e `toDate` e passando os últimos `userId` da resposta anterior como `fromUserId`. Se fullExport for true, a janela de data será ignorada e a API gerará uma exportação de usuário completa.

### Gerenciando contas grandes (mais de 500 mil usuários)

Os relatórios de usuário são gerados usando um pipeline de plataforma de dados, e a saída é retornada em blocos para suportar contas grandes. Se uma exportação incremental abranger mais de 500.000 usuários, o relatório será paginado.

### Modelo de paginação

Para recuperar todas as páginas de uma grande exportação incremental, passe o mesmo startDateTime e endDateTime em cada solicitação e, além disso, passe o userId do último usuário recebido na parte anterior como fromUserId. A API retornará o próximo conjunto de até 500.000 usuários com userId maior que o passado deUserId.

### Fluxo de trabalho de paginação

Etapa 1: envie a primeira solicitação sem fromUserId.

```
// First request – no fromUserId

{

  "payload": {

    "startDateTime": "2026-05-01T00:00:00Z",

    "endDateTime": "2026-05-31T23:59:59Z"

  }

}
```

Etapa 2: Receba a primeira parte (até 500.000 usuários). Anote a última userId na resposta.

Etapa 3: Submeta a próxima solicitação, passando a mesma janela de data e a última userId da resposta anterior como fromUserId.

```
// Subsequent request – pass last userId from previous response as fromUserId

{

  "payload": {

    "startDateTime": "2026-05-01T00:00:00Z",

    "endDateTime": "2026-05-31T23:59:59Z",

    "fromUserId": "<last userId from previous response>"

  }

}
```

Etapa 4: Repita até que uma resposta retorne menos de 500.000 registros, indicando que você chegou à última página.

| Solicitação | Parâmetro fromUserId |
|---|---|
| Primeira página | Omitir de UserId |
| Segunda página | Passar a última userId da primeira página como fromUserId |
| Terceira página | Passar a última userId da segunda página como fromUserId |
| ... (continuar) | ... |
| Última página | A resposta contém menos de 500.000 registros |

>[!NOTE]
>
>Certifique-se de que o `startDateTime` e o `endDateTime` permaneçam idênticos em todas as solicitações paginadas para uma única execução de exportação. Alterar a paginação intermediária da janela de data produzirá resultados inconsistentes.

### Limitações

O relatório de usuário incremental tem escopo intencional. Os seguintes recursos estão fora do escopo:

* Não é um relatório de auditoria do usuário - ele não lista quais campos específicos foram alterados.
* Nenhuma comparação de valores antiga/nova - o relatório mostra apenas os valores do campo atual.
* Sem carimbos de data e hora por alteração - o tempo de modificações individuais de campos não é revelado.
* Nenhuma indicação do número de alterações - um usuário modificado uma vez e um usuário modificado dez vezes aparecem de maneira idêntica na exportação.
* O formato do relatório existente não foi alterado — a estrutura da coluna CSV é a mesma do relatório de usuário completo.

### Integração do conector

O relatório de usuário incremental foi projetado para ser usado em conectores do Adobe Learning Manager (PowerBI, Salesforce e outros) como uma substituição drop-in para o relatório de usuário completo em pipelines de sincronização regular. Isso permite que os conectores que hoje usam generateUsers migrem para o modelo incremental sem alterações no esquema de dados de downstream.

Os conectores podem usar o relatório incremental para sincronização delta e voltar ao relatório completo para inicialização ou recuperação.
