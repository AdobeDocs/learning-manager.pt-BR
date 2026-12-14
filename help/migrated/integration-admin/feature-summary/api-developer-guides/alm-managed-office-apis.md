---
title: APIs do Adobe Learning Manager Managed Office - Guia do desenvolvedor
description: Configure um campo de armazenamento, descubra escritórios gerenciados e mantenha atribuições de gerente para escritório.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: managed office
document_version: v3
endpoint_count: 6
http_methods:
  - GET
  - POST
  - DELETE
source-git-commit: d532865971673541bf5dc2d36bc0307bd01e1f9b
workflow-type: tm+mt
source-wordcount: '9040'
ht-degree: 1%
---

# APIs do Adobe Learning Manager Managed Office

**URLs de solicitação regionais:** os exemplos de solicitação neste guia usam a região dos EUA. Confirme a região da sua conta e use os URLs de solicitação regionais correspondentes. Os exemplos foram testados em uma conta de região dos EUA e não foram testados separadamente nas outras regiões.

**Respostas e limites que se aplicam a cada operação deste guia**

- **Formato do erro.** Uma resposta de erro de API contém o status HTTP, um `title` em inglês e uma mensagem `source.info` com os detalhes. Um campo `code` é retornado apenas para erros “o objeto não existe”. Corresponder no status e `title`.
- **Falhas inesperadas.** Uma falha inesperada no lado do servidor retorna HTTP 400 com o título `Generic Error. Check your input.`
- **Token de acesso rejeitado.** Uma solicitação com um token de acesso inválido, expirado ou de escopo insuficiente é rejeitada pelo serviço de autorização com HTTP 401 e o título `Execution Error` antes de atingir a API.
- **Muitas solicitações.** As taxas de solicitação mostradas na referência da API são rótulos informativos. A taxa aplicada é configurada pela Adobe Learning Manager e pode variar por conta, aplicativo ou usuário. Operações que não têm uma taxa própria podem compartilhar um orçamento de solicitação para cada usuário e método HTTP. Uma solicitação acima do limite foi rejeitada com HTTP 429 e o corpo `{"message":"429 Too many requests"}`, que não segue o formato de erro acima. A resposta inclui `Retry-After` (o número de segundos de espera), `x-rate-limit` (a taxa configurada) e `x-burst` (o burst configurado). Aguarde `Retry-After` e tente novamente mais lentamente e com menor concorrência.

Conecte o gerenciamento de escritórios e lojas aos seus fluxos de trabalho do Adobe Learning Manager. Use as APIs do Office Gerenciado para configurar o campo de armazenamento da conta, listar escritórios e seus usuários e adicionar ou remover atribuições de gerenciamento de escritório de um usuário.

Este guia aborda seis operações, suas permissões de administrador, formatos de solicitação, respostas, paginação e solução de problemas. Essas operações não estão disponíveis no contexto do aluno. As leituras da API do usuário de suporte são identificadas separadamente, onde ajudam a descobrir IDs ou confirmar uma alteração.

**Antes de começar:** registre seu aplicativo com as concessões OAuth necessárias. Use uma conta de teste para alterações de configuração e atribuição. Uma atribuição de escritório pode alterar a função Gerente do usuário de destino; confirme os escritórios e funções resultantes após cada alteração.

