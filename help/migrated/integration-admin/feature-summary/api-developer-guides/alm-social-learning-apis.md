---
title: APIs do Adobe Learning Manager Social Learning - Guia do desenvolvedor
description: Crie experiências de aprendizado social conectadas com perfis, painéis, publicações, comentários e respostas.
product: Adobe Learning Manager
api_version: primeapi/v2
guide_version: v4
endpoint_count: 46
api_tags:
  - social profile
  - board
  - post
  - comment
  - reply
http_methods:
  - GET
  - POST
  - PATCH
  - DELETE
source-git-commit: ec9f7b8592f2b85937b45ed504c2c1465c9f8977
workflow-type: tm+mt
source-wordcount: '28038'
ht-degree: 5%
---

# APIs do Adobe Learning Manager Social Learning

**URLs de solicitação regionais:** os exemplos de solicitação neste guia usam a região dos EUA. Confirme a região da sua conta e use os URLs de solicitação regionais correspondentes. Os exemplos foram testados em uma conta de região dos EUA e não foram testados separadamente nas outras regiões.

**Respostas e limites que se aplicam a cada operação deste guia**

- **Formato do erro.** Uma resposta de erro de API contém o status HTTP, um `title` em inglês e uma mensagem `source.info` com os detalhes. Um campo `code` é retornado apenas para erros “o objeto não existe”. Corresponder no status e `title`.
- **Falhas inesperadas.** Uma falha inesperada no lado do servidor retorna HTTP 400 com o título `Generic Error. Check your input.`
- **Token de acesso rejeitado.** Uma solicitação com um token de acesso inválido, expirado ou de escopo insuficiente é rejeitada pelo serviço de autorização com HTTP 401 e o título `Execution Error` antes de atingir a API.
- **Muitas solicitações.** As taxas de solicitação mostradas na referência da API são rótulos informativos. A taxa aplicada é configurada pela Adobe Learning Manager e pode variar por conta, aplicativo ou usuário. Operações que não têm uma taxa própria podem compartilhar um orçamento de solicitação para cada usuário e método HTTP. Uma solicitação acima do limite foi rejeitada com HTTP 429 e o corpo `{"message":"429 Too many requests"}`, que não segue o formato de erro acima. A resposta inclui `Retry-After` (o número de segundos de espera), `x-rate-limit` (a taxa configurada) e `x-burst` (o burst configurado). Aguarde `Retry-After` e tente novamente mais lentamente e com menor concorrência.

Conecte alunos e discussões com as APIs do Adobe Learning Manager Social Learning. Use perfis sociais, painéis, publicações, comentários e respostas para criar uma experiência autorizada e conectada.

Este guia abrange 46 operações. Os IDs e valores de solicitação são ilustrativos: substitua-os por registros de uma conta de teste antes de enviar uma gravação. A resposta JSON é abreviada para mostrar as chaves relevantes e não é uma garantia de que cada atributo seja retornado para cada chamador.

## Tabela de conteúdos

