---
title: APIs de canal do Adobe Learning Manager - Guia do desenvolvedor
description: Coloque vídeos, assinaturas de canal e discussões do aluno em seus aplicativos.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: channel
guide_version: v3
endpoint_count: 12
http_methods:
  - GET
  - POST
  - DELETE
source-git-commit: 84528e55d88f3f8f69b4aa1bfe46d792fb261a08
workflow-type: tm+mt
source-wordcount: '11693'
ht-degree: 2%
---

# APIs de canal do Adobe Learning Manager

**URLs de solicitação regionais:** os exemplos de solicitação neste guia usam a região dos EUA. Confirme a região da sua conta e use os URLs de solicitação regionais correspondentes. Os exemplos foram testados em uma conta de região dos EUA e não foram testados separadamente nas outras regiões.

**Respostas e limites que se aplicam a cada operação deste guia**

- **Formato do erro.** Uma resposta de erro de API contém o status HTTP, um `title` em inglês e uma mensagem `source.info` com os detalhes. Um campo `code` é retornado apenas para erros “o objeto não existe”. Corresponder no status e `title`.
- **Falhas inesperadas.** Uma falha inesperada no lado do servidor retorna HTTP 400 com o título `Generic Error. Check your input.`
- **Token de acesso rejeitado.** Uma solicitação com um token de acesso inválido, expirado ou de escopo insuficiente é rejeitada pelo serviço de autorização com HTTP 401 e o título `Execution Error` antes de atingir a API.
- **Muitas solicitações.** As taxas de solicitação mostradas na referência da API são rótulos informativos. A taxa aplicada é configurada pela Adobe Learning Manager e pode variar por conta, aplicativo ou usuário. Operações que não têm uma taxa própria podem compartilhar um orçamento de solicitação para cada usuário e método HTTP. Uma solicitação acima do limite foi rejeitada com HTTP 429 e o corpo `{"message":"429 Too many requests"}`, que não segue o formato de erro acima. A resposta inclui `Retry-After` (o número de segundos de espera), `x-rate-limit` (a taxa configurada) e `x-burst` (o burst configurado). Aguarde `Retry-After` e tente novamente mais lentamente e com menor concorrência.

Traga o conteúdo de vídeo selecionado da sua organização para uma experiência de aluno própria. Use as APIs do canal para listar canais e gravações disponíveis, gerenciar assinaturas e curtidas do aluno conectado, exibir discussões e gravar visualizações de vídeo.

Este guia aborda as operações da API de 12 canais. Todas são operações do aluno. Os administradores configuram canais na interface do Adobe Learning Manager; um token de administrador não fornece acesso a esses endpoints.

**Antes de começar:** registre seu aplicativo com as permissões de aluno necessárias. Substitua cada identificador de amostra pelos valores da sua conta e teste assinaturas, comentários, curtidas e veja o rastreamento em uma conta de teste antes de usar os dados do aluno.

