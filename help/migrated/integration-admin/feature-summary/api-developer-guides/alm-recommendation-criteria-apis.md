---
title: APIs de critérios de recomendação da Adobe Learning Manager - Guia do desenvolvedor
description: Conecte as preferências de produto, função e nível com experiências personalizadas do aluno.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: recommendation criteria
guide_version: v3
endpoint_count: 8
http_methods:
  - GET
  - POST
  - PATCH
  - DELETE
source-git-commit: d532865971673541bf5dc2d36bc0307bd01e1f9b
workflow-type: tm+mt
source-wordcount: '13761'
ht-degree: 1%
---

# APIs de critérios de recomendação da Adobe Learning Manager

**URLs de solicitação regionais:** os exemplos de solicitação neste guia usam a região dos EUA. Confirme a região da sua conta e use os URLs de solicitação regionais correspondentes. Os exemplos foram testados em uma conta de região dos EUA e não foram testados separadamente nas outras regiões.

**Respostas e limites que se aplicam a cada operação deste guia**

- **Formato do erro.** Uma resposta de erro de API contém o status HTTP, um `title` em inglês e uma mensagem `source.info` com os detalhes. Um campo `code` é retornado apenas para erros “o objeto não existe”. Corresponder no status e `title`.
- **Falhas inesperadas.** Uma falha inesperada no lado do servidor retorna HTTP 400 com o título `Generic Error. Check your input.`
- **Token de acesso rejeitado.** Uma solicitação com um token de acesso inválido, expirado ou de escopo insuficiente é rejeitada pelo serviço de autorização com HTTP 401 e o título `Execution Error` antes de atingir a API.
- **Muitas solicitações.** As taxas de solicitação mostradas na referência da API são rótulos informativos. A taxa aplicada é configurada pela Adobe Learning Manager e pode variar por conta, aplicativo ou usuário. Operações que não têm uma taxa própria podem compartilhar um orçamento de solicitação para cada usuário e método HTTP. Uma solicitação acima do limite foi rejeitada com HTTP 429 e o corpo `{"message":"429 Too many requests"}`, que não segue o formato de erro acima. A resposta inclui `Retry-After` (o número de segundos de espera), `x-rate-limit` (a taxa configurada) e `x-burst` (o burst configurado). Aguarde `Retry-After` e tente novamente mais lentamente e com menor concorrência.

Traga as preferências de produto, função e nível para a experiência do aluno. Use as APIs de Critérios de Recomendação para carregar critérios disponíveis, gerenciar as preferências de um aluno conectado e adicionar ou remover treinamento da lista de recomendação ignorada desse aluno.

Este guia abrange oito operações. Todos os oito exigem acesso do aluno. Os administradores configuram critérios de recomendação no aplicativo do administrador; essas APIs não criam ou excluem definições de produto ou função em toda a conta.

**Antes de começar:** registre seu aplicativo, obtenha as permissões necessárias do aluno e use uma conta de teste para alterações de preferência e lista de ignorância. o POST substitui as preferências existentes de produto e função; atualiza o PATCH opções fornecidas; o DELETE remove as opções selecionadas.