[Abra a referência de API para a região da sua conta](#authentication-and-regions).

## Tabela de conteúdos

1. [Escopo e recursos](#scope-and-resources)
2. [Referência rápida e permissões](#quick-reference-and-permissions)
3. [Configuração de administrador e integração](#administrator-and-integration-setup)
4. [Autenticação e regiões](#authentication-and-regions)
5. [Convenções de solicitação e paginação](#request-and-pagination-conventions)
6. [Campos e identificadores de recursos](#resource-fields-and-identifiers)
7. [Incluir e informações relacionadas](#include-and-related-information)
8. [Ponto de extremidade 1: GET /managedOffices](#endpoint-1)
9. [Ponto de extremidade 2: POST /managedOffices/configuration](#endpoint-2)
10. [Ponto de extremidade 3: GET /managedOffices/{id}/users](#endpoint-3)
11. [Ponto de extremidade 4: GET /users/{id}/managedOffices](#endpoint-4)
12. [Ponto de extremidade 5: POST /users/{id}/managedOffices](#endpoint-5)
13. [Ponto de extremidade 6: DELETE /users/{id}/managedOffices](#endpoint-6)
14. [Solução de problemas de erros](#troubleshoot-errors)
15. [Crie fluxos de trabalho comuns](#build-common-workflows)
16. [Perguntas frequentes](#frequently-asked-questions)
17. [Recursos adicionais](#additional-resources)

## Escopo e recursos

A marca `managed office` agrupa operações para escritórios ou lojas gerenciadas por usuários de conta. Não se trata de uma inscrição, conteúdo ou API geral de gerenciamento de usuários.

| Prazo | Significado | Distinção importante |
| --- | --- | --- |
| Escritório gerenciado | Um escritório ou loja associado ao campo de armazenamento configurado da conta | Seu tipo de recurso público é `managedOffice`. Manter a ID devolvida completa. |
| Campo Loja | O campo ativo selecionado para gerenciamento de escritório/loja | O nome do campo é uma cadeia de caracteres, não uma ID de escritório. A configuração do campo não cria cada escritório nomeado. |
| Usuário do Office | Um usuário associado a um escritório | Listar esses usuários não atribui um gerente nem move usuários entre escritórios. |
| Gerente do Office | Um usuário interno atribuído para gerenciar um escritório | A atribuição é diferente do relacionamento de gerente direto no perfil de um usuário. |
| Gerente direto | O usuário identificado por `relationships.manager.data` em uma resposta da API do Usuário | Este relacionamento não lista todos os gerentes de escritório. |
| Concessão OAuth | Uma permissão de aplicativo, como `admin:read` ou `admin:write` | Concessões não são funções de conta. Selecionar uma função na referência não concede permissões a um token. |

### Limites de operação pública

Esta família oferece suporte a detecção de escritório, detecção de usuários de escritório, configuração de campo de armazenamento e alterações individuais de atribuição de gerente para escritório. Ele não publica uma renomeação de escritório, criação ou exclusão de escritório individual, uma GET de detalhes de escritório único, uma operação de PATCH ou uma operação de atribuição em massa.

O DELETE de atribuição remove o relacionamento entre um usuário e um escritório. Isso não exclui o usuário, exclui o escritório, remove membros do escritório ou limpa a configuração do campo de armazenamento.

## Referência rápida e permissões

Todos os caminhos são relativos ao host regional seguido por `/primeapi/v2`. Os nomes de caminho e consulta diferenciam maiúsculas de minúsculas. Escolha a função efetiva do token e as concessões OAuth para a operação específica; o acesso de administrador não é um superconjunto geral do acesso do aluno na família de API do ALM.

| # | Método e caminho | Finalidade | Contexto do aluno | Contexto do administrador | Resposta de sucesso |
| --- | --- | --- | --- | --- | --- |
| 1 | `GET /managedOffices` | Listar os escritórios gerenciados da conta | Sem suporte | `admin:read` | 200; matriz `data` de escritórios gerenciados |
| 2 | `POST /managedOffices/configuration` | Configurar o campo de armazenamento da conta | Sem suporte | `admin:write` | 204; sem corpo de resposta |
| 3 | `GET /managedOffices/{id}/users` | Listar usuários associados a um escritório | Sem suporte | `admin:read` | 200; `data` matriz de usuários |
| 4 | `GET /users/{id}/managedOffices` | Listar as atribuições de gerenciamento de escritório de um usuário | Sem suporte | `admin:read` | 200; matriz `data` de escritórios gerenciados |
| 5 | `POST /users/{id}/managedOffices` | Atribuir um escritório existente a um usuário | Sem suporte | `admin:write` | 201; sem corpo de resposta |
| 6 | `DELETE /users/{id}/managedOffices` | Remover uma atribuição de gerenciamento de escritório | Sem suporte | `admin:write` | 204; sem corpo de resposta |

Um token do aluno não pode usar esses caminhos substituindo a própria ID do aluno. Manter a função Gerente não fornece a concessão de API administrativa necessária.

**Taxas:** a referência de API não lista uma taxa de administração numérica específica da operação para qualquer uma dessas seis operações. Não interprete isso como acesso ilimitado. Verifique os cabeçalhos de resposta relacionados à taxa, honre `Retry-After` quando fornecido e use repetições associadas para limitação apropriada ou falhas transitórias. Consulte [Limitação de taxa e falhas transitórias](#rate-limiting-and-transient-failures).

## Configuração de administrador e integração

### Atribuir propriedade limpa

| Proprietário | Configurar ou verificar | Impacto da API |
| --- | --- | --- |
| Administrador de integração | Registre o aplicativo OAuth em **Aplicativos** e conceda as permissões administrativas de leitura/gravação necessárias | O aplicativo só pode chamar operações autorizadas para seu token e conta. |
| Administrador | Verifique **Usuários > Campos Ativos**, o nome do campo de armazenamento e sua configuração de valor único ou de valores múltiplos | A configuração deve usar um modo de campo e valor compatível. |
| Administrador | Verifique os valores do campo de armazenamento e os usuários associados a esses valores | Os escritórios devem existir antes que você possa recuperar suas IDs e atribuir gerentes. |
| Administrador | Verifique o destino em **Usuários > Internos**, incluindo conta, estado e funções | A atribuição requer um usuário interno, não excluído, na mesma conta. |
| Administrador e proprietário da integração | Concordar qual interface do usuário, importação de CSV ou conector possui valores de armazenamento e dados do usuário | Uma importação posterior pode afetar os dados lidos pelo aplicativo. Coordene as alterações com esse proprietário. |
| Autor | Nenhuma substituição de configuração ou permissão do Managed Office | As permissões de criação de conteúdo não autorizam essas operações. |

Para ver as etapas documentadas da interface, consulte [Campos ativos](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/admin/user-management/active-fields) e [Adicionar usuários no Adobe Learning Manager](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/admin/user-management/add-users-user-groups).

### Planejar o campo de armazenamento antes de habilitar o gerenciamento

1. Peça ao administrador para confirmar o nome do campo ativo pretendido e se um usuário deve manter um ou vários valores de armazenamento.
2. Em **Usuários > Campos Ativos**, inspecione o campo existente e suas configurações de **Agrupáveis** e **Valores Múltiplos**. Use os **Valores de Exibição** para inspecionar ou manter os valores aprovados por meio do fluxo de trabalho da interface do usuário com suporte.
3. Verifique se a conta já usa um campo de armazenamento diferente. A operação de configuração ativa um campo selecionado; ela não substitui um campo configurado existente com um nome diferente.
4. Se o campo já existir, use o mesmo modo de valor único ou de vários valores. Não use esta operação como uma conversão de tipo de campo.
5. Coordene os valores e a associação do escritório com o administrador e o conector ou a importação proprietário. Depois que os valores forem estabelecidos, descubra escritórios reais com `GET /managedOffices`.

A configuração usa um campo ativo de usuário interno. Isso não torna os usuários externos qualificados para atribuição de gerente de escritório. Usar um usuário de teste interno ativo para o teste inicial, mantendo a regra de qualificação da API distinta: o destino deve ser interno e não excluído.

### Entender as alterações de função

A atribuição de um escritório concede ao usuário de destino a função Gerente, se ele ainda não a tiver, e o ALM enfileira uma notificação de novo gerente que é enviada após a confirmação da alteração. A remoção de uma atribuição remove essa função somente quando o usuário não gerencia outros escritórios e não tem grupos de relatórios ativos. Verifique as funções separadamente por meio de `GET /users/{id}` após a leitura de atribuição do escritório.

Nenhuma das ações altera `relationships.manager` em um perfil de aluno. Gerenciamento de escritório e subordinação direta são relacionamentos diferentes.

## Autenticação e regiões

Use o host regional atribuído à sua conta para solicitações de autorização e API. Peça ao administrador para confirmar a região se não tiver certeza. Os links regionais abaixo são pontos de entrada para a referência da API, não um motivo para enviar o token de uma conta para outra região.

| Região Conta | Referência da API do Swagger | Host da API |
| --- | --- | --- |
| EUA | [Abrir a referência de API dos EUA](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| UE | [Abrir a referência de API da UE](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [Abrir a referência de API APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| França | [Abrir a referência de API da França](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

As definições de função dos EUA também estão disponíveis como [Admin Swagger JSON](https://learningmanager.adobe.com/docs/primeapi/v2/swagger.json?role=ROLE_ADMIN) e [Learner Swagger JSON](https://learningmanager.adobe.com/docs/primeapi/v2/swagger.json?role=ROLE_LEARNER).

### Teste na referência da API do Swagger

1. Abra a referência para a região da sua conta. Em **Selecionar Função**, selecione **Administrador** para uma operação do Managed Office. Selecionar **Aluno** não habilita essas operações.
2. Selecione **Autorizar** e use a autorização para a conta de teste pretendida. O seletor de função altera a referência exibida, não os privilégios de um token existente.
3. Expanda o **escritório gerenciado** e escolha a operação. Substitua exemplos de IDs de caminho, IDs de escritório e nomes de campo por valores da sua conta de teste.
4. Para configuração, preencha os parâmetros de consulta e envie **nenhum corpo**. Para POST ou DELETE de atribuição, insira o corpo JSON simples separado mostrado na seção de ponto final.
5. Selecione **Experimente!**. O Inspect **solicitou a URL** para confirmar os valores de host regional, caminho e consulta codificada. O valor **Curl** gerado é uma representação da solicitação; inspecione-o para verificar se há parâmetros inesperados sem compartilhar material de autenticação.
6. Inspect o status e o corpo da resposta. Uma resposta de gravação 201 ou 204 bem-sucedida nesta família não tem corpo de recurso. Siga as etapas de leitura de retorno do ponto de extremidade para confirmar o resultado desejado.

**Importante:** experimente! envia uma solicitação real. Use uma conta de teste para configuração, atribuição e remoção. Redija tokens, dados pessoais e campos de resposta confidenciais antes de compartilhar solicitações ou respostas.

### Cabeçalhos da solicitação

Para leituras:

```http
Accept: application/vnd.api+json;charset=UTF-8
Authorization: Bearer <access-token>
```

Para POST e DELETE de atribuição, envie também:

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

Mantenha tokens em um back-end confiável e conceda apenas as permissões necessárias para o fluxo de trabalho. Os resultados dos membros do escritório podem conter dados pessoais, incluindo endereços de email, campos de perfil e relacionamentos com gerentes. Limite a retenção, o compartilhamento de respostas e o registro de usuários aprovados.

## Convenções de solicitação e paginação

### Corpos de solicitação e formas de resposta

| Operação | Corpo da solicitação | Forma de resposta |
| --- | --- | --- |
| As três operações do GET | Sem corpo | JSON com uma matriz `data` |
| `POST /managedOffices/configuration` | Sem corpo; somente parâmetros de consulta | 204 sem corpo |
| `POST /users/{id}/managedOffices` | JSON plano com `id` e `type` no nível superior | 201 sem corpo |
| `DELETE /users/{id}/managedOffices` | A mesma forma plana de JSON | 204 sem corpo |

Não aplique um wrapper `data` aos dois corpos de atribuição. Não cole um objeto inteiro de resposta de escritório gerenciado, incluindo `attributes`, na solicitação de atribuição. O corpo seleciona um escritório existente; não é uma atualização de escritório.

**Notas de referência da API:** a referência lista 200 para as três operações de gravação e descreve as respostas do recurso para atribuição e remoção. Use os códigos de status e a manipulação de corpo vazio mostrados neste guia. A referência também marca `isMultiValued` conforme necessário; um valor omitido é aplicado como `true`. Forneça-o explicitamente para deixar o propósito de configuração claro.

### Tamanho da página e lotes de ID

| Configuração | Usar nesta família |
| --- | --- |
| `page[offset]` | O padrão é 0. Usar deslocamentos inteiros não negativos. |
| `page[limit]` | O padrão é 10. Use um valor positivo de 1 a 100 para uma solicitação de lista limpa sem `include`. |
| Tamanho de página zero | Aceito, mas evite porque não avança uma digitalização. |
| `ids` | Publicado apenas nas duas listas de escritórios. Passe no máximo 10 IDs de escritório completos, separados por vírgula. IDs repetidas são contabilizadas no limite. |
| `include` | Não publicado nestas operações. Um valor não declarado e não vazio reduz o limite de validação do tamanho da página para 10; ele não estabelece expansão com suporte. |
| `page[cursor]` | Parâmetro de paginação não publicado para esta família. |

As descrições de página da referência dizem máximo 10. Páginas limpas maiores por meio de 100 são aceitas. Comece com 10, a menos que o fluxo de trabalho precise de uma página maior. Uma página maior não aumenta o limite de lotes de 10 IDs.

Use `ids` para uma pesquisa pequena, não para uma exportação paginada. Deixe `page[offset]` e `page[limit]` indefinidos ao usar `ids`. Não dependa de um comportamento de paginação idêntico ao combinar esses parâmetros.

### Continuação e pedidos

Use as etapas de paginação específicas do ponto final abaixo. As listas do Office podem retornar um `links.next` baseado em deslocamento em uma página não filtrada completa. As pesquisas de ID explícita não fornecem links de continuação normais.

Para a operação office-member, avance `page[offset]` explicitamente: sua primeira resposta pode omitir `links.next` mesmo quando a página está cheia. Um próximo link ausente nessa resposta não é um sinal de conclusão.

Não considere IDs classificadas como números. Mantenha o `sort=id` para digitalizações repetidas de listas de escritórios e não use páginas decrescentes por usuário do Office como uma digitalização global decrescente confiável. As leituras de membros do Office não publicam um parâmetro de classificação. Remover duplicatas pelo par `(type, id)` e conta para alterações de associação durante uma verificação.

Um valor de continuação retornado de uma API de suporte não é um ponto de verificação de sincronização durável. Inicie uma nova verificação para uma sincronização posterior, mantenha as configurações de conta e solicitação consistentes durante cada verificação e proteja-se contra links repetidos ou deslocamentos sem avanço. Essas operações de lista não são um feed de exclusão ou um instantâneo estável.

### Confirmar alterações antes de tentar novamente

POST e DELETE de atribuição são processados de forma assíncrona. Somente as verificações de validação são executadas antes do envio da resposta. Uma falha no processamento posterior não é retornada ao chamador, portanto um 201 ou 204 não prova que a alteração foi aplicada. Leia `GET /users/{id}/managedOffices` após a solicitação e leia `GET /users/{id}` se a função Gerente for importante para o seu fluxo de trabalho.

Em uma execução em massa, confirme cada gravação com `GET /users/{id}/managedOffices` e leia `GET /users/{id}` somente quando precisar verificar a função Gerente. Menos chamadas reduzem a chance de uma resposta HTTP 429.

Após um tempo limite ou uma resposta inesperada, verifique o relacionamento atual antes de repetir uma gravação. Repetir POST depois que a atribuição existir pode retornar `User already manages the office`. A repetição do DELETE após a remoção pode retornar `User does not manage the office`. Nenhum dos dois é um motivo para tentar novamente indefinidamente.

## Campos e identificadores de recursos

Os exemplos usam IDs fictícias, nomes e endereços de email. Substitua-os pelos valores retornados para sua conta. Exemplos de respostas abreviadas mostram a estrutura, não todos os campos ou um resultado ao vivo garantido.

### Escritório gerenciado

| Chave JSON | Tipo | Significado |
| --- | --- | --- |
| `data[index].id` | String | ID completa do escritório, como `managedOffice:41001` |
| `data[index].type` | String | `managedOffice` |
| `data[index].attributes.name` | String | O nome do escritório/loja |

Um recurso de escritório gerenciado não tem relações publicadas. Seu nome não é uma entrada para as operações de atribuição.

### Campos de usuário retornados pela operação do membro

A operação do membro retorna `user` recursos. Campos somente de leitura realmente presentes e identificadores de campos omitidos ou nulos. Um campo de usuário legível não é gravável automaticamente por meio de uma operação do Managed Office.

| Chave JSON em `data[index]` | Tipo | Significado |
| --- | --- | --- |
| `id` | String | ID de usuário do ALM |
| `type` | String | `user` |
| `attributes.name` | String | Nome para exibição |
| `attributes.email` | String | Endereço de email; dados pessoais |
| `attributes.userUniqueId` | String | Identificador de usuário definido pelo cliente; não a ID de usuário do caminho |
| `attributes.binUserId` | String | Identificador de usuário de forma binária; não substitui a ID do caminho |
| `attributes.userType` | String | Classificação de usuário interno ou externo |
| `attributes.state` | String | Estado do usuário atual; não inferi-lo da associação ao Office |
| `attributes.profile` | String | Perfil de trabalho ou designação; não é uma ID de perfil externo |
| `attributes.roles` | Matriz de cadeias de caracteres | Funções de conta do usuário |
| `attributes.fields` | Objeto | Nomes e valores de campos ativos; os valores podem ser strings ou matrizes |
| `attributes.metadata` | Objeto | Metadados adicionais do usuário |
| `attributes.bio` | String | Biografia do usuário |
| `attributes.avatarUrl` | String | Localização do avatar |
| `attributes.uiLocale` | String | Localidade da interface preferida |
| `attributes.contentLocale` | String | Localidade do conteúdo preferencial |
| `attributes.timeZoneCode` | String | Código de fuso horário registrado |
| `attributes.lastLoginDate` | String | Data do último logon quando retornada |
| `attributes.enrollOnClick` | Booleano | Preferência de inicialização/inscrição do usuário |
| `attributes.preferredResolution` | String | Preferência de resolução do usuário |
| `attributes.gamificationEnabled` | Booleano | Configuração de gamificação do usuário |
| `attributes.pointsEarned` | Inteiro | Pontos obtidos ao retornar |
| `attributes.pointsRedeemed` | Inteiro | Pontos resgatados quando retornados |
| `relationships.account.data` | Identificador de recursos | Vinculação de conta com `type=account` e uma ID |
| `relationships.manager.data` | Identificador de recursos | Vínculo de gerenciador direto com `type=user` e uma ID |

`attributes.fields` são dados de campo comuns, não uma relação a ser expandida. Os vínculos de conta e gerente direto não listam atribuições de gerenciamento de escritório.

### Onde obter cada ID

| ID ou valor | Descobrir de | Onde usá-lo |
| --- | --- | --- |
| ID do escritório gerenciado | `GET /managedOffices` ou `GET /users/{id}/managedOffices`, em `data[index].id` | Caminho de usuário do Office, filtro da lista de escritórios `ids`, corpo de atribuição/remoção |
| ID de usuário do gerente de destino | `GET /users`, em `data[index].id`; confirmar com `GET /users/{id}` | GET, POST e caminhos de DELETE gerenciados pelo usuário |
| ID de usuário do membro do Office | `GET /managedOffices/{id}/users`, às `data[index].id` | Um suporte autorizado `GET /users/{id}` |
| ID de usuário do gerente direto | `relationships.manager.data.id` em uma resposta de usuário autorizado | Leitura de detalhes de usuário de suporte, sujeita a permissões |
| ID de usuário do chamador atual | `GET /user`, às `data.id` | Identificação do chamador; não é automaticamente o destino de atribuição pretendido |
| ID da Conta | `GET /account`, em `data.id`, ou usuário `relationships.account.data.id` | Confirmação da conta; essas seis operações não aceitam um parâmetro de ID da conta |
| Nome do campo de armazenamento | Configuração de **Usuários > Campos Ativos** do administrador | `storeAttributeName` parâmetro de consulta, não um parâmetro de ID |

O suporte a `GET /users`, `GET /users/{id}`, `GET /user` e `GET /account` usa `admin:read` nos fluxos de trabalho administrativos aqui. As leituras do aluno documentadas separadamente usam `learner:read` e mantêm suas próprias regras de visibilidade.

Curso, Caminho de Aprendizado, certificação, módulo, inscrição e IDs de perfil externo não são entradas para esta família do Managed Office. Não os substitua por uma ID de escritório ou usuário.

## Incluir e informações relacionadas

### Apoio por operação e função

Nenhuma operação do Managed Office publica `include`. Não adicione uma inclusão com base apenas em um modelo que aparece na referência. A ausência de um parâmetro publicado não significa que cada valor não declarado produza a mesma rejeição.

| Operação | Suporte a inclusão do aluno | Suporte a inclusão de administrador | Próxima etapa compatível |
| --- | --- | --- | --- |
| `GET /managedOffices` | Operação indisponível | Não publicado | Leia os atributos do office retornados; use o ponto de extremidade office-user para membros. |
| `POST /managedOffices/configuration` | Operação indisponível | Não publicado; resposta vazia | Verifique o campo na interface do administrador e leia a lista do Office. |
| `GET /managedOffices/{id}/users` | Operação indisponível | Não publicado | Leia os detalhes de um usuário selecionado na API de usuário de suporte. |
| `GET /users/{id}/managedOffices` | Operação indisponível | Não publicado | Leia os atributos do Office ou busque os usuários de um escritório separadamente. |
| `POST /users/{id}/managedOffices` | Operação indisponível | Não publicado; resposta vazia | Leia novamente os escritórios gerenciados e as funções de usuário do usuário. |
| `DELETE /users/{id}/managedOffices` | Operação indisponível | Não publicado; resposta vazia | Leia novamente os escritórios gerenciados e as funções de usuário do usuário. |

Não há suporte para configuração de inclusão-profundidade ou relacionamento de escritório polimórfico para documentar essas seis operações. Não invente `include=users`, `include=managedOffices` ou uma relação genérica `model`.

### Comece com uma ligação familiar limpa

```http
GET https://learningmanager.adobe.com/primeapi/v2/managedOffices?page[offset]=0&page[limit]=10
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/managedOffices?page[offset]=0&page[limit]=10"
  },
  "data": [
    {
      "id": "managedOffice:41001",
      "type": "managedOffice",
      "attributes": {
        "name": "Office East"
      }
    }
  ]
}
```

Leia `data[index].id`, `data[index].type` e `data[index].attributes.name`. Esse recurso não tem relacionamento de gerente, usuário ou objeto de aprendizado. Para obter usuários, envie uma `GET /managedOffices/managedOffice:41001/users` separada usando a ID do Office real que você descobriu.

### Aprimorar um usuário por meio de um endpoint de suporte

`GET /users/{id}` é uma operação de API de Usuário de suporte, não uma das seis operações do Managed Office. Ele publica `include` para leituras do aluno e do administrador. O passo a passo a seguir usa o acesso autorizado do `admin:read`. O acesso do aluno permanece sujeito às regras de visibilidade da API do usuário e não autoriza uma chamada do Managed Office.

Descobrir primeiro uma ID de usuário por meio de `GET /users` ou da resposta de membro do escritório. Leia os detalhes desse usuário sem incluir:

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213
```

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {
      "name": "Jordan Lee"
    },
    "relationships": {
      "manager": {
        "data": {
          "type": "user",
          "id": "48001"
        }
      },
      "account": {
        "data": {
          "type": "account",
          "id": "1010"
        }
      }
    }
  }
}
```

A ligação identifica recursos relacionados; não é o seu conteúdo completo. Começar com um relacionamento publicado:

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213?include=manager
```

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {
      "name": "Jordan Lee"
    },
    "relationships": {
      "manager": {
        "data": {
          "type": "user",
          "id": "48001"
        }
      }
    }
  },
  "included": [
    {
      "id": "48001",
      "type": "user",
      "attributes": {
        "name": "Casey Chen"
      }
    }
  ]
}
```

Corresponder `data.relationships.manager.data` à entrada em `included` com `type=user` e `id=48001`. Leia o `attributes.name` do objeto correspondente; não use a primeira entrada incluída por posição.

Para solicitar um relacionamento irmão, adicione `account`. Para continuar no relacionamento de gerente, adicione `manager.manager`:

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213?include=manager,account
GET https://learningmanager.adobe.com/primeapi/v2/users/48213?include=manager,account,manager.manager
```

Uma resposta abreviada à solicitação aninhada pode ter esta aparência quando os relacionamentos estão disponíveis:

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {
      "name": "Jordan Lee"
    },
    "relationships": {
      "manager": {
        "data": {
          "type": "user",
          "id": "48001"
        }
      },
      "account": {
        "data": {
          "type": "account",
          "id": "1010"
        }
      }
    }
  },
  "included": [
    {
      "id": "1010",
      "type": "account"
    },
    {
      "id": "48001",
      "type": "user",
      "attributes": {
        "name": "Casey Chen"
      },
      "relationships": {
        "manager": {
          "data": {
            "type": "user",
            "id": "47001"
          }
        }
      }
    },
    {
      "id": "47001",
      "type": "user",
      "attributes": {
        "name": "Morgan Rivera"
      }
    }
  ]
}
```

Os dois objetos de gerenciador completos permanecem na matriz `included` plana e de nível superior. A entrada da conta é reduzida aqui para sua identidade. A ID do segundo gerente vem do primeiro gerente correspondente `relationships.manager.data.id`, não de uma ID do Escritório Gerenciado.

### Ler chaves exatas e tipos de relação

| Pergunta | Chave ou regra JSON |
| --- | --- |
| Onde está um registro de lista principal? | `data[index]` |
| Onde está um registro principal de detalhes do usuário? | `data` |
| Onde estão os valores comuns? | `attributes` no recurso selecionado |
| Onde está o vínculo de relacionamento? | `relationships.<name>.data` |
| Onde estão os recursos expandidos? | Nível superior `included[index]` |
| Como resolvo um vínculo? | Corresponde a `type` e `id`, nunca a ID sozinha ou a posição da matriz. |
| O que um ponto no inclui? | Siga a próxima relação, como `manager.manager`. |
| O que uma vírgula significa? | Solicite outro caminho, como `manager,account`. |
| Essas relações são polimórficas? | Não. O usuário `manager` aponta para `user` e `account` aponta para `account`. Não introduza uma forma genérica do `model`. |

Use nomes de relacionamento, não chaves ou atributos de contêiner de resposta. `data.relationships.manager`, `included.manager` e `manager.attributes.name` não são caminhos de inclusão.

Uma relação omitida não é uma declaração universal de que não existe nenhum registro relacionado. Um vínculo presente sem um objeto incluído correspondente não foi resolvido; não fabrique seus atributos. Respeitar dados nulos, omitidos ou restritos. A expansão da API do usuário suportada não concede permissão para divulgar a cadeia de gerentes de uma pessoa ou transformar essa família em uma API do aluno.

## Ponto de Extremidade 1

**GET /managedOffices**

### Finalidade e acesso

`GET /managedOffices` lista escritórios gerenciados para o campo de armazenamento configurado da conta. Use-a para descobrir as IDs de escritório antes de ler usuários de escritório ou atribuir gerentes.

| Item | Requisito ou comportamento |
| --- | --- |
| Disponibilidade do aluno | Sem suporte |
| Disponibilidade do administrador | Compatível com `admin:read` |
| Taxa | Nenhuma taxa de administração numérica específica da operação está listada; limite observado e `Retry-After`. |
| Corpo da solicitação | Sem corpo |
| Êxito | 200 com uma matriz `data` de recursos `managedOffice` |
| Incluir | Não publicada; sem relações com escritórios gerenciados |

### Parâmetros

| Parâmetro | Localização | Obrigatório | Padrão | Valores permitidos e uso |
| --- | --- | --- | --- | --- |
| `page[offset]` | Consulta | Não | 0 | Inteiro não negativo para uma página não filtrada |
| `page[limit]` | Consulta | Não | 10 | Use de 1 a 100 sem `include`; evite zero. |
| `sort` | Consulta | Não | `id` | `id` ou `-id`; não pressupõe ordem de ID numérica. |
| `ids` | Consulta | Não | Não definido | No máximo 10 IDs de escritório separados por vírgula de uma resposta de lista de escritórios anterior |

`include` e `page[cursor]` não são parâmetros publicados. Use solicitações separadas para informações relacionadas do usuário.

### Limpar solicitação e resposta

```http
GET https://learningmanager.adobe.com/primeapi/v2/managedOffices?page[offset]=0&page[limit]=10&sort=id
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/managedOffices?page[offset]=0&page[limit]=10&sort=id"
  },
  "data": [
    {
      "id": "managedOffice:41001",
      "type": "managedOffice",
      "attributes": {
        "name": "Office East"
      }
    },
    {
      "id": "managedOffice:41002",
      "type": "managedOffice",
      "attributes": {
        "name": "Office West"
      }
    }
  ]
}
```

Armazenar `data[index].id` exatamente como retornado. Não derivar uma ID de `attributes.name`.

Uma pequena pesquisa usando IDs já descobertas:

```http
GET https://learningmanager.adobe.com/primeapi/v2/managedOffices?ids=managedOffice:41001,managedOffice:41002
```

Deixe os parâmetros de paginação desdefinidos para esta pesquisa. IDs bem formadas que não correspondem aos escritórios disponíveis podem ser omitidas do resultado; uma lista vazia de 200 não é uma verificação de existência no estilo 404.

### Paginação, classificação e advertências

Comece com o deslocamento 0. Para uma lista não filtrada, siga uma `links.next` baseada em deslocamento quando retornada; caso contrário, avance pelo tamanho de página solicitado quando a resposta chamar outra página. Use um protetor de terminação e verifique se há registros repetidos se a lista for alterada durante a verificação.

Manter `sort=id` durante uma verificação. A classificação é feita por ID, não por nome de escritório, recomendação ou sequência de negócios. Não dependem de ordem numérica idêntica nas leituras do escritório. As pesquisas de ID explícita não são uma sequência de continuação.

Uma lista vazia pode significar que nenhum escritório corresponde ao filtro ou que nenhuma configuração de armazenamento está disponível. Peça ao administrador para verificar **Usuários > Campos ativos**, valores de repositório aprovados e o fluxo de trabalho do campo de repositório configurado. Não inferir que todos os dados do escritório foram excluídos.

### Erros

| Falha | Status do HTTP | Solução de problemas |
| --- | --- | --- |
| Filtro office-ID malformado | 400 | [IDs de escritório inválidas](#invalid-office-ids) |
| Mais de 10 IDs fornecidas | 400 | [Muitas IDs](#too-many-ids) |
| Valores de página inválidos ou superdimensionados | 400 | [Valores de página](#page-values) |
| Valor de classificação sem suporte | 400 | [Classificação e seleção de campo](#sort-and-field-selection) |
| Contexto de autorização incorreto | 401 | [Autorização](#authorization) |

## Ponto de Extremidade 2

**POST /managedOffices/configuration**

### Finalidade e acesso

`POST /managedOffices/configuration` configura o campo ativo da conta para gerenciamento de escritório/loja. Esta é uma operação de configuração de conta, não a criação de um escritório ou a atribuição de um gerente.

| Item | Requisito ou comportamento |
| --- | --- |
| Disponibilidade do aluno | Sem suporte |
| Disponibilidade do administrador | Compatível com `admin:write` |
| Taxa | Nenhuma taxa de administração numérica específica da operação está listada; limite observado e `Retry-After`. |
| Corpo da solicitação | **Nenhum corpo**; somente parâmetros de consulta |
| Êxito | 204 sem corpo de resposta |
| Paginação e classificação | Não se aplica |
| Incluir | Não publicado; nenhuma resposta de recurso a ser expandida |

### Parâmetros

| Parâmetro | Localização | Obrigatório | Padrão | Valores permitidos e uso |
| --- | --- | --- | --- | --- |
| `storeAttributeName` | Consulta | Sim | Nenhum | Nome de campo ativo não vazio acordado com o administrador |
| `isMultiValued` | Consulta | Não; suprimento explicitamente | `true` | `true` para vários valores de repositório ou `false` para um único valor |

As marcas de referência `isMultiValued` são necessárias e listam 200 êxito. Use o valor de consulta explícito e o tratamento de corpo vazio 204 mostrado aqui.

### Permissões, pré-requisitos e valores para substituir

- Use um token de contexto administrativo com `admin:write`.
- Peça ao administrador para marcar **Usuários > Campos ativos**, o nome do campo pretendido e seu modo de valor.
- Substitua `Store` no exemplo pelo nome de campo pretendido. É um nome de campo fictício, não uma ID de escritório.
- Se o campo existir, combine com seu modo de valor único ou valores múltiplos. Se um campo de armazenamento já estiver configurado, não tente substituí-lo por um nome de campo diferente.
- Revise a capacidade da conta para campos adicionais de valores múltiplos antes de criar um. Mantenha os valores de campo obrigatórios e importe a propriedade de forma coordenada.

### Método e caminho

```http
POST https://learningmanager.adobe.com/primeapi/v2/managedOffices/configuration?storeAttributeName=Store&isMultiValued=true
```

**Corpo da solicitação: nenhum corpo.** Não envie um objeto JSON vazio nem mova esses valores para `attributes`. Codifique o valor da consulta se o nome do campo contiver espaços ou outros caracteres reservados.

Para um campo de valor único acordado:

```http
POST https://learningmanager.adobe.com/primeapi/v2/managedOffices/configuration?storeAttributeName=Store&isMultiValued=false
```

### Resposta

```http
HTTP/1.1 204 No Content
```

Não há ID do Office, recurso de campo ou objeto `data` retornados para análise. Reutilizar o mesmo campo configurado e o modo de valor compatível não cria uma segunda configuração de armazenamento.

### Confirmar o resultado

1. Peça ao administrador para inspecionar o campo em **Usuários > Campos ativos**, incluindo seu nome, configuração **Agrupável** e **Valores múltiplos**.
2. Confirme os valores de armazenamento aprovados e os usuários associados a eles por meio da interface do usuário proprietária ou do fluxo de trabalho de importação.
3. Envie `GET /managedOffices` e mantenha as IDs do escritório real que ele retorna.
4. Se a lista do Office estiver vazia, verifique se os valores da loja e a associação do Office foram estabelecidos. A configuração de campo por si só não é prova de que os escritórios nomeados existem.

### Erros e advertências

| Falha | Status do HTTP | Solução de problemas |
| --- | --- | --- |
| Parâmetro de consulta `storeAttributeName` ausente | 400 | [Parâmetros ausentes](#missing-parameters) |
| Nome de campo ou modo de valor incompatível, capacidade de campo ou outra falha de configuração | 400 | [Falha na configuração](#configuration-failure) |
| Valor de consulta ou formato de solicitação malformado | 400 | [Formato de solicitação](#request-format) |
| Contexto de autorização incorreto | 401 | [Autorização](#authorization) |

Falhas de configuração podem ser relatadas como `Error` com `Unable to create store configuration`. Não espere uma mensagem de erro pública distinta para cada configuração de campo ou conta incompatível. Um autor não pode resolver um problema de campo de armazenamento ou de permissão OAuth.

## Ponto de Extremidade 3

**GET /managedOffices/{id}/users**

### Finalidade e acesso

`GET /managedOffices/{id}/users` lista usuários associados a um escritório gerenciado. Use a ID de escritório retornada por uma operação de lista de escritórios, não um nome de escritório ou uma ID de usuário.

| Item | Requisito ou comportamento |
| --- | --- |
| Disponibilidade do aluno | Sem suporte |
| Disponibilidade do administrador | Compatível com `admin:read` |
| Taxa | Nenhuma taxa de administração numérica específica da operação está listada; limite observado e `Retry-After`. |
| Corpo da solicitação | Sem corpo |
| Êxito | 200 com uma matriz `data` de recursos `user` |
| Classificação | Nenhum parâmetro de classificação foi publicado. Não assuma uma ordem de membros estável. |
| Incluir | Não publicado; enriquece usuários individuais por meio da API de usuário de suporte. |

### Parâmetros

| Parâmetro | Localização | Obrigatório | Padrão | Valores permitidos e uso |
| --- | --- | --- | --- | --- |
| `id` | Caminho | Sim | Nenhum | ID completa de escritório gerenciado de `GET /managedOffices` ou `GET /users/{id}/managedOffices` |
| `page[offset]` | Consulta | Não | 0 | Inteiro não negativo |
| `page[limit]` | Consulta | Não | 10 | Use de 1 a 100 sem `include`; evite zero. |

Nenhum parâmetro `ids`, filtro de estado de usuário, `sort`, `include` ou `page[cursor]` foi publicado para esta operação. Não copie esses parâmetros de `GET /users` ou de uma lista do Office.

### Solicitação e resposta abreviada

```http
GET https://learningmanager.adobe.com/primeapi/v2/managedOffices/managedOffice:41001/users?page[offset]=0&page[limit]=10
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/managedOffices/managedOffice:41001/users?page[limit]=10"
  },
  "data": [
    {
      "id": "48213",
      "type": "user",
      "attributes": {
        "name": "Jordan Lee",
        "email": "jordan.lee@example.com",
        "state": "ACTIVE",
        "userType": "Internal",
        "fields": {
          "Store": [
            "Office East"
          ]
        }
      },
      "relationships": {
        "account": {
          "data": {
            "type": "account",
            "id": "1010"
          }
        },
        "manager": {
          "data": {
            "type": "user",
            "id": "48001"
          }
        }
      }
    }
  ]
}
```

A ID principal é a ID de usuário do membro. O campo `Store` é ilustrativo; use o nome real do campo de conta. O exemplo do usuário é abreviado e não promete que cada resposta contenha todos esses campos.

### Paginação e leituras relacionadas

1. Comece com `page[offset]=0` e um tamanho de página positivo fixo, como 10.
2. Leia os usuários retornados e seus estados reais. Esta operação não publica um filtro de seleção de estado.
3. Quando outra página for necessária, avance o deslocamento de acordo com o tamanho de página solicitado, como 0, 10, 20. Não aguarde uma primeira página `links.next` que pode estar ausente.
4. Compare as IDs de usuário para remover duplicatas e detectar resultados não avançados. Verifique novamente uma verificação se a associação do Office mudar durante a paginação.
5. Se uma leitura for parcial ou inconsistente, inspecione todos os metadados de resposta e confirme os usuários relevantes por meio de `GET /users/{id}`. Não trate uma varredura interrompida como uma exportação concluída.

Para obter mais informações sobre um usuário selecionado, primeiro envie o `GET /users/{id}` de suporte sem inclusão. Adicione apenas as relações publicadas do ponto de extremidade, conforme mostrado em [Incluir e informações relacionadas](#include-and-related-information).

### Erros e advertências

| Falha | Status do HTTP | Solução de problemas |
| --- | --- | --- |
| ID do escritório malformado | 400 | [IDs de escritório inválidas](#invalid-office-ids) |
| O Office está ausente ou não está disponível nos escritórios configurados da conta | 400 | [Office não disponível](#office-not-available) |
| Valores de página inválidos ou superdimensionados | 400 | [Valores de página](#page-values) |
| Contexto de autorização incorreto | 401 | [Autorização](#authorization) |

Uma atribuição de gerente de escritório e uma associação de escritório não são a mesma coisa. Essa lista não identifica cada usuário que gerencia o escritório e a recuperação de um membro não autoriza a atribuição desse membro como gerente. Use os pré-requisitos de atribuição separadamente.

## Ponto de Extremidade 4

**GET /users/{id}/managedOffices**

### Finalidade e acesso

`GET /users/{id}/managedOffices` lista atribuições de gerenciamento de escritório para um usuário explicitamente selecionado. Não é a lista de escritórios à qual o usuário pertence como membro.

| Item | Requisito ou comportamento |
| --- | --- |
| Disponibilidade do aluno | Sem suporte, incluindo solicitações para si mesmo |
| Disponibilidade do administrador | Compatível com `admin:read` |
| Taxa | Nenhuma taxa de administração numérica específica da operação está listada; limite observado e `Retry-After`. |
| Corpo da solicitação | Sem corpo |
| Êxito | 200 com uma matriz `data` de recursos `managedOffice` |
| Incluir | Não publicada; sem relações com escritórios gerenciados |

### Parâmetros

| Parâmetro | Localização | Obrigatório | Padrão | Valores permitidos e uso |
| --- | --- | --- | --- | --- |
| `id` | Caminho | Sim | Nenhum | ID numérica do usuário do ALM de `GET /users`; confirme até `GET /users/{id}` |
| `page[offset]` | Consulta | Não | 0 | Inteiro não negativo para uma página não filtrada |
| `page[limit]` | Consulta | Não | 10 | Use de 1 a 100 sem `include`; evite zero. |
| `sort` | Consulta | Não | `id` | `id` ou `-id`; use `id` para uma verificação. |
| `ids` | Consulta | Não | Não definido | No máximo 10 IDs de escritório de uma resposta de lista de escritórios, não IDs de usuário |

### Solicitação e resposta

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/managedOffices?page[offset]=0&page[limit]=10&sort=id
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/users/48213/managedOffices?page[offset]=0&page[limit]=10&sort=id"
  },
  "data": [
    {
      "id": "managedOffice:41001",
      "type": "managedOffice",
      "attributes": {
        "name": "Office East"
      }
    }
  ]
}
```

Para verificar um pequeno conjunto de escritórios conhecidos após uma alteração:

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/managedOffices?ids=managedOffice:41001
```

Para obter uma confirmação completa das atribuições restantes, leia também a lista de escritórios não filtrados. Não combine `ids` com parâmetros de página.

### Paginação, classificação e verificações de identidade

Para uma digitalização não filtrada, mantenha `sort=id` e o mesmo tamanho de página. Siga um próximo link baseado em deslocamento no qual as páginas retornadas são exibidas e proteja-se contra páginas repetidas. Não use `sort=-id` com várias páginas como uma sequência descendente global confiável; a ordem de páginas retornada não é uma garantia da ordem geral de verificação.

Esta lista não é uma verificação da existência do usuário ou do estado do usuário. Uma ID numérica sem atribuições pode retornar 200 e uma matriz vazia. Confirme o destino independentemente por meio de `GET /users/{id}` e peça que o administrador verifique **Usuários > Internos** antes de uma gravação. Não inferir que uma atribuição retornada torna um usuário excluído ou inadequado qualificado para uma nova atribuição.

A lista de escritórios de conta é a origem dos escritórios configurados no momento. Confirme um escritório antes de atribuí-lo ou removê-lo. A lista de atribuições de um usuário não é, por si só, um substituto para esse cheque.

### Erros

| Falha | Status do HTTP | Solução de problemas |
| --- | --- | --- |
| ID de usuário de caminho não numérico | 400 | [IDs de usuário inválidas](#invalid-user-ids) |
| Filtro office-ID malformado | 400 | [IDs de escritório inválidas](#invalid-office-ids) |
| Mais de 10 IDs fornecidas | 400 | [Muitas IDs](#too-many-ids) |
| Página ou valor de classificação inválido | 400 | [Valores de página](#page-values) e [Seleção de classificação e campo](#sort-and-field-selection) |
| Contexto de autorização incorreto | 401 | [Autorização](#authorization) |

## Ponto de Extremidade 5

**POST /users/{id}/managedOffices**

### Finalidade e acesso

`POST /users/{id}/managedOffices` adiciona um escritório existente às atribuições de gerenciamento de escritório do usuário especificado. Isso concede a função Gerente a um usuário interno qualificado que ainda não a tem.

| Item | Requisito ou comportamento |
| --- | --- |
| Disponibilidade do aluno | Sem suporte |
| Disponibilidade do administrador | Compatível com `admin:write` |
| Taxa | Nenhuma taxa de administração numérica específica da operação está listada; limite observado e `Retry-After`. |
| Corpo da solicitação | Obrigatório; JSON simples, não empacotado em `data` |
| Resposta de sucesso | 201 sem corpo; confirme a atribuição resultante separadamente. |
| Paginação, classificação e inclusão | Não aplicável; nenhum controle de consulta publicado para esses recursos |

### Parâmetros e campos de corpo

| Nome | Localização | Obrigatório | Valor e origem |
| --- | --- | --- | --- |
| `id` no caminho | Caminho | Sim | ID ALM numérica do usuário de destino de `GET /users` |
| `id` no corpo | JSON, nível superior | Sim | ID do escritório existente de `GET /managedOffices` |
| `type` | JSON, nível superior | Recomendado conforme mostrado | Use `managedOffice`, conforme mostrado na referência da API. |

As duas IDs identificam recursos diferentes. O caminho seleciona um usuário; o corpo seleciona um escritório. Não são necessários pontuações, datas, campos de perfil do usuário ou atributos de escritório. Fornecer um nome não renomeia nem cria o escritório.

### Permissões e pré-requisitos

1. Use um token de contexto administrativo com `admin:write`. Use `admin:read` para as leituras de confirmação de suporte.
2. Descubra e confirme o usuário de destino por meio de `GET /users` e `GET /users/{id}`. Peça ao administrador para verificar se o usuário pertence à mesma conta, é interno e não foi excluído.
3. Descobrir o escritório através do `GET /managedOffices`. O escritório deve estar ativo e disponível no campo de armazenamento configurado da conta.
4. Leia `GET /users/{id}/managedOffices` e confirme que o usuário já não gerencia o Office.
5. Concorde com o efeito de função de gerente com o administrador. O status Gerente existente não é um pré-requisito; esta atribuição pode concedê-lo.

### Método e caminho

Substitua `48213` pela ID de usuário real descoberta acima.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/managedOffices
Content-Type: application/vnd.api+json;charset=UTF-8
```

### Corpo JSON pronto para colar

Substitua `managedOffice:41001` por uma ID do escritório existente retornada para a mesma conta. Essas IDs fictícias não prometem uma solicitação bem-sucedida.

```json
{
  "id": "managedOffice:41001",
  "type": "managedOffice"
}
```

### Resposta e confirmação

```http
HTTP/1.1 201 Created
```

Não há objeto de escritório gerenciado ou ID de operação retornados. Não analise um corpo JSON desta resposta ou trate-o sozinho como uma confirmação de que a relação persistiu.

1. Leia `GET /users/48213/managedOffices?ids=managedOffice:41001` usando as IDs reais e o acesso a `admin:read`.
2. Confirme se o escritório pretendido aparece em `data`. Se não tiver aparecido, use leituras de acompanhamento limitadas; não repita POST imediatamente.
3. Leia `GET /users/48213` e inspecione `data.attributes.roles` se a função Gerente fizer parte do resultado pretendido. O administrador também pode inspecionar as funções do usuário em **Usuários > Internos**.
4. Se a atribuição ainda não for exibida, confirme a conta, a disponibilidade do escritório, a qualificação do alvo e se outra integração alterou os dados. Transferir uma incompatibilidade persistente com detalhes de solicitação e resposta redigidos.

### Erros

| Falha | Status do HTTP | Solução de problemas |
| --- | --- | --- |
| Corpo ausente, ilegível ou empacotado | 400 | [Corpo da atribuição](#assignment-body) |
| Formato de ID de escritório inválido | 400 | [IDs de escritório inválidas](#invalid-office-ids) |
| Escritório não disponível para a conta | 400 | [Office não disponível](#office-not-available) |
| Usuário de destino inválido ou qualificação de usuário ausente | 400 | [Qualificação do usuário](#user-eligibility) |
| O usuário já gerencia o escritório | 400 | [A atribuição já existe](#assignment-already-exists) |
| Contexto de autorização incorreto | 401 | [Autorização](#authorization) |

Uma solicitação pode retornar antes que o processamento seja concluído posteriormente. A leitura de confirmação faz parte do fluxo de trabalho, incluindo tempos limite posteriores. Esta não é uma operação em massa ou uma atualização de perfil do Direct Manager.

## Ponto de Extremidade 6

**DELETE /users/{id}/managedOffices**

### Finalidade e acesso

`DELETE /users/{id}/managedOffices` remove uma atribuição de gerenciamento de escritório do usuário especificado. O cargo em si e seus membros são mantidos.

| Item | Requisito ou comportamento |
| --- | --- |
| Disponibilidade do aluno | Sem suporte |
| Disponibilidade do administrador | Compatível com `admin:write` |
| Taxa | Nenhuma taxa de administração numérica específica da operação está listada; limite observado e `Retry-After`. |
| Corpo da solicitação | Obrigatório; JSON simples, não empacotado em `data` |
| Resposta de sucesso | 204 sem corpo; confirme a atribuição resultante separadamente. |
| Paginação, classificação e inclusão | Não aplicável; nenhum controle de consulta publicado para esses recursos |

### Parâmetros e campos de corpo

| Nome | Localização | Obrigatório | Valor e origem |
| --- | --- | --- | --- |
| `id` no caminho | Caminho | Sim | ID ALM numérica do usuário de destino de `GET /users` |
| `id` no corpo | JSON, nível superior | Sim | ID do Office de `GET /managedOffices` e lista de atribuições do usuário |
| `type` | JSON, nível superior | Recomendado conforme mostrado | Use `managedOffice`, conforme mostrado na referência da API. |

O DELETE requer este corpo. Não substitua-o por um parâmetro de consulta de escritório não documentado ou assuma que todas as atribuições são removidas quando nenhuma ID de escritório for fornecida.

### Permissões e pré-requisitos

1. Use um token de contexto administrativo com acesso `admin:write` e `admin:read` para leituras de confirmação.
2. Confirme o usuário por meio do `GET /users/{id}` de suporte. O usuário deve ser interno, não excluído e estar na mesma conta.
3. Confirme o escritório por meio de `GET /managedOffices` e verifique a atribuição existente por meio de `GET /users/{id}/managedOffices`.
4. Peça ao administrador para avaliar o impacto da função. A remoção do escritório gerenciado final poderá remover a função Gerente se nenhum grupo de relatórios ativo permanecer.
5. Confirme se a remoção está planejada. É diferente de excluir um escritório ou mover seus usuários.

### Método e caminho

Substitua a ID de usuário do caminho fictício pela ID de usuário descoberta acima.

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/users/48213/managedOffices
Content-Type: application/vnd.api+json;charset=UTF-8
```

### Corpo JSON pronto para colar

Substitua a ID do escritório pela pasta real a ser removida da lista de atribuições deste usuário. O exemplo não promete sucesso com os valores fictícios.

```json
{
  "id": "managedOffice:41001",
  "type": "managedOffice"
}
```

### Resposta e confirmação

```http
HTTP/1.1 204 No Content
```

Não há corpo de recurso JSON. Uma resposta de corpo vazio é normal, mas a mudança de relação pretendida ainda precisa de confirmação.

1. Leia `GET /users/48213/managedOffices?ids=managedOffice:41001` com as IDs reais e confirme se o escritório não aparece mais.
2. Leia a lista de atribuições não filtradas para confirmar os escritórios restantes. Se o escritório de destino ainda for exibido, use leituras de acompanhamento limitadas antes de decidir se a remoção falhou.
3. Leia `GET /users/48213` e inspecione `data.attributes.roles`. Peça ao administrador para verificar os escritórios gerenciados restantes e os relacionamentos de emissão de relatórios ativos se a função Gerente permanecer.
4. Após um tempo limite, verifique a atribuição antes de repetir o DELETE. Se já estiver ausente, reconcilie o fluxo de trabalho, em vez de enviar a remoção repetidamente.

### Erros e advertências

| Falha | Status do HTTP | Solução de problemas |
| --- | --- | --- |
| Corpo ausente ou ilegível, ou ID de corpo ausente | 400 | [Corpo da atribuição](#assignment-body) |
| ID de escritório inválida ou escritório indisponível | 400 | [IDs de escritório inválidas](#invalid-office-ids) e [Office não disponível](#office-not-available) |
| Usuário de destino inválido ou não qualificado | 400 | [Qualificação do usuário](#user-eligibility) |
| O usuário não gerencia o escritório | 400 | [A atribuição não existe](#assignment-does-not-exist) |
| Contexto de autorização incorreto | 401 | [Autorização](#authorization) |

Remover um escritório não remove necessariamente a função Gerente. Isso não modifica o vínculo de gerente direto no perfil de outro usuário e não exclui a associação do Office ou o campo de loja.

## Solução de problemas de erros

Leia o status HTTP antes de interpretar o corpo. Uma solicitação pode falhar antes que a operação atinja suas verificações de negócios e a correção de uma entrada pode expor o próximo problema. Não presuma que cada erro use a mesma forma JSON ou que todas as falhas de validação sejam retornadas de uma só vez.

Uma resposta abreviada 400 pode usar esta forma:

```json
{
  "status": "BAD_REQUEST",
  "title": "Bad request. Check url, params and headers",
  "source": {
    "info": "Supplied managedOffice Id is invalid"
  }
}
```

Ler `title` e `source.info` quando presentes. Outras respostas podem omitir `source` ou usar um corpo diferente. O status HTTP permanece sendo a indicação de status primário. Não publique tokens, dados pessoais ou material de diagnóstico a partir de respostas de erro.

### Referência de erro

| Status do HTTP | Título | Detalhe ou condição | Procedimento |
| --- | --- | --- | --- |
| 401 | `Unauthorized Access` | Contexto administrativo ou autorização não é aceito | [Autorização](#authorization) |
| 400 | `Missing Parameter` | `storeAttributeName` | [Parâmetros ausentes](#missing-parameters) |
| 400 | `Invalid format supplied for attributes/body, please check your input payload` | Corpo de atribuição ausente ou ilegível | [Corpo da atribuição](#assignment-body) |
| 400 | `Bad request. Check url, params and headers` | `office id can not be null` | [Corpo da atribuição](#assignment-body) |
| 400 | `Bad request. Check url, params and headers` | `Supplied managedOffice Id is invalid` | [IDs de escritório inválidas](#invalid-office-ids) |
| 400 | `Bad request. Check url, params and headers` | `Some of managedOffice Ids supplied are invalid` | [IDs de escritório inválidas](#invalid-office-ids) |
| 400 | `Bad request. Check url, params and headers` | `Invalid office id supplied` | [Office não disponível](#office-not-available) |
| 400 | `Invalid User IDs.` | ID de usuário não numérica no GET de user-office | [IDs de usuário inválidas](#invalid-user-ids) |
| 400 | `Bad request. Check url, params and headers` | `Either user is not valid or User has no required privilege` | [Qualificação do usuário](#user-eligibility) |
| 400 | `Bad request. Check url, params and headers` | `User already manages the office` | [A atribuição já existe](#assignment-already-exists) |
| 400 | `Bad request. Check url, params and headers` | `User does not manage the office` | [A atribuição não existe](#assignment-does-not-exist) |
| 400 | `Bad request. Check url, params and headers` | `Max number of ids that can be passed at a time is 10` | [Muitas IDs](#too-many-ids) |
| 400 | `Page limit exceeded` | O limite de tamanho de página aplicável, como `100` ou `10` | [Valores de página](#page-values) |
| 400 | `Bad request. Check url, params and headers` | Valores de página negativos | [Valores de página](#page-values) |
| 400 | `Field Type incorrect` | Valor `sort` sem suporte; o detalhe identifica os valores permitidos | [Classificação e seleção de campo](#sort-and-field-selection) |
| 400 | `Incorrect field key` ou `Incorrect field value` | Entrada de seleção de campo extra inválida | [Classificação e seleção de campo](#sort-and-field-selection) |
| 400 | `Error` | `Unable to create store configuration` | [Falha na configuração](#configuration-failure) |
| 400 | `Unsupported Media Types` | Cabeçalhos de mídia não compatíveis | [Formato de solicitação](#request-format) |
| 400 | `Generic Error. Check your input.` | Conversão de consulta, conversão de ID de usuário de atribuição inválida ou outra falha de solicitação | [Formato de solicitação](#request-format) |
| 400 | `Method Not Supported` ou `Invalid Url` | Método ou caminho de solicitação incorreto | [Formato de solicitação](#request-format) |
| 429 | O corpo pode diferir da forma de erro de recurso | Limite de taxa atingido; inspecione `Retry-After` | [Limitação de taxa e falhas transitórias](#rate-limiting-and-transient-failures) |

O texto da mensagem e a capitalização podem variar em uma resposta. Use a condição, o status HTTP e os detalhes disponíveis juntos; não codifique um envelope de erro universal. Listas 200 vazias exigem uma verificação de resultados separada, descrita em [Resultados vazios ou incompletos](#empty-or-incomplete-results).

### Autorização

**Proprietário:** administrador de integração para concessões de aplicativo e emissão de token; desenvolvedor de aplicativo para cabeçalhos de solicitação. Um autor não pode conceder acesso administrativo à API.

1. Confirme o host regional correto e a presença do cabeçalho de autorização. Não cole um token em logs, URLs de solicitação compartilhadas ou capturas de tela.
2. Peça para o administrador de integração inspecionar o aplicativo em **Aplicativos**, suas concessões administrativas de leitura/gravação e a função efetiva do token. O seletor de função da referência não altera o token.
3. Confirme se o token pertence à conta pretendida e se não expirou ou foi revogado. Obtenha um token válido por meio do fluxo de trabalho OAuth aprovado quando necessário.
4. Repita a solicitação autorizada corretamente. Não substitua um token de contexto de aluno ou gerente por um token de contexto de administrador nessas seis operações.

Não há correção de Campos ativos ou IU do autor para um token malformado ou expirado. Uma concessão de aplicativo é separada da função Gerente do usuário de destino.

### Parâmetros ausentes

**Proprietário:** desenvolvedor de aplicativos. A confirmação do administrador é relevante apenas para escolher o nome do campo de armazenamento, e não para corrigir uma chave de consulta ausente.

1. Para configuração, adicione `storeAttributeName` à cadeia de caracteres de consulta com a ortografia exata e um valor não vazio.
2. Peça ao administrador para confirmar esse valor em **Usuários > Campos ativos**. Não a substitua por uma ID de escritório ou nome de perfil.
3. Forneça `isMultiValued=true` ou `isMultiValued=false` explicitamente para corresponder ao modo de campo pretendido. O padrão de Omissão é true; não é um caso de parâmetro ausente separado.
4. Reenvie o POST somente consulta sem corpo e confirme o resultado da configuração.

### Corpo da atribuição

**Proprietário:** desenvolvedor de aplicativos. Nenhuma configuração de administrador ou autor corrige JSON inválido ou um ID de nível superior ausente.

1. Para POST ou DELETE de atribuição, envie o exemplo JSON simples separado da seção de ponto final. Ambos os métodos requerem um corpo.
2. Coloque a ID completa do escritório no nível superior `id`. Um corpo embalado em `data`, ou uma ID colocada somente em `attributes`, não fornece esse valor de nível superior.
3. Use `type=managedOffice` como mostrado, uma cadeia de caracteres JSON para a ID e o `Content-Type` documentado. Remover campos de resposta não relacionados do corpo.
4. Descubra a ID do escritório real por meio de `GET /managedOffices`. O administrador pode confirmar a disponibilidade do Office após a correção da formatação, mas essa verificação da interface não é um reparo JSON.
5. Tente novamente somente depois de verificar se uma solicitação anterior já criou ou removeu a atribuição.

### IDs de escritório inválidas

**Proprietário:** Desenvolvedor de aplicativo para formatação; Administrador para confirmar o escritório pretendido.

1. Obtenha IDs de `GET /managedOffices` ou `GET /users/{id}/managedOffices`. Manter o prefixo `managedOffice:` completo seguido dos dígitos retornados.
2. Não use uma ID numérica simples, nome de escritório, ID de usuário ou outra ID de recurso. Remova espaços em branco extras e mantenha a capitalização inalterada.
3. Para `ids`, use IDs do Office separadas por vírgula, sem entradas vazias ou malformadas e no máximo 10 valores fornecidos.
4. Peça ao administrador para confirmar o campo de armazenamento e o valor pretendido em **Usuários > Campos Ativos** se você não puder redescobrir o escritório.
5. Reenvie a solicitação corrigida. Uma ID de escritório sintaticamente válida ainda precisa da verificação de disponibilidade de conta abaixo.

### Office não disponível

**Proprietário:** administrador para configuração e valores de campo de repositório; desenvolvedor de aplicativos para selecionar IDs de mesma conta. Os autores não podem disponibilizar um escritório.

1. Ler `GET /managedOffices` usando a mesma conta e contexto de autorização da solicitação com falha.
2. Confirme se o escritório de destino foi retornado. Não confie apenas em uma ID salva ou em uma lista de atribuições históricas de um usuário.
3. Peça ao administrador para verificar **Usuários > Campos Ativos**, o nome do campo de armazenamento configurado, os valores aprovados e se o escritório relacionado ainda está ativo e disponível.
4. Coordene com o proprietário da importação ou do conector se os valores de armazenamento ou associações de usuário forem gerenciados upstream. Não crie um escritório semelhante apenas para reutilizar uma ID antiga.
5. Use uma ID de escritório válida recém-redescoberta ou transfira a incompatibilidade com os detalhes da solicitação redigida. Verifique a atribuição antes de repetir uma gravação.

### IDs de usuário inválidas

**Proprietário:** desenvolvedor de aplicativo para seleção de ID; administrador para confirmar o usuário de destino pretendido.

1. Descubra o destino por meio de `GET /users` e use sua cadeia de caracteres `data[index].id` no caminho user-office.
2. Não use um endereço de email, `userUniqueId`, UUID binário, ID do Office ou a ID fictícia deste guia.
3. Leia `GET /users/{id}` para confirmar a pessoa e a conta pretendidas. Uma lista de user-office que retorna uma matriz vazia não é uma verificação de identidade.
4. Peça ao administrador para inspecionar o destino em **Usuários > Internos** antes de atribuir ou remover. Use o procedimento de qualificação abaixo se a ID for válida, mas a gravação for rejeitada.
5. Reenvie com a ID do ALM numérica correta. IDs de caminho de atribuição inválidas podem aparecer como um erro de solicitação genérico em vez de `Invalid User IDs.`.

### Qualificação do usuário

**Proprietário:** administrador para tipo de usuário, estado e conta; administrador de integração para concessões do chamador.

1. Confirme o destino por meio de `GET /users/{id}` e verifique se a solicitação usa a conta pretendida.
2. O administrador deve inspecionar **Usuários > Internos**. A atribuição e a remoção exigem um usuário interno que não foi excluído; não substitua um usuário externo.
3. Peça para o administrador de integração verificar o contexto de administrador do chamador e a concessão de `admin:write` em **Aplicativos**. A função Gerente do destino não é a permissão OAuth do chamador.
4. Não atribua funções extras como uma correção especulativa. O status de Gerente existente não é necessário para uma atribuição qualificada.
5. Verifique o escritório e a atribuição atual e tente novamente apenas com um destino qualificado e a autorização correta. Os autores não têm substituição para essas verificações.

### A atribuição já existe

**Proprietário:** desenvolvedor de aplicativo para reconciliação; administrador para confirmar a relação de gerenciamento de escritório pretendida.

1. Leia `GET /users/{id}/managedOffices` e localize o escritório por ID completa.
2. Se a atribuição pretendida estiver presente, trate-a como o estado atual. Não mantenha POST de repetição para obter uma resposta diferente.
3. Peça ao administrador para confirmar o destino em **Usuários > Internos** e o escritório pretendido. Verifique `GET /users/{id}` se o resultado da função é importante.
4. Se a intenção era uma atribuição diferente, corrija o usuário ou a ID do escritório. Não remova uma atribuição válida apenas para recriá-la.
5. Mantenha o resultado reconciliado com o registro de operação do aplicativo, especialmente após tempos limite ou repetições.

### A atribuição não existe

**Proprietário:** Desenvolvedor de aplicativo para reconciliação; Administrador para confirmar o destino da remoção.

1. Ler `GET /users/{id}/managedOffices` com o mesmo contexto de usuário e de conta.
2. Se o escritório estiver ausente, a remoção pode já estar refletida. Não mantenha DELETE de repetição.
3. Redescubra o escritório e confirme o usuário de destino de forma independente. Um escritório desaparecido e uma atribuição ausente são condições diferentes.
4. Peça ao administrador para inspecionar **Usuários > Internos** e responsabilidades restantes do escritório/relatório se a função Gerente ainda estiver presente.
5. Reconcilie a atribuição ausente ou corrija os IDs de destino. Não adicione uma atribuição apenas para fazer uma solicitação de remoção com êxito.

### Muitas IDs

**Proprietário:** desenvolvedor de aplicativos. Nenhuma configuração de administrador ou autor altera o uso em lote publicado desta solicitação.

1. Conte cada valor separado por vírgula em `ids`. Valores repetidos são contabilizados no limite de 10 ID.
2. Divida a pesquisa em lotes de no máximo 10 IDs. Manter somente as IDs completas do escritório descobertas nas listas de escritórios.
3. Deixe os parâmetros de paginação desdefinidos para essas pequenas pesquisas. Uma página de 100 registros não aumenta o limite da ID.
4. Se os escritórios selecionados não estiverem claros, peça ao administrador para confirmar os valores pretendidos em **Usuários > Campos Ativos**; não peça a eles para aumentar o limite de lotes.
5. Tente novamente a pesquisa menor e reconcilie os recursos retornados por `(type, id)`.

### Valores de página

**Proprietário:** desenvolvedor de aplicativos. Os erros de formato e tamanho de página não têm correção nos Campos ativos ou na Interface do autor.

1. Envie deslocamentos inteiros não negativos e um tamanho de página positivo. Comece com `page[offset]=0` e `page[limit]=10`.
2. Para essas chamadas de lista limpa, use um tamanho de página não maior que 100. Evite zero, valores negativos, decimais e cadeias de caracteres não numéricas.
3. Remover `include` parâmetros não declarados. Uma inclusão não vazia reduz a validação do tamanho da página para 10 sem tornar a expansão compatível.
4. Não combine `ids` com parâmetros de página. Para leituras de membros do escritório, avance o deslocamento explicitamente e não confie no próximo link da primeira resposta.
5. Reenvie a leitura corrigida. Se os resultados ainda parecerem incompletos, peça ao administrador para verificar o escritório ou os dados do usuário; essa verificação não corrige valores de paginação inválidos.

### Seleção de campo e classificação

**Proprietário:** desenvolvedor de aplicativos. O envolvimento do administrador é limitado a confirmar os dados ou nomes de campos ativos, não habilitando valores de classificação arbitrários.

1. Para as duas listas de escritórios, use apenas `id` ou `-id`. Manter `sort=id` durante uma verificação.
2. Remova um parâmetro de classificação de `GET /managedOffices/{id}/users`; ele não é publicado lá.
3. Não solicite classificação de nome ou pontuação de recomendação nessas operações. Páginas decrescentes do escritório do usuário não são uma varredura decrescente global confiável.
4. Remova a entrada de seleção de campo extra de uma solicitação de família com falha e repita o exemplo limpo. Se uma integração existente adicionar seleção de campo em outro lugar, verifique se o modelo e o ponto de extremidade de suporte são compatíveis, em vez de adivinhar nomes de campo.
5. Peça ao administrador para confirmar os valores reais em **Usuários > Campos Ativos** somente se os dados precisarem de esclarecimento. Os autores não podem habilitar uma classificação sem suporte ou corrigir uma chave de campo malformada.

### Falha na configuração

**Proprietário:** administrador para configuração de campo e configuração de repositório existente; administrador de integração para concessões do chamador; desenvolvedor de aplicativo para valores de consulta explícitos.

1. Verifique `storeAttributeName` e forneça explicitamente o valor pretendido de `isMultiValued`. Manter a chamada somente consulta sem corpo.
2. Peça ao administrador para inspecionar **Usuários > Campos ativos** e comparar o modo de valor único ou de valores múltiplos do campo existente. Não tente uma conversão de modo através desta operação.
3. Confirme se outro campo de armazenamento já está configurado. Esta solicitação não substitui um nome de campo configurado diferente; reutilizar um campo compatível existente é outra opção.
4. Revise a capacidade de campos adicionais de valores múltiplos e coordene com o proprietário da importação ou do conector existente. Não exclua campos ou configurações como uma ação de recuperação especulativa.
5. Peça ao administrador de integração que confirme o contexto do administrador e `admin:write` em **Aplicativos** se a autorização estiver em dúvida.
6. Verifique novamente a configuração atual antes de outra gravação. Se a falha genérica persistir com as configurações compatíveis, entre em contato com o suporte da Adobe Learning Manager e aprove os detalhes da solicitação, do status e da resposta.

Um erro de configuração genérico não estabelece qual configuração falhou. Um Autor não pode substituir a configuração, converter um campo ou fornecer concessões OAuth ausentes.

### Formato de solicitação

**Proprietário:** desenvolvedor de aplicativos. O envolvimento do administrador de integração é apropriado para verificações de autorização, não como uma correção da interface do usuário para a sintaxe.

1. Compare o método e o caminho com a matriz de seis operações. Inclua o caminho base `/primeapi/v2` correto e o host regional da conta pretendida.
2. Enviar o cabeçalho `Accept` documentado. Para POST e DELETE de atribuição, envie o JSON `Content-Type` documentado e um corpo JSON simples legível.
3. Para configuração, envie os parâmetros de consulta nomeados e nenhum corpo. Use booleano `true` ou `false` deliberadamente e use IDs de usuário ALM numéricas em caminhos de atribuição.
4. Remover parâmetros de consulta não declarados e campos JSON não relacionados. Corrija problemas de formato antes de pedir a um administrador para alterar as configurações da conta.
5. Se a solicitação de limpeza ainda falhar, peça ao administrador de integração para confirmar a função, as concessões e a conta do aplicativo. Peça ao administrador para confirmar os dados de destino somente quando o erro apontar para a qualificação do escritório ou do usuário. Preserve os detalhes redigidos para suporte.

### Limitação de taxa e falhas transitórias

**Proprietário:** desenvolvedor de aplicativo para ritmo de solicitação; administrador de integração para coordenar o tráfego de aplicativo. Não há configuração de Autor ou Campos Ativos que repare uma solicitação limitada individual.

1. Em HTTP 429, inspecione `Retry-After` e pause solicitações para o intervalo indicado quando ele for fornecido. As respostas de limite de taxa podem diferir do exemplo de erro de recurso.
2. Inspect `x-rate-limit` e `x-burst` quando retornados. Não copie uma cota de amostra de outra API ou interprete uma declaração numérica ausente como uso ilimitado.
3. Reduza a simultaneidade e use repetições vinculadas para falhas de leitura adequadas. Coordene o tráfego compartilhado com o administrador de integração e outros aplicativos.
4. Antes de tentar novamente uma atribuição ou remoção após uma falha transitória ou tempo limite, leia a relação. A alteração pretendida já pode estar presente mesmo quando a resposta original não foi recebida.
5. No caso de falhas persistentes de serviço, interrompa as tentativas automáticas e entre em contato com o suporte por meio de métodos, caminhos, status e detalhes de resposta ocultos. Não envie tokens ou dados pessoais como material de solução de problemas.

### Resultados vazios ou incompletos

**Proprietário:** desenvolvedor de aplicativos para validação de verificação; administrador para configuração do Office e dados do usuário; proprietário de importação ou conector para alterações upstream.

1. Repita a leitura limpa na primeira página com a mesma conta, função e tamanho de página positivo. Remova filtros e parâmetros não declarados ao investigar uma lista vazia inesperada.
2. Para obter uma lista do Office, peça ao Administrador para verificar **Usuários > Campos Ativos**, o campo de armazenamento configurado e os valores do Office aprovados. Um campo pode ser configurado antes que escritórios nomeados estejam disponíveis.
3. Para uma lista de user-office, confirme o usuário separadamente por meio de `GET /users/{id}` e **Usuários > Internos**. Uma lista de atribuições vazia não é prova de que o usuário existe ou está qualificado.
4. Para membros do escritório, não use uma primeira página `links.next` ausente como sinal de conclusão. Verifique a progressão de deslocamento explícito, os estados de usuário reais e todos os metadados que indicam um carregamento parcial.
5. Coordene as alterações de associação com o proprietário upstream. Registre duplicatas, digitalizações interrompidas e recursos não resolvidos, em vez de tratar silenciosamente os resultados parciais como uma exportação completa.
6. Após uma gravação, use verificações de repetição vinculadas antes de repetir a operação. Transfira uma incompatibilidade persistente depois que a conta, as IDs, a configuração e o relacionamento pretendido forem confirmados.

## Crie fluxos de trabalho comuns

### Configurar, detectar e atribuir

1. O administrador de integração registra o aplicativo e organiza as concessões administrativas de leitura/gravação necessárias.
2. O administrador seleciona o nome do campo de armazenamento e o modo de valor em **Usuários > Campos Ativos** e confirma a propriedade de seus valores e associações de usuário.
3. Envie o POST de configuração somente consulta com o nome de campo pretendido e o modo de valor explícito. Manipular a resposta 204 vazia.
4. Estabeleça valores de armazenamento e associações de usuário aprovados por meio da interface do usuário com suporte ou do fluxo de trabalho de importação proprietário. Leia `GET /managedOffices` para descobrir IDs reais do Office.
5. Leia `GET /users` e `GET /users/{id}` para selecionar um usuário interno qualificado. Leia seus escritórios gerenciados atuais antes de atribuir outro.
6. Envie o POST de atribuição com a ID de usuário do caminho e a ID de escritório de corpo plano. Trate a resposta 201 vazia e confirme a atribuição do escritório e as funções de usuário.

Não crie uma ID de escritório combinando um nome de campo e um nome de escritório. As respostas de configuração e atribuição não fornecem uma nova ID para extração.

### Criar um relatório de membro do escritório

1. Descobrir escritórios por meio de `GET /managedOffices` e manter a ID e o nome completos de cada recurso.
2. Leia `GET /managedOffices/{id}/users` para cada escritório selecionado usando deslocamentos explícitos e um tamanho de página positivo fixo.
3. Preserve os estados de usuário retornados reais e aplique as regras de qualificação do relatório fora da solicitação; esta operação não tem filtro de estado de usuário publicado.
4. Resolva detalhes de usuário adicionais por meio do `GET /users/{id}` de suporte somente quando necessário. Usar seus relacionamentos publicados e manter dados pessoais para a finalidade de relatório aprovada.
5. Remova registros duplicados por identidade de recurso, contabilize alterações de associação e marque digitalizações interrompidas ou parciais no fluxo de trabalho de relatórios do aplicativo.

Este fluxo de trabalho não substitui uma exportação completa de conta e usuário nem prova que todos os usuários listados estão qualificados para atribuição de gerente de escritório.

### Remover ou transferir uma responsabilidade de gerenciamento de escritório

1. Leia os escritórios gerenciados do usuário atual e confirme se o escritório deve ser removido.
2. Se outra pessoa deve assumir a responsabilidade, descubra e confirme a ID do usuário, a conta e a qualificação separadamente.
3. Peça ao administrador para decidir a ordem de atribuição pretendida e avaliar os efeitos da função Gerente. Adicionar a um usuário e remover de outro são solicitações separadas, não uma transferência atômica.
4. Execute cada atribuição ou remoção aprovada com o corpo JSON plano apropriado. Confirme o resultado após cada solicitação antes de continuar.
5. Leia os escritórios e as funções restantes dos dois usuários. Reconcilie qualquer tempo limite ou resultado parcial antes de tentar novamente.

A associação do Office e o subordinado direto não são movidos por este fluxo de trabalho.

## Perguntas frequentes

**Um aluno pode listar seus próprios escritórios gerenciados?**
Não através dessas seis operações. Elas exigem o contexto de administrador e a concessão OAuth administrativa relevante, mesmo quando a ID do caminho é a própria ID do chamador.

**Um token de administrador é intercambiável com um token de aluno?**
Não. Os escopos são concessões OAuth, não funções de conta, e o administrador não é um superconjunto universal de alunos nas APIs do ALM. Use a atribuição efetiva e as concessões publicadas para cada operação.

**A configuração cria cada escritório?**
Não. Isso configura o campo de armazenamento da conta. Estabeleça os valores aprovados e as associações de usuário por meio da configuração com suporte ou do fluxo de trabalho de importação e, em seguida, descubra os escritórios resultantes por meio de `GET /managedOffices`.

**Por que um corpo de atribuição é diferente de um corpo de API de usuário?**
POST e DELETE de atribuição usam `id` e `type` de nível superior. Não envolva-os em `data` nem copie um corpo de criação/atualização da API do Usuário.

**O DELETE remove todos os escritórios gerenciados?**
Não. Seu corpo JSON necessário seleciona uma atribuição de gerenciamento de escritório. Isso não exclui a configuração do escritório ou limpar conta.

**O destino precisa da função de gerente antes da atribuição?**
Nenhuma função Gerente existente é necessária para um destino interno não excluído qualificado. A atribuição pode conceder a função; verifique-a depois. O chamador ainda precisa do contexto de administrador e `admin:write`.

**Uma resposta 201 ou 204 é suficiente para marcar a alteração como concluída?**
Não. Procure a resposta vazia normalmente e leia os escritórios gerenciados do usuário de destino posteriormente. Verifique as funções de usuário separadamente quando o efeito da função for importante.

**Posso usar um cursor salvo como meu próximo ponto de verificação de sincronização?**
Esta família não publica paginação do cursor. Um cursor retornado por uma API de suporte é uma continuação para sua sequência de solicitações, não um ponto de verificação de sincronização durável ou um feed de exclusão.

**Posso expandir os usuários ou gerentes do escritório com include?**
Nenhum parâmetro de inclusão é publicado nessas seis operações. Use a leitura separada de usuários de escritório para membros e o detalhe de API de usuário de suporte lido para expansão permitida de `manager` e `account`.

**Uma lista 200 vazia prova que o escritório ou o usuário é válido?**
Não. Verifique o escritório em relação a `GET /managedOffices`, confirme o usuário com `GET /users/{id}` e verifique a configuração da interface do usuário do administrador relevante. Listas filtradas vazias e verificações de identidade atendem a diferentes propósitos.

**O que devo fazer se a referência da API mostrar um status de sucesso diferente?**
Manipula a configuração como 204, a atribuição como 201 e a remoção como 204, com corpos vazios. Não espere o objeto de resposta do escritório gerenciado mostrado para essas gravações na referência. Use as etapas de confirmação do ponto de extremidade.

## Recursos adicionais

- [Manual do desenvolvedor do Adobe Learning Manager](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/integration/developer-manual)
- [APIs do Managed Office na referência dos EUA](https://learningmanager.adobe.com/docs/primeapi/v2/#!/managed_office)
- [Referência da API do Swagger dos EUA](https://learningmanager.adobe.com/docs/primeapi/v2/)
- [Referência da API EU Swagger](https://learningmanagereu.adobe.com/docs/primeapi/v2/)
- [Referência da API do Swagger APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/)
- [Referência da API France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/)
- [Configurar campos ativos](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/admin/user-management/active-fields)
- [Adicionar usuários e gerenciar funções de usuário](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/admin/user-management/add-users-user-groups)

Use a referência de API para a região da conta, teste as alterações com dados de teste aprovados e confirme os escritórios e funções resultantes antes de aplicar o fluxo de trabalho aos usuários de produção.