[Abra a referência da API Swagger para a região da sua conta](#test-in-the-swagger-api-reference).

## Tabela de conteúdos

1. [Escopo e mapa de recursos](#scope-and-resource-map)
2. [Referência rápida e matriz de funções](#quick-reference-and-role-matrix)
3. [Dependências de configuração de administrador, autor e integração](#admin-author-and-integration-setup-dependencies)
4. [Autenticação, regiões, privacidade e segurança para gravação](#authentication-regions-privacy-and-write-safety)
5. [Convenções, famílias de carga útil, paginação e limites](#conventions-payload-families-pagination-and-limits)
6. [Campo de recurso e referência de relacionamento](#resource-field-and-relationship-reference)
7. [Ponto de extremidade 1: GET /channels](#endpoint-1)
8. [Ponto de extremidade 2: GET /canais/likes](#endpoint-2)
9. [Ponto de extremidade 3: GET /channels/viewed](#endpoint-3)
10. [Ponto de extremidade 4: GET /channels/{id}/comments](#endpoint-4)
11. [Ponto de extremidade 5: POST /channels/{id}/comments](#endpoint-5)
12. [Ponto de extremidade 6: GET /channels/{id}/postStats](#endpoint-6)
13. [Ponto de extremidade 7: GET /channels/{id}/recordings](#endpoint-7)
14. [Ponto de extremidade 8: POST /channels/{id}/subscription](#endpoint-8)
15. [Ponto de extremidade 9: DELETE /channels/{id}/subscription](#endpoint-9)
16. [Ponto de extremidade 10: POST /channels/{id}/upvote](#endpoint-10)
17. [Ponto de extremidade 11: DELETE /channels/{id}/upvote](#endpoint-11)
18. [Ponto de extremidade 12: POST /channels/{id}/view](#endpoint-12)
19. [Solução de problemas de erros](#troubleshoot-errors)
20. [Observações importantes sobre o uso](#important-usage-notes)
21. [Crie fluxos de trabalho comuns](#build-common-workflows)
22. [Resolver problemas e preparar para iniciar](#resolve-issues-and-prepare-for-launch)
23. [Perguntas frequentes](#faq)
24. [Recursos adicionais](#additional-resources)

Para chamadas clean, exatas chaves JSON e leituras sucessivas de recursos relacionados, consulte [Ler informações relacionadas sem inclusão](#read-related-information-without-include).

## Escopo e mapa de recursos

Os canais levam conteúdo de aprendizado informal baseado em vídeo de páginas da Web corporativas e páginas da Confluence Cloud para o Adobe Learning Manager. Essas APIs atendem à experiência de navegação e engajamento do aluno conectado. Elas não criam, editam, sincronizam, ocultam ou excluem definições de canal.

| Recurso ou fluxo de trabalho | Operações | O que seu aplicativo recebe ou altera |
| --- | --- | --- |
| Canais disponíveis | GET /canais | Metadados do canal, estado da assinatura, contagens de atividades e recursos de gravação fornecidos automaticamente |
| Gravações de canal | GET /channels/{id}/recordings | Uma página de URLs de reprodução e metadados de vídeo |
| Curtidas do aluno | GET /canais/curtido; POST/DELETE /canais/{id}/upvote | IDs de publicação curtidas pelo chamador; adicionar ou remover as informações do chamador |
| Exibições do aluno | GET /channels/viewed; POST /channels/{id}/view | Publicar carimbos de data/hora de exibição para o chamador; enviar um evento de exibição |
| Discussões em vídeo | GET/POST /channels/{id}/comments | Ler a primeira página de comentários ou adicionar um comentário |
| Estatísticas de vídeo | GET /channels/{id}/postStats | Contagens de curtir, exibir e comentar, além do estado de curtir específico do chamador |
| Inscrições de canal | POST/DELETE /channels/{id}/subscription | Assine ou cancele a assinatura do chamador |

### Terminologia importante

- **Canal:** uma coleção de vídeos configurada pelo administrador. Seu tipo de recurso público é `channel`.
- **Gravação:** os metadados de um vídeo, representados como `channelRecording`. A ID do recurso de gravação, a ID de gravação de origem e a ID da publicação nas redes sociais são identificadores diferentes.
- **Reunir e postar:** os identificadores de discussão associados a um vídeo do canal. Use o painel e a publicação retornados para essa gravação ao solicitar comentários, estatísticas, curtidas ou exibições.
- **Comentário:** uma entrada de discussão representada como `channelComment`. Uma ID de comentário não é uma ID de publicação.
- **Assinatura:** a escolha do chamador para seguir um canal. Não se trata de um registro ou de uma alteração de configuração de canal.
- **Contexto do aluno:** o contexto efetivo do token de acesso. Manter as funções de administrador ou autor na interface não transforma um token de administrador em um token de aluno.

## Referência rápida e matriz de funções

Todos os caminhos abaixo são relativos ao host regional da sua conta seguido por `/primeapi/v2`. Os nomes e caminhos fazem distinção entre maiúsculas e minúsculas. Os escopos OAuth são concessões de aplicativo, não funções de conta.

| # | Operação | Escopo do aluno | Disponibilidade do administrador | Êxito | Corpo da solicitação |
| --- | --- | --- | --- | --- | --- |
| 1 | GET /canais | aluno:read | Sem suporte | 200 | Sem corpo |
| 2 | GET/canais/curtidas | aluno:read | Sem suporte | 200 | Sem corpo |
| 3 | GET /canais/visualizado | aluno:read | Sem suporte | 200 | Sem corpo |
| 4 | GET /channels/{id}/comments | aluno:read | Sem suporte | 200 | Sem corpo |
| 5 | POST /channels/{id}/comments | aluno:write | Sem suporte | 201 | JSON plano com texto de nível superior |
| 6 | GET /channels/{id}/postStats | aluno:read | Sem suporte | 200 | Sem corpo |
| 7 | GET /channels/{id}/recordings | aluno:read | Sem suporte | 200 | Sem corpo |
| 8 | POST /channels/{id}/subscription | aluno:write | Sem suporte | 200 | Sem corpo |
| 9 | DELETE /channels/{id}/subscription | aluno:write | Sem suporte | 200 | Sem corpo |
| 10 | POST /channels/{id}/upvote | aluno:write | Sem suporte | 200 | Sem corpo |
| 11 | DELETE /channels/{id}/upvote | aluno:write | Sem suporte | 200 | Sem corpo |
| 12 | POST /channels/{id}/view | aluno:write | Sem suporte | 200 | Sem corpo |

A referência de API mostra uma taxa de **15 solicitações por minuto** para cada operação do aluno. Esse valor é um rótulo informativo, não o limite imposto (consulte a nota sobre limites de solicitação na parte superior deste guia). Não há taxa de administração aplicável para essas operações de administrador sem suporte.

### Regras de acesso para ter em mente

- Use `learner:read` para as seis operações GET e `learner:write` para as seis operações que alteram o engajamento. Um workflow de gravação e confirmação também precisa de acesso de leitura para sua solicitação de confirmação.
- Listas de assinaturas, curtidas e postagens exibidas se referem ao chamador atual. Nenhum parâmetro de destino `userId` permite que essas operações atuem para outro aluno.
- Um token de administrador não é um superconjunto de um token de aluno. Use a interface do administrador para gerenciamento de canal e um token de contexto do aluno para essas APIs.
- Uma ID de caminho de canal não substitui o `boardId` e o `postId` correspondentes para um vídeo. Obtenha todos os três no mesmo fluxo de trabalho de canal/gravação.
- Não há nenhuma operação PATCH nesta família. Somente a criação de comentários aceita um corpo JSON.

## Dependências de configuração de administrador, autor e integração

### Ativar e preparar canais

O **Administrador** possui a configuração de canal.

1. Na interface do Administrador, selecione **Configurações de Canais** e habilite o recurso Canal.
2. Na guia **Canais**, selecione **Adicionar canal**. Insira o nome e a descrição do canal, escolha **Página da Web** ou **Página de conferência** e insira a URL de origem.
3. Para o conteúdo da Confluence Cloud, conclua a configuração de autenticação de origem descrita em [Criar Canais](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/admin/create-channels). Mantenha os detalhes da autenticação de origem longe dos exemplos de API e logs compartilhados.
4. Defina **Visível para Alunos** para o canal pretendido. Configure a **Sincronização automática** separadamente. A visibilidade do aluno e a sincronização automática são configurações diferentes.
5. Use **Testar agora** para confirmar se a origem configurada gera vídeos e depois criar ou salvar o canal.
6. Se necessário, defina a cor do tema do canal, a frequência de rastreamento e a profundidade de rastreamento em **Mostrar configurações avançadas**. A interface dá suporte a uma profundidade de rastreamento máxima de 2; essa é uma configuração de rastreamento de origem, não uma profundidade de inclusão de API.
7. Abra a experiência do aluno com um aluno de teste apropriado e confirme se o canal e seus vídeos estão disponíveis.

Os formatos de vídeo de origem compatíveis são MP4 e WebM. A navegação dos canais do aluno depende de um canal visível que contenha pelo menos um vídeo. A lista de canais de API ainda pode conter um canal ativo sem uma lista de gravação preenchida.

### Mapa de dependências de configuração para API

| Proprietário/configuração | Impacto da API | O que verificar |
| --- | --- | --- |
| Administrador: recurso de canal | Disponibilidade da experiência de canais | Configurações de canais; confirmar se o recurso está ativado |
| Administrador: visível para alunos | Se um canal é exposto aos alunos | Abra o canal e inspecione sua visibilidade; verifique-o como o aluno pretendido |
| Administrador: source and Test now | Gravação de metadados e URLs de reprodução | Confirmar a origem gera os vídeos desejados e salva as alterações |
| Administrador: sincronizar automaticamente e rastrear frequência | Como as alterações na origem alcançam o canal | Verificar as configurações de sincronização separadamente da visibilidade |
| Administrador: source content | Quais vídeos permanecem disponíveis | Inspect a origem quando um vídeo desaparece ou não tem URL de reprodução |
| Administrador de integração: registro do aplicativo | Concessões de leitura/gravação do aluno | Aplicativos; registre ou inspecione o aplicativo e seus escopos selecionados |
| Aluno: assinaturas, curtidas e discussão | Contrato específico do chamador | Canais Abertos Todos, Inscrito ou Curtido e a discussão do vídeo |
| Autor: conteúdo de aprendizado formal | Fluxos de trabalho de criação separados | O gerenciamento de canais é uma tarefa do administrador; as permissões de autor não autorizam essas APIs |

### Interface versus limites de API

A interface do Administrador suporta a criação, edição, ocultação, desativação, exclusão e configuração de canais. Essas 12 APIs oferecem suporte ao acesso e ao envolvimento do aluno, não a essas tarefas de gerenciamento.

A interface do aluno fornece as guias **Tudo**, **Inscrito** e **Vinculado**, **Exibir Tudo**, **Assistir Vídeo** e a seção **Iniciar discussão** de um vídeo. Use-a para confirmar uma assinatura, curtir ou comentar com o mesmo aluno usado para a solicitação de API.

Um evento de visualização de canal registra o engajamento informal de vídeo. Não o interprete como uma atualização de nota, resultado de conclusão ou participação no aprendizado formal.

## Autenticação, regiões, privacidade e segurança para gravação

Registre o aplicativo e obtenha um token de acesso OAuth com as concessões do aluno necessárias. Use o host atribuído à sua conta para solicitações de autorização e API.

### Teste na referência da API do Swagger

| Região Conta | Referência da API do Swagger | Host da API |
| --- | --- | --- |
| EUA | [Abrir a referência da API Swagger dos EUA](https://learningmanager.adobe.com/docs/primeapi/v2/) | https://learningmanager.adobe.com |
| UE | [Abrir a referência de API EU Swagger](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | https://learningmanagereu.adobe.com |
| APAC | [Abrir a referência de API do Swagger APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | https://learningmanagerapac.adobe.com |
| França | [Abrir a referência da API France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | https://learningmanagerfr.adobe.com |

1. Abra a referência para a região da sua conta. Em **Selecionar função**, escolha **Aluno** para as operações do canal. Selecionar **Administrador** não concede acesso a essas operações nem altera os privilégios de um token existente.
2. Selecione **Autorizar** e entre na conta de teste correspondente com as concessões de aplicativo necessárias.
3. Expanda o **canal** e selecione a operação. Insira o caminho e os valores de consulta. Para a criação de comentários, cole o corpo JSON separado após substituir os identificadores de exemplo e o texto.
4. Selecione **Experimente!**. Isso envia um pedido real. Use uma conta de teste para comentários, assinaturas, curtidas e rastreamento de exibição.
5. A **URL de Solicitação** do Inspect, o valor de **Curl** gerado e o status e o corpo da resposta. Confirme o host regional, os nomes de paginação simples e os identificadores separados de placa/publicação.
6. Redija tokens, informações pessoais e URLs de vídeo restritos antes de compartilhar URL de solicitação, Curl ou detalhes de resposta. O valor Curl gerado é útil para inspeção; este guia não fornece exemplos de linha de comando.

### Cabeçalhos

Use os seguintes cabeçalhos para solicitações de API:

```http
Authorization: Bearer <access-token
Accept: application/vnd.api+json;charset=UTF-8
```

Para **POST /channels/{id}/comments**, use também:

```http
Content-Type: application/json
```

Os exemplos de HTTP mostram URLs de solicitação completos. As solicitações de assinatura, upvote e view não têm **corpo**. Não adicione um envelope JSON:API a eles.

### Privacidade e menos privilégio

- Mantenha o acesso de cada aluno individual. Não use um token de aluno compartilhado para expor o conteúdo do canal privado a usuários anônimos.
- Retorne somente as informações de conteúdo e compromisso apropriadas para o aluno conectado. IDs de publicação e URLs de vídeo não são concessões de permissão ou links de compartilhamento público.
- Texto de comentário, nomes para exibição, IDs de usuário, curtidas e carimbos de data/hora de exibição podem ser pessoais ou organizacionais. Minimize os registros e os dados em cache.
- Nunca compartilhe tokens de acesso, segredos de aplicativos, detalhes de autenticação de origem ou diagnósticos de resposta que contenham informações pessoais.
- As permissões de autor e o acesso à interface do administrador não substituem as concessões do aluno exigidas por essa família de API.

### Tratamento seguro das alterações

Grave o canal, o painel, a publicação, o aluno e a ação pretendidos antes de uma alteração. Após um tempo limite ou erro, verifique o resultado antes de enviar a mesma alteração novamente, especialmente para a criação de comentários.

Validar seletores de campo de resposta opcionais antes de uma gravação. Um erro de formatação de resposta pode ocorrer após uma alteração já ter sido aplicada. Uma resposta 200 ou 201 com `data: null` não é uma falha de análise JSON, e o controle de exibição requer uma verificação de resultado separada.

## Convenções, famílias de carga útil, paginação e limites

### Obter e usar os identificadores certos

Todas as identificadores de amostra deste guia são fictícias. Substitua-os por identificadores retornados para sua conta. Preservar IDs de recurso como retornadas; não derivar uma ID de publicação dividindo uma ID de gravação.

| Identificador | Onde obter | Onde usá-lo |
| --- | --- | --- |
| ID do canal | GET /channels: data[].id | Substituir {id} em Caminhos de canal |
| ID do painel | GET /channels: data[].attributes.boardId; ou GET /channels/{id}/recordings: data[].attributes.boardId | parâmetro de consulta boardId para comentários, estatísticas, votos favoráveis e visualizações |
| ID da publicação | GET /channels/{id}/recordings: data[].attributes.postId | parâmetro de consulta postId para comentários, estatísticas, votos favoráveis e visualizações; compare com IDs de publicação vinculadas/visualizadas |
| Chave de origem | GET /channels/{id}/recordings: dados[].attributes.sourceKey | sourceKey em GET /channels/{id}/postStats quando a ID da postagem precisa ser resolvida |
| ID do recurso de gravação | GET /channels/{id}/recordings: data[].id; ou GET /channels: included[].id onde type=channelRecording | Correspondência de recursos e cache de aplicativos; não é um caminho de Canal ou entrada de postId |
| ID da gravação de origem | attributes.recordingId de gravação | Identifique os metadados do vídeo de origem; não uma ID de postID ou canal |
| ID do comentário | GET /channels/{id}/comments: dados[].id | Identificar um comentário retornado; esta família não tem nenhuma operação de atualização/exclusão de comentário |
| ID de usuário do chamador | GET /user: data.id | Identifique o chamador atual em seu aplicativo; não há entrada do usuário-alvo nas operações do canal |
| ID de usuário comentarista | GET /channels/{id}/comments: dados[].attributes.userId | Pesquisa de perfil GET /users/{id} autorizada, quando necessário e permitido |

Se `postId` estiver vazio, mas `boardId` e `sourceKey` estiverem disponíveis, chame [postStats](#endpoint-6) e use seu `meta.postId` somente quando ele for retornado. Não envie comentários ou reações com uma ID de publicação inventada.

Os exemplos usam consistentemente o canal `410`, o painel `720` e a postagem `93001`. Esses números não são registros em sua conta.

### Envelopes de recursos e metadados

As listas de recursos usam `data` como uma matriz. Os recursos têm `id`, `type` e `attributes`. Os objetos de canal, gravação e comentário não fornecem um objeto `relationships`.

Várias operações retornam `data: null` com informações úteis em `meta`:

| Operação | Leia estas chaves exatas |
| --- | --- |
| GET /canais | dados[], incluídos[], meta.total, meta.count, meta.limit, meta.offset |
| GET /channels/{id}/recordings | dados[], meta.total, meta.limit, meta.offset |
| GET /channels/{id}/comments | dados[] |
| GET/canais/curtidas | meta.addedPostIds[], meta.total |
| GET /canais/visualizado | meta.viewedPosts[].postId, meta.viewedPosts[].viewedAtMs, meta.total |
| GET /channels/{id}/postStats | meta.likeCount, meta.viewCount, meta.commentCount, meta.isLiked, meta.postId opcional |
| POST/DELETE /channels/{id}/subscription | meta.channel_id |
| POST /channels/{id}/comments; POST/DELETE /channels/{id}/upvote; POST /channels/{id}/view | links.self e dados:null; nenhum recurso criado é fornecido |

Atributos de recurso de valor nulo são omitidos. Manipula campos ausentes separadamente de um valor zero, falso ou cadeia de caracteres vazia. Os recursos de gravação automática aparecem em `included` quando fornecidos, não em `data` na lista de canais.

### Os corpos de solicitação não são uniformes

| Operação | Formato de solicitação | Regra importante |
| --- | --- | --- |
| POST /channels/{id}/comments | Objeto JSON plano com texto de nível superior | Content-Type: application/json; usar uma string não vazia; sem wrapper de dados/tipo/atributos |
| POST/DELETE /channels/{id}/subscription | Somente caminho, sem corpo | Altera a assinatura do chamador |
| POST/DELETE /channels/{id}/upvote | Valores de consulta Path e boardId/postId, sem corpo | Ambos os parâmetros de consulta são necessários |
| POST /channels/{id}/view | Valores de consulta Path e boardId/postId, sem corpo | Enviar ambos os valores para controle de solicitações |

Para comentários, o espaço em branco ao redor é cortado. Somente o valor de nível superior `text` é usado; outros campos de corpo não selecionam um usuário, canal ou publicação diferente. Forneça uma sequência de caracteres JSON mesmo que outros valores JSON possam ser convertidos em texto. Um JSON nulo explícito não é um comentário apropriado.

### Paginação e limites

| Operação | Limite padrão | Deslocamento padrão | Limite aplicado | Informações de paginação |
| --- | --- | --- | --- | --- |
| GET /canais | 100 | 0 | 1-500 | meta.total/contagem/limite/deslocamento |
| GET/canais/curtidas | 200 | 0 | 1-500 | meta.total; deslocamento gerenciado pelo chamador |
| GET /canais/visualizado | 200 | 0 | 1-500 | meta.total; deslocamento gerenciado pelo chamador |
| GET /channels/{id}/recordings | 20 | 0 | 1-500 | meta.total/limit/offset |
| GET /channels/{id}/comments | Corrigido os 20 primeiros | Fixo 0 | Não selecionável pelo chamador | Nenhum parâmetro de paginação ou próximo link |

As quatro operações paginadas se aplicam por padrão quando `limit` ou `offset` é omitido. Os limites abaixo de 1 se tornam 1; os limites acima de 500 se tornam 500; os deslocamentos negativos se tornam 0. Envie limites positivos práticos e deslocamentos não negativos em vez de depender de correção.

Use **simples** `limit` e `offset`, não `page[limit]`, `page[offset]` ou `page[cursor]`. Os nomes de página[...] não controlam essas páginas. O fornecimento de página[limite] acima de 10 pode produzir um erro de limite de Página excedido, mesmo que o limite simples correto ofereça suporte a até 500; remova o parâmetro incorreto em vez de reduzir o limite de Canal para 10.

Nenhuma operação de Canal gera `links.next`. Após processar uma página, avance o deslocamento simples de acordo com o limite aplicado. Use `meta.limit` quando ele estiver presente; caso contrário, use o limite solicitado após a correção de 1 a 500. Pare quando a página solicitada estiver vazia. Não use uma gravação de fallback `meta.total` sozinha como prova de que todos os vídeos foram recuperados.

Os valores devem ser números inteiros que se ajustam à entrada de inteiros da solicitação. Deslocamentos muito grandes podem causar erros aritméticos de deslocamento. As posições de paginação não são pontos de verificação de sincronização duráveis; cursores de outras famílias de API não podem ser usados aqui.

### Classificação, filtros e campos esparsos

Não há suporte para `sort`, `ids`, filtro de nome de canal, filtro somente de inscrição ou filtro de data nessas operações. Adicioná-los não fornece esses comportamentos de seleção.

Use `isSubscribed` da lista de canais para criar uma exibição Inscrita. Fazer interseção de IDs de postagem vinculadas com valores de `postId` de gravação disponíveis para criar uma exibição Vinculada. Não suponha que a lista vinculada contenha apenas gravações de canal ou que cada publicação listada ainda esteja disponível.

As gravações fornecidas automaticamente com a lista de canais são reunidas em grupos de atividades classificados por carimbo de data/hora publicado em ordem decrescente. Não se trata de uma ordenação global em todos os canais. O ponto de extremidade de gravação dedicado preserva sua ordem retornada; as outras listas não estabelecem uma ordem selecionável pelo cliente.

As respostas de leitura podem usar seletores de campo esparso, como `fields[channel]`, `fields[channelRecording]` e `fields[channelComment]`. Selecione nomes nas tabelas de campos na Seção 6. Os recursos `id` e `type` permanecem fora dos atributos e a seleção de campos não filtra `meta`.

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels?limit=20&offset=0&fields[channel]=name,state,boardId,isSubscribed&fields[channelRecording]=title,url,channelId,boardId,postId,sourceKey
```

Manter os atributos de identificador necessários para a próxima operação. Teste os seletores de campo em uma solicitação de leitura antes de usá-los em uma solicitação de gravação.

### Ler informações relacionadas sem incluir

A expansão `include` solicitada **não tem suporte** por nenhuma operação de Canal. Isso se aplica às duas funções: as operações do aluno não expandem os caminhos solicitados e as operações em si não estão disponíveis no contexto do administrador. Não há caminhos de inclusão aninhados ou polimórficos nesta família.

As gravações automáticas de `included` em GET /channels não significam que há suporte para um parâmetro `include=recordings`. Mantenha a chamada limpa primeiro e, em seguida, recupere informações adicionais com o endpoint apropriado.

**Etapa 1: leia os canais sem inclusão.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels?limit=20&offset=0
```

Este exemplo abreviado mostra a associação entre um canal e uma gravação fornecida automaticamente:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels?limit=20&offset=0"
  },
  "data": [
    {
      "id": "410",
      "type": "channel",
      "attributes": {
        "name": "Product briefings",
        "boardId": 720,
        "state": "ACTIVE",
        "isSubscribed": false
      }
    }
  ],
  "included": [
    {
      "id": "rec-410-a1111111-2222-4333-8444-555555555555",
      "type": "channelRecording",
      "attributes": {
        "title": "Quarterly product briefing",
        "url": "https://video.example.com/briefings/product-001.mp4",
        "channelId": 410,
        "boardId": 720,
        "postId": "93001",
        "sourceKey": "d02b6598-349a-4d2f-a0c1-1953d8e4a0e1"
      }
    }
  ],
  "meta": {
    "total": 1,
    "count": 1,
    "limit": 20,
    "offset": 0
  }
}
```

**Etapa 2: corresponder recursos e campos de associação.**

Localize o canal em `data[]` por seu `(type,id)`: `(channel,410)`. Localize os objetos de gravação em `included[]` por sua própria `(type,id)`. Compare o `attributes.channelId` numérico da gravação com a ID do canal expressa como o mesmo texto de identificador. Não coincidir com a posição da matriz, por `boardId` sozinho ou por `id` sem `type`.

`boardId`, `postId`, `sourceKey` e `channelId` são atributos, não vinculações de relação. Um objeto `relationships` ausente não estabelece que o canal, quadro ou publicação correspondente não existe.

**Etapa 3: recuperar uma página de gravação dedicada.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/recordings?limit=20&offset=0
```

Leia os `data[].attributes.boardId`, `postId` e `sourceKey` da gravação. Para mais vídeos, avance `offset`. As gravações automáticas da lista de canais não são uma exportação completa de gravação.

**Etapa 4: recuperar estatísticas e discussão para essa postagem.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/postStats?boardId=720&postId=93001
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/comments?boardId=720&postId=93001
```

Estatísticas em `meta`. Os comentários estão em `data[]`, cada um com `type=channelComment`. Se o ID da publicação precisar de resolução, envie a chave de origem da gravação:

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/postStats?boardId=720&sourceKey=d02b6598-349a-4d2f-a0c1-1953d8e4a0e1
```

Use `meta.postId` somente se for retornado. Contagens zero sem uma ID de publicação não são provas de que uma publicação real não tem atividade.

**Etapa 5: recupere um perfil de usuário somente quando necessário e permitido.**

Os comentários já fornecem `attributes.userName`, `initials` e `userId`. Se uma pesquisa de perfil autorizada for necessária, use a ID de usuário retornada com GET /users/{id}; use GET /user para o chamador. Adicionar `include=user` a uma chamada de Canal não executa essa pesquisa.

Todas as atividades de gravação mantêm o tipo de recurso `channelRecording`. `activityType` não é um tipo de recurso polimórfico ou um substituto para `type` na correspondência de recursos.

## Campo de recurso e referência de relacionamento

### Atributos de canal

A raiz `id` é uma cadeia de caracteres e `type` é `channel`. Os seguintes nomes pertencem a `attributes`.

| Campo | Valor JSON | Significado e manuseio |
| --- | --- | --- |
| nome | String | Nome para exibição do canal |
| descrição | String | Descrição do canal; pode estar vazio |
| isSubscribed | Booleano | Se o chamador atual se inscreve |
| habilitado | Booleano | Estado de configuração de canal associado à sincronização automática; não é um teste de visibilidade em si mesmo |
| estado | String | Os canais listados têm estado ATIVO |
| boardId | Inteiro | ID da placa para discussão em vídeo; use como boardId e não como a ID do canal |
| recordingCount | Inteiro | Contagem que acompanha o conjunto de gravações obtido; não usar como total garantido de vídeos ativos completos |
| newCount | Inteiro | Contagem de novas atividades de gravação fornecida; pode ser zero |
| deletedCount | Inteiro | Contagem de atividades de gravação excluída fornecida; pode ser zero |
| summaryLabel | Cadeia de caracteres quando presente | Não fornecido por essas respostas; não requer que seja exibido |
| cor | String | Cor do tema do canal, como uma cor hexadecimal |

### Atributos de gravação

A raiz `id` é uma ID de recurso de gravação opaca, como `rec-410-a1111111-2222-4333-8444-555555555555`. `type` é `channelRecording`.

| Campo | Valor JSON | Significado e manuseio |
| --- | --- | --- |
| título | String | Título do vídeo; um título alternativo pode ser fornecido |
| alto-falante | String | Texto de exibição do alto-falante; pode estar vazio |
| tag | String | Texto da categoria de vídeo; pode estar vazio |
| durationSeconds | Inteiro | Duração em segundos quando fornecida |
| url | String | URL de reprodução; vazio para uma gravação excluída |
| status | String | O status do registro; o status ausente assume ATIVO como padrão; DELETADO identifica a deleção |
| isDeleted | Booleano | Se a gravação está marcada como excluída |
| isNew | Booleano | Marcador de atividade; páginas de gravação dedicadas usam falso |
| activityType | String | categoria de atividade ATIVA, NOVA ou EXCLUÍDA; páginas de gravação dedicadas usam ATIVA |
| publishDateMs | Inteiro | Tempo em milissegundos; pode recorrer a createdDateMs |
| createdDateMs | Inteiro | Tempo em milissegundos quando fornecido |
| channelId | Inteiro | ID do canal pai; associado à ID da cadeia de caracteres do recurso de canal |
| channelName | String | Nome para exibição do canal pai |
| boardId | Inteiro | ID do quadro de discussão |
| sourceKey | String | Chave de pesquisa de origem; use com postStats se uma ID de post precisar de resolução |
| postId | String | ID de publicação para comentários, estatísticas, curtidas e exibições; pode estar vazio |
| recordingId | String | Identificador de gravação de origem; não intercambiável com root id ou postId |

Use a manipulação numérica compatível com 64 bits para milissegundos de época e IDs numéricas de canal/placa. Não restrinja-os a uma representação de marca de data/hora de 32 bits. Carimbos de data/hora zero ou inválidos podem ser omitidos; não trate a omissão como a época do Unix.

O conjunto de gravação automático pode conter listas de atividades sobrepostas. Os recursos que compartilham o mesmo `(type,id)` mantêm sua primeira ocorrência fornecida, portanto, `isNew` e `activityType` não são marcadores duráveis de estado não lido ou de alimentação de alteração. Inspect `isDeleted` e `url` antes de oferecer reprodução.

### Atributos de comentário

`type` é `channelComment` e a raiz `id` é a ID de comentário.

| Campo | Valor JSON | Significado e manuseio |
| --- | --- | --- |
| texto | String | Texto do comentário; pode estar vazio |
| userId | String | ID de usuário do comentarista quando fornecido |
| userName | String | Nome de exibição; é possível fornecer um fallback genérico |
| iniciais | String | Exibir iniciais; é possível fornecer um fallback |
| dateCreated | String | Data de criação do comentário quando fornecido |

### Relações e metadados

Esses três modelos de recursos não têm campos de relacionamento. Não compile caminhos `relationships.board`, `relationships.post` ou `relationships.user` de nomes de atributo.

`meta.viewedPosts` contém objetos comuns com `postId` e `viewedAtMs`; eles não são recursos JSON:API com seus próprios `type`/`id`. `meta.likedPostIds` é uma lista de cadeias de caracteres pós-ID. Preserve essa distinção ao correspondê-las aos atributos de gravação.

## Ponto de Extremidade 1

**GET/canais**

### Finalidade

Leia os metadados do canal e o estado da assinatura do aluno conectado. A resposta também pode conter recursos de gravação e contagens de atividades fornecidos automaticamente.

| Função | Disponibilidade | Escopo do OAuth | Taxa suportada | Incluir suporte |
| --- | --- | --- | --- | --- |
| Aluno | Compatível | aluno:read | 15 solicitações/minuto | Nenhuma expansão solicitada; os recursos de gravação são fornecidos automaticamente |
| Administrador | Sem suporte | Não se aplica | Não se aplica | Operação indisponível |

### Parâmetros

| Parâmetro | Localização | Obrigatório | Padrão | Valores e manipulação |
| --- | --- | --- | --- | --- |
| limite | Consulta | Não | 100 | Número inteiro; corrigido para 1-500 |
| offset | Consulta | Não | 0 | Número inteiro; os valores negativos tornam-se 0 |
| campos[canal] | Consulta | Não | Todos os atributos fornecidos | Nomes de campos de canal separados por vírgula da Seção 6 |
| fields[channelRecording] | Consulta | Não | Todos os atributos fornecidos | Nomes de campos de gravação separados por vírgula da Seção 6 |

### Solicitação e resposta

Comece com uma chamada limpa. A segunda solicitação seleciona explicitamente a primeira página.

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels
GET https://learningmanager.adobe.com/primeapi/v2/channels?limit=20&offset=0
```

Resposta Ilustrativa 200 para a solicitação de paginação explícita:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels?limit=20&offset=0"
  },
  "data": [
    {
      "id": "410",
      "type": "channel",
      "attributes": {
        "name": "Product briefings",
        "description": "Recorded product briefings and knowledge-sharing sessions.",
        "isSubscribed": false,
        "enabled": true,
        "state": "ACTIVE",
        "boardId": 720,
        "recordingCount": 1,
        "newCount": 0,
        "deletedCount": 0,
        "color": "#1F7A69"
      }
    }
  ],
  "included": [
    {
      "id": "rec-410-a1111111-2222-4333-8444-555555555555",
      "type": "channelRecording",
      "attributes": {
        "title": "Quarterly product briefing",
        "speaker": "Jordan Lee",
        "tag": "Product",
        "durationSeconds": 900,
        "url": "https://video.example.com/briefings/product-001.mp4",
        "status": "ACTIVE",
        "isDeleted": false,
        "isNew": false,
        "activityType": "ACTIVE",
        "publishedDateMs": 1767225600000,
        "createdDateMs": 1767139200000,
        "channelId": 410,
        "channelName": "Product briefings",
        "boardId": 720,
        "sourceKey": "d02b6598-349a-4d2f-a0c1-1953d8e4a0e1",
        "postId": "93001",
        "recordingId": "a1111111-2222-4333-8444-555555555555"
      }
    }
  ],
  "meta": {
    "total": 1,
    "count": 1,
    "limit": 20,
    "offset": 0
  }
}
```

Ler IDs de canal de `data[].id`. Ler `boardId` do canal ou de seus atributos de gravação. A gravação de valores `postId`, não de suas IDs de gravação raiz, são entradas para operações de engajamento de vídeo.

### Paginação, classificação e informações relacionadas

Avançar o `offset` simples por `meta.limit`; não há próximo link ou cursor. Por exemplo, após o deslocamento 0 com limite 20, solicite o deslocamento 20. `meta.count` descreve a página channel-ID selecionada e `meta.total` descreve a lista channel-ID ativa.

Não há parâmetro de classificação ou filtro com suporte. Use `isSubscribed` para criar uma exibição Inscrita a partir dos canais retornados. A expansão de inclusão solicitada não é compatível com os alunos; o contexto de administrador não pode chamar a operação. Consulte [o manual de chamada limpa](#read-related-information-without-include) para correspondência automática de recursos incluídos.

### Erros e advertências

| Condição | HTTP / mensagem | Recuperação |
| --- | --- | --- |
| Contexto de token incorreto | 401; Acesso Não Autorizado | [Autenticação e função](#authentication-and-role) |
| Entrada numérica ou de paginação inválida | 400 | [Entrada de paginação e numérica](#paging-and-numeric-input) |
| Seleção de campo inválida | 400; Chave/valor de campo incorreto | [Seleção de campo](#field-selection) |
| Não é possível recuperar informações do canal | 503; Serviço Indisponível | [Serviço indisponível](#service-unavailable) |

Uma página de canal vazia tem `data: []`. Um canal ativo pode ser retornado com `enabled: false`; esse campo não é um teste de visibilidade autônomo.

O conjunto de gravação automático é solicitado como uma página inicial de 100 gravações comuns por canal, além de listas de atividades fornecidas. As informações de gravação/atividade podem ficar incompletas enquanto a solicitação de canal é bem-sucedida. Use o ponto de extremidade de gravação dedicado para páginas de vídeo sucessivas e não interprete `recordingCount` como um total de vídeo ativo completo garantido.

## Ponto de Extremidade 2

**GET/canais/curtidas**

### Finalidade

Recuperar as IDs da publicação aprovadas pelo aluno conectado. Use essas IDs com os metadados de gravação disponíveis para criar uma Exibição vinculada.

| Função | Disponibilidade | Escopo do OAuth | Taxa suportada | Incluir suporte |
| --- | --- | --- | --- | --- |
| Aluno | Compatível | aluno:read | 15 solicitações/minuto | Não compatível |
| Administrador | Sem suporte | Não se aplica | Não se aplica | Operação indisponível |

### Parâmetros

| Parâmetro | Localização | Obrigatório | Padrão | Valores e manipulação |
| --- | --- | --- | --- | --- |
| limite | Consulta | Não | 200 | Número inteiro; corrigido para 1-500 |
| offset | Consulta | Não | 0 | Número inteiro; os valores negativos tornam-se 0 |

### Solicitação e resposta

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/liked?limit=20&offset=0
```

Resposta ilustrativa 200:

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/liked?limit=20&offset=0"
  },
  "meta": {
    "likedPostIds": ["93001"],
    "total": 1
  }
}
```

Leia `meta.likedPostIds`, não `data[].id`. Corresponda essas cadeias de caracteres com `attributes.postId` nos recursos de gravação obtidos de GET /channels/{id}/recordings ou fornecidos automaticamente com GET /channels.

### Paginação, classificação e informações relacionadas

Avançar o deslocamento simples pelo limite de solicitação aplicado. Não há `meta.limit` ou próximo link nesta resposta. `meta.total` descreve a lista completa de IDs de postagens vinculadas antes que esta página seja selecionada.

Não há suporte para classificação, filtro de ID ou expansão de inclusão. A resposta não contém títulos de vídeo, URLs ou uma relação de postagem JSON:API. Recuperar gravações disponíveis separadamente e comparar suas IDs de publicação.

### Erros e advertências

| Condição | HTTP / mensagem | Recuperação |
| --- | --- | --- |
| Contexto de token incorreto | 401; Acesso Não Autorizado | [Autenticação e função](#authentication-and-role) |
| Entrada numérica ou de paginação inválida | 400 | [Entrada de paginação e numérica](#paging-and-numeric-input) |
| Seleção de campo inválida | 400; Chave/valor de campo incorreto | [Seleção de campo](#field-selection) |
| A solicitação não pode ser concluída | 400; Erro Genérico. Verifique sua entrada. | [Erros genéricos de solicitação](#generic-request-errors) |

A lista de ID de publicação vinculada não está restrita a publicações de gravação de canal. Não é uma verificação de exclusão ou visibilidade e uma ID listada não autoriza o acesso à sua publicação. Mostrar apenas as gravações correspondentes disponíveis no fluxo de trabalho do canal do aluno. Uma lista vazia é representada por `meta.likedPostIds: []` e `meta.total: 0`, enquanto `data` permanece nulo.

## Ponto de Extremidade 3

**GET/canais/visualizados**

### Finalidade

Recupere os carimbos de data/hora de exibição da publicação de gravação associados ao aluno conectado. Corresponda cada ID de publicação aos metadados de gravação disponíveis para apresentar o engajamento de vídeo anterior.

| Função | Disponibilidade | Escopo do OAuth | Taxa suportada | Incluir suporte |
| --- | --- | --- | --- | --- |
| Aluno | Compatível | aluno:read | 15 solicitações/minuto | Não compatível |
| Administrador | Sem suporte | Não se aplica | Não se aplica | Operação indisponível |

### Parâmetros

| Parâmetro | Localização | Obrigatório | Padrão | Valores e manipulação |
| --- | --- | --- | --- | --- |
| limite | Consulta | Não | 200 | Número inteiro; corrigido para 1-500 |
| offset | Consulta | Não | 0 | Número inteiro; os valores negativos tornam-se 0 |

### Solicitação e resposta

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/viewed?limit=20&offset=0
```

Resposta ilustrativa 200:

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/viewed?limit=20&offset=0"
  },
  "meta": {
    "viewedPosts": [
      {
        "postId": "93001",
        "viewedAtMs": 1767867300000
      }
    ],
    "total": 1
  }
}
```

`meta.viewedPosts` contém objetos comuns, não recursos JSON:API. Leia cada `postId` e `viewedAtMs`; o carimbo de data/hora é uma época em milissegundos. Obtenha os metadados do vídeo correspondente em GET /channels/{id}/recordings e compare `attributes.postId`.

### Paginação, classificação e informações relacionadas

Avançar o deslocamento simples pelo limite de solicitação aplicado. Não há próximo link, cursor ou ordem de classificação selecionada pelo chamador. A expansão Sem inclusão é suportada no contexto do aluno; o contexto do administrador não pode chamar a operação. A lista de exibição não expande a publicação, o canal ou o perfil do aluno.

### Erros e advertências

| Condição | HTTP / mensagem | Recuperação |
| --- | --- | --- |
| Contexto de token incorreto | 401; Acesso Não Autorizado | [Autenticação e função](#authentication-and-role) |
| Entrada numérica ou de paginação inválida | 400 | [Entrada de paginação e numérica](#paging-and-numeric-input) |
| Seleção de campo inválida | 400; Chave/valor de campo incorreto | [Seleção de campo](#field-selection) |
| Não é possível recuperar as informações de exibição | 400; Erro Genérico. Verifique sua entrada. | [Erros genéricos de solicitação](#generic-request-errors) |

Um carimbo de data/hora pós-visualizado não é a duração observada, uma porcentagem de conclusão ou uma nota. Mantenha-o separado do relatório formal de andamento. Depois de POST /channels/{id}/view, leia esta lista para confirmar as informações de exibição da postagem de destino; não confie apenas no status do POST.

## Ponto de Extremidade 4

**GET /channels/{id}/comments**

### Finalidade

Recupere os primeiros 20 comentários de uma postagem de gravação, com informações de exibição do comentarista quando disponíveis.

| Função | Disponibilidade | Escopo do OAuth | Taxa suportada | Incluir suporte |
| --- | --- | --- | --- | --- |
| Aluno | Compatível | aluno:read | 15 solicitações/minuto | Não compatível |
| Administrador | Sem suporte | Não se aplica | Não se aplica | Operação indisponível |

### Parâmetros

| Parâmetro | Localização | Obrigatório | Padrão | Valores e manipulação |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | Nenhum | ID de canal de dados GET /channels[].id. Não é usado para selecionar o vídeo: `boardId` e `postId` fazem isso, e a API não verifica se eles pertencem a este canal |
| boardId | Consulta | Não; enviar para a publicação de destino | Cadeia de caracteres vazia | Correspondência de attributes.boardId de gravação |
| postId | Consulta | Não; enviar para a publicação de destino | Cadeia de caracteres vazia | Correspondendo attributes.postId de gravação; não gravando data.id |
| fields[channelComment] | Consulta | Não | Todos os atributos fornecidos | Comente os nomes de campo da seção 6 |

Obtenha o par placa/publicação de GET /channels/{id}/recordings para o canal selecionado. Embora os parâmetros de consulta tenham padrões vazios, esses padrões não identificam a discussão em vídeo que você deseja exibir.

### Solicitação e resposta

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/comments?boardId=720&postId=93001
```

Resposta ilustrativa 200:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/comments?boardId=720&postId=93001"
  },
  "data": [
    {
      "id": "61001",
      "type": "channelComment",
      "attributes": {
        "text": "The rollout checklist was useful. Thank you.",
        "userId": "48213",
        "userName": "Jordan Lee",
        "initials": "JL",
        "dateCreated": "2026-01-08T10:15:00.000Z"
      }
    }
  ]
}
```

Leia `data[].attributes.text` para exibição e `data[].id` para identificar o comentário. O comentarista `userId` poderá ser usado com uma pesquisa GET /users/{id} autorizada se forem necessárias mais informações de perfil; prefira os campos de exibição fornecidos quando forem suficientes.

### Paginação, classificação e informações relacionadas

Esta operação recupera uma primeira página fixa de 20 comentários no deslocamento 0. Ele não tem suporte a limite, deslocamento, classificação, próximo link ou cursor exposto. Adicionar deslocamento/limite simples não recupera páginas de comentários posteriores.

Não há relações de comentário ou caminhos de inclusão compatíveis. Uma ID de usuário dentro de atributos não é `relationships.user.data`, e adicionar include=user não recupera um perfil de usuário.

### Erros e advertências

| Condição | HTTP / mensagem | Recuperação |
| --- | --- | --- |
| Contexto de token incorreto | 401; Acesso Não Autorizado | [Autenticação e função](#authentication-and-role) |
| Seleção de campo inválida | 400; Chave/valor de campo incorreto | [Seleção de campo](#field-selection) |
| A solicitação não pode ser concluída | 400; Erro Genérico. Verifique sua entrada. | [Erros genéricos de solicitação](#generic-request-errors) |

Nomes para exibição e iniciais podem usar fallbacks genéricos. Uma matriz de comentários vazia também pode ocorrer quando as informações de comentários não podem ser interpretadas. Verifique a discussão do mesmo vídeo na interface do aluno antes de concluir que não há comentários.

A ID do caminho do canal não substitui o par placa/post do vídeo. Mantenha todos os identificadores associados à mesma gravação retornada e não trate uma ID de caminho como uma permissão para acessar uma publicação arbitrária.

## Ponto de Extremidade 5

**POST /channels/{id}/comments**

### Finalidade

Adicione um comentário a uma publicação de gravação como o aluno conectado. Esta é a única operação de corpo JSON da família.

| Função | Disponibilidade | Escopo do OAuth | Taxa suportada | Incluir suporte |
| --- | --- | --- | --- | --- |
| Aluno | Compatível | aluno:write | 15 solicitações/minuto | Não compatível |
| Administrador | Sem suporte | Não se aplica | Não se aplica | Operação indisponível |

As solicitações de confirmação de retorno também exigem o aluno :read. Uma criação bem-sucedida retorna **201 Criado**, sem nenhum recurso de comentário recém-criado na resposta.

### Antes de enviar

1. **Administrador de Integração:** confirme que o aplicativo tem aluno:write, mais aluno:read para as chamadas de descoberta e confirmação.
2. **Administrador:** verifique se o canal pretendido está visível, se sua origem é aprovada no **Teste agora** e se o vídeo está disponível para o aluno em teste.
3. **Aluno:** abra o vídeo pretendido e sua seção **Iniciar discussão** para confirmar o contexto de discussão apropriado.
4. Recupere a ID do canal de GET /channels e seu par board/post correspondente de GET /channels/{id}/recordings.
5. Substitua o canal de amostra 410, a placa 720, após 93001, e o texto de exemplo. Os identificadores de amostra não identificam registros em sua conta.

### Parâmetros e corpo

| Parâmetro ou campo | Localização | Obrigatório | Padrão | Valores e manipulação |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | Nenhum | ID do canal de GET /channels. Não é usado para selecionar a postagem: `boardId` e `postId` fazem isso, e a API não verifica se eles pertencem a este canal |
| boardId | Consulta | Não; enviar para a publicação de destino | Cadeia de caracteres vazia | Correspondência de attributes.boardId de gravação |
| postId | Consulta | Não; enviar para a publicação de destino | Cadeia de caracteres vazia | Correspondência de attributes.postId de gravação |
| texto | Corpo JSON, nível superior | Sim, para um comentário válido | Nenhum | Cadeia de caracteres de comentário não em branco; o espaço em branco ao redor é cortado |

Não colocar texto em `data.attributes`. Outros campos de corpo são ignorados e não selecionam um aluno ou publicação diferente. Envie uma string JSON, não nula, um número, um booleano, uma matriz ou um objeto: os valores podem ser convertidos em texto em vez de rejeitados para o tipo JSON.

### Método e caminho

```http
POST https://learningmanager.adobe.com/primeapi/v2/channels/410/comments?boardId=720&postId=93001
Content-Type: application/json
Accept: application/vnd.api+json;charset=UTF-8
```

### Corpo JSON pronto para colar

```json
{
  "text": "The rollout checklist was useful. Thank you."
}
```

Esse objeto JSON simples é o corpo de solicitação público completo. Ele não precisa de um tipo, ID ou wrapper de relações.

### Resposta e confirmação

Resposta **201 Criada** ilustrativa:

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/comments?boardId=720&postId=93001"
  }
}
```

1. Solicite GET /channels/410/comments com a mesma boardId e postId usando o mesmo aluno.
2. Procure o novo texto e suas informações de comentarista. As IDs de comentário vêm de `data[].id` nessa leitura, não da resposta de POST.
3. Se o comentário não estiver nas primeiras 20 entradas, inspecione a seção **Iniciar discussão** do vídeo na interface do aluno. Não publique uma duplicata apenas porque a primeira página da API corrigida não a mostrou.
4. Após um erro de tempo limite ou de resposta, verifique essa discussão antes de tentar novamente.

### Paginação, classificação, erros e avisos

A criação não tem paginação, classificação ou expansão de inclusão. A operação não está disponível no contexto de administrador.

| Condição | HTTP / mensagem | Recuperação |
| --- | --- | --- |
| Texto ausente ou somente espaço em branco | 400; Solicitação incorreta. Verifique o URL, os parâmetros e os cabeçalhos; source.info: o texto do comentário é obrigatório | [Texto do comentário](#comment-text) |
| Corpo JSON malformado | 400; Formato inválido fornecido para atributos/corpo, verifique sua carga de entrada | [corpo JSON](#json-body) |
| Tipo de conteúdo incorreto | 400; Tipos de mídia não suportados | [Tipos de mídia](#media-types) |
| Contexto de token incorreto | 401; Acesso Não Autorizado | [Autenticação e função](#authentication-and-role) |
| Seleção de campo de resposta inválida | 400; Chave/valor de campo incorreto | [Seleção de campo](#field-selection) |
| A solicitação de comentário não pode ser concluída | 400; Erro Genérico. Verifique sua entrada. | [Erros genéricos de solicitação](#generic-request-errors) |

Um corpo ausente ou sem texto de nível superior não pode criar um comentário válido. Erros opcionais no campo de resposta podem ocorrer após o envio de um comentário; portanto, sempre execute uma verificação de resultados antes de outra tentativa.

## Ponto de Extremidade 6

**GET /channels/{id}/postStats**

### Finalidade

Recupere as contagens como, de exibição e de comentários de uma publicação de gravação, além de se o aluno atual a curtiu. Você também pode usar uma chave de origem para obter uma ID de publicação ausente.

| Função | Disponibilidade | Escopo do OAuth | Taxa suportada | Incluir suporte |
| --- | --- | --- | --- | --- |
| Aluno | Compatível | aluno:read | 15 solicitações/minuto | Não compatível |
| Administrador | Sem suporte | Não se aplica | Não se aplica | Operação indisponível |

### Parâmetros

| Parâmetro | Localização | Obrigatório | Padrão | Valores e manipulação |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | Nenhum | ID do canal de GET /channels. Não é usado para selecionar a postagem: `boardId` e `postId` (ou `sourceKey`) fazem isso, e a API não verifica se eles pertencem a este canal |
| boardId | Consulta | Não; enviar para uma pesquisa útil | Cadeia de caracteres vazia | Correspondência de attributes.boardId de gravação |
| postId | Consulta | Não | Cadeia de caracteres vazia | Correspondência de attributes.postId; de gravação tem precedência sobre sourceKey |
| sourceKey | Consulta | Não | Cadeia de caracteres vazia | Correspondência de attributes.sourceKey; usado com boardId quando postId está ausente ou vazio |

Envie a boardId com a ID da publicação ou a chave de origem da gravação selecionada. Se postId for fornecido, sourceKey não o substituirá.

### Solicitações e respostas

Usar o ID da publicação quando estiver disponível:

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/postStats?boardId=720&postId=93001
```

Use a chave de origem quando uma ID de publicação precisar ser resolvida:

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/postStats?boardId=720&sourceKey=d02b6598-349a-4d2f-a0c1-1953d8e4a0e1
```

Resposta ilustrativa 200:

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/postStats?boardId=720&postId=93001"
  },
  "meta": {
    "likeCount": 3,
    "viewCount": 12,
    "commentCount": 1,
    "isLiked": false,
    "postId": "93001"
  }
}
```

Ler estatísticas de `meta`, não de atributos de recurso. A resposta de pesquisa da chave de origem pode conter `meta.postId`; use essa ID retornada com o painel para comentários e reações.

### Informações de pesquisa ausentes

Quando nenhuma ID de postagem está disponível ou a pesquisa de chave de origem não resolve uma, a resposta pode ser 200 com zero contagens e isLiked=false, sem `meta.postId`. Esse resultado abreviado mostra esse caso:

```json
{
  "data": null,
  "meta": {
    "likeCount": 0,
    "viewCount": 0,
    "commentCount": 0,
    "isLiked": false
  }
}
```

Não deduza desse resultado que uma publicação real e acessível não tem atividade. Recupere as identificadores da gravação novamente e confirme o vídeo desejado na interface do aluno antes de enviar uma gravação.

### Paginação, classificação, informações relacionadas e erros

As estatísticas são um único resultado de metadados, sem paginação, classificação ou expansão de inclusão. Não há nenhum recurso de postagem relacionado no incluído e nenhum caminho de relacionamento polimórfico.

| Condição | HTTP / mensagem | Recuperação |
| --- | --- | --- |
| Contexto de token incorreto | 401; Acesso Não Autorizado | [Autenticação e função](#authentication-and-role) |
| Seleção de campo inválida | 400; Chave/valor de campo incorreto | [Seleção de campo](#field-selection) |
| Não é possível recuperar as estatísticas | 503; Serviço Indisponível | [Serviço indisponível](#service-unavailable) |

Uma ID de caminho de canal não executa a pesquisa de postagem sozinha. Mantenha o par quadro/publicação correspondente e use `meta.isLiked` com o mesmo aluno ao confirmar um voto favorável ou sua remoção.

## Ponto de Extremidade 7

GET /channels/{id}/recordings

### Finalidade

Recupera uma página de metadados de gravação do canal selecionado. Use esse ponto final para páginas de vídeo sucessivas em vez de tratar as gravações automáticas da lista de canais como uma exportação completa.

| Função | Disponibilidade | Escopo do OAuth | Taxa suportada | Incluir suporte |
| --- | --- | --- | --- | --- |
| Aluno | Compatível | aluno:read | 15 solicitações/minuto | Não compatível |
| Administrador | Sem suporte | Não se aplica | Não se aplica | Operação indisponível |

### Parâmetros

| Parâmetro | Localização | Obrigatório | Padrão | Valores e manipulação |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | Nenhum | ID de canal de dados GET /channels[].id |
| limite | Consulta | Não | 20 | Número inteiro; corrigido para 1-500 |
| offset | Consulta | Não | 0 | Número inteiro; os valores negativos tornam-se 0 |
| fields[channelRecording] | Consulta | Não | Todos os atributos fornecidos | Gravar nomes de campos da Seção 6; manter IDs necessárias para o compromisso |

### Solicitação e resposta

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/recordings?limit=20&offset=0
```

Resposta ilustrativa 200:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/recordings?limit=20&offset=0"
  },
  "data": [
    {
      "id": "rec-410-a1111111-2222-4333-8444-555555555555",
      "type": "channelRecording",
      "attributes": {
        "title": "Quarterly product briefing",
        "speaker": "Jordan Lee",
        "tag": "Product",
        "durationSeconds": 900,
        "url": "https://video.example.com/briefings/product-001.mp4",
        "status": "ACTIVE",
        "isDeleted": false,
        "isNew": false,
        "activityType": "ACTIVE",
        "publishedDateMs": 1767225600000,
        "createdDateMs": 1767139200000,
        "channelId": 410,
        "channelName": "Product briefings",
        "boardId": 720,
        "sourceKey": "d02b6598-349a-4d2f-a0c1-1953d8e4a0e1",
        "postId": "93001",
        "recordingId": "a1111111-2222-4333-8444-555555555555"
      }
    }
  ],
  "meta": {
    "total": 1,
    "limit": 20,
    "offset": 0
  }
}
```

Use `attributes.postId` e `boardId` para as discussões e reações no vídeo. Use `sourceKey` com postStats se a ID da publicação estiver vazia. Não use a ID de gravação raiz como ID de publicação ou ID de canal.

### Paginação, classificação e informações relacionadas

Avançar o deslocamento simples por `meta.limit`. Não há próximo link ou cursor. O `meta.total` relatado pode retornar ao tamanho da página de gravação atual; portanto, não use esse fallback como uma contagem de vídeo completo.

Não há classificação solicitada ou expansão de inclusão. O ponto de extremidade preserva a ordem de gravação retornada e fornece recursos de gravação em `data[]`, não em relações expandidas de quadro, publicação ou usuário. Use os pontos finais de estatísticas/comentários separados com os identificadores da gravação.

### Erros e advertências

| Condição | HTTP / mensagem | Recuperação |
| --- | --- | --- |
| Contexto de token incorreto | 401; Acesso Não Autorizado | [Autenticação e função](#authentication-and-role) |
| Entrada numérica ou de paginação inválida | 400 | [Entrada de paginação e numérica](#paging-and-numeric-input) |
| Seleção de campo inválida | 400; Chave/valor de campo incorreto | [Seleção de campo](#field-selection) |
| Não é possível recuperar informações de canal ou gravação | 503; Serviço Indisponível | [Serviço indisponível](#service-unavailable) |

Uma página vazia retorna `data: []`. Um 503 não é prova de que um canal não existe; obtenha novamente a ID do canal e inspecione sua configuração antes de tirar essa conclusão.

As páginas de gravação dedicadas usam `isNew=false` e `activityType=ACTIVE`. Inspect `status`, `isDeleted` e a URL de reprodução separadamente. As gravações excluídas têm um URL vazio; não ofereça reprodução para elas. Os carimbos de data/hora de milissegundos exigem manipulação numérica com capacidade para 64 bits.

## Ponto de Extremidade 8

**POST /channels/{id}/subscription**

### Finalidade

Inscreva o aluno conectado a um canal. Isso não altera a definição do canal ou a assinatura de outro aluno.

| Função | Disponibilidade | Escopo do OAuth | Taxa suportada | Incluir suporte |
| --- | --- | --- | --- | --- |
| Aluno | Compatível | aluno:write | 15 solicitações/minuto | Não compatível |
| Administrador | Sem suporte | Não se aplica | Não se aplica | Operação indisponível |

### Antes de enviar

1. **Administrador de integração:** confirme o aluno:write; as solicitações de descoberta e de leitura também precisam do aluno:read.
2. **Administrador:** prepare um canal visível e confirme sua disponibilidade de origem/vídeo na interface Canais.
3. **Aluno:** selecione o canal pretendido em GET /channels. Substitua a amostra 410 por sua `data[].id` e use o mesmo aluno para a gravação e confirmação.

### Parâmetros e solicitação

| Parâmetro | Localização | Obrigatório | Padrão | Valores e manipulação |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | Nenhum | ID de canal de dados GET /channels[].id |

**Nenhum corpo.** Não há parâmetros de consulta necessários.

```http
POST https://learningmanager.adobe.com/primeapi/v2/channels/410/subscription
```

Resposta ilustrativa 200:

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/subscription"
  },
  "meta": {
    "channel_id": "410"
  }
}
```

A chave retornada é `meta.channel_id`, com um sublinhado. Ele identifica o canal de destino, não um recurso de assinatura ou uma nova ID de usuário.

### Confirmar o resultado

1. Leia GET /channels novamente com o mesmo aluno, paginando conforme necessário para localizar o destino `data[].id`.
2. Confirme `attributes.isSubscribed=true` nesse canal.
3. Na interface do aluno, verifique **Canais Inscritos** para o canal.
4. Após um tempo limite ou erro, execute esta leitura de volta antes de outra solicitação de assinatura.

### Paginação, classificação, informações relacionadas e erros

A gravação não tem paginação, classificação ou expansão de inclusão. A resposta fornece `data:null` e metadados, não um objeto de assinatura relacionado. O acesso de administrador não é compatível.

| Condição | HTTP / mensagem | Recuperação |
| --- | --- | --- |
| Contexto de token incorreto ou acesso negado | 401; Acesso Não Autorizado | [Autenticação e função](#authentication-and-role) |
| Seleção de campo de resposta inválida | 400; Chave/valor de campo incorreto | [Seleção de campo](#field-selection) |
| Solicitação rejeitada | 400; usar o título e as informações retornadas | [Erros genéricos de solicitação](#generic-request-errors) |
| Falha no processamento da solicitação | 500; Erro interno | [Erros genéricos de solicitação](#generic-request-errors) |
| Serviço indisponível | 503; Serviço Indisponível | [Serviço indisponível](#service-unavailable) |

Não adicione uma ID de usuário de destino ou um corpo JSON para inscrever uma pessoa diferente. Uma confirmação de metadados não é o campo de estado de assinatura atual; confirme o estado por meio da leitura de canal.

## Ponto de Extremidade 9

**DELETE /channels/{id}/subscription**

### Finalidade

Remova a inscrição do aluno conectado a um canal. Esta é uma ação de cancelamento de inscrição, não a exclusão do canal.

| Função | Disponibilidade | Escopo do OAuth | Taxa suportada | Incluir suporte |
| --- | --- | --- | --- | --- |
| Aluno | Compatível | aluno:write | 15 solicitações/minuto | Não compatível |
| Administrador | Sem suporte | Não se aplica | Não se aplica | Operação indisponível |

### Antes de enviar

1. **Administrador de integração:** confirme o aluno:write e o aluno:read para o fluxo de trabalho de leitura.
2. **Aluno:** localize o canal pretendido em GET /channels e inspecione `isSubscribed`. Substitua a amostra 410 pela ID do canal retornada.
3. Use o mesmo aluno para cancelar a assinatura e confirmação. Os controles de gerenciamento de Canais do administrador são separados dessa ação de assinatura pessoal.

### Parâmetros e solicitação

| Parâmetro | Localização | Obrigatório | Padrão | Valores e manipulação |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | Nenhum | ID de canal de dados GET /channels[].id |

**Nenhum corpo.** Não há parâmetros de consulta necessários.

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/channels/410/subscription
```

**200** ilustrativo, não 204, resposta:

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/subscription"
  },
  "meta": {
    "channel_id": "410"
  }
}
```

### Confirmar o resultado

1. Leia novamente GET /channels e localize o mesmo canal, paging se necessário.
2. Confirme `attributes.isSubscribed=false`.
3. Na interface do aluno, confirme se o canal não aparece mais em **Inscrito**; a navegação de canal disponível é separada da assinatura.
4. Se a solicitação tiver atingido o tempo limite ou retornado um erro, verifique o estado antes de enviá-la novamente.

### Paginação, classificação, informações relacionadas e erros

Não há paginação, classificação ou expansão de inclusão. A operação não está disponível no contexto de administrador. O resultado são metadados em vez de um recurso de canal excluído.

| Condição | HTTP / mensagem | Recuperação |
| --- | --- | --- |
| Contexto de token incorreto ou acesso negado | 401; Acesso Não Autorizado | [Autenticação e função](#authentication-and-role) |
| Seleção de campo de resposta inválida | 400; Chave/valor de campo incorreto | [Seleção de campo](#field-selection) |
| Solicitação rejeitada | 400; usar o título e as informações retornadas | [Erros genéricos de solicitação](#generic-request-errors) |
| Falha no processamento da solicitação | 500; Erro interno | [Erros genéricos de solicitação](#generic-request-errors) |
| Serviço indisponível | 503; Serviço Indisponível | [Serviço indisponível](#service-unavailable) |

Não interprete unsubscribe como uma alteração de configuração de canal ou assuma que sua resposta contém um atributo `isSubscribed` atualizado.

## Ponto de Extremidade 10

**POST /channels/{id}/upvote**

### Finalidade

Adicione a curtida do aluno conectado à publicação de gravação selecionada.

| Função | Disponibilidade | Escopo do OAuth | Taxa suportada | Incluir suporte |
| --- | --- | --- | --- | --- |
| Aluno | Compatível | aluno:write | 15 solicitações/minuto | Não compatível |
| Administrador | Sem suporte | Não se aplica | Não se aplica | Operação indisponível |

### Antes de enviar

1. **Administrador de integração:** confirmar aluno:write; chamadas de descoberta e confirmação precisam do aluno:read.
2. **Administrador:** confirme se o canal pretendido está visível e se a sua fonte de vídeo está disponível.
3. **Aluno:** selecione um vídeo que possa ser aberto na experiência de canais. Obtenha a ID do canal em GET /channels e no par placa/publicação em GET /channels/{id}/recordings.
4. Substitua o canal 410, a placa 720 e o post 93001 pelos valores correspondentes da sua conta de teste. Não use a ID do recurso de gravação em postId.

### Parâmetros e solicitação

| Parâmetro | Localização | Obrigatório | Padrão | Valores e manipulação |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | Nenhum | ID do canal de GET /channels. Não é usado para selecionar a postagem: `boardId` e `postId` fazem isso, e a API não verifica se eles pertencem a este canal |
| boardId | Consulta | Sim | Nenhum | Correspondência de attributes.boardId de gravação |
| postId | Consulta | Sim | Nenhum | Correspondência de attributes.postId de gravação; resolução por meio de postStats, se necessário |

**Nenhum corpo.** Envia os dois parâmetros de consulta com identificadores reais.

```http
POST https://learningmanager.adobe.com/primeapi/v2/channels/410/upvote?boardId=720&postId=93001
```

Resposta ilustrativa 200:

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/upvote?boardId=720&postId=93001"
  }
}
```

### Confirmar o resultado

1. Solicite GET /channels/410/postStats com boardId=720 e postId=93001, usando seus identificadores de substituição e o mesmo aluno.
2. Confirme `meta.isLiked=true`. A resposta POST não contém, ela própria, esse estado.
3. Ler opcionalmente GET /channels/linked, paginar se necessário e localizar a ID da postagem em `meta.likedPostIds`.
4. Na interface do aluno, verifique o controle **Curtir** do vídeo ou a entrada correspondente em **Curtido**.
5. Após um tempo limite ou erro, confirme o estado atual antes de tentar o mesmo como novamente.

### Paginação, classificação, informações relacionadas e erros

A gravação não tem paginação, classificação ou expansão de inclusão. Nem uma postagem nem uma gravação são expandidas na resposta. O contexto de administrador não é compatível.

| Condição | HTTP / mensagem | Recuperação |
| --- | --- | --- |
| Parâmetro de consulta necessário ausente | 400; Parâmetro ausente; source.info nomeia boardId ou postId | [Parâmetros de consulta ausentes](#missing-query-parameters) |
| Contexto de token incorreto | 401; Acesso Não Autorizado | [Autenticação e função](#authentication-and-role) |
| Seleção de campo de resposta inválida | 400; Chave/valor de campo incorreto | [Seleção de campo](#field-selection) |
| A solicitação de upvote não pode ser concluída | 400; Erro Genérico. Verifique sua entrada. | [Erros genéricos de solicitação](#generic-request-errors) |

A publicação de destino é selecionada pelo par quadro/publicação, não apenas pelo caminho do canal. Uma ID de publicação listada não é uma concessão de acesso. Não use uma alteração global como contagem sozinha para confirmar o estado do chamador; use `isLiked` com o mesmo aluno.

## Ponto de Extremidade 11

**DELETE /channels/{id}/upvote**

### Finalidade

Remova a curtida do aluno conectado de uma publicação de gravação. Isso não exclui a publicação, gravação ou canal.

| Função | Disponibilidade | Escopo do OAuth | Taxa suportada | Incluir suporte |
| --- | --- | --- | --- | --- |
| Aluno | Compatível | aluno:write | 15 solicitações/minuto | Não compatível |
| Administrador | Sem suporte | Não se aplica | Não se aplica | Operação indisponível |

### Antes de enviar

1. **Administrador de Integração:** confirme o aluno:write e o aluno:read para o fluxo de trabalho de descoberta e confirmação.
2. **Aluno:** identifique o canal e a gravação selecionados. Obtenha a ID do canal, a boardId e a postId correspondentes nas leituras de canal/gravação; inspecione postStats se o estado atual como for necessário.
3. Substitua o canal de amostra 410, a placa 720 e o post 93001. Use o mesmo aluno para a remoção e a leitura.

### Parâmetros e solicitação

| Parâmetro | Localização | Obrigatório | Padrão | Valores e manipulação |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | Nenhum | ID do canal de GET /channels. Não é usado para selecionar a postagem: `boardId` e `postId` fazem isso, e a API não verifica se eles pertencem a este canal |
| boardId | Consulta | Sim | Nenhum | Correspondência de attributes.boardId de gravação |
| postId | Consulta | Sim | Nenhum | Correspondência de attributes.postId de gravação |

**Nenhum corpo.** Ambos os parâmetros de consulta são necessários.

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/channels/410/upvote?boardId=720&postId=93001
```

**200** ilustrativo, não 204, resposta:

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/upvote?boardId=720&postId=93001"
  }
}
```

### Confirmar o resultado

1. Leia postStats para o mesmo painel/pós-par e aluno; confirme `meta.isLiked=false`.
2. Se estiver usando a lista de postagens vinculadas, pague GET /channels/linked e confirme se a postagem de destino não está mais em `meta.likedPostIds`.
3. Verifique o controle **Curtir** do vídeo na interface do aluno. Não inferir o sucesso apenas de alterações na contagem global como.
4. Após um erro ou tempo limite, verifique o estado antes de tentar novamente.

### Paginação, classificação, informações relacionadas e erros

Não há paginação, classificação ou expansão de inclusão. A resposta não fornece nenhum recurso excluído ou atualizado como estado. O acesso de administrador não é compatível.

| Condição | HTTP / mensagem | Recuperação |
| --- | --- | --- |
| Parâmetro de consulta necessário ausente | 400; Parâmetro ausente; source.info nomeia boardId ou postId | [Parâmetros de consulta ausentes](#missing-query-parameters) |
| Contexto de token incorreto | 401; Acesso Não Autorizado | [Autenticação e função](#authentication-and-role) |
| Seleção de campo de resposta inválida | 400; Chave/valor de campo incorreto | [Seleção de campo](#field-selection) |
| A remoção do voto favorável não pode ser concluída | 400; Erro Genérico. Verifique sua entrada. | [Erros genéricos de solicitação](#generic-request-errors) |

Uma ID de caminho de canal não substitui a placa/pós-par correspondente. Mantenha esses identificadores da gravação selecionada e não envie um corpo JSON para escolher outro aluno de destino.

## Ponto de Extremidade 12

**POST /channels/{id}/view**

### Finalidade

Envie uma exibição da publicação de gravação para o aluno conectado. O evento usa a hora atual do aluno e do servidor; ele não aceita um carimbo de data/hora ou nível de exibição selecionado pelo cliente.

| Função | Disponibilidade | Escopo do OAuth | Taxa suportada | Incluir suporte |
| --- | --- | --- | --- | --- |
| Aluno | Compatível | aluno:write | 15 solicitações/minuto | Não compatível |
| Administrador | Sem suporte | Não se aplica | Não se aplica | Operação indisponível |

### Antes de enviar

1. **Administrador de Integração:** confirme o aluno:write e o aluno:read para descoberta e leitura de identificador.
2. **Administrador:** confirme a visibilidade, a origem e o vídeo pretendido do canal por meio da interface de Canais e **Teste agora**.
3. **Aluno:** obtenha a ID do canal de GET /channels e a boardId e postId da gravação selecionada de GET /channels/{id}/recordings. Substitua a amostra 410, 720 e 93001.
4. Envie uma visualização de uma interação real de visualização de vídeo no fluxo de trabalho do aluno aprovado, em vez de uma visualização de solicitação de lista de canais. Se precisar de uma comparação de antes/depois, primeiro leia a entrada da publicação visualizada existente do aluno.

### Parâmetros e solicitação

| Parâmetro | Localização | Obrigatório | Padrão | Valores e manipulação |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | Nenhum | ID do canal de GET /channels. Não é usado para selecionar a postagem: `boardId` e `postId` fazem isso, e a API não verifica se eles pertencem a este canal |
| boardId | Consulta | Não; é necessário solicitar rastreamento | Cadeia de caracteres vazia | Correspondência de attributes.boardId de gravação |
| postId | Consulta | Não; é necessário solicitar rastreamento | Cadeia de caracteres vazia | Correspondência de attributes.postId de gravação |

**Nenhum corpo. Enviar boardId e postId.** Uma solicitação sem um dos valores pode retornar 200 sem gravar uma exibição.

```http
POST https://learningmanager.adobe.com/primeapi/v2/channels/410/view?boardId=720&postId=93001
```

Resposta ilustrativa 200:

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/view?boardId=720&postId=93001"
  }
}
```

### Confirmar o resultado

1. Leia GET /channels/viewed com o mesmo aluno e pagine pelos resultados, se necessário.
2. Localize `meta.viewedPosts[].postId` para a postagem de destino e inspecione `viewedAtMs`. Se você gravou uma entrada anterior, compare o carimbo de data/hora retornado.
3. Se a entrada estiver ausente ou inalterada, verifique os identificadores de consulta e o vídeo desejado na interface do aluno. Não trate a resposta 200 do POST como uma confirmação de que uma exibição foi armazenada.

Entrada de repetição ilustrativa em uma resposta de publicação visualizada:

```json
{
  "data": null,
  "meta": {
    "viewedPosts": [
      {
        "postId": "93001",
        "viewedAtMs": 1795348800000
      }
    ],
    "total": 1
  }
}
```

### Paginação, classificação, informações relacionadas e erros

A gravação não tem paginação, classificação ou expansão de inclusão. A resposta não contém um recurso de evento de exibição, carimbo de data/hora ou indicador de persistência. O contexto de administração não pode chamar a operação.

| Condição | HTTP / mensagem | Recuperação |
| --- | --- | --- |
| Contexto de token incorreto | 401; Acesso Não Autorizado | [Autenticação e função](#authentication-and-role) |
| Seleção de campo de resposta inválida | 400; Chave/valor de campo incorreto | [Seleção de campo](#field-selection) |
| Resposta 200, mas nenhuma entrada de exibição confirmada | Verificação de resultados necessária, não é uma garantia de sucesso | [Exibir resultado do rastreamento](#view-tracking-result) |

As falhas de controle podem ser suprimidas enquanto a solicitação ainda retorna 200. Os valores de boardId/postId ausentes não são um sinal de erro confiável porque podem ignorar o rastreamento. Não envie userId, nowMs, duração monitorada, status de conclusão ou campos de classificação como um corpo de solicitação; esta operação não os aceita.

Um `viewedAtMs` armazenado é um carimbo de data/hora de exibição, não uma prova de reprodução completa ou conclusão formal.

## Solução de problemas de erros

Leia o **status HTTP**, `title` e qualquer `source.info` juntos. Os corpos de erro podem usar `status` de nível superior, `title`, `source` e outros detalhes opcionais. Não exija que cada resposta contenha `code` ou considere que cada erro esteja em `meta.error`.

Um token inválido, expirado ou sem o escopo necessário é rejeitado primeiro, com HTTP 401 e o título `Execution Error`, antes da execução de qualquer verificação de corpo, parâmetro ou paginação. Depois que o token é aceito, os corpos malformados, os parâmetros de consulta necessários ausentes e os erros de paginação são relatados como erros de solicitação. O texto do comentário é verificado antes do envio do comentário, enquanto a seleção do campo de resposta pode falhar após uma gravação. Verifique o resultado de uma gravação antes de tentar novamente quando a conclusão for incerta.

### Autenticação e função

**HTTP 401; título: acesso não autorizado.**

1. **Desenvolvedor:** verifique o host regional e o cabeçalho de Autorização. Use um token de acesso para a conta pretendida e o aluno conectado, não um token de contexto de administrador.
2. **Administrador de Integração:** abra **Aplicativos**, inspecione os escopos selecionados do aplicativo e confirme o aluno:read ou o aluno:write para a operação pretendida. Um fluxo de trabalho de gravação e confirmação precisa das duas concessões correspondentes.
3. **Desenvolvedor:** obtenha ou autorize o token de contexto do aluno correto por meio do fluxo de trabalho OAuth normal e repita a solicitação apropriada. Alterar o seletor de função na referência de API não altera os privilégios de um token.
4. **Administrador, quando o acesso ao conteúdo também precisar ser verificado:** inspecione as **Configurações de Canais**, a configuração **Visível para os Alunos** do canal e o vídeo de destino com o aluno pretendido.

As verificações de conteúdo do administrador não reparam um token de contexto mal formado, expirado ou incorreto. Um autor não pode substituir as concessões OAuth ou tornar o acesso de administrador compatível com esses pontos de extremidade.

### Texto do comentário

**HTTP 400; title: solicitação incorreta. Verifique a url, os parâmetros e os cabeçalhos; source.info: o texto do comentário é necessário.**

Corpo do erro abreviado:

```json
{
  "title": "Bad request. Check url, params and headers",
  "source": {
    "info": "Comment text is required"
  }
}
```

1. **Desenvolvedor:** use Content-Type: application/json e um objeto JSON com texto de nível superior.
2. **Desenvolvedor:** forneça uma cadeia de caracteres JSON não vazia. Remova o wrapper de dados/tipo/atributos se ele ocultar o valor de texto.
3. **Desenvolvedor:** verifique se o texto não é apenas um espaço em branco. Não use nulo ou outro tipo JSON como substituto do texto do comentário.
4. **Desenvolvedor:** reenvia a solicitação corrigida em relação ao par quadro de contas de teste/pós pretendido e confirma no comentário lido ou na discussão do aluno.

Nenhuma configuração de interface do administrador, autor ou administrador de integração corrige texto de solicitação em branco ou ausente. A seção **Iniciar discussão** do aluno pode confirmar o vídeo de destino, mas não corrige o corpo da API.

### corpo JSON

**HTTP 400; título: formato inválido fornecido para atributos/corpo, verifique a carga de entrada.**

1. **Desenvolvedor:** confirme se o corpo é um JSON válido, com nomes de propriedades entre aspas e valores de cadeia de caracteres, sem vírgulas à direita e sem comentários de linguagem de programação.
2. **Desenvolvedor:** use o objeto simples pronto para colar em [criação de comentários](#endpoint-5), não uma matriz JSON ou um envelope JSON:API.
3. **Desenvolvedor:** defina Content-Type: application/json. Manter identificadores de caminho/consulta fora do corpo do texto.
4. **Desenvolvedor:** corrija a carga e teste novamente. Se uma outra tentativa anterior tiver atingido o tempo limite, primeiro inspecione a discussão para evitar um comentário duplicado.

Nenhum JSON inválido para reparos de alterações na interface do administrador ou autor. Os escopos do aplicativo não corrigem a sintaxe do corpo; o Desenvolvedor é proprietário desta correção.

### Tipos de mídia

**HTTP 400; título: tipos de mídia sem suporte.**

1. **Desenvolvedor:** solicite o tipo de resposta documentada com Accept: application/vnd.api+json;charset=UTF-8.
2. **Desenvolvedor:** para POST /channels/{id}/comments, enviar Content-Type: application/json.
3. **Desenvolvedor:** mantenha as cinco operações de engajamento sem corpo livres de um corpo de solicitação JSON inventado.
4. **Desenvolvedor:** repita a solicitação formatada corretamente em uma conta de teste; execute a verificação de leitura de gravação quando apropriado.

Nenhuma configuração de conta de administrador, autor ou administrador de integração altera o tipo de mídia necessário. Corrija os cabeçalhos da solicitação em vez de alterar as permissões de conteúdo.

### Entrada de paginação e numérica

**HTTP 400; uma falha de formato numérico pode usar Erro Genérico. Verifique sua entrada. Um [limite] de página incorreto pode usar um Limite de página excedido.**

1. **Desenvolvedor:** usa o limite simples e o deslocamento nas quatro operações paginadas. Remova a página[limite], a página[deslocamento] e o [cursor]. Elas não selecionam essas páginas.
2. **Desenvolvedor:** envia números inteiros, usando o limite de 1 a 500 e um deslocamento não negativo prático. O texto inteiro fora do intervalo ou não é um valor de solicitação válido.
3. **Desenvolvedor:** inspecione meta.limit e meta.offset onde fornecido ou acompanhe o limite de solicitação aplicado para listas vinculadas/visualizadas. Um deslocamento negativo simples se torna 0; ele não solicita uma página antes da primeira página.
4. **Desenvolvedor:** avança deslocamentos em pequenas etapas de página e para quando uma página vazia é retornada. Evite deslocamentos extremos que podem estourar a aritmética de deslocamento.

Não há controle da interface do administrador ou autor para corrigir nomes de parâmetro de solicitação ou aumentar o limite de paginação do canal. Especificamente, um erro Limite de página excedido em page[limit]=20 não significa que o limite simples correto seja limitado a 10.

### Seleção de campo

**HTTP 400; título: chave de campo incorreta ou valor de campo incorreto.**

1. **Desenvolvedor:** use o modelo de seletor correto, como campos[canal], campos[canalDeGravação] ou campos[canalComentário].
2. **Desenvolvedor:** selecione nomes de campo exatos da Seção 6. Não transforme IDs de atributo em caminhos de relacionamento e não espere que os campos filtrem listas de metadados.
3. **Desenvolvedor:** teste o seletor em um GET antes de anexá-lo a uma gravação. Manter boardId, postId e sourceKey quando a próxima ação precisar deles.
4. **Desenvolvedor:** se uma gravação retornou um erro de seleção de campo, verifique a assinatura resultante, como, comentário ou exibição antes de tentar novamente. A alteração pode já ter ocorrido.

Nenhuma configuração de administrador ou autor cria um campo de resposta não documentado. O Desenvolvedor é proprietário da navegação de seletor e resposta; concessões OAuth adicionais não corrigem um campo com ortografia incorreta.

### Serviço indisponível

**HTTP 503; título: serviço indisponível.**

1. **Desenvolvedor:** confirme o host regional e o ponto de extremidade pretendido. Pause antes de repetir uma leitura; não interprete 503 como prova de que um objeto não existe.
2. **Desenvolvedor:** obtenha novamente a ID do canal por meio de GET /channels e seus identificadores de gravação por meio de GET /channels/{id}/recordings quando essas leituras estiverem disponíveis.
3. **Administrador:** inspecione **Configurações de Canais**, a visibilidade do canal de destino, a URL de origem e as configurações de sincronização. Use **Testar agora** e confirme se o vídeo de origem pretendido ainda está disponível.
4. **Aluno e Administrador:** verifique o mesmo vídeo na interface de Canais do Aluno. Restaure a configuração de origem pretendida quando necessário; não amplie o acesso apenas para suprimir um erro.
5. **Desenvolvedor:** se a falha persistir, contate o suporte com detalhes da solicitação redigida, status/título da resposta e um identificador de solicitação disponível. Para uma gravação com falha, verifique o resultado antes de outra tentativa.

Um administrador de integração pode confirmar a configuração do aplicativo/token quando necessário, mas as verificações de origem/vídeo não reparam um token inválido. Os autores não gerenciam as fontes do Canal nem substituem as permissões do aplicativo.

### Erros genéricos de solicitação

**Uma solicitação pode retornar HTTP 400 com Erro Genérico. Verifique sua entrada. ou ocorreu um erro interno. As solicitações de assinatura também podem retornar HTTP 500 com um erro interno. Usar o status HTTP retornado real.**

1. **Desenvolvedor:** verifique o método, o caminho regional, os nomes de parâmetro com suporte e o formato da solicitação. Use um corpo de texto simples apenas para comentários e nenhum corpo para as gravações do outro compromisso.
2. **Desenvolvedor:** obtenha identificadores de gravação e de canal novos. Confirme se boardId e postId pertencem à gravação selecionada para este fluxo de trabalho; não substitua uma ID de recurso de gravação gerada.
3. **Aluno:** abra o canal/vídeo pretendido e inspecione a assinatura relevante, o controle Curtir ou Iniciar o resultado da discussão antes de tentar novamente uma gravação.
4. **Administrador, quando o conteúdo de destino não estiver disponível:** inspecione **Canais**, visibilidade, configurações de origem e **Testar agora**. A função de um autor não corrige a disponibilidade do canal nem autoriza a operação da API.
5. O **Administrador de Integração, quando o contexto do token ou as concessões precisarem ser verificados:** inspecione os **aplicativos** e a autorização efetiva do aluno. Não presuma que um erro genérico significa que mais permissões são necessárias.
6. **Desenvolvedor:** se a solicitação e o destino com suporte estiverem corretos, mas o erro persistir, compartilhe os detalhes redigidos com o suporte. Evite gravações repetidas enquanto o resultado for incerto.

Um título genérico não identifica uma causa específica. Um erro de campo de resposta após uma gravação é outro motivo para verificar o resultado primeiro.

### Parâmetros de consulta ausentes

**HTTP 400; título: parâmetro ausente; source.info identifica boardId ou postId.**

Exemplo abreviado de boardId ausente:

```json
{
  "title": "Missing Parameter",
  "source": {
    "info": "boardId"
  }
}
```

1. **Desenvolvedor:** leia o nome do parâmetro relatado e envie boardId e postId para POST/DELETE /channels/{id}/upvote.
2. **Desenvolvedor:** obtenha boardId do canal selecionado ou dos atributos de gravação e postId de GET /channels/{id}/recordings. Se postId estiver vazio, use o boardId/sourceKey correspondente com postStats e use meta.postId somente quando retornado.
3. **Desenvolvedor:** coloque os identificadores na consulta, não um corpo JSON, e mantenha a ID do caminho do canal de GET /channels.
4. **Desenvolvedor:** teste a solicitação corrigida e confirme isLiked por meio de postStats com o mesmo aluno.

Nenhuma configuração de interface do administrador, autor ou administrador de integração fornece um parâmetro de consulta ausente. Se o vídeo em si não estiver disponível, o administrador poderá verificar a origem do canal **Testar agora**, mas isso é separado da correção da solicitação.

### Leituras vazias ou incompletas

**Uma resposta 200 ainda pode exigir uma verificação de navegação de conteúdo ou resposta.**

1. **Desenvolvedor:** leia o envelope correto: dados[] para recursos, incluídos[] para recursos de gravação automática e meta para IDs vinculadas/exibidas e estatísticas. Não interprete os dados :null como um erro de objeto ausente.
2. **Desenvolvedor:** use uma chamada limpa ou valores de paginação simples suportados. Confirme a ID do canal selecionado e seus identificadores correspondentes de quadro de gravação/publicação.
3. **Administrador:** verifique o recurso Canal, **Visível para Alunos**, conteúdo de origem e **Testar agora**. Um canal ativo pode existir na API sem um conjunto de gravação preenchido.
4. **Aluno:** inspecione o mesmo vídeo e sua discussão. Um resultado corrigido para os primeiros 20 comentários não é uma exportação de discussão completa.
5. **Desenvolvedor:** não distingue nenhuma informação retornada de nenhuma atividade. Estatísticas sem meta.postId podem não ser resolvidas, os totais de gravação podem descrever apenas uma página atual e as informações de atividade automática podem estar incompletas.

Não ofereça gravações de engajamento com identificadores fabricados nem trate a ausência de vínculo como prova de que objetos relacionados não existem.

### Exibir resultado do rastreamento

**POST /channels/{id}/view pode retornar 200 sem uma exibição armazenada.**

1. **Desenvolvedor:** envia boardId e postId não vazios da gravação selecionada. Uma ID de canal sozinha, um valor de consulta ausente ou um corpo inventado não solicita o rastreamento pretendido.
2. **Desenvolvedor:** leu GET /channels/viewed com o mesmo aluno. Navegue pelos resultados e localize o postId de destino e seu viewedAtMs.
3. **Aluno e Administrador:** confirme que o vídeo pretendido pode ser aberto em Canais. O administrador verifica a configuração de visibilidade/origem e **Testar agora** se o conteúdo estiver indisponível.
4. **Desenvolvedor:** se a entrada permanecer ausente ou inalterada, investigue com os detalhes da solicitação redigida antes de tentar novamente. A resposta POST não tem indicador de persistência e as falhas de controle podem ser suprimidas.
5. **Desenvolvedor:** não fornece um nowMs, userId, resultado de conclusão ou grau selecionado pelo cliente como um corpo. O controle de exibição usa a hora atual do aluno e do servidor.

Um carimbo de data/hora de exibição confirmado não é uma prova de reprodução completa ou um resultado de conclusão formal.

## Observações importantes sobre o uso

- **Somente aluno:** todas as 12 operações exigem o contexto do aluno. Os administradores gerenciam canais por meio da interface, não por meio desses endpoints.
- **Uma gravação de corpo JSON:** a criação de comentários usa um objeto de texto simples e retorna 201. As outras cinco gravações de engajamento não têm corpo e retornam 200, incluindo ambas as operações de DELETE.
- **Família de IDs correta:** IDs de canal, IDs de recurso de gravação, IDs de gravação de origem, IDs de publicação, IDs de quadro, IDs de comentário e IDs de usuário não são intercambiáveis. Use o mapa de descoberta na Seção 5.
- **Nenhuma inclusão solicitada:** as gravações automáticas incluídas não estabelecem um caminho de inclusão. Não há expansões de relação aninhadas ou polimórficas para esses modelos.
- **Paginação simples:** use limit/offset. Nenhum link.next ou cursor é gerado, e nenhuma posição da página é um ponto de verificação de sincronização durável.
- **Conjunto de gravação automático incompleto:** use páginas de gravação dedicadas quando mais vídeos forem necessários. Os contadores e os sinalizadores de atividade não são uma exportação completa ou um feed de estado não lido.
- **Página de comentário fixo:** somente os primeiros 20 comentários são recuperados por meio deste ponto de extremidade. Verifique na discussão do aluno um comentário publicado fora da primeira página.
- **Curtidas e exibições específicas do chamador:** essas operações não aceitam uma ID de usuário de destino. A lista de postagens vinculadas é mais ampla do que as gravações de canal e não é um teste de acesso.
- **Nenhum estado atual nas confirmações de gravação:** releia o recurso ou os metadados relevantes. As respostas de assinatura identificam meta.channel_id; as respostas de upvote/comment/view precisam de confirmação separada.
- **Tentativas de resultado-primeiro:** erros de seleção de resposta podem seguir uma gravação aplicada e falhas de exibição podem ser ocultadas por uma resposta 200. Verifique o estado antes de outra tentativa.
- **Tratamento de tempo de 64 bits:** trata os milissegundos de época como milissegundos, e não como segundos ou inteiros de 32 bits. Manipular atributos de carimbo de data/hora omitidos sem substituí-los por zero.

## Crie fluxos de trabalho comuns

### Criar todas as exibições, inscritas e vinculadas

1. Leia GET /channels com paginação simples e retenha os dados de cada canal[].id, name, boardId e isSubscribed.
2. Associar objetos channelRecording fornecidos automaticamente por meio de attributes.channelId, preservando a identidade de tipo/ID de cada recurso. Recupere páginas de gravação dedicadas quando vídeos adicionais forem necessários.
3. Compilação **Inscrita** de canais com isSubscribed=true; não há filtro somente inscrito com suporte na solicitação de lista.
4. Leia GET /channels/likred, pague sua lista de metadados e compare as linkedPostIds com os valores attributes.postId de gravação disponíveis.
5. Compilação **Vinculada** somente de gravações de canal correspondentes e disponíveis. A lista de IDs vinculadas por si só não fornece metadados de vídeo ou prova o acesso atual.
6. Se for necessário engajamento anterior, leia GET /channels/viewed e faça a correspondência de viewedPosts[].postId para esses atributos de gravação.

Nenhum caminho de inclusão ou parâmetro usuário-alvo é necessário para essas exibições específicas do chamador.

### Crie uma exibição de discussão e detalhes de vídeo

1. Selecione uma ID de canal de GET /channels e um vídeo de GET /channels/{id}/recordings.
2. Manter o boardId, o postId, o sourceKey, o URL de reprodução e o estado de exclusão da gravação. Se postId estiver vazio, resolva-o através de postStats usando o mesmo boardId/sourceKey; não habilite uma gravação com um ID de post adivinhado.
3. Leia postStats para o par quadro/publicação e exiba as contagens fornecidas e o estado isLiked da meta.
4. Leia os comentários para esse par. Exibe o texto fornecido, userName, iniciais e data de criação; conta para fallbacks de nomes genéricos e o primeiro limite de 20.
5. Use o URL de reprodução retornado somente para uma gravação disponível e não excluída com um URL não vazio, respeitando os controles de acesso da origem.
6. Para o envolvimento real da visualização, envie a solicitação de visualização sem corpo e confirme os viewsAtMs da publicação separadamente.
7. Envie um comentário JSON simples quando o aluno optar por publicar e confirme-o no comentário lido ou Inicie a discussão.

O exemplo lê com identificadores fictícios:

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/recordings?limit=20&offset=0
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/postStats?boardId=720&postId=93001
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/comments?boardId=720&postId=93001
```

### Confirmar todas as alterações do compromisso

| Alterar | Solicitação de repetição | O que confirmar | Verificação da interface do aluno |
| --- | --- | --- | --- |
| Assinar | GET /channels; localiza a id de destino | attributes.isSubscribed=true | Canais Inscritos |
| Cancelar inscrição | GET /channels; localiza a id de destino | attributes.isSubscribed=false | Canal removido de Inscrito |
| Curtir | GET /channels/{id}/postStats com boardId/postId correspondente | meta.isLiked=true; verificação de LikePostIds opcional | Controle Curtir vídeo ou guia Curtir |
| Remover como | GET /channels/{id}/postStats com boardId/postId correspondente | meta.isLiked=false; verificação de LikePostIds opcional | Controle Curtir vídeo |
| Adicionar comentário | GET /channels/{id}/comments com boardId/postId correspondente | Novo texto de comentário e comentarista; somente as primeiras 20 entradas | Discussão do início do vídeo |
| Exibição de faixa | GET /canais/visualizado | Correspondência de postId e viewedAtMs | Confirme se o vídeo pretendido pode ser aberto; a persistência da API ainda precisa da leitura de volta |

Todas as solicitações de confirmação precisam do aluno :read e do mesmo aluno usado para a gravação. Encaminhe a lista quando o destino não estiver na primeira página. O acesso à interface do administrador ou autor não substitui esse contexto de aluno.

### Atualizar metadados de gravação

1. Ler a lista de canais atual e obter as respectivas IDs de canal.
2. Para cada canal selecionado, recupere páginas de gravação dedicadas sucessivas usando o deslocamento/limite simples.
3. Preserve as IDs de recurso de gravação retornadas e corresponda os recursos por tipo/ID nos resultados. Não gere IDs dividindo outros identificadores.
4. Conta para alterar páginas, campos omitidos, gravações excluídas e sobreposição de recursos de atividade automática. Não trate recordingCount, isNew, activityType ou um deslocamento como ponto de verificação de alimentação de alteração.
5. Atualize os metadados específicos do aluno, curtidos e visualizados separadamente das informações de exibição de vídeo compartilhadas. Não vaze o estado de engajamento de outro aluno por meio do cache.

## Resolver problemas e preparar para iniciar

### Lista de verificação de configuração e solicitação

| Proprietário | Verificar | Pronto quando |
| --- | --- | --- |
| Administrador de integração | Registro de solicitações de emprego e concessões | As concessões de leitura/gravação obrigatórias do aluno estão selecionadas; os tokens do administrador não são usados para operações do canal |
| Desenvolvedor | Solicitações regionais | A autorização e as solicitações usam o host atribuído à conta |
| Administrador | Configuração de canal | Recurso ativado, conjunto de visibilidade pretendida, a origem é aprovada no Teste agora e os vídeos estão disponíveis |
| Aluno e Administrador | Experiência do aluno | O aluno de teste pretendido pode encontrar o canal e abrir o vídeo |
| Desenvolvedor | descoberta de identificador | As IDs de canal, quadro, publicação, gravação e usuário vêm dos locais documentados de resposta |
| Desenvolvedor | Navegação de recursos | dados, atributos, itens incluídos e meta são tratados separadamente; a correspondência de tipo/id é usada |
| Desenvolvedor | Paginação | Limite/deslocamento simples são usados; os limites retornados são respeitados; nenhum link ou cursor seguinte é assumido |
| Desenvolvedor | Solicitação de comentário | Manipulação de texto simples não vazio JSON, application/json e sucesso 201 |
| Desenvolvedor | Gravações sem corpo | Assinaturas, votos favoráveis e rastreamento de exibição usam os caminhos/consultas documentados sem corpos JSON |
| Desenvolvedor | Confirmação de gravação | Os resultados da assinatura/como/comentário/exibição são verificados com o mesmo aluno antes de novas tentativas |
| Desenvolvedor | Manipulação de erros | Status HTTP, título e informações opcionais são lidos sem exigir um envelope de erro fixo |
| Desenvolvedor | Manuseio numérico | Os milissegundos de época e as IDs numéricas de canal/placa não são forçados em campos de timestamp de 32 bits |
| Desenvolvedor | Privacidade | Tokens, detalhes de autenticação de origem, informações pessoais e URLs restritos são excluídos dos logs compartilhados |

### Resolver sintomas comuns

| Sintoma | Verificação da primeira solicitação | Proprietário/verificação da interface do usuário aplicável |
| --- | --- | --- |
| Canal ausente da navegação do aluno | Ler os canais disponíveis; confirmar o contexto regional do aluno | Administrador: recurso de canal, visível para alunos e pelo menos um vídeo disponível |
| O canal retornou, mas nenhum vídeo foi exibido | Inspect incluído separadamente e solicite a página de gravações dedicadas | Administrador: URL de origem, Testar agora, configurações de sincronização |
| A ID vinculada não corresponde a um vídeo | Comparar postId, não gravar data.id; usar metadados de gravação disponíveis | Aluno: guia Vinculado; Administrador: disponibilidade de vídeo pretendida |
| O comentário não está no resultado da API | Confirme o par quadro/pós e lembre-se do primeiro limite de 20 | Aluno: iniciar discussão; não publicar novamente uma duplicata |
| As estatísticas são zero sem ID de post | Obtenha novamente os identificadores de gravação e use a resolução da chave de origem, se necessário | Aluno: vídeo pretendido; Administrador: disponibilidade de origem/vídeo |
| A resposta da assinatura não mostra o estado | Ler isSubscribed na lista de canais | Aluno: guia Inscrito |
| O POST de exibição retorna 200, mas nenhuma exibição é confirmada | Enviar boardId/postId; ler viewposts para o mesmo aluno | Aluno/Administrador: acesso ao vídeo; investigar a persistência separadamente |
| JSON, cabeçalhos ou nomes de consulta inválidos | Corrija o formato da solicitação | Nenhuma correção da interface do administrador ou autor. O desenvolvedor é proprietário da solicitação |

## Perguntas frequentes

**Um administrador pode chamar APIs de canal com o administrador:read ou o administrador:write?**
Não. Todas as 12 operações são somente do aluno. Os administradores usam a interface Canais para gerenciar definições e configurações de canal. A função de administrador de um usuário na interface não altera um token de contexto do aluno e um token de administrador não é um superconjunto de tokens do aluno.

**Um autor pode criar ou configurar um canal por meio desses pontos de extremidade?**
Não. A criação, as origens, a visibilidade e a sincronização de canais são tarefas da interface do administrador. Essas APIs não fornecem essas gravações e as permissões de autor não as autorizam.

**Onde posso obter as IDs do canal, do painel e da publicação?**
Use os dados de GET/canais[].id para o canal e os atributos de canal/gravação.boardId selecionados para o painel. Use GET /channels/{id}/recordings attributes.postId para a postagem. Se postId estiver vazio, mas uma sourceKey for fornecida, use postStats com essa boardId/sourceKey e leia meta.postId quando retornar. O mapa completo está na Seção 5.

**Preciso incluir=gravações para recuperar vídeos?**
Não. GET /channels fornece automaticamente recursos de gravação em incluídos quando disponíveis. A expansão de inclusão solicitada não é compatível. Use o ponto final de gravações dedicadas para páginas sucessivas; não há caminhos de inclusão de quadro, publicação, usuário, aninhados ou polimórficos para essas operações.

**Por que uma resposta bem-sucedida tem dados:null?**
Algumas operações retornam informações em meta ao invés de um recurso: IDs vinculadas, entradas visualizadas, estatísticas e confirmações de assinatura. Comentar, votar e exibir gravações pode retornar dados:null com links.self e nenhum recurso criado. Leia o local de resposta correto e use a GET de confirmação apropriada.

**Posso usar um corpo de dados/tipo/atributos JSON:API para um comentário?**
Não. Envie um objeto JSON simples com texto de nível superior, usando Content-Type: application/json. A criação bem-sucedida de comentários retorna 201. As outras cinco escritas de noivado não têm corpo.

**Posso solicitar a página de comentário 2 ou alterar o limite de comentários?**
Não com esta operação de canal. Recupera os primeiros 20 comentários fixos no deslocamento 0 e não expõe nenhum parâmetro de paginação ou classificação. Use a seção Iniciar discussão do vídeo do aluno para confirmar um comentário fora desse primeiro resultado; não infere que ele não foi publicado.

**Por que o [limite]=20 de página falha quando o limite de canal oferece suporte a 500?**
Esses pontos de extremidade usam o limite simples, não o limite de página[1&rbrace;. ]O nome da página [...] não controla a página e pode disparar um erro separado de Limite de páginas excedido. Remova-o e envie limit=20 ou outro valor simples compatível.

**Posso solicitar apenas canais inscritos ou apenas gravações curtidas com um filtro?**
Não há filtro compatível para essas exibições. Compilar Inscrito a partir dos valores isSubscribed e Liked comparando meta.likedPostIds com os valores attributes.postId de gravação disponíveis. A lista de IDs vinculados é mais ampla do que as gravações de canal e não é uma verificação de permissão.

**Habilitado=falso significa que o canal está invisível?**
Não por si só. Os canais ativos podem ser retornados com enabled=false. A sincronização automática e a visibilidade do aluno são configurações separadas; o administrador marca Visível para os alunos e a configuração de origem pretendida.

**As contagens zero provam que uma postagem não tem atividade?**
Não. postStats pode retornar zero padrões sem meta.postId quando nenhuma postagem foi resolvida. Obtenha novamente os identificadores e confirme o vídeo desejado em vez de tratar esse resultado como prova de ausência de atividade.

**Uma resposta de 200 exibições prova a reprodução completa ou a conclusão?**
Não. O rastreamento pode ser ignorado ou falhar sem alterar a resposta 200. Confirme o carimbo de data/hora de destino seen-post usando GET /channels/viewed. Um carimbo de data/hora de exibição não estabelece a duração da inspeção, um nível ou a conclusão formal.

**Posso usar newCount, isNew ou um deslocamento de página como ponto de verificação de sincronização?**
Não. As informações automáticas de registro/atividade podem estar incompletas, os recursos sobrepostos mantêm sua primeira ocorrência e as páginas podem ser alteradas. Use as leituras atuais e atualizações deliberadas em vez de tratar esses valores ou cursores de outras famílias de API como pontos de verificação duráveis.

**Por que summaryLabel está ausente?**
Essas respostas não fornecem um valor summaryLabel. Crie a exibição a partir do nome fornecido, dos metadados de gravação e das contagens sem exigir esse campo. Trate outros atributos omitidos separadamente dos valores explícitos de zero, false ou string vazia.

## Recursos adicionais

- [Manual do desenvolvedor do Adobe Learning Manager](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/integration/developer-manual)
- [Criar Canais como Administrador](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/admin/create-channels)
- [Descubra e interaja com canais como aluno](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/learner/discover-and-engage-with-channels)
- [Referência da API do Swagger dos EUA](https://learningmanager.adobe.com/docs/primeapi/v2/)
- [Referência da API EU Swagger](https://learningmanagereu.adobe.com/docs/primeapi/v2/)
- [Referência da API do Swagger APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/)
- [Referência da API France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/)

Use a referência de API para a região da sua conta, selecione a função apropriada e mantenha a autorização e as solicitações no host regional atribuído.
