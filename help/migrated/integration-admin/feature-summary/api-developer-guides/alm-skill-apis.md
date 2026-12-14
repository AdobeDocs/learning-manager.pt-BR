---
title: APIs de habilidade do Adobe Learning Manager - Guia do desenvolvedor
description: Leia as definições e os níveis de habilidade, acompanhe o progresso das habilidades do aluno e gerencie os interesses do aluno em habilidades em seus aplicativos.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: skill
endpoint_count: 8
http_methods:
  - GET
  - POST
  - DELETE
source-git-commit: ec9f7b8592f2b85937b45ed504c2c1465c9f8977
workflow-type: tm+mt
source-wordcount: '10727'
ht-degree: 1%
---

# APIs de habilidade do Adobe Learning Manager - Guia do desenvolvedor

**URLs de solicitação regionais:** os exemplos de solicitação neste guia usam a região dos EUA. Confirme a região da sua conta e use os URLs de solicitação regionais correspondentes. Os exemplos foram testados em uma conta de região dos EUA e não foram testados separadamente nas outras regiões.

**Respostas e limites que se aplicam a cada operação deste guia**

- **Formato do erro.** Uma resposta de erro de API contém o status HTTP, um `title` em inglês e uma mensagem `source.info` com os detalhes. Um campo `code` é retornado apenas para erros “o objeto não existe”. Corresponder no status e `title`.
- **Falhas inesperadas.** Uma falha inesperada no lado do servidor retorna HTTP 400 com o título `Generic Error. Check your input.`
- **Token de acesso rejeitado.** Uma solicitação com um token de acesso inválido, expirado ou de escopo insuficiente é rejeitada pelo serviço de autorização com HTTP 401 e o título `Execution Error` antes de atingir a API.
- **Muitas solicitações.** As taxas de solicitação mostradas na referência da API são rótulos informativos. A taxa aplicada é configurada pela Adobe Learning Manager e pode variar por conta, aplicativo ou usuário. Operações que não têm uma taxa própria podem compartilhar um orçamento de solicitação para cada usuário e método HTTP. Uma solicitação acima do limite foi rejeitada com HTTP 429 e o corpo `{"message":"429 Too many requests"}`, que não segue o formato de erro acima. A resposta inclui `Retry-After` (o número de segundos de espera), `x-rate-limit` (a taxa configurada) e `x-burst` (o burst configurado). Aguarde `Retry-After` e tente novamente mais lentamente e com menor concorrência.

**Nomes de erros usados neste guia.** Quando este guia usar um nome de erro em maiúsculas, procure o `title` correspondente na resposta. Alguns erros não têm texto em inglês e retornam o nome em maiúsculas como o título (por exemplo, `FORBIDDEN`).

| Nome usado neste guia | `title` na resposta |
| --- | --- |
| `UNAUTHORIZED_ACCESS` | `Unauthorized Access` (HTTP 401) |
| `USER_MISMATCH` | `User mismatch` |
| `OBJECT_DOESNT_EXIST` | `Object doesn't exist` (também retornado como `code`) |
| `PAGE_LIMIT_OVER_MAX` | `Page limit exceeded` |
| `INCORRECT_FIELD_VALUE` | `Incorrect field value` |
| `FIELD_TYPE_INCORRECT` | `Field Type incorrect` |
| `BAD_REQUEST` | `Bad request. Check url, params and headers` |
| `ERROR_INTERNAL`, `ERROR_OTHER` | `An internal error occurred` |
| `MODEL_PATH_DOESNT_EXIST` | `Model path doesn't exist` |
| `TOO_LONG_MODEL_PATH` | `Model path too long` |

Traga habilidades do Adobe Learning Manager para seus próprios aplicativos. Com as APIs de habilidade, você pode mostrar as habilidades que sua organização definiu, exibir o progresso de cada aluno em relação aos níveis de habilidade e permitir que os alunos registrem as habilidades que desejam desenvolver para que sua experiência possa sugerir aprendizado relevante.

Este guia explica as oito operações no grupo **habilidade** da referência da API, para acesso do aluno e do administrador. Para cada operação, você encontrará permissões, parâmetros, exemplos de solicitação e resposta, informações relacionadas que podem ser solicitadas com `include`, requisitos de instalação e etapas de solução de problemas.

**Antes de começar:** registre seu aplicativo e obtenha um token de acesso com as permissões necessárias. Solicitações de teste que adicionam ou removem interesses de habilidade em uma conta de teste antes de usá-los com dados do aluno.