[Abra a referência de API para a região da sua conta](#test-in-the-swagger-api-reference).

## Tabela de conteúdos

1. [Escopo e mapa de recursos](#scope-and-resource-map)
2. [Referência rápida e matriz de funções](#quick-reference-and-role-matrix)
3. [Dependências de configuração de administrador, autor e integração](#admin-author-and-integration-setup-dependencies)
4. [Autenticação, regiões, privacidade e segurança para gravação](#authentication-regions-privacy-and-write-safety)
5. [Convenções, cargas, paginação e informações relacionadas](#conventions-payloads-pagination-and-related-information)
6. [Campo de recurso e referência de relacionamento](#resource-field-and-relationship-reference)
7. [Ponto de extremidade 1: GET /recommendationProducts](#endpoint-1)
8. [Ponto de Extremidade 2: GET /recommendationRoles](#endpoint-2)
9. [Ponto de extremidade 3: GET /users/{userId}/recommendationPreferences](#endpoint-3)
10. [Ponto de extremidade 4: POST /users/{userId}/recommendationPreferences](#endpoint-4)
11. [Ponto de extremidade 5: PATCH /users/{userId}/recommendationPreferences](#endpoint-5)
12. [Ponto de extremidade 6: DELETE /users/{userId}/recommendationPreferences](#endpoint-6)
13. [Ponto de extremidade 7: POST /recommendationPreferences/learningObjects/{loId}/ignore](#endpoint-7)
14. [Ponto de extremidade 8: DELETE /recommendationPreferences/learningObjects/{loId}/ignore](#endpoint-8)
15. [Solução de problemas de erros](#troubleshoot-errors)
16. [Observações importantes sobre o uso](#important-usage-notes)
17. [Crie fluxos de trabalho comuns](#build-common-workflows)
18. [Preparar para inicialização](#prepare-for-launch)
19. [Perguntas frequentes](#faq)
20. [Recursos adicionais](#additional-resources)

Para chamadas de limpeza e chaves de resposta exata, consulte [Incluir suporte e informações relacionadas](#include-support-and-related-information).

## Escopo e mapa de recursos

| Área | Operações | O que você pode fazer |
| --- | --- | --- |
| Critérios do produto | GET /recommendationProducts | Ler critérios ativos de produtos ou tópicos disponíveis na conta |
| Critérios de função | GET /recommendationRoles | Ler critérios de função de negócios ativos; não são funções de permissão de conta |
| Preferências do aluno | GET, POST, PATCH, DELETE /users/{userId}/recommendationPreferences | Ler, substituir, atualizar ou remover as seleções de produto e função do aluno conectado |
| Lista de recomendação ignorada | POST, DELETE /recommendationPreferences/learningObjects/{loId}/ignore | Adicionar ou remover um curso, caminho de aprendizado ou certificação do aluno conectado |

### Terminologia importante

- **Critério de produto:** um produto ou tópico configurado por um administrador. O rótulo da interface do usuário pode ser renomeado; a API continua a usar `products` e `recommendationProduct`.
- **Critério de função:** uma função comercial ou outra categoria de interesse configurada. Isso não concede permissões de aluno, administrador, autor ou administrador de integração.
- **Nível:** Um de `BEGINNER`, `INTERMEDIATE` ou `ADVANCED`. A configuração da conta associa níveis a produtos ou funções.
- **Preferências do aluno:** Os critérios selecionados do aluno conectado e os níveis associados. Este recurso não contém a lista de ignorados do aluno.
- **Objeto de aprendizado:** um curso, caminho de aprendizado ou certificação usados pelas operações de ignorar. Os Caminhos de Aprendizado mantêm o nome da API `learningProgram`. As ajudas de tarefa não são suportadas por essas operações de ignorar.
- **Ignorar lista:** uma exclusão de recomendação específica do aluno. Não se trata de uma exclusão de treinamento, uma ação de cancelamento de inscrição ou uma restrição de conteúdo em toda a conta.

### Encontre as IDs necessárias

Todas as IDs nos exemplos são fictícias. Substitua-os pelas IDs retornadas para sua conta. Mantenha identificadores como strings e mantenha seus prefixos completos.

| Identificador | Exemplo | Onde obter | Onde é usado |
| --- | --- | --- | --- |
| ID de usuário do aluno conectado | 89701 | GET /user: data.id, uso do aluno:read | O parâmetro de caminho userId em todas as quatro operações de preferência |
| ID do recurso de preferência do aluno | userrecommendationPreferences:89701 | GET /users/89701/recommendationPreferences: data.id | data.id em POST e PATCH corpos |
| ID de critério do produto | recommendationProduct:2101 | GET /recommendationProducts: dados[].id | IDs de pesquisa de produto, body attributes.products[].id e IDs de DELETE de preferência |
| ID do critério de função | recommendationRole:3101 | GET /recommendationRoles: dados[].id | IDs de pesquisa de função, atributos de corpo.roles[].id, e IDs de DELETE de preferência |
| ID do objeto de aprendizado do curso | curso:4101 | GET /learningObjects?filter.loTypes=curso: dados[].id | loId nas duas operações de ignorar |
| ID do objeto de aprendizado do Caminho de aprendizado | learningProgram:4201 | GET /learningObjects?filter.loTypes=learningProgram&amp;filter.ignoreEnhancedLP=false: dados[].id | loId nas duas operações de ignorar |
| ID do objeto de aprendizado de certificação | certificação:4301 | GET /learningObjects?filter.loTypes=certificação: dados[].id | loId nas duas operações de ignorar |
| ID de relacionamento de página opcional | Usar o identificador retornado | GET /recommendationProducts ou GET /recommendationRoles: dados[].relações.páginas.dados[].id, quando presentes | Vinculação de página relacionada em uma resposta de pesquisa; não é uma preferência nem ignora entrada |

Os endpoints de descoberta de GET /user e learning object também têm versões de administrador:read. No entanto, uma chamada de descoberta de contexto de administrador não autoriza uma operação de Critérios de Recomendação. Para um fluxo de trabalho do aluno, obtenha a ID de usuário e a ID de preferência do chamador com o token desse aluno.

Use GET /learningObjects/{id} para inspecionar um objeto de aprendizado selecionado na lista de descobertas. A lista assume os cursos como padrão, portanto, selecione explicitamente os tipos de objeto de aprendizado necessários:

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course,learningProgram,certification&filter.ignoreEnhancedLP=false
```

Não crie pontos finais de acompanhamento pluralizando um tipo de recurso ou encurtando um identificador para seu sufixo numérico. Obtenha o ID do recurso de preferência a partir de sua resposta de GET, inclusive antes da primeira gravação de preferência.

## Referência rápida e matriz de funções

Todos os caminhos são relativos ao host regional da sua conta seguido por `/primeapi/v2`. Caminhos, nomes de consulta, tipos de recursos e valores permitidos diferenciam maiúsculas de minúsculas.

| # | Operação | Concessão OAuth do aluno | Contexto do administrador | Resposta bem-sucedida | Corpo da solicitação |
| --- | --- | --- | --- | --- | --- |
| 1 | GET /recommendationProducts | aluno:read | Sem suporte | 200, matriz de recursos | Sem corpo |
| 2 | GET /recommendationRoles | aluno:read | Sem suporte | 200, matriz de recursos | Sem corpo |
| 3 | GET /users/{userId}/recommendationPreferences | aluno:read; somente ele | Sem suporte | 200, um recurso de preferência | Sem corpo |
| 4 | POST /users/{userId}/recommendationPreferences | aluno:write; somente ele | Sem suporte | 202 Aceito, sem organismo | JSON |
| 5 | PATCH /users/{userId}/recommendationPreferences | aluno:write; somente ele | Sem suporte | 202 Aceito, sem organismo | JSON |
| 6 | DELETE /users/{userId}/recommendationPreferences | aluno:write; somente ele | Sem suporte | 204 Sem conteúdo | Sem corpo; consulta de ids necessária |
| 7 | POST /recommendationPreferences/learningObjects/{loId}/ignore | aluno:write; lista de ignorados do chamador | Sem suporte | 202 Aceito, sem organismo | Sem corpo |
| 8 | DELETE /recommendationPreferences/learningObjects/{loId}/ignore | aluno:write; lista de ignorados do chamador | Sem suporte | 202 Aceito, sem organismo | Sem corpo |

**O administrador não é um superconjunto do acesso do aluno.** Uma pessoa com várias funções de conta ainda deve usar o token de contexto do aluno apropriado para essas operações. Alterar o seletor de função na referência de API não altera as permissões de um token.

Cada operação publica uma taxa com suporte de **15 solicitações por minuto**. As operações de gravação precisam do aluno:write; a descoberta de ID e a leitura de preferência também precisam do aluno:read. Não trate um rótulo de permissão como uma concessão automaticamente incluída em outra permissão.

## Dependências de configuração de administrador, autor e integração

### Configurar a experiência de recomendação

Siga o [Recommendations no Adobe Learning Manager](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/introduction/recommendations-adobe-learning-manager) para o fluxo de trabalho de configuração de conta.

1. **Administrador:** abra o Recommendations no aplicativo do administrador. Use o fluxo de trabalho Atualizar e continuar onde aplicável e, em seguida, configure o produto, a função e os critérios de nível necessários para a conta.
2. **Administrador:** adicione os valores de critérios pretendidos e revise seu status ativo. A configuração do produto documentada começa com pelo menos dois produtos. Isso é diferente do requisito de POST do aluno de pelo menos uma escolha por família ativada; siga o fluxo de trabalho de configuração de critérios de função da conta para valores de função.
3. **Êxito do Administrador e do Cliente:** prepare dados de treinamento e de usuário de recomendação usando o fluxo de trabalho CSV documentado e coordene os carregamentos necessários.
4. **Autor:** mapeie produtos, funções e o nível aplicável nas configurações do treinamento. Verifique a publicação do treinamento e os mapeamentos de recomendação desejados.
5. **Administrador:** revise a configuração e os dados preparados antes de escolher Ativar.
6. **Administrador de Integração:** registre o aplicativo com as permissões necessárias do aluno. Confirme se o aluno pretendido autoriza o aplicativo.
7. **Desenvolvedor:** comece com chamadas de produto, função e autopreferência antes de enviar alterações.

>[!IMPORTANT]
>
>A operação DELETE de preferência não reverte a configuração de recomendação da conta. Use um processo de configuração de conta aprovado e uma conta de teste para alterações de integração.

O recurso de produto, função e recomendação de nível não está disponível em ambientes autorizados pelo FedRAMP.

### Mapa de dependências de configuração para API

| Verificação do proprietário e da interface | Efeito de API | O que verificar |
| --- | --- | --- |
| Administrador: configuração do Recommendations e ativação | Disponibilidade de operações de recomendação protegida | A configuração por si só não é a mesma coisa que tornar o recurso dinâmico |
| Administrador: famílias de produtos e funções habilitadas | Quais listas e famílias de carga se aplicam | O POST requer uma seleção não vazia para cada família habilitada; não envie uma família desabilitada |
| Administrador: associação de nível | Se os níveis pertencem a produtos ou funções | Enviar níveis somente para a família associada, com no máximo um valor permitido por escolha |
| Administrador: Valores ativos de produto e função | Quais critérios aparecem nas leituras da API e podem ser selecionados | Um valor pode existir na interface do usuário sem estar ativo; valores recém-adicionados após o início da ativação inativo |
| Administrador: acesso ao catálogo e configuração de critérios visíveis para o aluno | Resultados de pesquisa de produto e função padrão | Verifique os catálogos disponíveis do aluno e a visibilidade de critério pretendida |
| Autor: Configurações de treinamento e mapeamentos de recomendação | Quais produtos, funções e níveis descrevem o treinamento | Confirme o mapeamento pretendido em vez de alterar as preferências do aluno para compensar as configurações de treinamento incorretas |
| Administrador de integração: aplicativos e permissões OAuth | Autorização de leitura e gravação | Selecione as permissões do aluno; uma concessão de administrador não autoriza esses pontos de extremidade |
| Aluno: configuração do Recommendations | Os produtos, funções e níveis selecionados pelo aluno | As seleções pessoais são separadas das definições de critérios de toda a conta |
| Aluno: não recomende isso | Exclusão de treinamento específica do aluno | Salvar um treinamento e ignorar uma recomendação são ações diferentes |

### Interface versus limites de API

Os administradores gerenciam a configuração de recomendação global e os valores de critérios. Autores gerenciam mapeamentos de treinamento. Os alunos escolhem suas próprias preferências e exclusões de recomendação.

Essas oito APIs não criam critérios globais, renomeam critérios, alteram a associação no nível da conta, publicam treinamentos, concedem funções da conta ou expõem a interface de edição de preferências em massa de um administrador. A descoberta de objetos de aprendizado administrativo somente leitura permanece um recurso de API separado.

## Autenticação, regiões, privacidade e segurança para gravação

### Teste na referência da API do Swagger

Abra a referência para a região que hospeda sua conta. Use o mesmo host regional para solicitações de autorização e API do OAuth.

| Região | Referência da API do Swagger | Host da API |
| --- | --- | --- |
| EUA | [Abrir a referência de API dos EUA](https://learningmanager.adobe.com/docs/primeapi/v2/) | https://learningmanager.adobe.com |
| UE | [Abrir a referência de API da UE](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | https://learningmanagereu.adobe.com |
| APAC | [Abrir a referência de API APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | https://learningmanagerapac.adobe.com |
| França | [Abrir a referência de API da França](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | https://learningmanagerfr.adobe.com |

1. Em **Selecionar função**, escolha **Aluno**. O grupo de critérios de recomendação não está disponível em Admin.
2. Selecione **Autorizar** e autorize o aplicativo para o aluno e a conta desejados. Os escopos OAuth são concessões de aplicativo, não apenas as funções visíveis no perfil de um usuário.
3. Expanda os **critérios de recomendação** e selecione uma operação. Insira o caminho e os valores de consulta necessários. Para preferências de POST ou PATCH, substitua os IDs de amostra e cole o corpo do JSON no campo de corpo.
4. Selecione **Experimente!**. Isso envia um pedido real. Use uma conta de teste para alterações de preferência e de lista de ignorância.
5. A **URL de Solicitação** do Inspect, o valor de **Curl** gerado, o status HTTP e a resposta. Verifique o host regional e o caminho completo antes de diagnosticar um problema de carga útil.
6. Remova tokens, dados pessoais e URLs retornados confidenciais de Solicitar URL, Curl e detalhes de resposta antes de compartilhá-los. Um corpo vazio é normal para as gravações bem-sucedidas listadas neste guia.

O valor de Curl gerado é útil para inspecionar o que a referência enviou. Este guia usa exemplos HTTP e JSON em vez de exemplos de linha de comando.

### Cabeçalhos

Use um token de acesso do aluno válido com a permissão necessária. Os valores de cabeçalho abaixo são espaços reservados:

```http
Authorization: Bearer <learner-access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Para solicitações de POST e PATCH de preferência, use também:

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

O POST ignorado e as duas operações DELETE não têm **corpo de solicitação**. Não transforme o caminho ou as entradas de consulta em uma carga JSON.

### Privacidade e menos privilégio

- Use um token individual para um aluno conectado e totalmente registrado. Não use um token de aluno compartilhado para fornecer usuários anônimos.
- Mantenha verificações de autorização em seu aplicativo. Uma ID de usuário fornecida pelo chamador não permite editar as preferências de outro aluno.
- Buscar apenas as informações necessárias para o fluxo de trabalho. As opções de preferência podem revelar os interesses ou o contexto de negócios de uma pessoa.
- Não exponha tokens do portador, segredos de aplicativos, perfis de usuário completos ou diagnósticos confidenciais de respostas em logs ou exemplos de suporte.
- Trate a imagem retornada e os URLs de recursos relacionados de acordo com a política de origem aprovada do aplicativo. Não anexe credenciais do aluno a URLs retornados arbitrariamente.

### Segurança contra gravação

Registre o aluno pretendido, as IDs selecionadas e a operação antes de enviar uma alteração. Leia as preferências atuais antes de um POST de substituição. Mantenha as opções que o aluno pretende manter no corpo de substituição.

Após uma gravação de preferência, use GET /users/{userId}/recommendationPreferences com o aluno:read para comparar as IDs e os níveis retornados com o resultado pretendido. Uma resposta 202 não é um corpo de recurso atualizado. Antes de repetir uma gravação após um resultado de rede incerto, inspecione o estado atual relevante e evite repetir uma ação cegamente.

Faça a distinção entre a remoção de uma preferência pessoal, a remoção da lista pessoal ignorada e as alterações nos critérios globais da conta. São fluxos de trabalho diferentes com proprietários diferentes.

## Convenções, cargas, paginação e informações relacionadas

### Envelopes e identificadores de recursos

As pesquisas de produto e função retornam uma matriz em `data`. Uma leitura de preferência retorna um objeto em `data`. Leia `type` e `id` antes de interpretar os atributos.

| Recurso | Tipo de recurso | exemplo de identificador | Valores comuns |
| --- | --- | --- | --- |
| Critério do produto | recommendationProduct | recommendationProduct:2101 | data[index].attributes.name, descrição, imageUrl |
| Critério de função | recommendationRole | recommendationRole:3101 | data[index].attributes.name, descrição, imageUrl |
| Preferências do aluno | userrecommendationPreferences | userrecommendationPreferences:89701 | data.attributes.products e data.attributes.roles |

Uma ID de recurso de preferência não é a mesma ID de usuário em seu caminho. Copie a ID do usuário de GET /user e a ID de preferência das preferências de GET self. Use as IDs de critério retornadas pela lista de produtos ou funções apropriada.

Os exemplos usam IDs fictícias e respostas encurtadas. Substitua os valores pelos identificadores e pela configuração retornados da conta antes de enviar uma solicitação.

### Substituir, atualizar e remover preferências

| Ação | Operação | Como manter outras opções |
| --- | --- | --- |
| Substituir as seleções de produto e função do aluno | preferências de POST | Inclua todas as escolhas que o aluno pretende manter para cada família ativada |
| Adicionar ou atualizar seleções específicas | preferências de PATCH | Fornecer as opções para adicionar ou atualizar; matrizes de família omitidas ou vazias deixam outras seleções inalteradas |
| Remover critérios selecionados | preferências de DELETE com ids | Especifique as IDs do produto ou da função a serem removidas; as seleções restantes permanecem no local |
| Excluir um treinamento para este aluno (”Não recomendar isso”) | ignorar POST | Alterar somente a exclusão do chamador para esse objeto de aprendizado; aplicado por `POST /learningObjects/query` com `filter.excludeIgnoredRecommendations=true` |
| Remover essa exclusão | ignorar DELETE | Usar a mesma ID completa do objeto de aprendizado |

POST e PATCH aceitam um corpo JSON. As duas operações ignoram e o DELETE de preferência não.

Quando um critério fornecido suportar níveis, inclua o nível deliberadamente. Omitir ou esvaziar sua matriz `levels` no PATCH não preserva um nível anterior: o nível armazenado é limpo e a leitura de preferência usa `ADVANCED` quando os níveis estão habilitados para essa família.

### Paginação e classificação

Estas oito operações não oferecem suporte a `page[limit]`, `page[offset]`, `page[cursor]` ou `sort`. As pesquisas de produto e função retornam a coleção aplicável; use `ids` para lotes focalizados de critérios conhecidos, não como um cursor de página.

Não adicione parâmetros de paginação de outra família de API. Um parâmetro de página sem suporte ainda pode acionar a validação da solicitação sem limitar esta coleção. Não há padrão de tamanho de página, teto deslocado com suporte ou cursor de continuação a ser implementado para esta família.

Para descoberta de ID por meio de uma API diferente, siga as instruções de paginação desse ponto de extremidade. Um cursor de outra API é um valor de continuação para sua sequência de leitura, não um ponto de verificação de sincronização durável.

### Limites e taxas de lote

- A pesquisa de produto, a pesquisa de função e o DELETE de preferência aceitam no máximo **10 IDs de consulta separadas por vírgula** por chamada. IDs repetidas ainda contam para o limite de consulta.
- A pesquisa de produto aceita somente IDs de produto; a pesquisa de função aceita somente IDs de função. O DELETE de preferência pode combinar IDs de produto e de função na mesma consulta.
- O limite de 10 IDs não é uma solicitação para os dez primeiros critérios de conta e não é uma configuração de página maior. Não aplique limites de uma família de API não relacionada a essas chamadas.
- Cada operação publica **15 solicitações por minuto**. Inclua descoberta de IDs, leituras de preferências e confirmação de gravação deliberada no orçamento da solicitação.

### Seleção de campo

As três operações GET dão suporte à seleção de campo por meio de `fields[resourceType]`. Esse parâmetro não está listado em suas tabelas de parâmetros de operação na referência da API. Os nomes dos campos são os nomes da API do modelo, não rótulos renomeados da interface do usuário.

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationProducts?fields[recommendationProduct]=name,description,imageUrl
GET https://learningmanager.adobe.com/primeapi/v2/recommendationRoles?fields[recommendationRole]=name,description,imageUrl
GET https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences?fields[userRecommendationPreferences]=products,roles
```

Use os nomes de campo do modelo listados, não os caminhos de contêiner JSON, como data.attributes.name. A seleção de campo não adiciona um campo ausente, expande um recurso relacionado ou concede permissões adicionais. Iniciar sem ele ao diagnosticar valores ausentes. Se você selecionar campos em um modelo de critério incorporado, mantenha o `id` para correspondência subsequente.

### Incluir informações de suporte e relacionadas

**Nenhuma destas oito operações suporta a expansão de inclusão.** Um modelo listando uma relação não disponibiliza `include` em seu ponto de extremidade. Os produtos e funções de preferência são atributos incorporados, não um gráfico de relacionamento incluído.

| # | Operação | Inclusão do aluno | Operação do administrador e inclusão | Forma suportada de ler informações relacionadas |
| --- | --- | --- | --- | --- |
| 1 | GET /recommendationProducts | Sem suporte | Sem suporte | Ler atributos de pesquisa e qualquer vínculo de página retornado; não há expansão de página por meio dessa operação |
| 2 | GET /recommendationRoles | Sem suporte | Sem suporte | Ler atributos de pesquisa e qualquer vínculo de página retornado; não há expansão de página por meio dessa operação |
| 3 | GET /users/{userId}/recommendationPreferences | Sem suporte | Sem suporte | Leia produtos/funções incorporados e use suas IDs nos pontos de extremidade de pesquisa separados |
| 4 | POST /users/{userId}/recommendationPreferences | Sem suporte | Sem suporte | Leia novamente com as preferências de si mesmo e, em seguida, faça pesquisas focadas em produtos/funções |
| 5 | PATCH /users/{userId}/recommendationPreferences | Sem suporte | Sem suporte | Leia novamente com as preferências de si mesmo e, em seguida, faça pesquisas focadas em produtos/funções |
| 6 | DELETE /users/{userId}/recommendationPreferences | Sem suporte | Sem suporte | Ler as opções restantes com preferências de GET próprio |
| 7 | POST /recommendationPreferences/learningObjects/{loId}/ignore | Sem suporte | Sem suporte | Inspect o treinamento com o GET de objeto de aprendizado separado e revise a experiência de recomendação do aluno |
| 8 | DELETE /recommendationPreferences/learningObjects/{loId}/ignore | Sem suporte | Sem suporte | Usar a ID do objeto de aprendizado capturada anteriormente; nenhum recurso de lista de ignorados é retornado |

Não envie `include=products`, `include=roles` ou `include=pages` que estejam esperando expansão. Não há caminhos de inclusão aninhados compatíveis nesta família. Adicionar uma consulta sem suporte não é uma maneira de autorizar informações relacionadas.

#### Etapa A: comece com uma leitura de preferência limpa

Este exemplo presume que os produtos e as funções estão ativados e os níveis estão associados às funções.

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences"
  },
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2101",
          "name": "Data Platform"
        },
        {
          "id": "recommendationProduct:2102",
          "name": "Workflow Tools"
        }
      ],
      "roles": [
        {
          "id": "recommendationRole:3101",
          "name": "Data Analyst",
          "levels": [
            "INTERMEDIATE"
          ]
        }
      ]
    }
  }
}
```

Leia as chaves exatas:

| Informações | Caminho do JSON | Significado |
| --- | --- | --- |
| Identidade de preferência | data.type e data.id | userrecommendationPreferences e seu identificador retornado completo |
| Produtos selecionados | data.attributes.products | Objetos de escolha de produto incorporados |
| Identificador do produto | data.attributes.products[index].id | Uma ID para uma pesquisa de produto subsequente |
| Nome de exibição do produto | data.attributes.products[index].name | O nome associado a essa escolha |
| Funções selecionadas | data.attributes.roles | Objetos de escolha de função inseridos |
| Identificador de Função | data.attributes.roles[índice].id | Uma ID para uma pesquisa de função subsequente |
| Nível de função selecionado | data.attributes.roles[índice].levels[0] | O único nível de preferência efetivo, quando os níveis de função estão ativados |

Não há matriz `included` de nível superior neste exemplo e não há `data.relationships.products` ou `data.relationships.roles` para atravessar. Não mova os objetos incorporados para o vínculo de relacionamento em um corpo de solicitação.

#### Etapa B: leia os produtos selecionados em uma chamada separada

Copie as IDs de produto de `data.attributes.products` e consulte o ponto de extremidade do produto usando no máximo dez IDs:

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationProducts?ids=recommendationProduct:2101,recommendationProduct:2102
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/recommendationProducts?ids=recommendationProduct:2101,recommendationProduct:2102"
  },
  "data": [
    {
      "id": "recommendationProduct:2101",
      "type": "recommendationProduct",
      "attributes": {
        "name": "Data Platform",
        "description": "Data preparation and analytics",
        "imageUrl": "https://example.com/images/data-platform.png"
      }
    },
    {
      "id": "recommendationProduct:2102",
      "type": "recommendationProduct",
      "attributes": {
        "name": "Workflow Tools",
        "description": "Process design and automation"
      }
    }
  ]
}
```

Para cada produto selecionado, corresponda sua ID exata com um objeto de pesquisa cujo `type` seja `recommendationProduct`. Por exemplo, a escolha com ID `recommendationProduct:2102` corresponde ao recurso do produto com a mesma ID e o mesmo tipo. Ler o `attributes.description` ou `attributes.imageUrl` do objeto correspondente quando presente.

O par é **(tipo, id)**. Uma escolha de produto incorporada não precisa de sua própria propriedade de tipo: o campo `products` identifica o tipo de pesquisa esperado. Não trate `data[0]` como cada escolha ou use o sufixo numérico como identidade.

#### Etapa C: ler as funções selecionadas separadamente

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationRoles?ids=recommendationRole:3101
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/recommendationRoles?ids=recommendationRole:3101"
  },
  "data": [
    {
      "id": "recommendationRole:3101",
      "type": "recommendationRole",
      "attributes": {
        "name": "Data Analyst",
        "description": "Business analysis and reporting"
      }
    }
  ]
}
```

Use o tipo esperado `recommendationRole` e a ID de escolha exata para localizar o recurso de função. Sua descrição pertence a `data[index].attributes.description`. O nível selecionado do aluno pertence à opção de preferência incorporada. Não substitua-o por um nível presumido da pesquisa de função.

#### Chaves aninhadas, vínculo de página e valores ausentes

- `data.attributes.roles[index].levels[0]` é um caminho de resposta JSON para leitura, não um valor de inclusão.
- Se uma pesquisa de produto ou função contiver `data[index].relationships.pages.data`, leia cada `type` retornado e `id` como vínculo de página. Esses identificadores vêm dessa resposta de pesquisa. Eles não são conteúdo de página inteira e essa família não os expande com include.
- Nenhuma ligação de página em uma resposta não é prova de que não existe página. Nenhuma URL de imagem não é uma instrução para inventar uma.
- Se um critério selecionado não aparecer em sua pesquisa de critérios ativos, mantenha-o não resolvido e revise os critérios ativos com o administrador. Não crie atributos nem associe-os a uma ID diferente.
- Um aluno sem opções retornadas ainda pode ter um recurso de preferência com atributos vazios. `products` ou `roles` ausente não significa que o recurso de preferência em si está ausente.

#### Tipos de objeto de aprendizado

As respostas de preferência e de critério têm tipos de recursos primários fixos. Para a descoberta do objeto de aprendizado, o tipo principal é `learningObject`, enquanto `attributes.loType` distingue um curso, um caminho de aprendizado ou uma certificação:

```json
{
  "data": [
    {
      "id": "course:4101",
      "type": "learningObject",
      "attributes": {
        "loType": "course"
      }
    },
    {
      "id": "learningProgram:4201",
      "type": "learningObject",
      "attributes": {
        "loType": "learningProgram"
      }
    },
    {
      "id": "certification:4301",
      "type": "learningObject",
      "attributes": {
        "loType": "certification"
      }
    }
  ]
}
```

Para uma chamada ignorada, copie o `id` retornado completo, como `learningProgram:4201`. Não substitua `learningObject` como seu prefixo de ID. As operações de ignorar aceitam os três tipos de treinamento mostrados aqui, não ajudas de tarefa.

## Campo de recurso e referência de relacionamento

### Campos de pesquisa de produto e função

| Chave ou campo JSON | Tipo | Descrição e uso |
| --- | --- | --- |
| data[].id | String | ID de critério completo; obtenha-o do produto ou GET correspondente |
| data[].type | String | recommendationProduct ou recommendationRole; usá-lo junto com a id |
| data[].attributes.name | String | Nome de exibição do critério |
| data[].attributes.description | Sequência de caracteres, quando presente | Descrição do critério |
| data[].attributes.imageUrl | Sequência de caracteres, quando presente | URL da imagem retornada; um URL do example.com neste guia é ilustrativo |
| níveis | Campo Matriz mostrado na referência da API | As respostas de pesquisa de produto/função não fornecem o nível selecionado do aluno; leia o recurso de preferência para essa informação |
| dados[].relacionamentos.páginas.dados | Matriz de identificadores, quando presente | Vinculação de página com tipo e id retornados; expansão de inclusão sem suporte nessas operações |
| links.self | String | A URL de solicitação de recurso atual |

Não crie um seletor de nível presumindo que `levels` será retornado por uma pesquisa de produto ou função. Use os nomes de nível permitidos e a associação de nível da conta. Essas operações de pesquisa não configuram essa associação.

### Campos de leitura de preferências

| Chave JSON | Tipo | Descrição e uso |
| --- | --- | --- |
| data.id | String | ID de userrecommendationPreferences completa; copiá-la para POST/PATCH corpos de preferência |
| data.type | String | userrecommendationPreferences |
| data.attributes.products | Matriz de objetos inseridos, quando presente | Seleções de produtos ativas para o aluno |
| data.attributes.products[].id | String | ID do produto de GET /recommendationProducts |
| data.attributes.products[].name | Sequência de caracteres, quando presente | Nome para exibição do produto selecionado |
| data.attributes.products[].levels | Matriz de cadeias de caracteres, quando aplicável | Um nível de preferência efetivo se os níveis de produto estiverem ativados |
| data.attributes.roles | Matriz de objetos inseridos, quando presente | Seleções de função ativas para o aluno |
| data.attributes.roles[].id | String | ID da função de GET /recommendationRoles |
| data.attributes.roles[].name | Sequência de caracteres, quando presente | Nome para exibição da função selecionada |
| data.attributes.roles[].levels | Matriz de cadeias de caracteres, quando aplicável | Um nível de preferência efetivo se os níveis de função estiverem ativados |

Somente a família associada usa níveis. Se essa família tiver uma seleção sem um nível armazenado, sua leitura de preferência usará `ADVANCED`. Uma seleção não é uma prova de que o aluno pode acessar todos os treinamentos associados a esse critério.

### Campos de solicitação de preferência

| Chave JSON | Tipo | requisito de POST | uso do PATCH |
| --- | --- | --- | --- |
| dados | Objeto | Obrigatório | Obrigatório |
| data.id | String | Obrigatório; use a autopreferência GET&#39;s data.id | Obrigatório; use a mesma ID de preferência do aluno |
| data.type | String | Obrigatório; userrecommendationPreferences | Obrigatório; userrecommendationPreferences |
| data.attributes | Objeto | Fornecer as famílias de critérios ativados | Fornecer as opções para adicionar ou atualizar |
| data.attributes.products | Matriz de objetos | Não vazio quando os critérios do produto estão habilitados | Omitido/vazio deixa as opções de produtos inalteradas |
| data.attributes.products[].id | String | Necessário em cada opção de produto; copiar da pesquisa de produto | Obrigatório para cada opção de produto fornecida |
| data.attributes.products[].levels | Matriz de cadeia de caracteres | Opcional somente quando os níveis pertencem aos produtos; no máximo um valor | A opção fornecida sem um nível limpa seu nível armazenado |
| data.attributes.roles | Matriz de objetos | Não vazio quando os critérios de função estão habilitados | Omitido/vazio deixa as opções de função inalteradas |
| data.attributes.roles[].id | String | Necessário em cada opção de função; copiar da pesquisa de função | Necessário em cada opção de função fornecida |
| data.attributes.roles[].levels | Matriz de cadeia de caracteres | Opcional somente quando os níveis pertencem a funções; no máximo um valor | A opção fornecida sem um nível limpa seu nível armazenado |

Não envie nomes de critérios globais, descrições, imagens ou relações de página para alterar suas definições por meio de uma gravação de preferência. Use apenas os campos de seleção mostrados aqui. Essas gravações não atualizam habilidades ou pontuações de recomendação.

## Ponto de Extremidade 1

**GET /recommendationProducts**

Carregue o produto ou os critérios de tópico para a seleção de preferências de um aluno. Use pesquisas de ID focadas para ler metadados de critérios já selecionados pelo aluno.

**Aluno:** aluno:read. **Administrador:** Sem Suporte. **Taxa com suporte:** 15 solicitações por minuto. **Corpo da solicitação:** nenhum corpo.

### Pré-requisitos e parâmetros

Para uma lista limpa, a experiência de recomendação deve estar ativa e os critérios do produto devem estar ativados. O administrador possui a configuração de recomendação e os valores ativos; os resultados padrão do aluno também dependem da visibilidade, do acesso ao catálogo e dos mapeamentos de treinamento configurados.

| Parâmetro | Localização e tipo | Obrigatório | Valores padrão ou permitidos | Uso |
| --- | --- | --- | --- | --- |
| ids | Consulta; IDs de string separados por vírgula | Não | Omitido; máximo 10 | Usar as IDs de Produto de recomendação completas dos dados[].id deste ponto de extremidade; IDs de função não são aceitas aqui |
| filter.showAllrecommendationCriteria | Consulta; Booleano | Não | falso; verdadeiro ou falso | Sem IDs, verdadeiro lê todos os critérios de produto ativos para a conta em vez de aplicar a filtragem do catálogo do aluno |
| fields[recommendationProduct] | Consulta; nomes de campos separados por vírgula | Não | Omitido; id, nome, descrição, imageUrl, páginas, níveis | Seleção de campo opcional; ela não está listada na tabela de parâmetros de referência da API desta operação |

Quando há ids presentes, ele escolhe os critérios solicitados diretamente; o parâmetro show-all é ignorado. Uma pesquisa de ID explícita permanece restrita aos critérios do produto ativo na conta, mas não executa a etapa de descoberta de ID visível padrão. Comece com uma chamada clara para verificar a disponibilidade do produto em vez de usar IDs como uma verificação de configuração de recursos.

### Limpar solicitação e resposta

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationProducts
```

**200 OK**, resposta reduzida:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/recommendationProducts"
  },
  "data": [
    {
      "id": "recommendationProduct:2101",
      "type": "recommendationProduct",
      "attributes": {
        "name": "Data Platform",
        "description": "Data preparation and analytics",
        "imageUrl": "https://example.com/images/data-platform.png"
      }
    },
    {
      "id": "recommendationProduct:2102",
      "type": "recommendationProduct",
      "attributes": {
        "name": "Workflow Tools",
        "description": "Process design and automation"
      }
    }
  ]
}
```

Leia o `data[index].id` de cada objeto e confirme `data[index].type = recommendationProduct`. Use essa ID completa em uma seleção de produto ou em uma pesquisa subsequente. Os valores descritivos estão abaixo de `attributes`.

### Pesquisa focalizada e pesquisa totalmente ativa

Copiar IDs da lista de produtos:

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationProducts?ids=recommendationProduct:2101,recommendationProduct:2102
```

Para recuperar os critérios de produto da conta ativa sem a filtragem do catálogo do aluno, omita as IDs e use o parâmetro de consulta pública:

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationProducts?filter.showAllRecommendationCriteria=true
```

A descrição de referência da API menciona um filtro recommendationCriteria. Essa operação não exige um parâmetro adicional; use showAllrecommendationCriteria diretamente como mostrado acima. Ele não inclui valores inativos ou desativados e não concede acesso ao treinamento.

### Paginação, classificação, inclusões e avisos

- Não há suporte para expansão de paginação, classificação ou inclusão. O limite de 10 ID é um limite de lote de consultas, não o tamanho máximo da coleção não filtrada.
- IDs malformadas são rejeitadas. IDs bem formadas que estão ausentes, inativas ou de outra conta são omitidas do resultado; uma pesquisa pode retornar `data: []` com 200.
- Não suponha que o campo de modelo de níveis anunciados esteja preenchido por esta pesquisa. Leia os níveis selecionados nas preferências do aluno e use a associação de nível da conta.
- As definições globais de produto são gerenciadas no aplicativo do administrador. A preferência grava produtos selecionados, que não são renomeados nem editados.
- Leia o vínculo de página opcional somente quando ele estiver presente. Um relacionamento de páginas não adiciona um parâmetro de inclusão.

### Erros e solução de problemas

| Resultado do HTTP | Condição | Solução de problemas |
| --- | --- | --- |
| 401 | Credenciais ou contexto de administrador inválido | [Credenciais e função efetiva](#credentials-and-effective-role) |
| 400 | Critérios de produto não disponíveis em uma lista limpa | [Família de critérios de pesquisa desabilitada](#disabled-lookup-criterion-family) |
| 400 | IDs de produto malformadas | [IDs de critério de pesquisa malformadas](#malformed-lookup-criterion-ids) |
| 400 | Mais de 10 IDs de consulta | [Limite de ID da consulta](#query-id-limit) |
| 400 | Seletor de campo inválido | [Chave do seletor de campo incorreta](#incorrect-field-selector-key) e [valor](#incorrect-field-selector-value) |
| 200 com dados vazios | Nenhum critério ativo correspondente neste resultado | [Pesquisa de critério vazia](#empty-criterion-lookup) |

Para erros de cabeçalho, consulte [Tipos de mídia sem suporte](#unsupported-media-types).

## Ponto de Extremidade 2

**FunçõesGET Recomendações**

Carregue os critérios de função comercial para a seleção de preferência do aluno. Uma função de recomendação pode ser renomeada na interface e não é uma função de permissão de conta do ALM.

**Aluno:** aluno:read. **Administrador:** Sem Suporte. **Taxa com suporte:** 15 solicitações por minuto. **Corpo da solicitação:** nenhum corpo.

### Pré-requisitos e parâmetros

Para uma lista limpa, a experiência de recomendação deve estar ativa e os critérios de função devem estar ativados. O administrador controla a família ativada, os valores ativos e a visibilidade do aluno. Os autores mantêm os mapeamentos de treinamento relevantes.

| Parâmetro | Localização e tipo | Obrigatório | Valores padrão ou permitidos | Uso |
| --- | --- | --- | --- | --- |
| ids | Consulta; IDs de string separados por vírgula | Não | Omitido; máximo 10 | Use as recommendationRole IDs completas dos dados deste ponto de extremidade[].id; IDs de produtos não são aceitas aqui |
| filter.showAllrecommendationCriteria | Consulta; Booleano | Não | falso; verdadeiro ou falso | Sem IDs, verdadeiro lê todos os critérios de função ativa para a conta em vez de aplicar a filtragem do catálogo do aluno |
| fields[recommendationRole] | Consulta; nomes de campos separados por vírgula | Não | Omitido; id, nome, descrição, imageUrl, páginas, níveis | Seleção de campo opcional; ela não está listada na tabela de parâmetros de referência da API desta operação |

Quando ids está presente, o parâmetro show-all é ignorado. As pesquisas explícitas ainda restringem os resultados aos critérios de função ativa na conta, mas ignoram a etapa de descoberta de identificador visível padrão e sua verificação de ativação de função. Usar uma chamada de lista limpa ao verificar a configuração.

### Limpar solicitação e resposta

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationRoles
```

**200 OK**, resposta reduzida:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/recommendationRoles"
  },
  "data": [
    {
      "id": "recommendationRole:3101",
      "type": "recommendationRole",
      "attributes": {
        "name": "Data Analyst",
        "description": "Business analysis and reporting"
      }
    },
    {
      "id": "recommendationRole:3102",
      "type": "recommendationRole",
      "attributes": {
        "name": "Integration Specialist",
        "description": "Connecting business applications"
      }
    }
  ]
}
```

Leia `data[index].id` e `data[index].type = recommendationRole`. Use essas IDs em `attributes.roles` para gravações de preferência, não como atribuições de função de conta de usuário.

### Pesquisa focalizada e pesquisa totalmente ativa

Copiar IDs de função da lista de funções:

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationRoles?ids=recommendationRole:3101,recommendationRole:3102
GET https://learningmanager.adobe.com/primeapi/v2/recommendationRoles?filter.showAllRecommendationCriteria=true
```

Use-os como alternativas separadas. A segunda chamada omite IDs e recupera critérios de função de conta ativos sem a filtragem do catálogo do aluno. Nenhum filtro recommendationCriteria adicional é necessário, mesmo que a descrição de referência da API mencione um.

### Paginação, classificação, inclusões e avisos

- Não há suporte para expansão de paginação, classificação ou inclusão. Uma coleção não filtrada não é uma página de dez registros.
- Falha na validação de IDs de função malformadas. IDs bem formadas ausentes, inativas ou entre contas são omitidas, possivelmente fornecendo uma matriz 200 vazia.
- As pesquisas não fornecem o nível de função selecionado do aluno. As leituras de preferência apresentam o nível selecionado quando os níveis estão associados a funções.
- Se os níveis pertencerem a produtos, não anexe níveis às opções de função em POST ou PATCH.
- Uma função selecionada não concede acesso a treinamento ou permissão para agir como administrador, autor ou outro usuário.

### Erros e solução de problemas

| Resultado do HTTP | Condição | Solução de problemas |
| --- | --- | --- |
| 401 | Credenciais ou contexto de administrador inválido | [Credenciais e função efetiva](#credentials-and-effective-role) |
| 400 | Critérios de função indisponíveis em uma lista limpa | [Família de critérios de pesquisa desabilitada](#disabled-lookup-criterion-family) |
| 400 | IDs de função malformadas | [IDs de critério de pesquisa malformadas](#malformed-lookup-criterion-ids) |
| 400 | Mais de 10 IDs de consulta | [Limite de ID da consulta](#query-id-limit) |
| 400 | Seletor de campo inválido | [Chave do seletor de campo incorreta](#incorrect-field-selector-key) e [valor](#incorrect-field-selector-value) |
| 200 com dados vazios | Nenhum critério ativo correspondente neste resultado | [Pesquisa de critério vazia](#empty-criterion-lookup) |

Para erros de cabeçalho, consulte [Tipos de mídia sem suporte](#unsupported-media-types).

## Ponto de Extremidade 3

**GET /users/{userId}/recommendationPreferences**

Leia as preferências atuais de produto e função do aluno conectado. Use esta chamada antes de um POST de substituição e para confirmar as alterações de preferência compatíveis.

**Aluno:** aluno:read; somente ele. **Administrador:** Sem Suporte. **Taxa com suporte:** 15 solicitações por minuto. **Corpo da solicitação:** nenhum corpo.

### Pré-requisitos e parâmetros

A experiência de recomendação deve ser ativa. Obtenha a ID de usuário do chamador com o mesmo token de aluno:

```http
GET https://learningmanager.adobe.com/primeapi/v2/user
```

Resposta de identidade reduzida:

```json
{
  "data": {
    "id": "89701",
    "type": "user",
    "attributes": {
      "name": "Jordan Lee"
    }
  }
}
```

| Parâmetro | Localização e tipo | Obrigatório | Origem ou valores permitidos | Uso |
| --- | --- | --- | --- | --- |
| userId | Caminho; string | Sim | GET /user: data.id | Deve identificar o próprio aluno do token |
| fields[userrecommendationPreferences] | Consulta; nomes de campos separados por vírgula | Não | id, produtos, funções | Seleção de campo opcional; omita para a resposta de limpeza |

Não há permissão de leitura de usuário arbitrária neste ponto de extremidade. Um token de administrador não pode ler as preferências de outra pessoa por esse caminho.

### Limpar solicitação e resposta

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences
```

**200 OK**, resposta reduzida para uma conta com níveis associados às funções:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences"
  },
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2101",
          "name": "Data Platform"
        },
        {
          "id": "recommendationProduct:2102",
          "name": "Workflow Tools"
        }
      ],
      "roles": [
        {
          "id": "recommendationRole:3101",
          "name": "Data Analyst",
          "levels": [
            "INTERMEDIATE"
          ]
        }
      ]
    }
  }
}
```

Copie `data.id` para o mesmo POST ou PATCH do aluno. O caminho usa `89701`, enquanto o corpo usa o identificador `userRecommendationPreferences:89701` retornado.

Se nenhuma opção for retornada, o recurso de preferência ainda poderá estar presente:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences"
  },
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {}
  }
}
```

Use essa GET para obter a ID do recurso de preferência antes da primeira gravação do aluno. Não trate atributos vazios como um usuário ausente ou um recurso de preferência ausente.

### Paginação, classificação, inclusões e avisos

- Esta é uma leitura de recurso único, sem parâmetros de paginação ou classificação.
- A expansão de inclusão não é compatível. Produtos e funções inseridos em `data.attributes.products` e `data.attributes.roles`.
- Para obter descrições ou imagens, use suas IDs completas em chamadas separadas de produtos ou funções, conforme explicado em [o passo a passo sobre informações relacionadas](#include-support-and-related-information).
- Somente os critérios ativos são retornados como opções de produto e função. Não iguale uma opção ausente a uma definição global ausente.
- Uma seleção armazenada sem um nível lê como `ADVANCED` quando essa família tem níveis habilitados. Os níveis são omitidos para uma família sem associação de nível.
- Esta resposta não lista o treinamento ignorado e não é um feed de resultados de recomendação.

### Erros e solução de problemas

| Resultado do HTTP | Condição | Solução de problemas |
| --- | --- | --- |
| 401 | Credenciais ou contexto de administrador inválido | [Credenciais e função efetiva](#credentials-and-effective-role) |
| 400 | userId é diferente do aluno do token | [IDs de usuário e de preferência somente si](#self-only-user-and-preference-ids) |
| 400 | A experiência de recomendação não está ativa | [O recurso de recomendação não está ativo](#recommendation-feature-not-live) |
| 400 | Seleção de campo inválida | [Chave do seletor de campo incorreta](#incorrect-field-selector-key) e [valor](#incorrect-field-selector-value) |
| 400 | Cabeçalho Accept incorreto | [Tipos de mídia sem suporte](#unsupported-media-types) |

Um recurso de autopreferência existente com atributos vazios é uma leitura bem-sucedida, não um erro para corrigir na interface do administrador ou autor.

## Ponto de Extremidade 4

**POST /users/{userId}/recommendationPreferences**

Crie ou recrie as preferências de produto e função do aluno. **Esta é uma operação de substituição:** as seleções anteriores de produto e função são removidas e substituídas pelo conjunto fornecido.

**Aluno:** aluno:write; somente ele. **Administrador:** Sem Suporte. **Taxa com suporte:** 15 solicitações por minuto. **Corpo da solicitação:** JSON necessário. Use o aluno :read também para descoberta de ID e leitura de retorno.

### Pré-requisitos e IDs para substituição

1. **Desenvolvedor:** use GET /user com o token do aluno para obter userId. Leia GET /users/{userId}/recommendationPreferences e copie seu data.id para o corpo.
2. **Administrador:** confirme se a experiência de recomendação está ativa e identifique cada família de critérios habilitada.
3. **Administrador:** no exemplo principal abaixo, os produtos e as funções devem estar habilitados, com níveis associados às funções.
4. **Desenvolvedor:** obtenha IDs de produto ativas de GET /recommendationProducts e IDs de função ativas de GET /recommendationRoles. Substitua todas as IDs de amostra por esses valores de conta.
5. **Aluno e desenvolvedor:** revise as seleções existentes e a substituição proposta. Inclua todas as opções de produtos e funções que o aluno pretende manter; cada família ativada precisa de pelo menos uma opção.

| Valor de amostra | Substituir por |
| --- | --- |
| ID de usuário do caminho 89701 | GET /user: data.id para o aluno conectado |
| Usuário de corporecommendationPreferences:89701 | preferências de GET self: data.id para o mesmo aluno |
| recommendationProduct:2101 | Uma ID de produto retornada por GET /recommendationProducts |
| recommendationRole:3101 | Uma ID de função retornada por GET /recommendationRoles |
| INTERMEDIÁRIO | O nível de função permitido pretendido do aluno para uma conta em que os níveis de função estão ativados |

As gravações de preferência verificam as IDs de produto e função fornecidas em relação aos critérios ativos da conta. Eles não criam novas definições a partir de nomes ou IDs e não concedem acesso ao treinamento relacionado.

### Parâmetros

| Parâmetro | Localização e tipo | Obrigatório | Uso |
| --- | --- | --- | --- |
| userId | Caminho; string | Sim | A ID de usuário do próprio aluno de GET /user |
| body | Corpo; objeto JSON | Sim | wrapper de dados com a id de preferência retornada, type=userrecommendationPreferences e atributos de escolha de produto/função |

Use a [referência de campo de solicitação](#preference-request-fields) detalhada. O modelo de resumo de referência da API não lista cada atributo de preferência. Mantenha o wrapper de dados completo e as matrizes de atributos mostradas abaixo.

### Método, caminho e corpo pronto para colar

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences
Content-Type: application/vnd.api+json;charset=UTF-8
```

Substitua os IDs de amostra e confirme os pré-requisitos antes de colar este JSON no campo de corpo da solicitação:

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2101"
        }
      ],
      "roles": [
        {
          "id": "recommendationRole:3101",
          "levels": [
            "INTERMEDIATE"
          ]
        }
      ]
    }
  }
}
```

Este exemplo substitui as seleções por um produto e uma função no nível INTERMEDIÁRIO. Não é uma instrução anexar essas opções ao conjunto existente.

### Resposta e confirmação bem-sucedidas

```http
HTTP/1.1 202 Accepted
```

Não há **nenhum corpo de resposta**. A referência de API lista 200 para essa operação; a resposta bem-sucedida é 202 Aceito. Não analise um recurso de preferência atualizado desta resposta.

1. Chame GET /users/89701/recommendationPreferences usando learner:read.
2. Compare as IDs de produto e função devolvidas com a substituição pretendida. As opções omitidas da substituição não são mantidas.
3. Verifique o nível retornado na família associada. Use pesquisas separadas de produto ou função para descrições e imagens.

Exemplo de forma de seleção após a substituição, encurtada:

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2101",
          "name": "Data Platform"
        }
      ],
      "roles": [
        {
          "id": "recommendationRole:3101",
          "name": "Data Analyst",
          "levels": [
            "INTERMEDIATE"
          ]
        }
      ]
    }
  }
}
```

### Corpos para outras configurações de conta

Use apenas a grade que corresponde às famílias habilitadas da conta e à associação de nível. Cada objeto JSON abaixo é um **corpo de substituição**, não uma atualização incremental. O método, as permissões somente para si, o caminho, as etapas de substituição de ID e o procedimento de leitura acima se aplicam a todas as variantes.

#### Produtos somente com níveis de produto

**Pré-requisitos:** critérios de produto habilitados, critérios de função desabilitados e níveis associados a produtos. Obtenha a ID do produto em GET /recommendationProducts.

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2101",
          "levels": [
            "BEGINNER"
          ]
        }
      ]
    }
  }
}
```

#### Funções somente com níveis de função

**Pré-requisitos:** critérios de função habilitados, critérios de produto desabilitados e níveis associados a funções. Obtenha a ID de função de GET /recommendationRoles.

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "roles": [
        {
          "id": "recommendationRole:3101",
          "levels": [
            "INTERMEDIATE"
          ]
        }
      ]
    }
  }
}
```

#### Produtos e funções sem níveis

**Pré-requisitos:** ambas as famílias habilitadas; nenhuma das famílias usa níveis. Obtenha ambas as IDs de seus respectivos pontos de extremidade de pesquisa.

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2101"
        }
      ],
      "roles": [
        {
          "id": "recommendationRole:3101"
        }
      ]
    }
  }
}
```

#### Produtos e funções com níveis de produto

**Pré-requisitos:** ambas as famílias habilitadas; níveis associados a produtos, não funções. Obtenha ambas as IDs de seus respectivos pontos de extremidade de pesquisa.

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2101",
          "levels": [
            "ADVANCED"
          ]
        }
      ],
      "roles": [
        {
          "id": "recommendationRole:3101"
        }
      ]
    }
  }
}
```

Para uma única família habilitada sem níveis, omita o membro de níveis do objeto de escolha dessa família. Não envie uma família desativada para satisfazer uma amostra escrita para uma configuração diferente.

### Paginação, classificação, inclusões e avisos

- Nenhum parâmetro de paginação, classificação ou inclusão é suportado nesta gravação. A leitura retroativa e a pesquisa de metadados são solicitações separadas.
- Cada família habilitada deve ter pelo menos uma opção no POST. Uma matriz vazia não é uma maneira de ignorar uma família habilitada.
- Use uma única entrada por ID de critério. No máximo um nível é aceito, e somente na família associada.
- Mantenha nomes, descrições, URLs de imagem e links de página fora do corpo de gravação. Elas não são atualizações de definições globais.
- Substituir as preferências não limpa a lista de recomendações do aluno para ignorar ou alterar as configurações de recomendação da conta.

### Erros e solução de problemas

| Resultado do HTTP | Condição | Solução de problemas |
| --- | --- | --- |
| 401 | Credenciais incorretas ou função efetiva | [Credenciais e função efetiva](#credentials-and-effective-role) |
| 400 | A ID do caminho ou corpo de preferência não é do chamador | [IDs de usuário e de preferência somente si](#self-only-user-and-preference-ids) |
| 400 | A experiência de recomendação não está ativa | [O recurso de recomendação não está ativo](#recommendation-feature-not-live) |
| 400 | Uma família habilitada está ausente do POST | [Seleções de POST necessárias](#required-post-selections) |
| 400 | Uma família fornecida está desabilitada | [Família de critérios de carga desabilitada](#disabled-payload-criterion-family) |
| 400 | Níveis mapeados para a família errada | [Níveis na família errada](#levels-on-the-wrong-family) |
| 400 | IDs selecionadas inválidas | [IDs de produto ou função selecionadas inválidas](#invalid-selected-product-or-role-ids) |
| 400 | Valores de nível múltiplos ou inválidos | [Vários níveis](#multiple-levels-for-one-choice) e [valor de nível inválido](#invalid-level-value) |
| 400 | Entradas conflitantes para uma ID | [Opções duplicadas conflitantes](#conflicting-duplicate-choices) |
| 400 | Invólucro de corpo, tipos ou JSON inválido | [Objeto de dados ausente](#missing-data-object), [tipo de atributo](#incorrect-attribute-type) e [corpo JSON](#invalid-json-body) |

Para erros de Tipo de Conteúdo e tipo de recurso, consulte [Tipos de mídia sem suporte](#unsupported-media-types) e [Tipo de recurso de preferência não reconhecido](#unrecognized-preference-resource-type).

## Ponto de Extremidade 5

**PATCH /users/{userId}/recommendationPreferences**

Adicione ou atualize as opções de produto ou função selecionadas sem substituir as outras seleções do aluno. As entradas existentes com as IDs fornecidas são atualizadas; novos critérios ativos podem ser adicionados.

**Aluno:** aluno:write; somente ele. **Administrador:** Sem Suporte. **Taxa com suporte:** 15 solicitações por minuto. **Corpo da solicitação:** JSON necessário. Use o aluno :read para descoberta e confirmação.

### Pré-requisitos e parâmetros

1. **Desenvolvedor:** obtenha a userId do chamador de GET /user e a ID de preferência de corpo de preferências de GET self.
2. **Administrador:** confirme se a experiência de recomendação é ao vivo e se a família que está sendo alterada está habilitada.
3. **Administrador:** a amostra principal requer níveis associados a funções.
4. **Desenvolvedor:** copie recommendationRole:3101 de GET /recommendationRoles, substituindo-o pela ID de função de conta ativa pretendida. Use a ID de preferência automática retornada real no corpo.
5. **Aluno e desenvolvedor:** revise a alteração pretendida. Inclua um nível explícito ao reter ou alterar um nível selecionado anteriormente.

| Parâmetro | Localização e tipo | Obrigatório | Uso |
| --- | --- | --- | --- |
| userId | Caminho; string | Sim | Identidade do chamador de GET /user |
| body | Corpo; objeto JSON | Sim | wrapper de dados com a ID de preferência do chamador, type=userrecommendationPreferences, e as opções fornecidas |

O PATCH não exige o fornecimento de todas as famílias habilitadas. Uma matriz de produtos ou funções omitida ou vazia deixa as opções existentes dessa família inalteradas.

### Método, caminho e corpo pronto para colar

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Configuração necessária:** funções habilitadas; níveis associados às funções. Substitua userId, o ID de preferência e o ID de função usando os pontos de extremidade de descoberta acima.

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "roles": [
        {
          "id": "recommendationRole:3101",
          "levels": [
            "ADVANCED"
          ]
        }
      ]
    }
  }
}
```

Isso altera a opção de função fornecida para AVANÇADO. Outras funções e produtos não são removidos por omissão.

### Resposta e confirmação bem-sucedidas

```http
HTTP/1.1 202 Accepted
```

Não há **nenhum corpo de resposta**. A referência de API lista 200; a resposta bem-sucedida é 202 Aceito.

1. Leia GET /users/89701/recommendationPreferences com o aluno:read.
2. Localize a função atualizada por sua ID completa em data.attributes.roles.
3. Confirme se seu nível é AVANÇADO e compare as outras seleções com as preferências de pré-alteração.

Parte reduzida da função da resposta de leitura; outras seleções não são mostradas:

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "roles": [
        {
          "id": "recommendationRole:3101",
          "name": "Data Analyst",
          "levels": [
            "ADVANCED"
          ]
        }
      ]
    }
  }
}
```

### Exemplo de atualização de produto

**Configuração necessária:** produtos habilitados e níveis associados a produtos. Esta é uma configuração alternativa para o exemplo de nível de função principal. Obtenha recommendationProduct:2102 de GET /recommendationProducts; mantenha a mesma identidade de chamador e preferência automática.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences
Content-Type: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2102",
          "levels": [
            "BEGINNER"
          ]
        }
      ]
    }
  }
}
```

Confirme o nível do produto selecionado por meio das preferências de GET self. Outras opções de produto e função são mantidas, a menos que sejam removidas explicitamente por meio do DELETE.

### Definir como padrão o nível de uma função fornecida

**Configuração necessária:** funções habilitadas e níveis associados às funções. Use esse corpo somente quando o aluno pretender o nível padrão em vez da preservação de um nível anterior. Obtenha o ID da função em GET /recommendationRoles e o ID de preferência nas preferências GET self.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences
Content-Type: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "roles": [
        {
          "id": "recommendationRole:3101"
        }
      ]
    }
  }
}
```

Para essa opção fornecida, a omissão de níveis limpa o nível armazenado; uma preferência GET ADVANCED enquanto os níveis de função estão ativados. Isso não remove a opção de função. Para preservar um nível anterior, envie esse valor permitido explicitamente.

### Paginação, classificação, inclusões e avisos

- Não há suporte para paginação, classificação ou expansão de inclusão no PATCH.
- Arrays de família vazios não excluem opções. Use DELETE com IDs de critério selecionados para remoção.
- O nível de opção fornecido não é uma atualização parcial de subcampo: a omissão de níveis não preserva um nível armazenado.
- No máximo, um nível permitido é aceito por critério fornecido. Os níveis devem corresponder à associação de família da conta.
- Use IDs de critério exclusivos no corpo e envie somente os campos de seleção, não os metadados globais.

### Erros e solução de problemas

| Resultado do HTTP | Condição | Solução de problemas |
| --- | --- | --- |
| 401 | Credenciais incorretas ou função efetiva | [Credenciais e função efetiva](#credentials-and-effective-role) |
| 400 | A ID de preferência de caminho ou corpo não é do chamador | [IDs de usuário e de preferência somente si](#self-only-user-and-preference-ids) |
| 400 | A experiência de recomendação não está ativa | [O recurso de recomendação não está ativo](#recommendation-feature-not-live) |
| 400 | Uma família fornecida está desabilitada | [Família de critérios de carga desabilitada](#disabled-payload-criterion-family) |
| 400 | Níveis mapeados para a família errada | [Níveis na família errada](#levels-on-the-wrong-family) |
| 400 | IDs selecionadas inválidas | [IDs de produto ou função selecionadas inválidas](#invalid-selected-product-or-role-ids) |
| 400 | Vários níveis ou níveis inválidos | [Vários níveis](#multiple-levels-for-one-choice) e [valor de nível inválido](#invalid-level-value) |
| 400 | Opções de duplicação conflitantes | [Opções duplicadas conflitantes](#conflicting-duplicate-choices) |
| 400 | Invólucro de corpo, tipo de atributo ou JSON inválido | [Dados ausentes](#missing-data-object), [tipo de atributo](#incorrect-attribute-type) e [corpo JSON](#invalid-json-body) |

A regra de POST da família ausente habilitada não se aplica ao PATCH. Para erros de cabeçalho ou tipo de recurso, consulte [Tipos de mídia sem suporte](#unsupported-media-types) e [Tipo de recurso de preferência não reconhecido](#unrecognized-preference-resource-type).

## Ponto de Extremidade 6

**DELETE /users/{userId}/recommendationPreferences**

Remover as preferências selecionadas de produto ou função do aluno conectado. Esta operação remove seleções pessoais, não as definições de critérios globais da conta.

**Aluno:** aluno:write; somente ele. **Administrador:** Sem Suporte. **Taxa com suporte:** 15 solicitações por minuto. **Corpo da solicitação:** nenhum corpo. A consulta de ids é necessária.

### Pré-requisitos e parâmetros

1. Obtenha a userId do aluno de GET /user com o mesmo token do aluno.
2. Leia GET /users/{userId}/recommendationPreferences para identificar as IDs de produto e função selecionadas a serem removidas. As IDs de produto também vêm de GET /recommendationProducts; as IDs de função vêm de GET /recommendationRoles.
3. Confirme se a remoção é a ação pretendida pelo aluno. A experiência de recomendação deve ser ativa.
4. Preparar no máximo dez IDs de critério completas por solicitação. Use o aluno :read para inspecionar o resultado depois.

| Parâmetro | Localização e tipo | Obrigatório | Uso |
| --- | --- | --- | --- |
| userId | Caminho; string | Sim | ID de usuário do próprio chamador de GET /user |
| ids | Consulta; IDs de string separados por vírgula | Sim | IDs de produto ou função das opções de preferência ou pesquisa de critério de correspondência; máximo de 10; ambos os tipos podem ser combinados |

Use as strings completas, incluindo prefixos recommendationProduct ou recommendationRole. Fornecer nomes, sufixos numéricos ou a ID de recurso de preferência não substitui as IDs de critério.

### Solicitação e resposta

Substitua a ID de usuário de amostra e as IDs de critério antes de usar esta solicitação sem corpo:

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences?ids=recommendationProduct:2101,recommendationRole:3101
```

```http
HTTP/1.1 204 No Content
```

Não há **nenhum corpo de solicitação e nenhum corpo de resposta**. A referência de API lista 200 para esta operação; uma remoção bem-sucedida retorna 204 Sem conteúdo.

### Confirmar o resultado

1. Leia GET /users/89701/recommendationPreferences usando learner:read.
2. Verifique se as IDs de critério pretendidas não estão mais entre as seleções retornadas.
3. Confirme se outras opções que o aluno pretende manter ainda estão presentes.

Se nenhuma opção ativa for retornada, uma resposta reduzida poderá ser:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences"
  },
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {}
  }
}
```

O recurso de preferência pode permanecer presente com atributos vazios. Não espere que o DELETE remova o usuário ou o produto global ou recurso de função.

### Paginação, classificação, inclusões e avisos

- Não há suporte para expansão de paginação, classificação ou inclusão.
- A consulta de ids necessária é uma lista de remoção selecionada, não uma página ou um filtro para uma coleção retornada.
- Excluir uma preferência de critério também remove sua seleção de nível; não há nenhum parâmetro DELETE específico do nível aqui.
- A remoção de uma opção já removida ainda pode ser bem-sucedida com 204. Este status não prova que um critério global foi excluído.
- Não use um valor de ids vazio para limpar todo o recurso de preferência. Obtenha as IDs de critério pretendidas e envie lotes explícitos.
- Esta chamada não limpa o treinamento ignorado nem altera a configuração da recomendação global.

### Erros e solução de problemas

| Resultado do HTTP | Condição | Solução de problemas |
| --- | --- | --- |
| 401 | Credenciais incorretas ou função efetiva | [Credenciais e função efetiva](#credentials-and-effective-role) |
| 400 | userId não é o aluno do chamador | [IDs de usuário e de preferência somente si](#self-only-user-and-preference-ids) |
| 400 | A experiência de recomendação não está ativa | [O recurso de recomendação não está ativo](#recommendation-feature-not-live) |
| 400 | consulta ids omitida | [IDs de DELETE ausentes](#missing-delete-ids) |
| 400 | ids não contém valores utilizáveis | [IDs de DELETE em branco](#blank-delete-ids) |
| 400 | Formato de ID de produto ou função inválido | [IDs de critério de DELETE malformadas](#malformed-delete-criterion-ids) |
| 400 | Mais de 10 IDs de consulta | [Limite de ID da consulta](#query-id-limit) |

## Ponto de Extremidade 7

**POST /recommendationPreferences/learningObjects/{loId}/ignore**

Adicione um objeto de aprendizado à lista de recomendação para ignorar do aluno conectado. Use isso para o pessoal de um aluno. Não recomendamos esse fluxo de trabalho, e não para remover o treinamento da conta.

**Aluno:** aluno:write; lista de ignorados do próprio chamador. **Administrador:** Sem Suporte. **Taxa com suporte:** 15 solicitações por minuto. **Corpo da solicitação:** nenhum corpo.

### Pré-requisitos e parâmetro

1. Use o token do aluno pretendido e uma conta em que a experiência de recomendação esteja ativa.
2. Escolha um treinamento de teste existente cuja exclusão o aluno pretende alterar.
3. Obtenha sua ID completa de GET /learningObjects com o valor filter.loTypes apropriado. Use GET /learningObjects/{id} para inspecionar o treinamento escolhido. A seção [Localizar as IDs necessárias](#find-the-ids-you-need) lista a chamada de descoberta para cada tipo aceito.
4. Os tipos aceitos são curso, programa de aprendizado e certificação. Não envie uma ajuda de tarefa nem renomeie o prefixo de ID da API do Caminho de aprendizado.

| Parâmetro | Localização e tipo | Obrigatório | Formulário de origem e aceito |
| --- | --- | --- | --- |
| loID | Caminho; string | Sim | ID completa da descoberta/detalhe do objeto de aprendizado: curso:4101, programa de aprendizado:4201 ou certificação:4301 |

A operação não tem parâmetro userId. O token de acesso determina a lista ignorada que será alterada.

### Solicitação e resposta sem corpo

Substitua course:4101 pelo ID retornado completo do curso selecionado:

```http
POST https://learningmanager.adobe.com/primeapi/v2/recommendationPreferences/learningObjects/course:4101/ignore
```

```http
HTTP/1.1 202 Accepted
```

Não envie um corpo JSON. A referência de API lista 200 para esta operação; a resposta bem-sucedida é **202 Aceito sem corpo**.

A solicitação verifica apenas se a ID está bem formada, se o tipo é um curso, caminho de aprendizado ou certificação (não uma ajuda de tarefa) e se os Critérios de recomendação estão ativados para a conta; caso contrário, retorna HTTP 400. Ele **não** verifica se o treinamento existe. Uma ID bem formada, mas desconhecida, também retorna 202, portanto, o HTTP 202 confirma que a solicitação foi aceita, não que o treinamento foi encontrado.

Para um caminho de aprendizado ou certificação, use seu próprio identificador completo no mesmo caminho, por exemplo learningProgram:4201 ou certification:4301. Obtenha essas IDs das chamadas de descoberta do objeto de aprendizado correspondentes, não alterando o prefixo de uma ID de curso.

### Confirmar a aceitação e revisar a experiência do aluno

1. Verifique a resposta 202 e mantenha a ID de objeto de aprendizado completa no registro da ação do aplicativo.
2. Para verificar a exclusão, consulte os mesmos objetos de aprendizado do aluno com `POST /learningObjects/query` e `filter.excludeIgnoredRecommendations=true` (consulte o Guia de APIs de catálogo). A lista de ignorar é aplicada somente por essa consulta e somente quando o filtro é `true`; o padrão é `false`. Aplica-se aos tipos de objeto de aprendizado em `filter.loTypes` (padrão `course`) e é ignorado quando `ids` é fornecido. `GET /learningObjects` não aplica a lista de ignorar, portanto, não a use para confirmar a alteração. Este guia não documenta nenhum efeito da lista de ignorados em `GET /recommendations`.
3. Se o aluno optar por remover a exclusão posteriormente, use DELETE nesse mesmo caminho e ID de ignorar.

Não há nenhuma operação de GET de lista de ignorados nesta família de oito operações. As preferências de GET self contêm opções de produto e função, não objetos de aprendizado ignorados.

### Paginação, classificação, inclusões e avisos

- Um objeto de aprendizado é endereçado por chamada. Não há consulta, paginação, classificação ou expansão de inclusão de IDs de lote.
- A operação altera somente a exclusão pessoal do chamador. Isso não exclui nem desativa um curso, remove uma inscrição ou altera o acesso ao catálogo.
- Adicionar uma entrada Ignorar existente não cria uma segunda exclusão para o mesmo aluno e objeto de aprendizado.
- Use a ID do objeto de aprendizado retornada para a conta e o fluxo de trabalho do aluno desejados. Leia o treinamento antes de alterar sua exclusão.
- A configuração de critérios globais e os mapeamentos de treinamento continuam sendo de propriedade do administrador e do autor.

### Erros e solução de problemas

| Resultado do HTTP | Condição | Solução de problemas |
| --- | --- | --- |
| 401 | Credenciais incorretas ou função efetiva | [Credenciais e função efetiva](#credentials-and-effective-role) |
| 400 | ID do objeto de aprendizado malformado | [Formato de ID de objeto de aprendizado inválido](#invalid-learning-object-id-format) |
| 400 | Tipo sem suporte, incluindo jobAid | [Tipo de objeto de aprendizado sem suporte](#unsupported-learning-object-type) |
| 400 | A experiência de recomendação não está ativa | [O recurso de recomendação não está ativo](#recommendation-feature-not-live) |

Nenhuma configuração de administrador ou autor torna jobAid um tipo aceito para essas operações de ignorar.

## Ponto de Extremidade 8

**DELETE /recommendationPreferences/learningObjects/{loId}/ignore**

Remova um objeto de aprendizado da lista de recomendação do aluno conectado para ignorar. Isso remove a exclusão pessoal; não se trata de uma publicação de treinamento, inscrição ou operação de recomendação forçada.

**Aluno:** aluno:write; lista de ignorados do próprio chamador. **Administrador:** Sem Suporte. **Taxa com suporte:** 15 solicitações por minuto. **Corpo da solicitação:** nenhum corpo.

### Pré-requisitos e parâmetro

1. Use o token do aluno pretendido em uma conta em que a experiência de recomendação está ao vivo.
2. Reutilize a ID de objeto de aprendizado completa capturada para a ação ignorar anterior. Sua origem original é GET /learningObjects ou GET /learningObjects/{id}; a seção [Localizar as IDs necessárias](#find-the-ids-you-need) fornece chamadas de descoberta específicas de tipo.
3. Confirme se o aluno pretende remover a exclusão. Os tipos aceitos permanecem como curso, programa de aprendizado e certificação.

| Parâmetro | Localização e tipo | Obrigatório | Uso |
| --- | --- | --- | --- |
| loID | Caminho; string | Sim | Concluir curso, caminho de aprendizado ou ID da certificação obtidos da descoberta/detalhe do objeto de aprendizado e mantidos para a ação ignorar |

Não há parâmetro arbitrary-user e nenhum corpo de solicitação.

### Solicitação e resposta sem corpo

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/recommendationPreferences/learningObjects/course:4101/ignore
```

```http
HTTP/1.1 202 Accepted
```

A referência de API lista 200; a resposta bem-sucedida é **202 Aceito sem corpo**. Não confunda essa resposta com a 204 retornada por DELETE de preferência.

### Confirmar a aceitação e revisar a experiência do aluno

1. Verifique a resposta 202 da solicitação usando a ID do objeto de aprendizado completo pretendido.
2. Atualize o registro do aplicativo da ação de exclusão desse aluno.
3. Para verificar o resultado, consulte os objetos de aprendizado do mesmo aluno com `POST /learningObjects/query` e `filter.excludeIgnoredRecommendations=true`. Outros filtros de consulta e a visibilidade do aluno ainda são aplicados; a remoção de uma exclusão não força o treinamento nos resultados.

Não há nenhum recurso de lista de ignorados para análise. GET /users/{userId}/recommendationPreferences não expõe esse estado de exclusão.

### Paginação, classificação, inclusões e avisos

- Não há suporte para o parâmetro de paginação, classificação, expansão de inclusão ou IDs de lote.
- A remoção de uma entrada para ignorar já removida ainda pode retornar 202 Aceito. A remoção de uma ID inexistente também retorna 202.
- A solicitação não altera as opções de produto ou função do aluno, os critérios globais, a publicação de treinamento ou as inscrições.
- Use o mesmo identificador completo que identificou o treinamento ignorado. Não substitua um título ou um sufixo numérico.

### Erros e solução de problemas

| Resultado do HTTP | Condição | Solução de problemas |
| --- | --- | --- |
| 401 | Credenciais incorretas ou função efetiva | [Credenciais e função efetiva](#credentials-and-effective-role) |
| 400 | ID do objeto de aprendizado malformado | [Formato de ID de objeto de aprendizado inválido](#invalid-learning-object-id-format) |
| 400 | Tipo sem suporte, incluindo jobAid | [Tipo de objeto de aprendizado sem suporte](#unsupported-learning-object-type) |
| 400 | A experiência de recomendação não está ativa | [O recurso de recomendação não está ativo](#recommendation-feature-not-live) |

## Solução de problemas de erros

Use o status HTTP primeiro e depois leia o `title` e o `source.info` retornados quando presentes. O modelo de erro genérico na referência de API mostra `meta.error` e `meta.detail`; as respostas de validação para essas operações usam campos como `status`, `title` e `source`. Não é necessário um recurso `data` ou um wrapper de erros universal para ler o diagnóstico.

Este é um **fragmento de resposta**, não um envelope de erro completo:

```json
{
  "title": "Bad request. Check url, params and headers",
  "source": {
    "info": "User different from requested user Id"
  }
}
```

Aplique as etapas ordenadas para a condição de vinculação. Corrija os problemas de formato de solicitação no aplicativo. A interface do usuário do administrador de uso, autor ou administrador de integração verifica apenas as configurações pertencentes a essa função. Um autor não pode substituir permissões de token, acesso somente automático ou um tipo de identificador sem suporte.

Mensagens com `[...]` indicam uma lista de variáveis de valores no diagnóstico. Preserva o texto retornado real ao solucionar o problema; a ortografia incomum em uma mensagem citada não é um nome de campo de carga.

### Credenciais e função efetiva

**HTTP:** 401. **Título do erro:** `Unauthorized Access` para uma incompatibilidade de função.

**Aplica-se a:** Todas as oito operações.

1. Desenvolvedor: verifique se a autorização contém um token de acesso de aluno válido e se a solicitação usa o host regional atribuído à conta.
2. Administrador de integração: em Aplicativos, verifique as permissões de leitura ou gravação do aluno do aplicativo para esta operação. Uma concessão de administrador não é uma substituição para o acesso do aluno.
3. Desenvolvedor e administrador de integração: autorize o aluno pretendido com as concessões necessárias. Selecionar Aluno na referência da API altera a exibição da documentação, não o token.

**Proprietário da interface do usuário e verificação:** Administrador de Integração > Aplicativos possui permissões de aplicativo. As configurações da conta de administrador ou autor não corrigem um token inválido nem substituem as regras exclusivas.

### Usuário somente próprio e IDs de preferência

**HTTP:** 400. **Título do erro:** `Bad request. Check url, params and headers`.

**Texto ou valor de diagnóstico:**

- `User different from requested user Id`

**Aplica-se a:** Todas as quatro operações de preferência; POST/PATCH também verifique a ID de preferência de corpo.

1. Desenvolvedor: chame GET /user com o mesmo token de aluno e use seu data.id como userId no caminho.
2. Desenvolvedor: chame as preferências de GET e copie seu data.id em um corpo de POST/PATCH. Não use outra ID de usuário ou a ID de usuário simples como a ID de recurso de preferência.
3. Administrador de integração: confirme se o aluno pretendido autorizou o aplicativo. Corrija o contexto do chamador em vez de encaminhar um destino arbitrário em um token de administrador.

**Proprietário e verificação da interface do usuário:** Administrador de Integração > Aplicativos é a verificação de autorização aplicável. O administrador/autor não pode autorizar a edição de outro aluno por meio desses pontos de extremidade.

### O recurso de recomendação não está ativo

**HTTP:** 400. **Título do erro:** `Bad request. Check url, params and headers`.

**Texto ou valor de diagnóstico:**

- `Recommendation Criteria not enabled for the account`
- `Recommendation Criteria not enabled for the account!`

**Aplica-se a:** as preferências de GET/DELETE usam a primeira mensagem; as preferências de POST/PATCH e as operações de ignorar usam a segunda.

1. Administrador: no Recommendations, diferencie a configuração concluída da ativação. Revise a configuração e os dados da conta antes de tomar qualquer decisão de ativação permanente.
2. Sucesso do administrador e do cliente: conclua a preparação dos dados de recomendação documentados e o fluxo de trabalho de configuração da conta, quando necessário. Não peça a um autor para alterar o estado de ativação da conta.
3. Desenvolvedor: tente novamente a GET limpa apropriada do aluno depois que a conta estiver pronta e prepare a gravação usando as IDs atuais e as famílias configuradas.

**Proprietário da interface do usuário e verificação:** Administrador > A Recommendations é proprietária do Go live. A ativação é permanente; não há reversão de API por meio do DELETE de preferência.

### Família de critérios de pesquisa desabilitada

**HTTP:** 400. **Título do erro:** `Bad request. Check url, params and headers`.

**Texto ou valor de diagnóstico:**

- `Product criteria is not enabled for account!`
- `Role criteria is not enabled for account!`

**Aplica-se a:** pesquisa de produto ou função sem IDs explícitas.

1. Administrador: procure no Recommendations o recurso ativo e a família de produtos ou funções habilitados que correspondem ao ponto de extremidade com falha.
2. Desenvolvedor: use a pesquisa para uma família habilitada. Não adicione IDs ou um filtro não documentado apenas para que a verificação de configuração seja bem-sucedida.
3. Administrador: se a família for destinada à experiência do aluno, revise seus valores e configurações ativos antes de repetir a chamada limpa.

**Proprietário da interface do usuário e verificação:** Administrador > O Recommendations controla famílias habilitadas e critérios ativos. Os mapeamentos de treinamento do autor não habilitam uma família de contas desabilitada.

### IDs de critério de pesquisa malformadas

**HTTP:** 400. **Título do erro:** `Incorrect field value`.

**Texto ou valor de diagnóstico:**

- `Invalid product ids: [...]`
- `Invalid role ids: [...]`

**Aplica-se a:** GET /recommendationProducts e GET /recommendationRoles com ids.

1. Desenvolvedor: leia IDs de dados[].id do ponto de extremidade de pesquisa correspondente. Manter cada identificador recommendationProduct ou recommendationRole completo como uma sequência de caracteres.
2. Desenvolvedor: não misture IDs de função em uma pesquisa de produto ou IDs de produto em uma pesquisa de função. Remova nomes, sufixos numéricos e valores malformados.
3. Administrador: se um valor esperado não puder ser redescoberto, verifique seu status ativo no Recommendations. Isso é diferente da correção do formato da ID.

**Proprietário da interface do usuário e verificação:** o desenvolvedor corrige entrada malformada. Admin > Recommendations é relevante apenas para o fato de o critério pretendido estar ou não ativo; nenhuma configuração de interface altera o formato do identificador aceito.

### Limite de ID de consulta

**HTTP:** 400. **Título do erro:** `Bad request. Check url, params and headers`.

**Texto ou valor de diagnóstico:**

- `Max number of ids that can be passed at a time is 10`

**Aplica-se a:** consultas de pesquisa de produto, pesquisa de função e IDs de DELETE de preferência.

1. Desenvolvedor: divida as IDs em lotes de no máximo dez valores separados por vírgula.
2. Desenvolvedor: remova valores em branco ou duplicados antes de enviar; valores repetidos ainda contam para o limite de consultas enviadas.
3. Desenvolvedor: processe o próximo lote como uma solicitação separada e fique dentro da taxa de solicitação publicada. Não adicione um parâmetro de página para aumentar o limite de IDs.

**Proprietário da interface do usuário e verificação:** nenhuma configuração de interface do usuário Administrador/Autor aumenta este limite de consultas. Esta é uma correção de solicitação de propriedade do desenvolvedor.

### Seleções de POST necessárias

**HTTP:** 400. **Título do erro:** `Bad request. Check url, params and headers`.

**Texto ou valor de diagnóstico:**

- `Product criterias missing in payload, but is enabled in account!`
- `Role criterias missing in payload, but is enabled in account!`

**Aplica-se somente a:** POST de preferência. O texto acima é o texto de diagnóstico.

1. Administrador: confirme quais famílias de critérios estão ativadas no Recommendations.
2. Desenvolvedor e aluno: inclua pelo menos uma opção ativa planejada para cada família habilitada no POST de substituição. Obter IDs de produto de GET /recommendationProducts e IDs de função de GET /recommendationRoles.
3. Desenvolvedor: use PATCH quando a ação pretendida for atualizar as opções selecionadas sem substituir o conjunto completo. Não trate uma matriz vazia de família habilitada no POST como opcional.

**Proprietário da interface do usuário e verificação:** Administrador > Recommendations estabelece famílias habilitadas. O desenvolvedor corrige o corpo de substituição; a configuração mínima global do produto da conta não é um requisito para duas opções de aluno.

### Família de critérios de carga desabilitada

**HTTP:** 400. **Título do erro:** `Bad request. Check url, params and headers`.

**Texto ou valor de diagnóstico:**

- `Product criteria not enabled for account`
- `Role criteria not enabled for account`

**Aplica-se a:** POST ou PATCH de preferência quando essa família desabilitada é fornecida.

1. Administrador: identifique a configuração de produto/função habilitada no Recommendations.
2. Desenvolvedor: remova a família desativada do corpo e use o exemplo específico de configuração correspondente. Mantenha as seleções necessárias de POST para as famílias habilitadas.
3. Administrador: se desejar usar uma configuração diferente, revise primeiro a configuração da conta compatível. Não peça ao autor para habilitar uma família por meio de um mapeamento de treinamento.

**Proprietário da interface do usuário e verificação:** Administrador > A Recommendations possui a configuração da família. O desenvolvedor não deve enviar uma família desativada apenas porque ela aparece em um exemplo para outra configuração.

### Níveis na família errada

**HTTP:** 400. **Título do erro:** `Bad request. Check url, params and headers`.

**Texto ou valor de diagnóstico:**

- `Levels must not be mapped to products!`
- `Levels must not be mapped to roles!`

**Aplica-se a:** POST/PATCH de preferência quando os níveis são fornecidos em uma família que não tem associação de nível.

1. Administrador: verifique se os níveis estão associados a produtos, funções ou nenhum dos dois no Recommendations.
2. Desenvolvedor: remova níveis da família não associada. Quando os níveis estiverem ativados, envie no máximo um BEGINNER, INTERMEDIATE ou ADVANCED para cada opção fornecida.
3. Autor: revise os mapeamentos de recomendação do treinamento para a configuração pretendida depois que o administrador confirmar a associação. Isso não autoriza uma associação de carga diferente.

**Proprietário da interface do usuário e verificação:** Administrador > o Recommendations possui associação de nível; as configurações de treinamento do autor possuem mapeamentos de treinamento. Não envie níveis em ambas as famílias.

### IDs de produto ou função selecionadas inválidas

**HTTP:** 400. **Título do erro:** `Bad request. Check url, params and headers`.

**Texto ou valor de diagnóstico:**

- `Invalid product id(s) supplied : [...]`
- `Invalid role id(s) supplied : [...]`

**Aplica-se a:** POST/PATCH de preferência quando as seleções fornecidas não estão entre os critérios de conta ativos.

1. Desenvolvedor: redescubra as IDs por meio do produto ou GET correspondente ao contexto da conta do aluno. Ao usar a opção all-ative, omita ids e use filter.showAllrecommendationCriteria=true.
2. Administrador: no Recommendations, verifique se cada critério pretendido está ativo, e não apenas presente como um valor inativo ou desativado. Valores adicionados recentemente após o início da ativação inativo.
3. Desenvolvedor: substitua IDs obsoletas ou de conta incorreta, mantenha a ID de autopreferência fora do GET e envie apenas as seleções ativas desejadas. Não crie uma ID com base em um nome de critério.

**Proprietário da interface do usuário e verificação:** Administrador > A Recommendations possui valores globais ativos. Os mapeamentos de treinamento do autor não tornam um critério global inativo selecionável por essa gravação.

### Vários níveis para uma opção

**HTTP:** 400. **Título do erro:** `Bad request. Check url, params and headers`.

**Texto ou valor de diagnóstico:**

- `More than one levels supplied : [...]`

**Aplica-se a:** POST/PATCH de preferência quando uma opção fornecida tem mais de um nível.

1. Desenvolvedor e aluno: escolha um nível desejado para o critério e envie uma matriz de níveis de um elemento.
2. Administrador: confirme se os níveis estão associados à família que está sendo alterada. Essa configuração não aumenta o número de níveis por opção de preferência.
3. Desenvolvedor: leia novamente a preferência após a gravação corrigida para verificar o nível e a ID do critério selecionado.

O **proprietário e verificação da interface do usuário:** administrador > Recommendations é a verificação de associação de nível. Nenhuma configuração de interface do administrador/autor torna uma matriz de preferências de vários níveis válida aqui.

### Valor de nível inválido

**HTTP:** 400. **Título do erro:** `Bad request. Check url, params and headers`.

**Texto ou valor de diagnóstico:**

- `Invalid level supplied : [...]`

**Aplica-se a:** POST/PATCH de preferência quando um valor de nível fornecido é inválido.

1. Desenvolvedor: use o valor exato que diferencia maiúsculas de minúsculas BEGINNER, INTERMEDIATE ou ADVANCED em uma matriz de níveis, não um rótulo de exibição traduzido ou um rótulo personalizado.
2. Administrador: verifique se a família tem associação de nível; remova níveis quando não estiverem configurados para essa família.
3. Desenvolvedor: envie o corpo corrigido e confirme o nível efetivo por meio das preferências de GET self.

**Proprietário da interface do usuário e verificação:** Administrador > A Recommendations possui associação. Nem o administrador nem o autor podem adicionar um novo literal de nível de API arbitrário por meio de um rótulo de interface renomeado.

### Opções de duplicação conflitantes

**HTTP:** 400. **Título do erro:** `Bad request. Check url, params and headers`.

**Texto ou valor de diagnóstico:**

- `Conflicting product preferences supplied [...]`
- `Conflicting role preferences supplied [...]`

**Aplica-se a:** POST/PATCH de preferência com entradas conflitantes para o mesmo critério.

1. Desenvolvedor: compare cada ID de critério fornecido e mantenha um objeto de escolha por ID.
2. Desenvolvedor e aluno: resolva níveis diferentes para a mesma ID antes de enviar. Remova metadados descritivos da gravação; envie somente a ID de seleção e o nível aplicável.
3. Desenvolvedor: recrie o corpo de atualização ou de substituição desejado e, em seguida, use uma GET de preferência para confirmar o resultado.

**Proprietário da interface do usuário e verifique:** nenhuma alteração na interface do administrador/autor é necessária para entradas de solicitação duplicadas. O desenvolvedor e o aluno resolvem a seleção pretendida.

### Objeto de dados ausente

**HTTP:** 400. **Título do erro:** `Data object missing`.

**Aplica-se a:** POST/PATCH de preferência quando o wrapper de dados necessário está ausente.

1. Desenvolvedor: use o exemplo completo de JSON independente com um objeto de dados de nível superior, não apenas produtos/funções ou apenas atributos.
2. Desenvolvedor: insira a ID, o tipo e os atributos nos dados. Obtenha o ID de preferência nas preferências de GET e use type=userrecommendationPreferences.
3. Desenvolvedor: confirme se a solicitação foi enviada como JSON com o Tipo de Conteúdo documentado e repita o corpo corrigido.

**Proprietário da interface do usuário e verifique:** nenhuma configuração de interface do administrador/autor corrige um wrapper JSON ausente. Esta é uma correção de carga de propriedade do desenvolvedor.

### Tipo de atributo incorreto

**HTTP:** 400. **Título do erro:** `Field Type incorrect`.

**Aplica-se a:** POST/PATCH de preferência quando um atributo analisado tem um tipo incorreto.

1. Desenvolvedor: mantenha IDs de usuário e de critério como cadeias de caracteres. Envie produtos/funções como matrizes de objetos e níveis de escolha como uma matriz de cadeia de caracteres, não uma cadeia de caracteres de nível escalar.
2. Desenvolvedor: compare o corpo com a seção [Campos de solicitação de preferência](#preference-request-fields) e remova os metadados somente de resposta. Outras formas de corpo malformadas podem produzir um erro de entrada genérico, portanto, não diagnostique apenas por um nome de campo.
3. Desenvolvedor: repita o corpo JSON corrigido e inspecione o status HTTP retornado e as informações de diagnóstico.

**Proprietário da interface do usuário e verificar:** nenhuma configuração de interface do administrador/autor altera os tipos de campo JSON. O desenvolvedor corrige o formato da solicitação.

### Corpo JSON inválido

**HTTP:** 400. **Título do erro:** `Invalid format supplied for attributes/body, please check your input payload`.

**Aplica-se a:** JSON ilegível ou malformado para POST/PATCH de preferência.

1. Desenvolvedor: use um corpo completo pronto para colar. Verifique os nomes e strings de propriedades com aspas duplas, chaves/colchetes equilibrados e a ausência de vírgulas à direita.
2. Desenvolvedor: verifique Content-Type e se o corpo é JSON, não um documento JSON entre aspas ou um campo de formulário.
3. Desenvolvedor: substitua as IDs de amostra pelas IDs de string retornadas da conta e envie a solicitação corrigida.

**Proprietário da interface do usuário e verificação:** nenhuma alteração na interface do administrador/autor corrige a sintaxe JSON. O envolvimento do administrador de integração é necessário apenas para um problema separado de credencial ou permissão.

### IDs de DELETE ausentes

**HTTP:** 400. **Título do erro:** `Missing Parameter`.

**Texto ou valor de diagnóstico:**

- `ids`

**Aplica-se a:** DELETE de preferência quando a consulta de ids necessária está ausente.

1. Desenvolvedor: leia as preferências atuais e identifique as IDs de produto/função selecionadas para remover.
2. Desenvolvedor: adicione uma consulta de ids não vazias com no máximo dez IDs de critério separadas por vírgula completas.
3. Desenvolvedor: não envie corpo JSON e confirme as opções restantes com as preferências de GET.

**Proprietário da interface do usuário e verificar:** nenhuma configuração de interface do administrador/autor substitui um parâmetro de solicitação ausente. O desenvolvedor fornece a consulta.

### IDs de DELETE em branco

**HTTP:** 400. **Título do erro:** `Bad request. Check url, params and headers`.

**Texto ou valor de diagnóstico:**

- `No valid criteria Ids supplied!`

**Aplica-se a:** DELETE de preferência quando a consulta não contém IDs de critério não vazias.

1. Desenvolvedor: não envie um valor de ids vazio como atalho para limpar as preferências.
2. Desenvolvedor e aluno: selecione as opções existentes desejadas nas preferências de si mesmo; se não houver opções a serem removidas, nenhuma solicitação de remoção será necessária.
3. Desenvolvedor: envie IDs explícitas e não vazias em lotes de no máximo dez e leia as preferências.

**Proprietário da interface do usuário e verificação:** nenhuma alteração na interface do administrador/autor é necessária para valores de consulta em branco. O desenvolvedor prepara uma solicitação real de remoção selecionada.

### IDs de critério de DELETE malformados

**HTTP:** 400. **Título do erro:** `Bad request. Check url, params and headers`.

**Texto ou valor de diagnóstico:**

- `Invalid criteria Ids supplied : [...]`

**Aplica-se a:** DELETE de preferência quando uma ID não é um identificador de critérios de produto ou função.

1. Desenvolvedor: copie a recomendação completaIDs de Produto ou de função de recomendação das preferências próprias ou da pesquisa correspondente.
2. Desenvolvedor: não coloque uma ID de usuário, uma ID de recurso de preferência, uma ID de objeto de aprendizado ou um nome de critério nessa consulta.
3. Desenvolvedor: envie as IDs separadas por vírgula corrigidas sem um corpo de solicitação e inspecione as opções restantes posteriormente.

**Proprietário da interface do usuário e verificar:** nenhuma configuração de interface do usuário do Administrador/Autor altera a gramática de ID de critério. Use Admin > Recommendations somente se um valor global pretendido não puder ser redescoberto.

### Formato de ID do objeto de aprendizado inválido

**HTTP:** 400. **Título do erro:** `Bad request. Check url, params and headers`.

**Texto ou valor de diagnóstico:**

- `Either LO id is blank or not as per public api specification`

**Aplica-se a:** ambas as operações de ignorar.

1. Desenvolvedor: obtenha a ID completa do objeto de aprendizado em GET /learningObjects usando o filtro de tipo apropriado e inspecione-a com GET /learningObjects/{id}.
2. Desenvolvedor: use o curso, o programa de aprendizado ou a ID de certificação retornados no loId. Não use um título, um número puro ou um prefixo alterado.
3. Administrador e autor: se o treinamento pretendido não puder ser encontrado durante a descoberta, revise seu acesso ao catálogo e a publicação de treinamento. Essas verificações não reparam uma sequência de caracteres malformada; o desenvolvedor ainda fornece a ID retornada correta.

**Proprietário da interface do usuário e verifique:** o desenvolvedor corrige a formatação da ID. O administrador possui acesso ao catálogo; o autor possui o treinamento e a publicação pretendidos, sem uma substituição de permissão.

### Tipo de objeto de aprendizado não compatível

**HTTP:** 400. **Título do erro:** `Bad request. Check url, params and headers`.

**Texto ou valor de diagnóstico:**

- `Lo type supplied is not valid`

**Aplica-se a:** ambos ignoram operações, incluindo solicitações que usam jobAid.

1. Desenvolvedor: escolha um curso, caminho de aprendizado ou certificação para este fluxo de trabalho ignorar compatível.
2. Desenvolvedor: descubra a ID apropriada por meio de GET /learningObjects com seu valor filter.loTypes explícito e mantenha o prefixo retornado real.
3. Administrador e autor: mantenha as ajudas de tarefa fora deste fluxo de trabalho para ignorar. Não renomeie suas IDs ou altere as permissões da conta para tentar fazer com que este ponto de extremidade as aceite.

**Proprietário da interface do usuário e verificação:** não há nenhuma configuração de interface do usuário Administrador/Autor que habilite jobAid para essas duas operações.

### Chave do seletor de campo incorreta

**HTTP:** 400. **Título do erro:** `Incorrect field key`.

**Aplica-se a:** as três operações GET quando um seletor de campos usa uma chave de recurso inválida.

1. Desenvolvedor: use campos[recommendationProduct], campos[recommendationRole] ou campos[userrecommendationPreferences] para a leitura apropriada.
2. Desenvolvedor: mantenha a ortografia exata do tipo de recurso em vez de uma categoria de interface do usuário renomeada ou um nome de ponto de extremidade pluralizado.
3. Desenvolvedor: remova o seletor e faça uma GET limpa se a seleção de campo não for necessária.

**Proprietário da interface do usuário e verificar:** nenhuma alteração na interface do administrador/autor corrige uma chave de recurso da API. Esta é uma correção de consulta de propriedade do desenvolvedor.

### Valor incorreto do seletor de campo

**HTTP:** 400. **Título do erro:** `Incorrect field value`.

**Aplica-se a:** as três operações GET quando um nome de campo solicitado é inválido.

1. Desenvolvedor: use os nomes de campo listados para esse modelo na tabela de parâmetros do ponto final. Não use um caminho completo de data.attributes como um nome de campo.
2. Desenvolvedor: mantenha a ID de critério incorporada ao executar a correspondência de tipo e ID subsequente.
3. Desenvolvedor: oculte a seleção de campo para uma resposta limpa ao diagnosticar valores ausentes.

**Proprietário da interface do usuário e verificação:** renomear critérios da interface do usuário não adiciona um novo campo da API. Nenhuma configuração de administrador/autor corrige um nome de campo inválido.

### Tipos de mídia não compatíveis

**HTTP:** 400. **Título do erro:** `Unsupported Media Types`.

**Aplica-se a:** solicitações cujos cabeçalhos de mídia não são aceitos para a operação.

1. Desenvolvedor: use Aceitar: application/vnd.api+json;charset=UTF-8 para a resposta.
2. Desenvolvedor: para POST/PATCH de preferência, envie o corpo JSON com Content-Type: application/vnd.api+json;charset=UTF-8. Não adicione um corpo JSON às chamadas ignore ou ao DELETE de preferência somente do caminho.
3. Desenvolvedor: URL de solicitação do Inspect, método, cabeçalhos e o corpo real na referência da API, com os segredos ocultos.

**Proprietário da interface do usuário e verifique:** nenhuma configuração de interface do administrador/autor corrige cabeçalhos de mídia. O desenvolvedor corrige a solicitação HTTP; o administrador de integração verifica as permissões apenas em busca de uma falha de autorização separada.

### Validação de página em paginação não suportada

**HTTP:** 400. **Títulos de erro:** `Page limit exceeded` para um limite fornecido excessivo; `Bad request. Check url, params and headers` para valores de página negativos.

**Texto ou valor de diagnóstico:**

- `10` para um limite excessivo de páginas fornecido.

**Aplica-se a:** um parâmetro de página sem suporte ainda pode falhar na validação; essas operações não implementam paginação.

1. Desenvolvedor: remova a página[limit], a página[offset], a página[cursor] e classifique dessas oito operações em vez de reduzir um tamanho de página e presumir que a resposta seja paginada.
2. Desenvolvedor: use no máximo dez IDs para pesquisas de critério focado ou remoções de preferências. Para uma lista de descoberta de API diferente, siga suas próprias regras de paginação.
3. Desenvolvedor: faça uma solicitação limpa e inspecione o resultado usando a lista correta ou o envelope de um único recurso.

**Proprietário e verificação da interface:** nenhuma configuração de interface do usuário Administrador/Autor habilita a paginação nessa família ou torna válidos valores de página negativos.

### Tipo de recurso de preferência não reconhecido

**HTTP:** 400. **Título do erro:** `Model path doesn't exist`.

**Aplica-se a:** um data.type não reconhecido em um corpo de preferência. Um tipo de recurso registrado diferente pode produzir um erro de entrada genérico.

1. Desenvolvedor: use data.type=userrecommendationPreferences com exatamente essa ortografia.
2. Desenvolvedor: copie a mesma ID de preferência do aluno das preferências de GET e mantenha os produtos/funções dentro de data.attributes.
3. Desenvolvedor: substitua um corpo preparado para outra família de API com o exemplo de preferência autônomo e tente novamente com a permissão correta do aluno.

**Proprietário da interface do usuário e verificar:** a configuração Nenhuma interface do usuário do administrador/autor adiciona um novo tipo de recurso de preferência. O desenvolvedor corrige o corpo.

### Erro de entrada genérico

**HTTP:** 400. **Título do erro:** `Generic Error. Check your input.`.

**Aplica-se a:** outras formas de entrada ou conversões inválidas que não fornecem um diagnóstico mais específico.

1. Desenvolvedor: verifique método, host regional, IDs de caminho, nomes de consulta e estrutura de dados/ID/tipo JSON necessária em relação ao exemplo desta operação.
2. Desenvolvedor: remova parâmetros não suportados e campos de corpo somente de resposta. Reconstrua o corpo com IDs de string e as matrizes documentadas.
3. Desenvolvedor: faça a GET limpa relevante para verificar o chamador e os critérios. Se for necessária ajuda, compartilhe o método/caminho, o status e o diagnóstico redigido, em vez de credenciais ou uma resposta completa do usuário.

**Proprietário da interface do usuário e verifique:** o desenvolvedor corrige a forma da solicitação. Admin > Recommendations é relevante para a configuração da conta; Integration Admin > Applications é relevante para um problema de autorização separado. Nenhum dos dois é um substituto para a entrada válida.

### Pesquisa de critério vazio

**HTTP:** 200. **Resultado:** uma coleção vazia bem-sucedida; nenhum título de erro é esperado.

**Forma de resposta:** `data` é uma matriz vazia.

**Aplica-se a:** pesquisa de produto ou função sem critérios retornados.

1. Desenvolvedor: remova IDs e seleção de campo para testar uma lista limpa. Confirme o mesmo contexto de aluno/conta em vez de interpretar uma pesquisa de ID vazia como um inventário global.
2. Administrador: revise o recurso em tempo real, a família habilitada e os valores ativos no Recommendations. Para a filtragem padrão do aluno, verifique também o acesso ao catálogo do aluno.
3. Autor: verifique os mapeamentos de produto ou função do treinamento pretendido onde os critérios vinculados ao catálogo são esperados.
4. Desenvolvedor: use filter.showAllrecommendationCriteria=true sem ids quando o fluxo de trabalho precisar de critérios de conta ativos em vez do conjunto padrão filtrado pelo aluno. Manter uma correspondência ausente não resolvida em vez de inventar metadados.

**Proprietário da interface do usuário e verificação:** o administrador possui configuração de recomendação, valores ativos e catálogos; o autor possui mapeamentos de treinamento. Uma matriz vazia 200 não é um problema de formato de token e não prova que não existe um critério global.

## Observações importantes sobre o uso

| Tópico | O que lembrar |
| --- | --- |
| Dados pessoais versus dados globais | As gravações de preferência alteram as seleções do aluno. O administrador gerencia valores globais de produto/função e configuração de conta |
| Funções e concessões OAuth | Uma função de recomendação é uma categoria de interesse, não uma função de conta ou uma permissão OAuth |
| segurança do POST | O POST substitui o produto e o conjunto de funções; inclua todas as opções que se destinam a permanecer |
| segurança do PATCH | As matrizes de família omitidas ou vazias não removem as opções. Um nível omitido em uma opção fornecida não limpa o nível armazenado |
| Níveis efetivos | A leitura de preferência usa AVANÇADO para uma seleção sem um nível armazenado quando essa família tem níveis ativados |
| Exclusão | O DELETE de preferência precisa de IDs de critério explícitos. Ignorar DELETE precisa de uma ID de objeto de aprendizado. Nem exclui treinamento global ou critérios de conta |
| Valores ativos | Critérios adicionados recentemente após o início da ativação inativo; a existência apenas na interface do administrador não é suficiente |
| Leituras vazias | IDs de pesquisa ausentes, inativas ou fora do escopo podem ser omitidas. Não use um resultado vazio como prova de exclusão global |
| Informações relacionadas | Produtos/funções são atributos de preferência incorporados. Leia descrições e imagens por meio de pesquisas separadas, não inclua |
| Continuação | Essas oito operações não têm interface de paginação ou cursor. Os cursores usados por outra API não são pontos de verificação de sincronização duráveis |
| Corpos de sucesso | POST/PATCH de preferência e ambas as ações ignorar retornam vazio 202; DELETE de preferência retorna vazio 204 |

Antes de repetir uma alteração após um resultado incerto de rede, verifique o estado relevante e o aluno pretendido. Mantenha uma distinção clara entre substituir opções, remover opções e remover uma exclusão de treinamento.

## Crie fluxos de trabalho comuns

### Configurar uma tela de preferências do aluno

1. **Administrador e Autor:** conclua a configuração de recomendação ao vivo, os valores de critério ativos e os mapeamentos de treinamento pretendidos.
2. **Administrador de Integração:** registre um aplicativo com as permissões de leitura e gravação do aluno necessárias para este fluxo de trabalho.
3. **Desenvolvedor:** chame GET /user e mantenha o data.id do aluno conectado para userId.
4. **Desenvolvedor:** chame as preferências de GET self e mantenha seu data.id para o corpo do POST, mesmo que os atributos atuais estejam vazios.
5. **Desenvolvedor:** carregue as listas de produtos e funções para as famílias habilitadas. Use as listas padrão visíveis para o aluno ou a opção documentada totalmente ativa apropriada à tela de preferências.
6. **Aluno:** escolha produtos, funções e um nível permitido para a família associada.
7. **Desenvolvedor:** envie o corpo de substituição aplicável do Ponto de Extremidade 4 e compare as opções retornadas por meio das preferências de GET self.

Mantenha as chaves de API e os tipos de recursos inalterados se a interface do usuário usar rótulos como Tópicos ou Regiões. Obter IDs de critério das respostas da lista; não derivá-las de nomes para exibição.

### Alterar uma preferência sem perder outras opções

1. Leia o recurso de autopreferência atual e identifique a opção de alterar pelo seu ID completo.
2. Obtenha essa ID de critério na lista de produtos ou funções correspondentes se precisar ser redescoberta.
3. Use o exemplo de PATCH relevante. Omitir opções não relacionadas em vez de enviar um POST de substituição.
4. Inclua o nível efetivo pretendido explicitamente em uma opção habilitada para o nível fornecida.
5. Leia novamente o recurso de preferência e compare a escolha alterada e as opções desejadas para permanecer.

Uma matriz de família vazia em PATCH não é um comando de remoção. Use o fluxo de trabalho de remoção selecionada.

### Remover opções selecionadas em lotes

1. Leia as preferências de GET self e identifique as IDs de produto/função que o aluno deseja remover.
2. Use o DELETE de preferência com no máximo dez IDs separadas por vírgula completas, combinando IDs de produto e função somente onde desejado.
3. Verifique se o 204 vazio foi bem-sucedido e leia o recurso de preferência novamente.
4. Para remoções adicionais, forme o próximo lote explícito das IDs restantes pretendidas.
5. Pare quando as remoções planejadas forem concluídas. Não envie uma consulta de IDs vazia nem implemente um loop de cursor para esta família.

Este fluxo de trabalho remove opções pessoais. As definições de critérios do administrador permanecem separadas.

### Ignorar uma recomendação e remover a exclusão posteriormente

1. Escolha o treinamento existente pretendido para o fluxo de trabalho do aluno e obtenha sua ID na chamada de descoberta de objeto de aprendizado relevante na seção [Localizar as IDs necessárias](#find-the-ids-you-need).
2. Inspect o treinamento escolhido com GET /learningObjects/{id} e mantenha a ID exata retornada e o contexto de tipo.
3. Adicione a exclusão com POST /recommendationPreferences/learningObjects/{loId}/ignore usando o token do aluno e nenhum corpo de solicitação.
4. Verifique a resposta 202 vazia. Para confirmar a exclusão, execute `POST /learningObjects/query` para o mesmo aluno com `filter.excludeIgnoredRecommendations=true`.
5. Se o aluno remover a exclusão, use DELETE no mesmo caminho e a ID completa, novamente sem corpo.

O registro de ação do aplicativo e a interface do aluno são separados da GET de preferência. Essa GET não expõe uma lista de treinamentos ignorados. A remoção de uma exclusão não é um comando para publicar, inscrever-se ou forçar a recomendação do treinamento.

### Ler metadados de preferência mais avançados

1. Comece com as preferências de si mesmo sem seleção de campo ou inclusão.
2. Leia as IDs de produto e função incorporadas em data.attributes.
3. Agrupe as IDs do produto e as IDs da função separadamente em lotes de no máximo dez.
4. Use GET /recommendationProducts?ids=... e GET /recommendationRoles?ids=... com IDs copiadas reais.
5. Corresponde a cada escolha pelo tipo de recurso esperado e sua ID completa. Leia os atributos do objeto de pesquisa correspondente para sua descrição ou URL da imagem.
6. Mantenha uma correspondência ausente não resolvida e verifique os critérios ativos com o administrador em vez de anexar os metadados de outro recurso por posição da matriz.

Consulte [Incluir suporte e informações relacionadas](#include-support-and-related-information) para obter exemplos de solicitação completa e JSON. Essas são chamadas de leitura separadas, não de expansão de inclusão aninhada.

### Preservar o nível desejado durante uma edição

1. Leia a opção de preferência atual e seu nível efetivo para a família associada à conta.
2. Confirme o nível pretendido do aluno antes de alterar essa escolha.
3. Envie o nível explicitamente com a opção fornecida quando a preservação for pretendida.
4. Use a variante de PATCH somente de ID somente quando o aluno pretender o nível padrão.
5. Leia a seleção e compare seu nível. Não confunda limpar um nível com excluir a escolha do critério.

## Preparar para inicialização

- **Administrador:** confirme a experiência de recomendação ao vivo e o ambiente de conta com suporte. Trate a ativação como uma decisão de conta permanente.
- **Administrador:** confirme as famílias habilitadas, os valores ativos e a associação em nível de produto/função. Revise os valores inativos recém-adicionados antes de expô-los no fluxo de seleção do aluno.
- **Autor:** verifique os mapeamentos de treinamento e a publicação pretendidos; o **Administrador** verifica o acesso ao catálogo relevante.
- **Administrador de Integração:** verifique as permissões de leitura e gravação do aluno do aplicativo e a autorização do aluno/conta pretendido.
- **Desenvolvedor:** mantenha IDs de usuário, IDs de preferência, IDs de produto, IDs de função e IDs de objeto de aprendizado distintas. Obtenha-os dos pontos de extremidade de descoberta listados na seção [Localizar as IDs necessárias](#find-the-ids-you-need).
- **Desenvolvedor:** cria um POST de substituição deliberado; use PATCH para as alterações selecionadas e DELETE para as remoções selecionadas.
- **Desenvolvedor:** preserve explicitamente o nível efetivo pretendido ao atualizar uma escolha habilitada para o nível.
- **Desenvolvedor:** lida com respostas de sucesso 202 e 204 vazias sem esperar recursos JSON. Use a repetição de preferência separada, quando aplicável.
- **Desenvolvedor:** use no máximo dez IDs de consulta e fique dentro da taxa publicada. Não adicione parâmetros de paginação, classificação ou inclusão sem suporte.
- **Desenvolvedor:** corresponda os metadados relacionados por tipo e ID, não por índice de matriz, nome ou sufixo numérico. Manipular campos opcionais ausentes sem fabricar valores.
- **Administrador de Desenvolvedor e Integração:** mantenha tokens e dados pessoais fora dos logs, saída de Curl compartilhada, capturas de tela e exemplos de suporte. Use o host regional atribuído à conta.
- **Aluno e desenvolvedor:** use os fluxos de trabalho de substituição, atualização, remoção e ignoração pretendidos com dados de teste antes de usá-los com dados do aluno.

## Perguntas frequentes

**Um token de administrador pode ler ou alterar as preferências de recomendação de um aluno?**
Não. Todas as oito operações desta família são somente do aluno. As leituras e gravações de preferência são somente automáticas; as operações de ignorar usam o próprio aluno do token. O acesso do administrador a outras famílias de API não autoriza essas chamadas.

**Uma função de recomendação é a mesma de uma função de conta do ALM?**
Não. Uma função de recomendação é uma categoria de interesse configurada, como Analista de Dados. Ele não atribui permissões de Aluno, Administrador, Autor ou Administrador de integração e não é uma concessão OAuth.

**Onde posso obter a ID de preferência para o primeiro POST?**
Obtenha a userId do chamador de GET /user e chame GET /users/{userId}/recommendationPreferences. Copie data.id dessa resposta. O recurso de preferência pode ser retornado mesmo quando nenhuma opção estiver presente.

**Devo usar POST ou PATCH?**
Use POST para uma substituição total deliberada das opções de produto e função. Use PATCH para adicionar ou atualizar as opções fornecidas enquanto mantém opções não mencionadas. Use DELETE com IDs de critério para remover as opções selecionadas.

**Por que uma matriz de funções ou produtos vazia não remove as opções no PATCH?**
Uma matriz de família omitida ou vazia deixa as seleções existentes dessa família inalteradas. A remoção é executada com DELETE de preferência e IDs de critério explícitas. Uma família habilitada vazia no POST falha na verificação de seleção obrigatória.

**Por que um nível foi alterado para AVANÇADO?**
Uma opção fornecida sem um nível em PATCH limpa o nível armazenado. Quando essa família tem níveis ativados, a leitura de preferência usa AVANÇADO para uma seleção sem um nível armazenado. Envie o nível desejado explicitamente para preservá-lo.

**Um critério selecionado pode ter vários níveis?**
Não. Aceita-se no máximo um nível por critério fornecido. Os valores permitidos são BEGINNER, INTERMEDIATE e ADVANCED, com o caso exato mostrado aqui.

**Ambos os produtos e funções podem ter níveis na mesma carga?**
Não. A conta associa níveis a produtos ou funções. Envie níveis somente para a família associada; use a configuração do administrador para escolher a variante de corpo correta.

**Por que um critério está ausente em uma pesquisa?**
A lista retornada depende dos valores ativos e, para a descoberta padrão, da filtragem do aluno e do contexto do catálogo. Uma pesquisa de ID focalizada omite IDs ausentes, inativas ou entre contas. O administrador verifica o Recommendations e os valores ativos; o autor verifica os mapeamentos de treinamento relevantes.

**Por que uma pesquisa de ID explícita difere de uma lista limpa?**
IDs explícitas selecionam os critérios de conta ativa solicitados diretamente em vez de usar a descoberta de ID visível padrão. O parâmetro show-all é ignorado com IDs. Use uma lista limpa para verificar a família ativada e os resultados padrão visíveis para o aluno.

**Um aluno pode selecionar critérios fora da lista filtrada padrão?**
As gravações de preferência usam critérios de conta ativos. A opção mostrar tudo documentada sem IDs pode recuperar critérios de conta ativos em vez do conjunto filtrado por catálogo padrão. Uma seleção de critério não concede acesso a todos os treinamentos relacionados.

**Existe um valor na interface do usuário do administrador. Por que ele não está disponível para seleção?**
Verifique seu status ativo, não apenas sua existência. Novos valores de critério adicionados após o início da ativação inativo. O administrador gerencia sua disponibilidade; um POST de preferência não cria nem ativa valores globais.

**Por que a inclusão não tem suporte quando o modelo mostra relações?**
Incluir é um recurso de ponto de extremidade, não uma consequência automática de um modelo com relações. Nenhuma dessas oito expansões de operações inclui caminhos. Produtos e funções são atributos incorporados nas preferências; páginas opcionais são vínculos em respostas de pesquisa. Use leituras de critérios separadas para metadados adicionais.

**Posso paginar uma lista de produtos ou funções?**
Não há suporte para parâmetros de paginação ou classificação nessas operações. O limite de dez IDs se aplica a lotes de consultas focalizados, não a uma página da coleção não filtrada. Não importe o comportamento da página de outra família de APIs.

**As preferências de GET mostram resultados de treinamento ou recomendação ignorados?**
Não. Retorna seleções de produto e função com os níveis aplicáveis. As operações de ignorar não retornam um recurso de ignorar lista. Revise a experiência de recomendação do aluno separadamente ao avaliar esse fluxo de trabalho.

**Posso ignorar uma ajuda de tarefa com esses pontos de extremidade?**
Não. Eles aceitam IDs de curso, programa de aprendizado e certificação. As ajudas de tarefa são rejeitadas e nenhuma configuração de administrador/autor torna a ajuda de tarefa um tipo aceito aqui.

**Posso renomear produtos para tópicos em minha interface do usuário?**
Sim, os rótulos de critérios da conta podem ser renomeados na interface do administrador. Mantenha as chaves de API products/roles, os tipos de recursos recommendationProduct/recommendationRole e as cadeias de ID retornadas inalteradas.

**O DELETE de preferência pode ser desfeito ou colocado em funcionamento?**
Não. Entrar ao vivo é permanente. O DELETE de preferência remove as opções selecionadas do aluno; ele não reverte a configuração de recomendação da conta.

**Por que a lista de referências de API 200 enquanto uma gravação retorna 202 ou 204?**
Procure o status de sucesso listado para a operação neste guia: POST/PATCH de preferência e ambas as ações ignorar retornam vazio 202 Aceito; DELETE de preferência retorna vazio 204 Sem conteúdo. Preferências de leitura através do GET em vez de esperar um recurso JSON na resposta de gravação.

## Recursos adicionais

| Recurso | O que ele abrange |
| --- | --- |
| [Manual do Desenvolvedor do Adobe Learning Manager](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/integration/developer-manual) | Registro de aplicativos, permissões OAuth, convenções de API e fluxos de trabalho gerais de desenvolvedor |
| [Recommendations no Adobe Learning Manager](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/introduction/recommendations-adobe-learning-manager) | Configuração do administrador, preparação de dados, ativação, mapeamentos do autor e fluxos de trabalho de recomendação do aluno |
| [Visão geral de recomendação baseada em IA](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/admin/ai-based-recommendations) | Informações gerais sobre a experiência de recomendação de IA; use a configuração de conta apropriada para os fluxos de trabalho baseados em critérios neste guia |
| [Referência à API do Swagger dos EUA](https://learningmanager.adobe.com/docs/primeapi/v2/) | Escolha o aluno para essas oito operações; use o host dos EUA apenas para uma conta atribuída a essa região |
| [Referência à API do EU Swagger](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | Seletor de função regional e referência de ponto de extremidade para uma conta da UE |
| [Referência da API do Swagger APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | Seletor de função regional e referência de ponto de extremidade para uma conta APAC |
| [Referência da API France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | Seletor de função regional e referência de ponto de extremidade para uma conta da França |

Sempre use o host regional atribuído à conta para autorizações e solicitações. Revise os pré-requisitos para as famílias ativadas antes de usar um corpo JSON de outra configuração de conta.