1. [Escopo e mapa de recursos](#scope)
2. [Matriz de operações e funções](#matrix)
3. [Configuração de conta e integração](#setup)
4. [Referência da API regional e de autenticação](#authentication)
5. [IDs, cargas, paginação e limites](#conventions)
6. [Referência de campo de recurso](#fields)
7. [Incluir guias](#includes)
- [Perfil social](#social-profile)
- [Painel](#board)
- [Publicar](#post)
- [Comentário](#comment)
- [Responder](#reply)
- [Solução de problemas de erros](#errors)
- [Fluxos de trabalho e perguntas frequentes](#workflows)

<a id="scope"></a>

## Escopo e mapa de recursos

Use essas APIs para conectar perfis e discussões do aluno em uma experiência de aprendizado social conectada. O guia segue esta ordem: **Perfil social, Painel, Publicação, Comentário, Resposta**. Uma postagem pertence a um painel, um comentário pertence a uma postagem e uma resposta pertence a um comentário. A leitura de um perfil social é útil para apresentar um aluno, mas não é uma primeira chamada obrigatória para cada gravação.

| Grupo de API | Operações | Recurso principal | Tarefa típica |
| --- | --- | --- | --- |
| perfil social | 6 | socialProfile | Leia estatísticas de atividade e siga pessoas. |
| quadro | 14 | quadro, usuário, searchResult | Descubra painéis, gerencie detalhes de painéis suportados e encontre pessoas em um contexto de painel. |
| publicação | 10 | publicação | Conteúdo de discussão, perguntas e pesquisas do Publish. |
| comentário | 8 | comentário | Discuta uma postagem e marque uma resposta de pergunta onde for permitido. |
| responder | 8 | responder | Continuar um tópico de comentários. |

Todas as 46 operações são APIs de contexto do aluno. Os recursos da interface do usuário administrativa não as tornam APIs de contexto administrativo. Os tipos de recurso e os nomes de parâmetro diferenciam maiúsculas de minúsculas.

<a id="matrix"></a>

## Matriz de operações e funções

Cada linha abaixo não está disponível no contexto do administrador. As taxas são solicitações por minuto. As concessões OAuth listadas juntas são declaradas juntas para a operação.

| # | Operação | Concessões OAuth do aluno | Contexto do administrador | Taxa |
| --- | --- | --- | --- | --- |
| 1 | [GET /socialProfiles](#endpoint-1) | `learner:read` | Não disponível | 15 |
| 2 | [GET /socialProfiles/{id}](#endpoint-2) | `learner:read` | Não disponível | 15 |
| 3 | [GET /socialProfiles/{id}/following](#endpoint-3) | `learner:read` | Não disponível | 15 |
| 4 | [GET /socialProfiles/{id}/seguidores](#endpoint-4) | `learner:read` | Não disponível | 15 |
| 5 | [POST /socialProfiles/{id}/seguidores](#endpoint-5) | `learner:write` | Não disponível | 15 |
| 6 | [DELETE /socialProfiles/{id}/seguidores](#endpoint-6) | `learner:write` | Não disponível | 15 |
| 7 | [GET](#endpoint-7) | `learner:read` | Não disponível | 10 |
| 8 | [GET/{id}](#endpoint-8) | `learner:read` | Não disponível | 15 |
| 9 | [POST /placas](#endpoint-9) | `learner:read`, `learner:write` | Não disponível | 15 |
| 10 | [PATCH /boards/{id}](#endpoint-10) | `learner:read`, `learner:write` | Não disponível | 15 |
| 11 | [DELETE /boards/{id}](#endpoint-11) | `learner:write` | Não disponível | 15 |
| 12 | [POST /boards/{id}/favorite](#endpoint-12) | `learner:write` | Não disponível | 15 |
| 13 | [DELETE /boards/{id}/favorite](#endpoint-13) | `learner:write` | Não disponível | 15 |
| 14 | [GET/{id}/moderadores](#endpoint-14) | `learner:read` | Não disponível | 15 |
| 15 | [POST /boards/{id}/moderadores](#endpoint-15) | `learner:write` | Não disponível | 15 |
| 16 | [GET/{id}/usuários](#endpoint-16) | `learner:read` | Não disponível | 15 |
| 17 | [POST /boards/{id}/users](#endpoint-17) | `learner:write` | Não disponível | 15 |
| 18 | [POST /boards/{id}/reportAbuse](#endpoint-18) | `learner:write` | Não disponível | 15 |
| 19 | [POST /boards/{id}/views](#endpoint-19) | `learner:write` | Não disponível | 15 |
| 20 | [GET /social/board/{boardId}/user/search](#endpoint-20) | `learner:read` | Não disponível | 15 |
| 21 | [GET/{id}/postagens](#endpoint-21) | `learner:read` | Não disponível | 15 |
| 22 | [POST /boards/{id}/posts](#endpoint-22) | `learner:read`, `learner:write` | Não disponível | 15 |
| 23 | [GET](#endpoint-23) | `learner:read` | Não disponível | 15 |
| 24 | [GET /posts/{id}](#endpoint-24) | `learner:read` | Não disponível | 15 |
| 25 | [PATCH /posts/{id}](#endpoint-25) | `learner:read`, `learner:write` | Não disponível | 15 |
| 26 | [DELETE /posts/{id}](#endpoint-26) | `learner:read`, `learner:write` | Não disponível | 15 |
| 27 | [POST /posts/{id}/pollvote](#endpoint-27) | `learner:write` | Não disponível | 15 |
| 28 | [POST /posts/{id}/reportAbuse](#endpoint-28) | `learner:read`, `learner:write` | Não disponível | 15 |
| 29 | [POST /posts/{id}/voto](#endpoint-29) | `learner:read`, `learner:write` | Não disponível | 15 |
| 30 | [DELETE /posts/{id}/voto](#endpoint-30) | `learner:read`, `learner:write` | Não disponível | 15 |
| 31 | [GET/{id}/comentários](#endpoint-31) | `learner:read` | Não disponível | 15 |
| 32 | [POST /posts/{id}/comments](#endpoint-32) | `learner:read`, `learner:write` | Não disponível | 15 |
| 33 | [GET /comments/{id}](#endpoint-33) | `learner:read` | Não disponível | 15 |
| 34 | [PATCH /comments/{id}](#endpoint-34) | `learner:read`, `learner:write` | Não disponível | 15 |
| 35 | [DELETE /comments/{id}](#endpoint-35) | `learner:read`, `learner:write` | Não disponível | 15 |
| 36 | [POST /comments/{id}/reportAbuse](#endpoint-36) | `learner:read`, `learner:write` | Não disponível | 15 |
| 37 | [POST /comments/{id}/vote](#endpoint-37) | `learner:read`, `learner:write` | Não disponível | 15 |
| 38 | [DELETE /comments/{id}/vote](#endpoint-38) | `learner:read`, `learner:write` | Não disponível | 15 |
| 39 | [GET /comments/{id}/replies](#endpoint-39) | `learner:read` | Não disponível | 15 |
| 40 | [POST /comments/{id}/replies](#endpoint-40) | `learner:read`, `learner:write` | Não disponível | 15 |
| 41 | [GET /replies/{id}](#endpoint-41) | `learner:read` | Não disponível | 15 |
| 42 | [PATCH /replies/{id}](#endpoint-42) | `learner:read`, `learner:write` | Não disponível | 15 |
| 43 | [DELETE /replies/{id}](#endpoint-43) | `learner:read`, `learner:write` | Não disponível | 15 |
| 44 | [POST /replies/{id}/reportAbuse](#endpoint-44) | `learner:read`, `learner:write` | Não disponível | 15 |
| 45 | [POST /replies/{id}/vote](#endpoint-45) | `learner:read`, `learner:write` | Não disponível | 15 |
| 46 | [DELETE /replies/{id}/vote](#endpoint-46) | `learner:read`, `learner:write` | Não disponível | 15 |

### Permissões no nível do objeto

As concessões OAuth na tabela acima decidem se o aplicativo pode chamar uma operação. O Aprendizado social verifica o aluno conectado em relação ao painel, à publicação, ao comentário ou à resposta que indica os nomes da solicitação. Um aluno cujo token tenha a concessão correta ainda pode ser rejeitado.

Um painel é visível para um aluno quando está ativo e o aluno está no público ou o aluno é membro do painel privado. As configurações de usuário especial não concedem associação a quadro privado.

| Objeto | Ação e operação | Quem tem permissão | Notas |
| --- | --- | --- | --- |
| Painel | Criar: [POST /boards](#endpoint-9) | Um aluno com permissão de criação de painel | A conta define isso em **Permissões de criação de quadro**: todos os alunos ou um grupo de alunos aprovado. O criador é o chamador. |
| Painel | Lido: [GET/painéis](#endpoint-7), [GET/painéis/{id}](#endpoint-8) | Um aluno que pode ver o painel | As listas retornam apenas painéis que o aluno pode ver. |
| Painel | Editar ou excluir: [PATCH /boards/{id}](#endpoint-10), [DELETE /boards/{id}](#endpoint-11) | Um moderador do painel | Um membro ou visualizador comum é rejeitado. |
| Painel | Adicionar moderadores: [POST /boards/{id}/moderators](#endpoint-15) | Um moderador do painel | |
| Painel | Adicionar usuários: [POST /boards/{id}/users](#endpoint-17) | Um moderador do painel, em um painel PRIVADO | Painéis públicos e restritos retornam HTTP 400. |
| Painel | Favorito, exibir e relatar: [POST /boards/{id}/favorite](#endpoint-12), [DELETE /boards/{id}/favorite](#endpoint-13), [POST /boards/{id}/views](#endpoint-19), [POST /boards/{id}/reportAbuse](#endpoint-18) | Um aluno que pode ver o painel | |
| Publicar | Leitura: [GET /boards/{id}/posts](#endpoint-21), [GET /posts](#endpoint-23), [GET /posts/{id}](#endpoint-24) | Um aluno que pode ver o painel | Uma única leitura pode retornar uma publicação ativa, de rascunho ou retirada a qualquer um desses alunos. Uma postagem excluída retorna HTTP 400. |
| Publicar | Criar: [POST /boards/{id}/posts](#endpoint-22) | Um aluno com permissão para publicar no painel | O atributo `postingAllowed` do recurso do quadro fornece uma indicação de contexto do chamador. O proprietário é sempre o chamador. |
| Publicar | Editar conteúdo: [PATCH /posts/{id}](#endpoint-25) | Somente o proprietário da publicação | Um moderador de painel de discussão ou um administrador foi rejeitado. |
| Publicar | Alterar o fixar: [PATCH /posts/{id}](#endpoint-25) com um valor `isPinned` diferente | O proprietário da publicação que também é um moderador do painel ou um administrador | Somente o fixar é alterado nessa solicitação. |
| Publicar | Excluir: [DELETE /posts/{id}](#endpoint-26) | O proprietário da publicação ou um moderador do painel | |
| Publicar | Vote, relate e vote: [POST /posts/{id}/vote](#endpoint-29), [DELETE /posts/{id}/vote](#endpoint-30), [POST /posts/{id}/reportAbuse](#endpoint-28), [POST /posts/{id}/pollvote](#endpoint-27) | Um aluno que pode ver o painel | Uma votação ou um relatório precisa de uma posição ativa em um painel ativo. Um voto de pesquisa precisa de um `optionId` que pertença à pesquisa. |
| Comentário | Leitura: [GET /posts/{id}/comments](#endpoint-31), [GET /comments/{id}](#endpoint-33) | Um aluno que pode ver o painel | |
| Comentário | Criar: [POST /posts/{id}/comments](#endpoint-32) | Um aluno que pode ver o painel | A publicação deve estar ativa. |
| Comentário | Editar texto: [PATCH /comments/{id}](#endpoint-34) | Somente o proprietário do comentário | Um moderador, um administrador e o proprietário da publicação são rejeitados para uma edição de texto. |
| Comentário | Marcar ou desmarcar uma resposta correta: [PATCH /comments/{id}](#endpoint-34) com `isCorrectAnswer` | Somente o proprietário da publicação de PERGUNTA | Um comentarista que não é proprietário da publicação é rejeitado. Uma postagem de outro tipo retorna HTTP 400 `Post is not of type QUESTION`. |
| Comentário | Excluir: [DELETE /comments/{id}](#endpoint-35) | O proprietário do comentário ou um moderador do painel | |
| Comentário | Vote e relate: [POST /comments/{id}/vote](#endpoint-37), [DELETE /comments/{id}/vote](#endpoint-38), [POST /comments/{id}/reportAbuse](#endpoint-36) | Um aluno que pode ver o painel | O comentário, sua publicação e o painel devem estar ativos. |
| Responder | Leitura: [GET /comments/{id}/replies](#endpoint-39), [GET /replies/{id}](#endpoint-41) | Um aluno que pode ver o painel | |
| Responder | Criar: [POST /comments/{id}/replies](#endpoint-40) | Um aluno que pode ver o painel | O comentário deve estar ativo. |
| Responder | Editar: [PATCH /replies/{id}](#endpoint-42) | Somente o proprietário da resposta | O proprietário da postagem, o proprietário do comentário, um moderador e um administrador são rejeitados. |
| Responder | Excluir: [DELETE /replies/{id}](#endpoint-43) | O proprietário da resposta ou um moderador do painel | |
| Responder | Vote e relate: [POST /replies/{id}/vote](#endpoint-45), [DELETE /replies/{id}/vote](#endpoint-46), [POST /replies/{id}/reportAbuse](#endpoint-44) | Um aluno que pode ver o painel | A resposta, sua postagem e o painel devem estar ativos. |

Uma verificação de propriedade, moderador ou visibilidade com falha retorna HTTP 401 com o título `Unauthorized Access` e nenhum `source.info`. Um objeto ausente ou inativo retorna HTTP 400 com um título e `source.info`; consulte [Solução de problemas de erros](#errors). As edições são somente de proprietário, portanto, uma edição de conteúdo que falha com 401 não é corrigida por um moderador ou token de administrador.

<a id="setup"></a>

## Configuração de conta e integração

### Administrador de integração

1. No aplicativo do administrador de integração, registre um aplicativo com as concessões OAuth do aluno exigidas por suas operações.
2. Obtenha um token de acesso individual de contexto do aluno para o usuário conectado. Use `learner:read` para leituras e as concessões de gravação listadas em cada operação.
3. Mantenha segredos de aplicativos e credenciais administrativas em um back-end confiável. Uma operação `learner:write` também pode precisar de `learner:read` se o aplicativo executar uma GET de confirmação.
4. Confirme a região da conta e o público aprovado antes de apresentar dados de perfil, painel ou usuário.

### Administrador

1. Abra **Aprendizado Social > Configurações** e habilite o Aprendizado Social para a população pretendida. Para a primeira configuração, o controle Ativar também está disponível na página Atividade.
2. Configure o escopo do aluno interno usando a característica do usuário aplicável ou o campo ativo. Configure o escopo do aluno externo usando o perfil externo pretendido.
3. Verifique as **Permissões de criação do painel** antes de um aluno criar um painel. Escolha todos os alunos ou um grupo de alunos aprovado de acordo com a política da conta.
4. Escolha o modo de curadoria de conteúdo aplicável e configure conhecimento especializado e SMEs para o fluxo de trabalho de curadoria compatível.
5. Configure grupos de usuários especiais somente onde a participação entre escopos for planejada. As configurações de usuário especial não são concessões OAuth e não concedem a associação a um conselho privado.
6. Confirme se as habilidades usadas pelos painéis estão ativas e pertencem à conta.

A ajuda do administrador descreve um período de propagação de até 60 minutos para alterações relevantes de escopo, criação de quadro e configuração de usuário especial. Não use essa orientação de interface como uma resposta garantida ou um tempo de processamento para uma solicitação de API individual.

As chamadas de API de aprendizado social verificam se o aprendizado social está ativado para a conta e para o chamador antes de validarem os parâmetros de solicitação. Se não estiver habilitada, a chamada será rejeitada com HTTP 401 e o título `Unauthorized Access`, sem `source.info`. A API mantém um resultado ativado por até 30 minutos por usuário, para que as chamadas possam continuar funcionando por até 30 minutos depois que o Aprendizado social for desativado.

### Participantes do conselho e autores

Use a interface de aprendizado social para verificar o quadro selecionado e seu público atual antes de alterá-lo. O compartilhamento de grupo de usuários no quadro privado é um fluxo de trabalho administrativo separado da interface do usuário; os corpos dos membros neste guia identificam os usuários individuais. Uma função de autor por si só não concede um token de aluno, permissão de gerenciamento do quadro ou permissão para editar a publicação de outra pessoa.

Para respostas de pergunta, diferencie o **proprietário da publicação** do **proprietário do comentário**. O proprietário da publicação controla o marcador de resposta correto; o proprietário do comentário controla o conteúdo do comentário. Um moderador de painel ou um administrador não substitui essas verificações de propriedade em operações de PATCH de conteúdo.

<a id="authentication"></a>

## Autenticação, regiões e segurança de gravação

Essas operações exigem um aluno conectado e um token OAuth de contexto de aluno. **Os escopos são concessões OAuth, não funções de conta.** Uma concessão `admin:read` ou `admin:write` não é um superconjunto do acesso do aluno. Selecionar uma função na referência de API altera as operações exibidas, não as permissões de um token existente.

<a id="api-reference"></a>

### Testar na referência da API

| Região Conta | Referência da API do Swagger | Host da API |
| --- | --- | --- |
| EUA | [Abrir referência dos EUA](https://learningmanager.adobe.com/docs/primeapi/v2/) | https://learningmanager.adobe.com |
| UE | [Abrir referência da UE](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | https://learningmanagereu.adobe.com |
| APAC | [Abrir referência APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | https://learningmanagerapac.adobe.com |
| França | [Abrir referência de França](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | https://learningmanagerfr.adobe.com |

1. Abra a referência da região atribuída à conta. Use esse mesmo host para autorização e solicitações.
2. Em **Selecionar função**, escolha **Aluno**. Escolher **Administrador** não fornece as operações de Aprendizado Social cobertas aqui.
3. Selecione **Autorizar** e autorize o aplicativo para o aluno e a conta corretos.
4. Expanda o grupo de API e a operação. Substitua IDs de caminho de amostra e valores de consulta por IDs da conta de teste. Para uma gravação JSON-body, cole seu exemplo JSON separado no campo body.
5. Selecione **Experimente!**. Verifique a **URL da Solicitação**, o valor de **Curl** gerado e o status e o corpo da resposta.
6. Redija tokens de acesso, dados pessoais, URLs de mídia assinados e segredos de aplicativos antes de compartilhar qualquer saída.

**Experimente! envia uma solicitação real.** Usar uma conta de teste para criação de painel, alterações de associação, publicações, comentários, respostas, votos e exclusão. Não teste alterações destrutivas em relação ao conteúdo de produção do aluno.

### Cabeçalhos da solicitação

```http
Authorization: Bearer <learner-access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Para uma solicitação com um corpo JSON, envie também:

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

Todos os caminhos de solicitação abaixo começam com /primeapi/v2. Adicione um prefixo ao host da API atribuído à conta. As ações de POST e DELETE sem corpo não devem ser regravadas como solicitações de corpo JSON não documentadas.

### Privacidade e recuperação

Use um contexto de aluno autorizado por usuário conectado. Essas APIs não são um feed de dados de usuário anônimo ou compartilhado. Minimize os dados de perfil e menção mostrados no aplicativo e não transforme classificações sociais em toda a conta em um diretório de usuário irrestrito.

Mantenha a operação e o destino pretendidos antes de uma gravação. Após um tempo limite ou erro, verifique o objeto ou a lista atual antes de tentar novamente. Em particular, uma solicitação de criação de diretoria que falhou pode deixar uma diretoria sem a associação de habilidades desejada. Não presuma reversão, prevenção de duplicação ou um resultado de exatamente uma vez.

<a id="conventions"></a>

## IDs, cargas, paginação e limites

<a id="ids"></a>

### Obter as IDs corretas

| ID ou valor | Obter de | Use-o para |
| --- | --- | --- |
| ID do usuário atual | `GET /user`: `data.id` | Chamadas de perfil social e identificação do chamador somente de autoatendimento. |
| Outra ID de usuário | `GET /users` ou `GET /users/{id}`: usuário retornado `data.id` | Siga alvos, membros do painel, moderadores e filtros de usuários suportados. A descoberta do aluno permanece sujeita à sua própria visibilidade. |
| ID de perfil social | `GET /socialProfiles`: `data[].id`; é igual à ID de usuário | `GET /socialProfiles/{id}` e caminhos de lista de acompanhamento. Um usuário de conta não tem necessariamente um registro de estatísticas sociais. |
| ID do painel | `GET /boards`: `data[].id` ou `POST /boards`: `data.id` | Detalhes do painel, associação, publicações, favoritos, relatórios, exibições e pesquisa de usuário do painel. |
| ID da publicação | `GET /boards/{id}/posts` ou `GET /posts`: `data[].id`; resposta de criação `data.id` | Publique detalhes, comentários, votações, votos e publique reportagens. |
| ID do comentário | `GET /posts/{id}/comments`: `data[].id`; resposta de criação `data.id` | Detalhes de comentários, respostas, votos de comentários e relatórios de comentários. |
| ID da Resposta | `GET /comments/{id}/replies`: `data[].id`; resposta de criação `data.id` | Responda detalhadamente, responda aos votos e responda ao relatório. Não substitua uma ID de comentário. |
| ID de definição de habilidade | `GET /skills` ou `GET /skills/{id}`: habilidade retornada `data.id` | Associações de habilidades do quadro e filter.board.skills. Use IDs de habilidade numéricas ativas, não IDs de nível de habilidade ou IDs de exemplo compostas. |
| OptionId de pesquisa | `GET /posts/{id}`: opções na cadeia de caracteres JSON em `data.attributes.otherData` | `POST /posts/{id}/pollvote`. Use uma opção realmente retornada para essa pesquisa. |

`GET /user`, /users e /skills são APIs de descoberta de ID fora desses cinco grupos. Sua concessão de leitura é `learner:read` no contexto do aluno ou `admin:read` no contexto do administrador. Uma chamada de descoberta do administrador não autoriza uma gravação de Aprendizado social. Use a mesma conta e região para a descoberta e a operação subsequente.

Manter IDs como cadeias de caracteres exatamente como retornadas. As IDs de usuário, quadro, publicação, comentário e resposta identificam recursos diferentes mesmo quando os valores são semelhantes. Não divida uma ID, pluralize um tipo para inventar um ponto final ou substitua uma UUID por uma ID numérica. Os exemplos usam IDs fictícias e nomes; substituí-los é necessário, e nenhuma ID de exemplo garante o sucesso.

### Famílias de carga

As gravações de recursos comuns usam um objeto de dados com tipo, atributos e quaisquer relacionamentos suportados. Adições de membros do painel e moderadores em vez disso, usam uma matriz de dados de identificadores do usuário. Os campos legíveis de um recurso não são graváveis automaticamente.

Use corpos mínimos. Contagens, marcações de data e hora, status de voto calculado e vários outros campos de resposta não são edições. Os tipos corretos ainda importam mesmo quando um campo é ignorado. Uma ID de corpo é omitida na criação e deve corresponder ao caminho no PATCH. O URI determina o quadro pai, a publicação ou o comentário para a criação de uma criança.

### Paginação

As listas com deslocamento de página começam na página[deslocamento]=0 e normalmente usam a página[limite]=10. O máximo normal é 10 com e sem include. Use um tamanho de página positivo; uma página de tamanho zero pode produzir uma continuação que não avança.

Somente a pesquisa de usuário de quadro usa a página[cursor] neste guia. Use a continuação links.next retornada para a mesma conta, aluno, filtros, inclusões e ordem. Um cursor não é um ponto de verificação de sincronização durável, um instantâneo estável ou um feed de exatamente uma vez. Iniciar uma nova verificação para uma execução de sincronização posterior e proteger contra continuações repetidas.

A alteração de listas pode gerar duplicatas, omissões ou dados relacionados parcialmente disponíveis. Acompanhe os recursos por tipo e ID, não por posição da matriz. Uma página curta ou uma relação ausente não é um sinal de exclusão universal.

### Lotes e taxas de IDs de consulta

A consulta de ids está publicada em `GET /boards`, `GET /boards/{id}/posts`, `GET /posts/{id}/comments` e `GET /comments/{id}/replies`. Envie uma lista separada por vírgulas com no máximo 10 IDs. O modo IDs pode ignorar a manipulação de tamanho de página comum, mas não ignora restrições de conta ou caminho pai. O limite de consulta de 10 IDs não define um limite de corpo de associação JSON.

`GET /boards` publica 10 solicitações por minuto. Todas as outras operações aqui publicam 15 solicitações por minuto. Pace as chamadas e evite explosões. Use a taxa listada para a operação em vez de copiar um limite de outra família de API.

### Exemplos de solicitação e resposta de paginação

#### Exemplo de deslocamento

Use um tamanho de página deliberadamente pequeno de 2. Esses registros fictícios mostram como funciona uma continuação de deslocamento quando uma página inteira é retornada.

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards?page[offset]=0&page[limit]=2&sort=name&filter.state=ACTIVE
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/boards?page[offset]=0&page[limit]=2&sort=name&filter.state=ACTIVE",
    "next": "https://learningmanager.adobe.com/primeapi/v2/boards?page[offset]=2&page[limit]=2&sort=name&filter.state=ACTIVE"
  },
  "data": [
    {
      "id": "72101",
      "type": "board",
      "attributes": {
        "name": "API Practice",
        "state": "ACTIVE"
      }
    },
    {
      "id": "72102",
      "type": "board",
      "attributes": {
        "name": "Partner API Practice",
        "state": "ACTIVE"
      }
    }
  ]
}
```

Siga links.next sem alterar a classificação, o filtro, o tamanho da página, a conta ou o contexto do aluno. A URL mostrada é para uma conta dos EUA; use o host atribuído à conta real. Proteja-se contra uma continuação repetida e não reutilize uma lista de deslocamento como um ponto de verificação incremental durável.

#### Exemplo de cursor

Para a pesquisa de usuário do painel, comece sem o cursor. Se a resposta fornecer links.next, siga essa URL retornada ou reutilize seu valor de página[cursor] para o mesmo contexto de consulta.

```http
GET https://learningmanager.adobe.com/primeapi/v2/social/board/72101/user/search?query=Casey&page[limit]=10
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/social/board/72101/user/search?query=Casey&page[limit]=10",
    "next": "https://learningmanager.adobe.com/primeapi/v2/social/board/72101/user/search?query=Casey&page[limit]=10&page[cursor]=example-returned-cursor"
  },
  "data": [
    {
      "id": "48214",
      "type": "searchResult",
      "attributes": {
        "name": "Casey Chen",
        "modelType": "user"
      },
      "relationships": {
        "model": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        }
      }
    }
  ]
}
```

example-return-cursor é um stand-in fictício para uma continuação opaca retornada pelo serviço, e não um cursor válido para colar em uma solicitação ao vivo. Não derive um cursor de uma ID de usuário nem decodifique-o para criar um ponto de verificação de sincronização. Inicie uma nova sequência de pesquisa quando o contexto de consulta, inclusão ou aluno for alterado.

<a id="fields"></a>

## Campo de recurso e referência de relacionamento

As listas usam dados como uma matriz; os detalhes usam um objeto de dados. Cada recurso de nível superior tem tipo e ID. Ler valores comuns dos atributos. O vínculo de relacionamento contém somente o tipo e a ID vinculados. Use uma inclusão ou leitura de detalhes autorizada para todo o objeto relacionado. A presença de atributo pode diferir do contexto do chamador e da disponibilidade de dados.

### Perfil social

| Chave JSON exata | Tipo | Limite de uso/gravação |
| --- | --- | --- |
| `data.id` | String | A ID do usuário. Use `GET /user`, `GET /users` ou `GET /socialProfiles` para a ID apropriada. |
| `data.type` | String | socialProfile. |
| `data.attributes.postCount` | Inteiro | Contagem de post retornada; não gravável nestas operações. |
| `data.attributes.commentCount` | Inteiro | Contagem de comentários retornada; não gravável. |
| `data.attributes.followerCount` | Inteiro | Contagem de seguidores retornada; seguir/deixar de seguir são ações separadas. |
| `data.attributes.socialPoints` | Inteiro | Pontos sociais retornados; filter.window não converte isso em um total somente de janela. |
| `data.attributes.windowedStats.postCount` | Inteiro | Contagem de postagens inserida para a janela allTime/7/14/30 selecionada da lista. |
| `data.attributes.user` | Objeto | Atributos de usuário inseridos, não `relationships.user`. O objeto inserido omite a ID; use `data.id`. |

### Painel

| Chave JSON exata | Tipo | Limite de uso/gravação |
| --- | --- | --- |
| `data.attributes.name` | String | Nome não vazio obrigatório em create and PATCH. |
| `data.attributes.description` | String | Descrição simples; um campo de gravação com suporte. |
| `data.attributes.richTextdescription` | String | Ortografia publicada exata. O rich text não vazio tem precedência para uma gravação de descrição. |
| `data.attributes.visibility` | String | PUBLIC, PRIVATE ou RESTRICTED; necessário para criar e PATCH. |
| `data.attributes.state` | String | Leia o estado do ciclo de vida. Use ATIVE em exemplos e DELETE para exclusão; não PATCH DELETED/RETIRED. |
| `data.attributes.url` | String | URL do painel retornado; não o use como ponto de extremidade de ID ou OAuth. |
| `data.attributes.activityLevel` | String | Classificação de atividade retornada, não uma pontuação de atividade gravável. |
| `data.attributes.dateCreated / dateUpdated` | String | Informações de data retornadas; carimbos de data/hora não graváveis. |
| `data.attributes.postCount / viewsCount / userCount` | Inteiro | Contadores retornados; não edições diretas. Exibir registro é uma ação separada. |
| `data.attributes.isFavorite` | Booleano | Marcador favorito do chamador; use POST/DELETE favorito em vez de PATCH. |
| `data.attributes.postingAllowed` | Booleano | Indicação de contexto do chamador retornada, não uma concessão OAuth ou uma permissão de proprietário de conteúdo. |
| `data.relationships.createdBy.data` | Identificador | type=id do usuário e do criador. A criação usa o chamador; esse não é um controle create-as-user. |
| `data.relationships.skills.data[]` | matriz de identificadores | type=skill com IDs de definição de habilidade de `GET /skills`. Vinculação de associação de habilidade não vazia com suporte. |

### Publicar

| Chave JSON exata | Tipo | Limite de uso/gravação |
| --- | --- | --- |
| `data.attributes.text / richText` | String | Conteúdo. RichText não vazio tem precedência; o PATCH de publicação com texto omitido pode apagá-lo. |
| `data.attributes.postingType` | String | DEFAULT, QUESTION ou POLL para gravações de post fornecidas. |
| `data.attributes.state` | String | Estado do ciclo de vida de leitura; o estado pós-gravação fornecido aceita ATIVE. Use DELETE para exclusão. |
| `data.attributes.otherData` | String | Para POLL, uma string JSON contendo sua matriz de opções. Não é uma matriz direta de atributos JSON. |
| `data.attributes.thumbnailUrl` | String | Valor opcional de miniatura digitado quando usado. |
| `data.attributes.isPinned` | String | Forma de string como “true” ou “false”, não um booleano JSON. |
| `data.attributes.isAnswered` | Booleano | Marcador de resposta retornado. false pode limpá-lo no PATCH do proprietário; true não seleciona um comentário de resposta. |
| `data.attributes.isCurated` | Booleano | Informações de curadoria retornadas, onde houver; não é uma edição direta. |
| `data.attributes.dateCreated / dateUpdated` | String | Datas retornadas; dateUpdated pode incluir atividade. Carimbos de data/hora não graváveis. |
| `data.attributes.upVote / downVote / commentCount / viewsCount` | Inteiro | Contadores retornados; use as ações suportadas separadas. |
| `data.attributes.myVoteStatus` | String | Retornou informações de voto do chamador; não é um valor de consulta de voto ou comando de voto gravável. |
| `data.attributes.pollStats` | String | Retornou estatísticas de enquete onde houver; não é possível gravar. |
| `data.attributes.myPoll.optionId` | Inteiro | Seleção de chamador incorporada onde houver; use pollvote para enviar um ID de opção real. |
| `data.attributes.myPoll.dateCreated` | String | Carimbo de data/hora de seleção retornado; nenhuma ID de seleção de pesquisa autônoma é exposta aqui. |
| `data.attributes.resource` | Objeto | Atributos de recurso incorporados. Não é vínculo de `relationships.resource`. |
| `data.relationships.createdBy.data` | Identificador | Proprietário da publicação: type=user e id. O PATCH de conteúdo usa o contexto do aluno desse proprietário. |
| `data.relationships.parent.data` | Identificador | type=board e o ID da placa-mãe real. |
| `data.relationships.userMentions.data[]` | matriz de identificadores | Vinculação de usuário retornada para menções. Não encaminhado como uma criação/edição de menção garantida por esses órgãos. |

### Comentário

| Chave JSON exata | Tipo | Limite de uso/gravação |
| --- | --- | --- |
| `data.attributes.text / richText` | String | Conteúdo do comentário; richText não vazio tem precedência. A edição de conteúdo requer o proprietário do comentário. |
| `data.attributes.otherData` | String | Dados adicionais opcionais quando usados. |
| `data.attributes.commentMarker` | String | Marcador de posição de conteúdo quando usado; não é uma ID de post/comentário. |
| `data.attributes.isPinned` | String | Valor de fixar de cadeia de caracteres, não um booliano JSON. |
| `data.attributes.isCorrectAnswer` | Booleano | A alteração requer o proprietário da publicação de PERGUNTA pai. |
| `data.attributes.state` | String | Estado do ciclo de vida retornado; não encaminhado como uma transição de gravação de conteúdo. |
| `data.attributes.dateCreated / dateUpdated` | String | Carimbos de data/hora retornados; não graváveis. |
| `data.attributes.upVote / downVote / replyCount` | Inteiro | Contadores retornados; não edições diretas. |
| `data.attributes.myVoteStatus` | String | Informações de voto do chamador retornadas; não é um atributo de voto gravável. |
| `data.attributes.resource` | Objeto | Atributos de recurso incorporados quando presentes. |
| `data.relationships.createdBy.data` | Identificador | type=user e a ID do proprietário do comentário. |
| `data.relationships.parent.data` | Identificador | type=post e o ID da publicação principal. |
| `data.relationships.userMentions.data[]` | matriz de identificadores | Link de menção de usuário retornado; ele mesmo não concede permissão de gravação/tag. |

### Responder

| Chave JSON exata | Tipo | Limite de uso/gravação |
| --- | --- | --- |
| `data.attributes.text / richText` | String | Responder ao conteúdo; richText não vazio tem precedência. O PATCH de conteúdo requer o proprietário da resposta. |
| `data.attributes.otherData` | String | Dados adicionais opcionais quando usados. |
| `data.attributes.isPinned` | String | Valor de fixar de cadeia de caracteres, não um booliano JSON. |
| `data.attributes.state` | String | Estado do ciclo de vida retornado; não encaminhado como uma transição de gravação de conteúdo. |
| `data.attributes.dateCreated / dateUpdated` | String | Carimbos de data/hora retornados; não graváveis. |
| `data.attributes.upVote / downVote` | Inteiro | Contadores retornados; usar ações de voto em vez de escrever contadores. |
| `data.attributes.myVoteStatus` | String | Informações de voto do chamador retornadas; não um comando de entrada. |
| `data.attributes.resource` | Objeto | Atributos de recurso incorporados quando presentes. |
| `data.relationships.createdBy.data` | Identificador | type=user e a ID do proprietário da resposta. |
| `data.relationships.parent.data` | Identificador | type=comment e a ID de comentário principal. |
| `data.relationships.userMentions.data[]` | matriz de identificadores | Vinculação de menção de usuário retornada; não é uma ação garantida de gravação/marcação. |

### Recursos sociais incorporados e dados de pesquisa

| Chave JSON exata | Tipo | Limite de uso/gravação |
| --- | --- | --- |
| `attributes.resource.contentType` | String | Tipo de conteúdo de recurso retornado. Use o fluxo de trabalho de conteúdo/upload compatível com a conta pretendida para uma gravação de recurso. |
| `attributes.resource.data` | String | Dados ou URL do recurso. Um recurso de criação de comentários/respostas fornecido precisa de dados não vazios. |
| `attributes.resource.sourceUrl` | String | URL de origem retornada onde houver; não encaminhada como uma edição de criação de recurso comum nestes corpos de conteúdo. |
| `attributes.resource.state` | String | O estado retornado pode descrever processamento/sucesso/falha. Não é uma garantia de tempo de processamento. |
| `attributes.resource.duration` | Inteiro | Duração retornada em segundos; não encaminhada como uma edição de duração de corpo de conteúdo. |
| `attributes.resource.id` | Não presente | Essas respostas incorporadas não fornecem uma ID de recurso. Não invente um filtro de ID de recurso deste objeto. |
| `attributes.myPoll` | Objeto | OptionId e dateCreated incorporados. Nenhum invólucro de id/tipo ou vinculação `relationships.myPoll` é necessário. |

### Expansões de usuário, habilidade e nível de habilidade

Um usuário incluído é um recurso type=user de nível superior com sua própria id, atributos e relacionamentos permitidos. O `attributes.user` de um perfil social é um objeto de atributos incorporado, não o mesmo wrapper de nível superior. Os campos de par e próprio podem ser diferentes. Use os campos de nome/avatar necessários para o aplicativo e não divulgue detalhes privados do usuário simplesmente porque eles aparecem em uma lista de campos compartilhados.

| Recurso relacionado | Chaves de campo para leitura | Chaves de relacionamento |
| --- | --- | --- |
| usuário | `attributes.name`, avatarUrl, bio, contentLocale, email, enrollOnClick, fields, gamificationEnabled, lastLoginDate, metadados, pointsEarned, pointsRedeem, preferredResolution, perfil, atribuições, state, timeZoneCode, uiLocale, userType, userUniqueId; campo UUID binUserId onde retornado | `relationships.account.data` e `relationships.manager.data` onde permitido. Nem todos os campos de mesmo nível ou links de gerenciador estão disponíveis. |
| habilidade | `attributes.name`, descrição, estado | `relationships.levels.data[]` com type=skillLevel e suas próprias IDs. |
| skillLevel | `attributes.name`, nível (cadeia de caracteres), maxCredits (número), tipo onde houver | `relationships.skill.data`; opcional `relationships.badge.data` quando retornado. |

Obtenha uma ID de gerente de `relationships.manager.data` ou `GET /user?include=manager` de um usuário retornado onde for permitido e use um `GET /users/{id}` autorizado separadamente. Obtenha uma ID de conta de `GET /user?include=account` ou retornou `relationships.account.data`; não é uma substituição para o host regional ou um campo de corpo nessas operações. Obtenha IDs de nível de habilidade de `GET /skills/{skillId}?include=levels` ou a vinculação de níveis retornados da habilidade. Se for usado um vínculo de medalha opcional para exibição, obtenha a ID da medalha no nível de habilidade retornado `relationships.badge.data` (por exemplo, até `GET /skills/{skillId}?include=levels`) e use um `GET /badges/{id}` autorizado separadamente. Não substitua uma ID de medalha por uma ID de definição de habilidade da placa.

### Resultado da pesquisa de usuário do painel

| Chave exata | Significado |
| --- | --- |
| `data[].type` / id | Identidade do recurso searchResult primário. |
| `data[].attributes.name`, modelType, modelSubType, state, description | As informações de pesquisa/exibição retornadas foram preenchidas. Esta pesquisa de usuário do quadro não é uma pesquisa de catálogo ou curso. |
| `data[].attributes.snippets[].snippet` / snippetType | Texto de trecho incorporado e indicação de campo correspondente. O texto do snippet pode incluir marcação de realce. |
| `data[].attributes.email` | Não preenchido como um atributo de resultado de pesquisa de aluno de nível superior nesta operação. Um snippet não é uma exportação de email irrestrita. |
| `data[].relationships.model.data` | O tipo/ID real relacionado. A relação compartilhada é polimórfica; esta operação de expansão suportada tem como alvo os usuários. |
| incluído[] | Recursos completos relacionados onde solicitado e disponível; unir por tipo e id, não posição do resultado da pesquisa. |

### Corpo do relatório e informações sobre o erro

Corpos de relatório para postagens, comentários e respostas usam `data.type`=reportAbuse e `data.attributes.reason` como cadeia de caracteres. Relatórios bem-sucedidos não retornam nenhum recurso de relatório. O relatório do conselho é uma ação sem corpo. Para falhas de solicitação tratadas, leia as informações simples de status/título/origem descritas em [Solução de problemas de erros](#errors) e inspecione o código/errorId somente quando presente.

Atributos desconhecidos podem ser ignorados, enquanto tipos incorretos em campos reconhecidos ainda podem falhar. Use os corpos mínimos de ponto final e confirme os valores pretendidos após cada gravação; não cole uma resposta inteira no PATCH.

<a id="includes"></a>

## Usar include para recuperar informações relacionadas

### Ler vínculo e atributos incorporados de forma diferente

Use incluir somente onde a operação publicar e consumir. Uma solicitação de limpeza é aquela sem uma consulta de inclusão. Uma resposta limpa ainda pode conter vínculo de relação, objetos incorporados ou usuários de menção incluídos automaticamente. Os exemplos abreviados abaixo demonstram as teclas para navegar; eles não garantem que todos os objetos vinculados ou atributos de mesmo nível sejam retornados.

| Local da resposta | Como usá-lo |
| --- | --- |
| dados ou dados[] | Recurso(s) principal(is); mantém o tipo e a ID. |
| `data.attributes` | Atributos legíveis comuns e objetos incorporados. |
| `data.relationships.<name>.data` | Tipo/ligação de ID relacionado. Um identificador de ligação não é o objeto totalmente relacionado. |
| incluído[] | Recursos totalmente relacionados quando disponíveis; corresponder pelo par (tipo, id). |
| `attributes.user` / windowedStats em um socialProfile | Atributos inseridos, não `relationships.user` ou um wrapper de usuário incluído. Use o perfil `data.id` para a ID de usuário. |
| `attributes.resource` / myPoll no conteúdo | Valores incorporados, não vinculação de ID a um recurso incluído separado. |
| `meta.errors[]` onde houver | Uma resposta HTTP bem-sucedida pode conter informações de carregamento parcial. A vinculação relacionada também pode ser omitida quando não pode ser resolvida. |

Em cada etapa, combine o **tipo e a ID vinculados** com um objeto incluído. Não coincidir somente com a ID ou a posição da matriz. Não derive um URI de acompanhamento pluralizando um tipo de recurso. Use os detalhes compatíveis ou os endpoints de descoberta de ID descritos neste guia.

A vírgula normalmente solicita caminhos de relacionamento irmão, como createdBy, habilidades em uma leitura de painel. O ponto segue uma cadeia, como skills.levels. **A pesquisa de usuário de painel é uma exceção:** use um caminho separado por pontos por solicitação; não combine suas expansões de modelo com vírgulas.

| Exemplo de include | Significado |
| --- | --- |
| createdBy,habilidades | Criador do painel e habilidades associadas. |
| skill.levels | Habilidades do quadro e, em seguida, os níveis de habilidade vinculados. |
| parent.parent | Para um comentário: sua publicação, depois o quadro da publicação. Para uma resposta: o seu comentário, em seguida, o post do comentário. |
| parent.parent.parent | Para uma resposta: comente, publique e, em seguida, faça o painel. |
| model.manager | Para pesquisa de usuário do painel de discussão: o usuário vinculado e, em seguida, o gerente desse usuário, quando permitido. |
| `data.relationships.parent` | Incorreto: as chaves do contêiner de resposta não são segmentos include-path. |
| `attributes.resource` | Sintaxe de inclusão incorreta: resource é um atributo incorporado a ser lido, não uma expressão de caminho de resposta a ser enviada. |

Mantenha os filtros, a ordem e o tamanho da página originais ao adicionar uma inclusão. Comece na primeira página quando o contexto de inclusão for alterado e mantenha o mesmo contexto ao seguir as continuações. O máximo de páginas normal permanece 10. Para a pesquisa do usuário do painel, cada caminho de inclusão tem um máximo de sete segmentos separados por pontos.

### Incluir suporte por operação e função

| # | Operação | Inclusão do aluno | Inclusão do administrador | Expansão/alternativa | Tecla para Inspect |
| --- | --- | --- | --- | --- | --- |
| 1 | `GET /socialProfiles` | Não publicado/consumido | Não disponível | Leia user e windowedStats diretamente de atributos onde retornado. | `data[].attributes.user` / windowedStats |
| 2 | `GET /socialProfiles/{id}` | Não publicado/consumido | Não disponível | Leia user e windowedStats diretamente de atributos onde retornado. | `data.attributes.user` / windowedStats |
| 3 | `GET /socialProfiles/{id}/followed` | Não publicado/consumido | Não disponível | Leia user e windowedStats diretamente de atributos onde retornado. | `data[].attributes.user` / windowedStats |
| 4 | `GET /socialProfiles/{id}/followers` | Não publicado/consumido | Não disponível | Leia user e windowedStats diretamente de atributos onde retornado. | `data[].attributes.user` / windowedStats |
| 5 | `POST /socialProfiles/{id}/followers` | Não publicado/consumido | Não disponível | Leia user e windowedStats diretamente de atributos onde retornado. | Nenhum corpo de recurso retornado. |
| 6 | `DELETE /socialProfiles/{id}/followers` | Não publicado/consumido | Não disponível | Leia user e windowedStats diretamente de atributos onde retornado. | Nenhum corpo de recurso retornado. |
| 7 | `GET /boards` | Publicado | Não disponível | createdBy; habilidades; em seguida, skills.levels | `data[].relationships.createdBy.data` / `relationships.skills.data[]` |
| 8 | `GET /boards/{id}` | Publicado | Não disponível | createdBy; habilidades; em seguida, skills.levels | `data.relationships.createdBy.data` / `relationships.skills.data[]` |
| 9 | `POST /boards` | Não publicado/consumido | Não disponível | Não incluir nesta gravação; use sua GET de confirmação quando aplicável. | O vínculo de recurso retornado não adiciona uma consulta de inclusão a essa gravação. |
| 10 | `PATCH /boards/{id}` | Não publicado/consumido | Não disponível | Não incluir nesta gravação; use sua GET de confirmação quando aplicável. | O vínculo de recurso retornado não adiciona uma consulta de inclusão a essa gravação. |
| 11 | `DELETE /boards/{id}` | Não publicado/consumido | Não disponível | Use a operação de limpeza; nenhuma expansão de recursos relacionados é fornecida. | Nenhuma resposta de inclusão é prometida. |
| 12 | `POST /boards/{id}/favorite` | Não publicado/consumido | Não disponível | Use a operação de limpeza; nenhuma expansão de recursos relacionados é fornecida. | Nenhuma resposta de inclusão é prometida. |
| 13 | `DELETE /boards/{id}/favorite` | Não publicado/consumido | Não disponível | Use a operação de limpeza; nenhuma expansão de recursos relacionados é fornecida. | Nenhuma resposta de inclusão é prometida. |
| 14 | `GET /boards/{id}/moderators` | Publicado | Não disponível | conta; gerente ou gerente permitido.gerente | `data[].relationships.account.data` / manager.data |
| 15 | `POST /boards/{id}/moderators` | Não publicado/consumido | Não disponível | Não incluir nesta gravação; use sua GET de confirmação quando aplicável. | Nenhum corpo de recurso retornado. |
| 16 | `GET /boards/{id}/users` | Publicado | Não disponível | conta; gerente ou gerente permitido.gerente | `data[].relationships.account.data` / manager.data |
| 17 | `POST /boards/{id}/users` | Não publicado/consumido | Não disponível | Não incluir nesta gravação; use sua GET de confirmação quando aplicável. | Nenhum corpo de recurso retornado. |
| 18 | `POST /boards/{id}/reportAbuse` | Não publicado/consumido | Não disponível | Use a operação de limpeza; nenhuma expansão de recursos relacionados é fornecida. | Nenhuma resposta de inclusão é prometida. |
| 19 | `POST /boards/{id}/views` | Publicado, mas ignorado | Não disponível | Use `GET /boards/{id}` separadamente para dados de placa relacionados. | Nenhum corpo é devolvido. |
| 20 | `GET /social/board/{boardId}/user/search` | Publicado | Não disponível | Um caminho por chamada: model, depois model.manager onde permitido | `data[].relationships.model.data` |
| 21 | `GET /boards/{id}/posts` | Publicado | Não disponível | parent; createdBy; depois parent.skills ou parent.createdBy | `data[].relationships.parent.data` / createdBy.data |
| 22 | `POST /boards/{id}/posts` | Não publicado/consumido | Não disponível | Não incluir nesta gravação; use sua GET de confirmação quando aplicável. | O vínculo de recurso retornado não adiciona uma consulta de inclusão a essa gravação. |
| 23 | `GET /posts` | Publicado | Não disponível | parent; createdBy; depois parent.skills ou parent.createdBy | `data[].relationships.parent.data` / createdBy.data |
| 24 | `GET /posts/{id}` | Publicado | Não disponível | parent; createdBy; depois parent.skills ou parent.createdBy | `data.relationships.parent.data` / createdBy.data |
| 25 | `PATCH /posts/{id}` | Não publicado/consumido | Não disponível | Não incluir nesta gravação; use sua GET de confirmação quando aplicável. | O vínculo de recurso retornado não adiciona uma consulta de inclusão a essa gravação. |
| 26 | `DELETE /posts/{id}` | Não publicado/consumido | Não disponível | Use a operação de limpeza; nenhuma expansão de recursos relacionados é fornecida. | Nenhuma resposta de inclusão é prometida. |
| 27 | `POST /posts/{id}/pollvote` | Não publicado/consumido | Não disponível | Use a operação de limpeza; nenhuma expansão de recursos relacionados é fornecida. | Nenhuma resposta de inclusão é prometida. |
| 28 | `POST /posts/{id}/reportAbuse` | Não publicado/consumido | Não disponível | Não incluir nesta gravação; use sua GET de confirmação quando aplicável. | Nenhum corpo de recurso retornado. |
| 29 | `POST /posts/{id}/vote` | Não publicado/consumido | Não disponível | Use a operação de limpeza; nenhuma expansão de recursos relacionados é fornecida. | Nenhuma resposta de inclusão é prometida. |
| 30 | `DELETE /posts/{id}/vote` | Não publicado/consumido | Não disponível | Use a operação de limpeza; nenhuma expansão de recursos relacionados é fornecida. | Nenhuma resposta de inclusão é prometida. |
| 31 | `GET /posts/{id}/comments` | Publicado | Não disponível | parent; createdBy; depois parent.parent | `data[].relationships.parent.data` / createdBy.data |
| 32 | `POST /posts/{id}/comments` | Não publicado/consumido | Não disponível | Não incluir nesta gravação; use sua GET de confirmação quando aplicável. | O vínculo de recurso retornado não adiciona uma consulta de inclusão a essa gravação. |
| 33 | `GET /comments/{id}` | Publicado | Não disponível | parent; createdBy; depois parent.parent | `data.relationships.parent.data` / createdBy.data |
| 34 | `PATCH /comments/{id}` | Não publicado/consumido | Não disponível | Não incluir nesta gravação; use sua GET de confirmação quando aplicável. | O vínculo de recurso retornado não adiciona uma consulta de inclusão a essa gravação. |
| 35 | `DELETE /comments/{id}` | Não publicado/consumido | Não disponível | Use a operação de limpeza; nenhuma expansão de recursos relacionados é fornecida. | Nenhuma resposta de inclusão é prometida. |
| 36 | `POST /comments/{id}/reportAbuse` | Não publicado/consumido | Não disponível | Não incluir nesta gravação; use sua GET de confirmação quando aplicável. | Nenhum corpo de recurso retornado. |
| 37 | `POST /comments/{id}/vote` | Não publicado/consumido | Não disponível | Use a operação de limpeza; nenhuma expansão de recursos relacionados é fornecida. | Nenhuma resposta de inclusão é prometida. |
| 38 | `DELETE /comments/{id}/vote` | Não publicado/consumido | Não disponível | Use a operação de limpeza; nenhuma expansão de recursos relacionados é fornecida. | Nenhuma resposta de inclusão é prometida. |
| 39 | `GET /comments/{id}/replies` | Publicado | Não disponível | parent; createdBy; em seguida, parent.parent.parent | `data[].relationships.parent.data` / createdBy.data |
| 40 | `POST /comments/{id}/replies` | Não publicado/consumido | Não disponível | Não incluir nesta gravação; use sua GET de confirmação quando aplicável. | O vínculo de recurso retornado não adiciona uma consulta de inclusão a essa gravação. |
| 41 | `GET /replies/{id}` | Publicado | Não disponível | parent; createdBy; em seguida, parent.parent.parent | `data.relationships.parent.data` / createdBy.data |
| 42 | `PATCH /replies/{id}` | Não publicado/consumido | Não disponível | Não incluir nesta gravação; use sua GET de confirmação quando aplicável. | O vínculo de recurso retornado não adiciona uma consulta de inclusão a essa gravação. |
| 43 | `DELETE /replies/{id}` | Não publicado/consumido | Não disponível | Use a operação de limpeza; nenhuma expansão de recursos relacionados é fornecida. | Nenhuma resposta de inclusão é prometida. |
| 44 | `POST /replies/{id}/reportAbuse` | Não publicado/consumido | Não disponível | Não incluir nesta gravação; use sua GET de confirmação quando aplicável. | Nenhum corpo de recurso retornado. |
| 45 | `POST /replies/{id}/vote` | Não publicado/consumido | Não disponível | Use a operação de limpeza; nenhuma expansão de recursos relacionados é fornecida. | Nenhuma resposta de inclusão é prometida. |
| 46 | `DELETE /replies/{id}/vote` | Não publicado/consumido | Não disponível | Use a operação de limpeza; nenhuma expansão de recursos relacionados é fornecida. | Nenhuma resposta de inclusão é prometida. |

### Painel: criador, habilidades e níveis de habilidade

Use `learner:read` e uma ID de painel retornada por `GET /boards`. Os mesmos campos aparecem em dados[] para a lista de painéis. Substitua cada ID de exemplo pelos valores da conta de teste.

#### Comece com uma chamada de painel limpa

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72101
```

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice",
      "visibility": "PUBLIC"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          }
        ]
      }
    }
  }
}
```

Leia `data.attributes.name` e o vínculo disponível. `data.relationships.createdBy.data` é um identificador de usuário; `data.relationships.skills.data[]` contém identificadores de habilidade. O exemplo é somente de vinculação, não uma garantia de que as respostas limpas nunca contenham objetos incluídos.

#### Adicionar o criador

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72101?include=createdBy
```

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice",
      "visibility": "PUBLIC"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "48213",
      "type": "user",
      "attributes": {
        "name": "Jordan Lee",
        "avatarUrl": "https://example.com/avatars/48213.png"
      }
    }
  ]
}
```

Siga createdBy.data com type=user/id=48213, localize esse par incluído e leia o `attributes.name` do usuário correspondente. Não ler um usuário completo em `relationships.createdBy.data.attributes`.

#### Adicione as habilidades junto com o criador

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72101?include=createdBy,skills
```

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice",
      "visibility": "PUBLIC"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "48213",
      "type": "user",
      "attributes": {
        "name": "Jordan Lee",
        "avatarUrl": "https://example.com/avatars/48213.png"
      }
    },
    {
      "id": "5107",
      "type": "skill",
      "attributes": {
        "name": "API Integration",
        "state": "Active"
      },
      "relationships": {
        "levels": {
          "data": [
            {
              "id": "5107_1",
              "type": "skillLevel"
            }
          ]
        }
      }
    }
  ]
}
```

Siga cada identificador skills.data[] com type=skill. Leia o `attributes.name`/estado da habilidade correspondente e sua vinculação de níveis. As IDs de definição de habilidade vêm de `GET /skills`; as IDs de nível de habilidade vêm do vínculo de níveis retornados ou `GET /skills/{skillId}?include=levels`.

#### Continuar das habilidades para os níveis

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72101?include=createdBy,skills.levels
```

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice",
      "visibility": "PUBLIC"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "48213",
      "type": "user",
      "attributes": {
        "name": "Jordan Lee",
        "avatarUrl": "https://example.com/avatars/48213.png"
      }
    },
    {
      "id": "5107",
      "type": "skill",
      "attributes": {
        "name": "API Integration",
        "state": "Active"
      },
      "relationships": {
        "levels": {
          "data": [
            {
              "id": "5107_1",
              "type": "skillLevel"
            }
          ]
        }
      }
    },
    {
      "id": "5107_1",
      "type": "skillLevel",
      "attributes": {
        "name": "Foundation",
        "level": "1",
        "maxCredits": 10
      },
      "relationships": {
        "skill": {
          "data": {
            "id": "5107",
            "type": "skill"
          }
        }
      }
    }
  ]
}
```

Primeiro combine o quadro -> habilidade por tipo/id e, em seguida, siga a `relationships.levels.data[]` dessa habilidade para type=skillLevel/id=5107_1. Nível de leitura.`attributes.level` como cadeia de caracteres e maxCredits como número. A ID de nível de exemplo é um valor retornado ilustrativo; não a construa a partir da ID da habilidade.

### Publicação: quadro principal e habilidades do quadro

Use uma ID de postagem de `GET /boards/{id}/posts` ou `GET /posts`. Manter a classificação explícita e o filtro de estado da lista ao expandir uma resposta de lista.

#### Ler uma publicação sem incluir

```http
GET https://learningmanager.adobe.com/primeapi/v2/posts/93101
```

```json
{
  "data": {
    "id": "93101",
    "type": "post",
    "attributes": {
      "text": "Which checks help before posting to a private board?",
      "postingType": "QUESTION"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "72101",
          "type": "board"
        }
      }
    }
  }
}
```

Leia `data.type`=publicação e `data.relationships.parent.data`. A página principal tem type=board, não type=post. Esse vínculo fornece a ID da placa para as leituras de placa subsequentes.

#### Resolver o problema da placa mãe

```http
GET https://learningmanager.adobe.com/primeapi/v2/posts/93101?include=parent
```

```json
{
  "data": {
    "id": "93101",
    "type": "post",
    "attributes": {
      "text": "Which checks help before posting to a private board?",
      "postingType": "QUESTION"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "72101",
          "type": "board"
        }
      }
    }
  },
  "included": [
    {
      "id": "72101",
      "type": "board",
      "attributes": {
        "name": "API Practice",
        "visibility": "PUBLIC"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "skills": {
          "data": [
            {
              "id": "5107",
              "type": "skill"
            }
          ]
        }
      }
    }
  ]
}
```

Corresponder parent.data type=board/id=72101 em incluído. Leia o `attributes.name` dessa placa e seu próprio vínculo de criador/habilidade.

#### Estender às habilidades do painel

```http
GET https://learningmanager.adobe.com/primeapi/v2/posts/93101?include=parent,parent.skills
```

```json
{
  "data": {
    "id": "93101",
    "type": "post",
    "attributes": {
      "text": "Which checks help before posting to a private board?",
      "postingType": "QUESTION"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "72101",
          "type": "board"
        }
      }
    }
  },
  "included": [
    {
      "id": "72101",
      "type": "board",
      "attributes": {
        "name": "API Practice",
        "visibility": "PUBLIC"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "skills": {
          "data": [
            {
              "id": "5107",
              "type": "skill"
            }
          ]
        }
      }
    },
    {
      "id": "5107",
      "type": "skill",
      "attributes": {
        "name": "API Integration",
        "state": "Active"
      },
      "relationships": {
        "levels": {
          "data": [
            {
              "id": "5107_1",
              "type": "skillLevel"
            }
          ]
        }
      }
    }
  ]
}
```

O segundo caminho continua a partir do `relationships.skills.data[]` do painel, não dos atributos da postagem. Corresponda type=skill/id=5107 e leia seu nome. parent.skills.levels podem continuar usando o mesmo relacionamento de nível de habilidade retornado, quando disponível.

### Comentário: post, then board

#### Comece com um comentário simples

```http
GET https://learningmanager.adobe.com/primeapi/v2/comments/112101
```

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "text": "Check the board audience and permitted access."
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48214",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "93101",
          "type": "post"
        }
      }
    }
  }
}
```

O vínculo pai do comentário é type=post/id=93101. Seu vínculo createdBy identifica o proprietário do comentário, não o proprietário da publicação de perguntas.

#### Resolver a publicação

```http
GET https://learningmanager.adobe.com/primeapi/v2/comments/112101?include=parent
```

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "text": "Check the board audience and permitted access."
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48214",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "93101",
          "type": "post"
        }
      }
    }
  },
  "included": [
    {
      "id": "93101",
      "type": "post",
      "attributes": {
        "text": "Which checks help before posting to a private board?",
        "postingType": "QUESTION"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "72101",
            "type": "board"
          }
        }
      }
    }
  ]
}
```

Localize type=post/id=93101 em incluído. Leia postingType e o próprio criador e o vínculo pai da publicação. Essas chaves são úteis para o fluxo de trabalho de resposta de pergunta autorizado separadamente.

#### Continuar no painel

```http
GET https://learningmanager.adobe.com/primeapi/v2/comments/112101?include=parent,parent.parent
```

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "text": "Check the board audience and permitted access."
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48214",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "93101",
          "type": "post"
        }
      }
    }
  },
  "included": [
    {
      "id": "93101",
      "type": "post",
      "attributes": {
        "text": "Which checks help before posting to a private board?",
        "postingType": "QUESTION"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "72101",
            "type": "board"
          }
        }
      }
    },
    {
      "id": "72101",
      "type": "board",
      "attributes": {
        "name": "API Practice",
        "visibility": "PUBLIC"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "skills": {
          "data": [
            {
              "id": "5107",
              "type": "skill"
            }
          ]
        }
      }
    }
  ]
}
```

Siga os `relationships.parent.data` da postagem incluída para type=board/id=72101. Combine esse par no incluído e leia seu nome. Não trate parent.parent como um segundo atributo pai no comentário principal.

### Resposta: comentário, publicação e quadro

#### Comece com uma resposta limpa

```http
GET https://learningmanager.adobe.com/primeapi/v2/replies/121101
```

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned IDs for the same account."
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48215",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "112101",
          "type": "comment"
        }
      }
    }
  }
}
```

O vínculo pai da resposta é type=comment/id=112101. Não é um post ou identificador de quadro.

#### Resolver o comentário

```http
GET https://learningmanager.adobe.com/primeapi/v2/replies/121101?include=parent
```

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned IDs for the same account."
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48215",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "112101",
          "type": "comment"
        }
      }
    }
  },
  "included": [
    {
      "id": "112101",
      "type": "comment",
      "attributes": {
        "text": "Check the board audience and permitted access."
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "93101",
            "type": "post"
          }
        }
      }
    }
  ]
}
```

Corresponde ao comentário principal em incluído. Leia seu texto e sua própria ligação de postagens. Não reutilize a ID de resposta principal como uma ID de comentário.

#### Adicionar a publicação principal

```http
GET https://learningmanager.adobe.com/primeapi/v2/replies/121101?include=parent,parent.parent
```

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned IDs for the same account."
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48215",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "112101",
          "type": "comment"
        }
      }
    }
  },
  "included": [
    {
      "id": "112101",
      "type": "comment",
      "attributes": {
        "text": "Check the board audience and permitted access."
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "93101",
            "type": "post"
          }
        }
      }
    },
    {
      "id": "93101",
      "type": "post",
      "attributes": {
        "text": "Which checks help before posting to a private board?",
        "postingType": "QUESTION"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "72101",
            "type": "board"
          }
        }
      }
    }
  ]
}
```

Siga os parent.data do comentário incluído para type=post/id=93101. Leia o texto da publicação, postingType e o vínculo com o painel.

#### Continuar no painel

```http
GET https://learningmanager.adobe.com/primeapi/v2/replies/121101?include=parent,parent.parent,parent.parent.parent
```

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned IDs for the same account."
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48215",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "112101",
          "type": "comment"
        }
      }
    }
  },
  "included": [
    {
      "id": "112101",
      "type": "comment",
      "attributes": {
        "text": "Check the board audience and permitted access."
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "93101",
            "type": "post"
          }
        }
      }
    },
    {
      "id": "93101",
      "type": "post",
      "attributes": {
        "text": "Which checks help before posting to a private board?",
        "postingType": "QUESTION"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "72101",
            "type": "board"
          }
        }
      }
    },
    {
      "id": "72101",
      "type": "board",
      "attributes": {
        "name": "API Practice",
        "visibility": "PUBLIC"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "skills": {
          "data": [
            {
              "id": "5107",
              "type": "skill"
            }
          ]
        }
      }
    }
  ]
}
```

Desviar resposta -> comentário -> postagem -> painel, tipo e ID correspondentes em cada etapa. Os recursos correspondentes podem aparecer em qualquer ordem em incluídos. O caminho são três segmentos de relacionamento, não três nomes de contêiner JSON.

### Listas de usuários e moderadores do painel

Ambas as leituras de lista retornam recursos de usuário, mas representam diferentes funções de associação. Use os relacionamentos permitidos pelo usuário para um include; não solicite include=board. O mesmo padrão de expansão se aplica a /moderators.

#### Ler uma lista de usuários limpa

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72102/users?page[offset]=0&page[limit]=10
```

```json
{
  "data": [
    {
      "id": "48214",
      "type": "user",
      "attributes": {
        "name": "Casey Chen",
        "avatarUrl": "https://example.com/avatars/48214.png"
      }
    }
  ]
}
```

Leia cada usuário `data[].id` e os atributos de exibição necessários. Uma listagem vazia não valida, por si só, a existência do painel ou prova que não existem outras funções de participante.

#### Adicionar um relacionamento de conta permitido

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72102/users?page[offset]=0&page[limit]=10&include=account
```

```json
{
  "data": [
    {
      "id": "48214",
      "type": "user",
      "attributes": {
        "name": "Casey Chen",
        "avatarUrl": "https://example.com/avatars/48214.png"
      },
      "relationships": {
        "account": {
          "data": {
            "id": "9011",
            "type": "account"
          }
        }
      }
    }
  ],
  "included": [
    {
      "id": "9011",
      "type": "account",
      "attributes": {
        "name": "Example Learning Account"
      }
    }
  ]
}
```

Quando a relação de conta estiver disponível, corresponda type=account/id=9011 em incluído. Obtenha IDs de conta do vínculo de conta de usuário retornado ou `GET /user?include=account`, não de um objeto de usuário incorporado de perfil social. Uma expansão de gerenciador permitida segue o mesmo padrão de ligação de usuário; uma cadeia de gerenciadores de pares privados pode estar ausente.

### Pesquisa do usuário da placa e o modelo polimórfico

O recurso searchResult compartilhado tem uma relação de modelo polimórfica. Leia o `relationships.model.data.type`/id real antes de escolher como navegar no objeto incluído. Essa operação de usuário do quadro expande os usuários; alterar a inclusão não é uma maneira de pesquisar um curso, catálogo ou outra família de modelos.

#### Comece com uma pesquisa limpa do usuário do painel

```http
GET https://learningmanager.adobe.com/primeapi/v2/social/board/72101/user/search?query=Casey&page[limit]=10
```

```json
{
  "data": [
    {
      "id": "48214",
      "type": "searchResult",
      "attributes": {
        "name": "Casey Chen",
        "modelType": "user"
      },
      "relationships": {
        "model": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        }
      }
    }
  ]
}
```

O tipo primário é searchResult, enquanto o vínculo de modelo tem type=user. Faça a correspondência usando o vínculo de modelo, não presumindo que cada ID principal pertença a um tipo de usuário/recurso arbitrário.

#### Solicitar o usuário vinculado

```http
GET https://learningmanager.adobe.com/primeapi/v2/social/board/72101/user/search?query=Casey&page[limit]=10&include=model
```

```json
{
  "data": [
    {
      "id": "48214",
      "type": "searchResult",
      "attributes": {
        "name": "Casey Chen",
        "modelType": "user"
      },
      "relationships": {
        "model": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        }
      }
    }
  ],
  "included": [
    {
      "id": "48214",
      "type": "user",
      "attributes": {
        "name": "Casey Chen",
        "avatarUrl": "https://example.com/avatars/48214.png"
      }
    }
  ]
}
```

Corresponda model.data type=user/id=48214 e leia o `attributes.name` do usuário incluído. Um atributo de e-mail de resultado da pesquisa de aluno de nível superior não é preenchido por essa operação.

#### Estender com um caminho de gerenciador, onde permitido

```http
GET https://learningmanager.adobe.com/primeapi/v2/social/board/72101/user/search?query=Casey&page[limit]=10&include=model.manager
```

```json
{
  "data": [
    {
      "id": "48214",
      "type": "searchResult",
      "attributes": {
        "name": "Casey Chen",
        "modelType": "user"
      },
      "relationships": {
        "model": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        }
      }
    }
  ],
  "included": [
    {
      "id": "48214",
      "type": "user",
      "attributes": {
        "name": "Casey Chen",
        "avatarUrl": "https://example.com/avatars/48214.png"
      },
      "relationships": {
        "manager": {
          "data": {
            "id": "48216",
            "type": "user"
          }
        }
      }
    },
    {
      "id": "48216",
      "type": "user",
      "attributes": {
        "name": "Taylor Morgan",
        "avatarUrl": "https://example.com/avatars/48216.png"
      }
    }
  ]
}
```

Se o vínculo permitido for retornado, corresponda primeiro ao usuário modelo, depois ele `relationships.manager.data` para type=user/id=48216. A ID do gerente vem do vínculo retornado ou de uma leitura de usuário autorizado separadamente. Este é um exemplo de forma condicional; nenhum gerenciador é fabricado quando o vínculo está ausente. Use um caminho, model.manager, em vez de include=model,model.manager.

### Ler conteúdo incorporado sem inventar uma relação

```json
{
  "data": {
    "id": "93102",
    "type": "post",
    "attributes": {
      "postingType": "POLL",
      "text": "Which check should be completed first?",
      "otherData": "[{\"id\":1,\"text\":\"Check board visibility\",\"resourceId\":null},{\"id\":2,\"text\":\"Check caller access\",\"resourceId\":null}]",
      "myPoll": {
        "optionId": 2,
        "dateCreated": "2026-10-21T11:00:00.000Z"
      },
      "resource": {
        "contentType": "FILE",
        "data": "https://example.com/social/test-file.pdf",
        "sourceUrl": "https://example.com/social/test-file.pdf",
        "state": "SUCCESS",
        "duration": 0
      }
    }
  }
}
```

Nesta forma abreviada, myPoll e resource são atributos incorporados. Leia myPoll.optionId como a seleção retornada e leia resource.data como o valor/URL do recurso. Nenhum dos objetos fornece uma ID para ser usada como um filtro de recurso separado nesses cinco grupos. As IDs de opção vêm das opções representadas pela string otherData da postagem; use uma dessas IDs de opção reais no pollvote. Os URLs de exemplo são valores fictícios e não ativos prontos para uso carregados.

### Tratar dados relacionados parciais e ausentes

1. Distingue uma chave de relação ausente, um vínculo nulo/vazio explícito, um identificador sem seu objeto completo e um objeto incluído disponível. Não invente atributos ausentes.
2. Se a ligação estiver presente, faça a correspondência por tipo e id; se nenhuma correspondência estiver disponível, mantenha a relação não resolvida em vez de reivindicar que o objeto vinculado não existe.
3. Inspect `meta.errors` quando retornado e lembre-se de que vínculos não resolvidos também podem ser omitidos. Uma resposta 200 não é prova de que cada expansão solicitada está completa.
4. Use o endpoint de detalhe autorizado correto para resolver dados necessários separadamente. Mantenha a mesma conta/região e não envie um token de transmissão para uma origem retornada não aprovada.
5. Administrador ou participante do painel: verifique o objeto e o público subjacente na interface para obter uma questão genuína de acesso/dados. A integração corrige um caminho inválido; um autor não pode substituir a visibilidade de mesmo nível ou o escopo de token.

<a id="social-profile"></a>

## APIs de perfil social

Leia estatísticas sociais e siga as pessoas. Uma ID de perfil social é igual à ID de usuário, mas um resultado de perfil social depende das estatísticas sociais estarem disponíveis.

<a id="endpoint-1"></a>

### Ponto de Extremidade 1

**GET /socialProfiles**

Leia perfis sociais ordenados por pontos sociais ou contagem de publicações, com uma janela de tempo pós-contagem opcional.

**Acesso e Taxa**

| Item | Requisito |
| --- | --- |
| Contexto do aluno | Disponível com `learner:read` |
| Contexto do administrador | Não disponível. As concessões OAuth do administrador não autorizam esta operação. |
| Taxa publicada | 15 solicitações por minuto |

**Antes de Telefonar**

Use um token de aluno para a conta desejada. Trate essa classificação como uma exibição de atividade social em toda a conta, não uma réplica do quadro de classificação no escopo da interface do usuário ou um diretório irrestrito.

**Parâmetros**

| Nome | Localização | Obrigatório | Tipo/padrão | Usar e ID de origem |
| --- | --- | --- | --- | --- |
| página[deslocamento] | Consulta | Não | Inteiro; padrão 0 | Número de registros a ignorar. Use um valor não negativo. |
| página[limite] | Consulta | Não | Inteiro; padrão 10 | Máximo normal 10, com ou sem inclusão. Use um tamanho de página positivo. |
| classificar | Consulta | Não | String; default -socialPoints | Valores permitidos: socialPoints, -socialPoints, postCount, -postCount. |
| filter.window | Consulta | Não | String; allTime padrão | Valores permitidos: allTime, 7, 14, 30. Aplica-se à contagem de postagens em janela, não aos socialPoints vitalícios. |

**Solicitação**

```http
GET https://learningmanager.adobe.com/primeapi/v2/socialProfiles?page[offset]=0&page[limit]=10&sort=-socialPoints&filter.window=7
```

**Corpo da Solicitação**

**Nenhum corpo.** Use os parâmetros de caminho e consulta mostrados.

**Resposta**

200 OK. Resposta abreviada; os atributos visíveis dependem do registro retornado.

```json
{
  "data": [
    {
      "id": "48213",
      "type": "socialProfile",
      "attributes": {
        "commentCount": 7,
        "followerCount": 3,
        "postCount": 9,
        "socialPoints": 120,
        "user": {
          "name": "Jordan Lee",
          "avatarUrl": "https://example.com/avatars/48213.png"
        },
        "windowedStats": {
          "postCount": 3
        }
      }
    }
  ]
}
```

**Paginação, Classificação e Inclusão**

| Recurso | Suporte |
| --- | --- |
| Paginação | Deslocamento; deslocamento padrão 0 e limite 10; máximo normal 10. |
| Classificação | Use os quatro valores de classificação permitidos. Um sinal de menos à esquerda seleciona a ordem decrescente correspondente. |
| Inclusão do aluno | Não publicado nem consumido. Os detalhes do usuário e windowedStats são atributos incorporados, não uma expansão de inclusão. |
| Inclusão do administrador | Não disponível; a operação não está disponível no contexto do administrador. |

**Erros e Próximas Etapas**

| HTTP | Título da Resposta | Condição / Detalhe | Solução de problemas |
| --- | --- | --- | --- |
| 401 | Acesso não autorizado | Verifique a autorização do aluno e o acesso permitido. | [Etapas ordenadas](#error-auth) |
| 400 | Limite de páginas excedido | O máximo normal de páginas é 10. | [Etapas ordenadas](#error-page) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos | Corrija valores de página negativos e valores de consulta inválidos. | [Etapas ordenadas](#error-format) |
| 400 | Tipo de campo incorreto | Use uma classificação e um valor filter.window compatíveis. | [Etapas ordenadas](#error-query-values) |
| 400 | Tipos de mídia não compatíveis | Corrigir Aceitação e, para gravações JSON, Tipo de Conteúdo. | [Etapas ordenadas](#error-media) |

**Confirmar o Resultado**

Leia `data[].id` e `data[].attributes`. O nome de usuário está em `attributes.user.name`. Leia `attributes.windowedStats.postCount` para a janela solicitada e `attributes.socialPoints` para os pontos sociais retornados.

**Observações de Uso**

- Não leia `attributes.user.id`: o objeto de usuário inserido omite sua ID. O perfil `data.id` é a ID do usuário.
- A janela muda as estatísticas pós-contagem, não o total de pontos sociais ao longo da vida. Iniciar uma nova sequência de páginas se a classificação ou a janela for alterada.

<a id="endpoint-2"></a>

### Ponto de Extremidade 2

**GET /socialProfiles/{id}**

Leia as estatísticas sociais e os detalhes de usuário incorporado de um usuário.

**Acesso e Taxa**

| Item | Requisito |
| --- | --- |
| Contexto do aluno | Disponível com `learner:read` |
| Contexto do administrador | Não disponível. As concessões OAuth do administrador não autorizam esta operação. |
| Taxa publicada | 15 solicitações por minuto |

**Antes de Telefonar**

Obtenha a ID de usuário de `GET /user`, `GET /users` ou da lista de perfis. Um registro de usuário de conta por si só não garante um registro de estatísticas sociais.

**Parâmetros**

| Nome | Localização | Obrigatório | Tipo/padrão | Usar e ID de origem |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | String | ID de usuário de `GET /user`, `GET /users` ou `GET /socialProfiles`. |

**Solicitação**

```http
GET https://learningmanager.adobe.com/primeapi/v2/socialProfiles/48213
```

**Corpo da Solicitação**

**Nenhum corpo.** Use os parâmetros de caminho e consulta mostrados.

**Resposta**

200 OK com um recurso socialProfile. Forma de sucesso abreviada:

```json
{
  "data": {
    "id": "48213",
    "type": "socialProfile",
    "attributes": {
      "commentCount": 7,
      "followerCount": 3,
      "postCount": 9,
      "socialPoints": 120,
      "user": {
        "name": "Jordan Lee",
        "avatarUrl": "https://example.com/avatars/48213.png"
      },
      "windowedStats": {
        "postCount": 9
      }
    }
  }
}
```

**Paginação, Classificação e Inclusão**

| Recurso | Suporte |
| --- | --- |
| Paginação | Não aplicável. |
| Classificação | Não aplicável. |
| Inclusão do aluno | Não publicado nem consumido. Os detalhes do usuário e windowedStats são atributos incorporados, não uma expansão de inclusão. |
| Inclusão do administrador | Não disponível; a operação não está disponível no contexto do administrador. |

**Erros e Próximas Etapas**

| HTTP | Título da Resposta | Condição / Detalhe | Solução de problemas |
| --- | --- | --- | --- |
| 401 | Acesso não autorizado | Verifique a autorização do aluno e o acesso permitido. | [Etapas ordenadas](#error-auth) |
| 400 | O objeto não existe | O resultado do perfil social solicitado está indisponível. | [Etapas ordenadas](#error-object) |
| 400 | Erro Genérico. Verifique sua entrada. | Corrija um ID de usuário numérico malformado. | [Etapas ordenadas](#error-format) |
| 400 | Tipos de mídia não compatíveis | Corrigir Aceitação e, para gravações JSON, Tipo de Conteúdo. | [Etapas ordenadas](#error-media) |

**Confirmar o Resultado**

Ler `data.id` como a ID de usuário. Ler estatísticas em `data.attributes` e detalhes do usuário em `data.attributes.user`. Nenhum vínculo `data.relationships.user` é necessário para ler o usuário inserido.

**Observações de Uso**

- Nenhum parâmetro filter.window é publicado aqui; use o ponto de extremidade da lista para uma janela de pós-contagem selecionada.
- Esta não é uma API para editar o nome, o email ou a biografia do usuário da conta.

<a id="endpoint-3"></a>

### Ponto de Extremidade 3

**GET /socialProfiles/{id}/following**

Liste as pessoas seguidas pelo aluno autenticado.

**Acesso e Taxa**

| Item | Requisito |
| --- | --- |
| Contexto do aluno | Disponível com `learner:read` |
| Contexto do administrador | Não disponível. As concessões OAuth do administrador não autorizam esta operação. |
| Taxa publicada | 15 solicitações por minuto |

**Antes de Telefonar**

Chame `GET /user` com o mesmo token de aluno e use seu `data.id` no caminho. Esta operação é somente automática.

**Parâmetros**

| Nome | Localização | Obrigatório | Tipo/padrão | Usar e ID de origem |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | String | ID de usuário atual necessária de `GET /user` com o mesmo token. |
| página[deslocamento] | Consulta | Não | Inteiro; padrão 0 | Número de registros a ignorar. Use um valor não negativo. |
| página[limite] | Consulta | Não | Inteiro; padrão 10 | Máximo normal 10, com ou sem inclusão. Use um tamanho de página positivo. |
| classificar | Consulta | Não | String; padrão dateCreated | Valores permitidos: dateCreated, -dateCreated. Ordena a data de criação do seguinte relacionamento. |

**Solicitação**

```http
GET https://learningmanager.adobe.com/primeapi/v2/socialProfiles/48213/followed?page[offset]=0&page[limit]=10&sort=dateCreated
```

**Corpo da Solicitação**

**Nenhum corpo.** Use os parâmetros de caminho e consulta mostrados.

**Resposta**

200 OK com uma lista socialProfile. Uma matriz de dados vazia pode significar que o aluno não segue pessoas correspondentes.

```json
{
  "data": [
    {
      "id": "48214",
      "type": "socialProfile",
      "attributes": {
        "commentCount": 7,
        "followerCount": 5,
        "postCount": 18,
        "socialPoints": 150,
        "user": {
          "name": "Casey Chen",
          "avatarUrl": "https://example.com/avatars/48214.png"
        },
        "windowedStats": {
          "postCount": 18
        }
      }
    }
  ]
}
```

**Paginação, Classificação e Inclusão**

| Recurso | Suporte |
| --- | --- |
| Paginação | Deslocamento; padrão 0/10; normal máximo 10. |
| Classificação | dateCreated ou -dateCreated; dateCreated padrão. |
| Inclusão do aluno | Não publicado nem consumido. Os detalhes do usuário e windowedStats são atributos incorporados, não uma expansão de inclusão. |
| Inclusão do administrador | Não disponível; a operação não está disponível no contexto do administrador. |

**Erros e Próximas Etapas**

| HTTP | Título da Resposta | Condição / Detalhe | Solução de problemas |
| --- | --- | --- | --- |
| 401 | Acesso não autorizado | Verifique a autorização do aluno e o acesso permitido. | [Etapas ordenadas](#error-auth) |
| 400 | Limite de páginas excedido | O máximo normal de páginas é 10. | [Etapas ordenadas](#error-page) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos | Corrija valores de página negativos e valores de consulta inválidos. | [Etapas ordenadas](#error-format) |
| 400 | Incompatibilidade de usuário | O usuário na variável de caminho não corresponde ao usuário atual | [Etapas ordenadas](#error-self) |
| 400 | Tipo de campo incorreto | Use um valor de classificação com suporte. | [Etapas ordenadas](#error-query-values) |
| 400 | Tipos de mídia não compatíveis | Corrigir Aceitação e, para gravações JSON, Tipo de Conteúdo. | [Etapas ordenadas](#error-media) |

**Confirmar o Resultado**

Cada `data[].id` é um usuário que o chamador segue. Use essa ID para seu perfil social ou para uma leitura de usuário autorizada separadamente.

**Observações de Uso**

- A descrição de referência da API pode indicar a direção oposta. Esse caminho retorna as pessoas que o chamador segue.
- Não substitua a ID de outra pessoa, mesmo quando essa pessoa estiver visível na interface do usuário.

<a id="endpoint-4"></a>

### Ponto de Extremidade 4

**GET /socialProfiles/{id}/seguidores**

Liste as pessoas que seguem o usuário identificado no caminho.

**Acesso e Taxa**

| Item | Requisito |
| --- | --- |
| Contexto do aluno | Disponível com `learner:read` |
| Contexto do administrador | Não disponível. As concessões OAuth do administrador não autorizam esta operação. |
| Taxa publicada | 15 solicitações por minuto |

**Antes de Telefonar**

Use a ID de usuário de destino retornada por `GET /users`, `GET /user` ou `GET /socialProfiles` na mesma conta.

**Parâmetros**

| Nome | Localização | Obrigatório | Tipo/padrão | Usar e ID de origem |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | String | ID de usuário de `GET /user`, `GET /users` ou `GET /socialProfiles`. |
| página[deslocamento] | Consulta | Não | Inteiro; padrão 0 | Número de registros a ignorar. Use um valor não negativo. |
| página[limite] | Consulta | Não | Inteiro; padrão 10 | Máximo normal 10, com ou sem inclusão. Use um tamanho de página positivo. |
| classificar | Consulta | Não | String; padrão dateCreated | Valores permitidos: dateCreated, -dateCreated. Ordena a data de criação do seguinte relacionamento. |

**Solicitação**

```http
GET https://learningmanager.adobe.com/primeapi/v2/socialProfiles/48214/followers?page[offset]=0&page[limit]=10&sort=dateCreated
```

**Corpo da Solicitação**

**Nenhum corpo.** Use os parâmetros de caminho e consulta mostrados.

**Resposta**

200 OK com uma lista socialProfile. Forma abreviada:

```json
{
  "data": [
    {
      "id": "48213",
      "type": "socialProfile",
      "attributes": {
        "commentCount": 7,
        "followerCount": 3,
        "postCount": 9,
        "socialPoints": 120,
        "user": {
          "name": "Jordan Lee",
          "avatarUrl": "https://example.com/avatars/48213.png"
        },
        "windowedStats": {
          "postCount": 3
        }
      }
    }
  ]
}
```

**Paginação, Classificação e Inclusão**

| Recurso | Suporte |
| --- | --- |
| Paginação | Deslocamento; padrão 0/10; normal máximo 10. |
| Classificação | dateCreated ou -dateCreated; dateCreated padrão. |
| Inclusão do aluno | Não publicado nem consumido. Os detalhes do usuário e windowedStats são atributos incorporados, não uma expansão de inclusão. |
| Inclusão do administrador | Não disponível; a operação não está disponível no contexto do administrador. |

**Erros e Próximas Etapas**

| HTTP | Título da Resposta | Condição / Detalhe | Solução de problemas |
| --- | --- | --- | --- |
| 401 | Acesso não autorizado | Verifique a autorização do aluno e o acesso permitido. | [Etapas ordenadas](#error-auth) |
| 400 | Limite de páginas excedido | O máximo normal de páginas é 10. | [Etapas ordenadas](#error-page) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos | Corrija valores de página negativos e valores de consulta inválidos. | [Etapas ordenadas](#error-format) |
| 400 | Tipo de campo incorreto | Use um valor de classificação com suporte. | [Etapas ordenadas](#error-query-values) |
| 400 | Erro Genérico. Verifique sua entrada. | Corrija um ID de usuário numérico malformado. | [Etapas ordenadas](#error-format) |
| 400 | Tipos de mídia não compatíveis | Corrigir Aceitação e, para gravações JSON, Tipo de Conteúdo. | [Etapas ordenadas](#error-media) |

**Confirmar o Resultado**

Cada `data[].id` identifica um seguidor do usuário do caminho. Uma lista vazia não estabelece que o usuário da conta não existe.

**Observações de Uso**

- A descrição de referência da API pode indicar a direção oposta. Esse caminho retorna os seguidores do destino, não a seguinte lista do destino.

<a id="endpoint-5"></a>

### Ponto de Extremidade 5

**POST /socialProfiles/{id}/seguidores**

Siga um usuário ativo na conta atual como aluno autenticado.

**Acesso e Taxa**

| Item | Requisito |
| --- | --- |
| Contexto do aluno | Disponível com `learner:write` |
| Contexto do administrador | Não disponível. As concessões OAuth do administrador não autorizam esta operação. |
| Taxa publicada | 15 solicitações por minuto |

**Antes de Telefonar**

Escolha um usuário de teste diferente. Obtenha a ID de destino de `GET /users` ou `GET /users/{id}` e verifique a conta pretendida e o usuário ativo. Uma GET de confirmação também requer `learner:read`.

**Parâmetros**

| Nome | Localização | Obrigatório | Tipo/padrão | Usar e ID de origem |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | String | ID de usuário de destino a seguir, de `GET /users` ou `GET /users/{id}`. |

**Solicitação**

```http
POST https://learningmanager.adobe.com/primeapi/v2/socialProfiles/48214/followers
```

**Corpo da Solicitação**

**Nenhum corpo.** Use os parâmetros de caminho e consulta mostrados.

**Resposta**

201 Criado sem corpo de resposta. Não espere um perfil retornado ou ID de registro de acompanhamento.

```http
HTTP/1.1 201 Created
```

**Paginação, Classificação e Inclusão**

| Recurso | Suporte |
| --- | --- |
| Paginação | Não aplicável. |
| Classificação | Não aplicável. |
| Inclusão do aluno | Não publicado nem consumido. Os detalhes do usuário e windowedStats são atributos incorporados, não uma expansão de inclusão. |
| Inclusão do administrador | Não disponível; a operação não está disponível no contexto do administrador. |

**Erros e Próximas Etapas**

| HTTP | Título da Resposta | Condição / Detalhe | Solução de problemas |
| --- | --- | --- | --- |
| 401 | Acesso não autorizado | Verifique a autorização do aluno e o acesso permitido. | [Etapas ordenadas](#error-auth) |
| 400 | O objeto não existe | O destino não é um usuário ativo disponível nesta conta. | [Etapas ordenadas](#error-object) |
| 400 | Erro Genérico. Verifique sua entrada. | Corrija uma ID de usuário de destino malformada. | [Etapas ordenadas](#error-format) |
| 400 | Tipos de mídia não compatíveis | Corrigir Aceitação e, para gravações JSON, Tipo de Conteúdo. | [Etapas ordenadas](#error-media) |

**Confirmar o Resultado**

Com `learner:read`, ligue para `GET /socialProfiles/48213/followed` usando o ID de chamada de `GET /user`. Localize o destino seguido por seu perfil `data.id`, seguindo as páginas de deslocamento conforme necessário.

**Observações de Uso**

- A resposta de sucesso é 201, não a declaração genérica 200 da referência da API.
- Não adicione um corpo de solicitação não documentado ou suponha que repetir um siga seja uma repetição idempotente. Leia a lista a seguir primeiro, após um resultado incerto.

<a id="endpoint-6"></a>

### Ponto de Extremidade 6

**DELETE /socialProfiles/{id}/seguidores**

Pare de seguir o usuário de destino como aluno autenticado.

**Acesso e Taxa**

| Item | Requisito |
| --- | --- |
| Contexto do aluno | Disponível com `learner:write` |
| Contexto do administrador | Não disponível. As concessões OAuth do administrador não autorizam esta operação. |
| Taxa publicada | 15 solicitações por minuto |

**Antes de Telefonar**

Use a ID do usuário de destino, não a ID do chamador ou uma ID de registro de acompanhamento construída. Leia a lista a seguir do chamador primeiro ao reconciliar uma solicitação anterior incerta.

**Parâmetros**

| Nome | Localização | Obrigatório | Tipo/padrão | Usar e ID de origem |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | String | ID de usuário de destino a deixar de seguir, de `GET /users` ou da lista `GET /socialProfiles/{id}/followed` do chamador. |

**Solicitação**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/socialProfiles/48214/followers
```

**Corpo da Solicitação**

**Nenhum corpo.** Use os parâmetros de caminho e consulta mostrados.

**Resposta**

204 Sem conteúdo. Não há corpo de resposta JSON.

```http
HTTP/1.1 204 No Content
```

**Paginação, Classificação e Inclusão**

| Recurso | Suporte |
| --- | --- |
| Paginação | Não aplicável. |
| Classificação | Não aplicável. |
| Inclusão do aluno | Não publicado nem consumido. Os detalhes do usuário e windowedStats são atributos incorporados, não uma expansão de inclusão. |
| Inclusão do administrador | Não disponível; a operação não está disponível no contexto do administrador. |

**Erros e Próximas Etapas**

| HTTP | Título da Resposta | Condição / Detalhe | Solução de problemas |
| --- | --- | --- | --- |
| 401 | Acesso não autorizado | Verifique a autorização do aluno e o acesso permitido. | [Etapas ordenadas](#error-auth) |
| 400 | O objeto não existe | O usuário de destino não está disponível na conta atual. | [Etapas ordenadas](#error-object) |
| 400 | Erro Genérico. Verifique sua entrada. | Corrija a ID do usuário de destino ou a solicitação malformada. | [Etapas ordenadas](#error-format) |
| 400 | Tipos de mídia não compatíveis | Corrigir Aceitação e, para gravações JSON, Tipo de Conteúdo. | [Etapas ordenadas](#error-media) |

**Confirmar o Resultado**

Com `learner:read`, chame o `GET /socialProfiles/{id}/followed` do chamador e verifique se o destino não está mais na sequência seguinte retornada.

**Observações de Uso**

- A resposta de sucesso é 204, não o 200 genérico mostrado na referência da API.
- Não use `DELETE /socialProfiles/{id}`; essa não é uma operação nesta família.

<a id="board"></a>

## APIs do painel

Descubra painéis e use detalhes de painel compatíveis, favoritos, associação de usuário, moderadores, exibições e pesquisa de usuário de painel. As listas de usuários e moderadores representam diferentes funções de associação, não uma lista completa de participantes.

<a id="endpoint-7"></a>

### Ponto de Extremidade 7

**GET**

Liste quadros visíveis no contexto atual da conta e do chamador, usando filtros e pedidos compatíveis.

**Acesso e Taxa**

| Item | Requisito |
| --- | --- |
| Contexto do aluno | Disponível com `learner:read` |
| Contexto do administrador | Não disponível. As concessões OAuth do administrador não autorizam esta operação. |
| Taxa publicada | 10 solicitações por minuto |

**Antes de Telefonar**

Use o contexto do aluno pretendido. Obtenha IDs de criador de `GET /user` ou `GET /users` e IDs de definição de habilidade de `GET /skills` antes de aplicar esses filtros.

**Parâmetros**

| Nome | Localização | Obrigatório | Tipo/padrão | Usar e ID de origem |
| --- | --- | --- | --- | --- |
| incluir | Consulta | Não | String | Caminhos relacionados, como createdBy e skills. |
| página[deslocamento] | Consulta | Não | Inteiro; padrão 0 | Número de registros a ignorar. Use um valor não negativo. |
| página[limite] | Consulta | Não | Inteiro; padrão 10 | Máximo normal 10, com ou sem inclusão. Use um tamanho de página positivo. |
| classificar | Consulta | Não | String; nome padrão | Permitido: nome, -name, dateCreated, dateUpdated, relevância, -relevância, -dateCreated, -dateUpdated, activityDate, -activityDate. |
| filter.boardType | Consulta | Não | String | Permitido: MyBoards, FavoriteBoards. Omitir para a lista normal de painéis visíveis. |
| ids | Consulta | Não | IDs separados por vírgula; máx. 10 | IDs de painel retornadas por `GET /boards`; restrições de conta e visibilidade ainda se aplicam. |
| filter.createdBy | Consulta | Não | String de ID de usuário | ID de Criador de `GET /user` ou `GET /users`. |
| filter.state | Consulta | Não | String | Permitido: ATIVO, EXCLUÍDO. Defina ATIVO deliberadamente para a exibição do quadro ativo. |
| filter.board.skills | Consulta | Não | IDs de habilidade separados por vírgula | IDs de definição de habilidade ativas de `GET /skills`. Valide-os antes de filtrar. |

**Solicitação**

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards?page[offset]=0&page[limit]=10&sort=name&filter.state=ACTIVE
```

**Corpo da Solicitação**

**Nenhum corpo.** Use os parâmetros de caminho e consulta mostrados.

**Resposta**

200 OK com uma lista de placas. Forma abreviada:

```json
{
  "data": [
    {
      "id": "72101",
      "type": "board",
      "attributes": {
        "name": "API Practice",
        "description": "Share practical API integration questions.",
        "richTextdescription": "Share practical API integration questions.",
        "visibility": "PUBLIC",
        "state": "ACTIVE",
        "postingAllowed": true,
        "isFavorite": false,
        "postCount": 4,
        "viewsCount": 12,
        "userCount": 3
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "skills": {
          "data": [
            {
              "id": "5107",
              "type": "skill"
            }
          ]
        }
      }
    }
  ]
}
```

**Paginação, Classificação e Inclusão**

| Recurso | Suporte |
| --- | --- |
| Paginação | Deslocamento; padrão 0/10; cap normal 10. Os lotes de IDs publicados contêm no máximo 10 IDs e podem ignorar a paginação comum. |
| Classificação | Usar os valores de classificação listados; nome padrão. Selecione activityDate ou activityDate para a ordenação de atividades. |
| Inclusão do aluno | Publicado. Comece com createdBy ou skills; combine caminhos irmãos nessas leituras e estenda skills.levels onde os níveis de habilidade relacionados são retornados. |
| Inclusão do administrador | Não disponível; a operação não está disponível no contexto do administrador. |

**Erros e Próximas Etapas**

| HTTP | Título da Resposta | Condição / Detalhe | Solução de problemas |
| --- | --- | --- | --- |
| 401 | Acesso não autorizado | Verifique a autorização do aluno e o acesso permitido. | [Etapas ordenadas](#error-auth) |
| 400 | Limite de páginas excedido | O máximo normal de páginas é 10. | [Etapas ordenadas](#error-page) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos | Corrija valores de página negativos e valores de consulta inválidos. | [Etapas ordenadas](#error-format) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos | Mais de 10 entradas de consulta de ids. | [Etapas ordenadas](#error-ids) |
| 400 | Tipo de campo incorreto | Filtro ou valor de classificação sem suporte. | [Etapas ordenadas](#error-query-values) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos | Caminho de inclusão inválido. | [Etapas ordenadas](#error-include) |
| 400 | Tipos de mídia não compatíveis | Corrigir Aceitação e, para gravações JSON, Tipo de Conteúdo. | [Etapas ordenadas](#error-media) |

**Confirmar o Resultado**

Leia `data[].id` para as operações subsequentes do painel. Verifique a visibilidade, o estado, o postingAllowed e os relacionamentos retornados antes de apresentar ações.

**Observações de Uso**

- Meus painéis abrange os painéis criados ou dos quais o aluno participou e a associação privada relevante; FavoriteBoards é a exibição de atalho/favorita. A exportação de conta não é irrestrita.
- MyBoards e FavoriteBoards selecionam painéis ativos. A combinação de qualquer categoria com filter.state=DELETED produz um resultado vazio.
- Se todas as IDs de filtro de habilidades da placa não existirem, o filtro pode se tornar ineficaz e retornar placas não filtradas. Verifique as IDs de habilidade antes de usar isso como um filtro de público ou conteúdo.

<a id="endpoint-8"></a>

### Ponto de Extremidade 8

**GET/{id}**

Leia o painel selecionado e seu criador relacionado e o vínculo de habilidades.

**Acesso e Taxa**

| Item | Requisito |
| --- | --- |
| Contexto do aluno | Disponível com `learner:read` |
| Contexto do administrador | Não disponível. As concessões OAuth do administrador não autorizam esta operação. |
| Taxa publicada | 15 solicitações por minuto |

**Antes de Telefonar**

Use uma ID do painel devolvido, não uma ID de publicação ou uma ID de atalho favorito. Use o contexto do aluno para exibir este painel.

**Parâmetros**

| Nome | Localização | Obrigatório | Tipo/padrão | Usar e ID de origem |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | String | ID do painel de `GET /boards` ou uma resposta de criação de painel de `data.id`. |
| incluir | Consulta | Não | String | Comece com createdBy ou skills e use uma relação aninhada com suporte. |

**Solicitação**

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72101
```

**Corpo da Solicitação**

**Nenhum corpo.** Use os parâmetros de caminho e consulta mostrados.

**Resposta**

200 OK com um recurso de placa. Forma abreviada:

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice",
      "description": "Share practical API integration questions.",
      "richTextdescription": "Share practical API integration questions.",
      "visibility": "PUBLIC",
      "state": "ACTIVE",
      "postingAllowed": true,
      "isFavorite": false,
      "postCount": 4,
      "viewsCount": 12,
      "userCount": 3
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          }
        ]
      }
    }
  }
}
```

**Paginação, Classificação e Inclusão**

| Recurso | Suporte |
| --- | --- |
| Paginação | Não aplicável. |
| Classificação | Não aplicável. |
| Inclusão do aluno | Publicado. Comece com createdBy ou skills; combine caminhos irmãos nessas leituras e estenda skills.levels onde os níveis de habilidade relacionados são retornados. |
| Inclusão do administrador | Não disponível; a operação não está disponível no contexto do administrador. |

**Erros e Próximas Etapas**

| HTTP | Título da Resposta | Condição / Detalhe | Solução de problemas |
| --- | --- | --- | --- |
| 401 | Acesso não autorizado | Verifique a autorização do aluno e o acesso permitido. | [Etapas ordenadas](#error-auth) |
| 401 | Acesso não autorizado | O painel não está disponível para este chamador ou a pesquisa do painel visível não tem correspondência. | [Etapas ordenadas](#error-board-missing) |
| 400 | O objeto não existe | Não foi possível retornar um resultado do painel solicitado ou um objeto relacionado. | [Etapas ordenadas](#error-object) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos | Caminho de inclusão inválido. | [Etapas ordenadas](#error-include) |
| 400 | Tipos de mídia não compatíveis | Corrigir Aceitação e, para gravações JSON, Tipo de Conteúdo. | [Etapas ordenadas](#error-media) |

**Confirmar o Resultado**

Leia `data.id` como a ID do painel. Use `relationships.createdBy.data` para vinculação de criador e `relationships.skills.data[]` para vinculação de definição de habilidade. Objetos relacionados completos, quando solicitados e disponíveis, estão incluídos no.

**Observações de Uso**

- Não trate postingAllowed como uma concessão OAuth ou como uma permissão para editar o conteúdo de outra pessoa.
- O acesso ao quadro privado não é criado ao favoritar o quadro.

<a id="endpoint-9"></a>

### Ponto de Extremidade 9

**POST /placas**

Crie um painel com um nome, visibilidade do público e associação de habilidades.

**Acesso e Taxa**

| Item | Requisito |
| --- | --- |
| Contexto do aluno | Disponível com `learner:read`, `learner:write` |
| Contexto do administrador | Não disponível. As concessões OAuth do administrador não autorizam esta operação. |
| Taxa publicada | 15 solicitações por minuto |

**Antes de Telefonar**

Administrador: ative o Aprendizado social, confirme a permissão de criação de painel para o chamador e confirme as habilidades ativas. Desenvolvedor: substitua a ID de habilidade 5107 por uma ID de definição de habilidade numérica ativa de `GET /skills`. Use uma conta de teste e não forneça uma ID de criação.

**Parâmetros**

| Nome | Localização | Obrigatório | Tipo/padrão | Usar e ID de origem |
| --- | --- | --- | --- | --- |
| body | Corpo | Sim | Objeto de dados JSON | type=board; nome necessário, visibilidade e vínculo de habilidades não vazio. |

**Solicitação**

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards
```

**Corpo da Solicitação**

Substitua os valores de exemplo pelos valores de test-account. Cole este JSON como o corpo de solicitação separado:

```json
{
  "data": {
    "type": "board",
    "attributes": {
      "name": "API Practice",
      "description": "Share practical API integration questions.",
      "visibility": "PUBLIC",
      "state": "ACTIVE"
    },
    "relationships": {
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          }
        ]
      }
    }
  }
}
```

| Campo Corpo | Requisito |
| --- | --- |
| `data.type` | placa. |
| `data.id` | Omitir na criação. |
| `data.attributes.name` | Obrigatório; não vazio após a aparagem. |
| `data.attributes.visibility` | Obrigatório: PÚBLICO, PRIVADO ou RESTRITO. |
| `data.relationships.skills.data[]` | Ligação de habilidade não vazia necessária; IDs de `GET /skills`, com type=skill. |
| `data.attributes.description` / richTextdescription | Descrição opcional. A richTextdescription não vazia tem precedência; preserve o d minúsculo em seu nome publicado. |
| `data.attributes.state` | O exemplo envia ATIVO deliberadamente. Não envie EXCLUÍDO ou RETIRADO. |
| campos createdBy / owner | O chamador é usado para criação. Não use esses campos para criar um painel como outro usuário. |

**Resposta**

200 OK com a placa criada. Forma de sucesso abreviada:

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice",
      "description": "Share practical API integration questions.",
      "richTextdescription": "Share practical API integration questions.",
      "visibility": "PUBLIC",
      "state": "ACTIVE",
      "postingAllowed": true,
      "isFavorite": false,
      "postCount": 4,
      "viewsCount": 12,
      "userCount": 3
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          }
        ]
      }
    }
  }
}
```

**Paginação, Classificação e Inclusão**

| Recurso | Suporte |
| --- | --- |
| Paginação | Não aplicável. |
| Classificação | Não aplicável. |
| Inclusão do aluno | Não publicado ou consumido para esta operação. |
| Inclusão do administrador | Não disponível; a operação não está disponível no contexto do administrador. |

**Erros e Próximas Etapas**

| HTTP | Título da Resposta | Condição / Detalhe | Solução de problemas |
| --- | --- | --- | --- |
| 401 | Acesso não autorizado | Verifique a autorização do aluno e o acesso permitido. | [Etapas ordenadas](#error-auth) |
| 400 | Campo ausente / Valor de campo incorreto / Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos | Corrija o nome, a visibilidade, a ID do corpo e os campos digitados. | [Etapas ordenadas](#error-board-body) |
| 400 | Tipo de campo incorreto | Use os tipos de campo publicados e os tipos de relacionamento. | [Etapas ordenadas](#error-body) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos / O objeto não existe | ID de criação ou IDs de habilidade ausentes, malformadas ou indisponíveis. | [Etapas ordenadas](#error-board-create) |
| 400 | Tipos de mídia não compatíveis | Corrigir Aceitação e, para gravações JSON, Tipo de Conteúdo. | [Etapas ordenadas](#error-media) |
| 400 | Formato inválido fornecido para atributos/corpo. Verifique a carga de entrada | JSON malformado ou corpo de solicitação ilegível. | [Etapas ordenadas](#error-json-format) |

**Confirmar o Resultado**

Leitura retornou `data.id`, depois `GET /boards/{id}`. Verifique nome, visibilidade, estado e `relationships.skills`. Se o POST falhou ou atingiu o tempo limite, verifique os quadros criados recentemente pelo chamador antes de tentar novamente.

**Observações de Uso**

- O nome, a visibilidade e uma associação de habilidade válida são necessários; o texto somente nome da referência está incompleto.
- Uma solicitação com falha pode sair de um painel sem a associação de habilidades desejada. Verifique os resultados existentes e use uma PATCH permitida onde for apropriado em vez de POST de repetição cega.
- Não use IDs de exemplo compostos de nível de habilidade neste vínculo de definição de habilidade.

<a id="endpoint-10"></a>

### Ponto de Extremidade 10

**PATCH /boards/{id}**

Atualize os detalhes compatíveis e, quando fornecido, substitua a lista de associações de habilidades da placa.

**Acesso e Taxa**

| Item | Requisito |
| --- | --- |
| Contexto do aluno | Disponível com `learner:read`, `learner:write` |
| Contexto do administrador | Não disponível. As concessões OAuth do administrador não autorizam esta operação. |
| Taxa publicada | 15 solicitações por minuto |

**Antes de Telefonar**

Leia a placa atual primeiro. Use seu `data.id` no caminho e no corpo; mantenha um nome não vazio e a visibilidade pretendida. Recuperar cada ID de habilidade de substituição de `GET /skills`.

**Parâmetros**

| Nome | Localização | Obrigatório | Tipo/padrão | Usar e ID de origem |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | String | ID do painel de `GET /boards` ou uma resposta de criação de painel de `data.id`. |
| body | Corpo | Sim | Objeto de dados JSON | type=board; correspondente a `data.id`; o nome e a visibilidade são necessários para este PATCH. |

**Solicitação**

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/boards/72101
```

**Corpo da Solicitação**

Substitua os valores de exemplo pelos valores de test-account. Cole este JSON como o corpo de solicitação separado:

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice Updated",
      "visibility": "PUBLIC",
      "description": "Discuss API integration examples and questions."
    },
    "relationships": {
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          },
          {
            "id": "5108",
            "type": "skill"
          }
        ]
      }
    }
  }
}
```

| Campo Corpo | Requisito |
| --- | --- |
| `data.id` | Obrigatório e deve ser igual à ID da placa no caminho. |
| `data.type` | placa. |
| `data.attributes.name` | É necessário um nome não vazio; esta PATCH não é uma edição sem nome. |
| `data.attributes.visibility` | PÚBLICO, PRIVADO ou RESTRITO obrigatório. |
| `data.relationships.skills.data[]` | Lista de substituição opcional não vazia de IDs de definição de habilidade válidas. Omitir o relacionamento para deixar as associações de habilidades inalteradas. |
| description / richTextdescription | Opcional; richTextdescription não vazio tem precedência. |
| estado | Não grave DELETED ou RETIRED. Use DELETE para exclusão. |

**Resposta**

200 OK com a placa resultante. Forma abreviada:

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice Updated",
      "description": "Discuss API integration examples and questions.",
      "richTextdescription": "Discuss API integration examples and questions.",
      "visibility": "PUBLIC",
      "state": "ACTIVE",
      "postingAllowed": true,
      "isFavorite": false,
      "postCount": 4,
      "viewsCount": 12,
      "userCount": 3
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          },
          {
            "id": "5108",
            "type": "skill"
          }
        ]
      }
    }
  }
}
```

**Paginação, Classificação e Inclusão**

| Recurso | Suporte |
| --- | --- |
| Paginação | Não aplicável. |
| Classificação | Não aplicável. |
| Inclusão do aluno | Não publicado ou consumido para esta operação. |
| Inclusão do administrador | Não disponível; a operação não está disponível no contexto do administrador. |

**Erros e Próximas Etapas**

| HTTP | Título da Resposta | Condição / Detalhe | Solução de problemas |
| --- | --- | --- | --- |
| 401 | Acesso não autorizado | Verifique a autorização do aluno e o acesso permitido. | [Etapas ordenadas](#error-auth) |
| 400 | Campo ausente / Valor de campo incorreto / Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos | Corrija o nome, a visibilidade, a ID do corpo e os campos digitados. | [Etapas ordenadas](#error-board-body) |
| 400 | Tipo de campo incorreto | Use os tipos de campo publicados e os tipos de relacionamento. | [Etapas ordenadas](#error-body) |
| 400 | O objeto não existe | Uma ID de habilidade numérica está ausente, inativa ou indisponível. | [Etapas ordenadas](#error-object) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos | O painel não é um painel ativo para esta edição. | [Etapas ordenadas](#error-board-missing) |
| 400 | Tipos de mídia não compatíveis | Corrigir Aceitação e, para gravações JSON, Tipo de Conteúdo. | [Etapas ordenadas](#error-media) |
| 400 | Formato inválido fornecido para atributos/corpo. Verifique a carga de entrada | JSON malformado ou corpo de solicitação ilegível. | [Etapas ordenadas](#error-json-format) |

**Confirmar o Resultado**

`GET /boards/72101` e compare os atributos pretendidos e o vínculo de habilidades por tipo e id. Leia cada alteração solicitada novamente; uma resposta 200 sozinha não é prova de que todos os campos fornecidos foram alterados.

**Observações de Uso**

- Fornecer vinculação de habilidade válida substitui o conjunto de associações em vez de simplesmente anexar uma habilidade. Uma matriz de dados de habilidades vazia é rejeitada; a omissão preserva o conjunto atual.
- As IDs de habilidade não numéricas podem ignorar as atualizações de associação silenciosamente. Validar todas as IDs de habilidade e verificar as associações retornadas.
- Contadores legíveis, datas, isFavorite e postingAllowed não são edições por meio desse PATCH.

<a id="endpoint-11"></a>

### Ponto de Extremidade 11

**DELETE /boards/{id}**

Exclua o painel selecionado por meio da operação de exclusão suportada.

**Acesso e Taxa**

| Item | Requisito |
| --- | --- |
| Contexto do aluno | Disponível com `learner:write` |
| Contexto do administrador | Não disponível. As concessões OAuth do administrador não autorizam esta operação. |
| Taxa publicada | 15 solicitações por minuto |

**Antes de Telefonar**

Leia e confirme a placa-alvo e a ação destrutiva pretendida em uma conta de teste. Mantenha a ID e o nome da placa devolvida antes da exclusão.

**Parâmetros**

| Nome | Localização | Obrigatório | Tipo/padrão | Usar e ID de origem |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | String | ID do painel de `GET /boards` ou uma resposta de criação de painel de `data.id`. |

**Solicitação**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/boards/72101
```

**Corpo da Solicitação**

**Nenhum corpo.** Use os parâmetros de caminho e consulta mostrados.

**Resposta**

204 Sem conteúdo, sem corpo JSON de placa.

```http
HTTP/1.1 204 No Content
```

**Paginação, Classificação e Inclusão**

| Recurso | Suporte |
| --- | --- |
| Paginação | Não aplicável. |
| Classificação | Não aplicável. |
| Inclusão do aluno | Não publicado ou consumido para esta operação. |
| Inclusão do administrador | Não disponível; a operação não está disponível no contexto do administrador. |

**Erros e Próximas Etapas**

| HTTP | Título da Resposta | Condição / Detalhe | Solução de problemas |
| --- | --- | --- | --- |
| 401 | Acesso não autorizado | Verifique a autorização do aluno e o acesso permitido. | [Etapas ordenadas](#error-auth) |
| 400 | O objeto não existe | A ID da placa não está presente na conta atual. | [Etapas ordenadas](#error-object) |
| 400 | Falha na exclusão. Verificar entradas. | Painel não encontrado: `<boardId>`, incluindo um painel já excluído. | [Etapas ordenadas](#error-delete) |
| 400 | Tipos de mídia não compatíveis | Corrigir Aceitação e, para gravações JSON, Tipo de Conteúdo. | [Etapas ordenadas](#error-media) |

**Confirmar o Resultado**

Use um detalhe da placa autorizado separadamente ou uma lista de placas lida para reconciliar seu estado. Se um painel excluído for retornado para onde for visível, inspecione `attributes.state`. Não use um 400 ou 401 não relacionado como prova de exclusão bem-sucedida.

**Observações de Uso**

- Não espere o modelo de resposta da placa mostrado na resposta 200 genérica da referência de API.
- Remover um favorito é uma ação diferente e não exclui um painel.

<a id="endpoint-12"></a>

### Ponto de Extremidade 12

**POST /boards/{id}/favorite**

Adicionar o painel selecionado aos atalhos favoritos do chamador.

**Acesso e Taxa**

| Item | Requisito |
| --- | --- |
| Contexto do aluno | Disponível com `learner:write` |
| Contexto do administrador | Não disponível. As concessões OAuth do administrador não autorizam esta operação. |
| Taxa publicada | 15 solicitações por minuto |

**Antes de Telefonar**

Obtenha uma ID de painel ativa de `GET /boards` e use-a no caminho. Uma GET de confirmação precisa de `learner:read`.

**Parâmetros**

| Nome | Localização | Obrigatório | Tipo/padrão | Usar e ID de origem |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | String | ID do painel de `GET /boards` ou uma resposta de criação de painel de `data.id`. |

**Solicitação**

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards/72101/favorite
```

**Corpo da Solicitação**

**Nenhum corpo.** Use os parâmetros de caminho e consulta mostrados.

**Resposta**

201 Criado sem corpo de resposta.

```http
HTTP/1.1 201 Created
```

**Paginação, Classificação e Inclusão**

| Recurso | Suporte |
| --- | --- |
| Paginação | Não aplicável. |
| Classificação | Não aplicável. |
| Inclusão do aluno | Não publicado ou consumido para esta operação. |
| Inclusão do administrador | Não disponível; a operação não está disponível no contexto do administrador. |

**Erros e Próximas Etapas**

| HTTP | Título da Resposta | Condição / Detalhe | Solução de problemas |
| --- | --- | --- | --- |
| 401 | Acesso não autorizado | Verifique a autorização do aluno e o acesso permitido. | [Etapas ordenadas](#error-auth) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos | O painel não foi encontrado:`<boardId>`; escolha um painel ativo. | [Etapas ordenadas](#error-board-missing) |
| 400 | Tipos de mídia não compatíveis | Corrigir Aceitação e, para gravações JSON, Tipo de Conteúdo. | [Etapas ordenadas](#error-media) |

**Confirmar o Resultado**

Leia `GET /boards?filter.boardType=FavoriteBoards` ou `GET /boards/{id}` com `learner:read` e verifique a exibição favorita ou `attributes.isFavorite`.

**Observações de Uso**

- Isso cria um favorito/atalho, não um acesso ao quadro privado ou um corpo de pós-assinatura.
- Nenhuma ID de atalho é retornada por essa ação e nenhuma é necessária para o caminho de remoção.

<a id="endpoint-13"></a>

### Ponto de Extremidade 13

**DELETE /boards/{id}/favorite**

Remover o painel selecionado dos atalhos favoritos do chamador.

**Acesso e Taxa**

| Item | Requisito |
| --- | --- |
| Contexto do aluno | Disponível com `learner:write` |
| Contexto do administrador | Não disponível. As concessões OAuth do administrador não autorizam esta operação. |
| Taxa publicada | 15 solicitações por minuto |

**Antes de Telefonar**

Use a ID de PLACA retornada por `GET /boards` ou sua exibição FavoriteBoards. Não construa nem passe uma ID de atalho.

**Parâmetros**

| Nome | Localização | Obrigatório | Tipo/padrão | Usar e ID de origem |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | String | ID do painel de `GET /boards` ou `GET /boards?filter.boardType=FavoriteBoards`; não é uma ID de atalho. |

**Solicitação**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/boards/72101/favorite
```

**Corpo da Solicitação**

**Nenhum corpo.** Use os parâmetros de caminho e consulta mostrados.

**Resposta**

201 Criado sem corpo de resposta. Esta operação realmente usa 201 para remoção bem-sucedida.

```http
HTTP/1.1 201 Created
```

**Paginação, Classificação e Inclusão**

| Recurso | Suporte |
| --- | --- |
| Paginação | Não aplicável. |
| Classificação | Não aplicável. |
| Inclusão do aluno | Não publicado ou consumido para esta operação. |
| Inclusão do administrador | Não disponível; a operação não está disponível no contexto do administrador. |

**Erros e Próximas Etapas**

| HTTP | Título da Resposta | Condição / Detalhe | Solução de problemas |
| --- | --- | --- | --- |
| 401 | Acesso não autorizado | Verifique a autorização do aluno e o acesso permitido. | [Etapas ordenadas](#error-auth) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos | O painel não foi encontrado:`<boardId>`; a ação verifica um painel ativo. | [Etapas ordenadas](#error-board-missing) |
| 400 | Tipos de mídia não compatíveis | Corrigir Aceitação e, para gravações JSON, Tipo de Conteúdo. | [Etapas ordenadas](#error-media) |

**Confirmar o Resultado**

Leia a exibição FavoriteBoards ou os detalhes do painel com `learner:read` e verifique o estado favorito resultante.

**Observações de Uso**

- A descrição do parâmetro na referência da API menciona uma ID de atalho; esse caminho consome a ID do painel.
- Não normalize este sucesso para 204 ou espere um recurso retornado.

<a id="endpoint-14"></a>

### Ponto de Extremidade 14

**GET/{id}/moderadores**

Lista os usuários registrados como moderadores para o painel selecionado.

**Acesso e Taxa**

| Item | Requisito |
| --- | --- |
| Contexto do aluno | Disponível com `learner:read` |
| Contexto do administrador | Não disponível. As concessões OAuth do administrador não autorizam esta operação. |
| Taxa publicada | 15 solicitações por minuto |

**Antes de Telefonar**

Use uma ID de painel de `GET /boards`. Verifique o painel separadamente quando um resultado de moderador vazio precisar de interpretação.

**Parâmetros**

| Nome | Localização | Obrigatório | Tipo/padrão | Usar e ID de origem |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | String | ID do painel de `GET /boards` ou uma resposta de criação de painel de `data.id`. |
| incluir | Consulta | Não | String | Relações de usuário, como gerente permitido ou de conta. |
| página[deslocamento] | Consulta | Não | Inteiro; padrão 0 | Número de registros a ignorar. Use um valor não negativo. |
| página[limite] | Consulta | Não | Inteiro; padrão 10 | Máximo normal 10, com ou sem inclusão. Use um tamanho de página positivo. |

**Solicitação**

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72101/moderators?page[offset]=0&page[limit]=10
```

**Corpo da Solicitação**

**Nenhum corpo.** Use os parâmetros de caminho e consulta mostrados.

**Resposta**

200 OK com uma lista de usuários, não recursos de placa. Forma abreviada:

```json
{
  "data": [
    {
      "id": "48215",
      "type": "user",
      "attributes": {
        "name": "Morgan Rivera",
        "avatarUrl": "https://example.com/avatars/48215.png"
      }
    }
  ]
}
```

**Paginação, Classificação e Inclusão**

| Recurso | Suporte |
| --- | --- |
| Paginação | Deslocamento; padrão 0/10; cap normal 10. |
| Classificação | Não aplicável. |
| Inclusão do aluno | Publicado nesta leitura de lista de usuários. Use a conta ou o gerente e os relacionamentos de usuário aninhados permitidos. Isso não é include=board. |
| Inclusão do administrador | Não disponível; a operação não está disponível no contexto do administrador. |

**Erros e Próximas Etapas**

| HTTP | Título da Resposta | Condição / Detalhe | Solução de problemas |
| --- | --- | --- | --- |
| 401 | Acesso não autorizado | Verifique a autorização do aluno e o acesso permitido. | [Etapas ordenadas](#error-auth) |
| 400 | Limite de páginas excedido | O máximo normal de páginas é 10. | [Etapas ordenadas](#error-page) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos | Corrija valores de página negativos e valores de consulta inválidos. | [Etapas ordenadas](#error-format) |
| 400 | Tipos de mídia não compatíveis | Corrigir Aceitação e, para gravações JSON, Tipo de Conteúdo. | [Etapas ordenadas](#error-media) |

**Confirmar o Resultado**

Leia cada usuário `data.id`. Essa lista é a lista de moderadores; use a lista de usuários separada para a associação de USUÁRIO e o vínculo createdBy para o criador.

**Observações de Uso**

- Uma lista vazia de 200 pode ocorrer para uma ID de painel sem linhas correspondentes, incluindo um painel inexistente. Isso não valida a existência da placa.
- Nenhum parâmetro de classificação foi publicado nesta operação de lista.
- Um valor `include` inválido não retorna um erro nesta operação. A chamada retorna 200 com uma matriz `data` vazia, a mesma resposta de uma lista sem usuários correspondentes. Se uma solicitação que usa `include` retornar uma lista vazia, repita-a sem `include` antes de concluir que a lista está vazia.

<a id="endpoint-15"></a>

### Ponto de Extremidade 15

**POST /boards/{id}/moderadores**

Envie identificadores de usuário individuais para uma adição de moderador ao painel selecionado.

**Acesso e Taxa**

| Item | Requisito |
| --- | --- |
| Contexto do aluno | Disponível com `learner:write` |
| Contexto do administrador | Não disponível. As concessões OAuth do administrador não autorizam esta operação. |
| Taxa publicada | 15 solicitações por minuto |

**Antes de Telefonar**

Usar um painel que o chamador tenha permissão para gerenciar. Obtenha a ID de painel de `GET /boards` e as IDs de moderador propostas de `GET /users`. Confirme as pessoas e o painel pretendidos no Aprendizado social antes de uma gravação de conta de teste.

**Parâmetros**

| Nome | Localização | Obrigatório | Tipo/padrão | Usar e ID de origem |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | String | ID do painel de `GET /boards` ou uma resposta de criação de painel de `data.id`. |
| body | Corpo | Sim | Matriz de dados JSON | Cada identificador usa type=user e um ID de usuário de string. |

**Solicitação**

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards/72101/moderators
```

**Corpo da Solicitação**

Substitua os valores de exemplo pelos valores de test-account. Cole este JSON como o corpo de solicitação separado:

```json
{
  "data": [
    {
      "type": "user",
      "id": "48215"
    }
  ]
}
```

| Campo Corpo | Requisito |
| --- | --- |
| dados | Matriz de identificadores de usuário individuais, não um objeto de placa. |
| `data[].type` | usuário. |
| `data[].id` | ID de usuário da cadeia de caracteres necessária de `GET /users` ou `GET /users/{id}`. |

**Resposta**

204 Sem conteúdo sem corpo de resposta.

```http
HTTP/1.1 204 No Content
```

**Paginação, Classificação e Inclusão**

| Recurso | Suporte |
| --- | --- |
| Paginação | Não aplicável. |
| Classificação | Não aplicável. |
| Inclusão do aluno | Não publicado ou consumido para esta operação. |
| Inclusão do administrador | Não disponível; a operação não está disponível no contexto do administrador. |

**Erros e Próximas Etapas**

| HTTP | Título da Resposta | Condição / Detalhe | Solução de problemas |
| --- | --- | --- | --- |
| 401 | Acesso não autorizado | Verifique a autorização do aluno e o acesso permitido. | [Etapas ordenadas](#error-auth) |
| 400 | Objeto de dados ausente / Tipo de campo incorreto / Tipo ou ID ausente. Verifique sua entrada. | Corpo incorreto da matriz de identificadores. | [Etapas ordenadas](#error-members) |
| 400 | Tipos de mídia não compatíveis | Corrigir Aceitação e, para gravações JSON, Tipo de Conteúdo. | [Etapas ordenadas](#error-media) |
| 400 | Formato inválido fornecido para atributos/corpo. Verifique a carga de entrada | JSON malformado ou corpo de solicitação ilegível. | [Etapas ordenadas](#error-json-format) |

**Confirmar o Resultado**

Com `learner:read`, `GET /boards/72101/moderators` e localize as IDs de usuário enviadas na lista de moderadores, seguindo as páginas de deslocamento conforme necessário.

**Observações de Uso**

- A referência de API exibe um esquema de corpo em forma de placa e uma resposta 200 genérica; essa operação usa uma matriz user-identificador e retorna 204.
- Uma matriz de dados vazia é um no-op e não prova que a placa foi validada. Use a lista de moderadores real para confirmação.

<a id="endpoint-16"></a>

### Ponto de Extremidade 16

**GET/{id}/usuários**

Liste os usuários registrados na função de associação de USUÁRIO do painel.

**Acesso e Taxa**

| Item | Requisito |
| --- | --- |
| Contexto do aluno | Disponível com `learner:read` |
| Contexto do administrador | Não disponível. As concessões OAuth do administrador não autorizam esta operação. |
| Taxa publicada | 15 solicitações por minuto |

**Antes de Telefonar**

Usar a ID do painel de `GET /boards`. Para um fluxo de trabalho de quadro privado, leia e confirme o quadro pretendido separadamente.

**Parâmetros**

| Nome | Localização | Obrigatório | Tipo/padrão | Usar e ID de origem |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | String | ID do painel de `GET /boards` ou uma resposta de criação de painel de `data.id`. |
| incluir | Consulta | Não | String | Relações de usuário, como gerente permitido ou de conta. |
| página[deslocamento] | Consulta | Não | Inteiro; padrão 0 | Número de registros a ignorar. Use um valor não negativo. |
| página[limite] | Consulta | Não | Inteiro; padrão 10 | Máximo normal 10, com ou sem inclusão. Use um tamanho de página positivo. |

**Solicitação**

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72102/users?page[offset]=0&page[limit]=10
```

**Corpo da Solicitação**

**Nenhum corpo.** Use os parâmetros de caminho e consulta mostrados.

**Resposta**

200 OK com uma lista de usuários. Forma abreviada:

```json
{
  "data": [
    {
      "id": "48214",
      "type": "user",
      "attributes": {
        "name": "Casey Chen",
        "avatarUrl": "https://example.com/avatars/48214.png"
      }
    }
  ]
}
```

**Paginação, Classificação e Inclusão**

| Recurso | Suporte |
| --- | --- |
| Paginação | Deslocamento; padrão 0/10; cap normal 10. |
| Classificação | Não aplicável. |
| Inclusão do aluno | Publicado nesta leitura de lista de usuários. Use a conta ou o gerente e os relacionamentos de usuário aninhados permitidos. Isso não é include=board. |
| Inclusão do administrador | Não disponível; a operação não está disponível no contexto do administrador. |

**Erros e Próximas Etapas**

| HTTP | Título da Resposta | Condição / Detalhe | Solução de problemas |
| --- | --- | --- | --- |
| 401 | Acesso não autorizado | Verifique a autorização do aluno e o acesso permitido. | [Etapas ordenadas](#error-auth) |
| 400 | Limite de páginas excedido | O máximo normal de páginas é 10. | [Etapas ordenadas](#error-page) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos | Corrija valores de página negativos e valores de consulta inválidos. | [Etapas ordenadas](#error-format) |
| 400 | Tipos de mídia não compatíveis | Corrigir Aceitação e, para gravações JSON, Tipo de Conteúdo. | [Etapas ordenadas](#error-media) |

**Confirmar o Resultado**

Ler `data[].id` como IDs de usuário. Marque `GET /boards/{id}/moderators` separadamente ao confirmar alguém que talvez já seja um moderador. As duas listas não são listas de participantes intercambiáveis. A ausência apenas na lista de USUÁRIOS não estabelece que a pessoa não tem uma função no conselho. Use as páginas relevantes de ambas as listas e confirme a placa separadamente.

**Observações de Uso**

- Esta operação não publica a classificação.
- Um valor `include` inválido não retorna um erro nesta operação. A chamada retorna 200 com uma matriz `data` vazia, a mesma resposta que uma lista sem usuários correspondentes. Se uma solicitação que usa `include` retornar uma lista vazia, repita-a sem `include` antes de concluir que a lista está vazia.
- Um resultado 200 vazio não é prova de que o painel existe, está acessível ou não tem outras funções de participante.

<a id="endpoint-17"></a>

### Ponto de Extremidade 17

**POST /boards/{id}/users**

Envie usuários individuais para associação a um painel privado.

**Acesso e Taxa**

| Item | Requisito |
| --- | --- |
| Contexto do aluno | Disponível com `learner:write` |
| Contexto do administrador | Não disponível. As concessões OAuth do administrador não autorizam esta operação. |
| Taxa publicada | 15 solicitações por minuto |

**Antes de Telefonar**

Leia uma placa PRIVADA que o chamador tem permissão para gerenciar. Substitua 72102 por sua ID e 48214 por uma ID de usuário de conta pretendida de `GET /users`. Use uma conta de teste e confirme o público-alvo. Antes de adicionar um usuário, verifique as listas USUÁRIO e MODERADOR existentes para esse painel e registre qualquer função existente; a solicitação não é uma operação de conversão de função garantida.

**Parâmetros**

| Nome | Localização | Obrigatório | Tipo/padrão | Usar e ID de origem |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | String | ID do painel de `GET /boards` ou uma resposta de criação de painel de `data.id`. |
| body | Corpo | Sim | Matriz de dados JSON | Identificadores de usuário individual, cada um com type=user e um id de string. |

**Solicitação**

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards/72102/users
```

**Corpo da Solicitação**

Substitua os valores de exemplo pelos valores de test-account. Cole este JSON como o corpo de solicitação separado:

```json
{
  "data": [
    {
      "type": "user",
      "id": "48214"
    }
  ]
}
```

| Campo Corpo | Requisito |
| --- | --- |
| dados | Matriz de identificadores de usuário. |
| `data[].type` | usuário, não userGroup ou board. |
| `data[].id` | ID de usuário necessária de `GET /users` ou `GET /users/{id}`. |

**Resposta**

204 Sem conteúdo sem corpo de resposta.

```http
HTTP/1.1 204 No Content
```

**Paginação, Classificação e Inclusão**

| Recurso | Suporte |
| --- | --- |
| Paginação | Não aplicável. |
| Classificação | Não aplicável. |
| Inclusão do aluno | Não publicado ou consumido para esta operação. |
| Inclusão do administrador | Não disponível; a operação não está disponível no contexto do administrador. |

**Erros e Próximas Etapas**

| HTTP | Título da Resposta | Condição / Detalhe | Solução de problemas |
| --- | --- | --- | --- |
| 401 | Acesso não autorizado | Verifique a autorização do aluno e o acesso permitido. | [Etapas ordenadas](#error-auth) |
| 400 | Objeto de dados ausente / Tipo de campo incorreto / Tipo ou ID ausente. Verifique sua entrada. | Corpo de identificador incorreto. | [Etapas ordenadas](#error-members) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos | A visibilidade pública ou restrita do painel impede este caminho de adição de usuário. | [Etapas ordenadas](#error-member-visibility) |
| 400 | O objeto não existe | Não foi possível encontrar o painel selecionado para esta operação. | [Etapas ordenadas](#error-board-missing) |
| 400 | Tipos de mídia não compatíveis | Corrigir Aceitação e, para gravações JSON, Tipo de Conteúdo. | [Etapas ordenadas](#error-media) |
| 400 | Formato inválido fornecido para atributos/corpo. Verifique a carga de entrada | JSON malformado ou corpo de solicitação ilegível. | [Etapas ordenadas](#error-json-format) |

**Confirmar o Resultado**

1. Com `learner:read`, leia `GET /boards/72102/users` e compare as IDs de usuário enviadas com `data[].id` nas páginas relevantes. Esta lista contém linhas de associação de USUÁRIO.
2. Se houver uma ID ausente ou a pessoa já for um moderador, leia também `GET /boards/72102/moderators` e corresponda à mesma ID de usuário. Um moderador existente só pode aparecer nesta lista mesmo depois que a solicitação users-path retorna HTTP 204.
3. Registre se a pessoa está confirmada como membro USUÁRIO ou MODERADOR. O HTTP 204 não é prova de que uma nova linha USER foi criada ou que um moderador existente foi convertido em um membro regular.
4. Confirme o quadro privado selecionado e as pessoas pretendidas com o proprietário ou moderador autorizado do quadro na interface do usuário. Não rebaixe um moderador ou altere a visibilidade do painel apenas para fazer com que uma ID apareça na lista de USUÁRIOS.

**Observações de Uso**

- O corpo é uma matriz de identificador de usuário, apesar do esquema de referência em forma de quadro.
- Este não é o fluxo de trabalho da interface do usuário de compartilhamento do grupo de usuários do quadro privado e não aceita identificadores do grupo de usuários.
- Uma matriz de dados vazia é uma 204 no-op antes da validação da placa; não a use como um teste de acesso ou de existência.

<a id="endpoint-18"></a>

### Ponto de Extremidade 18

**POST /boards/{id}/reportAbuse**

Relate o painel selecionado para o fluxo de trabalho de moderação suportado.

**Acesso e Taxa**

| Item | Requisito |
| --- | --- |
| Contexto do aluno | Disponível com `learner:write` |
| Contexto do administrador | Não disponível. As concessões OAuth do administrador não autorizam esta operação. |
| Taxa publicada | 15 solicitações por minuto |

**Antes de Telefonar**

Use uma ID de painel ativa de `GET /boards` e verifique se é o painel que o aluno pretende relatar. Não envie uma postagem, comentário ou ID de resposta.

**Parâmetros**

| Nome | Localização | Obrigatório | Tipo/padrão | Usar e ID de origem |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | String | ID do painel de `GET /boards` ou uma resposta de criação de painel de `data.id`. |

**Solicitação**

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards/72101/reportAbuse
```

**Corpo da Solicitação**

**Nenhum corpo.** Use os parâmetros de caminho e consulta mostrados.

**Resposta**

201 Criado sem corpo de resposta.

```http
HTTP/1.1 201 Created
```

**Paginação, Classificação e Inclusão**

| Recurso | Suporte |
| --- | --- |
| Paginação | Não aplicável. |
| Classificação | Não aplicável. |
| Inclusão do aluno | Não publicado ou consumido para esta operação. |
| Inclusão do administrador | Não disponível; a operação não está disponível no contexto do administrador. |

**Erros e Próximas Etapas**

| HTTP | Título da Resposta | Condição / Detalhe | Solução de problemas |
| --- | --- | --- | --- |
| 401 | Acesso não autorizado | Verifique a autorização do aluno e o acesso permitido. | [Etapas ordenadas](#error-auth) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos | O painel não foi encontrado:`<boardId>`; o painel deve estar ativo para esta ação. | [Etapas ordenadas](#error-board-missing) |
| 400 | Tipos de mídia não compatíveis | Corrigir Aceitação e, para gravações JSON, Tipo de Conteúdo. | [Etapas ordenadas](#error-media) |

**Confirmar o Resultado**

Verifique o resultado de 201 para ver a ação planejada da placa. Esta operação não retorna uma ID de relatório ou fornece um ponto de extremidade de leitura do status do relatório nesses cinco grupos.

**Observações de Uso**

- Nenhum corpo de motivo JSON foi publicado para a geração de relatórios do painel. Os relatórios de postagem/comentário/resposta de conteúdo usam diferentes operações de corpo JSON.
- Não adicione um corpo de relatório não documentado ou prometa uma conclusão de moderação apenas com essa resposta.

<a id="endpoint-19"></a>

### Ponto de Extremidade 19

**POST /boards/{id}/views**

Registrar uma ação de exibição para o painel selecionado.

**Acesso e Taxa**

| Item | Requisito |
| --- | --- |
| Contexto do aluno | Disponível com `learner:write` |
| Contexto do administrador | Não disponível. As concessões OAuth do administrador não autorizam esta operação. |
| Taxa publicada | 15 solicitações por minuto |

**Antes de Telefonar**

Use a ID do quadro retornado e o contexto do aluno que tem permissão para exibi-lo. Um detalhe lido para confirmação precisa de `learner:read`.

**Parâmetros**

| Nome | Localização | Obrigatório | Tipo/padrão | Usar e ID de origem |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | String | ID do painel de `GET /boards` ou uma resposta de criação de painel de `data.id`. |
| incluir | Consulta | Não | String | Publicado, mas ignorado por esta operação de resposta sem corpo. Omita. |

**Solicitação**

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards/72101/views
```

**Corpo da Solicitação**

**Nenhum corpo.** Use os parâmetros de caminho e consulta mostrados.

**Resposta**

200 OK sem corpo de resposta.

```http
HTTP/1.1 200 OK
```

**Paginação, Classificação e Inclusão**

| Recurso | Suporte |
| --- | --- |
| Paginação | Não aplicável. |
| Classificação | Não aplicável. |
| Inclusão do aluno | As publicações de referência incluem, mas essa operação a ignora e não retorna nenhum corpo de recurso relacionado. |
| Inclusão do administrador | Não disponível; a operação não está disponível no contexto do administrador. |

**Erros e Próximas Etapas**

| HTTP | Título da Resposta | Condição / Detalhe | Solução de problemas |
| --- | --- | --- | --- |
| 401 | Acesso não autorizado | Verifique a autorização do aluno e o acesso permitido. | [Etapas ordenadas](#error-auth) |
| 401 | Acesso não autorizado | O painel não é visível para o chamador desta ação. | [Etapas ordenadas](#error-board-missing) |
| 400 | Tipos de mídia não compatíveis | Corrigir Aceitação e, para gravações JSON, Tipo de Conteúdo. | [Etapas ordenadas](#error-media) |

**Confirmar o Resultado**

Leia `GET /boards/72101` com `learner:read` e inspecione `attributes.viewsCount` onde retornou. Outra atividade também pode alterar contadores; o contador não é um identificador de transação de gravação.

**Observações de Uso**

- Um 200 sem corpo é um sucesso, não uma falha de análise JSON.
- Não use chamadas repetidas como uma estratégia de repetição de gravação incerta ou suponha que uma placa devolvida será expandida com include.

<a id="endpoint-20"></a>

### Ponto de Extremidade 20

**GET /social/board/{boardId}/user/search**

Procurar resultados do usuário em um contexto de quadro, incluindo a correspondência de nome/trecho de email.

**Acesso e Taxa**

| Item | Requisito |
| --- | --- |
| Contexto do aluno | Disponível com `learner:read` |
| Contexto do administrador | Não disponível. As concessões OAuth do administrador não autorizam esta operação. |
| Taxa publicada | 15 solicitações por minuto |

**Antes de Telefonar**

Use uma ID de painel de `GET /boards` e um termo de pesquisa para os usuários da conta desejada. Para uma expansão compatível, solicite um caminho de modelo de cada vez.

**Parâmetros**

| Nome | Localização | Obrigatório | Tipo/padrão | Usar e ID de origem |
| --- | --- | --- | --- | --- |
| boardId | Caminho | Sim | String | ID do painel de `GET /boards` ou uma resposta de criação de painel. |
| consulta | Consulta | Sim | String | Termo de pesquisa. Nenhum comprimento mínimo de caracteres é especificado por esta tabela de parâmetros. |
| incluir | Consulta | Não | String | Um caminho, como model ou model.manager; não mais do que sete segmentos separados por pontos. |
| página[limite] | Consulta | Não | Inteiro; padrão 10 | Máximo normal 10, com ou sem inclusão. |
| página[cursor] | Consulta | Não | String | Use a continuação retornada em links.next, inalterada na mesma sequência de solicitação. |
| filter.snippetTypes | Consulta | Não | String; nome padrão,email | Campos usados para snippets de pesquisa. Use o padrão publicado, a menos que o fluxo de trabalho da conta precise de outra solicitação com suporte. |

**Solicitação**

```http
GET https://learningmanager.adobe.com/primeapi/v2/social/board/72101/user/search?query=Casey&page[limit]=10
```

**Corpo da Solicitação**

**Nenhum corpo.** Use os parâmetros de caminho e consulta mostrados.

**Resposta**

200 OK com recursos searchResult. Forma abreviada:

```json
{
  "data": [
    {
      "id": "48214",
      "type": "searchResult",
      "attributes": {
        "name": "Casey Chen",
        "snippets": [
          {
            "snippet": "<span>Casey</span> Chen",
            "snippetType": "name"
          }
        ]
      },
      "relationships": {
        "model": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        }
      }
    }
  ]
}
```

**Paginação, Classificação e Inclusão**

| Recurso | Suporte |
| --- | --- |
| Paginação | Cursor; limite padrão/cap 10. Siga links.next e não crie um cursor a partir de uma ID de usuário. |
| Classificação | Nenhum parâmetro de classificação foi publicado nesta operação. |
| Inclusão do aluno | Publicado. Use um caminho, como modelo, e uma solicitação separada para model.manager quando permitido. Expansões combinadas por vírgula não são tratadas como uma consulta multicaminho geral aqui. |
| Inclusão do administrador | Não disponível; a operação não está disponível no contexto do administrador. |

**Erros e Próximas Etapas**

| HTTP | Título da Resposta | Condição / Detalhe | Solução de problemas |
| --- | --- | --- | --- |
| 401 | Acesso não autorizado | Verifique a autorização do aluno e o acesso permitido. | [Etapas ordenadas](#error-auth) |
| 400 | Limite de páginas excedido | Use um limite de página não superior a 10. | [Etapas ordenadas](#error-page) |
| 400 | O caminho do modelo não existe / O caminho do modelo é muito longo | Caminho de inclusão incorreto ou mais de sete segmentos de caminho. | [Etapas ordenadas](#error-include) |
| 400 | Parâmetro Ausente | A consulta necessária está ausente. | [Etapas ordenadas](#error-format) |
| 400 | Tipos de mídia não compatíveis | Corrigir Aceitação e, para gravações JSON, Tipo de Conteúdo. | [Etapas ordenadas](#error-media) |

**Confirmar o Resultado**

Leia `data[].relationships.model.data.type` e id. Para esta pesquisa de usuário de painel, resolva o vínculo do usuário em vez de tratar o ID de searchResult como um formato de ID de usuário universal. Com include=model, combine type=user e a id vinculada em incluído.

**Observações de Uso**

- O modelo searchResult compartilhado tem uma relação de modelo polimórfica; essa expansão da operação tem como alvo usuários, não um curso arbitrário ou catálogo de outra família de pesquisa.
- Os snippets podem conter marcação de realce. Renderize somente o conteúdo de exibição segura pretendido.
- Essa leitura não cria uma menção de usuário nem garante uma notificação.

<a id="post"></a>

## APIs de publicação

Crie e leia conteúdo do quadro, atualize publicações ativas próprias, envie seleções de pesquisa e use as ações de votação e de relatório separadas. Um ID de post não é o ID do painel e seus contadores legíveis não são campos de progresso graváveis.

<a id="endpoint-21"></a>

### Ponto de Extremidade 21

**GET/{id}/postagens**

Liste as publicações no quadro selecionado, com ordem explícita de estado e data quando necessário.

**Acesso e Taxa**

| Item | Requisito |
| --- | --- |
| Contexto do aluno | Disponível com `learner:read` |
| Contexto do administrador | Não disponível. As concessões OAuth do administrador não autorizam esta operação. |
| Taxa publicada | 15 solicitações por minuto |

**Antes de Telefonar**

Obtenha a ID do painel de `GET /boards` ou `GET /boards/{id}`. Use o contexto do aluno com permissão para ler esse painel.

**Parâmetros**

| Nome | Localização | Obrigatório | Tipo/padrão | Usar e ID de origem |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | String | ID do quadro pai de `GET /boards`; não é uma ID de postagem. |
| incluir | Consulta | Não | String | Caminhos de postagem relacionados, como parent e createdBy. |
| página[deslocamento] | Consulta | Não | Inteiro; padrão 0 | Número de registros a ignorar. Use um valor não negativo. |
| página[limite] | Consulta | Não | Inteiro; padrão 10 | Máximo normal 10, com ou sem inclusão. Use um tamanho de página positivo. |
| classificar | Consulta | Não | String | Permitido: dateCreated, dateUpdated, -dateCreated, -dateUpdated. Envie um valor explícito; consulte a nota de ordem padrão. |
| ids | Consulta | Não | IDs de publicação separados por vírgula; máx. 10 | Publicar IDs da lista de publicações deste painel ou uma resposta de detalhes da publicação; a restrição pai permanece. |
| filter.state | Consulta | Não | String | Valores de filtro permitidos: ATIVE, DELETED. Defina ATIVO explicitamente para a exibição da publicação ativa. |

**Solicitação**

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72101/posts?page[offset]=0&page[limit]=10&sort=-dateCreated&filter.state=ACTIVE
```

**Corpo da Solicitação**

**Nenhum corpo.** Use os parâmetros de caminho e consulta mostrados.

**Resposta**

200 OK com recursos do post. Forma abreviada:

```json
{
  "data": [
    {
      "id": "93101",
      "type": "post",
      "attributes": {
        "text": "Which checks help before posting to a private board?",
        "richText": "Which checks help before posting to a private board?",
        "postingType": "QUESTION",
        "state": "ACTIVE",
        "dateCreated": "2026-10-20T10:00:00.000Z",
        "dateUpdated": "2026-10-21T10:00:00.000Z",
        "commentCount": 2,
        "upVote": 3,
        "downVote": 0,
        "viewsCount": 9,
        "isAnswered": false,
        "isPinned": "false"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "72101",
            "type": "board"
          }
        }
      }
    }
  ]
}
```

**Paginação, Classificação e Inclusão**

| Recurso | Suporte |
| --- | --- |
| Paginação | Deslocamento; padrão 0/10, cap normal 10. No máximo 10 IDs de entradas de consulta. |
| Classificação | Envie uma das quatro classificações de data compatíveis explicitamente. dateUpdated se refere às informações da última atividade/atualização. |
| Inclusão do aluno | Publicado. Inicie com parent ou createdBy; estenda parent.createdBy ou parent.skills para o contexto do painel. userMences é retornado como um vínculo de usuário e pode ter usuários incluídos associados. |
| Inclusão do administrador | Não disponível; a operação não está disponível no contexto do administrador. |

**Erros e Próximas Etapas**

| HTTP | Título da Resposta | Condição / Detalhe | Solução de problemas |
| --- | --- | --- | --- |
| 401 | Acesso não autorizado | Verifique a autorização do aluno e o acesso permitido. | [Etapas ordenadas](#error-auth) |
| 400 | Limite de páginas excedido | O máximo normal de páginas é 10. | [Etapas ordenadas](#error-page) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos | Corrija valores de página negativos e valores de consulta inválidos. | [Etapas ordenadas](#error-format) |
| 401 | Acesso não autorizado | A placa principal não está disponível para o chamador. | [Etapas ordenadas](#error-post-access) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos | Mais de 10 entradas de ID de consulta. | [Etapas ordenadas](#error-ids) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos | Caminho de inclusão inválido. | [Etapas ordenadas](#error-include) |
| 400 | Tipo de campo incorreto | Estado ou valor de consulta de classificação sem suporte. | [Etapas ordenadas](#error-query-values) |
| 400 | Tipos de mídia não compatíveis | Corrigir Aceitação e, para gravações JSON, Tipo de Conteúdo. | [Etapas ordenadas](#error-media) |

**Confirmar o Resultado**

Ler `data[].id` como IDs de postagem. Use cada postagem do `relationships.parent.data` para manter seu contexto de painel; não reconstrua a ID de painel a partir da ID de postagem.

**Observações de Uso**

- Quando a classificação é omitida, a seleção de página usa a ordenação da atividade da última atualização, enquanto a página retornada é organizada por data de criação. Use uma classificação explícita, como -dateCreated, para evitar depender desse padrão misto.
- Use filter.state=ATIVE para o feed ativo pretendido. A filtragem de estado ausente não é uma promessa de uma coleção somente ativa.
- Uma publicação de outra placa não se torna legível aqui simplesmente porque aparece em um lote de IDs.

<a id="endpoint-22"></a>

### Ponto de Extremidade 22

**POST /boards/{id}/posts**

Crie uma publicação em um painel como conteúdo comum, uma pergunta ou uma pesquisa.

**Acesso e Taxa**

| Item | Requisito |
| --- | --- |
| Contexto do aluno | Disponível com `learner:read`, `learner:write` |
| Contexto do administrador | Não disponível. As concessões OAuth do administrador não autorizam esta operação. |
| Taxa publicada | 15 solicitações por minuto |

**Antes de Telefonar**

Leia uma placa que o chamador pode usar e substitua 72101 pela ID retornada. Verifique a ativação do aprendizado social, a visibilidade do quadro, a permissão de publicação e o fluxo de trabalho de curadoria pretendido na conta de teste.

**Parâmetros**

| Nome | Localização | Obrigatório | Tipo/padrão | Usar e ID de origem |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | String | ID do quadro pai de `GET /boards` ou `GET /boards/{id}`. |
| body | Corpo | Sim | Objeto de dados JSON | type=post; texto pretendido ou richText e postingType/state suportado. |

**Solicitação**

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards/72101/posts
```

**Corpo da Solicitação**

Substitua os valores de exemplo pelos valores de test-account. Cole este JSON como o corpo de solicitação separado:

```json
{
  "data": {
    "type": "post",
    "attributes": {
      "postingType": "QUESTION",
      "state": "ACTIVE",
      "text": "Which checks help before posting to a private board?"
    }
  }
}
```

| Campo Corpo | Requisito |
| --- | --- |
| `data.type` | publicação. |
| `data.id` | Omitir na criação. |
| `data.attributes.text` / richText | Envie o conteúdo desejado. RichText não vazio tem precedência sobre o texto. |
| `data.attributes.postingType` | PADRÃO, PERGUNTA ou PESQUISA. O exemplo deliberadamente escolhe PERGUNTA. |
| `data.attributes.state` | Use ATIVE se fornecido. DRAFT, RETIRED e DELETED não são valores de gravação aceitos aqui. |
| `data.attributes.otherData` | Necessário para POLL; uma string JSON contendo opções, não uma matriz de atributos. |
| parent / createdBy | O URI seleciona o quadro e o chamador fornece o contexto de criação. Não use esses campos para publicar como outro aluno ou como outro pai. |
| userMences, counters, dates, myPoll, pollStats, myVoteStatus, isCurated | Não use campos legíveis como edições. O vínculo userMences não é encaminhado por esta gravação. |

**Resposta**

200 OK com a publicação resultante. Forma abreviada:

```json
{
  "data": {
    "id": "93101",
    "type": "post",
    "attributes": {
      "text": "Which checks help before posting to a private board?",
      "richText": "Which checks help before posting to a private board?",
      "postingType": "QUESTION",
      "state": "ACTIVE",
      "dateCreated": "2026-10-20T10:00:00.000Z",
      "dateUpdated": "2026-10-21T10:00:00.000Z",
      "commentCount": 2,
      "upVote": 3,
      "downVote": 0,
      "viewsCount": 9,
      "isAnswered": false,
      "isPinned": "false"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "72101",
          "type": "board"
        }
      }
    }
  }
}
```

**Paginação, Classificação e Inclusão**

| Recurso | Suporte |
| --- | --- |
| Paginação | Não aplicável. |
| Classificação | Não aplicável. |
| Inclusão do aluno | Não publicado ou consumido para esta operação. |
| Inclusão do administrador | Não disponível; a operação não está disponível no contexto do administrador. |

**Erros e Próximas Etapas**

| HTTP | Título da Resposta | Condição / Detalhe | Solução de problemas |
| --- | --- | --- | --- |
| 401 | Acesso não autorizado | Verifique a autorização do aluno e o acesso permitido. | [Etapas ordenadas](#error-auth) |
| 401 | Acesso não autorizado | O chamador não pode usar o quadro selecionado. | [Etapas ordenadas](#error-post-access) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos | Uma ID de criação foi fornecida. | [Etapas ordenadas](#error-content-id) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos | Estado fornecido ou postingType inválido. | [Etapas ordenadas](#error-post-state) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos | ENQUETE sem outrosDados. | [Etapas ordenadas](#error-poll-body) |
| 400 | Tipo de campo incorreto | Campo de corpo ou tipo de relação incorreto. | [Etapas ordenadas](#error-body) |
| 403 | BAD_WORD_FOUND | Palavra não aceitável fornecida na solicitação. | [Etapas ordenadas](#error-profanity) |
| 400 | Tipos de mídia não compatíveis | Corrigir Aceitação e, para gravações JSON, Tipo de Conteúdo. | [Etapas ordenadas](#error-media) |
| 400 | Formato inválido fornecido para atributos/corpo. Verifique a carga de entrada | JSON malformado ou corpo de solicitação ilegível. | [Etapas ordenadas](#error-json-format) |

**Confirmar o Resultado**

Leitura retornou `data.id`, depois `GET /posts/{id}`. Verifique o texto, postingType, o estado, o vínculo pai e todos os recursos anexados retornados. Uma solicitação para ATIVO não substitui as configurações de conta e conteúdo do painel.

**Observações de Uso**

- A criação retorna 200 com uma publicação, não um 201 vazio.
- Para texto comum, use postingType=DEFAULT com a mesma forma de solicitação. Para uma pergunta, use PERGUNTA. Para uma pesquisa, use o exemplo separado abaixo.
- Não prometa que definir o vínculo userMences cria tags ou notificações; esse vínculo não é enviado como parte deste corpo de gravação.

#### Criar uma enquete com a mesma operação

Use as mesmas concessões `learner:read` e `learner:write` e uma ID de painel retornada. Esse corpo alternativo substitui o corpo de pergunta acima. As IDs de opção mostradas são identificadores de exemplo nas novas opções de pesquisa; após a criação, leia a publicação retornada e use suas IDs de opção reais para votação.

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards/72101/posts
```

```json
{
  "data": {
    "type": "post",
    "attributes": {
      "postingType": "POLL",
      "state": "ACTIVE",
      "text": "Which check should be completed first?",
      "otherData": "[{\"id\":1,\"text\":\"Check board visibility\",\"resourceId\":null},{\"id\":2,\"text\":\"Check caller access\",\"resourceId\":null},{\"id\":3,\"text\":\"Check the returned parent ID\",\"resourceId\":null}]"
    }
  }
}
```

A amostra deixa resourceId nulo e não anexa um recurso a uma opção. Não forneça myPoll para criar um voto. Leia `GET /posts/{returnedPostId}` e confirme postingType e o otherData retornado antes de votar.

<a id="endpoint-23"></a>

### Ponto de Extremidade 23

**GET**

Leia um feed de publicação usando a categoria de quadro, o estado do quadro e os filtros de publicação selecionados.

**Acesso e Taxa**

| Item | Requisito |
| --- | --- |
| Contexto do aluno | Disponível com `learner:read` |
| Contexto do administrador | Não disponível. As concessões OAuth do administrador não autorizam esta operação. |
| Taxa publicada | 15 solicitações por minuto |

**Antes de Telefonar**

Use o contexto de conta/aluno pretendido. Para obter um feed em painéis visíveis, escolha filter.board.category=allBoards explicitamente. Obtenha uma ID de criador excluída de `GET /users` ou `GET /user`.

**Parâmetros**

| Nome | Localização | Obrigatório | Tipo/padrão | Usar e ID de origem |
| --- | --- | --- | --- | --- |
| incluir | Consulta | Não | String | Caminhos de postagem relacionados, como parent e createdBy. |
| página[deslocamento] | Consulta | Não | Inteiro; padrão 0 | Número de registros a ignorar. Use um valor não negativo. |
| página[limite] | Consulta | Não | Inteiro; padrão 10 | Máximo normal 10, com ou sem inclusão. Use um tamanho de página positivo. |
| classificar | Consulta | Não | String; default -dateCreated | Permitido: dateCreated, dateUpdated, -dateCreated, -dateUpdated, relevância, -relevância. |
| filter.state | Consulta | Não | String | Valores de filtro permitidos: ATIVE, DELETED. Defina ATIVO explicitamente para a exibição da publicação ativa. |
| filter.board.state | Consulta | Não | String; ATIVE padrão | Permitido: ATIVO, EXCLUÍDO. |
| filter.board.category | Consulta | Não | String | Permitido: allBoards, myBoards. Omissão seleciona a ramificação Meus painéis. |
| excludePostBy | Consulta | Não | String de ID de usuário | ID do Criador de `GET /users` ou `GET /user` cujas postagens devem ser excluídas. |

**Solicitação**

```http
GET https://learningmanager.adobe.com/primeapi/v2/posts?page[offset]=0&page[limit]=10&sort=-dateCreated&filter.board.state=ACTIVE&filter.board.category=allBoards&filter.state=ACTIVE
```

**Corpo da Solicitação**

**Nenhum corpo.** Use os parâmetros de caminho e consulta mostrados.

**Resposta**

200 OK com uma lista de postagens. Forma abreviada:

```json
{
  "data": [
    {
      "id": "93101",
      "type": "post",
      "attributes": {
        "text": "Which checks help before posting to a private board?",
        "richText": "Which checks help before posting to a private board?",
        "postingType": "QUESTION",
        "state": "ACTIVE",
        "dateCreated": "2026-10-20T10:00:00.000Z",
        "dateUpdated": "2026-10-21T10:00:00.000Z",
        "commentCount": 2,
        "upVote": 3,
        "downVote": 0,
        "viewsCount": 9,
        "isAnswered": false,
        "isPinned": "false"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "72101",
            "type": "board"
          }
        }
      }
    }
  ]
}
```

**Paginação, Classificação e Inclusão**

| Recurso | Suporte |
| --- | --- |
| Paginação | Deslocamento; padrão 0/10; cap normal 10. Uma consulta de ids não foi publicada nesta operação de feed. |
| Classificação | Classificações de data com suporte mais relevância e -relevância; data de criação padrão decrescente. |
| Inclusão do aluno | Publicado. Inicie com parent ou createdBy; estenda parent.createdBy ou parent.skills para o contexto do painel. userMences é retornado como um vínculo de usuário e pode ter usuários incluídos associados. |
| Inclusão do administrador | Não disponível; a operação não está disponível no contexto do administrador. |

**Erros e Próximas Etapas**

| HTTP | Título da Resposta | Condição / Detalhe | Solução de problemas |
| --- | --- | --- | --- |
| 401 | Acesso não autorizado | Verifique a autorização do aluno e o acesso permitido. | [Etapas ordenadas](#error-auth) |
| 400 | Limite de páginas excedido | O máximo normal de páginas é 10. | [Etapas ordenadas](#error-page) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos | Corrija valores de página negativos e valores de consulta inválidos. | [Etapas ordenadas](#error-format) |
| 400 | Tipo de campo incorreto | Filtro ou valor de classificação sem suporte. | [Etapas ordenadas](#error-query-values) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos | Caminho de inclusão inválido. | [Etapas ordenadas](#error-include) |
| 400 | Erro Genérico. Verifique sua entrada. | ID de criador excluída malformada. | [Etapas ordenadas](#error-format) |
| 400 | Tipos de mídia não compatíveis | Corrigir Aceitação e, para gravações JSON, Tipo de Conteúdo. | [Etapas ordenadas](#error-media) |

**Confirmar o Resultado**

Leia `data[].id` e cada vínculo da placa principal. Use as IDs de postagem retornadas para obter detalhes, comentários, votos e relatórios no mesmo contexto de conta.

**Observações de Uso**

- A omissão de filter.board.category não solicita o feed allBoards. Use a categoria explicitamente.
- allBoards ainda respeita o contexto de chamador/conta do feed; não é uma exportação anônima.
- dateUpdated pode refletir a atividade do post, não apenas uma edição de texto.

<a id="endpoint-24"></a>

### Ponto de Extremidade 24

**GET /posts/{id}**

Ler uma postagem selecionada, seus atributos de conteúdo e as informações relacionadas ao pai ou criador.

**Acesso e Taxa**

| Item | Requisito |
| --- | --- |
| Contexto do aluno | Disponível com `learner:read` |
| Contexto do administrador | Não disponível. As concessões OAuth do administrador não autorizam esta operação. |
| Taxa publicada | 15 solicitações por minuto |

**Antes de Telefonar**

Obtenha a ID da postagem de `GET /boards/{id}/posts`, `GET /posts` ou sua resposta de criação. Manter o vínculo real da placa-mãe para ações posteriores.

**Parâmetros**

| Nome | Localização | Obrigatório | Tipo/padrão | Usar e ID de origem |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | String | ID de postagem de `GET /boards/{id}/posts`, `GET /posts` ou uma resposta de criação de postagem `data.id`. |
| incluir | Consulta | Não | String | Comece com parent ou createdBy e adicione caminhos aninhados compatíveis. |

**Solicitação**

```http
GET https://learningmanager.adobe.com/primeapi/v2/posts/93101
```

**Corpo da Solicitação**

**Nenhum corpo.** Use os parâmetros de caminho e consulta mostrados.

**Resposta**

200 OK com um recurso de postagem. Forma abreviada:

```json
{
  "data": {
    "id": "93101",
    "type": "post",
    "attributes": {
      "text": "Which checks help before posting to a private board?",
      "richText": "Which checks help before posting to a private board?",
      "postingType": "QUESTION",
      "state": "ACTIVE",
      "dateCreated": "2026-10-20T10:00:00.000Z",
      "dateUpdated": "2026-10-21T10:00:00.000Z",
      "commentCount": 2,
      "upVote": 3,
      "downVote": 0,
      "viewsCount": 9,
      "isAnswered": false,
      "isPinned": "false"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "72101",
          "type": "board"
        }
      }
    }
  }
}
```

**Paginação, Classificação e Inclusão**

| Recurso | Suporte |
| --- | --- |
| Paginação | Não aplicável. |
| Classificação | Não aplicável. |
| Inclusão do aluno | Publicado. Inicie com parent ou createdBy; estenda parent.createdBy ou parent.skills para o contexto do painel. userMences é retornado como um vínculo de usuário e pode ter usuários incluídos associados. |
| Inclusão do administrador | Não disponível; a operação não está disponível no contexto do administrador. |

**Erros e Próximas Etapas**

| HTTP | Título da Resposta | Condição / Detalhe | Solução de problemas |
| --- | --- | --- | --- |
| 401 | Acesso não autorizado | Verifique a autorização do aluno e o acesso permitido. | [Etapas ordenadas](#error-auth) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos | Publicação não encontrada para o recurso especificado. | [Etapas ordenadas](#error-post-access) |
| 400 | O objeto não existe | O quadro principal da publicação não está disponível. | [Etapas ordenadas](#error-post-access) |
| 401 | Acesso não autorizado | O quadro não é acessível ao chamador. | [Etapas ordenadas](#error-post-access) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos | Caminho de inclusão inválido. | [Etapas ordenadas](#error-include) |
| 400 | Tipos de mídia não compatíveis | Corrigir Aceitação e, para gravações JSON, Tipo de Conteúdo. | [Etapas ordenadas](#error-media) |

**Confirmar o Resultado**

Leia `attributes.text`/richText, postingType, estado e vínculo pai. Para uma pesquisa, leia a cadeia de caracteres JSON em `attributes.otherData` para obter IDs de opção reais antes de usar pollvote.

**Observações de Uso**

- Quando acessível, esse caminho de detalhes pode ler publicações ativas, de rascunho ou retiradas. Não é o caminho de listagem de post excluído.
- resource e myPoll estão incorporados sob atributos; eles não são vinculação `relationships.resource` ou `relationships.myPoll`.
- Os usuários mencionados podem aparecer em incluído sem uma consulta inclusão explícita. Corresponder por tipo e ID.

<a id="endpoint-25"></a>

### Ponto de Extremidade 25

**PATCH /posts/{id}**

Atualizar uma publicação ativa de propriedade do aluno autenticado.

**Acesso e Taxa**

| Item | Requisito |
| --- | --- |
| Contexto do aluno | Disponível com `learner:read`, `learner:write` |
| Contexto do administrador | Não disponível. As concessões OAuth do administrador não autorizam esta operação. |
| Taxa publicada | 15 solicitações por minuto |

**Antes de Telefonar**

GET a publicação atual e confirme se o chamador é o proprietário do conteúdo. Use seu `data.id` no caminho e no corpo. Envie o valor de texto completo pretendido mesmo ao alterar outro atributo compatível.

**Parâmetros**

| Nome | Localização | Obrigatório | Tipo/padrão | Usar e ID de origem |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | String | ID de postagem de `GET /boards/{id}/posts`, `GET /posts` ou uma resposta de criação de postagem `data.id`. |
| body | Corpo | Sim | Objeto de dados JSON | type=post com uma id correspondente e o conteúdo pretendido. |

**Solicitação**

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/posts/93101
```

**Corpo da Solicitação**

Substitua os valores de exemplo pelos valores de test-account. Cole este JSON como o corpo de solicitação separado:

```json
{
  "data": {
    "id": "93101",
    "type": "post",
    "attributes": {
      "state": "ACTIVE",
      "text": "Which checks should be completed before posting to a private board?"
    }
  }
}
```

| Campo Corpo | Requisito |
| --- | --- |
| `data.id` | Obrigatório, correspondendo ao ID da publicação no caminho. |
| `data.type` | publicação. |
| `data.attributes.text` / richText | Sempre envie o conteúdo desejado. O texto omitido se torna uma cadeia de caracteres vazia; richText não vazio tem precedência. |
| postingType / estado | Se fornecido, use DEFAULT, QUESTION ou POLL e ATIVE. POLL requer otherData. |
| isPinned | String como “true” ou “false”, não um booleano JSON. Alterar o fixar requer permissão especial; consulte as regras do fixar nas notas de uso abaixo. |
| isAnswered | false pode limpar um marcador de resposta. Definir true não seleciona um comentário como resposta; use PATCH de comentário isCorrectAnswer. |
| myPoll | Ignorado; usar a operação separada do voto. |
| userMences, dates, counters, pollStats, myVoteStatus, isCurated | Não são edições comuns feitas por meio dessa PATCH. |

**Resposta**

200 OK com a publicação resultante. Forma abreviada:

```json
{
  "data": {
    "id": "93101",
    "type": "post",
    "attributes": {
      "text": "Which checks should be completed before posting to a private board?",
      "richText": "Which checks should be completed before posting to a private board?",
      "postingType": "QUESTION",
      "state": "ACTIVE",
      "dateCreated": "2026-10-20T10:00:00.000Z",
      "dateUpdated": "2026-10-21T10:00:00.000Z",
      "commentCount": 2,
      "upVote": 3,
      "downVote": 0,
      "viewsCount": 9,
      "isAnswered": false,
      "isPinned": "false"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "72101",
          "type": "board"
        }
      }
    }
  }
}
```

**Paginação, Classificação e Inclusão**

| Recurso | Suporte |
| --- | --- |
| Paginação | Não aplicável. |
| Classificação | Não aplicável. |
| Inclusão do aluno | Não publicado ou consumido para esta operação. |
| Inclusão do administrador | Não disponível; a operação não está disponível no contexto do administrador. |

**Erros e Próximas Etapas**

| HTTP | Título da Resposta | Condição / Detalhe | Solução de problemas |
| --- | --- | --- | --- |
| 401 | Acesso não autorizado | Verifique a autorização do aluno e o acesso permitido. | [Etapas ordenadas](#error-auth) |
| 401 | Acesso não autorizado | O chamador não é o proprietário do conteúdo ou não pode acessar o painel. | [Etapas ordenadas](#error-auth) |
| 400 | Campo ausente/valor de campo incorreto | Incompatibilidade de ID de corpo ou ID ausente na carga de solicitação. | [Etapas ordenadas](#error-content-id) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos | Publicação inativa/indisponível ou estado/postingType fornecido inválido. | [Etapas ordenadas](#error-post-state) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos | ENQUETE sem outrosDados. | [Etapas ordenadas](#error-poll-body) |
| 400 | Tipo de campo incorreto | Tipo de campo incorreto, incluindo um booliano isPinned. | [Etapas ordenadas](#error-body) |
| 403 | BAD_WORD_FOUND | Palavra não aceitável fornecida na solicitação. | [Etapas ordenadas](#error-profanity) |
| 400 | Tipos de mídia não compatíveis | Corrigir Aceitação e, para gravações JSON, Tipo de Conteúdo. | [Etapas ordenadas](#error-media) |
| 400 | Formato inválido fornecido para atributos/corpo. Verifique a carga de entrada | JSON malformado ou corpo de solicitação ilegível. | [Etapas ordenadas](#error-json-format) |

**Confirmar o Resultado**

`GET /posts/93101` e compare o texto pretendido, postingType, estado, marcador de fixar, marcador de resposta e qualquer alteração de recurso solicitada. Verifique os valores retornados em vez de assumir que cada campo aceito foi alterado.

**Observações de Uso**

- Omitir texto não é uma atualização de preservar texto. Leia e envie o conteúdo desejado antes deste PATCH.
- Um moderador do painel ou um administrador não substitui o requisito de pós-proprietário para esta edição de conteúdo.
- **regras de Fixar.** Esta operação requer que o chamador seja o proprietário da postagem. Para alterar o fixar (enviar um valor `isPinned` diferente do valor armazenado), o chamador também deve ser um moderador do painel ou um administrador. Quando o fixar é alterado, a solicitação altera apenas o fixar: os outros atributos na mesma solicitação, incluindo `text`, não são aplicados e os valores armazenados são mantidos. Altere o fixar em uma solicitação separada de qualquer edição de conteúdo. Enviar o valor de fixar inalterado, ou omitir `isPinned`, é tratado como uma edição de conteúdo comum. Fixar uma publicação desfixa as outras publicações fixadas do painel.
- Uma edição de conteúdo para uma postagem de PESQUISA que já possui votos é rejeitada com um erro. Leia a resposta `title` e `source.info`.
- Não edite uma seleção de opção através de myPoll; o POST pollvote usa o ID da opção de pesquisa real.

<a id="endpoint-26"></a>

### Ponto de Extremidade 26

**DELETE /posts/{id}**

Exclua uma publicação por meio de sua ação de exclusão suportada.

**Acesso e Taxa**

| Item | Requisito |
| --- | --- |
| Contexto do aluno | Disponível com `learner:read`, `learner:write` |
| Contexto do administrador | Não disponível. As concessões OAuth do administrador não autorizam esta operação. |
| Taxa publicada | 15 solicitações por minuto |

**Antes de Telefonar**

Leia a publicação de destino e mantenha sua ID, nome/conteúdo e ID do painel em `relationships.parent.data`. Confirme a ação destrutiva permitida em uma conta de teste.

**Parâmetros**

| Nome | Localização | Obrigatório | Tipo/padrão | Usar e ID de origem |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | String | ID de postagem de `GET /boards/{id}/posts`, `GET /posts` ou uma resposta de criação de postagem `data.id`. |

**Solicitação**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/posts/93101
```

**Corpo da Solicitação**

**Nenhum corpo.** Use os parâmetros de caminho e consulta mostrados.

**Resposta**

204 Nenhum conteúdo sem corpo JSON de postagem.

```http
HTTP/1.1 204 No Content
```

**Paginação, Classificação e Inclusão**

| Recurso | Suporte |
| --- | --- |
| Paginação | Não aplicável. |
| Classificação | Não aplicável. |
| Inclusão do aluno | Não publicado ou consumido para esta operação. |
| Inclusão do administrador | Não disponível; a operação não está disponível no contexto do administrador. |

**Erros e Próximas Etapas**

| HTTP | Título da Resposta | Condição / Detalhe | Solução de problemas |
| --- | --- | --- | --- |
| 401 | Acesso não autorizado | Verifique a autorização do aluno e o acesso permitido. | [Etapas ordenadas](#error-auth) |
| 400 | O objeto não existe | A ID da publicação está ausente nesta conta. | [Etapas ordenadas](#error-object) |
| 400 | Falha na exclusão. Verificar entradas. | postagem não encontrada: `<postId>`, incluindo um destino já excluído. | [Etapas ordenadas](#error-delete) |
| 401 | Acesso não autorizado | O quadro principal ou a ação selecionada não está disponível para o chamador. | [Etapas ordenadas](#error-post-access) |
| 400 | Tipos de mídia não compatíveis | Corrigir Aceitação e, para gravações JSON, Tipo de Conteúdo. | [Etapas ordenadas](#error-media) |

**Confirmar o Resultado**

Reconcilie pela lista de postagens do painel pai mantido, por exemplo, `GET /boards/72101/posts?ids=93101&filter.state=DELETED` quando permitido. O Inspect retornará o estado se um registro excluído estiver visível. Um detalhe com falha lido sozinho não é prova de exclusão.

**Observações de Uso**

- A resposta de sucesso real é 204, não o modelo de referência genérico de 200 postagens.
- Excluir uma publicação não é o mesmo que remover o voto do chamador ou relatar a publicação.

<a id="endpoint-27"></a>

### Ponto de Extremidade 27

**POST /posts/{id}/pollvote**

Envie a opção selecionada do chamador para uma publicação de pesquisa.

**Acesso e Taxa**

| Item | Requisito |
| --- | --- |
| Contexto do aluno | Disponível com `learner:write` |
| Contexto do administrador | Não disponível. As concessões OAuth do administrador não autorizam esta operação. |
| Taxa publicada | 15 solicitações por minuto |

**Antes de Telefonar**

Com `learner:read`, GET a postagem de destino, verifique postingType=POLL e leia suas opções de `attributes.otherData`. Substitua as IDs de publicação e opção pelos valores realmente retornados para essa pesquisa.

**Parâmetros**

| Nome | Localização | Obrigatório | Tipo/padrão | Usar e ID de origem |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | String | ID de postagem de `GET /boards/{id}/posts`, `GET /posts` ou uma resposta de criação de postagem `data.id`. |
| optionId | Consulta | Sim | String | ID de uma opção retornada na matriz de opções `attributes.otherData` desta sondagem. |

**Solicitação**

```http
POST https://learningmanager.adobe.com/primeapi/v2/posts/93102/pollvote?optionId=2
```

**Corpo da Solicitação**

**Nenhum corpo.** Use os parâmetros de caminho e consulta mostrados.

**Resposta**

200 OK sem corpo de resposta.

```http
HTTP/1.1 200 OK
```

**Paginação, Classificação e Inclusão**

| Recurso | Suporte |
| --- | --- |
| Paginação | Não aplicável. |
| Classificação | Não aplicável. |
| Inclusão do aluno | Não publicado ou consumido para esta operação. |
| Inclusão do administrador | Não disponível; a operação não está disponível no contexto do administrador. |

**Erros e Próximas Etapas**

| HTTP | Título da Resposta | Condição / Detalhe | Solução de problemas |
| --- | --- | --- | --- |
| 401 | Acesso não autorizado | Verifique a autorização do aluno e o acesso permitido. | [Etapas ordenadas](#error-auth) |
| 400 | O objeto não existe | a opção selecionada não foi encontrada. verifique novamente a publicação, o tipo de pesquisa e a opção. | [Etapas ordenadas](#error-poll-option) |
| 400 | Parâmetro Ausente | A optionId necessária está ausente. | [Etapas ordenadas](#error-format) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos | O chamador já votou nesta enquete. Nenhum `source.info` foi retornado. | [Etapas ordenadas](#error-format) |
| 401 | Acesso não autorizado | A placa principal não está disponível para o chamador. | [Etapas ordenadas](#error-post-access) |
| 400 | Tipos de mídia não compatíveis | Corrigir Aceitação e, para gravações JSON, Tipo de Conteúdo. | [Etapas ordenadas](#error-media) |

**Confirmar o Resultado**

Com `learner:read`, `GET /posts/93102` e inspecione `attributes.myPoll.optionId` quando retornado. A seleção da opção de pesquisa e os votos UP/DOWN são ações diferentes.

**Observações de Uso**

- Sem corpo. Não envie myPoll JSON ou use uma ID de publicação como optionId.
- Use uma opção da pesquisa retornada, não uma opção de exemplo de uma publicação diferente.
- Verificar `attributes.myPoll.optionId` antes de enviar. Um chamador que já votou na enquete recebe um 400 com o título genérico e nenhum detalhe, não uma mensagem “já votado”.
- A resposta não retorna uma ID de recurso de seleção de pesquisa.

<a id="endpoint-28"></a>

### Ponto de Extremidade 28

**POST /posts/{id}/reportAbuse**

Relatar a postagem selecionada com um motivo explicativo.

**Acesso e Taxa**

| Item | Requisito |
| --- | --- |
| Contexto do aluno | Disponível com `learner:read`, `learner:write` |
| Contexto do administrador | Não disponível. As concessões OAuth do administrador não autorizam esta operação. |
| Taxa publicada | 15 solicitações por minuto |

**Antes de Telefonar**

GET a publicação e confirme se o aluno pretende relatar esse conteúdo específico. Use o ID de publicação retornado e um motivo para limpar a conta de teste.

**Parâmetros**

| Nome | Localização | Obrigatório | Tipo/padrão | Usar e ID de origem |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | String | ID de postagem de `GET /boards/{id}/posts`, `GET /posts` ou uma resposta de criação de postagem `data.id`. |
| body | Corpo | Sim | Objeto de dados JSON | type=reportAbuse; forneça o motivo em atributos. |

**Solicitação**

```http
POST https://learningmanager.adobe.com/primeapi/v2/posts/93101/reportAbuse
```

**Corpo da Solicitação**

Substitua os valores de exemplo pelos valores de test-account. Cole este JSON como o corpo de solicitação separado:

```json
{
  "data": {
    "type": "reportAbuse",
    "attributes": {
      "reason": "The content is not relevant to this discussion."
    }
  }
}
```

| Campo Corpo | Requisito |
| --- | --- |
| `data.type` | reportAbuse. |
| `data.attributes.reason` | Uma string explicativa para o relatório pretendido. |
| `data.id` | Não invente um identificador de relatório; a ação seleciona seu destino no caminho. |

**Resposta**

201 Criado sem corpo de resposta. Nenhum recurso reportAbuse ou ID de relatório foi retornado.

```http
HTTP/1.1 201 Created
```

**Paginação, Classificação e Inclusão**

| Recurso | Suporte |
| --- | --- |
| Paginação | Não aplicável. |
| Classificação | Não aplicável. |
| Inclusão do aluno | Não publicado ou consumido para esta operação. |
| Inclusão do administrador | Não disponível; a operação não está disponível no contexto do administrador. |

**Erros e Próximas Etapas**

| HTTP | Título da Resposta | Condição / Detalhe | Solução de problemas |
| --- | --- | --- | --- |
| 401 | Acesso não autorizado | Verifique a autorização do aluno e o acesso permitido. | [Etapas ordenadas](#error-auth) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos / O objeto não existe | A publicação ou o quadro principal não está disponível. | [Etapas ordenadas](#error-post-access) |
| 401 | Acesso não autorizado | A placa principal não está disponível para o chamador. | [Etapas ordenadas](#error-post-access) |
| 400 | Objeto de dados ausente / Tipo de campo incorreto / Erro genérico. Verifique sua entrada. | Corpo do relatório malformado. | [Etapas ordenadas](#error-body) |
| 400 | Tipos de mídia não compatíveis | Corrigir Aceitação e, para gravações JSON, Tipo de Conteúdo. | [Etapas ordenadas](#error-media) |
| 400 | Formato inválido fornecido para atributos/corpo. Verifique a carga de entrada | JSON malformado ou corpo de solicitação ilegível. | [Etapas ordenadas](#error-json-format) |

**Confirmar o Resultado**

Verifique a resposta 201 para o alvo selecionado. Os cinco grupos de APIs não fornecem uma GET de status de relatório para esta ação; use o fluxo de trabalho de moderação de aprendizado social apropriado para acompanhamento.

**Observações de Uso**

- Diferentemente do relatório de quadro, este relatório de conteúdo aceita um corpo JSON separado.
- A resposta de sucesso é 201 sem o corpo do recurso de relatório mostrado na declaração genérica 200 da referência.

<a id="endpoint-29"></a>

### Ponto de Extremidade 29

**POST /posts/{id}/voto**

Envie um voto UP ou DOWN na publicação ativa selecionada como aluno autenticado.

**Acesso e Taxa**

| Item | Requisito |
| --- | --- |
| Contexto do aluno | Disponível com `learner:read`, `learner:write` |
| Contexto do administrador | Não disponível. As concessões OAuth do administrador não autorizam esta operação. |
| Taxa publicada | 15 solicitações por minuto |

**Antes de Telefonar**

GET a publicação e usar a ID retornada. Envie a direção explicitamente, em vez de depender de um rótulo de interface ou de um marcador de status retornado.

**Parâmetros**

| Nome | Localização | Obrigatório | Tipo/padrão | Usar e ID de origem |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | String | ID de postagem de `GET /boards/{id}/posts`, `GET /posts` ou uma resposta de criação de postagem `data.id`. |
| ação | Consulta | Não; enviar explicitamente | String; UP padrão | Permitido: UP, DOWN. As marcas de referência necessárias, mas a omissão aplica UP. |

**Solicitação**

```http
POST https://learningmanager.adobe.com/primeapi/v2/posts/93101/vote?action=UP
```

**Corpo da Solicitação**

**Nenhum corpo.** Use os parâmetros de caminho e consulta mostrados.

**Resposta**

200 OK sem corpo de resposta, não um recurso de postagem.

```http
HTTP/1.1 200 OK
```

**Paginação, Classificação e Inclusão**

| Recurso | Suporte |
| --- | --- |
| Paginação | Não aplicável. |
| Classificação | Não aplicável. |
| Inclusão do aluno | Não publicado ou consumido para esta operação. |
| Inclusão do administrador | Não disponível; a operação não está disponível no contexto do administrador. |

**Erros e Próximas Etapas**

| HTTP | Título da Resposta | Condição / Detalhe | Solução de problemas |
| --- | --- | --- | --- |
| 401 | Acesso não autorizado | Verifique a autorização do aluno e o acesso permitido. | [Etapas ordenadas](#error-auth) |
| 400 | Tipo de campo incorreto | Um valor de ação sem suporte. | [Etapas ordenadas](#error-query-values) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos / O objeto não existe | A publicação ativa ou o quadro principal não está disponível. | [Etapas ordenadas](#error-post-access) |
| 401 | Acesso não autorizado | O quadro principal não está disponível para este chamador. | [Etapas ordenadas](#error-post-access) |
| 400 | Tipos de mídia não compatíveis | Corrigir Aceitação e, para gravações JSON, Tipo de Conteúdo. | [Etapas ordenadas](#error-media) |

**Confirmar o Resultado**

`GET /posts/93101` e inspecione os contadores e as informações de voto retornados. A atividade de outros alunos também pode afetar os contadores, portanto eles não são uma ID de transação de solicitação.

**Observações de Uso**

- Sem corpo. Escrever atributos upVote, downVote ou myVoteStatus não é esta ação.
- Um voto de UP/DOWN na publicação é diferente de uma seleção com opção de pesquisa.
- Use action=UP ou action=DOWN explicitamente.

<a id="endpoint-30"></a>

### Ponto de Extremidade 30

**DELETE /posts/{id}/voto**

Remova a ação de voto UP ou DOWN selecionada do chamador na publicação.

**Acesso e Taxa**

| Item | Requisito |
| --- | --- |
| Contexto do aluno | Disponível com `learner:read`, `learner:write` |
| Contexto do administrador | Não disponível. As concessões OAuth do administrador não autorizam esta operação. |
| Taxa publicada | 15 solicitações por minuto |

**Antes de Telefonar**

Use o ID da publicação de destino e a direção que o chamador pretende remover. Verifique o estado atual primeiro ao reconciliar uma solicitação anterior incerta.

**Parâmetros**

| Nome | Localização | Obrigatório | Tipo/padrão | Usar e ID de origem |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | String | ID de postagem de `GET /boards/{id}/posts`, `GET /posts` ou uma resposta de criação de postagem `data.id`. |
| ação | Consulta | Não; enviar explicitamente | String; UP padrão | Permitido: UP, DOWN. Use a direção desejada para a remoção. |

**Solicitação**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/posts/93101/vote?action=UP
```

**Corpo da Solicitação**

**Nenhum corpo.** Use os parâmetros de caminho e consulta mostrados.

**Resposta**

200 OK sem corpo de resposta.

```http
HTTP/1.1 200 OK
```

**Paginação, Classificação e Inclusão**

| Recurso | Suporte |
| --- | --- |
| Paginação | Não aplicável. |
| Classificação | Não aplicável. |
| Inclusão do aluno | Não publicado ou consumido para esta operação. |
| Inclusão do administrador | Não disponível; a operação não está disponível no contexto do administrador. |

**Erros e Próximas Etapas**

| HTTP | Título da Resposta | Condição / Detalhe | Solução de problemas |
| --- | --- | --- | --- |
| 401 | Acesso não autorizado | Verifique a autorização do aluno e o acesso permitido. | [Etapas ordenadas](#error-auth) |
| 400 | Falha na exclusão. Verificar entradas. | O post ainda não foi votado quando nenhum voto gravado foi encontrado pelo cheque de remoção. | [Etapas ordenadas](#error-no-vote) |
| 400 | Tipo de campo incorreto | Um valor de ação sem suporte. | [Etapas ordenadas](#error-query-values) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos / O objeto não existe | Publicação ativa ou quadro principal indisponível. | [Etapas ordenadas](#error-post-access) |
| 401 | Acesso não autorizado | A placa ou remoção não está disponível para este chamador. | [Etapas ordenadas](#error-post-access) |
| 400 | Tipos de mídia não compatíveis | Corrigir Aceitação e, para gravações JSON, Tipo de Conteúdo. | [Etapas ordenadas](#error-media) |

**Confirmar o Resultado**

`GET /posts/93101` com o mesmo contexto de aluno e reconcilie suas informações de voto retornadas. Não assuma que o chamador pode remover um voto apenas porque outro aluno votou.

**Observações de Uso**

- Isso remove uma ação de voto, não a postagem.
- Nenhum corpo é devolvido. Não analise a resposta de postagem anunciada da referência para esta ação.
- A ação omitida aplica UP; envie a direção desejada explicitamente.

<a id="comment"></a>

## APIs de comentários

Leia e crie comentários em uma publicação, atualize o conteúdo de sua propriedade e use o contexto do proprietário da publicação de pergunta para obter um marcador de resposta correta. Um ID de comentário vem da lista de comentários da postagem, não de sua lista de respostas.

<a id="endpoint-31"></a>

### Ponto de Extremidade 31

**GET/{id}/comentários**

Liste comentários na postagem selecionada com os filtros de estado e data compatíveis.

**Acesso e Taxa**

| Item | Requisito |
| --- | --- |
| Contexto do aluno | Disponível com `learner:read` |
| Contexto do administrador | Não disponível. As concessões OAuth do administrador não autorizam esta operação. |
| Taxa publicada | 15 solicitações por minuto |

**Antes de Telefonar**

Obtenha a ID da publicação de `GET /posts` ou `GET /boards/{id}/posts`. Use o contexto do aluno pretendido e mantenha o vínculo do quadro da publicação.

**Parâmetros**

| Nome | Localização | Obrigatório | Tipo/padrão | Usar e ID de origem |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | String | ID da publicação pai de `GET /posts` ou `GET /boards/{id}/posts`. |
| incluir | Consulta | Não | String | Caminhos de comentários relacionados, como parent e createdBy. |
| página[deslocamento] | Consulta | Não | Inteiro; padrão 0 | Número de registros a ignorar. Use um valor não negativo. |
| página[limite] | Consulta | Não | Inteiro; padrão 10 | Máximo normal 10, com ou sem inclusão. Use um tamanho de página positivo. |
| classificar | Consulta | Não | String; padrão -dateUpdated | Permitido: dateCreated, dateUpdated, -dateCreated, -dateUpdated. |
| ids | Consulta | Não | IDs de comentário separados por vírgula; máx. 10 | IDs de comentário retornadas para esta postagem; restrições de conta e pai permanecem. |
| filter.state | Consulta | Não | String | Permitido: ATIVO, EXCLUÍDO. Enviar ATIVE explicitamente para uma exibição de comentário ativo. |

**Solicitação**

```http
GET https://learningmanager.adobe.com/primeapi/v2/posts/93101/comments?page[offset]=0&page[limit]=10&sort=-dateUpdated&filter.state=ACTIVE
```

**Corpo da Solicitação**

**Nenhum corpo.** Use os parâmetros de caminho e consulta mostrados.

**Resposta**

200 OK com recursos de comentários. Forma abreviada:

```json
{
  "data": [
    {
      "id": "112101",
      "type": "comment",
      "attributes": {
        "text": "Check the board audience and the learner's permitted access.",
        "richText": "Check the board audience and the learner's permitted access.",
        "state": "ACTIVE",
        "dateCreated": "2026-10-21T10:15:00.000Z",
        "dateUpdated": "2026-10-21T10:15:00.000Z",
        "replyCount": 1,
        "upVote": 2,
        "downVote": 0,
        "isPinned": "false",
        "isCorrectAnswer": false
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "93101",
            "type": "post"
          }
        }
      }
    }
  ]
}
```

**Paginação, Classificação e Inclusão**

| Recurso | Suporte |
| --- | --- |
| Paginação | Deslocamento; padrão 0/10; cap normal 10. No máximo 10 IDs de entradas de consulta. |
| Classificação | Quatro classificações de data com suporte; padrão -dateUpdated. |
| Inclusão do aluno | Publicado. Comece com o pai ou createdBy. Estenda parent.parent para o painel da postagem ou parent.parent.createdBy para seu criador onde foi retornado. userMences é um vínculo de usuário e não uma instrução de edição. |
| Inclusão do administrador | Não disponível; a operação não está disponível no contexto do administrador. |

**Erros e Próximas Etapas**

| HTTP | Título da Resposta | Condição / Detalhe | Solução de problemas |
| --- | --- | --- | --- |
| 401 | Acesso não autorizado | Verifique a autorização do aluno e o acesso permitido. | [Etapas ordenadas](#error-auth) |
| 400 | Limite de páginas excedido | O máximo normal de páginas é 10. | [Etapas ordenadas](#error-page) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos | Corrija valores de página negativos e valores de consulta inválidos. | [Etapas ordenadas](#error-format) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos / O objeto não existe | A publicação ou o quadro principal não está disponível. | [Etapas ordenadas](#error-comment-access) |
| 401 | Acesso não autorizado | A PostId fornecida não está acessível ao usuário. | [Etapas ordenadas](#error-comment-access) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos | Mais de 10 entradas de ID de consulta. | [Etapas ordenadas](#error-ids) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos | Caminho de inclusão inválido. | [Etapas ordenadas](#error-include) |
| 400 | Tipo de campo incorreto | Estado ou valor de classificação sem suporte. | [Etapas ordenadas](#error-query-values) |
| 400 | Tipos de mídia não compatíveis | Corrigir Aceitação e, para gravações JSON, Tipo de Conteúdo. | [Etapas ordenadas](#error-media) |

**Confirmar o Resultado**

Ler `data[].id` como IDs de comentário. Leia o vínculo pai da postagem e createdBy para o proprietário do comentário. Siga as páginas de deslocamento conforme necessário.

**Observações de Uso**

- Esta lista retorna recursos de comentários, não respostas. Use `GET /comments/{id}/replies` para respostas.
- Os usuários mencionados podem ser adicionados a incluídos mesmo quando a inclusão está ausente.
- Os dados de comentário ausentes ou vazios não são um sinal irrestrito para excluir o conteúdo principal armazenado em cache.

<a id="endpoint-32"></a>

### Ponto de Extremidade 32

**POST /posts/{id}/comments**

Criar um comentário na postagem ativa selecionada.

**Acesso e Taxa**

| Item | Requisito |
| --- | --- |
| Contexto do aluno | Disponível com `learner:read`, `learner:write` |
| Contexto do administrador | Não disponível. As concessões OAuth do administrador não autorizam esta operação. |
| Taxa publicada | 15 solicitações por minuto |

**Antes de Telefonar**

Usar um ID de publicação ativo retornado em um painel acessível. O token do aluno identifica o criador do comentário; substitua a ID da publicação de exemplo pelo destino real.

**Parâmetros**

| Nome | Localização | Obrigatório | Tipo/padrão | Usar e ID de origem |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | String | ID da publicação pai de `GET /posts` ou `GET /boards/{id}/posts`. |
| body | Corpo | Sim | Objeto de dados JSON | type=comment com o texto ou richText pretendidos. |

**Solicitação**

```http
POST https://learningmanager.adobe.com/primeapi/v2/posts/93101/comments
```

**Corpo da Solicitação**

Substitua os valores de exemplo pelos valores de test-account. Cole este JSON como o corpo de solicitação separado:

```json
{
  "data": {
    "type": "comment",
    "attributes": {
      "text": "Check the board audience and the learner's permitted access."
    }
  }
}
```

| Campo Corpo | Requisito |
| --- | --- |
| `data.type` | comentário. |
| `data.id` | Omitir na criação. |
| texto/richText | Envie o conteúdo desejado; richText não vazio tem precedência. |
| otherData / isPinned / commentMarker | Campos digitados opcionais. isPinned é uma cadeia de caracteres; commentMarker é um marcador de posição de cadeia de caracteres específico de contexto, não um ID pai. |
| recurso | Objeto `attributes.resource` plano opcional. Se fornecido na criação, resource.data deve ser não vazio. |
| state, dates, count, createdBy, userMences | Esses valores legíveis não são encaminhados como edições comuns de criação de conteúdo. Use o URI para o pai. |

**Resposta**

200 OK com o comentário resultante. Forma abreviada:

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "text": "Check the board audience and the learner's permitted access.",
      "richText": "Check the board audience and the learner's permitted access.",
      "state": "ACTIVE",
      "dateCreated": "2026-10-21T10:15:00.000Z",
      "dateUpdated": "2026-10-21T10:15:00.000Z",
      "replyCount": 1,
      "upVote": 2,
      "downVote": 0,
      "isPinned": "false",
      "isCorrectAnswer": false
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48214",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "93101",
          "type": "post"
        }
      }
    }
  }
}
```

**Paginação, Classificação e Inclusão**

| Recurso | Suporte |
| --- | --- |
| Paginação | Não aplicável. |
| Classificação | Não aplicável. |
| Inclusão do aluno | Não publicado ou consumido para esta operação. |
| Inclusão do administrador | Não disponível; a operação não está disponível no contexto do administrador. |

**Erros e Próximas Etapas**

| HTTP | Título da Resposta | Condição / Detalhe | Solução de problemas |
| --- | --- | --- | --- |
| 401 | Acesso não autorizado | Verifique a autorização do aluno e o acesso permitido. | [Etapas ordenadas](#error-auth) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos / O objeto não existe | A postagem ativa ou o contexto pai não está disponível. | [Etapas ordenadas](#error-comment-access) |
| 401 | Acesso não autorizado | O quadro principal não está disponível para o aluno. | [Etapas ordenadas](#error-comment-access) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos | Uma ID de criação foi fornecida. | [Etapas ordenadas](#error-content-id) |
| 400 | Tipo de campo incorreto / Objeto de dados ausente / Erro genérico. Verifique sua entrada. | Forma de corpo ou campos digitados incorretos. | [Etapas ordenadas](#error-body) |
| 400 | Campo Ausente | o campo de dados está vazio no recurso, quando um recurso é fornecido. | [Etapas ordenadas](#error-resource-data) |
| 403 | BAD_WORD_FOUND | Palavra não aceitável fornecida na solicitação. | [Etapas ordenadas](#error-profanity) |
| 400 | Tipos de mídia não compatíveis | Corrigir Aceitação e, para gravações JSON, Tipo de Conteúdo. | [Etapas ordenadas](#error-media) |
| 400 | Formato inválido fornecido para atributos/corpo. Verifique a carga de entrada | JSON malformado ou corpo de solicitação ilegível. | [Etapas ordenadas](#error-json-format) |

**Confirmar o Resultado**

Leitura retornou `data.id`, depois `GET /comments/{id}`. Verifique o texto, o vínculo da postagem principal, o vínculo do criador e o recurso pretendido, se houver.

**Observações de Uso**

- Não adicione uma ID de criação nem tente selecionar outro criador com createdBy.
- O campo de estado legível não é um controle de transição de estado publicado para este corpo de comentário.
- Essa operação não transforma o vínculo userMences em uma tag garantida ou uma ação de notificação.

<a id="endpoint-33"></a>

### Ponto de Extremidade 33

**GET /comments/{id}**

Leia um comentário e uma postagem relacionada ou informações do criador que tenham suporte.

**Acesso e Taxa**

| Item | Requisito |
| --- | --- |
| Contexto do aluno | Disponível com `learner:read` |
| Contexto do administrador | Não disponível. As concessões OAuth do administrador não autorizam esta operação. |
| Taxa publicada | 15 solicitações por minuto |

**Antes de Telefonar**

Use uma ID de comentário de `GET /posts/{id}/comments` ou uma resposta de criação de comentário. Use o token do aluno do chamador pretendido.

**Parâmetros**

| Nome | Localização | Obrigatório | Tipo/padrão | Usar e ID de origem |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | String | ID de comentário de `GET /posts/{id}/comments` ou sua resposta de criação `data.id`. |
| incluir | Consulta | Não | String | Inicie com o pai ou createdBy e estenda as relações com suporte. |

**Solicitação**

```http
GET https://learningmanager.adobe.com/primeapi/v2/comments/112101
```

**Corpo da Solicitação**

**Nenhum corpo.** Use os parâmetros de caminho e consulta mostrados.

**Resposta**

200 OK com um recurso de comentário. Forma abreviada:

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "text": "Check the board audience and the learner's permitted access.",
      "richText": "Check the board audience and the learner's permitted access.",
      "state": "ACTIVE",
      "dateCreated": "2026-10-21T10:15:00.000Z",
      "dateUpdated": "2026-10-21T10:15:00.000Z",
      "replyCount": 1,
      "upVote": 2,
      "downVote": 0,
      "isPinned": "false",
      "isCorrectAnswer": false
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48214",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "93101",
          "type": "post"
        }
      }
    }
  }
}
```

**Paginação, Classificação e Inclusão**

| Recurso | Suporte |
| --- | --- |
| Paginação | Não aplicável. |
| Classificação | Não aplicável. |
| Inclusão do aluno | Publicado. Comece com o pai ou createdBy. Estenda parent.parent para o painel da postagem ou parent.parent.createdBy para seu criador onde foi retornado. userMences é um vínculo de usuário e não uma instrução de edição. |
| Inclusão do administrador | Não disponível; a operação não está disponível no contexto do administrador. |

**Erros e Próximas Etapas**

| HTTP | Título da Resposta | Condição / Detalhe | Solução de problemas |
| --- | --- | --- | --- |
| 401 | Acesso não autorizado | Verifique a autorização do aluno e o acesso permitido. | [Etapas ordenadas](#error-auth) |
| 401 | Acesso não autorizado | A CommentId fornecida não está acessível ao usuário. | [Etapas ordenadas](#error-comment-access) |
| 400 | O objeto não existe | Um resultado de comentário ou um resultado relacionado solicitado está indisponível. | [Etapas ordenadas](#error-object) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos | Caminho de inclusão inválido. | [Etapas ordenadas](#error-include) |
| 400 | Tipos de mídia não compatíveis | Corrigir Aceitação e, para gravações JSON, Tipo de Conteúdo. | [Etapas ordenadas](#error-media) |

**Confirmar o Resultado**

Leia `data.id`, `attributes.text`/richText, isCorrectAnswer e a ligação da postagem pai. Ler campos de recursos inseridos em `attributes.resource`, não em `relationships.resource`.

**Observações de Uso**

- Um proprietário de comentário é o usuário criadoPor vinculado. O proprietário da publicação de pergunta é uma verificação de propriedade diferente para marcação de resposta.
- Os usuários mencionados podem ser retornados em incluídos mesmo em uma chamada de detalhes limpa.

<a id="endpoint-34"></a>

### Ponto de Extremidade 34

**PATCH /comments/{id}**

Edite o conteúdo do comentário como seu proprietário ou altere um marcador de resposta correta como o proprietário da publicação de perguntas.

**Acesso e Taxa**

| Item | Requisito |
| --- | --- |
| Contexto do aluno | Disponível com `learner:read`, `learner:write` |
| Contexto do administrador | Não disponível. As concessões OAuth do administrador não autorizam esta operação. |
| Taxa publicada | 15 solicitações por minuto |

**Antes de Telefonar**

Para o exemplo do conteúdo principal, use o token do aluno do proprietário do comentário. Leia o comentário e use seu `data.id` no caminho e no corpo. Para marcar a resposta, use o exemplo do proprietário da pergunta separado abaixo.

**Parâmetros**

| Nome | Localização | Obrigatório | Tipo/padrão | Usar e ID de origem |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | String | ID de comentário de `GET /posts/{id}/comments` ou sua resposta de criação `data.id`. |
| body | Corpo | Sim | Objeto de dados JSON | type=comment; id correspondente; campos de conteúdo suportados ou uma alteração no marcador de resposta. |

**Solicitação**

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/comments/112101
```

**Corpo da Solicitação**

Substitua os valores de exemplo pelos valores de test-account. Cole este JSON como o corpo de solicitação separado:

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "text": "Check the board audience, caller access, and the actual parent ID."
    }
  }
}
```

| Campo Corpo | Requisito |
| --- | --- |
| `data.id` / `data.type` | Correspondência de ID de comentário e type=comment. |
| texto/richText | As edições de conteúdo exigem o proprietário do comentário. RichText não vazio tem precedência. |
| isCorrectAnswer | Booleano. Para alterá-la, é necessário o proprietário de uma publicação de PERGUNTA principal. |
| isPinned / otherData / commentMarker | Campos de conteúdo digitado opcionais onde usados; isPinned é uma cadeia de caracteres. |
| recurso | Use apenas a substituição de recurso pretendida. Leia o conteúdo atual primeiro; uma substituição vazia não deve ser enviada acidentalmente. |
| estado, contagens, datas, createdBy, userMences | Não encaminhado como edições comuns. Um proprietário de publicação que não é o proprietário do comentário não adquire permissão de edição de conteúdo por meio da marcação de resposta. |

**Resposta**

200 OK com o comentário resultante. Forma abreviada de edição de conteúdo:

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "text": "Check the board audience, caller access, and the actual parent ID.",
      "richText": "Check the board audience, caller access, and the actual parent ID.",
      "state": "ACTIVE",
      "dateCreated": "2026-10-21T10:15:00.000Z",
      "dateUpdated": "2026-10-21T10:15:00.000Z",
      "replyCount": 1,
      "upVote": 2,
      "downVote": 0,
      "isPinned": "false",
      "isCorrectAnswer": false
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48214",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "93101",
          "type": "post"
        }
      }
    }
  }
}
```

**Paginação, Classificação e Inclusão**

| Recurso | Suporte |
| --- | --- |
| Paginação | Não aplicável. |
| Classificação | Não aplicável. |
| Inclusão do aluno | Não publicado ou consumido para esta operação. |
| Inclusão do administrador | Não disponível; a operação não está disponível no contexto do administrador. |

**Erros e Próximas Etapas**

| HTTP | Título da Resposta | Condição / Detalhe | Solução de problemas |
| --- | --- | --- | --- |
| 401 | Acesso não autorizado | Verifique a autorização do aluno e o acesso permitido. | [Etapas ordenadas](#error-auth) |
| 400 | Campo ausente/valor de campo incorreto | Incompatibilidade de ID de corpo ou ID ausente na carga de solicitação. | [Etapas ordenadas](#error-content-id) |
| 401 | Acesso não autorizado | O chamador não tem propriedade de conteúdo ou marcador de resposta. | [Etapas ordenadas](#error-answer) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos | A publicação não é do tipo QUESTION para uma solicitação de marcador de resposta. | [Etapas ordenadas](#error-answer) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos / O objeto não existe | O comentário ativo ou o contexto pai não está disponível. | [Etapas ordenadas](#error-comment-access) |
| 400 | Tipo de campo incorreto | Campo de corpo digitado incorreto. | [Etapas ordenadas](#error-body) |
| 403 | BAD_WORD_FOUND | Palavra não aceitável fornecida na solicitação. | [Etapas ordenadas](#error-profanity) |
| 400 | Tipos de mídia não compatíveis | Corrigir Aceitação e, para gravações JSON, Tipo de Conteúdo. | [Etapas ordenadas](#error-media) |
| 400 | Formato inválido fornecido para atributos/corpo. Verifique a carga de entrada | JSON malformado ou corpo de solicitação ilegível. | [Etapas ordenadas](#error-json-format) |

**Confirmar o Resultado**

`GET /comments/112101` e compare o conteúdo solicitado ou isCorrectAnswer. Para alterações de resposta, também GET a publicação principal e inspecione isAnswered. Confirme o atributo que realmente pertence à operação permitida deste chamador.

**Observações de Uso**

- Um proprietário de publicação de pergunta que não é o proprietário do comentário pode alterar o marcador de resposta, mas outros atributos de comentário não são edições de conteúdo nesse contexto.
- A alteração do estado para DELETED por meio deste corpo não é exclusão; use `DELETE /comments/{id}`.
- Uma substituição de recurso pode afetar o anexo anterior. Envie valores deliberados e leia o resultado novamente.

#### Marcar uma resposta de pergunta

Este corpo separado usa o **token de aluno do proprietário da publicação de perguntas** com `learner:read` e `learner:write`. A postagem deve ter postingType=QUESTION e 112101 deve ser um comentário retornado por `GET /posts/93101/comments`. O proprietário do comentário pode ser um aluno diferente.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/comments/112101
```

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "isCorrectAnswer": true
    }
  }
}
```

Use falso em vez de verdadeiro para desmarcar a resposta. Se o proprietário da publicação não for o proprietário do comentário, outros campos de comentário não se tornarão edições de conteúdo. Confirme se o comentário retornado éCorrectAnswer e se a postagem éRespondida por meio de seus GETs suportados.

<a id="endpoint-35"></a>

### Ponto de Extremidade 35

**DELETE /comments/{id}**

Exclua o comentário selecionado por meio de sua ação de exclusão suportada.

**Acesso e Taxa**

| Item | Requisito |
| --- | --- |
| Contexto do aluno | Disponível com `learner:read`, `learner:write` |
| Contexto do administrador | Não disponível. As concessões OAuth do administrador não autorizam esta operação. |
| Taxa publicada | 15 solicitações por minuto |

**Antes de Telefonar**

Leia o comentário e mantenha a ID do comentário retornado, a ID da publicação principal e o conteúdo pretendido antes de uma exclusão de conta de teste permitida.

**Parâmetros**

| Nome | Localização | Obrigatório | Tipo/padrão | Usar e ID de origem |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | String | ID de comentário de `GET /posts/{id}/comments` ou sua resposta de criação `data.id`. |

**Solicitação**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/comments/112101
```

**Corpo da Solicitação**

**Nenhum corpo.** Use os parâmetros de caminho e consulta mostrados.

**Resposta**

204 Sem conteúdo sem comentário Corpo JSON.

```http
HTTP/1.1 204 No Content
```

**Paginação, Classificação e Inclusão**

| Recurso | Suporte |
| --- | --- |
| Paginação | Não aplicável. |
| Classificação | Não aplicável. |
| Inclusão do aluno | Não publicado ou consumido para esta operação. |
| Inclusão do administrador | Não disponível; a operação não está disponível no contexto do administrador. |

**Erros e Próximas Etapas**

| HTTP | Título da Resposta | Condição / Detalhe | Solução de problemas |
| --- | --- | --- | --- |
| 401 | Acesso não autorizado | Verifique a autorização do aluno e o acesso permitido. | [Etapas ordenadas](#error-auth) |
| 400 | O objeto não existe | A ID do comentário não está disponível neste contexto de conta/tipo. | [Etapas ordenadas](#error-object) |
| 400 | Falha na exclusão. Verificar entradas. | comentário não encontrado :: `<commentId>`, incluindo um destino já excluído. | [Etapas ordenadas](#error-delete) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos / O objeto não existe | O comentário ativo, a publicação ou o contexto do painel não está disponível. | [Etapas ordenadas](#error-comment-access) |
| 400 | Tipos de mídia não compatíveis | Corrigir Aceitação e, para gravações JSON, Tipo de Conteúdo. | [Etapas ordenadas](#error-media) |

**Confirmar o Resultado**

Use um detalhe de comentário autorizado separadamente ou uma leitura da lista de comentários principal para reconciliar o estado. Por exemplo, use `GET /posts/93101/comments?ids=112101&filter.state=DELETED` onde permitido e inspecione `attributes.state` retornado.

**Observações de Uso**

- A resposta de sucesso real é 204, não a resposta de comentário genérica de 200 da referência.
- Não inferir a exclusão apenas de um erro de função/acesso. A exclusão e a remoção de votos são ações separadas.

<a id="endpoint-36"></a>

### Ponto de Extremidade 36

**POST /comments/{id}/reportAbuse**

Relate o comentário selecionado com uma razão explicativa.

**Acesso e Taxa**

| Item | Requisito |
| --- | --- |
| Contexto do aluno | Disponível com `learner:read`, `learner:write` |
| Contexto do administrador | Não disponível. As concessões OAuth do administrador não autorizam esta operação. |
| Taxa publicada | 15 solicitações por minuto |

**Antes de Telefonar**

Usar uma ID de comentário retornada pela lista de comentários da postagem selecionada. Confirme o comentário pretendido e o contexto pai ativo antes de denunciar.

**Parâmetros**

| Nome | Localização | Obrigatório | Tipo/padrão | Usar e ID de origem |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | String | ID de comentário de `GET /posts/{id}/comments` ou sua resposta de criação `data.id`. |
| body | Corpo | Sim | Objeto de dados JSON | type=reportAbuse com uma cadeia de caracteres de motivo explicativo. |

**Solicitação**

```http
POST https://learningmanager.adobe.com/primeapi/v2/comments/112101/reportAbuse
```

**Corpo da Solicitação**

Substitua os valores de exemplo pelos valores de test-account. Cole este JSON como o corpo de solicitação separado:

```json
{
  "data": {
    "type": "reportAbuse",
    "attributes": {
      "reason": "The comment is not relevant to the question."
    }
  }
}
```

| Campo Corpo | Requisito |
| --- | --- |
| `data.type` | reportAbuse. |
| `data.attributes.reason` | O motivo do relatório pretendido como uma sequência de caracteres. |
| `data.id` | Não construa uma ID de relatório; o URI identifica o destino. |

**Resposta**

201 Criado sem corpo de resposta. Nenhuma ID de recurso de relatório foi retornada.

```http
HTTP/1.1 201 Created
```

**Paginação, Classificação e Inclusão**

| Recurso | Suporte |
| --- | --- |
| Paginação | Não aplicável. |
| Classificação | Não aplicável. |
| Inclusão do aluno | Não publicado ou consumido para esta operação. |
| Inclusão do administrador | Não disponível; a operação não está disponível no contexto do administrador. |

**Erros e Próximas Etapas**

| HTTP | Título da Resposta | Condição / Detalhe | Solução de problemas |
| --- | --- | --- | --- |
| 401 | Acesso não autorizado | Verifique a autorização do aluno e o acesso permitido. | [Etapas ordenadas](#error-auth) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos / O objeto não existe | O comentário ou o contexto pai ativo não está disponível. | [Etapas ordenadas](#error-comment-access) |
| 400 | Objeto de dados ausente / Tipo de campo incorreto / Erro genérico. Verifique sua entrada. | Corpo do relatório malformado. | [Etapas ordenadas](#error-body) |
| 400 | Tipos de mídia não compatíveis | Corrigir Aceitação e, para gravações JSON, Tipo de Conteúdo. | [Etapas ordenadas](#error-media) |
| 400 | Formato inválido fornecido para atributos/corpo. Verifique a carga de entrada | JSON malformado ou corpo de solicitação ilegível. | [Etapas ordenadas](#error-json-format) |

**Confirmar o Resultado**

Verifique a resposta 201 para o alvo pretendido. Use o fluxo de trabalho de moderação de aprendizado social apropriado para acompanhamento; este grupo não fornece uma GET de status de relatório.

**Observações de Uso**

- A resposta de sucesso é 201 sem um recurso de relatório JSON, não o modelo 200 genérico mostrado na referência da API.
- Use a ID do comentário, não a ID da publicação principal ou uma ID de resposta.

<a id="endpoint-37"></a>

### Ponto de Extremidade 37

**POST /comments/{id}/vote**

Envie o voto UP ou DOWN do aluno em um comentário ativo.

**Acesso e Taxa**

| Item | Requisito |
| --- | --- |
| Contexto do aluno | Disponível com `learner:read`, `learner:write` |
| Contexto do administrador | Não disponível. As concessões OAuth do administrador não autorizam esta operação. |
| Taxa publicada | 15 solicitações por minuto |

**Antes de Telefonar**

Leia o comentário de destino e confirme o contexto ativo pretendido da publicação/do painel. Use a ID de comentário e envie a direção do voto explicitamente.

**Parâmetros**

| Nome | Localização | Obrigatório | Tipo/padrão | Usar e ID de origem |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | String | ID de comentário de `GET /posts/{id}/comments` ou sua resposta de criação `data.id`. |
| ação | Consulta | Não; enviar explicitamente | String; UP padrão | Valores permitidos: UP, DOWN. Omissão aplica UP. |

**Solicitação**

```http
POST https://learningmanager.adobe.com/primeapi/v2/comments/112101/vote?action=UP
```

**Corpo da Solicitação**

**Nenhum corpo.** Use os parâmetros de caminho e consulta mostrados.

**Resposta**

200 OK sem corpo de resposta, não é um recurso de comentário retornado.

```http
HTTP/1.1 200 OK
```

**Paginação, Classificação e Inclusão**

| Recurso | Suporte |
| --- | --- |
| Paginação | Não aplicável. |
| Classificação | Não aplicável. |
| Inclusão do aluno | Não publicado ou consumido para esta operação. |
| Inclusão do administrador | Não disponível; a operação não está disponível no contexto do administrador. |

**Erros e Próximas Etapas**

| HTTP | Título da Resposta | Condição / Detalhe | Solução de problemas |
| --- | --- | --- | --- |
| 401 | Acesso não autorizado | Verifique a autorização do aluno e o acesso permitido. | [Etapas ordenadas](#error-auth) |
| 400 | Tipo de campo incorreto | Valor de ação sem suporte. | [Etapas ordenadas](#error-query-values) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos / O objeto não existe | Comentário ativo ou contexto pai indisponível. | [Etapas ordenadas](#error-comment-access) |
| 400 | Tipos de mídia não compatíveis | Corrigir Aceitação e, para gravações JSON, Tipo de Conteúdo. | [Etapas ordenadas](#error-media) |

**Confirmar o Resultado**

`GET /comments/112101` com o mesmo contexto de aluno e reconciliar os contadores e as informações de voto retornadas. Não use os contadores como uma ID de solicitação.

**Observações de Uso**

- Sem corpo. os campos de resposta upVote, downVote e myVoteStatus não são comandos de entrada de voto.
- Envia explicitamente a ação pretendida; não depende da combinação requerida/padrão da referência.

<a id="endpoint-38"></a>

### Ponto de Extremidade 38

**DELETE /comments/{id}/vote**

Remova do comentário a ação de voto UP ou DOWN pretendida pelo chamador.

**Acesso e Taxa**

| Item | Requisito |
| --- | --- |
| Contexto do aluno | Disponível com `learner:read`, `learner:write` |
| Contexto do administrador | Não disponível. As concessões OAuth do administrador não autorizam esta operação. |
| Taxa publicada | 15 solicitações por minuto |

**Antes de Telefonar**

Leia o comentário de destino e concilie a direção que este aluno pretende remover. Não inferir a ação do chamador a partir do voto de outro aluno.

**Parâmetros**

| Nome | Localização | Obrigatório | Tipo/padrão | Usar e ID de origem |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | String | ID de comentário de `GET /posts/{id}/comments` ou sua resposta de criação `data.id`. |
| ação | Consulta | Não; enviar explicitamente | String; UP padrão | Valores permitidos: UP, DOWN. Combine com a direção de remoção pretendida. |

**Solicitação**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/comments/112101/vote?action=UP
```

**Corpo da Solicitação**

**Nenhum corpo.** Use os parâmetros de caminho e consulta mostrados.

**Resposta**

200 OK sem corpo de resposta.

```http
HTTP/1.1 200 OK
```

**Paginação, Classificação e Inclusão**

| Recurso | Suporte |
| --- | --- |
| Paginação | Não aplicável. |
| Classificação | Não aplicável. |
| Inclusão do aluno | Não publicado ou consumido para esta operação. |
| Inclusão do administrador | Não disponível; a operação não está disponível no contexto do administrador. |

**Erros e Próximas Etapas**

| HTTP | Título da Resposta | Condição / Detalhe | Solução de problemas |
| --- | --- | --- | --- |
| 401 | Acesso não autorizado | Verifique a autorização do aluno e o acesso permitido. | [Etapas ordenadas](#error-auth) |
| 400 | Falha na exclusão. Verificar entradas. | o comentário ainda não foi votado quando nenhum voto gravado foi encontrado pelo cheque de remoção. | [Etapas ordenadas](#error-no-vote) |
| 400 | Tipo de campo incorreto | Valor de ação sem suporte. | [Etapas ordenadas](#error-query-values) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos / O objeto não existe | Comentário ativo ou contexto pai indisponível. | [Etapas ordenadas](#error-comment-access) |
| 400 | Tipos de mídia não compatíveis | Corrigir Aceitação e, para gravações JSON, Tipo de Conteúdo. | [Etapas ordenadas](#error-media) |

**Confirmar o Resultado**

`GET /comments/112101` com o mesmo contexto de aluno e reconciliar as informações de voto retornadas. Mantenha o comentário em si; essa ação não o exclui.

**Observações de Uso**

- A ação omitida aplica UP; envie a direção desejada explicitamente.
- Não espere um corpo JSON de comentário apesar do modelo de resposta de referência anunciado.

<a id="reply"></a>

## APIs de resposta

Continuar um encadeamento de comentários usando as IDs de resposta retornadas pela lista de respostas desse comentário. As edições de conteúdo de resposta exigem o proprietário da resposta; um comentário ou proprietário da postagem não é automaticamente o proprietário da resposta.

<a id="endpoint-39"></a>

### Ponto de Extremidade 39

**GET /comments/{id}/replies**

Liste as respostas no comentário selecionado com os filtros de estado e data compatíveis.

**Acesso e Taxa**

| Item | Requisito |
| --- | --- |
| Contexto do aluno | Disponível com `learner:read` |
| Contexto do administrador | Não disponível. As concessões OAuth do administrador não autorizam esta operação. |
| Taxa publicada | 15 solicitações por minuto |

**Antes de Telefonar**

Obtenha a ID de comentário de `GET /posts/{id}/comments` e use o contexto do aluno para ler o thread.

**Parâmetros**

| Nome | Localização | Obrigatório | Tipo/padrão | Usar e ID de origem |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | String | ID de comentário pai de `GET /posts/{id}/comments`; não é uma ID de resposta. |
| incluir | Consulta | Não | String | Caminhos relacionados, como parent e createdBy. |
| página[deslocamento] | Consulta | Não | Inteiro; padrão 0 | Número de registros a ignorar. Use um valor não negativo. |
| página[limite] | Consulta | Não | Inteiro; padrão 10 | Máximo normal 10, com ou sem inclusão. Use um tamanho de página positivo. |
| classificar | Consulta | Não | String; padrão -dateUpdated | Permitido: dateCreated, dateUpdated, -dateCreated, -dateUpdated. |
| ids | Consulta | Não | IDs de resposta separados por vírgula; máx. 10 | IDs de resposta retornadas para este comentário; restrições de conta e pai permanecem. |
| filter.state | Consulta | Não | String | Permitido: ATIVO, EXCLUÍDO. Use ATIVO para a exibição de resposta ativa pretendida. |

**Solicitação**

```http
GET https://learningmanager.adobe.com/primeapi/v2/comments/112101/replies?page[offset]=0&page[limit]=10&sort=-dateUpdated&filter.state=ACTIVE
```

**Corpo da Solicitação**

**Nenhum corpo.** Use os parâmetros de caminho e consulta mostrados.

**Resposta**

200 OK com recursos de resposta. Forma abreviada:

```json
{
  "data": [
    {
      "id": "121101",
      "type": "reply",
      "attributes": {
        "text": "Use the returned board ID and the intended learner context.",
        "richText": "Use the returned board ID and the intended learner context.",
        "state": "ACTIVE",
        "dateCreated": "2026-10-21T10:30:00.000Z",
        "dateUpdated": "2026-10-21T10:30:00.000Z",
        "upVote": 1,
        "downVote": 0,
        "isPinned": "false"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48215",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "112101",
            "type": "comment"
          }
        }
      }
    }
  ]
}
```

**Paginação, Classificação e Inclusão**

| Recurso | Suporte |
| --- | --- |
| Paginação | Deslocamento; padrão 0/10; cap normal 10. No máximo 10 IDs de entradas de consulta. |
| Classificação | Quatro classificações de data com suporte; padrão -dateUpdated. |
| Inclusão do aluno | Publicado. Comece com o pai ou createdBy. Estenda parent.parent para a postagem e parent.parent.parent para o painel. Resolva cada relação retornada por seu tipo e ID. |
| Inclusão do administrador | Não disponível; a operação não está disponível no contexto do administrador. |

**Erros e Próximas Etapas**

| HTTP | Título da Resposta | Condição / Detalhe | Solução de problemas |
| --- | --- | --- | --- |
| 401 | Acesso não autorizado | Verifique a autorização do aluno e o acesso permitido. | [Etapas ordenadas](#error-auth) |
| 400 | Limite de páginas excedido | O máximo normal de páginas é 10. | [Etapas ordenadas](#error-page) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos | Corrija valores de página negativos e valores de consulta inválidos. | [Etapas ordenadas](#error-format) |
| 401 | Acesso não autorizado | O contexto do comentário/quadro não é acessível ao chamador. | [Etapas ordenadas](#error-reply-access) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos | Mais de 10 entradas de ID de consulta. | [Etapas ordenadas](#error-ids) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos | Caminho de inclusão inválido. | [Etapas ordenadas](#error-include) |
| 400 | Tipo de campo incorreto | Estado ou valor de classificação sem suporte. | [Etapas ordenadas](#error-query-values) |
| 400 | Tipos de mídia não compatíveis | Corrigir Aceitação e, para gravações JSON, Tipo de Conteúdo. | [Etapas ordenadas](#error-media) |

**Confirmar o Resultado**

Ler `data[].id` como IDs de resposta. Leia o `relationships.parent.data` de cada resposta para o respectivo comentário pai e, em seguida, use o vínculo pai desse comentário para a postagem.

**Observações de Uso**

- Esta lista retorna respostas, não os comentários de nível superior da postagem selecionada.
- Os usuários mencionados podem aparecer em incluído sem uma consulta inclusão explícita.
- Uma página vazia não é um sinal universal de exclusão principal.

<a id="endpoint-40"></a>

### Ponto de Extremidade 40

**POST /comments/{id}/replies**

Criar uma resposta para o comentário ativo selecionado.

**Acesso e Taxa**

| Item | Requisito |
| --- | --- |
| Contexto do aluno | Disponível com `learner:read`, `learner:write` |
| Contexto do administrador | Não disponível. As concessões OAuth do administrador não autorizam esta operação. |
| Taxa publicada | 15 solicitações por minuto |

**Antes de Telefonar**

Use uma ID de comentário da lista de comentários da postagem selecionada. Verifique o comentário ativo e o contexto da postagem/quadro disponível. O token do aluno identifica o criador da resposta.

**Parâmetros**

| Nome | Localização | Obrigatório | Tipo/padrão | Usar e ID de origem |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | String | ID do comentário principal de `GET /posts/{id}/comments`. |
| body | Corpo | Sim | Objeto de dados JSON | type=responda com o texto ou richText pretendido. |

**Solicitação**

```http
POST https://learningmanager.adobe.com/primeapi/v2/comments/112101/replies
```

**Corpo da Solicitação**

Substitua os valores de exemplo pelos valores de test-account. Cole este JSON como o corpo de solicitação separado:

```json
{
  "data": {
    "type": "reply",
    "attributes": {
      "text": "Use the returned board ID and the intended learner context."
    }
  }
}
```

| Campo Corpo | Requisito |
| --- | --- |
| `data.type` | resposta. |
| `data.id` | Omitir na criação. |
| texto/richText | Enviar o conteúdo de resposta desejado; richText não vazio tem precedência. |
| otherData / isPinned | Campos digitados opcionais. isPinned é uma cadeia de caracteres, não um booliano JSON. |
| recurso | Objeto `attributes.resource` simples opcional; resource.data deve ser não vazio quando fornecido na criação. |
| estado, contagens, datas, createdBy, userMences | Valores legíveis não são encaminhados como edições normais de criação de respostas. O URI seleciona o comentário principal. |

**Resposta**

200 OK com a resposta resultante. Forma abreviada:

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned board ID and the intended learner context.",
      "richText": "Use the returned board ID and the intended learner context.",
      "state": "ACTIVE",
      "dateCreated": "2026-10-21T10:30:00.000Z",
      "dateUpdated": "2026-10-21T10:30:00.000Z",
      "upVote": 1,
      "downVote": 0,
      "isPinned": "false"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48215",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "112101",
          "type": "comment"
        }
      }
    }
  }
}
```

**Paginação, Classificação e Inclusão**

| Recurso | Suporte |
| --- | --- |
| Paginação | Não aplicável. |
| Classificação | Não aplicável. |
| Inclusão do aluno | Não publicado ou consumido para esta operação. |
| Inclusão do administrador | Não disponível; a operação não está disponível no contexto do administrador. |

**Erros e Próximas Etapas**

| HTTP | Título da Resposta | Condição / Detalhe | Solução de problemas |
| --- | --- | --- | --- |
| 401 | Acesso não autorizado | Verifique a autorização do aluno e o acesso permitido. | [Etapas ordenadas](#error-auth) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos / O objeto não existe | O comentário ativo ou o contexto pai não está disponível. | [Etapas ordenadas](#error-reply-access) |
| 401 | Acesso não autorizado | A placa principal não está disponível para o chamador. | [Etapas ordenadas](#error-reply-access) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos | Uma ID de criação foi fornecida. | [Etapas ordenadas](#error-content-id) |
| 400 | Tipo de campo incorreto / Objeto de dados ausente / Erro genérico. Verifique sua entrada. | Forma de corpo ou campos digitados incorretos. | [Etapas ordenadas](#error-body) |
| 400 | Campo Ausente | o campo de dados está vazio no recurso, quando um recurso é fornecido. | [Etapas ordenadas](#error-resource-data) |
| 403 | BAD_WORD_FOUND | Palavra não aceitável fornecida na solicitação. | [Etapas ordenadas](#error-profanity) |
| 400 | Tipos de mídia não compatíveis | Corrigir Aceitação e, para gravações JSON, Tipo de Conteúdo. | [Etapas ordenadas](#error-media) |
| 400 | Formato inválido fornecido para atributos/corpo. Verifique a carga de entrada | JSON malformado ou corpo de solicitação ilegível. | [Etapas ordenadas](#error-json-format) |

**Confirmar o Resultado**

Leitura retornou `data.id`, depois `GET /replies/{id}`. Verifique o texto, o criador, o vínculo do comentário principal e qualquer recurso pretendido.

**Observações de Uso**

- Não forneça uma ID de resposta na criação ou use createdBy para escolher outro criador.
- Use a forma de solicitação public type=reply. O estado legível, os contadores e userMences não são controles de criação.

<a id="endpoint-41"></a>

### Ponto de Extremidade 41

**GET /replies/{id}**

Leia uma resposta e seu comentário relacionado ou contexto de criador suportado.

**Acesso e Taxa**

| Item | Requisito |
| --- | --- |
| Contexto do aluno | Disponível com `learner:read` |
| Contexto do administrador | Não disponível. As concessões OAuth do administrador não autorizam esta operação. |
| Taxa publicada | 15 solicitações por minuto |

**Antes de Telefonar**

Use uma ID de resposta de `GET /comments/{id}/replies` ou sua resposta de criação, não uma ID de comentário de nível superior.

**Parâmetros**

| Nome | Localização | Obrigatório | Tipo/padrão | Usar e ID de origem |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | String | ID de resposta de `GET /comments/{id}/replies` ou uma resposta de criação de resposta `data.id`. |
| incluir | Consulta | Não | String | Comece com parent ou createdBy e, em seguida, estenda os relacionamentos compatíveis. |

**Solicitação**

```http
GET https://learningmanager.adobe.com/primeapi/v2/replies/121101
```

**Corpo da Solicitação**

**Nenhum corpo.** Use os parâmetros de caminho e consulta mostrados.

**Resposta**

200 OK com um recurso de resposta. Forma abreviada:

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned board ID and the intended learner context.",
      "richText": "Use the returned board ID and the intended learner context.",
      "state": "ACTIVE",
      "dateCreated": "2026-10-21T10:30:00.000Z",
      "dateUpdated": "2026-10-21T10:30:00.000Z",
      "upVote": 1,
      "downVote": 0,
      "isPinned": "false"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48215",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "112101",
          "type": "comment"
        }
      }
    }
  }
}
```

**Paginação, Classificação e Inclusão**

| Recurso | Suporte |
| --- | --- |
| Paginação | Não aplicável. |
| Classificação | Não aplicável. |
| Inclusão do aluno | Publicado. Comece com o pai ou createdBy. Estenda parent.parent para a postagem e parent.parent.parent para o painel. Resolva cada relação retornada por seu tipo e ID. |
| Inclusão do administrador | Não disponível; a operação não está disponível no contexto do administrador. |

**Erros e Próximas Etapas**

| HTTP | Título da Resposta | Condição / Detalhe | Solução de problemas |
| --- | --- | --- | --- |
| 401 | Acesso não autorizado | Verifique a autorização do aluno e o acesso permitido. | [Etapas ordenadas](#error-auth) |
| 401 | Acesso não autorizado | A CommentId fornecida não está acessível para o Usuário e pode ser retornada para este contexto de resposta. | [Etapas ordenadas](#error-reply-access) |
| 400 | O objeto não existe | Um resultado de resposta ou um resultado relacionado está indisponível. | [Etapas ordenadas](#error-object) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos | Caminho de inclusão inválido. | [Etapas ordenadas](#error-include) |
| 400 | Tipos de mídia não compatíveis | Corrigir Aceitação e, para gravações JSON, Tipo de Conteúdo. | [Etapas ordenadas](#error-media) |

**Confirmar o Resultado**

Leia `data.id` como ID da resposta e `relationships.parent.data` como comentário principal. Leia `attributes.resource` diretamente, se houver; é um objeto incorporado, não um identificador de relação.

**Observações de Uso**

- O proprietário da resposta é o usuário createdBy vinculado, não necessariamente o proprietário da publicação ou do comentário.
- Os usuários mencionados podem aparecer em incluídos em uma leitura limpa.

<a id="endpoint-42"></a>

### Ponto de Extremidade 42

**PATCH /replies/{id}**

Editar conteúdo de resposta como proprietário autenticado da resposta.

**Acesso e Taxa**

| Item | Requisito |
| --- | --- |
| Contexto do aluno | Disponível com `learner:read`, `learner:write` |
| Contexto do administrador | Não disponível. As concessões OAuth do administrador não autorizam esta operação. |
| Taxa publicada | 15 solicitações por minuto |

**Antes de Telefonar**

GET a resposta atual e use o token do aluno do proprietário da resposta. Copie seu `data.id` no caminho e no corpo e envie as alterações de conteúdo desejadas.

**Parâmetros**

| Nome | Localização | Obrigatório | Tipo/padrão | Usar e ID de origem |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | String | ID de resposta de `GET /comments/{id}/replies` ou uma resposta de criação de resposta `data.id`. |
| body | Corpo | Sim | Objeto de dados JSON | type=reply com id correspondente e campos de conteúdo suportados. |

**Solicitação**

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/replies/121101
```

**Corpo da Solicitação**

Substitua os valores de exemplo pelos valores de test-account. Cole este JSON como o corpo de solicitação separado:

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned board ID, parent comment ID, and intended learner context."
    }
  }
}
```

| Campo Corpo | Requisito |
| --- | --- |
| `data.id` / `data.type` | ID de resposta correspondente e tipo público=resposta. |
| texto/richText | As edições de conteúdo exigem o proprietário da resposta. RichText não vazio tem precedência. |
| otherData / isPinned | Campos de conteúdo digitado opcionais; isPinned é uma cadeia de caracteres. |
| recurso | Apenas uma substituição deliberada de recursos. Ler o anexo/conteúdo atual antes de alterá-lo. |
| estado, contagens, datas, createdBy, userMences | Não encaminhado como edições comuns. Não use esse corpo para uma transição de ciclo de vida ou uma ação de menção garantida. |

**Resposta**

200 OK com a resposta resultante. Forma abreviada:

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned board ID, parent comment ID, and intended learner context.",
      "richText": "Use the returned board ID, parent comment ID, and intended learner context.",
      "state": "ACTIVE",
      "dateCreated": "2026-10-21T10:30:00.000Z",
      "dateUpdated": "2026-10-21T10:30:00.000Z",
      "upVote": 1,
      "downVote": 0,
      "isPinned": "false"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48215",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "112101",
          "type": "comment"
        }
      }
    }
  }
}
```

**Paginação, Classificação e Inclusão**

| Recurso | Suporte |
| --- | --- |
| Paginação | Não aplicável. |
| Classificação | Não aplicável. |
| Inclusão do aluno | Não publicado ou consumido para esta operação. |
| Inclusão do administrador | Não disponível; a operação não está disponível no contexto do administrador. |

**Erros e Próximas Etapas**

| HTTP | Título da Resposta | Condição / Detalhe | Solução de problemas |
| --- | --- | --- | --- |
| 401 | Acesso não autorizado | Verifique a autorização do aluno e o acesso permitido. | [Etapas ordenadas](#error-auth) |
| 400 | Campo ausente/valor de campo incorreto | Incompatibilidade de ID de corpo ou ID ausente na carga de solicitação. | [Etapas ordenadas](#error-content-id) |
| 401 | Acesso não autorizado | O chamador não é o proprietário da resposta. | [Etapas ordenadas](#error-reply-access) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos / O objeto não existe | A resposta ativa ou o contexto pai não está disponível. | [Etapas ordenadas](#error-reply-access) |
| 400 | Tipo de campo incorreto | Campo digitado incorreto. | [Etapas ordenadas](#error-body) |
| 403 | BAD_WORD_FOUND | Palavra não aceitável fornecida na solicitação. | [Etapas ordenadas](#error-profanity) |
| 400 | Tipos de mídia não compatíveis | Corrigir Aceitação e, para gravações JSON, Tipo de Conteúdo. | [Etapas ordenadas](#error-media) |
| 400 | Formato inválido fornecido para atributos/corpo. Verifique a carga de entrada | JSON malformado ou corpo de solicitação ilegível. | [Etapas ordenadas](#error-json-format) |

**Confirmar o Resultado**

`GET /replies/121101` com o contexto de aluno pretendido e compare o conteúdo real, o fixar e os campos de recurso solicitados. Ler valores novamente em vez de assumir que cada campo aceito foi alterado.

**Observações de Uso**

- Um proprietário da postagem, proprietário de comentário, moderador do painel ou administrador não é um substituto para o proprietário da resposta neste PATCH de conteúdo.
- Use `DELETE /replies/{id}` para exclusão; o estado neste corpo de conteúdo não é encaminhado como uma edição de ciclo de vida.
- Uma substituição de recurso vazia pode afetar o anexo anterior. Envie valores deliberados e verifique o resultado.

<a id="endpoint-43"></a>

### Ponto de Extremidade 43

**DELETE /replies/{id}**

Excluir a resposta selecionada por meio de sua ação de exclusão suportada.

**Acesso e Taxa**

| Item | Requisito |
| --- | --- |
| Contexto do aluno | Disponível com `learner:read`, `learner:write` |
| Contexto do administrador | Não disponível. As concessões OAuth do administrador não autorizam esta operação. |
| Taxa publicada | 15 solicitações por minuto |

**Antes de Telefonar**

Leia e confirme a resposta e mantenha a ID de comentário principal real de seu vínculo antes de uma exclusão de conta de teste permitida.

**Parâmetros**

| Nome | Localização | Obrigatório | Tipo/padrão | Usar e ID de origem |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | String | ID de resposta de `GET /comments/{id}/replies` ou uma resposta de criação de resposta `data.id`. |

**Solicitação**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/replies/121101
```

**Corpo da Solicitação**

**Nenhum corpo.** Use os parâmetros de caminho e consulta mostrados.

**Resposta**

204 Sem conteúdo sem resposta Corpo do JSON.

```http
HTTP/1.1 204 No Content
```

**Paginação, Classificação e Inclusão**

| Recurso | Suporte |
| --- | --- |
| Paginação | Não aplicável. |
| Classificação | Não aplicável. |
| Inclusão do aluno | Não publicado ou consumido para esta operação. |
| Inclusão do administrador | Não disponível; a operação não está disponível no contexto do administrador. |

**Erros e Próximas Etapas**

| HTTP | Título da Resposta | Condição / Detalhe | Solução de problemas |
| --- | --- | --- | --- |
| 401 | Acesso não autorizado | Verifique a autorização do aluno e o acesso permitido. | [Etapas ordenadas](#error-auth) |
| 400 | O objeto não existe | A ID da resposta não está disponível neste contexto de conta/tipo. | [Etapas ordenadas](#error-object) |
| 400 | Falha na exclusão. Verificar entradas. | resposta não encontrada: `<replyId>`, incluindo um destino já excluído. | [Etapas ordenadas](#error-delete) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos / O objeto não existe | A resposta ativa ou o contexto pai não está disponível. | [Etapas ordenadas](#error-reply-access) |
| 400 | Tipos de mídia não compatíveis | Corrigir Aceitação e, para gravações JSON, Tipo de Conteúdo. | [Etapas ordenadas](#error-media) |

**Confirmar o Resultado**

Use um detalhe de resposta autorizado separadamente ou uma leitura da lista de respostas do pai para reconciliar o estado. Por exemplo, use `GET /comments/112101/replies?ids=121101&filter.state=DELETED` onde permitido e inspecione `attributes.state` retornado.

**Observações de Uso**

- A resposta real é 204, não o modelo genérico de resposta 200 da referência.
- Não substitua a ID de comentário principal nem infera a exclusão apenas de um erro de acesso.

<a id="endpoint-44"></a>

### Ponto de Extremidade 44

**POST /replies/{id}/reportAbuse**

Relatar a resposta selecionada com um motivo explicativo.

**Acesso e Taxa**

| Item | Requisito |
| --- | --- |
| Contexto do aluno | Disponível com `learner:read`, `learner:write` |
| Contexto do administrador | Não disponível. As concessões OAuth do administrador não autorizam esta operação. |
| Taxa publicada | 15 solicitações por minuto |

**Antes de Telefonar**

Use um ID de resposta retornado pela lista de respostas do comentário selecionado. Confirme o contexto pai ativo e de destino antes de relatá-lo.

**Parâmetros**

| Nome | Localização | Obrigatório | Tipo/padrão | Usar e ID de origem |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | String | ID de resposta de `GET /comments/{id}/replies` ou uma resposta de criação de resposta `data.id`. |
| body | Corpo | Sim | Objeto de dados JSON | type=reportAbuse com uma cadeia de caracteres de motivo explicativo. |

**Solicitação**

```http
POST https://learningmanager.adobe.com/primeapi/v2/replies/121101/reportAbuse
```

**Corpo da Solicitação**

Substitua os valores de exemplo pelos valores de test-account. Cole este JSON como o corpo de solicitação separado:

```json
{
  "data": {
    "type": "reportAbuse",
    "attributes": {
      "reason": "The reply is not relevant to this discussion."
    }
  }
}
```

| Campo Corpo | Requisito |
| --- | --- |
| `data.type` | reportAbuse. |
| `data.attributes.reason` | O motivo pretendido como uma sequência de caracteres. |
| `data.id` | Não construa um identificador de relatório; o caminho seleciona a resposta de destino. |

**Resposta**

201 Criado sem corpo de resposta. Nenhuma ID de recurso de relatório foi retornada.

```http
HTTP/1.1 201 Created
```

**Paginação, Classificação e Inclusão**

| Recurso | Suporte |
| --- | --- |
| Paginação | Não aplicável. |
| Classificação | Não aplicável. |
| Inclusão do aluno | Não publicado ou consumido para esta operação. |
| Inclusão do administrador | Não disponível; a operação não está disponível no contexto do administrador. |

**Erros e Próximas Etapas**

| HTTP | Título da Resposta | Condição / Detalhe | Solução de problemas |
| --- | --- | --- | --- |
| 401 | Acesso não autorizado | Verifique a autorização do aluno e o acesso permitido. | [Etapas ordenadas](#error-auth) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos / O objeto não existe | A resposta ou o contexto pai ativo não está disponível. | [Etapas ordenadas](#error-reply-access) |
| 400 | Objeto de dados ausente / Tipo de campo incorreto / Erro genérico. Verifique sua entrada. | Corpo do relatório malformado. | [Etapas ordenadas](#error-body) |
| 400 | Tipos de mídia não compatíveis | Corrigir Aceitação e, para gravações JSON, Tipo de Conteúdo. | [Etapas ordenadas](#error-media) |
| 400 | Formato inválido fornecido para atributos/corpo. Verifique a carga de entrada | JSON malformado ou corpo de solicitação ilegível. | [Etapas ordenadas](#error-json-format) |

**Confirmar o Resultado**

Verifique o resultado de 201 para o alvo pretendido. Use o fluxo de trabalho de moderação do aprendizado social para acompanhamento; esses grupos não expõem uma GET de status de relatório para essa ação.

**Observações de Uso**

- Esta operação de corpo JSON relata uma resposta, não o comentário principal.
- Não espere o corpo do recurso de relatório anunciado pela resposta genérica 200 da referência.

<a id="endpoint-45"></a>

### Ponto de Extremidade 45

**POST /replies/{id}/vote**

Envie a ação de voto UP ou DOWN do aluno na resposta ativa selecionada.

**Acesso e Taxa**

| Item | Requisito |
| --- | --- |
| Contexto do aluno | Disponível com `learner:read`, `learner:write` |
| Contexto do administrador | Não disponível. As concessões OAuth do administrador não autorizam esta operação. |
| Taxa publicada | 15 solicitações por minuto |

**Antes de Telefonar**

Obtenha o ID de resposta da lista de respostas do comentário principal e verifique o contexto ativo pretendido. Enviar a direção explicitamente.

**Parâmetros**

| Nome | Localização | Obrigatório | Tipo/padrão | Usar e ID de origem |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | String | ID de resposta de `GET /comments/{id}/replies` ou uma resposta de criação de resposta `data.id`. |
| ação | Consulta | Não; enviar explicitamente | String; UP padrão | Valores permitidos: UP, DOWN. Omissão aplica UP. |

**Solicitação**

```http
POST https://learningmanager.adobe.com/primeapi/v2/replies/121101/vote?action=UP
```

**Corpo da Solicitação**

**Nenhum corpo.** Use os parâmetros de caminho e consulta mostrados.

**Resposta**

200 OK sem corpo de resposta, não um recurso de resposta.

```http
HTTP/1.1 200 OK
```

**Paginação, Classificação e Inclusão**

| Recurso | Suporte |
| --- | --- |
| Paginação | Não aplicável. |
| Classificação | Não aplicável. |
| Inclusão do aluno | Não publicado ou consumido para esta operação. |
| Inclusão do administrador | Não disponível; a operação não está disponível no contexto do administrador. |

**Erros e Próximas Etapas**

| HTTP | Título da Resposta | Condição / Detalhe | Solução de problemas |
| --- | --- | --- | --- |
| 401 | Acesso não autorizado | Verifique a autorização do aluno e o acesso permitido. | [Etapas ordenadas](#error-auth) |
| 400 | Tipo de campo incorreto | Valor de ação sem suporte. | [Etapas ordenadas](#error-query-values) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos / O objeto não existe | Resposta ativa ou contexto pai indisponível. | [Etapas ordenadas](#error-reply-access) |
| 400 | Tipos de mídia não compatíveis | Corrigir Aceitação e, para gravações JSON, Tipo de Conteúdo. | [Etapas ordenadas](#error-media) |

**Confirmar o Resultado**

`GET /replies/121101` com o mesmo contexto de aluno e reconciliar os contadores e as informações de voto retornadas. Os contadores retornados não são uma ID de transação de solicitação.

**Observações de Uso**

- Sem corpo. Não envie os atributos upVote, downVote ou myVoteStatus como um voto.
- Enviar ação explicitamente em vez de depender da combinação necessária/padrão da referência.

<a id="endpoint-46"></a>

### Ponto de Extremidade 46

**DELETE /replies/{id}/vote**

Remova da resposta a ação de voto UP ou DOWN pretendida pelo chamador.

**Acesso e Taxa**

| Item | Requisito |
| --- | --- |
| Contexto do aluno | Disponível com `learner:read`, `learner:write` |
| Contexto do administrador | Não disponível. As concessões OAuth do administrador não autorizam esta operação. |
| Taxa publicada | 15 solicitações por minuto |

**Antes de Telefonar**

Use a ID de resposta e a direção que o aluno pretende remover. Verificar o estado atual ao reconciliar uma solicitação anterior incerta.

**Parâmetros**

| Nome | Localização | Obrigatório | Tipo/padrão | Usar e ID de origem |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | String | ID de resposta de `GET /comments/{id}/replies` ou uma resposta de criação de resposta `data.id`. |
| ação | Consulta | Não; enviar explicitamente | String; UP padrão | Valores permitidos: UP, DOWN. Use a direção de remoção pretendida. |

**Solicitação**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/replies/121101/vote?action=UP
```

**Corpo da Solicitação**

**Nenhum corpo.** Use os parâmetros de caminho e consulta mostrados.

**Resposta**

200 OK sem corpo de resposta.

```http
HTTP/1.1 200 OK
```

**Paginação, Classificação e Inclusão**

| Recurso | Suporte |
| --- | --- |
| Paginação | Não aplicável. |
| Classificação | Não aplicável. |
| Inclusão do aluno | Não publicado ou consumido para esta operação. |
| Inclusão do administrador | Não disponível; a operação não está disponível no contexto do administrador. |

**Erros e Próximas Etapas**

| HTTP | Título da Resposta | Condição / Detalhe | Solução de problemas |
| --- | --- | --- | --- |
| 401 | Acesso não autorizado | Verifique a autorização do aluno e o acesso permitido. | [Etapas ordenadas](#error-auth) |
| 400 | Falha na exclusão. Verificar entradas. | a resposta ainda não foi votada quando nenhum voto gravado foi encontrado pelo cheque de remoção. | [Etapas ordenadas](#error-no-vote) |
| 400 | Tipo de campo incorreto | Valor de ação sem suporte. | [Etapas ordenadas](#error-query-values) |
| 400 | Solicitação incorreta. Verificar URL, parâmetros e cabeçalhos / O objeto não existe | Resposta ativa ou contexto pai indisponível. | [Etapas ordenadas](#error-reply-access) |
| 400 | Tipos de mídia não compatíveis | Corrigir Aceitação e, para gravações JSON, Tipo de Conteúdo. | [Etapas ordenadas](#error-media) |

**Confirmar o Resultado**

`GET /replies/121101` com o mesmo contexto de aluno e reconciliar as informações de voto retornadas. A resposta permanece; esta não é sua operação de exclusão.

**Observações de Uso**

- A ação omitida aplica UP. Use a direção realmente planejada para remoção.
- Não espere um comentário ou resposta do recurso JSON apesar do modelo anunciado da referência.

<a id="errors"></a>

## Solução de problemas de erros

Leia o status HTTP, o título e `source.info` quando presentes. As falhas de solicitação tratadas podem usar um objeto de erro simples em vez da forma de meterro compacta mostrada na referência da API. Use apenas code ou errorId quando retornado; nem todos os erros os fornecem. As respostas bem-sucedidas também podem conter `meta.errors` ou omitir dados relacionados que não puderam ser resolvidos. Siga o procedimento numerado vinculado da tabela de erros da operação.

<a id="error-auth"></a>

### 401: Acesso não autorizado

**Informações retornadas:** o contexto do aluno ou o acesso permitido não é suficiente ou o Aprendizado Social não está habilitado para a conta ou o chamador. Todos eles retornam o título `Unauthorized Access` sem `source.info`, portanto, use as etapas abaixo para diferenciá-los.

1. Administrador de integração: verifique as concessões OAuth do aluno do aplicativo e a região/conta usada para autorização. Obtenha um token de contexto do aluno em vez de um token de contexto do administrador.
2. Desenvolvedor: confirme se o cabeçalho de autorização está presente e usa o token de aluno pretendido. Não registre o token.
3. Administrador ou participante do painel: para uma falha de acesso a objeto, marque Ativação de aprendizado social, o público do painel, a associação ao painel privado e o proprietário real do conteúdo na interface do usuário.
4. Se a falha for um problema de formato de token ou token expirado, corrija a autorização na integração. Um autor ou moderador de painel não pode reparar um token ou substituir a propriedade do conteúdo.

<a id="error-page"></a>

### 400: Limite de páginas excedido

**Informações retornadas:** `source.info` pode conter 10.

1. Desenvolvedor: defina a página[limit] com um valor positivo menor ou igual a 10 e inicie a sequência de páginas pretendida novamente.
2. Mantenha os mesmos filtros, classificação e inclusões ao seguir a sequência. Não alterne uma lista de deslocamento para paginação do cursor.
3. Nenhuma configuração de interface do administrador ou autor altera um valor de página malformado; a integração é proprietária dessa correção.

<a id="error-format"></a>

### 400: solicitação incorreta. Verificar URL, parâmetros e cabeçalhos

**Informações retornadas:** a solicitação pode ter um valor de página, um valor de consulta, um formato de ID ou uma combinação inválida.

1. Desenvolvedor: verifique o método exato, o caminho /primeapi/v2, a ortografia de parâmetros e os valores permitidos na tabela de operações. Use IDs de string retornados pelo ponto de extremidade de descoberta apropriado.
2. Remova parâmetros de consulta sem suporte e corrija valores de página negativos. Mantenha o pai do caminho e os filtros necessários inalterados.
3. Para um problema de registro de destino, peça ao administrador ou participante do painel para verificar o painel/conteúdo em Aprendizado social. No caso de um problema de formatação, não há uma correção na interface do administrador ou autor. A integração deve corrigir a solicitação.

<a id="error-self"></a>

### 400: Incompatibilidade de usuário

**Informações retornadas:** o usuário na variável de caminho não corresponde ao usuário atual

1. Desenvolvedor: chame `GET /user` usando o mesmo token de aluno e copie `data.id`.
2. Use essa ID em `GET /socialProfiles/{id}/followed`. Não use a ID de outra pessoa ou uma ID obtida de uma conta/token diferente.
3. Administrador de integração: corrija o contexto de autorização se o aplicativo estiver atuando como aluno errado. Uma função de interface de administrador ou autor não substitui a regra de somente si mesmo.

<a id="error-object"></a>

### 400: O objeto não existe

**Informações retornadas: o código** pode ser OBJECT_DOESNT_EXIST; `source.info` identifica o objeto ou valor indisponível.

1. Desenvolvedor: recupere a ID novamente do ponto de extremidade de descoberta para esse tipo de recurso, na mesma conta e região.
2. Administrador ou participante do painel: verifique se o painel, o conteúdo, a habilidade ou o usuário pretendido está presente e acessível na interface do usuário aplicável. Para habilidades, o administrador verifica a definição de habilidade ativa.
3. Para um perfil social, diferencie o usuário da conta de um usuário com estatísticas sociais. Verifique o perfil de Aprendizado social do aluno em vez de assumir que cada registro de `GET /users` garante uma resposta do perfil social.
4. Não crie ou exclua um usuário para corrigir um ID errado e não trate cada 400 ou 401 como prova de que um objeto foi excluído.

<a id="error-body"></a>

### 400: Objeto de dados ausente / campo ausente / tipo de campo incorreto

**Informações retornadas:** o título da resposta identifica um wrapper de dados, um campo ou um tipo incorreto ausente. Alguns corpos malformados produzem Erro Genérico. Verifique sua entrada.

1. Desenvolvedor: comece com o exemplo JSON separado da operação. As gravações de recurso usam um objeto de dados; as gravações de associação usam um array de dados de identificadores do usuário.
2. Use strings JSON para IDs e o tipo especificado. Preserve os atributos necessários e faça com que uma ID de corpo de PATCH corresponda ao seu caminho. Use booleanos JSON somente para campos booleanos; isPinned é uma cadeia de caracteres.
3. Não cole um objeto de resposta contendo contadores e datas como um corpo de gravação. Corrija a sintaxe JSON e Content-Type.
4. Nenhuma ação da interface do administrador ou do autor corrige JSON malformado ou uma incompatibilidade de tipos; a integração é proprietária da correção.

<a id="error-query-values"></a>

### 400: Tipo de campo incorreto

**Informações retornadas:** `source.info` pode nomear um parâmetro de consulta e seus valores permitidos.

1. Desenvolvedor: use um dos valores permitidos exatos na tabela de parâmetros, incluindo maiúsculas e minúsculas.
2. Para votos, envie action=UP ou action=DOWN explicitamente. Para estatísticas sociais, use allTime, 7, 14 ou 30 para filter.window.
3. Nenhuma configuração de interface do administrador ou autor altera um erro de formato de consulta; corrija-o na integração.

<a id="error-ids"></a>

### 400: solicitação incorreta. Verificar URL, parâmetros e cabeçalhos

**Informações retornadas:** o número máximo de IDs que podem ser passadas por vez é 10

1. Desenvolvedor: divida a consulta de IDs em listas de no máximo 10 IDs separadas por vírgula. Use a lista de recursos compatíveis sob o pai correto.
2. Manter IDs como cadeias de caracteres retornadas e preservar a conta, a região, os filtros e as permissões. Não suponha que uma página de não inclusão maior aumente o limite da ID.
3. Nenhuma ação da interface do administrador ou autor altera uma consulta superdimensionada. A integração deve reduzir o lote.

<a id="error-board-body"></a>

### 400: Campos de solicitação do painel

**Informações retornadas:** os títulos incluem uma solicitação incorreta. Verifique URL, parâmetros e cabeçalhos, valor de campo incorreto e campo ausente. Exemplos de `source.info`: tipo de visibilidade não reconhecido; o nome não pode ficar vazio; ID de painel incompatível.

1. Desenvolvedor: inclua um nome não vazio e uma visibilidade reconhecida (PUBLIC, PRIVATE ou RESTRICTED). No PATCH, inclua `data.id` correspondendo ao caminho.
2. Para criação, omita `data.id` e forneça uma lista de vínculos de habilidades não vazia usando IDs de habilidade numéricas ativas de `GET /skills`.
3. Administrador: verifique as habilidades selecionadas e as permissões de criação de quadro nas configurações de Aprendizado social. Um organismo válido não concede uma autorização de gestão do conselho de administração.
4. Não envie state=DELETED ou state=RETIRED como uma edição do painel. Use a operação DELETE documentada para exclusão; um autor não pode substituir uma propriedade ou falha de acesso.

<a id="error-board-create"></a>

### 400: criação do quadro e associação de habilidades

**Informações retornadas:** os exemplos incluem: a habilidade precisa ser associada ao painel, IDs de habilidade inválidas e uma resposta de Objeto de habilidade indisponível não existe.

1. Desenvolvedor: leia `GET /boards` com filter.createdBy definido para a ID de chamador de `GET /user` e sort=-dateCreated. Antes de tentar novamente, verifique se há um painel de discussão que corresponda à criação pretendida.
2. Administrador ou participante do painel: verifique os painéis recentes no Aprendizado social e confirme se um painel foi criado sem a associação de habilidades desejada.
3. Desenvolvedor e Administrador: recupere IDs de definição de habilidade ativas de `GET /skills` e corrija o vínculo de habilidade. Não use IDs compostos de nível de habilidade.
4. Se a placa pretendida existir, use a ID devolvida em um PATCH permitido com o nome, a visibilidade e a lista de habilidades válida pretendida. Não envie outro POST cegamente.

<a id="error-board-missing"></a>

### 400/401: Placa não disponível

**Informações retornadas:** uma ação do painel ativo pode retornar painel não encontrada:<id>; uma verificação de detalhes/acesso pode retornar Acesso não autorizado.

1. Desenvolvedor: recupere a ID do painel novamente de `GET /boards` na mesma conta e no mesmo contexto do aluno. Não use uma ID de atalho ou uma ID de publicação.
2. Administrador ou participante do painel: verifique o estado atual do painel e o público-alvo no Aprendizado social. Para um quadro privado, verifique a associação real do chamador.
3. Use a operação apropriada para esse estado e permissão. Apenas uma entrada de lista ausente ou um erro de autorização não é prova de exclusão.
4. Uma função de autor ou um token de contexto administrativo não ignora essas operações de contexto do aluno.

<a id="error-members"></a>

### 400: Corpo do identificador do usuário do painel

**Informações retornadas:** Exemplos incluem objeto Data ausente, Lista de dados esperada e Tipo ou ID ausente. Verifique sua entrada.

1. Desenvolvedor: forneça um array de dados cujas entradas contêm type=user e um id de string. Não cole um recurso de painel ou identificadores userGroup.
2. Obtenha IDs de usuário de `GET /users` ou `GET /users/{id}` na conta pretendida e corrija tipos de identificador ausentes ou incorretos.
3. Administrador ou participante do painel: verifique o painel selecionado e as pessoas no Aprendizado social. Para adições de usuários, escolha o quadro PRIVADO pretendido, não um quadro público ou restrito.
4. A integração possui formatação JSON. As alterações na interface do administrador/autor não podem reparar uma matriz de dados malformada.

<a id="error-member-visibility"></a>

### 400: Os usuários não podem ser adicionados a este tipo de painel

**Informações retornadas:** usuários não podem ser adicionados porque a visibilidade do painel é pública; ou usuários não podem ser adicionados porque a visibilidade do painel é restrita

1. Desenvolvedor: leia `GET /boards/{id}` e verifique `data.attributes.visibility`. `POST /boards/{id}/users` é para associação de usuário de quadro privado.
2. Administrador ou participante do painel: confirme se um painel privado é o limite de público pretendido. Não altere a visibilidade apenas para evitar um erro sem aprovação.
3. Use `POST /boards/{id}/moderators` para obter uma adição de moderador permitida ou o fluxo de trabalho administrativo de interface do usuário para grupos de usuários de quadro privado; não invente um corpo de associação de grupo para esta API.

<a id="error-delete"></a>

### 400: Falha na exclusão. Verificar entradas.

**Informações retornadas:** um destino já excluído ou um estado de remoção inválido pode produzir um detalhe não encontrado específico do objeto.

1. Desenvolvedor: leia o objeto ou sua lista pai compatível antes de outra tentativa de exclusão/remoção. Use a ID retornada para esse tipo exato de recurso.
2. Administrador ou participante do conteúdo: verifique o destino no Aprendizado social e confirme seu estado atual e propriedade.
3. Se a ação planejada já estiver concluída, reconcilie o estado do aplicativo em vez de excluí-lo repetidamente. Se a autorização falhar, use o proprietário do conteúdo autorizado ou o fluxo de trabalho do painel; um autor não pode substituí-lo.

<a id="error-include"></a>

### 400: caminho de inclusão inválido

**Informações retornadas:** título de leitura nativo: solicitação incorreta. Verifique a url, os parâmetros e os cabeçalhos; `source.info`: caminho de modelo inválido::`<path>`. Títulos de pesquisa de usuário de painel: o caminho do modelo não existe ou o caminho do modelo é muito longo. As listas de `moderators` e `users` da placa são uma exceção: um `include` inválido nessas duas operações retorna 200 com uma matriz `data` vazia em vez desse erro.

1. Desenvolvedor: retorne à solicitação de limpeza da operação e, em seguida, adicione um relacionamento listado, como createdBy, skills, parent ou model. Não coloque dados, relacionamentos, dados incluídos, atributos ou uma ID em um caminho de inclusão.
2. Para pesquisa de usuário de placa, use um caminho separado por pontos por solicitação e não mais do que sete segmentos. Não combine suas expansões com vírgulas.
3. Mantenha o [limite] da página em 10 ou menos e mantenha os mesmos filtros, classificação e contexto de conta ao ler páginas.
4. Administrador ou participante do conteúdo: se um relacionamento válido for resolvido sem um objeto completo, verifique o acesso e o objeto subjacente na interface do usuário. As permissões não tornam um caminho inválido válido e não há correção na interface do administrador ou autor para uma inclusão de ortografia incorreta.

<a id="error-post-access"></a>

### 400/401: Mensagem ou quadro principal não disponível

**Informações retornadas:** exemplos incluem Postagem não encontrada para o recurso especificado, Painel não encontrado para o recurso especificado e Acesso Não Autorizado.

1. Desenvolvedor: obtenha a ID da publicação de `GET /boards/{id}/posts` ou `GET /posts` no mesmo contexto de aluno/conta. Reter a ID do painel de `relationships.parent.data` em vez de dividir a ID da publicação.
2. Administrador ou participante do conteúdo: verifique a publicação e o quadro principal no Aprendizado social. Verifique o estado atual e o público do quadro do chamador ou a associação privada.
3. Use uma postagem ativa para fluxos de trabalho de voto, relatórios, criação de comentários e PATCH de conteúdo. Uma única leitura pós-detalhada pode retornar conteúdo ativo, de rascunho ou retirado onde for acessível, mas não é a operação de listagem de publicações excluídas.
4. Se o problema for o acesso ou a propriedade do conteúdo, use o fluxo de trabalho do participante autorizado. Um token de contexto de autor ou administrador não pode substituir a propriedade de conteúdo de contexto do aluno.

<a id="error-content-id"></a>

### 400: ID de gravação de conteúdo

**Informações retornadas:** Título da criação: solicitação incorreta. Verifique o URL, os parâmetros e os cabeçalhos, com a ID, que não devem ser preenchidos durante a criação do recurso. Títulos de PATCH: campo com valor de campo ausente ou incorreto, com id não encontrada na carga útil da solicitação ou id incompatível na carga útil da solicitação.

1. Desenvolvedor: omita `data.id` ao criar uma postagem, um comentário ou uma resposta. Use a ID pai no URI.
2. Para PATCH, copie o `data.id` retornado do destino no caminho e no corpo, preservando type=post, comment ou reply conforme apropriado.
3. Não substitua uma ID pai, outro tipo de recurso ou uma ID de uma conta diferente. O pai do corpo não substitui o pai do caminho.
4. Nenhuma ação da interface do administrador ou autor corrige uma incompatibilidade de ID de caminho/corpo; corrija a solicitação de integração.

<a id="error-post-state"></a>

### 400: Estado da publicação ou tipo de lançamento

**Informações retornadas:** Título: solicitação incorreta. Verificar URL, parâmetros e cabeçalhos. Exemplos de `source.info`: Estados Permitidos são::ATIVE ou o detalhe allowed-postTypes.

1. Desenvolvedor: use ATIVO ao fornecer estado para uma pós-gravação. Use postingType DEFAULT, QUESTION ou POLL.
2. Não use PATCH state=DELETED como uma solicitação de exclusão; use `DELETE /posts/{id}`.
3. Para uma pesquisa, inclua a string JSON otherData necessária com opções. Para texto comum ou pergunta, use o postingType desejado explicitamente.
4. Administrador ou participante do conteúdo: verifique as configurações do painel e de curadoria para preocupações com publicação. A integração ainda deve corrigir valores de estado/tipo inválidos; uma função Autor não pode substituir um erro de validação de corpo.

<a id="error-poll-body"></a>

### 400: Corpo das opções de pesquisa

**Informações retornadas:** otherData é necessário quando o tipo de postagem é POLL

1. Desenvolvedor: forneça otherData como uma string JSON contendo a matriz poll options, não como uma matriz JSON sem aspas em atributos.
2. Use o exemplo de criação de pesquisa e preserve identificadores numéricos de opções dentro da representação de opções. Depois de criar a publicação, leia-a e use as opções que realmente foram retornadas para votação.
3. O proprietário do conteúdo verifica a pergunta e as opções desejadas na interface do usuário do Aprendizado social. Nem a interface do administrador nem o autor são alterados e reparam uma carga JSON digitada incorretamente.

<a id="error-poll-option"></a>

### 400: O objeto não existe

**Informações retornadas:** a opção selecionada não foi encontrada

1. Desenvolvedor: `GET /posts/{id}` e verifique postingType=POLL e as opções codificadas em `attributes.otherData`.
2. Use a ID de uma opção retornada para essa pesquisa exata na consulta optionId. Não use um ID de publicação, um ID de voto ou uma opção de outra pesquisa.
3. Proprietário do conteúdo ou participante do painel: verifique se a pesquisa pretendida está presente e acessível no Aprendizado social. O mesmo erro pode ocorrer quando o destino não é uma pesquisa utilizável, portanto, verifique novamente a publicação em vez de assumir que apenas a opção está errada.
4. Não tente votar através de um corpo PATCH myPoll. Use a operação de votação sem corpo.

<a id="error-no-vote"></a>

### 400: Falha na exclusão. Verificar entradas.

**Informações retornadas:** Exemplos: a publicação ainda não foi votada, o comentário ainda não foi votado e a resposta ainda não foi votada.

1. Desenvolvedor: leia o destino pretendido com o mesmo token de aluno e concilie a ação de voto registrada por esse aluno.
2. Envie action=UP ou action=DOWN explicitamente para o voto que pretende remover. Não copie cegamente um marcador de status de voto retornado para a consulta ação.
3. Aluno ou participante do conteúdo: verifique o destino selecionado e a direção dos votos na interface do usuário de Aprendizado social. O voto de outro usuário não estabelece que esse aluno pode remover um voto.
4. Se nenhuma remoção for necessária, atualize o estado do aplicativo em vez de tentar o DELETE novamente. Os privilégios de interface do administrador/autor não substituem a ação de voto do próprio chamador.

<a id="error-profanity"></a>

### 403: BAD_WORD_FOUND

**Informações retornadas:** palavra inaceitável fornecida na solicitação

1. Proprietário do conteúdo: verifique o texto ou rich text enviado e substitua palavras inaceitáveis. Mantenha o contexto de discussão pretendido.
2. Desenvolvedor: envie o corpo do conteúdo corrigido com a ID e o tipo de destino corretos. Não tente novamente o corpo inalterado ou tente evitar a verificação com uma função diferente.
3. Administrador ou participante do conteúdo: verifique a política de conteúdo de aprendizado social aplicável no fluxo de trabalho da interface do usuário. Um autor não pode substituir essa rejeição ou editar o conteúdo de outra pessoa por meio de um PATCH do aluno.

<a id="error-comment-access"></a>

### 400/401: Comentário ou contexto pai não disponível

**Informações retornadas:** os exemplos incluem: a CommentId fornecida não está acessível para o usuário, a PostId fornecida não está acessível para o usuário, a commentId inválida e os detalhes de objeto pai não encontrado.

1. Desenvolvedor: recupere uma ID de comentário de `GET /posts/{id}/comments` e mantenha a ID de publicação de seu vínculo pai. Não use uma ID de resposta como ID de comentário.
2. Administrador ou participante do conteúdo: verifique a publicação, o comentário e o quadro principal no Aprendizado social. Verifique o estado atual e o acesso pretendido ao painel do aluno.
3. Usar um comentário ativo em um contexto de postagem/painel ativo para ações de comentário e criação de resposta. Para o PATCH de conteúdo, use o token do aluno do proprietário do comentário; para uma alteração do marcador de resposta, use o token do aluno do proprietário da publicação de pergunta.
4. Um erro de objeto ausente/inacessível não é corrigido ao alternar para um token de contexto de administrador. Os autores não podem substituir a propriedade de conteúdo de outro aluno.

<a id="error-answer"></a>

### 400/401: Marcador de resposta de pergunta

**Informações retornadas:** Título: solicitação incorreta. Verifique se a URL, os parâmetros e os cabeçalhos com Post não são do tipo QUESTION (400); Unauthorized Access (401) para propriedade insuficiente.

1. Desenvolvedor: faça GET da publicação principal e confirme `attributes.postingType`=QUESTION. Obtenha a ID de comentário da lista de comentários dessa postagem.
2. Proprietário da publicação: use o token do aluno para o proprietário real da publicação de perguntas, identificado por `relationships.createdBy.data` na publicação lida. Não substitua o proprietário por um moderador de painel de discussão ou administrador.
3. Envie um PATCH de comentário com `data.id` correspondente, type=comment e o booleano isCorrectAnswer. Se o chamador não for o proprietário do comentário, envie apenas a alteração pretendida do marcador de resposta em vez das edições de conteúdo.
4. Confirme se o comentário retornado é isCorrectAnswer e se o post retornado é isAnswered. Uma função de interface do autor não pode substituir essas verificações de propriedade/tipo.

<a id="error-resource-data"></a>

### 400: Campo ausente

**Informações retornadas:** o campo de dados está vazio no recurso

1. Desenvolvedor: quando a criação de um comentário/resposta incluir `attributes.resource`, forneça uma cadeia resource.data não vazia e os campos de recurso digitados pretendidos. Não envie um objeto vazio como um anexo.
2. Use um valor de recurso válido para a conta de teste e o fluxo de trabalho de upload/conteúdo suportado. Mantenha URLs fictícios fora de uma gravação em tempo real.
3. Proprietário do conteúdo ou participante do painel: verifique se o anexo/conteúdo pretendido está disponível na interface do aprendizado social.
4. A integração deve corrigir o valor de dados ausente. Uma alteração na interface do administrador ou autor não corrige o corpo do JSON.

<a id="error-json-format"></a>

### 400: Formato inválido fornecido para atributos/corpo, verifique a carga de entrada

**Informações retornadas:** JSON malformado, corpo ilegível ou formatação de campo incorreta.

1. Desenvolvedor: inicie a partir da amostra JSON separada da operação e verifique os tipos de aspas, vírgulas, chaves e campos.
2. Enviar o tipo de mídia JSON documentado. Manter IDs como cadeias de caracteres, booleanos como booleanos somente onde especificado e isPinned como cadeia de caracteres.
3. Confirme se um PATCH `data.id` corresponde ao caminho e se o tipo de recurso está correto.
4. Nenhuma operação da interface do administrador ou autor corrige JSON malformado; a integração é proprietária desta correção.

<a id="error-reply-access"></a>

### 400/401: Resposta ou contexto pai não disponível

**Informações retornadas:** os exemplos incluem: o CommentId fornecido não está acessível para o usuário, o commentId inválido e os detalhes de objeto pai não encontrados em um contexto de resposta.

1. Desenvolvedor: obtenha a ID de resposta de `GET /comments/{id}/replies`. Obtenha a ID do comentário principal no vínculo principal da resposta ou na lista de comentários da postagem selecionada. Não use uma ID de comentário como ID de resposta.
2. Administrador ou participante do conteúdo: verifique a resposta, o comentário do responsável, a publicação e o painel no Aprendizado social. Confirme o acesso do aluno pretendido e o contexto pai atual.
3. Para PATCH de conteúdo de resposta, use o token do aluno do proprietário da resposta. Para criação, use um comentário principal ativo em um contexto de publicação/quadro disponível.
4. Uma mensagem de erro pode mencionar CommentId para um caminho de resposta; verifique novamente o tipo de recurso exato e as IDs pai. Os autores e os tokens de contexto administrativo não substituem a verificação do proprietário da resposta.

<a id="error-media"></a>

### 400: Tipos de mídia não suportados

**Informações retornadas:** o tipo de mídia de solicitação/resposta com suporte não corresponde aos cabeçalhos de solicitação.

1. Desenvolvedor: send Accept: application/vnd.api+json;charset=UTF-8 para estas operações.
2. Para uma gravação de corpo JSON, envie também Content-Type: application/vnd.api+json;charset=UTF-8 e JSON válido. Não adicione um corpo não documentado a uma ação sem corpo.
3. Confirme o método e o ponto de extremidade regional /primeapi/v2. Inspect a resposta real em vez de assumir que cada problema de tipo de mídia tem um status 406.
4. Nenhuma configuração de interface do administrador ou autor corrige um erro de cabeçalho de solicitação; a integração é proprietária dessa correção.

<a id="workflows"></a>

## Fluxos de trabalho e perguntas frequentes

### Criar um segmento de rede social conectado

1. Obtenha o token de contexto do aluno pretendido e ligue para `GET /user` para confirmar a ID do chamador.
2. Leia o perfil social do aluno ou a lista seguinte quando o aplicativo precisar dessas exibições. Essas leituras não são um pré-requisito obrigatório para cada ação do painel.
3. Descubra painéis ativos com `GET /boards` usando um estado e classificação explícitos. Verifique a visibilidade do painel selecionado e o postingAllowed antes de apresentar ações de gravação.
4. Ler `GET /boards/{id}/posts` com sort=-dateCreated explícito e filter.state=ATIVE. Use as IDs de postagem retornadas.
5. Leia `GET /posts/{id}/comments`, depois `GET /comments/{id}/replies` usando as IDs de comentários retornados. Use o vínculo pai para manter todo o encadeamento.
6. Crie conteúdo com o corpo de POST mínimo para o nível escolhido. Leia o objeto resultante com sua ID retornada.
7. Mantenha a edição de conteúdo, a marcação de perguntas, a votação, a seleção de pesquisas, os favoritos e a geração de relatórios como operações distintas com suas próprias concessões e proprietários.

### Criar e recuperar um painel

1. Administrador: confirme o Aprendizado social, as permissões de criação de painel, as configurações de público e as habilidades ativas.
2. Desenvolvedor: obtenha a ID de chamador de `GET /user` e as IDs de definição de habilidade de `GET /skills`. Use o nome, a visibilidade e um vínculo de habilidade válido não vazio em `POST /boards`; omita `data.id`.
3. Em caso de sucesso, mantenha o ID da placa devolvida e leia-o para verificar os atributos e as habilidades.
4. Após um erro ou tempo limite, verifique os quadros recentes criados pelo chamador antes de repetir o POST. Um painel pode existir sem a associação de habilidades desejada.
5. Se a placa pretendida existir, use um PATCH permitido com ID correspondente, nome, visibilidade e a lista de habilidades corrigida. Leia-o novamente e confirme o conjunto de associações.
6. Não mude o público ou exclua um painel criado parcialmente sem o fluxo de trabalho administrativo/do proprietário do painel aprovado.

### Manter um público particular

1. Selecione um painel PRIVADO e confirme se o aluno tem permissão para gerenciar a associação pretendida.
2. Obtenha IDs de usuário individuais de `GET /users` ou `GET /users/{id}`; não passe identificadores userGroup.
3. Envie a matriz de dados para `POST /boards/{id}/users` e espere um bodyless 204.
4. Com `learner:read`, confirme a associação de USUÁRIO por meio de `GET /boards/{id}/users`. Verifique a lista de moderadores separadamente.
5. Use o fluxo de trabalho de interface administrativa para o compartilhamento do grupo de usuários do quadro privado. Uma matriz de dados de associação vazia não é um teste de existência ou permissão.

### Marcar e desmarcar uma resposta de pergunta

1. Leia uma publicação de PERGUNTA e mantenha a ID de usuário pós-proprietário com o vínculo createdBy.
2. Leia os comentários dessa postagem e selecione a ID do comentário retornado.
3. Use o contexto `learner:read` e `learner:write` do proprietário da postagem de pergunta para um PATCH de comentário com isCorrectAnswer=true ou false.
4. Se o proprietário da publicação não for o proprietário do comentário, mantenha a solicitação para a alteração do marcador de resposta; outros campos de conteúdo não são edições nesse contexto.
5. Leia o comentário isCorrectAnswer e o post isAnswered. Não substitua o status de moderador do painel ou administrador pela propriedade da publicação.

### Enviar uma pesquisa selecionada

1. Crie a postagem POLL com uma matriz de opções otherData de valor de string ou leia uma enquete acessível existente.
2. `GET /posts/{id}` e use uma opção realmente retornada para essa pesquisa.
3. Envie `POST /posts/{id}/pollvote?optionId=<actual-option-id>` sem corpo e `learner:write`.
4. Com `learner:read`, leia myPoll.optionId de volta onde retornou. Votos UP/DOWN são separados das seleções de votação; PATCH myPoll não é a operação de seleção.

### Solucionar problemas de uma exibição em branco ou parcial

1. Administrador de integração: confirme a autorização do aluno, as concessões, a região da conta e o ID do chamador real.
2. Desenvolvedor: verifique o tipo exato de recurso e o ponto de extremidade de descoberta de ID; não combine IDs de quadro, publicação, comentário e resposta.
3. Administrador ou participante do painel: verifique a ativação do aprendizado social, o escopo/público, o estado do painel e a associação privada na interface do usuário.
4. Desenvolvedor: use uma categoria explícita de estado, classificação e feed. MyBoards/FavoriteBoards são visualizações de quadro ativo; omitir /posts board.category seleciona a ramificação MyBoards.
5. Vínculo com o Inspect e incluído separadamente. Uma relação ausente ou expansão parcial não é prova de que um objeto foi excluído.
6. Use o procedimento de erro ordenado vinculado. Corrija os formatos de solicitação na integração. Não tente corrigir erros de token ou JSON por meio de uma função de interface do autor.

### Perguntas frequentes

**Um token de administrador pode chamar essas operações de Aprendizado Social?**
Não. Todas as 46 são operações no contexto do aluno. As concessões de administração não são um superconjunto das concessões do aluno. Os poderes da interface do usuário administrativa e o contexto OAuth do aplicativo são controles diferentes.

**São seguidos e seguidores intercambiáveis?**
Não. /following lista as pessoas que o usuário autenticado segue e é somente para si. /seguidores lista pessoas que seguem o caminho usuário. Use essas direções mesmo quando uma breve descrição de referência for diferente.

**Posso usar um tamanho de página de 100 sem inclusão?**
Não. O máximo normal de páginas para essas operações é 10, com ou sem inclusão. Não transfira limites de página de outra família de API.

**Cada POST leva um corpo?**
Não. Seguir, favorito do painel, relatório do painel, visualizações do painel, seleção de pesquisa e votos UP/DOWN são ações de POST sem corpo. As operações de criação de recursos, relatório de conteúdo, associação e PATCH têm os corpos separados mostrados em suas seções.

**Cada gravação bem-sucedida retorna JSON?**
Não. As adições de exclusão e associação/moderador podem retornar 204 sem um corpo. Os votos retornam sem corpo 200. Relatórios de conteúdo e seguintes retornam 201 sem um corpo. A remoção favorita também usa 201. Verifique o status específico da operação.

**Posso PATCH um painel sem seu nome e visibilidade?**
Não. Envie um nome não vazio, uma visibilidade reconhecida e uma ID de corpo correspondente ao caminho. A omissão de um relacionamento de habilidades preserva as associações de habilidades atuais; uma lista válida fornecida substitui o conjunto.

**Por que um PATCH de postagem removeu seu texto?**
O texto da postagem omitido pode se tornar uma sequência de caracteres vazia. Leia a publicação atual e envie o texto ou richText pretendido antes de alterar outro atributo suportado.

**Posso excluir um comentário ou resposta definindo o estado em PATCH?**
Não. Seus mapeamentos de gravação de conteúdo não aplicam um estado como uma edição do ciclo de vida. Use a operação DELETE documentada com a ID de recurso correta e o contexto permitido.

**Por que um usuário mencionado está incluído em uma resposta limpa?**
Mencione que os usuários podem ser adicionados automaticamente. Tratar os dados incluídos como recursos relacionados e corresponder por tipo e id; não assuma que uma solicitação limpa sempre não tenha dados incluídos. O vínculo solicitar userMences sozinho não estabelece uma gravação garantida de menção/notificação.

**Uma lista vazia de usuários ou moderadores do painel valida o painel?**
Não. Essas leituras de listagem podem retornar 200 vazias quando nenhuma linha de associação correspondente for encontrada, incluindo um painel inexistente. Leia e verifique a placa separadamente.

**O resultado de um perfil social é uma substituição de`GET /users?`**
Não. Um usuário pode não ter um registro de estatísticas sociais, e o caminho de classificação social difere do quadro de classificação no escopo da interface do usuário. Use as APIs de usuário para descoberta de usuários e o perfil social para a exibição apropriada de estatísticas sociais.

**Posso armazenar um cursor como ponto de verificação de sincronização permanente?**
Não. Use-a somente como continuação para o mesmo contexto de solicitação. Não é um ponto de verificação durável ou um feed de exatamente uma vez.

**Por que um erro não contém o nome simbólico esperado?**
Os erros manipulados podem fornecer um título legível e `source.info`; o código e a errorId não são retornados uniformemente. Use o status HTTP e os campos disponíveis. Os erros de objeto não encontrado podem ser 400 e as falhas de acesso podem ser 401; não presuma que cada caso de objeto ausente seja 404.

**Quem corrige um problema de token, corpo malformado ou propriedade?**
O administrador de integração gerencia concessões e autorizações de aplicativos e o desenvolvedor corrige cabeçalhos/JSON/IDs. O proprietário real do conteúdo executa uma edição somente de proprietário. Uma função de Autor não corrige um token nem substitui a propriedade.

<a id="resources"></a>

## Recursos adicionais

- [Manual do desenvolvedor](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/integration/developer-manual)
- [Configurações e moderação do Aprendizado Social do Administrador](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/admin/social-learning-configurations-as-an-admin)
- [Experiência do aluno de aprendizado social](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/learner/social-learning-web-user)
- [Escolha a referência da API da região da conta](#api-reference)