[Abra a referência da API Swagger para a região da sua conta](#test-in-the-swagger-api-reference).

## Tabela de conteúdos

1. [Escopo e mapa de recursos](#scope-and-resource-map)
2. [Referência rápida e matriz de funções](#quick-reference-and-role-matrix)
3. [Dependências de configuração de administrador, autor e integração](#admin-author-and-integration-setup-dependencies)
4. [Autenticação, regiões, privacidade e segurança para gravação](#authentication-regions-privacy-and-write-safety)
5. [Convenções, identificadores, paginação e limites](#conventions-identifiers-pagination-and-limits)
6. [Campo de recurso e referência de relacionamento](#resource-field-and-relationship-reference)
7. [Ponto de extremidade 1: GET /skills](#endpoint-1)
8. [Ponto de extremidade 2: GET /skills/{id}](#endpoint-2)
9. [Ponto de extremidade 3: GET /skillInterest/search](#endpoint-3)
10. [Ponto de extremidade 4: GET /users/{userId}/skillInterests](#endpoint-4)
11. [Ponto de extremidade 5: POST /users/{userId}/skillInterest/{id}](#endpoint-5)
12. [Ponto de extremidade 6: DELETE /users/{userId}/skillInterest/{id}](#endpoint-6)
13. [Ponto de extremidade 7: GET /users/{userId}/userSkills](#endpoint-7)
14. [Ponto de extremidade 8: GET /users/{userId}/userSkills/{id}](#endpoint-8)
15. [Solução de problemas de erros](#troubleshoot-errors)
16. [Observações importantes sobre o uso](#important-usage-notes)
17. [Crie fluxos de trabalho comuns](#build-common-workflows)
18. [Resolver problemas e preparar para iniciar](#resolve-issues-and-prepare-for-launch)
19. [Perguntas frequentes](#faq)
20. [Recursos adicionais](#additional-resources)

Para obter as chaves JSON exatas e a expansão passo a passo de informações relacionadas, consulte [Usar include para recuperar informações relacionadas](#use-include-to-retrieve-related-information).

## Escopo e mapa de recursos

O grupo **habilidade** na referência da API reúne três tipos de informações. Mantenha-os separados em seu aplicativo, pois cada um responde a perguntas diferentes.

| Área | Operações | Perguntas e respostas |
| --- | --- | --- |
| Definições de habilidade | `GET /skills`, `GET /skills/{id}` | Quais habilidades e níveis a organização definiu e o que cada nível exige? |
| Interesses de habilidade | `GET /skillInterest/search`, `GET /users/{userId}/skillInterests`, `POST` e `DELETE /users/{userId}/skillInterest/{id}` | Quais habilidades um aluno deseja desenvolver? |
| Habilidades do usuário | `GET /users/{userId}/userSkills`, `GET /users/{userId}/userSkills/{id}` | Até que ponto um aluno progrediu em direção a um nível de habilidade e o nível foi alcançado? |

### Terminologia importante

- **Habilidade (`skill`)**: uma definição de habilidade criada por um Administrador, por exemplo, “Visualização de Dados”. Ele tem um nome, uma descrição opcional, um estado e um ou mais níveis. Uma definição de habilidade não é um registro do progresso de nenhum aluno.
- **Nível de habilidade (`skillLevel`)**: um nível de uma habilidade, com um nome, um número de nível, os créditos necessários para atingi-la (`maxCredits`) e uma medalha opcional. No aplicativo de administração, uma habilidade pode ter até três níveis.
- **Habilidade do usuário (`userSkill`)**: o registro de um aluno para um nível de habilidade. Ela mostra os créditos que o aluno obteve (`pointsEarned`), quando o registro foi criado e quando o nível foi alcançado. Os alunos são associados às habilidades por meio do aprendizado no qual estão inscritos ou quando um administrador atribui uma habilidade.
- **Interesse de habilidade (`userSkillInterest`)**: uma habilidade que um aluno disse que deseja desenvolver. Um interesse não concede créditos, não inscreve o aluno em nada e não é prova de que uma habilidade foi obtida.
- **Habilidade definida pelo administrador (`ADMIN_DEFINED`)**: uma habilidade definida em sua conta da Adobe Learning Manager, incluindo habilidades importadas de um provedor de conteúdo para a lista de habilidades da conta.
- **Habilidade alinhada ao setor (`INDUSTRY_ALIGNED`)**: uma habilidade da lista de habilidades do setor que a Adobe Learning Manager usa para interesses de habilidade e recomendações. Não faz parte das definições de habilidades da conta, portanto, nunca aparece em `GET /skills`. Habilidades alinhadas ao setor devem ser ativadas para a conta antes que você possa usá-las.
- **Créditos**: os créditos de habilidade que um aluno ganha ao concluir um aprendizado mapeado para um nível de habilidade. Créditos de habilidade não são pontos de gamificação.

## Referência rápida e matriz de funções

Todos os caminhos são relativos ao host regional seguido por **/primeapi/v2**. Os caminhos e os nomes de parâmetro diferenciam maiúsculas de minúsculas. “Não publicado” significa que a referência de API não lista uma taxa para essa função. Isso não significa que a operação seja ilimitada.

| # | Operação | Contexto do aluno | Contexto do administrador | Taxa do aluno | Restrição principal |
| --- | --- | --- | --- | --- | --- |
| 1 | `GET /skills` | aluno:read | administrador:read | 50 rpm | Retorna definições, não as habilidades de um aluno |
| 2 | `GET /skills/{id}` | aluno:read | administrador:read | 20 rpm | A habilidade deve existir na conta e ter pelo menos um nível |
| 3 | `GET /skillInterest/search` | aluno:read | administrador:read | 15 rpm | Tipo de juros necessário; somente habilidades ativas; paginação do cursor |
| 4 | `GET /users/{userId}/skillInterests` | aluno:read | administrador:read | 15 rpm | Tipo de juros necessário; os alunos podem ler apenas os seus próprios |
| 5 | `POST /users/{userId}/skillInterest/{id}` | aluno:write | administrador:write | 15 rpm | Somente parâmetro de consulta, nenhum corpo; os alunos podem adicionar apenas os próprios |
| 6 | `DELETE /users/{userId}/skillInterest/{id}` | aluno:write | administrador:write | 15 rpm | Consultar somente o parâmetro, sem corpo; confirmar o resultado com uma leitura |
| 7 | `GET /users/{userId}/userSkills` | aluno:read | administrador:read | 20 rpm | Os alunos podem ler apenas as suas próprias IDs. Elas devem pertencer ao usuário do caminho |
| 8 | `GET /users/{userId}/userSkills/{id}` | aluno:read | administrador:read | 15 rpm | A ID de habilidade do usuário deve pertencer ao usuário do caminho |

A referência da API publica somente as taxas do aluno. Nenhuma taxa de administrador foi publicada para essas operações. Os limites de conta, aplicativo e gateway ainda podem ser aplicados.

### Regras de autorização não óbvias

- **Ambas as funções são listadas para cada operação, mas a função de administrador não é um superconjunto da função de aluno.** Cada função é verificada separadamente. Um token de aluno não pode chamar uma operação usando permissões de administrador, e um token de administrador não desbloqueia o comportamento somente do aluno.
- **As chamadas de aluno são somente pessoais** para interesses de habilidade e habilidades de usuário. O `userId` no caminho deve ser a ID de usuário do aluno conectado. Use `GET /user` para encontrá-lo.
- **As chamadas de administrador podem ter como destino qualquer usuário na conta**, mas as IDs de registro que você passar ainda devem pertencer ao usuário no caminho.
- **`filter.excludeSkillInterest`em `GET /skills` sempre usa os próprios interesses do chamador.** Com um token de administrador, isso se refere aos interesses do administrador, não aos de um aluno em que você está trabalhando.
- **Os escopos são permissões OAuth concedidas ao seu aplicativo, não funções de conta.** Uma pessoa que tem a função de administrador no aplicativo do administrador ainda precisa de um token de acesso com os escopos de administrador para chamadas de administrador.

## Dependências de configuração de administrador, autor e integração

### Configuração de habilidade

1. **Administrador:** no aplicativo do administrador, selecione **Habilidades** no painel esquerdo. Crie cada habilidade com **Adicionar > Adicionar habilidades**, dê um nome e uma descrição, adicione até três níveis, defina os créditos para cada nível e, opcionalmente, escolha uma medalha para cada nível. Essas APIs não retornam habilidades sem níveis.
2. **Administrador:** use as guias **Ativo** e **Retirado** da página Habilidades para gerenciar o ciclo de vida da habilidade. Uma habilidade retirada não pode ser associada a novos cursos ou ajudas de tarefa, nem atribuída a alunos, até que seja republicada. As associações existentes não são afetadas. Somente uma habilidade retirada sem alunos, cursos ou ajudas de tarefa associados pode ser excluída.
3. **Autor:** atribua níveis de habilidade e créditos a cursos e outros objetos de aprendizado. Em um curso, use **Configurações > Habilidades do curso**. Os alunos recebem créditos de habilidade ao concluírem um aprendizado mapeado para um nível de habilidade.
4. **Administrador:** atribua opcionalmente uma habilidade diretamente aos alunos ou grupos de usuários na página Habilidades.
5. **Administrador:** se as habilidades forem importadas de um provedor de conteúdo (**Configurações > Geral > Importação de habilidades**), as habilidades importadas serão adicionadas às habilidades definidas pelo administrador da conta. Elas não são habilidades alinhadas ao setor.
6. **Administrador:** confirme se as habilidades alinhadas ao setor estão habilitadas para a conta antes que o aplicativo ofereça o tipo de interesse `INDUSTRY_ALIGNED`. Caso não tenha certeza, entre em contato com seu representante de suporte da Adobe Learning Manager.
7. **Administrador de Integração:** registre o aplicativo somente com os escopos necessários: aluno:read e aluno:write para uma experiência voltada para o aluno ou administrador:read e administrador:write para uma infraestrutura administrativa confiável.

### Mapa de dependências de configuração para API

| Proprietário/configuração | Impacto da API | Regra de integração |
| --- | --- | --- |
| Administrador: habilidades e níveis | Quais habilidades, níveis, créditos e medalhas aparecem em `/skills` | Ler definições da API em vez de codificá-las; habilidades sem níveis não são retornadas |
| Administrador: estado Ativo/Retirado | As habilidades retiradas são retornadas por `GET /skills`, a menos que você envie `filter.activeSkillsOnly=true` | Filtrar por habilidades ativas ao oferecer opções aos alunos |
| Administrador: selo de nível | `skillLevel.relationships.badge` e o aluno ganhou `userBadge` | Uma medalha configurada não é um prêmio recebido |
| Autor: habilidades e créditos do curso | Créditos que os alunos recebem por `userSkill.pointsEarned` | Peça ao autor para verificar os créditos quando um aluno não atingir um nível |
| Administrador: atribuição de habilidades aos alunos | Qual `userSkill` registros um aluno tem | Uma habilidade do usuário pode existir antes que qualquer crédito seja ganho |
| Administrador: ativação de habilidades alinhadas ao setor | Se `INDUSTRY_ALIGNED` solicitações obtiveram êxito | Quando desabilitada, cada solicitação `INDUSTRY_ALIGNED` retorna um erro, incluindo leituras |
| Administrador: importação de habilidades de um provedor de conteúdo | As habilidades importadas se comportam como habilidades definidas pelo administrador | Usar `ADMIN_DEFINED` para estas habilidades |
| Administrador de integração: escopos de aplicativo | Quais operações de função seu token pode chamar | Solicitar somente os escopos de que o aplicativo precisa |

### Interface versus limites de API

Essas APIs leem definições de habilidade e registros de habilidade do aluno e gerenciam interesses de habilidade. Eles não criam, editam, aposentam ou excluem habilidades, alteram níveis ou créditos, atribuem habilidades aos alunos ou créditos de prêmios. Use o aplicativo do administrador e o aplicativo do autor para essas tarefas.

## Autenticação, regiões, privacidade e segurança para gravação

Todas as operações neste guia usam um token de portador OAuth. As operações de leitura precisam do aluno:read ou administrador:read, e as operações de adição e remoção de interesse precisam do aluno:write ou administrador:write, conforme mostrado para cada ponto de extremidade. A função escolhida na referência de API altera as operações e descrições exibidas; ela não altera as permissões de um token existente.

### Teste na referência da API do Swagger

Abra a referência da região que hospeda sua conta da Adobe Learning Manager. Use o mesmo host regional para solicitações de autorização e API. Se você não tiver certeza de qual região usar, peça ao administrador para confirmar a região de logon da sua conta.

| Região Conta | Referência da API do Swagger | Host da API |
| --- | --- | --- |
| EUA | [Abrir a referência da API Swagger dos EUA](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| UE | [Abrir a referência de API EU Swagger](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [Abrir a referência de API do Swagger APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| França | [Abrir a referência da API France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

As operações de habilidade, os parâmetros e os modelos são os mesmos nas três regiões.

1. Em **Selecionar função**, escolha **Aluno** ou **Administrador**, conforme especificado para o ponto de extremidade. Selecione **Autorizar** e entre na conta correspondente. Selecionar uma função na referência de API altera os pontos de extremidade mostrados; isso não concede ao seu aplicativo permissões adicionais.
2. Expanda a **habilidade** e abra o ponto de extremidade que deseja testar. Insira o caminho e os valores de consulta necessários. Nenhuma das operações de habilidade aceita um corpo de solicitação JSON.
3. Selecione **Experimente!** para enviar a solicitação. Verifique a **URL de Solicitação**, o valor de **Curl** gerado e o status e o corpo da resposta na mesma página. Confirme se o URL de solicitação usa o host regional da sua conta.
4. Remova tokens de acesso e dados pessoais do URL de solicitação, do valor Curl ou da resposta antes de compartilhá-los.

**Importante:** use uma conta de teste e um aluno de teste para as operações POST e DELETE. **Experimente!** envia uma solicitação real e altera os interesses do aluno na habilidade.

### Cabeçalhos

```http
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Nenhuma operação neste grupo envia um corpo de solicitação, portanto, você não precisa de um cabeçalho `Content-Type`.

### Privacidade e menos privilégio

- Use os tokens do aluno para alunos conectados e mantenha o acesso de cada aluno individual. Não use um token de aluno compartilhado para fornecer dados de outras pessoas.
- Mantenha os tokens de administrador em um back-end confiável. Não exponha um ponto de extremidade que aceite qualquer ID de usuário e a encaminhe com um token de administrador.
- As habilidades, o progresso e os interesses de um aluno são informações pessoais. Mostre-os somente ao aluno e às pessoas que sua organização autorizou e mantenha os registros no mínimo.
- As respostas de erro podem incluir a URL de solicitação em `source.debugInfo`. Remova IDs de usuário e tokens antes de compartilhar diagnósticos.

### Tratamento seguro das alterações

Adicionar ou remover um interesse de habilidade altera o perfil do aluno e pode alterar suas recomendações.

- Nenhuma solicitação tem uma chave de prevenção de duplicata. Adicionar o mesmo interesse duas vezes retorna um erro (”Esse interesse de habilidade já foi adicionado para o usuário”) e remover um interesse que não está presente também retorna um erro.
- Após um tempo limite ou um resultado indefinido, leia os interesses do aluno com `GET /users/{userId}/skillInterests` antes de enviar a alteração novamente.
- Um DELETE bem-sucedido retorna HTTP 200 com um corpo vazio, mas essa resposta não prova por si só que o interesse foi removido. Sempre confirme o resultado com uma leitura.
- Uma resposta HTTP 400 descreve um problema com a solicitação ou com os dados. Corrija-a antes de enviar a solicitação novamente.

## Convenções, identificadores, paginação e limites

### Identificadores e envelopes de recursos

Use IDs de string exatamente como a API os retorna. Os recursos de habilidade usam estes formulários de ID:

| Recurso | Formulário de ID | Exemplo |
| --- | --- | --- |
| `skill` (definido pelo administrador) | Sequência numérica | `"41002"` |
| `skill` (alinhado ao setor, dentro de uma relação) | `external:` seguido por um número | `"external:903417"` |
| `skillLevel` | ID e nível da habilidade, unidos por um sublinhado | `"41002_1"` |
| `userSkill` | ID do usuário, ID da habilidade e nível, unidos por sublinhados | `"10234567_41002_1"` |
| `userSkillInterest` | A ID da habilidade, sem um prefixo | `"41002"` ou `"903417"` |
| `skillInterestSearchResult` | A ID da habilidade conforme retornada pela pesquisa | `"41002"` |
| `learningObject` (em um relacionamento de habilidade do usuário) | Digite o prefixo e o número | `"course:5503321"`, `"learningProgram:88012"` |

Copie IDs das respostas em vez de criá-las. Em particular, o caminho `{id}` para adicionar ou remover um interesse é o número de habilidade. Não adicione o prefixo `external:`; a API o adiciona para habilidades alinhadas ao setor.

Uma resposta típica de um único recurso se parece com isso:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/skills/41002"
  },
  "data": {
    "id": "41002",
    "type": "skill",
    "attributes": {
      "name": "Data Visualization",
      "description": "Present data clearly with charts and dashboards.",
      "state": "Active"
    },
    "relationships": {
      "levels": {
        "data": [
          {"id": "41002_1", "type": "skillLevel"},
          {"id": "41002_2", "type": "skillLevel"}
        ]
      }
    }
  }
}
```

As respostas de lista retornam `data` como uma matriz. Atributos sem valor são deixados de fora da resposta em vez de retornados como `null`, portanto, trate cada atributo como opcional.

### Corpos de solicitação

Nenhuma das oito operações aceita um corpo de solicitação JSON.

| Operação | Formato de solicitação | Regra importante |
| --- | --- | --- |
| `POST /users/{userId}/skillInterest/{id}` | Valores de caminho e um parâmetro de consulta; **sem corpo** | `filter.skillInterestTypes` é necessário |
| `DELETE /users/{userId}/skillInterest/{id}` | Valores de caminho e um parâmetro de consulta; **sem corpo** | `filter.skillInterestTypes` é necessário |
| Todas as operações do GET | Valores de caminho e parâmetros de consulta; **sem corpo** | Não mover parâmetros de consulta para um corpo |

### Paginação

| Lista | Continuação | Classificação padrão | Notas |
| --- | --- | --- | --- |
| `GET /skills` | `page[offset]` e `page[limit]` | `name` | `ids` retorna as habilidades solicitadas sem paginação |
| `GET /skillInterest/search` | `page[cursor]` e `page[limit]` | Definido pelo serviço de pesquisa (sem parâmetro `sort`) | Retornar o cursor de `links.next` |
| `GET /users/{userId}/skillInterests` | `page[offset]` e `page[limit]` | `dateCreated` | Tipo de juros necessários |
| `GET /users/{userId}/userSkills` | `page[offset]` e `page[limit]` | `dateAchieved` | `ids` retorna os registros solicitados sem paginação |

O esquema de paginação é o mesmo para os tokens do aluno e do administrador em todas as listas deste grupo.

- **Listas de deslocamento:** seguem `links.next` quando ele está presente. Um link `next` é retornado sempre que uma página está cheia; portanto, quando o total for um múltiplo exato do tamanho da página, o último link `next` retornará uma página vazia. Trate uma matriz `data` vazia como final. Quando `ids` é enviado, nenhum link `next` é retornado.
- **Lista de cursores (pesquisa):** siga `links.next` ou passe seu valor `page[cursor]` de volta sem alterações. O cursor está opaco. Não crie nem edite.
- Mantenha os mesmos filtros, classificação, inclusão de caminhos e tamanho de página enquanto lê as páginas restantes e comece novamente a partir da primeira página se alterar qualquer uma delas.
- **Um cursor ou deslocamento não é uma posição de sincronização salva.** Inicie uma nova sequência para cada execução programada, remova duplicatas por tipo de recurso e ID e não presuma que uma lista de alteração retorne cada registro exatamente uma vez. Pare se o mesmo cursor ou link `next` for retornado duas vezes.

### Limites de página, limites de lote e unidades de taxa

- A referência da API indica um padrão e um máximo de 10 para `page[limit]`. Use `page[limit]=10` como tamanho de página padrão.
- As listas de deslocamento neste grupo também aceitam até 100 registros por página quando `include` não é usado. Qualquer solicitação com `include` está limitada a 10. Um valor maior retorna `PAGE_LIMIT_OVER_MAX` (”Limite de página excedido”). Para a operação de pesquisa, limite-se a 10, pois páginas maiores não foram confirmadas.
- `page[offset]` e `page[limit]` não devem ser negativos. Nenhum teto de deslocamento fixo é publicado para essas listas, mas mantém as digitalizações limitadas.
- `ids` aceita no máximo 10 valores separados por vírgula em `GET /skills` e `GET /users/{userId}/userSkills`. Um valor repetido conta novamente. Lotes maiores retornam “O número máximo de IDs que podem ser aprovadas por vez é 10”. Um tamanho de página maior não aumenta esse limite.
- Cada caminho `include` pode ter no máximo sete segmentos separados por pontos.
- `restrictPageLimitIncludes` em `GET /users/{userId}/userSkills` não tem efeito. Deixe-a desmarcada.
- Os valores permitidos diferenciam maiúsculas de minúsculas. `ADMIN_DEFINED` funciona; `admin_defined` foi rejeitado.

Cada seção de ponto de extremidade lista sua taxa de alunos. **rpm** significa solicitações por minuto. A ausência de uma taxa de administração publicada não significa uso ilimitado. Respeitar `Retry-After` quando for retornado, reduzir concorrência e usar backoff limitado para limitação.

### Incluir informações relacionadas

Usar nomes de relação em `include`. Uma habilidade tem `levels`; um nível de habilidade tem `skill` e `badge`; uma habilidade do usuário tem `skill`, `skillLevel`, `learningObject`, `learnerBadge` e `user`; um interesse de habilidade tem `skill`, `user` e `userSkills`.

```text
/skills/41002?include=levels
/skills?page[limit]=10&include=levels,levels.badge
/users/10234567/userSkills?page[limit]=10&include=skill,skillLevel
/users/10234567/skillInterests?filter.skillInterestTypes=ADMIN_DEFINED&page[limit]=10&include=skill,userSkills
```

Cada linha mostra apenas a alteração do URL. Cada solicitação ainda precisa do cabeçalho de autorização e do contexto correto do aluno ou administrador.

### Usar include para recuperar informações relacionadas

**Observação:** os exemplos usam IDs de amostra e respostas encurtadas. Substitua as IDs pelos valores da sua conta. Os campos e as informações relacionadas que você recebe dependem das permissões do chamador e das configurações da conta.

#### Chaves JSON a serem lidas antes de adicionar uma inclusão

| Pergunta | Resposta de recurso único | Listar resposta |
| --- | --- | --- |
| Onde está o recurso principal? | **dados** | Cada entrada em **dados[]**; dados[0] é apenas um exemplo, não o resultado inteiro |
| Que tipo de recurso é este? | **data.type** | **dados[índice].tipo** |
| Onde está a ID? | **data.id** | **dados[índice].id** |
| Onde estão os valores de campo comuns? | **data.attributes** | **dados[índice].atributos** |
| Onde está o vínculo de um relacionamento? | `data.relationships.<relationship>.data` | `data[index].relationships.<relationship>.data` |
| Onde estão todos os recursos relacionados? | Nível superior **incluído[]** | O mesmo nível superior **incluído[]**, compartilhado por todos os registros primários |
| Onde está a próxima página? | Não se aplica | **links.next**, quando presentes |

`data` de uma relação pode ser um objeto `{type, id}`, uma matriz desses objetos ou estar ausente. Um objeto de ligação não é o recurso relacionado completo. Para ler os campos do recurso relacionado, localize a entrada em `included` cujo **tipo e id coincidem** com o vínculo e, em seguida, leia seu `attributes`. Não confie na posição das entradas em `included`.

#### Comece com uma chamada limpa e expanda deliberadamente

1. Chame o ponto de extremidade **sem inclusão** e confirme a função, o `data.type` principal, os atributos necessários e o vínculo de relação retornado.
2. Verifique a tabela de parâmetros do ponto de extremidade para confirmar se ele aceita `include` para sua função.
3. Adicionar o nome da relação **um**, por exemplo `include=levels`, em uma habilidade. Mantenha os filtros, a classificação e o tamanho da página existentes. Use `?include=` quando a URL não tiver uma cadeia de consulta e `&include=` quando já tiver uma.
4. Leia `relationships.<name>.data` no recurso primário, corresponda cada vínculo a `included` por **(type, id)** e leia o `attributes` do recurso correspondente.
5. Para avançar um passo, observe as próprias relações do recurso correspondente e estenda o caminho com um ponto e o **nome da próxima relação**, por exemplo `levels.badge`. Use apenas nomes de relacionamentos, nunca tipos, IDs ou nomes de atributos.
6. Repita o procedimento apenas para as informações de que você precisa. Cada caminho pode ter no máximo sete segmentos.

A resposta permanece **sem graça**: um caminho mais profundo adiciona mais entradas à mesma matriz de nível superior `included`. Um nível de habilidade não é aninhado dentro de sua habilidade.

#### Gramática de caminho: somente nomes de relacionamento

| Incluir valor | Significado |
| --- | --- |
| **níveis** | Em uma habilidade, retorne seus níveis de habilidade |
| **levels.levels.badge** | Devolve os níveis e a medalha configurada para cada nível |
| **habilidade,nívelHabilidade** | Duas relações de irmão de uma habilidade do usuário |
| **skillLevel.badge** | Em uma habilidade do usuário, siga o nível e a medalha configurada do nível |
| **learnerBadge.badge** | Com base na habilidade do usuário, siga a medalha obtida do aluno e a definição da medalha |
| **userSkills.skillLevel** | A partir de um interesse de habilidade, siga as habilidades do usuário do aluno e, em seguida, cada nível |
| **dados.relacionamentos.níveis** | Errado: as chaves de resposta não incluem segmentos |
| **levels.attributes.maxCredits** | Errado: `maxCredits` é um atributo para ler depois de resolver o nível |
| **níveisDeHabilidade** | Errado: o relacionamento em uma habilidade é chamado `levels` |

Uma vírgula significa “também incluir este caminho separado”. Um ponto significa “continuar ao longo desta relação”.

#### Inclui suporte para todas as 8 operações de habilidades

| # | Operação | Incluir aceito para | Expansões iniciais e profundas | Vínculo JSON a ser inspecionado |
| --- | --- | --- | --- | --- |
| 1 | GET /skills | Aluno e Administrador | `levels`; depois `levels.badge` | dados[].relacionamentos.níveis.dados[] |
| 2 | GET /skills/{id} | Aluno e Administrador | `levels`; depois `levels.badge` | dados.relacionamentos.níveis.dados[] |
| 3 | GET /skillInterest/search | Não aceito para nenhuma função | Não incluir; cada resultado tem somente `id`, `type` e `name` | data[].attributes.name |
| 4 | GET /users/{userId}/skillInterests | Aluno (eu) e administrador | `skill`, `userSkills`; depois `userSkills.skillLevel`, `skill.levels` | dados[].relações.habilidade.dados e userSkills.dados[] |
| 5 | POST /users/{userId}/skillInterest/{id} | Não aceito | Não incluir; a resposta de sucesso está vazia | Leia o resultado com a operação 4 |
| 6 | DELETE /users/{userId}/skillInterest/{id} | Não aceito | Não incluir; a resposta de sucesso está vazia | Leia o resultado com a operação 4 |
| 7 | GET /users/{userId}/userSkills | Aluno (eu) e administrador | `skill`, `skillLevel`, `learningObject`, `learnerBadge`; depois `skillLevel.badge`, `learnerBadge.badge` | dados[].relacionamentos.skillLevel.dados |
| 8 | GET /users/{userId}/userSkills/{id} | Aluno (eu) e administrador | Igual à operação 7 | data.relationship.skillLevel.data |

Na operação de pesquisa, um valor `include` é ignorado em vez de rejeitado. Não confie nele.

#### Exemplo de habilidade A: uma leitura de habilidade

```http
GET https://learningmanager.adobe.com/primeapi/v2/skills/41002
Authorization: Bearer <learner-or-admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

A resposta é a habilidade mostrada em [Identificadores e envelopes de recursos](#identifiers-and-resource-envelopes). Ler **data.type = skill** e **data.attributes.name**. Os níveis são listados somente como vínculo em **data.relationship.levels.data[]**, portanto, você ainda não pode ler seus créditos.

#### Exemplo de habilidade B: resolver os níveis

```http
GET https://learningmanager.adobe.com/primeapi/v2/skills/41002?include=levels
Authorization: Bearer <learner-or-admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "41002",
    "type": "skill",
    "attributes": {
      "name": "Data Visualization",
      "state": "Active"
    },
    "relationships": {
      "levels": {
        "data": [
          {"id": "41002_1", "type": "skillLevel"},
          {"id": "41002_2", "type": "skillLevel"}
        ]
      }
    }
  },
  "included": [
    {
      "id": "41002_1",
      "type": "skillLevel",
      "attributes": {
        "level": "1",
        "name": "Beginner",
        "maxCredits": 10
      },
      "relationships": {
        "skill": {"data": {"id": "41002", "type": "skill"}},
        "badge": {"data": {"id": "7701", "type": "badge"}}
      }
    },
    {
      "id": "41002_2",
      "type": "skillLevel",
      "attributes": {
        "level": "2",
        "name": "Proficient",
        "maxCredits": 25
      },
      "relationships": {
        "skill": {"data": {"id": "41002", "type": "skill"}}
      }
    }
  ]
}
```

Para cada entrada em **data.relationship.levels.data[]**, encontre a entrada `included` com **type = skillLevel** e a mesma **id** e, em seguida, leia `attributes.name` e `attributes.maxCredits`. O nível 2 não tem nenhuma relação `badge` porque nenhuma medalha está configurada para ele.

#### Exemplo de habilidade C: adicionar as medalhas configuradas

```http
GET https://learningmanager.adobe.com/primeapi/v2/skills/41002?include=levels,levels.badge
Authorization: Bearer <learner-or-admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

A resposta adiciona uma entrada com **tipo = emblema** e **id = 7701** a `included`, com atributos como `name`, `imageUrl` e `state`. Siga a cadeia **habilidade → níveis → medalha**, combinando (tipo, id) em cada etapa. Essa medalha é a medalha configurada do nível. Isso não significa que qualquer aluno o tenha ganho; o emblema ganho de um aluno é o relacionamento `learnerBadge` em uma habilidade do usuário.

#### Exemplo de habilidade do usuário: resolver o nível e o aprendizado

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/10234567/userSkills?page[offset]=0&page[limit]=10&include=skillLevel,skillLevel.skill,learningObject
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

1. Para cada entrada de **dados[]** (tipo `userSkill`), leia `attributes.pointsEarned` e `attributes.dateAchieved`.
2. Siga **relationship.skillLevel.data** para `skillLevel` em `included` e leia `maxCredits` para comparar o progresso.
3. Desse nível, siga **relationship.skill.data** para `skill` e leia `name`.
4. **relationship.learningObject.data** é uma matriz de `learningObject` vínculos. Diferentes tipos de aprendizado compartilham esse tipo, portanto, o prefixo de ID (`course:` ou `learningProgram:`) e o `attributes.loType` do recurso incluído informam o tipo de cada um.

#### Exemplo de interesse de habilidade: duas formas do mesmo relacionamento de habilidade

A relação `skill` em um interesse aponta para um recurso `skill` nos dois tipos de interesse, mas o recurso parece diferente:

| Tipo de juros | `relationships.skill.data.id` | O que `include=skill` retorna |
| --- | --- | --- |
| `ADMIN_DEFINED` | `"41002"` | A habilidade da conta, com `name`, `description`, `state` e `levels` |
| `INDUSTRY_ALIGNED` | `"external:903417"` | Uma habilidade somente com `name`; ela não tem níveis e não é uma habilidade da conta |

Faça a correspondência entre o vínculo por (tipo, ID) e verifique quais atributos estão presentes, em vez de assumir a forma definida pelo administrador. `userSkills` é retornado somente para interesses definidos pelo administrador.

#### Dados ausentes e inclusões sem suporte

- Uma resposta simples sem uma chave `included` é normal.
- Um nome de relação desconhecido retorna `MODEL_PATH_DOESNT_EXIST` (”O caminho do modelo não existe”). Um caminho com mais de sete segmentos retorna `TOO_LONG_MODEL_PATH` (”Caminho de modelo muito longo”).
- Qualquer solicitação com `include` está limitada a 10 registros por página.
- Se um recurso relacionado não puder ser carregado, a resposta ainda poderá ser bem-sucedida. Ele pode omitir essa vinculação ou mantê-la sem uma entrada `included` e adicionar uma entrada `meta.errors` (`FEW_RESOURCE_LOAD_FAILED`, “Falha ao carregar alguns recursos”). Compare cada vínculo com `included` antes de confiar nele.
- Um caminho de inclusão válido não concede permissões extras. Por exemplo, `include=user` ainda segue a função do chamador e as regras de privacidade.

## Campo de recurso e referência de relacionamento

Os modelos de recursos são os mesmos para os tokens do aluno e do administrador. Um campo listado no modelo ainda pode estar ausente de uma resposta específica, portanto, trate cada atributo como opcional. Nenhum desses campos pode ser alterado por meio das APIs de habilidade.

### Habilidade (`skill`)

| Atributo | Tipo | Disponível para | Descrição |
| --- | --- | --- | --- |
| `name` | cadeia de caracteres | Ambas | Nome da habilidade |
| `description` | cadeia de caracteres | Ambas | Descrição da habilidade; ausente quando a habilidade não tem descrição |
| `state` | cadeia de caracteres | Ambas | Estado atual da habilidade, incluindo Ativo, Retirado ou Excluído para definições mantidas. Verificar o estado retornado antes de oferecer uma habilidade para seleção |

| Relacionamento | Destino / descrição |
| --- | --- |
| `levels` | skillLevel[]: os níveis definidos para a habilidade |

### Nível de habilidade (`skillLevel`)

| Atributo | Tipo | Disponível para | Descrição |
| --- | --- | --- | --- |
| `level` | cadeia de caracteres | Ambas | O número de nível como uma cadeia de caracteres, por exemplo `"1"` |
| `name` | cadeia de caracteres | Ambas | Nome do nível de habilidade |
| `maxCredits` | número | Ambas | Créditos necessários para atingir o nível. Pode ser um valor decimal |
| `type` | cadeia de caracteres | Ambas | Listado na referência da API, mas não retornado no momento |

| Relacionamento | Destino / descrição |
| --- | --- |
| `skill` | habilidade: a habilidade à qual este nível pertence |
| `badge` | medalha: a medalha configurada para este nível, quando houver uma |

### Habilidade do usuário (`userSkill`)

| Atributo | Tipo | Disponível para | Descrição |
| --- | --- | --- | --- |
| `pointsEarned` | número | Ambas | Créditos de habilidade que o usuário ganhou para este nível. Não há pontos de gamificação |
| `dateCreated` | cadeia de caracteres | Ambas | Quando o registro de habilidade do usuário foi criado, no formato ISO 8601. A referência da API a descreve como uma “data de criação de interesse de habilidade”, mas ela pertence à habilidade do usuário |
| `dateAchieved` | cadeia de caracteres | Ambas | Quando o usuário atingiu o nível, no formato ISO 8601. Ausente quando o nível não foi atingido |

| Relacionamento | Destino / descrição |
| --- | --- |
| `skill` | habilidade: a habilidade |
| `skillLevel` | skillLevel: o nível que este registro rastreia |
| `user` | usuário: o usuário ao qual o registro pertence |
| `learningObject` | learningObject[]: cursos e programas de aprendizado mapeados para este nível de habilidade no qual o usuário está inscrito |
| `learnerBadge` | userBadge: a medalha que o usuário ganhou para este nível, quando há uma |

### Interesse de habilidade (`userSkillInterest`)

| Atributo | Tipo | Disponível para | Descrição |
| --- | --- | --- | --- |
| `dateCreated` | cadeia de caracteres | Ambas | Quando o interesse foi adicionado, no formato ISO 8601 |
| `externalSkillName` | cadeia de caracteres | Ambas | Nome da habilidade alinhada ao setor. Retornado apenas para `INDUSTRY_ALIGNED` interesses e nem sempre para tokens de administrador; use `include=skill` como fallback |
| `source` | cadeia de caracteres | Ambas | Como o interesse foi adicionado. Exiba-o como retornado; os valores permitidos não são publicados |

| Relacionamento | Destino / descrição |
| --- | --- |
| `skill` | habilidade: a habilidade de interesse (prefixo `external:` para habilidades alinhadas ao setor) |
| `user` | usuário: o aluno com interesse |
| `userSkills` | userSkill[]: as habilidades do usuário do aluno para esta habilidade. Somente interesses definidos pelo administrador; pode ficar vazio |

### Resultado da pesquisa de interesses de habilidade (`skillInterestSearchResult`)

| Atributo | Tipo | Disponível para | Descrição |
| --- | --- | --- | --- |
| `name` | cadeia de caracteres | Ambas | Nome da habilidade correspondente |

Este recurso não tem relações. Use seu `id` como o valor de caminho `{id}` quando adicionar o interesse.

### Notas de interpretação

- **Uma definição de habilidade não é um registro de aluno.** `GET /skills` lista as habilidades na conta para cada chamador, incluindo os alunos. Isso não mostra quais habilidades um aluno tem. Use `userSkills` para isso.
- **Progresso versus realização.** Compare `userSkill.pointsEarned` com o `maxCredits` do nível para mostrar o progresso. Um `dateAchieved` presente significa que o nível foi atingido.
- **Um interesse não é uma conquista.** Um interesse definido pelo administrador pode ter um relacionamento `userSkills` vazio, e um interesse alinhado ao setor nunca tem um.
- **Uma medalha configurada não é uma medalha obtida.** `skillLevel.badge` é a definição de medalha do nível. `userSkill.learnerBadge` é o prêmio ganho pelo aluno.
- **Definições retiradas e excluídas podem permanecer visíveis.** `GET /skills` não exclui esses estados por padrão. Use `filter.activeSkillsOnly=true` para seleção; uma definição legível não é necessariamente qualificada para um novo interesse.

## Ponto de Extremidade 1

**GET**

Liste as definições de habilidades na conta, com seus níveis mediante solicitação. Use-a para criar catálogos de habilidades, filtros e selecionadores de interesse.

| Contexto | Permissões | Taxa anunciada |
| --- | --- | --- |
| Aluno | aluno:read | 50 rpm |
| Administrador | administrador:read | Não publicado |

### Parâmetros

| Parâmetro | Localização / tipo | Obrigatório/padrão | Disponível para | Significado/valores permitidos |
| --- | --- | --- | --- | --- |
| `include` | consulta / string | Opcional | Ambas | Recursos relacionados para retornar, como `levels` e `levels.badge` |
| `page[offset]` | consulta / inteiro | Opcional; `0` | Ambas | Iniciando o índice dos registros a serem retornados |
| `page[limit]` | consulta / inteiro | Opcional; `10` | Ambas | Registros por página. A referência de API indica um máximo de 10; até 100 é aceito sem `include` |
| `sort` | consulta / string | Opcional; `name` | Ambas | Permitido: `name`, `-name` |
| `ids` | consulta/array | Opcional | Ambas | Até 10 IDs de habilidade. A paginação não é aplicada quando `ids` é enviado |
| `filter.excludeSkillInterest` | query / booleano | Opcional | Ambas | `true` deixa de fora habilidades que o **chamador** marcou como interesses |
| `filter.activeSkillsOnly` | query / booleano | Opcional; `false` | Ambas | `true` retorna apenas habilidades ativas, excluindo habilidades retiradas e excluídas |

### Comportamento e dependências

- Ambas as funções recebem as mesmas definições de habilidade da conta. Um token de aluno não se limita às próprias habilidades do aluno.
- **Habilidades retiradas e excluídas podem ser incluídas por padrão.** Envie `filter.activeSkillsOnly=true` quando oferecer habilidades para seleção. O filtro também se aplica quando você envia `ids`. Use o `state` retornado, não o nome, para determinar se uma habilidade está ativa.
- **Somente habilidades com pelo menos um nível são retornadas.**
- **Habilidades alinhadas ao setor não são retornadas.** Use `GET /skillInterest/search` com `INDUSTRY_ALIGNED` para localizá-los.
- **`filter.excludeSkillInterest=true`usa os próprios interesses do chamador.** Com um token de aluno, ele fornece “habilidades que ainda não escolhi”, o que é útil para um seletor de interesses. Com um token de administrador, ele usa os interesses do administrador, portanto, para criar um seletor para outro aluno, leia os interesses desse aluno e filtre a lista no seu aplicativo. Este filtro não é aplicado quando você envia `ids`.
- **`ids`:** IDs desconhecidas, IDs não numéricas, IDs de outra conta e habilidades sem níveis são deixadas de fora do resultado sem um erro. A resposta pode ser uma matriz vazia. Os resultados são classificados por nome.
- A referência da API menciona a classificação por pontuação de recomendação para alguns objetos de aprendizado. Isso não se aplica às habilidades; somente `name` e `-name` estão disponíveis.

**Êxito:** HTTP 200 com matriz `skill`, `links.self` e `links.next` quando a página está cheia. **Falhas típicas:** um tamanho de página acima do limite, mais de 10 IDs, um valor de classificação sem suporte, um caminho de inclusão inválido ou um token sem o escopo necessário.

### Resolver um erro de solicitação

1. Verifique o status e a mensagem da resposta e siga as etapas correspondentes em [Solucionar erros](#troubleshoot-errors).
2. Se uma habilidade esperada estiver ausente, peça ao **Administrador** para verificar a habilidade na página **Habilidades**: confirme se ela existe nesta conta, se tem pelo menos um nível e se está na guia **Retirado**.
3. Nenhuma alteração de autor é necessária para listar definições de habilidade.

### Exemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/skills?page[offset]=0&page[limit]=10&sort=name&filter.activeSkillsOnly=true&include=levels
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/skills?ids=41002,41017&filter.activeSkillsOnly=false
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Resposta de exemplo (encurtada)**

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/skills?page[offset]=0&page[limit]=2&sort=name",
    "next": "https://learningmanager.adobe.com/primeapi/v2/skills?page[offset]=2&page[limit]=2&sort=name"
  },
  "data": [
    {
      "id": "41002",
      "type": "skill",
      "attributes": {"name": "Data Visualization", "state": "Active"},
      "relationships": {"levels": {"data": [{"id": "41002_1", "type": "skillLevel"}]}}
    },
    {
      "id": "41017",
      "type": "skill",
      "attributes": {"name": "Negotiation", "state": "Retired"},
      "relationships": {"levels": {"data": [{"id": "41017_1", "type": "skillLevel"}]}}
    }
  ]
}
```

## Ponto de Extremidade 2

**GET /skills/{id}**

Leia uma definição de habilidade. Adicione `include=levels` para ler os nomes de nível, créditos e medalhas configuradas.

| Contexto | Permissões | Taxa anunciada |
| --- | --- | --- |
| Aluno | aluno:read | 20 rpm |
| Administrador | administrador:read | Não publicado |

### Parâmetros

| Parâmetro | Localização / tipo | Obrigatório/padrão | Disponível para | Significado/valores permitidos |
| --- | --- | --- | --- | --- |
| `id` | caminho / string | Obrigatório | Ambas | A ID da habilidade, por exemplo `41002` |
| `include` | consulta / string | Opcional | Ambas | Recursos relacionados para retornar, como `levels` e `levels.badge` |

### Comportamento e dependências

- Esta operação não tem filtro somente ativo e pode retornar definições retidas retiradas ou excluídas. Marque `state` antes de oferecer uma habilidade retornada para seleção.
- Uma ID desconhecida, uma ID de outra conta, uma ID não numérica ou uma habilidade sem níveis retorna HTTP 400 com `code` `OBJECT_DOESNT_EXIST` (”O objeto não existe”). Ele não retorna 404 ou um `data` vazio.
- Use a ID numérica básica. Habilidades alinhadas ao setor (`external:` IDs) não são habilidades de conta e não podem ser lidas com esta operação.

**Êxito:** HTTP 200 com um recurso `skill` e `included` quando solicitado.

### Resolver um erro de solicitação

1. Para `OBJECT_DOESNT_EXIST`, copie a ID de uma resposta `GET /skills` para a mesma conta regional e tente novamente.
2. Peça ao **Administrador** para confirmar na página **Habilidades** que a habilidade existe, tem pelo menos um nível e não foi excluída.
3. Para outros erros, siga [Solucionar problemas](#troubleshoot-errors).

### Exemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/skills/41002?include=levels,levels.badge
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Consulte [Exemplo de habilidade B](#skill-example-b-resolve-the-levels) para obter uma resposta de amostra.

## Ponto de Extremidade 3

**GET /skillInterest/search**

Pesquise habilidades ativas por nome, para que um aluno possa escolher habilidades para adicionar como interesses.

| Contexto | Permissões | Taxa anunciada |
| --- | --- | --- |
| Aluno | aluno:read | 15 rpm |
| Administrador | administrador:read | Não publicado |

### Parâmetros

| Parâmetro | Localização / tipo | Obrigatório/padrão | Disponível para | Significado/valores permitidos |
| --- | --- | --- | --- | --- |
| `filter.skillInterestTypes` | consulta / string | Obrigatório | Ambas | Permitido: `ADMIN_DEFINED`, `INDUSTRY_ALIGNED` |
| `nameStartsWith` | consulta / string | Opcional | Ambas | Texto a ser pesquisado nos nomes de habilidade |
| `page[cursor]` | consulta / string | Opcional | Ambas | Cursor da página anterior `links.next` |
| `page[limit]` | consulta / inteiro | Opcional; `10` | Ambas | Registros por página. Use 10 ou menos |

### Comportamento e dependências

- Apenas habilidades **ativas** são retornadas para os dois tipos de juros. Habilidades retiradas não aparecem.
- `ADMIN_DEFINED` pesquisa as habilidades da conta. O `INDUSTRY_ALIGNED` pesquisa a lista de habilidades do setor e requer que as habilidades alinhadas ao setor estejam habilitadas para a conta; caso contrário, a solicitação retornará HTTP 400 com “Habilidades alinhadas ao setor não estão habilitadas para esta conta. Entre em contato com o administrador.” (escrito como retornado).
- A referência de API descreve a correspondência como nomes que contêm o texto, enquanto o parâmetro é denominado `nameStartsWith`. A correspondência é executada pelo serviço de pesquisa, portanto, teste com seus próprios nomes de habilidade e envie sempre pelo menos alguns caracteres, em vez de depender dos resultados de uma pesquisa vazia.
- Os resultados têm somente `id`, `type` (`skillInterestSearchResult`) e `name`. Não há parâmetro `include`.
- Continuar com `links.next`. Um link `next` é retornado somente quando o serviço de pesquisa relata outra página. O cursor está opaco.
- Para `ADMIN_DEFINED` resultados, `id` é a ID de habilidade da conta. Para `INDUSTRY_ALIGNED` resultados, passe o `id` retornado para a operação de adição exatamente como retornado e confirme o formato em sua conta de teste antes de compilar nele.

**Êxito:** HTTP 200 com uma matriz `skillInterestSearchResult`, que pode estar vazia. **Falhas típicas:** tipo de interesse ausente ou digitado incorretamente, habilidades alinhadas ao setor não habilitadas ou um token sem o escopo necessário.

### Resolver um erro de solicitação

1. Para “Parâmetro Ausente” ou `FIELD_TYPE_INCORRECT`, envie `filter.skillInterestTypes=ADMIN_DEFINED` ou `INDUSTRY_ALIGNED` em maiúsculas.
2. Para a mensagem alinhada ao setor, peça ao **Administrador** para confirmar se as habilidades alinhadas ao setor estão habilitadas para a conta. Use `ADMIN_DEFINED` até que estejam.
3. Se uma habilidade definida pelo administrador não for encontrada, peça ao **Administrador** para verificar se ela está ativa na página **Habilidades**.

### Exemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/skillInterest/search?filter.skillInterestTypes=ADMIN_DEFINED&nameStartsWith=Data&page[limit]=10
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Exemplo de resposta**

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/skillInterest/search?filter.skillInterestTypes=ADMIN_DEFINED&nameStartsWith=Data&page[limit]=10"
  },
  "data": [
    {"id": "41002", "type": "skillInterestSearchResult", "attributes": {"name": "Data Visualization"}},
    {"id": "41055", "type": "skillInterestSearchResult", "attributes": {"name": "Data Governance"}}
  ]
}
```

## Ponto de Extremidade 4

**GET /users/{userId}/skillInterests**

Liste as habilidades que um usuário escolheu como interesses, para um tipo de interesse por vez.

| Contexto | Permissões | Taxa anunciada |
| --- | --- | --- |
| Aluno | aluno:read | 15 rpm |
| Administrador | administrador:read | Não publicado |

### Parâmetros

| Parâmetro | Localização / tipo | Obrigatório/padrão | Disponível para | Significado/valores permitidos |
| --- | --- | --- | --- | --- |
| `userId` | caminho / string | Obrigatório | Ambas | O usuário cujos interesses você deseja. Os alunos devem usar sua própria ID |
| `filter.skillInterestTypes` | consulta / string | Obrigatório | Ambas | Permitido: `ADMIN_DEFINED`, `INDUSTRY_ALIGNED` |
| `include` | consulta / string | Opcional | Ambas | Recursos relacionados, como `skill`, `userSkills` e `userSkills.skillLevel` |
| `page[offset]` | consulta / inteiro | Opcional; `0` | Ambas | Iniciando o índice dos registros a serem retornados |
| `page[limit]` | consulta / inteiro | Opcional; `10` | Ambas | Registros por página. A referência de API indica um máximo de 10; até 100 é aceito sem `include` |
| `sort` | consulta / string | Opcional; `dateCreated` | Ambas | Permitido: `dateCreated` (mais antigo primeiro), `-dateCreated` (mais novo primeiro) |

### Comportamento e dependências

- **Um tipo por solicitação.** Interesses definidos pelo administrador e alinhados ao setor nunca são mistos. Para mostrar ambos, envie duas solicitações.
- O tipo `INDUSTRY_ALIGNED` requer que habilidades alinhadas ao setor estejam habilitadas para a conta. Essa verificação acontece antes de qualquer outra verificação, portanto a solicitação falha mesmo para um aluno lendo seus próprios interesses.
- **Os tokens do aluno são somente ele mesmo.** Outra ID de usuário retorna `USER_MISMATCH` (”Incompatibilidade de usuário”).
- **Tokens de administrador:** uma ID de usuário desconhecida ou inativa não é relatada como um erro; a resposta é uma matriz vazia. Confirme o usuário com as APIs de usuário quando um resultado vazio for inesperado.
- O registro `id` é a ID da habilidade. `relationships.skill.data.id` é a ID de habilidade da conta para interesses definidos pelo administrador e `external:<number>` para interesses alinhados ao setor.
- Os interesses em habilidades aposentadas ainda são devolvidos. Verifique o `state` da habilidade com `include=skill` se precisar ocultá-los.
- `userSkills` vincula as habilidades do usuário do aluno para a mesma habilidade. É retornado apenas para interesses definidos pelo administrador e pode ficar vazio quando o aluno ainda não tiver progresso.
- `externalSkillName` é retornado para interesses alinhados ao setor nas respostas do aluno, mas pode estar ausente nas respostas do administrador. Use `include=skill` e leia o `name` da habilidade incluída como fallback.
- A referência da API menciona a classificação por pontuação de recomendação para alguns objetos de aprendizado. Isso não se aplica ao caso vertente.

**Êxito:** HTTP 200 com uma matriz `userSkillInterest`, que pode estar vazia. **Falhas típicas:** tipo de interesse ausente, habilidades alinhadas ao setor não habilitadas, ID de outro usuário com um token de aluno, tamanho de página ou erros de inclusão.

### Resolver um erro de solicitação

1. Para “Parâmetro Ausente” ou `FIELD_TYPE_INCORRECT`, adicione `filter.skillInterestTypes=ADMIN_DEFINED` ou `INDUSTRY_ALIGNED`.
2. Para `USER_MISMATCH`, chame `GET /user` com o mesmo token de aluno e use essa ID.
3. Para a mensagem alinhada ao setor, peça ao **Administrador** para confirmar se as habilidades alinhadas ao setor estão habilitadas para a conta.
4. Para obter um resultado de administrador inesperadamente vazio, peça ao **Administrador** para confirmar o usuário em **Usuários** e se o aluno adicionou interesses desse tipo.

### Exemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/10234567/skillInterests?filter.skillInterestTypes=ADMIN_DEFINED&page[offset]=0&page[limit]=10&sort=-dateCreated&include=skill,userSkills
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/10234567/skillInterests?filter.skillInterestTypes=INDUSTRY_ALIGNED&page[limit]=10&include=skill
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Exemplo de resposta (definida pelo administrador, reduzida)**

```json
{
  "data": [
    {
      "id": "41002",
      "type": "userSkillInterest",
      "attributes": {
        "dateCreated": "2026-03-04T09:15:00.000Z"
      },
      "relationships": {
        "skill": {"data": {"id": "41002", "type": "skill"}},
        "user": {"data": {"id": "10234567", "type": "user"}},
        "userSkills": {"data": [{"id": "10234567_41002_1", "type": "userSkill"}]}
      }
    }
  ],
  "included": [
    {
      "id": "41002",
      "type": "skill",
      "attributes": {"name": "Data Visualization", "state": "Active"}
    },
    {
      "id": "10234567_41002_1",
      "type": "userSkill",
      "attributes": {"pointsEarned": 4, "dateCreated": "2026-02-11T08:00:00.000Z"}
    }
  ]
}
```

**Exemplo de resposta (alinhado ao setor, encurtado)**

```json
{
  "data": [
    {
      "id": "903417",
      "type": "userSkillInterest",
      "attributes": {
        "dateCreated": "2026-05-20T14:02:11.000Z",
        "externalSkillName": "Cloud Security"
      },
      "relationships": {
        "skill": {"data": {"id": "external:903417", "type": "skill"}},
        "user": {"data": {"id": "10234567", "type": "user"}}
      }
    }
  ]
}
```

## Ponto de Extremidade 5

**POST /users/{userId}/skillInterest/{id}**

Adicione uma habilidade aos interesses de um usuário. Os alunos podem adicionar interesses para si próprios; os administradores podem adicioná-los para um usuário na conta.

| Contexto | Permissões | Taxa anunciada |
| --- | --- | --- |
| Aluno | aluno:write | 15 rpm |
| Administrador | administrador:write | Não publicado |

### Parâmetros

| Parâmetro | Localização / tipo | Obrigatório/padrão | Disponível para | Significado/valores permitidos |
| --- | --- | --- | --- | --- |
| `userId` | caminho / string | Obrigatório | Ambas | O usuário para o qual adicionar o interesse. Os alunos devem usar sua própria ID |
| `id` | caminho / string | Obrigatório | Ambas | A ID de habilidade numérica sem um prefixo `external:` |
| `filter.skillInterestTypes` | consulta / string | Obrigatório | Ambas | Permitido: `ADMIN_DEFINED`, `INDUSTRY_ALIGNED`. Deve corresponder ao tipo de habilidade em `id` |

**Corpo da solicitação: nenhum.** Esse POST usa valores de caminho e um parâmetro de consulta. Não envie um corpo JSON.

### Ordem de validação

As verificações abaixo são executadas nessa ordem. O primeiro que falhar determina o erro.

1. **Parâmetro de consulta necessário:** um `filter.skillInterestTypes` ausente retorna “Parâmetro Ausente”.
2. **Permissões e valores permitidos:** um token sem o escopo necessário retorna `UNAUTHORIZED_ACCESS` (HTTP 401). Um tipo de interesse que não é um dos valores permitidos retorna `FIELD_TYPE_INCORRECT`.
3. **Habilidades alinhadas ao setor habilitadas:** somente para `INDUSTRY_ALIGNED`. Erro: “As habilidades alinhadas ao setor não estão habilitadas para esta conta. Entre em contato com o administrador.”
4. **Verificação automática do aluno:** um token de aluno com outra ID de usuário retorna `USER_MISMATCH`.
5. **Já adicionado:** “Este interesse de habilidade já foi adicionado para o usuário”.
6. **A habilidade existe:** “ID de habilidade inválida” quando a ID não é uma habilidade na conta (definida pelo administrador) ou na lista de habilidades do setor (alinhada ao setor).
7. **Processamento:** se não for possível salvar o interesse, a resposta será “O usuário não tem permissão para adicionar interesses de habilidade”, “Há um erro interno ao registrar os interesses de habilidade para o usuário fornecido”, “Este interesse de habilidade não é adicionado para o usuário” ou HTTP 401 com “O usuário não está autorizado a registrar os interesses de habilidade” (escrito como retornado).

Todos esses erros retornam HTTP 400, exceto os erros de permissão que retornam HTTP 401.

### Comportamento e dependências

- **Habilidades definidas pelo administrador retiradas e excluídas não podem ser adicionadas como novos interesses.** A solicitação foi rejeitada com HTTP 400. Escolha IDs ativas de `GET /skillInterest/search` ou `GET /skills?filter.activeSkillsOnly=true`.
- Use o mesmo tipo de interesse usado para localizar a habilidade. Uma ID de habilidade definida pelo administrador enviada com `INDUSTRY_ALIGNED` é verificada na lista de habilidades do setor e pode falhar ou referir-se a uma habilidade diferente.
- A API não confirma separadamente se um usuário de destino do administrador existe e está ativo. Confirme o usuário com as APIs de usuário antes de adicionar interesses a ele.
- Não há chave de prevenção de duplicação e a solicitação não é idempotente: enviá-la novamente após o sucesso retorna “já adicionado”.

**Êxito:** HTTP 200 com um **corpo vazio**. A resposta não contém o novo interesse.

### Adicionar interesse a um aluno em teste

**Antes de testar:**

- **Função e permissão:** selecione **Aluno** com um token de aluno:write para a ID do próprio aluno ou **Administrador** com um token de administrador:write.
- **IDs para substituir:** substitua `10234567` pela ID de usuário do aluno de teste (de `GET /user` para um token de aluno) e `41002` por uma ID de habilidade ativa de `GET /skillInterest/search`.
- **Pré-requisitos:** a habilidade está ativa na conta, o aluno ainda não tem esse interesse e, para `INDUSTRY_ALIGNED`, o administrador confirmou que as habilidades alinhadas ao setor estão habilitadas.

As IDs de exemplo são espaços reservados e não funcionarão em sua conta como estão escritas.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/10234567/skillInterest/41002?filter.skillInterestTypes=ADMIN_DEFINED
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Nenhum corpo de solicitação.

**Confirme o resultado:** chame `GET /users/10234567/skillInterests?filter.skillInterestTypes=ADMIN_DEFINED&sort=-dateCreated&page[limit]=10` e verifique se há uma entrada cujo `id` seja `41002`. Para um interesse alinhado ao setor, use `filter.skillInterestTypes=INDUSTRY_ALIGNED` e procure `relationships.skill.data.id` `external:<id>`.

### Resolver um erro de solicitação

1. Para “já adicionado”, leia os interesses do aluno; o interesse já está presente e nenhuma alteração é necessária.
2. Para “ID de habilidade inválida”, copie a ID de `GET /skillInterest/search` usando o mesmo tipo de interesse. Peça ao **Administrador** para confirmar se a habilidade definida pelo administrador existe nesta conta.
3. Para `USER_MISMATCH`, use a ID do próprio aluno de `GET /user`.
4. Para a mensagem alinhada ao setor, peça ao **Administrador** para confirmar se as habilidades alinhadas ao setor estão habilitadas para a conta.
5. Para HTTP 400 com o título “FORBIDDEN” e `source.info` “O usuário não tem permissão para adicionar interesses de habilidade”, peça ao **Administrador** para verificar se a opção Explorar habilidades está habilitada para a seleção de interesses do aluno. Para a mensagem de processamento HTTP 401, peça ao **Administrador de Integração** para verificar as permissões do aplicativo.
6. Para HTTP 400 com o título “Ocorreu um erro interno” e `source.info` “Este interesse de habilidade não foi adicionado para o usuário”, verifique se a habilidade definida pelo administrador selecionada está ativa; não repita uma habilidade retirada ou excluída inalterada. Para outras falhas de processamento, leia os interesses do aluno antes de decidir se deseja tentar novamente.

## Ponto de Extremidade 6

**DELETE /users/{userId}/skillInterest/{id}**

Remover uma habilidade dos interesses de um usuário.

| Contexto | Permissões | Taxa anunciada |
| --- | --- | --- |
| Aluno | aluno:write | 15 rpm |
| Administrador | administrador:write | Não publicado |

### Parâmetros

| Parâmetro | Localização / tipo | Obrigatório/padrão | Disponível para | Significado/valores permitidos |
| --- | --- | --- | --- | --- |
| `userId` | caminho / string | Obrigatório | Ambas | O usuário do qual remover o interesse. Os alunos devem usar sua própria ID |
| `id` | caminho / string | Obrigatório | Ambas | A ID de habilidade numérica sem um prefixo `external:` |
| `filter.skillInterestTypes` | consulta / string | Obrigatório | Ambas | Permitido: `ADMIN_DEFINED`, `INDUSTRY_ALIGNED` |

**Corpo da solicitação: nenhum.**

### Ordem de validação

1. `filter.skillInterestTypes` Ausente: “Parâmetro Ausente”.
2. Permissões e valores permitidos: `UNAUTHORIZED_ACCESS` (HTTP 401) ou `FIELD_TYPE_INCORRECT`.
3. Habilidades alinhadas ao setor habilitadas (`INDUSTRY_ALIGNED` somente).
4. Verificação automática do aluno: `USER_MISMATCH`.
5. Interesse presente: “Esse interesse de habilidade não é adicionado para o usuário” quando ele não tem esse interesse.
6. A habilidade existe: “ID de habilidade inválida”.

### Comportamento e dependências

- Remover um interesse não altera as habilidades do usuário, créditos, medalhas ou inscrições do aluno.
- O **HTTP 200 com um corpo vazio é retornado após a aprovação nas verificações, mesmo que a remoção não tenha sido concluída posteriormente.** Sempre confirme o resultado com uma leitura.
- Enviar a solicitação novamente após uma remoção bem-sucedida retorna “Esse interesse de habilidade não é adicionado para o usuário”.

### Remover um interesse de um aluno de teste

**Antes de testar:** use as mesmas regras de função, permissões e ID que a operação de adição. Substitua `10234567` pela ID do aluno de teste e `41002` por uma ID de interesse de `GET /users/{userId}/skillInterests`.

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/users/10234567/skillInterest/41002?filter.skillInterestTypes=ADMIN_DEFINED
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Nenhum corpo de solicitação.

**Confirme o resultado:** leia os interesses do aluno com o mesmo tipo de interesse e verifique se `41002` não está mais listado. Se ainda estiver listado, aguarde um pouco e leia novamente antes de repetir o DELETE.

### Resolver um erro de solicitação

1. Para “Esse interesse de habilidade não é adicionado para o usuário”, leia os interesses do aluno. Os juros não estão presentes, portanto, nenhuma alteração é necessária. Verifique também se você usou o tipo de juros correto.
2. Para “ID da habilidade inválida”, copie a ID da lista de interesses do aluno.
3. Para `USER_MISMATCH` ou a mensagem alinhada ao setor, siga as mesmas etapas da operação de adição.

## Ponto de Extremidade 7

**GET /users/{userId}/userSkills**

Liste os registros de habilidade de um usuário, um por nível de habilidade, com os créditos obtidos e as datas de conquista.

| Contexto | Permissões | Taxa anunciada |
| --- | --- | --- |
| Aluno | aluno:read | 20 rpm |
| Administrador | administrador:read | Não publicado |

### Parâmetros

| Parâmetro | Localização / tipo | Obrigatório/padrão | Disponível para | Significado/valores permitidos |
| --- | --- | --- | --- | --- |
| `userId` | caminho / string | Obrigatório | Ambas | O usuário cujas habilidades você deseja. Os alunos devem usar sua própria ID |
| `include` | consulta / string | Opcional | Ambas | Recursos relacionados, como `skill`, `skillLevel`, `learningObject` e `learnerBadge` |
| `page[offset]` | consulta / inteiro | Opcional; `0` | Ambas | Iniciando o índice dos registros a serem retornados |
| `page[limit]` | consulta / inteiro | Opcional; `10` | Ambas | Registros por página. A referência de API indica um máximo de 10; até 100 é aceito sem `include` |
| `sort` | consulta / string | Opcional; `dateAchieved` | Ambas | Permitido: `dateAchieved` (mais antigo primeiro), `-dateAchieved` (mais novo primeiro) |
| `ids` | consulta/array | Opcional | Ambas | Até 10 IDs de habilidade do usuário que pertencem ao usuário do caminho. A paginação não é aplicada quando `ids` é enviado |
| `restrictPageLimitIncludes` | query / booleano | Opcional; `false` | Ambas | Não tem efeito. Deixar desmarcado |

### Comportamento e dependências

- **Os tokens do aluno são somente ele mesmo.** Outra ID de usuário retorna `USER_MISMATCH` (”Incompatibilidade de usuário”).
- **Cada ID em `ids` deve começar com a ID de usuário de caminho**, para ambas as funções. Caso contrário, a solicitação retornará `INCORRECT_FIELD_VALUE` com “Algumas das IDs não pertencem ao usuário.” As IDs que têm o usuário direito, mas não existem, são deixadas de fora sem um erro.
- **Um registro por nível de habilidade.** Um usuário ainda pode ter um registro de nível sem créditos ou data de conquista. Os registros sem `dateAchieved` são listados após os registros datados.
- **Tokens de administrador:** uma solicitação de lista de administradores para um usuário que não está na conta pode retornar `OBJECT_DOESNT_EXIST`. As solicitações com `ids` não verificam o usuário.
- A referência da API menciona a classificação por pontuação de recomendação para alguns objetos de aprendizado. Isso não se aplica ao caso vertente.

**Êxito:** HTTP 200 com uma matriz `userSkill`, que pode estar vazia para um usuário sem habilidades. **Falhas típicas:** outra ID de usuário com um token de aluno, IDs que pertencem a um usuário diferente, mais de 10 IDs, tamanho de página ou erros de inclusão.

### Resolver um erro de solicitação

1. Para `USER_MISMATCH`, chame `GET /user` com o token do aluno e use essa ID.
2. Para “Algumas das IDs não pertencem ao usuário”, copie as IDs da resposta da própria lista deste usuário.
3. Se as habilidades esperadas estiverem ausentes, peça ao **Administrador** para verificar se a habilidade está atribuída ao aluno ou mapeada para o aprendizado no qual o aluno está inscrito e peça ao **Autor** para verificar **Configurações > Habilidades do curso** no curso.

### Exemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/10234567/userSkills?page[offset]=0&page[limit]=10&sort=-dateAchieved&include=skill,skillLevel
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/10234567/userSkills?ids=10234567_41002_1,10234567_41002_2
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Resposta de exemplo (encurtada)**

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/users/10234567/userSkills?page[offset]=0&page[limit]=10&sort=-dateAchieved&include=skill,skillLevel"
  },
  "data": [
    {
      "id": "10234567_41002_1",
      "type": "userSkill",
      "attributes": {
        "pointsEarned": 10,
        "dateCreated": "2026-02-11T08:00:00.000Z",
        "dateAchieved": "2026-04-02T16:45:10.000Z"
      },
      "relationships": {
        "skill": {"data": {"id": "41002", "type": "skill"}},
        "skillLevel": {"data": {"id": "41002_1", "type": "skillLevel"}},
        "user": {"data": {"id": "10234567", "type": "user"}},
        "learningObject": {"data": [{"id": "course:5503321", "type": "learningObject"}]}
      }
    },
    {
      "id": "10234567_41002_2",
      "type": "userSkill",
      "attributes": {
        "pointsEarned": 6.5,
        "dateCreated": "2026-04-02T16:45:10.000Z"
      },
      "relationships": {
        "skill": {"data": {"id": "41002", "type": "skill"}},
        "skillLevel": {"data": {"id": "41002_2", "type": "skillLevel"}},
        "user": {"data": {"id": "10234567", "type": "user"}},
        "learningObject": {"data": [{"id": "learningProgram:88012", "type": "learningObject"}]}
      }
    }
  ],
  "included": [
    {"id": "41002", "type": "skill", "attributes": {"name": "Data Visualization", "state": "Active"}},
    {"id": "41002_1", "type": "skillLevel", "attributes": {"level": "1", "name": "Beginner", "maxCredits": 10}},
    {"id": "41002_2", "type": "skillLevel", "attributes": {"level": "2", "name": "Proficient", "maxCredits": 25}}
  ]
}
```

O primeiro registro tem um `dateAchieved`, portanto, o nível 1 foi atingido. O segundo recebeu 6,5 dos 25 créditos necessários para o nível 2 e não tem `dateAchieved`, portanto, está em andamento.

## Ponto de Extremidade 8

**GET /users/{userId}/userSkills/{id}**

Leia um registro de habilidades do usuário.

| Contexto | Permissões | Taxa anunciada |
| --- | --- | --- |
| Aluno | aluno:read | 15 rpm |
| Administrador | administrador:read | Não publicado |

### Parâmetros

| Parâmetro | Localização / tipo | Obrigatório/padrão | Disponível para | Significado/valores permitidos |
| --- | --- | --- | --- | --- |
| `userId` | caminho / string | Obrigatório | Ambas | O usuário ao qual o registro pertence. Os alunos devem usar sua própria ID |
| `id` | caminho / string | Obrigatório | Ambas | A ID de habilidade do usuário, por exemplo `10234567_41002_1` |
| `include` | consulta / string | Opcional | Ambas | Recursos relacionados, como `skill`, `skillLevel`, `learningObject` e `learnerBadge` |

### Comportamento e dependências

- A primeira parte de `id` deve ser o caminho `userId`. Caso contrário, a solicitação retornará `USER_MISMATCH`, para tokens de administrador também.
- Os tokens do aluno podem ler apenas seus próprios registros. A ID de outro usuário retorna `USER_MISMATCH`.
- Uma ID bem formada que não existe para este usuário retorna HTTP 400 com `code` `OBJECT_DOESNT_EXIST`.
- Copiar a ID de uma resposta de lista. Não o crie a partir de IDs de habilidade e nível, a menos que tenha confirmado que o registro existe.

**Êxito:** HTTP 200 com um recurso `userSkill` e `included` quando solicitado.

### Resolver um erro de solicitação

1. Para `USER_MISMATCH`, verifique se a ID começa com a mesma ID de usuário do caminho e, para um token de aluno, se é a ID do chamador de `GET /user`.
2. Para `OBJECT_DOESNT_EXIST`, liste as habilidades do usuário e copie uma ID existente.
3. Se o aluno tiver este nível, peça ao **Administrador** para verificar a atribuição de habilidades do aluno e ao **Autor** para verificar os créditos atribuídos ao aprendizado relacionado.

### Exemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/10234567/userSkills/10234567_41002_1?include=skillLevel,skillLevel.badge,learnerBadge
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Quando o aluno obteve a medalha de nível, `data.relationships.learnerBadge.data` vincula uma `userBadge`. Leia-o por `included` e mantenha sua ID exatamente como retornada. `skillLevel.badge` retorna a definição de medalha configurada, que existe independentemente de o aluno tê-la obtido ou não.

## Solução de problemas de erros

Verifique o status da resposta e os detalhes do erro. Os erros retornam um objeto JSON com `status`, `title` e geralmente `source.info`. Somente `OBJECT_DOESNT_EXIST` também define `code`. As respostas provenientes de um gateway na frente da API podem ter um corpo diferente ou nenhum JSON.

A API retorna HTTP 400 para cada erro, exceto problemas de permissão e de logon, que retornam HTTP 401. Status como 403, 404, 405, 406, 415, 429 e 5xx vêm do gateway.

**Importante:** uma resposta 400 descreve um problema com a solicitação ou os dados. Enviar novamente sem alterações retorna o mesmo resultado. Corrija a solicitação primeiro e, para POST ou DELETE, leia os interesses do aluno antes de tentar novamente.

### Problema de permissão ou token de acesso (`UNAUTHORIZED_ACCESS`, HTTP 401)

1. Verifique se a solicitação envia `Authorization: Bearer <access-token>`, se o token não expirou e se ele foi emitido para a conta e a região que você está chamando.
2. Verifique a tabela de permissões do ponto de extremidade. Um token de aluno não pode chamar uma operação com permissões de administrador, e um token de administrador não pode chamá-lo com permissões de aluno. Um token que recebeu apenas escopos de leitura não pode adicionar ou remover interesses.
3. Peça ao **Administrador de Integração** para abrir **Aplicativos**, selecionar o aplicativo e confirmar os escopos de aluno ou administrador. Peça ao **Administrador** para confirmar que a pessoa que autorizou o aplicativo tem a função necessária e uma conta ativa.
4. Ligue para `GET /user` com o token para confirmar quem está conectado. Nenhuma alteração de autor é necessária.

### Tipo de juros necessário ausente (parâmetro ausente)

1. Adicione `filter.skillInterestTypes=ADMIN_DEFINED` ou `filter.skillInterestTypes=INDUSTRY_ALIGNED`. É obrigatório nas operações de pesquisa, lista de interesses, adição e remoção. O nome do parâmetro aparece em `source.info`.
2. Nenhuma alteração na interface do administrador ou autor é necessária.

### Um valor não é um dos valores permitidos (`FIELD_TYPE_INCORRECT`)

1. Leia `source.info`, que mostra o parâmetro e os valores enviados.
2. Use os valores permitidos da tabela de ponto de extremidade exatamente, no mesmo uso de maiúsculas e minúsculas: `ADMIN_DEFINED` e `INDUSTRY_ALIGNED` para tipos de juros e `name`/`-name`, `dateCreated`/`-dateCreated` ou `dateAchieved`/`-dateAchieved` para classificação.
3. Nenhuma alteração na interface pode habilitar um valor que não esteja listado.

### Habilidades alinhadas ao setor não estão habilitadas (”habilidades alinhadas ao setor não estão habilitadas para esta conta...”)

1. Use o `ADMIN_DEFINED` por enquanto ou oculte a opção alinhada ao setor no seu aplicativo.
2. Peça ao **administrador** para confirmar se as habilidades alinhadas ao setor estão habilitadas para a conta. Caso necessário, o administrador pode entrar em contato com o suporte da Adobe Learning Manager.
3. Tente a solicitação novamente depois que o administrador confirmar a alteração. O modelo de conta da referência de API também lista `enableExternalSkills`, o que pode ajudar seu aplicativo a decidir se deseja mostrar a opção.

### O usuário não corresponde (`USER_MISMATCH`)

1. Para um token de aluno, chame `GET /user` e use essa ID no caminho. As solicitações do aluno por interesses e habilidades do usuário são somente si mesmas.
2. Para `GET /users/{userId}/userSkills/{id}`, verifique se a ID começa com a mesma ID de usuário do caminho, para ambas as funções.
3. Peça ao **Administrador** para confirmar o aluno pretendido em **Usuários**. Nenhuma alteração de autor é necessária.

### Algumas IDs não pertencem ao usuário (`INCORRECT_FIELD_VALUE`)

1. Copiar IDs de habilidade do usuário da resposta da lista do mesmo usuário. Cada um deve começar com a ID do usuário do caminho.
2. Remova as IDs de outros usuários e envie a solicitação novamente. Nenhuma alteração de interface é necessária.

### O registro está indisponível (`OBJECT_DOESNT_EXIST`, HTTP 400)

1. Verifique o host e a conta regionais e copie a ID de uma resposta de lista autorizada. Um registro ausente retorna HTTP 400, não 404.
2. Para obter uma habilidade, peça ao **Administrador** para confirmar na página **Habilidades** que ela existe nesta conta, tem pelo menos um nível e não foi excluída.
3. Para uma habilidade do usuário, liste as habilidades do usuário e verifique se o registro existe. Para uma solicitação de lista de administradores, peça ao **Administrador** para confirmar o usuário em **Usuários**.

### A habilidade não é válida (”id de habilidade inválida”)

1. Use a ID numérica básica e o mesmo tipo de interesse usado para localizar a habilidade. Não enviar o prefixo `external:`.
2. Copie a ID de `GET /skillInterest/search` para um suplemento ou da lista de interesses do aluno para uma remoção.
3. Peça ao **Administrador** para confirmar se existe uma habilidade definida pelo administrador nesta conta. Uma ID não numérica também pode retornar “Erro genérico. Verifique sua entrada.”; corrija a ID em vez de tentar novamente.

### O interesse já existe ou não está presente

1. “Esse interesse de habilidade já foi adicionado para o usuário” significa que a adição não é necessária. “Este interesse de habilidade não é adicionado para o usuário” em uma remoção significa que o interesse não está lá ou você usou um tipo de interesse diferente.
2. Leia os interesses do aluno com cada tipo de interesse para confirmar o estado atual.
3. Nenhuma alteração de interface é necessária.

### O interesse não pôde ser salvo (”o usuário não tem permissão para adicionar interesses de habilidade”, “há um erro interno ao registrar os interesses de habilidade para o usuário fornecido” ou “o uso não está autorizado a registrar os interesses de habilidade”)

1. Leia os interesses do aluno para verificar se o interesse foi salvo.
2. Peça ao **Administrador de Integração** para confirmar o escopo de gravação do aplicativo e ao **Administrador** para confirmar se o usuário de destino está ativo na conta.
3. Se a mensagem de erro interno continuar para um usuário e uma habilidade válidos e ativos, entre em contato com o suporte da Adobe Learning Manager com a solicitação e a resposta redigidas.

### O tamanho da página é muito grande (`PAGE_LIMIT_OVER_MAX`)

1. Defina `page[limit]=10` e tente novamente. As solicitações com `include` estão limitadas a 10; as solicitações sem `include` aceitam até 100 nas listas de deslocamento.
2. Nenhuma alteração de administrador ou autor pode aumentar o limite.

### Excesso de IDs (BAD_REQUEST, “o número máximo de IDs que podem ser aprovadas por vez é 10”)

1. Envie no máximo 10 IDs separados por vírgula por solicitação, contando valores repetidos.
2. Divida pesquisas maiores em lotes. Nenhuma configuração de interface aumenta esse limite.

### Um valor de página negativo (BAD_REQUEST, “solicitação incorreta. verificar url, parâmetros e cabeçalhos”)

1. Use números inteiros de zero ou mais para `page[offset]` e `page[limit]`.
2. Verifique a codificação de URL dos colchetes em `page[offset]` e `page[limit]` se sua ferramenta alterá-los.

### Um caminho de inclusão não é válido (`MODEL_PATH_DOESNT_EXIST` ou `TOO_LONG_MODEL_PATH`)

1. Remova `include` e confirme se a chamada básica funciona.
2. Adicione um nome de relação de cada vez usando os nomes em [Incluir suporte para todas as 8 operações de habilidade](#include-support-for-all-8-skill-operations). Use `levels`, não `skillLevels`, em uma habilidade.
3. Mantenha cada caminho em sete segmentos ou menos. Se um caminho válido não retornar nenhum dado relacionado, peça ao **Administrador** para verificar os níveis e as medalhas da habilidade.

### As solicitações estão sendo limitadas (HTTP 429, do gateway)

1. Pause e siga `Retry-After` quando for retornado. As taxas do aluno são por minuto.
2. Peça ao **Administrador de Integração** para verificar trabalhos paralelos e outros aplicativos usando a mesma conta.
3. Tente novamente com um atraso limitado. Para POST e DELETE, leia os interesses do aluno antes de enviar a alteração novamente.

### Não foi possível concluir a solicitação (HTTP 5xx, `ERROR_INTERNAL` ou `ERROR_OTHER`)

1. Registre o status, a mensagem e o tempo de solicitação. Remova tokens e dados pessoais antes de compartilhar diagnósticos.
2. Para POST e DELETE, leia os interesses do aluno para ver se a alteração teve efeito antes de repeti-la.
3. Se o problema continuar, entre em contato com o suporte da Adobe Learning Manager com a solicitação e a resposta ocultas.

### Os resultados estão vazios ou falta uma habilidade

1. Para `GET /skills`, verifique `filter.activeSkillsOnly` e `filter.excludeSkillInterest`. Habilidades alinhadas ao setor e habilidades sem níveis nunca são listadas.
2. Para juros, verifique o tipo de juros; cada solicitação retorna apenas um tipo. Para uma solicitação do administrador, confirme a ID do usuário, pois um usuário desconhecido retorna uma lista vazia.
3. Para habilidades do usuário, peça ao **Administrador** para verificar a atribuição de habilidades do aluno e ao **Autor** para verificar os créditos atribuídos em **Configurações > Habilidades do curso**. Se um aluno concluiu um curso, mas não atingiu um nível, compare os créditos obtidos com os créditos necessários do nível, por exemplo, em um relatório de transcrição do aluno que inclui dados de habilidades.

### Exemplo de resposta

```json
{
  "status": "BAD_REQUEST",
  "code": "OBJECT_DOESNT_EXIST",
  "title": "Object doesn't exist",
  "source": {
    "info": "41099",
    "debugInfo": "RequestId : <request-id> : RequestUrl : <request-url>"
  }
}
```

Respostas POST e DELETE bem-sucedidas têm um corpo vazio. Não as analise como JSON.

## Observações importantes sobre o uso

1. **Definições, progresso e interesses são recursos diferentes.** Use `skills` para definições, `userSkills` para progresso e realização e `skillInterests` para o que um aluno deseja desenvolver.
2. **A função de administrador não é um superconjunto da função de aluno.** Cada operação verifica a função do chamador e o usuário no caminho separadamente.
3. **As chamadas de aluno são somente pessoais** para interesses e habilidades de usuário. Use `GET /user` para obter a ID do chamador.
4. **As habilidades retiradas são retornadas por padrão** em `GET /skills` e `GET /skills/{id}` e podem ser adicionadas como interesses. Filtre com `filter.activeSkillsOnly=true` ou use a operação de pesquisa, que retorna apenas habilidades ativas.
5. **As habilidades sem níveis não são retornadas** por nenhuma operação de habilidade.
6. **Habilidades alinhadas ao setor não são habilidades de conta.** Eles nunca aparecem em `/skills`, usam `external:` IDs em relacionamentos e precisam da configuração da conta.
7. **As habilidades importadas de um provedor de conteúdo são habilidades definidas pelo administrador.**
8. **`filter.excludeSkillInterest`usa os interesses do chamador,**, e é ignorado quando `ids` é enviado.
9. **Envie o ID de habilidade nua** para adicionar ou remover um interesse. A API adiciona o prefixo `external:`.
10. **Um DELETE bem-sucedido não é prova de remoção.** Confirmar com uma leitura.
11. **Os interesses não têm chave de prevenção de duplicata.** Ler o estado atual após um resultado não esclarecido.
12. **`pointsEarned`são créditos de habilidade,** não são pontos de gamificação do aluno.
13. **`dateAchieved`está ausente até que o nível seja atingido.**
14. **Uma medalha de nível não é uma medalha obtida.** Use `learnerBadge` para o prêmio recebido.
15. **Tamanhos de página:** use 10. Até 100 trabalhos nas listas de deslocamento sem `include`; qualquer inclusão limita a página a 10.
16. **IDs de lote:** no máximo 10 por solicitação.
17. **Os cursores e os deslocamentos não são pontos de verificação de sincronização.**
18. **Registros ausentes retornam HTTP 400**, não 404, e os erros nem sempre estão em `meta`.
19. **O administrador lê um usuário desconhecido e pode retornar uma lista vazia** em vez de um erro.

### Observações sobre a referência da API

| Tópico | Texto de referência da API | Comportamento real |
| --- | --- | --- |
| Máximo de `page[limit]` | 10 | 10 com `include`; até 100 sem `include` nas listas de deslocamento |
| Pesquisar correspondência | “contém o nome da consulta de entrada” | O parâmetro é `nameStartsWith`; a correspondência é feita pelo serviço de pesquisa |
| `filter.excludeSkillInterest` | Exclui interesse de habilidade | Exclui os próprios interesses do chamador; ignorado com `ids` |
| Filtragem de estado de habilidade | Não descrito | Habilidades retiradas são retornadas a menos que `filter.activeSkillsOnly=true` |
| Habilidades sem níveis | Não descrito | Nunca retornado |
| `restrictPageLimitIncludes` | Descrição do espaço reservado | Não tem efeito |
| `userSkill.dateCreated` | “Data de criação dos juros de habilidade” | Data de criação do registro de habilidades do usuário |
| `externalSkillName` | “associado a um objeto de aprendizado” | Nome da habilidade alinhada ao setor em um interesse |
| `skillLevel.type` | Listado | Não retornado |
| Classificar descrições | Pontuação de recomendação de menção | Apenas as classificações de data ou nome listadas se aplicam |
| Modelo de erro | `meta.error` e `meta.detail` | `status` de nível superior, `title`, `source` e às vezes `code` |
| êxito do DELETE | 200 | 200 com um corpo vazio, mesmo quando a remoção não pôde ser concluída |

### Comportamento da interface do usuário versus comportamento da API

| Observação da interface do usuário | Interpretação da API | Ação correta |
| --- | --- | --- |
| A página Habilidades tem as guias Ativo e Retirado | `GET /skills` retorna ambos por padrão | Usar `filter.activeSkillsOnly=true` para habilidades ativas |
| Um aluno vê “Em andamento” e “2 de 10 obtidos” | `pointsEarned` comparado com `maxCredits`, sem `dateAchieved` | Calcular o progresso a partir destes dois valores |
| Um nível mostra uma imagem de medalha | `skillLevel.badge` é a medalha configurada | Usar `userSkill.learnerBadge` para o emblema obtido |
| As habilidades importadas do LinkedIn Learning ou Go1 aparecem na página Habilidades | São habilidades definidas pelo administrador | Usar `ADMIN_DEFINED` |
| O aplicativo do administrador pode criar, aposentar e excluir habilidades | As APIs de habilidade são somente leitura para definições | Fazer alterações de definição no aplicativo do administrador |

## Crie fluxos de trabalho comuns

### Painel de habilidades do aluno

1. Ligue para `GET /user` com o token do aluno e mantenha a ID de usuário retornada.
2. Ligue para `GET /users/{userId}/userSkills?page[limit]=10&sort=-dateAchieved&include=skill,skillLevel` e siga `links.next` até chegar a uma página vazia.
3. Para cada registro, resolva `skillLevel` e `skill` em `included` por (tipo, id). Mostre o nome da habilidade, o nome do nível e `pointsEarned` contra `maxCredits`.
4. Marcar um nível como alcançado somente quando `dateAchieved` está presente.
5. Para mostrar o aprendizado relacionado, adicione `learningObject` à inclusão e leia o nome e o tipo de cada objeto de aprendizado em `included`.

**Dependências:** habilidades com níveis e créditos, aprendizado mapeado para níveis de habilidade e inscrições do aluno. **Evite:** tratar pontos de gamificação como créditos de habilidade ou listar `GET /skills` como habilidades do próprio aluno.

### Seletor de juros do aluno

1. Leia os interesses atuais do aluno para cada tipo ao qual você oferece suporte: `ADMIN_DEFINED` e `INDUSTRY_ALIGNED` somente quando estiverem habilitados para a conta.
2. À medida que o aluno digita, chame `GET /skillInterest/search` com `nameStartsWith` e o tipo selecionado. Ocultar resultados que o aluno já tem.
3. Quando o aluno selecionar um resultado, chame `POST /users/{userId}/skillInterest/{id}` com o resultado `id` e o mesmo tipo. Nenhum corpo é enviado.
4. Leia os interesses novamente para confirmar a alteração e atualizar a tela.
5. Para remover um interesse, ligue para `DELETE` com o `id` e o tipo do interesse e leia novamente para confirmar.

Para um selecionador simples definido pelo administrador, um token de aluno também pode usar `GET /skills?filter.activeSkillsOnly=true&filter.excludeSkillInterest=true` para listar habilidades ativas que o aluno ainda não escolheu.

**Dependências:** habilidades ativas e a configuração alinhada ao setor para `INDUSTRY_ALIGNED`. **Evite:** o envio do prefixo `external:`, o envio de um corpo ou a suposição de que uma resposta DELETE significa que o interesse foi removido.

### Relatório de habilidades administrativas

1. Com um token de administrador em um back-end confiável, liste as definições de habilidade com `GET /skills?page[limit]=10&include=levels`.
2. Para cada usuário no escopo, liste as habilidades do usuário com `page[limit]=10` e uma inclusão ou com até 100 por página sem uma inclusão e uma pesquisa de nível separada da etapa 1.
3. Junte as habilidades do usuário aos níveis por `relationships.skillLevel.data.id` e às habilidades por `relationships.skill.data.id`.
4. Inicie uma nova verificação para cada execução agendada, remova duplicatas por tipo e ID e solicitações de ritmo.
5. Restringir quem pode ver o relatório e remover dados pessoais dos logs.

**Dependências:** administrador:read, a lista de usuários das APIs de Usuário. **Evite:** salvar deslocamentos como posições de sincronização e expor o back-end a IDs de usuário arbitrárias.

### Pré-implantar interesses de um aluno de um back-end administrativo

1. Confirme o usuário de destino com as APIs de usuário e confirme a lista de habilidades aprovada.
2. Leia os interesses atuais do aluno para adicionar apenas os que estiverem faltando.
3. Chame a operação POST uma vez por habilidade com o administrador:write. Trate como “já adicionado”, pois nenhuma alteração é necessária.
4. Leia os interesses novamente e registre o resultado.

**Dependências:** um motivo comercial aprovado, administrador:write, habilidades ativas. **Evite:** adicionar interesses em habilidades retiradas ou tentar novamente após um tempo limite sem ler primeiro.

## Resolver problemas e preparar para iniciar

### Tabela de solução de problemas

| Sintoma | Explicação/ação provável |
| --- | --- |
| Um aluno não pode ler as habilidades de outro aluno | Os interesses e as habilidades do usuário são exclusivos para tokens do aluno |
| As habilidades retiradas aparecem em um seletor | Enviar `filter.activeSkillsOnly=true` ou usar a operação de pesquisa |
| Existe uma habilidade no aplicativo do administrador, mas ela não é retornada | Ele não possui níveis, foi excluído ou é uma habilidade alinhada ao setor |
| `GET /skills/{id}` retorna 400 para uma ID de aparência válida | A habilidade não tem níveis, pertence a outra conta ou não existe |
| `excludeSkillInterest` não oculta os interesses de um aluno para um administrador | Ele usa os interesses do chamador; filtre em seu aplicativo |
| `excludeSkillInterest` não tem efeito com `ids` | Ignorado quando `ids` é enviado |
| Cada solicitação alinhada ao setor falha | Habilidades alinhadas ao setor não estão habilitadas para a conta |
| Adicionar um interesse retorna “ID de habilidade inválida” | Tipo de interesse incorreto, prefixo `external:` enviado ou a habilidade não está na conta ou na lista de indústrias |
| A adição de juros retorna “já adicionado” | O interesse existe; nenhuma alteração é necessária |
| DELETE retornou 200, mas o interesse ainda está listado | A remoção não pôde ser concluída; leia novamente e tente novamente uma vez |
| Um interesse alinhado ao setor não tem `externalSkillName` | Use `include=skill` e leia o nome da habilidade incluída |
| Um interesse não tem `userSkills` | O aluno ainda não tem progresso para essa habilidade ou o interesse está alinhado ao setor |
| Uma habilidade do usuário tem créditos, mas não tem `dateAchieved` | O nível está em andamento |
| Um aluno concluiu um curso, mas não atingiu um nível | Os créditos obtidos estão abaixo dos créditos necessários do nível |
| `PAGE_LIMIT_OVER_MAX` com `include` | As solicitações com `include` estão limitadas a 10 |
| O último link `next` retorna uma página vazia | Esperado quando o total é um múltiplo do tamanho da página |
| Uma lista de juros do administrador está vazia | A ID do usuário pode estar incorreta; nenhum erro é retornado para um usuário desconhecido |
| Uma resposta POST ou DELETE vazia interrompe a análise JSON | Respostas de êxito sem corpo |

### Antes de começar a transmissão

Use a lista de verificação a seguir em uma conta de teste que represente os fluxos de trabalho do aluno e do administrador.

- [ ] Corrija o host regional, os escopos de aplicativo para cada função e um token de aluno para cada aluno de teste.
- [ ] Habilidades com um, dois e três níveis; uma habilidade retirada; e uma habilidade com um emblema de nível.
- [ ] `GET /skills` com e sem `filter.activeSkillsOnly`, com `ids` (incluindo uma ID desconhecida) e com `include=levels,levels.badge`.
- [ ] `GET /skills/{id}` para uma habilidade ativa, uma habilidade retirada e uma ID desconhecida.
- [ ] Pesquise com os dois tipos de interesse, texto curto e mais longo e pelo menos duas páginas.
- [ ] Lista de interesses para cada tipo, com a ID de um aluno e a ID de outro usuário e uma solicitação de administrador para um usuário desconhecido.
- [ ] Adicione e remova um interesse para ambos os tipos; adicione duas vezes; remova duas vezes; confirme cada alteração com uma leitura.
- [ ] solicitações alinhadas ao setor com a configuração habilitada e desabilitada, se ambos os estados estiverem disponíveis para você.
- [ ] habilidades de usuário com níveis alcançados e em andamento, `ids` lotes com outra ID de usuário e a operação de detalhes com uma ID incompatível.
- [ ] tamanho de página 10 com `include`, páginas maiores sem `include`, últimas páginas vazias e detecção de vínculo repetido.
- [ ] Tratamento de erros para corpos HTTP 400 e 401, erros de gateway sem JSON, corpos de êxito vazios e `Retry-After`.
- [ ] Nenhum token, segredo do cliente ou dado do aluno no código do cliente, logs, URLs ou análises.

## Perguntas frequentes

**`GET /skills` retorna as habilidades atribuídas a um aluno?**
Não. Retorna as definições de habilidade da conta para qualquer chamador. Use `GET /users/{userId}/userSkills` para obter as habilidades de um aluno.

**Por que uma habilidade retirada está em meus resultados?**
As habilidades retiradas são retornadas por padrão. Envie `filter.activeSkillsOnly=true` ou use a operação de pesquisa, que retorna apenas habilidades ativas.

**Por que uma habilidade do aplicativo do administrador está ausente?**
Habilidades sem níveis não são retornadas, e habilidades alinhadas ao setor nunca fazem parte de `/skills`. Peça ao administrador para verificar os níveis e o estado da habilidade.

**Qual é a diferença entre `ADMIN_DEFINED` e `INDUSTRY_ALIGNED`?**
Habilidades definidas pelo administrador são as habilidades da conta, incluindo as importadas de um provedor de conteúdo. As habilidades alinhadas ao setor vêm da lista de habilidades do setor, precisam da configuração da conta e são identificadas com um prefixo `external:` nos relacionamentos.

**Posso adicionar um interesse com um corpo JSON ou em massa?**
Não. Cada POST adiciona um interesse usando valores de caminho e o parâmetro de consulta necessário, sem corpo.

**Adicionar um interesse gera créditos ou inscreve o aluno?**
Não. Os interesses não alteram créditos, inscrições, habilidades do usuário ou medalhas.

**Por que o DELETE retornou 200, mas o interesse ainda existe?**
A resposta de êxito é retornada assim que as verificações são aprovadas, mesmo que a remoção não tenha sido concluída. Leia os interesses novamente e tente novamente se necessário.

**Um administrador pode usar `filter.excludeSkillInterest` para um aluno?**
Não. Ele sempre usa os interesses do próprio chamador. Leia os interesses do aluno e o filtro no seu aplicativo.

**Como mostrar o progresso em direção a um nível?**
Compare `userSkill.pointsEarned` com o `maxCredits` do nível. O nível é alcançado quando `dateAchieved` está presente.

**`pointsEarned` são os pontos de gamificação do aluno?**
Não. São os créditos de habilidade obtidos para aquele nível.

**Como encontro a medalha que um aluno ganhou para um nível?**
Incluir `learnerBadge` (e `learnerBadge.badge` para a definição) na habilidade do usuário. `skillLevel.badge` é apenas a medalha configurada.

**Posso criar uma ID de habilidade de usuário?**
Copiar IDs das respostas. A ID combina o usuário, a habilidade e o nível, mas existe um registro somente quando o usuário tem esse nível.

**Posso usar um cursor ou deslocamento para buscar apenas as alterações feitas desde a última execução?**
Não. Inicie uma nova verificação para cada execução e remova duplicatas por tipo e ID.

**Por que obter HTTP 400 em vez de 404 para um registro ausente?**
A API informa registros ausentes como HTTP 400 com `code` `OBJECT_DOESNT_EXIST`.

## Recursos adicionais

Continue desenvolvendo sua integração com estes recursos da Adobe Learning Manager:

- [Manual do desenvolvedor: autenticação, modelos de API, parâmetros e exemplos](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/integration/developer-manual).
- [Referência da API do Swagger por região](#test-in-the-swagger-api-reference). Selecione a função que corresponde ao seu aplicativo.
- [Criar e modificar habilidades e níveis](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/admin/skills-levels).
- [Habilidades e níveis para alunos](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/learner/skills-levels).
- [Importe habilidades de fontes externas](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/admin/import-skills-external-sources).
- [Não é possível obter uma habilidade após concluir um curso](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/knowledge-base/skill-not-achieved).

Em caso de erro persistente, entre em contato com o suporte da Adobe Learning Manager com o ponto de extremidade, as IDs de conta e registro afetadas, o status da resposta e os detalhes do erro ocultado. Nunca inclua tokens de acesso ou segredos de cliente.
