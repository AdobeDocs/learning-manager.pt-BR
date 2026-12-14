---
title: APIs do grupo de usuários do Adobe Learning Manager - Guia do desenvolvedor
description: Organize o público-alvo do aluno e gerencie os fluxos de trabalho de associação de grupo de usuários suportados.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: user group
guide_version: v3
endpoint_count: 12
http_methods:
  - GET
  - POST
  - PUT
  - DELETE
source-git-commit: ec9f7b8592f2b85937b45ed504c2c1465c9f8977
workflow-type: tm+mt
source-wordcount: '15326'
ht-degree: 3%
---

# APIs do grupo de usuários do Adobe Learning Manager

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
| `FIELD_TYPE_INCORRECT` | `Field Type incorrect` |
| `BAD_REQUEST` | `Bad request. Check url, params and headers` |
| `ERROR_INTERNAL`, `ERROR_OTHER` | `An internal error occurred` |

Organize o público-alvo do aluno e mantenha as associações a grupos compatíveis alinhadas com seus aplicativos usando as APIs do grupo de usuários do Adobe Learning Manager. Recuperar grupos, criar grupos personalizados com um conjunto inicial de usuários, atualizar detalhes do grupo e adicionar ou remover membros diretos por meio de solicitações síncronas ou assíncronas.

Este guia aborda as 12 operações em **grupo de usuários** na referência da API. Ele explica o acesso do aluno e do administrador separadamente, os formatos de solicitação, os limites de informações relacionadas, a configuração da conta e a solução de problemas.

**Antes de começar:** registre seu aplicativo com as permissões OAuth necessárias. Use uma conta de teste e grupos de teste para criação, atualizações, alterações de associação e exclusão. Todos os IDs de exemplo e UUIDs são valores fictícios; substitua-os por valores autorizados da sua conta. Os exemplos ilustram as formas de solicitação e resposta, não uma promessa de que uma solicitação terá êxito com os valores de amostra.

## Tabela de conteúdos

1. [Escopo e mapa de recursos](#scope-and-resource-map)
2. [Referência rápida e matriz de funções](#quick-reference-and-role-matrix)
3. [Configuração de administrador e integração](#administrator-and-integration-setup)
4. [Autenticação, regiões e segurança de gravação](#authentication-regions-and-write-safety)
5. [Solicitações, paginação, classificação e inclusões](#requests-pagination-sorting-and-includes)
6. [Referência de campo de recurso](#resource-field-reference)
7. [Ponto de extremidade 1: GET /userGroups](#endpoint-1)
8. [Ponto de extremidade 2: POST /userGroups](#endpoint-2)
9. [Ponto de extremidade 3: GET /userGroups/search](#endpoint-3)
10. [Ponto de extremidade 4: GET /userGroups/{id}](#endpoint-4)
11. [Ponto de extremidade 5: PUT /userGroups/{id}](#endpoint-5)
12. [Ponto de extremidade 6: DELETE /userGroups/{id}](#endpoint-6)
13. [Ponto de extremidade 7: POST /userGroups/{id}/users](#endpoint-7)
14. [Ponto de extremidade 8: DELETE /userGroups/{id}/users](#endpoint-8)
15. [Ponto de extremidade 9: POST /async/userGroups/{id}/users](#endpoint-9)
16. [Ponto de extremidade 10: DELETE /async/userGroups/{id}/users](#endpoint-10)
17. [Ponto de extremidade 11: GET /userGroups/{userGroupId}/userGroups](#endpoint-11)
18. [Ponto de extremidade 12: GET /users/{userId}/userGroups](#endpoint-12)
19. [Rastrear conclusão assíncrona](#track-asynchronous-completion)
20. [Solução de problemas de erros](#troubleshoot-errors)
21. [Observações importantes sobre o uso](#important-usage-notes)
22. [Crie fluxos de trabalho comuns](#build-common-workflows)
23. [Preparar para inicialização](#prepare-for-launch)
24. [Perguntas frequentes](#faq)
25. [Recursos adicionais](#additional-resources)

## Escopo e mapa de recursos

Um grupo de usuários organiza os usuários em uma audiência. Um grupo pode ser usado por outros fluxos de trabalho do ALM, como compartilhamento de catálogo, recomendações, relatórios ou atribuições de aprendizado. Criar ou ingressar em um grupo não estabelece, por si só, que um aluno pode acessar um catálogo ou está inscrito em um treinamento específico.

| Recurso ou conceito | Significado | Distinção importante |
| --- | --- | --- |
| `userGroup` | Um grupo identificado por sua ID de grupo específica da conta | Um grupo não é um perfil de usuário ou inscrição |
| Grupo gerado automaticamente | Um grupo mantido de funções do sistema ou atributos de usuário | Essas APIs não fornecem uma maneira de reescrever suas regras ou torná-las editáveis |
| Grupo personalizado | Um grupo criado pelo administrador | As atualizações de metadados compatíveis e a exclusão de grupo exigem um grupo personalizado editável |
| Membro direto | Um usuário explicitamente incluído na lista de usuários diretos do grupo | A associação direta difere da associação herdada através dos grupos incluídos |
| Grupo incluído | Um grupo usado como parte dos critérios de associação de outro grupo | O ponto de extremidade do grupo filho retorna filhos imediatos, não uma hierarquia recursiva completa |
| Usuário ou grupo excluído | Uma exceção configurada nos critérios do grupo | A remoção de um usuário direto por meio dessas APIs não cria uma exclusão |
| `userGroupSearchResult` | Um resultado de pesquisa de grupo leve | Ler os detalhes do grupo para recuperar todos os atributos do grupo |
| Solicitação assíncrona | Um lote de alterações de associação enviado | Um `event_id` imediato confirma o envio; a conclusão é relatada separadamente |

A interface do administrador é compatível com conjuntos de inclusão, conjuntos de exclusão e regras de combinação de grupos além dos corpos de gravação neste guia. Não envie critérios não documentados, IDs de grupo no lugar de IDs de usuário ou endereços de email em um campo de identificador de usuário.

**API relacionada fora desta marca:** `GET /userGroups/{userGroupId}/users` pertence à família de API **user**. É uma associação de administrador lida e é útil para confirmar uma associação efetiva. Não é uma operação adicional neste guia de 12 operações. Suas permissões e paginação devem ser verificadas na referência da API do usuário.

## Referência rápida e matriz de funções

Os caminhos abaixo são relativos ao host regional da conta seguido por `/primeapi/v2`. Os nomes dos parâmetros e das chaves JSON diferenciam maiúsculas de minúsculas. Não suportado significa que a operação não foi publicada para essa função; substituir a própria ID do aluno não disponibiliza uma operação do administrador.

| # | Operação | Contexto do aluno | Contexto do administrador | Êxito |
| --- | --- | --- | --- | --- |
| 1 | `GET /userGroups` | Sem suporte | `admin:read` | 200, lista de grupos |
| 2 | `POST /userGroups` | Sem suporte | `admin:write` | 201, grupo criado |
| 3 | `GET /userGroups/search` | Sem suporte | `admin:read` | 200, lista de resultados de pesquisa |
| 4 | `GET /userGroups/{id}` | Sem suporte | `admin:read` | 200, grupo |
| 5 | `PUT /userGroups/{id}` | Sem suporte | `admin:write` | 200, grupo atualizado |
| 6 | `DELETE /userGroups/{id}` | Sem suporte | `admin:write` | 204, sem corpo de resposta |
| 7 | `POST /userGroups/{id}/users` | Sem suporte | `admin:write` | 204, sem corpo de resposta |
| 8 | `DELETE /userGroups/{id}/users` | Sem suporte | `admin:write` | 204, sem corpo de resposta |
| 9 | `POST /async/userGroups/{id}/users` | Sem suporte | `admin:write` | 200, identificador de envio |
| 10 | `DELETE /async/userGroups/{id}/users` | Sem suporte | `admin:write` | 200, identificador de envio |
| 11 | `GET /userGroups/{userGroupId}/userGroups` | Sem suporte | `admin:read` | 200, grupos filhos imediatos |
| 12 | `GET /users/{userId}/userGroups` | `learner:read`, somente para si mesmo | `admin:read`, destino com escopo de conta | 200, lista de grupos |

### Taxas e permissões

| Funcionamento e função | Taxa específica da operação publicada |
| --- | --- |
| Adição assíncrona, Administrador | 500 solicitações por hora |
| Remoção assíncrona, Administrador | 500 solicitações por hora |
| Grupos de usuários, Aluno | 15 solicitações por minuto |
| Todas as outras combinações de operação/função neste guia | Não publicado; isso não significa uso ilimitado |

Os escopos OAuth são concessões de aplicativo, não funções de conta. Um administrador de integração registra o aplicativo e seleciona seus escopos; as verificações específicas de usuário, conta, função e operação do token ainda se aplicam. O acesso de administrador não é um superconjunto universal do comportamento do aluno. Em particular, `filter.announcedGroupsOnly` é publicado apenas para a associação de aluno lida.

## Configuração de administrador e integração

### Preparar grupos e usuários

1. Como **Administrador**, selecione **Usuários > Grupos de Usuários**. Identifique o grupo desejado e se ele é gerado automaticamente ou personalizado.
2. Para um novo grupo na interface do usuário, selecione **Adicionar**, insira o nome e a descrição e configure **Incluir alunos** e qualquer **Critério de exclusão**. Use a interface quando precisar de regras de inclusão, exclusão ou E/OU baseadas em grupo não representadas por esses órgãos de gravação públicos.
3. Confirme os usuários de destino em **Usuários** e a população interna ou externa apropriada. As solicitações de API usam IDs de usuário numéricas representadas como cadeias de caracteres, não endereços de email ou UUIDs definidos pelo cliente.
4. Para criação de API, escolha entre 1 e 100 usuários ATIVOS distintos na mesma conta. Os grupos existentes podem ter mais membros; 100 é o limite inicial de usuários para essa solicitação de criação, não um tamanho máximo de grupo.
5. Antes de modificar um grupo existente, confirme seu estado atual, capacidade de edição, inclusões diretas e associação herdada. Um usuário mostrado na lista de membros efetivos não precisa ser incluído diretamente.
6. Se um diretório, integração de RH, importação de CSV ou outro processo do administrador controlar atributos de usuário, coordene as alterações com esse proprietário. As alterações nos atributos podem afetar os grupos gerados automaticamente e os grupos que dependem deles.

Leia os [Grupos de usuários no Adobe Learning Manager](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/admin/user-management/user-group) para conhecer os fluxos de trabalho de inclusão e exclusão com suporte da interface do usuário.

### Registrar o aplicativo

1. Como **Administrador de Integração**, abra **Aplicativos > Registrar**.
2. Registre o aplicativo com os domínios e permissões de redirecionamento necessários para as operações planejadas. Selecione o acesso de leitura/gravação somente para fluxos de trabalho administrativos confiáveis.
3. Salve o aplicativo e conclua o fluxo de autorização OAuth para a conta e a função efetivas pretendidas.
4. Mantenha os tokens administrativos em um back-end confiável. Não exponha um serviço de encaminhamento que permita que um chamador não confiável envie IDs arbitrárias de grupo ou usuário no seu token de administrador.

Um autor não obtém permissão para modificar um grupo possuindo um treinamento que usa o grupo. Envolva um autor apenas para verificar a publicação de treinamento, o conteúdo do catálogo ou outros pré-requisitos de conteúdo para o fluxo de trabalho de aprendizado downstream.

### Dependências de configuração

| Verificação do proprietário e da interface | Por que isso importa | O que essas APIs não substituem |
| --- | --- | --- |
| Administrador: Usuários > Grupos de usuários | Estado do grupo, status personalizado versus gerado automaticamente, usuários diretos, regras de inclusão e exclusão | O editor de regra de grupo completo |
| Administrador: Usuários | Conta, identidade do usuário e estado ATIVO corretos para usuários da criação inicial | Registro de usuário, ativação ou gerenciamento de identidade |
| Administrador: Catálogos > catálogo selecionado > Compartilhar internamente | O público com o qual um catálogo é compartilhado | Criação de catálogo, habilitação ou publicação de conteúdo |
| Administrador: Comunicados > Recomendação | Recomendações publicadas ou agendadas direcionadas ao grupo | Publicar todos os tipos de comunicados |
| Administrador de integração: aplicativos | Escopo do aplicativo OAuth e autorização da conta | Conceder funções de conta simplesmente alterando uma solicitação |
| Administrador de integração: Webhooks | URL de destino, autenticação, eventos de acionamento e testes para resultados assíncronos | Tratando envio como associação concluída |
| Autor ou administrador proprietário do conteúdo: detalhes do treinamento | Pré-requisitos de conteúdo e instância para uma atribuição ou recomendação posterior | Permissões de grupo de usuários ou gerenciamento de associação direta |

### Preparar manipulação de conclusão assíncrona

Como **Administrador de Integração**, selecione **Webhooks > Adicionar Webhook**. Configure a URL de destino, o método de autenticação com suporte, os eventos de gatilho relevantes e o **Status de Ativação**. Use **Webhooks de teste** para testar a conectividade do ouvinte, depois conclua uma solicitação de associação de conta de teste real e verifique seu retorno de chamada.

Os eventos de conclusão são:

- `RESPONSE:ASYNCAPI_USERGROUP_USER_ADDED`
- `RESPONSE:ASYNCAPI_USERGROUP_USER_REMOVED`

Um teste de conectividade de webhook bem-sucedido não é prova de que um lote de associações específico foi concluído. Consulte [Rastrear conclusão assíncrona](#track-asynchronous-completion).

## Autenticação, regiões e segurança de gravação

### Teste na referência da API do Swagger

Use a região atribuída da sua conta para solicitações de autorização e API. Os links abaixo fornecem pontos de entrada regionais; não presuma que selecionar uma região diferente mova sua conta ou que cada região tenha um comportamento idêntico.

| Região Conta | Referência da API do Swagger | Host da API |
| --- | --- | --- |
| EUA | [Abrir a referência de API dos EUA](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| UE | [Abrir a referência de API da UE](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [Abrir a referência de API APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| França | [Abrir a referência de API da França](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

1. Abra a referência para a região da conta. Em **Selecionar função**, escolha **Aluno** ou **Administrador** para a operação que pretende usar.
2. Selecione **Autorizar** e autorize a conta correspondente. O seletor de função altera a referência exibida; ele não altera as permissões de um token existente.
3. Expanda o **grupo de usuários**, abra a operação e insira os valores necessários. Para uma solicitação de suporte de corpo, use seu exemplo JSON independente depois de substituir as IDs e o texto fictícios.
4. Selecione **Experimente!**. Essa opção envia uma solicitação real e pode alterar ou excluir um grupo ou alterar sua associação.
5. A **URL de Solicitação** do Inspect, o valor de **Curl** gerado, o status HTTP e a resposta. Confirme o host regional e o método/caminho exato. Nunca compartilhe o valor ou a resposta da curva gerada sem remover tokens, informações pessoais e dados confidenciais do grupo.

Use uma conta de teste para alterações. Exemplos de solicitações dos EUA neste guia ilustram o caminho e a forma. Substitua o host quando sua conta usar outra região e verifique a referência dessa região antes do uso.

### Cabeçalhos

```http
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Para solicitações com um corpo JSON, envie também:

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

A referência de API publica esse tipo de mídia para as operações neste guia. Use os cabeçalhos e a forma do corpo da operação em vez de assumir que um exemplo geral de JSON de outra família de API se aplica.

### Privacidade e alterações seguras

Os nomes dos grupos e a associação podem revelar a estrutura organizacional ou as informações pessoais. Restringir exportações e registros para fins aprovados. Não exponha tokens de administrador, perfis de membro completos, credenciais de webhook ou detalhes de solicitação de diagnóstico.

Antes de uma gravação, registre o grupo, os usuários e a ação desejados no aplicativo. Após um tempo limite ambíguo, verifique o resultado do envio ou da associação antes de tentar novamente. Uma ID de correlação não é uma promessa de prevenção de solicitação duplicada. Evite edições simultâneas no mesmo grupo quando precisar de resultados previsíveis e leia novamente o estado final.

A exclusão de um grupo é diferente da exclusão de usuários. Alterar a associação a um grupo é diferente de inscrever-se ou cancelar a inscrição. Verifique as dependências do catálogo downstream, da recomendação, da atribuição e da emissão de relatórios antes de alterar um público-alvo de produção.

## Solicitações, paginação, classificação e inclusões

### Formatos de corpo

| Operação | Formato de solicitação | Regra-chave |
| --- | --- | --- |
| Criar grupo | JSON simples: `name`, `description` opcional, matriz `data` necessária | Cada identificador é `{"type":"user","id":"48213"}`; sem wrapper `attributes` |
| Atualizar grupo | JSON Simples: `name` e/ou `description` | Não inclua `data`, mesmo como uma matriz vazia |
| Adicionar/remover membros diretos | Objeto JSON com uma matriz `data` | Isso inclui solicitações de associação de DELETE |
| Adicionar/remover membros assíncronos | Objeto JSON com `data` necessário e `metadata` opcional | O envio retorna `event_id`; o status final é separado |
| operações GET e grupo de DELETE | Sem corpo | Usar o caminho publicado e os parâmetros de consulta |

Não há operações de gravação somente de consulta ou operações PATCH nessa tag. PUT e ambas as operações de DELETE de associação merecem a mesma preparação de corpo e etapas de confirmação como POST.

**Observação de referência da API:** o modelo de corpo gerado pode mostrar campos de estilo de recurso `id/type/attributes` mesmo quando seu exemplo usa um corpo simples. Use os corpos específicos da operação neste guia. Uma resposta `userGroup` não é uma carga de criação ou atualização.

### Paginação e classificação

| Lista | Paginação | Padrão | Classificar valores |
| --- | --- | --- | --- |
| Grupos de contas | Deslocamento | `page[offset]=0`, `page[limit]=10` | `name`, `-name`, `dateCreated`, `-dateCreated` |
| Pesquisa de grupo | Cursor | Nenhum cursor inicial; `page[limit]=10` | `name`, `-name` |
| Grupos filhos imediatos | Deslocamento | `page[offset]=0`, `page[limit]=10` | `name`, `-name`, `dateCreated`, `-dateCreated` |
| Grupos de usuários, ambas as funções com suporte | Deslocamento | `page[offset]=0`, `page[limit]=10` | `name`, `-name` |

A classificação padrão é `name`. Um sinal de menos à esquerda solicita a ordem decrescente. Não substitua classificações de ID de API do Usuário ou classificações de pontuação de recomendação sem suporte.

Comece com uma chamada limpa e um tamanho de página de 10. Siga `links.next` quando retornado, preservando conta, usuário, função, classificação e filtros. As listas de deslocamento podem retornar uma página inteira final seguida de uma página vazia. Verifique os metadados de resposta e proteja-se contra links repetidos. As alterações durante uma verificação podem mover os resultados; reconcilie por tipo de recurso e ID em vez de assumir um instantâneo estável.

Para pesquisa, passe o cursor retornado na mesma sequência de solicitação. **Um cursor não é um ponto de verificação de sincronização durável, um feed de exclusão ou um fluxo de alteração de exatamente uma vez.** Iniciar uma nova sequência para uma nova digitalização posterior. Não construa nem decodifique um cursor de pesquisa.

O caminho `filter.announcedGroupsOnly=true` do aluno ignora `page[offset]` e `page[limit]`: ele retorna cada grupo de qualificação em uma resposta e os valores de paginação aparecem somente nos links de resposta. Não use essa resposta filtrada como uma exportação paginável em toda a conta.

### Limites e valores permitidos

| Item | Limite ou comportamento | Diretrizes de integração |
| --- | --- | --- |
| Tamanho padrão da página | 10 | Os exemplos mantêm esse tamanho inicial portátil |
| Tamanho da página sem `include` | Até 100 para essas operações de lista | As descrições de referência ainda podem definir 10; tratar uma solicitação maior rejeitada e reduzir para 10 |
| Valor de consulta `include` não vazio | Limite de página genérico de 10; não há suporte para expansão nesta família | Omitir `include` inteiramente |
| `ids` na lista de grupos de contas | No máximo 10 IDs separadas por vírgula | A paginação é ignorada; não combine IDs com filtros para comportamento portátil |
| Usuários iniciais na criação | 1 a 100 usuários ATIVOS distintos da mesma conta | Não é um número máximo de membros que um grupo pode conter |
| Lote de usuário assíncrono | Até 20 identificadores por padrão | Manter lotes no tamanho documentado de 20 usuários |
| Metadados assíncronos | Até 50 entradas e 1.000 caracteres de chave/valor combinados por padrão | Usar chaves de cadeia de caracteres e valores de cadeia de caracteres não nulos, com espaço para dados de correlação |
| Grupos personalizados ativos em uma conta | A criação verifica um limite de 15.000 | Peça ao administrador para revisar grupos personalizados não utilizados antes de solicitar outro |
| `filter.readOnly` | `true` ou `false` | Publicado nas listas de contas e grupos filhos |
| `filter.states` | `Active` ou `Deleted` | Um valor de filtro de estado publicado; diferencia maiúsculas de minúsculas |
| `filter.announcedGroupsOnly` | Booleano, padrão `false` | Publicado somente em solicitações de grupos de usuários do aluno |

Os valores de deslocamento e limite devem ser não negativos; use um limite positivo em solicitações normais. Nenhum deslocamento máximo para toda a família é publicado aqui. Não copie o teto de deslocamento da API do usuário nem trate a ausência de um teto publicado como capacidade de exportação ilimitada. Uma página grande sem inclusão não eleva um limite de ID explícito ou de lote de corpo de gravação.

IDs numéricas ausentes podem ser omitidas nos resultados da lista. Identificadores malformados, consultas inválidas, falhas de permissão e registros indisponíveis não são intercambiáveis. Uma resposta 200 vazia não prova que um catálogo fornecido, um usuário ou cada ID de grupo solicitada era válida.

### Incluir suporte por operação e função

Nenhuma operação nesta marca publica `include`. Os dois modelos de resposta não têm relacionamentos expansíveis. A tabela distingue uma operação sem suporte de uma operação sem suporte.

| Operação | Suporte a inclusão do aluno | Suporte a inclusão de administrador |
| --- | --- | --- |
| `GET /userGroups` | Operação sem suporte | Não compatível |
| `POST /userGroups` | Operação sem suporte | Não compatível |
| `GET /userGroups/search` | Operação sem suporte | Não compatível |
| `GET /userGroups/{id}` | Operação sem suporte | Não compatível |
| `PUT /userGroups/{id}` | Operação sem suporte | Não compatível |
| `DELETE /userGroups/{id}` | Operação sem suporte | Não compatível |
| `POST /userGroups/{id}/users` | Operação sem suporte | Não compatível |
| `DELETE /userGroups/{id}/users` | Operação sem suporte | Não compatível |
| `POST /async/userGroups/{id}/users` | Operação sem suporte | Não compatível |
| `DELETE /async/userGroups/{id}/users` | Operação sem suporte | Não compatível |
| `GET /userGroups/{userGroupId}/userGroups` | Operação sem suporte | Não compatível |
| `GET /users/{userId}/userGroups` | Sem suporte, somente para si mesmo | Não compatível |

Um valor `include` desconhecido pode ser ineficaz, em vez de rejeitado consistentemente. Não confie nela, espere uma matriz `included` ou tente recuperar membros do grupo usando um caminho de inclusão inventado. O limite geral de include-profundidade da API não cria um caminho válido para esses recursos.

### Ler as chaves de resposta exatas

| Informações | Grupo único | Lista de grupos ou lista de pesquisa |
| --- | --- | --- |
| Recurso principal | Objeto `data` | Cada entrada na matriz `data` |
| Identidade do recurso | `data.type` e `data.id` | `data[index].type` e `data[index].id` |
| Valores comuns | `data.attributes` | `data[index].attributes` |
| Continuação | Não é uma solicitação de detalhe paginado | `links.next` quando presente |
| Vinculação de recursos relacionados | Nenhum relacionamento publicado nestes modelos | Nenhum relacionamento publicado nestes modelos |
| Objetos relacionados expandidos | Nenhuma expansão `included` com suporte | Nenhuma expansão `included` com suporte |

`userCount` é um atributo, não uma lista de usuários. Uma matriz `data` de criação de corpo é uma entrada, não uma relação de resposta. Assíncrono `metadata` pertence ao lote enviado, não ao recurso de grupo.

Corresponder recursos por **(tipo, id)** ao manter um repositório de recursos. Um resultado de pesquisa e um grupo completo podem ter a mesma ID, mas tipos diferentes: `userGroupSearchResult` versus `userGroup`. Não substitua o grupo completo pelo registro de pesquisa menor apenas porque as IDs correspondem.

### Comece a limpar e, em seguida, recupere mais informações deliberadamente

1. Recupere a lista com suporte ou a operação de detalhes sem `include`. Confirme o chamador e leia os `type`, `id` e `attributes` principais.
2. Para obter uma ocorrência de pesquisa, use a ID do grupo retornada na operação group-detail do administrador. Esta é uma solicitação autorizada separada, não uma expansão de inclusão.
3. Para filhos imediatos, use o ponto de extremidade do grupo filho. Não suponha que ele retorne todos os descendentes ou crie um relacionamento de grupo em JSON.
4. Para membros efetivos, use a API de Usuário de administrador documentada separadamente `GET /userGroups/{userGroupId}/users`. Um aluno não pode usar uma inclusão para adquirir esse acesso somente de administrador.
5. Se um atributo estiver ausente, não crie um valor padrão nem conclua que o objeto subjacente não existe. Procure valores opcionais e indisponíveis e leia o recurso autorizado apropriado.

Não há caminhos de inclusão aninhados ou modelos de relacionamento polimórfico nesta família. A progressão correta é uma resposta limpa seguida pela solicitação suportada apropriada, não uma inclusão separada por pontos mais profunda.

Limpar chamada do administrador:

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups/73120
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Resposta reduzida ilustrativa:

```json
{
  "data": {
    "id": "73120",
    "type": "userGroup",
    "attributes": {
      "name": "Safety cohort",
      "readOnly": false,
      "state": "Active",
      "userCount": 2
    }
  }
}
```

Leia o nome do grupo de `data.attributes.name`. Nada nesta resposta é um vínculo `relationships.users` para expandir. Uma chave `relationships` ausente não significa que o grupo não tem membros ou nenhuma dependência configurada.

## Referência de campo de recurso

### Grupo de usuários

| Localização do JSON | Tipo | Significado e advertência |
| --- | --- | --- |
| `id` | String | ID do grupo retornada; não substitua por um nome, email ou UUID |
| `type` | String | `userGroup` |
| `attributes.name` | String | Nome do grupo |
| `attributes.description` | String | Descrição do grupo; pode estar ausente; o fallback de criação armazenado pode usar o nome |
| `attributes.dateCreated` | String | Carimbo de data/hora de criação no formato ISO 8601 quando retornado |
| `attributes.readOnly` | Booleano | Se o grupo é somente leitura; `false` sozinho não estabelece que toda gravação é permitida |
| `attributes.state` | String | Valores publicados `Active` e `Deleted` |
| `attributes.userCount` | Inteiro | Contagem de membros do grupo quando fornecida; não a lista de usuários diretos, um sinal de conclusão ou um total de paginação |

Ambas as referências de função aceitas publicam os mesmos campos de grupo, mas o acesso do chamador, a seleção e se os valores estão disponíveis ainda importam. Não presuma que cada resposta de gravação inclua estado, data de criação e contagem de usuários. Os rótulos de referência da API `userCount` foram impostos; os clientes ainda devem tratar sua ausência e não devem usá-los para provar que uma solicitação assíncrona foi concluída.

Somente os campos de criação/atualização documentados e as operações de associação são graváveis. Campos de resposta como `state`, `readOnly`, `dateCreated` e `userCount` não são uma interface de atualização geral. A exclusão usa sua própria operação.

### Resultado da pesquisa de grupo de usuários

| Localização do JSON | Tipo | Significado e advertência |
| --- | --- | --- |
| `id` | String | ID do grupo retornada pela pesquisa; use-a para uma solicitação de detalhes autorizada |
| `type` | String | `userGroupSearchResult`, não `userGroup` |
| `attributes.name` | String | Nome do resultado da pesquisa |
| `attributes.type` | String | Listado na referência, mas nunca preenchido em um resultado de pesquisa. Não exigir nem inferir permissões a partir dele |

A pesquisa não retorna a descrição, o estado, a capacidade de edição, a contagem de membros ou os relacionamentos completos do grupo como um registro garantido. Leia os detalhes do grupo antes de oferecer uma gravação.

### Identificadores assíncronos

A resposta assíncrona imediata é um objeto plano com `event_id`. Ele não tem envelope de grupo `data`. O webhook usa `events[index].eventId` para a correlação de eventos e `events[index].data.status` para o resultado relatado. Consulte [Rastrear conclusão assíncrona](#track-asynchronous-completion) para obter o exemplo de navegação completo.

## Ponto de Extremidade 1

**GET /userGroups**

`GET /userGroups` recupera grupos para a conta. Use-a para selecionar um público, inspecionar o estado e a capacidade de edição ou recuperar um pequeno conjunto de IDs de grupo conhecidas. Não é um ponto de extremidade de descoberta do aluno.

| Contexto | Permissão | Taxa publicada | Disponibilidade |
| --- | --- | --- | --- |
| Aluno | Nenhum para esta operação | Não se aplica | Sem suporte |
| Administrador | `admin:read` | Não publicado | Leitura de grupo com escopo de conta |

### Parâmetros

| Parâmetro | Localização / tipo | Obrigatório/padrão | Significado e valores permitidos |
| --- | --- | --- | --- |
| `page[offset]` | Consulta/inteiro | Opcional / 0 | Deslocamento inicial; não negativo |
| `page[limit]` | Consulta/inteiro | Opcional/10 | Tamanho da página; use 10 inicialmente; consulte a observação sobre o limite de não inclusão |
| `ids` | IDs de consulta/separados por vírgula | Opcional | No máximo 10 IDs de grupo; a paginação comum não é respeitada quando fornecida |
| `sort` | Consulta/cadeia de caracteres | Opcional / `name` | `name`, `-name`, `dateCreated`, `-dateCreated` |
| `filter.readOnly` | Consulta/cadeia de caracteres | Opcional | `true` para grupos somente leitura; `false` para grupos editáveis |
| `filter.states` | Consulta/cadeia de caracteres | Opcional | `Active` ou `Deleted` |
| `catalogId` | Consulta/cadeia de caracteres | Opcional | Restringir seleção a grupos associados ao catálogo |
| Corpo da solicitação | Nenhum | Não se aplica | Não enviar JSON para esta GET |

### Limpar solicitação e resposta

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups?page[limit]=10
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Resposta 200 reduzida ilustrativa:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/userGroups?page[offset]=0&page[limit]=10"
  },
  "data": [
    {
      "id": "73120",
      "type": "userGroup",
      "attributes": {
        "name": "Safety cohort",
        "description": "Learners included in the safety onboarding cohort",
        "dateCreated": "2026-01-15T09:00:00.000Z",
        "readOnly": false,
        "state": "Active",
        "userCount": 2
      }
    }
  ]
}
```

Chamada filtrada para grupos editáveis ativos:

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups?filter.readOnly=false&filter.states=Active&sort=name&page[limit]=10
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Chamada de ID conhecida, mantida separada da filtragem e paginação:

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups?ids=73120,73121
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Paginação, classificação e inclusões

Use a paginação de deslocamento para uma lista comum e siga `links.next` quando presente. A classificação padrão é nome crescente; classificações de data de criação também são suportadas. Solicitações com `ids` ignoram paginação comum. Não há suporte para expansão `include`.

**Observação de combinação de parâmetros:** os filtros podem ser ignorados quando `ids` é fornecido. Não dependa de `ids` combinado com `catalogId`, `filter.readOnly` ou `filter.states` para impor sua seleção. Use uma pesquisa somente por IDs e inspecione atributos retornados ou faça uma solicitação filtrada separada. Os filtros não são um limite de autorização.

### Erros, advertências e confirmação

- Muitas IDs, um tamanho de página inválido, valores de paginação negativos e valores de classificação/filtro sem suporte são erros de solicitação. Consulte [Erros de consulta e paginação](#query-and-pagination-errors).
- Uma ID numérica válida sem um grupo de contas correspondente pode ser omitida de um resultado de IDs. Comparar as IDs solicitadas com as IDs retornadas; não trate uma lista parcial como prova de que todas foram encontradas.
- Uma lista vazia filtrada por catálogo não é prova de que a ID do catálogo era válida. Confirme o catálogo separadamente.
- Sem `filter.states`, a lista inclui grupos no estado Excluído. Especifique `filter.states=Active` quando seu fluxo de trabalho exigir grupos ativos.
- Uma contagem de grupo não é uma lista de membros diretos. Use a API de usuário relacionada quando precisar de membros efetivos.

1. **Desenvolvedor:** confirme os parâmetros, valores, tamanho de página e função exatos; tente novamente somente após corrigir uma solicitação inválida.
2. **Administrador:** verifique **Usuários > Grupos de Usuários** e verifique a configuração **Compartilhar Internamente** do catálogo selecionado se `catalogId` for usado.
3. **Administrador de Integração:** verifique as permissões do aplicativo quando a solicitação não estiver autorizada. Um autor não pode conceder acesso de leitura em grupo.

## Ponto de Extremidade 2

**POST /userGroups**

`POST /userGroups` cria um grupo personalizado editável com uma lista inicial de usuários diretos. Isso não cria um grupo gerado automaticamente nem aceita os critérios de regra completos da interface do usuário.

| Contexto | Permissão | Taxa publicada | Disponibilidade |
| --- | --- | --- | --- |
| Aluno | Nenhum para esta operação | Não se aplica | Sem suporte |
| Administrador | `admin:write` | Não publicado | Criar um grupo personalizado de conta |

### Parâmetros e campos de corpo

| Parâmetro ou campo | Localização / tipo | Obrigatório/padrão | Significado |
| --- | --- | --- | --- |
| Corpo da solicitação | objeto JSON | Obrigatório | Objeto plano; sem wrapper `attributes` |
| `name` | Corpo / string | Obrigatório | Nome do grupo não vazio |
| `description` | Corpo / string | Opcional | Descrição; a descrição armazenada omitida/vazia pode retornar ao nome |
| `data` | Corpo/matriz | Obrigatório | 1 a 100 identificadores de usuário distintos |
| `data[index].type` | Corpo / string | Obrigatório | Exatamente `user` |
| `data[index].id` | Corpo / string | Obrigatório | ID numérica de um usuário ATIVO na mesma conta |
| Parâmetros de caminho ou consulta | Nenhum publicado | Não se aplica | Não adicionar uma ID de grupo, estado ou definição de regra |

### Pré-requisitos e valores para substituir

1. **Administrador de Integração:** confirme se o aplicativo tem permissão de gravação de administrador e um token autorizado para a conta pretendida.
2. **Administrador:** confirme se os usuários estão ATIVOS na mesma conta. Escolha IDs distintas e confirme se a conta tem espaço para outro grupo personalizado ativo.
3. Substitua `48213` e `48214` por essas IDs de usuário. Substitua o nome e a descrição da amostra pelos detalhes do grupo desejado.
4. Revise o público antes de enviar a solicitação. Esta operação cria um novo grupo; um nome não é uma chave de solicitação duplicada verificada.

Método e caminho:

```http
POST https://learningmanager.adobe.com/primeapi/v2/userGroups
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Corpo JSON autônomo:

```json
{
  "name": "Safety cohort",
  "description": "Learners included in the safety onboarding cohort",
  "data": [
    {
      "type": "user",
      "id": "48213"
    },
    {
      "type": "user",
      "id": "48214"
    }
  ]
}
```

### Resposta e confirmação

Êxito é **201 Criado**, com um recurso `userGroup`. A ID do grupo criado é retornada pelo ALM. Não a escolha nem reutilize a ID de grupo de amostra abaixo.

Resposta reduzida ilustrativa:

```json
{
  "data": {
    "id": "73120",
    "type": "userGroup",
    "attributes": {
      "name": "Safety cohort",
      "description": "Learners included in the safety onboarding cohort",
      "readOnly": false
    }
  }
}
```

1. Grave o `data.id` retornado e confirme `data.type=userGroup`.
2. Ler `GET /userGroups/{id}` usando a ID retornada e o token de leitura de um administrador autorizado. Confirme o nome armazenado, a descrição, o estado e a capacidade de edição.
3. Confirmar membros efetivos por meio da API de Usuário relacionada ou do **Administrador > Usuários > Grupos de Usuários** e do **Não do grupo. da entrada de Pessoas**. Se uma exibição de associação separada não tiver sido atualizada, verifique-a novamente antes de enviar solicitações de criação de duplicatas.

O limite inicial de usuário não é um limite permanente de tamanho de grupo. O grupo é criado como editável e personalizado; `state`, `readOnly`, `dateCreated`, `userCount`, critérios de grupo e grupos filho não são campos de criação controlados pelo chamador. Uma resposta de gravação não precisa conter todos os campos retornados por uma leitura de detalhes posterior.

### Paginação, classificação e inclusões

Não aplicável à criação. Não há nenhum parâmetro `include` ou variante somente consulta desta solicitação.

### Erros e advertências

A presença do nome e a lista inicial são verificadas antes da qualificação da associação do usuário. Os identificadores devem conter um tipo e uma ID, usar `type=user`, ficar dentro de 100 entradas, usar IDs de cadeias de caracteres numéricas e resolver para o número solicitado de usuários ATIVOS da mesma conta. Portanto, IDs duplicadas podem falhar na verificação da contagem de usuários.

Consulte [Erros de criação](#creation-errors) e [Erros de corpo e identificador](#body-and-identifier-errors). Os comprimentos máximos exatos de nome/descrição e uma política de nome duplicado não são especificados aqui; não crie uma garantia de exclusividade ou desduplicação ao redor deles.

**Observação de referência da API:** a referência pode listar HTTP 200 e omitir a restrição inicial de usuário necessária. Prepare-se para a resposta 201 e use o corpo plano acima, incluindo os usuários necessários.

## Ponto de Extremidade 3

**GET /userGroups/search**

`GET /userGroups/search` recupera resultados de pesquisa de nome de grupo leve. Use-o para um fluxo de seleção do administrador e, em seguida, leia os detalhes do grupo selecionado antes de executar uma ação.

| Contexto | Permissão | Taxa publicada | Disponibilidade |
| --- | --- | --- | --- |
| Aluno | Nenhum para esta operação | Não se aplica | Sem suporte |
| Administrador | `admin:read` | Não publicado | Pesquisa de grupo de contas |

### Parâmetros

| Parâmetro | Localização / tipo | Obrigatório/padrão | Significado e valores permitidos |
| --- | --- | --- | --- |
| `page[cursor]` | Consulta/cadeia de caracteres | Opcional | Cursor de continuação retornado; omitir na primeira solicitação |
| `page[limit]` | Consulta/inteiro | Opcional/10 | Tamanho da página; usar 10 inicialmente |
| `nameStartsWith` | Consulta/cadeia de caracteres | Opcional | Texto a ser procurado nos nomes dos grupos |
| `sort` | Consulta/cadeia de caracteres | Opcional / `name` | `name` ou `-name` |
| Corpo da solicitação | Nenhum | Não se aplica | Sem corpo JSON |

### Limpar solicitação e resposta

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups/search?nameStartsWith=Safety&page[limit]=10&sort=name
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Resposta 200 reduzida ilustrativa:

```json
{
  "data": [
    {
      "id": "73120",
      "type": "userGroupSearchResult",
      "attributes": {
        "name": "Safety cohort"
      }
    }
  ]
}
```

Uma solicitação detalhada subsequente usa a ID de grupo retornada:

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups/73120
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Paginação, classificação e inclusões

A pesquisa usa **paginação do cursor**, não `page[offset]`. Siga `links.next` quando presente ou copie seu cursor retornado exatamente na mesma solicitação de pesquisa. Mantenha a consulta, a função, a conta, o tamanho da página e a classificação inalterados durante a continuação. Não há suporte para expansão de inclusão.

O parâmetro se chama `nameStartsWith`, enquanto a referência descreve a contenção de nome. Não se deve assumir a correspondência exata de prefixo, maiúsculas/minúsculas, tokenização e subcadeia de caracteres. O Inspect retornou nomes e testou os termos de pesquisa de que seu aplicativo precisa na conta de destino. Esta pesquisa não é uma verificação de exclusividade de nome exato.

### Erros, advertências e confirmação

- Procure valores de limites e classificação inválidos conforme descrito em [Erros de consulta e paginação](#query-and-pagination-errors).
- Mantenha o cursor retornado intacto. O texto exato do erro de cursor malformado/expirado não está especificado aqui; reinicie a pesquisa se a continuação não puder mais ser usada.
- Não exigir `attributes.type` ou metadados de grupo completos em um resultado de pesquisa. Ler o grupo selecionado.
- Uma ocorrência na pesquisa não é prova de que o grupo está ativo, editável, preenchido ou com permissão para a gravação proposta.
- Os resultados de pesquisa e de detalhes de grupo não devem ser tratados como um instantâneo atômico.

1. **Desenvolvedor:** verifique a consulta e os nomes retornados, mantenha o cursor correto e leia separadamente a ID do grupo selecionado.
2. **Administrador:** confirme o grupo em **Usuários > Grupos de Usuários** se um resultado estiver ausente, obsoleto, excluído ou inadequado para o fluxo de trabalho pretendido.
3. **Administrador de Integração:** verifique a concessão de leitura do administrador do aplicativo para solicitações não autorizadas. Não altere as regras de grupo para reparar um cursor malformado.

## Ponto de Extremidade 4

**GET /userGroups/{id}**

`GET /userGroups/{id}` recupera um grupo no contexto de conta do administrador. Use-o para confirmar os metadados do grupo antes ou depois de uma gravação.

| Contexto | Permissão | Taxa publicada | Disponibilidade |
| --- | --- | --- | --- |
| Aluno | Nenhum para esta operação | Não se aplica | Não suportado, incluindo os próprios grupos de alunos |
| Administrador | `admin:read` | Não publicado | Detalhes do grupo de contas |

### Parâmetros

| Parâmetro | Localização / tipo | Obrigatório/padrão | Significado |
| --- | --- | --- | --- |
| `id` | Caminho / cadeia de caracteres | Obrigatório | ID do grupo retornada pelo ALM para a conta |
| Corpo da solicitação | Nenhum | Não se aplica | Sem corpo JSON |
| Parâmetros de consulta | Nenhum publicado para esta operação | Não se aplica | Sem expansão de paginação, classificação ou inclusão |

### Limpar solicitação e resposta

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups/73120
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Resposta 200 reduzida ilustrativa:

```json
{
  "data": {
    "id": "73120",
    "type": "userGroup",
    "attributes": {
      "name": "Safety cohort",
      "description": "Learners included in the safety onboarding cohort",
      "dateCreated": "2026-01-15T09:00:00.000Z",
      "readOnly": false,
      "state": "Active",
      "userCount": 2
    }
  }
}
```

### Paginação, classificação e inclusões

Não aplicável a esta leitura de recurso único. Uma contagem não é uma lista de membros incorporada. Use o ponto de extremidade do grupo filho para filhos imediatos e a API de usuário relacionada para membros efetivos; não há caminho de inclusão para nenhum deles aqui.

### Erros, advertências e confirmação

Uma ID de grupo numérico ausente ou de outra conta produz um erro de objeto não encontrado, normalmente HTTP **400** com `code=OBJECT_DOESNT_EXIST` e título `Object doesn't exist`. Não presuma HTTP 404. Consulte [Existência do grupo e erros de estado](#group-existence-and-state-errors).

Um grupo legível ainda pode ser Excluído ou somente leitura. A legibilidade não autoriza alterações de metadados, exclusão de grupo ou alterações de associação direta. Confirme o destino exato antes de gravar e verifique novamente após uma resposta ambígua.

1. **Desenvolvedor:** use a ID de grupo retornada inalterada e a conta regional correta. Distingue um objeto ausente de um texto de identificador malformado.
2. **Administrador:** localize o grupo em **Usuários > Grupos de Usuários** e confirme seu estado e adequação para a operação.
3. **Administrador de Integração:** corrija a autorização de conta do aplicativo ou leia a permissão quando necessário. Um autor não pode substituir o acesso de grupo.

## Ponto de Extremidade 5

**PUT /userGroups/{id}**

`PUT /userGroups/{id}` altera o nome e/ou a descrição de um grupo personalizado editável. Ela não substitui a associação e não é uma atualização geral de cada campo retornado por uma leitura de grupo.

| Contexto | Permissão | Taxa publicada | Disponibilidade |
| --- | --- | --- | --- |
| Aluno | Nenhum para esta operação | Não se aplica | Sem suporte |
| Administrador | `admin:write` | Não publicado | Grupos personalizados editáveis que não estão excluídos |

### Parâmetros e campos de corpo

| Parâmetro ou campo | Localização / tipo | Obrigatório/padrão | Significado |
| --- | --- | --- | --- |
| `id` | Caminho / cadeia de caracteres | Obrigatório | ID do grupo de destino |
| Corpo da solicitação | objeto JSON | Obrigatório | Objeto plano que contém os campos compatíveis a serem alterados |
| `name` | Corpo / string | Opcional | Novo nome não vazio, quando fornecido |
| `description` | Corpo / string | Opcional | Nova descrição; não confie em texto nulo ou vazio para limpá-lo |
| `data` | Corpo | Não permitido quando não nulo | A associação deve usar as operações dedicadas de adição/remoção |
| Parâmetros de consulta | Nenhum publicado | Não se aplica | Sem paginação, classificação ou expansão de inclusão |

### Pré-requisitos e valores para substituir

1. **Administrador:** leia o grupo e confirme se ele é um grupo personalizado editável na conta correta, e não Excluído. Verifique **Usuários > Grupos de Usuários** quando não tiver certeza.
2. **Administrador de Integração:** confirme a permissão de gravação do administrador do aplicativo. Uma concessão de leitura é insuficiente para esta solicitação.
3. Substitua `73120` pela ID do grupo pretendido. Substitua o nome/descrição da amostra por valores aprovados. Envie pelo menos um valor compatível que você pretende alterar.
4. Não inclua um wrapper `id` ou `type`, dados de associação, critérios, estado ou contagens no corpo.

Método e caminho:

```http
PUT https://learningmanager.adobe.com/primeapi/v2/userGroups/73120
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Corpo JSON autônomo:

```json
{
  "name": "Safety cohort - West",
  "description": "Learners included in the western region safety cohort"
}
```

### Resposta e confirmação

O êxito é **200 OK**, com um recurso de grupo. Resposta reduzida ilustrativa:

```json
{
  "data": {
    "id": "73120",
    "type": "userGroup",
    "attributes": {
      "name": "Safety cohort - West",
      "description": "Learners included in the western region safety cohort",
      "readOnly": false
    }
  }
}
```

1. Confirme se a resposta `data.id` é igual à ID do grupo de caminhos.
2. Leia `GET /userGroups/73120` com permissão de leitura do administrador e confirme os valores armazenados.
3. Peça ao administrador para verificar o nome e a descrição do grupo em **Usuários > Grupos de Usuários** se o resultado exibido for diferente.

Os campos omitidos permanecem inalterados. A descrição nula ou vazia não é uma operação de limpeza confiável. Um objeto vazio não é uma solicitação de alteração útil e pode deixar o grupo inalterado. Não use apenas uma resposta 200 como prova de que um campo sem suporte foi aplicado.

### Paginação, classificação e inclusões

Não aplicável. Esta operação não publica nenhum `include`. Faça o acompanhamento com uma GET de detalhes autorizada para confirmar o resultado.

### Erros e advertências

Um campo `data` não nulo é rejeitado antes das verificações de estado do grupo existente, mesmo se `data` for `[]`. Um nome em branco fornecido foi rejeitado. As verificações de grupo exigem um grupo existente, um estado não Excluído, capacidade de edição e um tipo de grupo personalizado.

Consulte [Erros de corpo e identificador](#body-and-identifier-errors) e [Existência do grupo e erros de estado](#group-existence-and-state-errors). Se uma resposta mencionar o tipo de grupo `HIGHER`, escolha um grupo personalizado com suporte; este não é um campo para enviar ou uma função que você pode conceder.

A interface do administrador pode oferecer suporte à edição de regras além desta operação. Use essa interface quando precisar de alterações nos critérios de inclusão/exclusão. Não invente uma rota de PATCH ou converta esse corpo de PUT em uma carga no estilo da API do usuário.

## Ponto de Extremidade 6

**DELETE /userGroups/{id}**

`DELETE /userGroups/{id}` exclui um grupo personalizado editável alterando seu estado para Excluído. Esse é o gerenciamento do ciclo de vida do grupo, não a exclusão de seus usuários ou uma remoção de dados do usuário.

| Contexto | Permissão | Taxa publicada | Disponibilidade |
| --- | --- | --- | --- |
| Aluno | Nenhum para esta operação | Não se aplica | Sem suporte |
| Administrador | `admin:write` | Não publicado | Grupos personalizados editáveis que ainda não estão excluídos |

### Parâmetros

| Parâmetro | Localização / tipo | Obrigatório/padrão | Significado |
| --- | --- | --- | --- |
| `id` | Caminho / cadeia de caracteres | Obrigatório | Grupo a ser excluído |
| Corpo da solicitação | Nenhum | Não se aplica | **Nenhum corpo** |
| Parâmetros de consulta | Nenhum publicado | Não se aplica | Sem paginação, classificação ou inclusão |

### Pré-requisitos e valores para substituir

1. **Administrador:** confirme a finalidade, o estado atual e a capacidade de edição do grupo em **Usuários > Grupos de Usuários**. Revise o compartilhamento, as recomendações, as atribuições e os relatórios de catálogos dependentes antes de excluir o público-alvo.
2. **Administrador de Integração:** confirme a permissão de gravação do administrador e a autorização correta da conta.
3. Substitua `73120` pela ID de grupo e obtenha a aprovação apropriada do operador. Não use esta solicitação para remover membros selecionados.

Solicitação, com **nenhum corpo**:

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/userGroups/73120
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Resposta de êxito:

```http
HTTP/1.1 204 No Content
```

### Confirmação

1. Trate 204 sem corpo como sucesso; não tente analisar um objeto JSON de grupo a partir dele.
2. Leia os detalhes do grupo ou recupere Grupos excluídos com uma solicitação de leitura de administrador autorizado para confirmar seu estado.
3. Peça ao administrador para confirmar o resultado desejado em **Usuários > Grupos de Usuários** e revisar a configuração de downstream afetada. Não presuma que a deleção tenha sido revertida a cada inscrição ou atribuição anterior.

### Paginação, classificação e inclusões

Não aplicável. Não há nenhum recurso de resposta a ser expandido e não há suporte para `include`.

### Erros e advertências

O grupo deve existir na conta, não deve ainda ser Excluído, ser editável e ser um grupo personalizado com suporte. A repetição da exclusão pode retornar um erro de Grupo excluído em vez de outro erro 204. Verifique o estado após uma resposta incerta antes de tentar novamente.

Consulte [Existência do grupo e erros de estado](#group-existence-and-state-errors). A referência de API pode listar HTTP 200; tratar a resposta 204 sem conteúdo mostrada aqui. Nenhuma operação de restauração foi publicada nesta família, portanto, não crie uma reversão que simplesmente grave `state=Active`.

## Ponto de Extremidade 7

**POST /userGroups/{id}/users**

`POST /userGroups/{id}/users` adiciona usuários existentes às inclusões diretas do grupo. Use-a para pequenas alterações de associação administrativa interativa. Ele não adiciona outro grupo como filho nem substitui as regras de inclusão/exclusão.

| Contexto | Permissão | Taxa publicada | Disponibilidade |
| --- | --- | --- | --- |
| Aluno | Nenhum para esta operação | Não se aplica | Sem suporte |
| Administrador | `admin:write` | Não publicado | Grupos editáveis e não excluídos existentes |

### Parâmetros e campos de corpo

| Parâmetro ou campo | Localização / tipo | Obrigatório/padrão | Significado |
| --- | --- | --- | --- |
| `id` | Caminho / cadeia de caracteres | Obrigatório | ID do grupo de destino |
| Corpo da solicitação | objeto JSON | Obrigatório | Contém uma matriz `data` não vazia |
| `data` | Corpo/matriz | Obrigatório | Identificadores de recursos do usuário; usar IDs distintas |
| `data[index].type` | Corpo / string | Obrigatório | Exatamente `user` |
| `data[index].id` | Corpo / string | Obrigatório | ID numérica de um usuário válido na conta |
| Parâmetros de consulta | Nenhum publicado | Não se aplica | Sem paginação, classificação ou inclusão |

### Pré-requisitos e valores para substituir

1. **Administrador:** inspecione as inclusões e exclusões diretas do grupo de destino em **Usuários > Grupos de Usuários**. O grupo deve ser editável e não Excluído.
2. Confirme se os registros de usuário são válidos e estão disponíveis na conta. A adição rejeita usuários excluídos. Não use endereços de email ou UUIDs como IDs.
3. **Administrador de Integração:** confirme a permissão de gravação do administrador.
4. Substitua `73120` pela ID do grupo e `48215` pelo usuário a ser adicionado. Não envie um usuário já incluído explicitamente como membro direto por meio desta operação síncrona.

Método e caminho:

```http
POST https://learningmanager.adobe.com/primeapi/v2/userGroups/73120/users
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Corpo JSON autônomo:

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

Resposta de êxito:

```http
HTTP/1.1 204 No Content
```

### Confirmação

1. Aceite uma resposta 204 sem tentar analisar o JSON.
2. Leia membros efetivos por meio da API de Usuário `GET /userGroups/{userGroupId}/users` relacionada ou abra **Usuários > Grupos de Usuários** e selecione o **Não do grupo. da entrada de Pessoas**.
3. Se o usuário não for exibido, peça ao administrador para inspecionar as regras de inclusão e exclusão do grupo. Uma inclusão direta não deve ser usada para prometer que uma exclusão configurada foi substituída.
4. Após um tempo limite, inspecione a associação antes de repetir o POST; a API síncrona pode rejeitar um usuário já incluído diretamente.

### Paginação, classificação e inclusões

Não aplicável à gravação. Não há suporte para `include`. Uma leitura usada para confirmação tem sua própria paginação, que deve ser seguida para localizar o usuário.

### Erros e advertências

As verificações da estrutura do corpo e do tipo de identificador podem falhar antes das verificações da existência do grupo/estado. O grupo e os usuários devem ser válidos, a lista não deve estar vazia e todos os registros de usuário fornecidos devem ser resolvidos. A adição síncrona rejeita IDs já incluídas diretamente com `INVALID_EXISTENT_USERIDS` e usuários excluídos com `INVALID_UNPORCESSABLE_USER`. Preserve esses identificadores exatos ao manipular um erro.

Consulte [Erros de corpo e identificador](#body-and-identifier-errors), [Erros de existência e estado de grupo](#group-existence-and-state-errors) e [Erros de associação](#membership-errors).

Um limite de lote de associação síncrona não foi especificado aqui. Não copie o limite de criação de 100 ou o limite assíncrono de 20 como uma permissão síncrona garantida. Use pequenas solicitações testadas ou o fluxo de trabalho em lote assíncrono documentado. A referência pode listar HTTP 200; a adição síncrona bem-sucedida retorna no-content 204.

## Ponto de Extremidade 8

**DELETE /userGroups/{id}/users**

`DELETE /userGroups/{id}/users` remove usuários das inclusões diretas do grupo. Não é uma operação de exclusão de usuário e não cria uma regra de exclusão para usuários herdados por meio dos grupos incluídos.

| Contexto | Permissão | Taxa publicada | Disponibilidade |
| --- | --- | --- | --- |
| Aluno | Nenhum para esta operação | Não se aplica | Sem suporte |
| Administrador | `admin:write` | Não publicado | Grupos editáveis não excluídos existentes com os usuários diretos especificados |

### Parâmetros e campos de corpo

| Parâmetro ou campo | Localização / tipo | Obrigatório/padrão | Significado |
| --- | --- | --- | --- |
| `id` | Caminho / cadeia de caracteres | Obrigatório | ID do grupo de destino |
| Corpo da solicitação | objeto JSON | Obrigatório | O DELETE **requer um corpo** nesta operação de associação |
| `data` | Corpo/matriz | Obrigatório | Lista não vazia de identificadores de usuário direto a serem removidos |
| `data[index].type` | Corpo / string | Obrigatório | Exatamente `user` |
| `data[index].id` | Corpo / string | Obrigatório | ID de usuário numérico; deve ser resolvido e incluído diretamente |
| Parâmetros de consulta | Nenhum publicado | Não se aplica | Sem paginação, classificação ou inclusão |

### Pré-requisitos e valores para substituir

1. **Administrador:** verifique o grupo em **Usuários > Grupos de Usuários**. Confirme se cada usuário solicitado está incluído diretamente, e não apenas um membro efetivo por meio de um filho ou outro grupo incluído.
2. Certifique-se de que a remoção não deixará um grupo sem usuários diretos e sem grupos incluídos. Se todo o público não for mais necessário, revise o fluxo de trabalho de exclusão de grupo em separado, em vez de remover seu último usuário direto.
3. **Administrador de Integração:** confirme a permissão de gravação do administrador e garanta que qualquer proxy/cliente preserve os corpos de solicitação de DELETE.
4. Substitua `73120` pela ID do grupo e `48215` por um usuário diretamente incluído a ser removido. Os usuários/grupos restantes devem atender aos requisitos não vazios do grupo.

Método e caminho:

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/userGroups/73120/users
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Corpo JSON autônomo:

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

Resposta de êxito:

```http
HTTP/1.1 204 No Content
```

### Confirmação

1. Tratar o 204 sem um corpo de resposta como uma atualização de inclusão direta bem-sucedida.
2. Peça ao administrador para inspecionar os usuários diretos e os membros efetivos do grupo ou use a API de usuário relacionada para ler a associação efetiva.
3. Se o usuário continuar sendo um membro efetivo, verifique os grupos incluídos e outros critérios aplicáveis. Não remova repetidamente a mesma ID direta para tentar substituir a associação herdada.
4. Para obter uma exceção necessária, o administrador deve usar a interface de usuário de regra de grupo com suporte e revisar as exclusões. Não fabrique uma carga de exclusão para esta API.

### Paginação, classificação e inclusões

Não aplicável à gravação. Não há suporte para expansão `include`. Siga a paginação da leitura de confirmação.

### Erros e advertências

Erros comuns incluem uma matriz `data` vazia ou malformada, IDs inválidas/indisponíveis, um grupo ausente/Excluído/somente leitura, usuários que não estão na lista direta e uma remoção que deixaria um grupo somente direto vazio. Consulte [Erros de associação](#membership-errors).

A operação síncrona pode rejeitar IDs ausentes de inclusões diretas, mesmo que elas apareçam na associação efetiva. Ele também pode rejeitar uma remoção repetida; não assuma que cada solicitação de DELETE é um no-op idempotente. A regra de usuário inicial ATIVE-only da criação não é uma instrução geral de cada verificação de remoção.

Um teto de lote síncrono não foi especificado aqui. Use pequenas solicitações que foram testadas para sua conta e use a operação assíncrona quando seu modelo de lote/resultado se adequar à integração. A referência de API pode listar HTTP 200; uma remoção síncrona bem-sucedida retorna 204 sem corpo.

## Ponto de Extremidade 9

**POST /async/userGroups/{id}/users**

`POST /async/userGroups/{id}/users` envia um lote que adiciona usuários para direcionar inclusões de forma assíncrona. Use-a quando sua integração puder rastrear o envio e aguardar um resultado de conclusão separado.

| Contexto | Permissão | Taxa publicada | Disponibilidade |
| --- | --- | --- | --- |
| Aluno | Nenhum para esta operação | Não se aplica | Sem suporte |
| Administrador | `admin:write` | 500 solicitações por hora | Enviar adições de associação a um grupo editável não excluído |

### Parâmetros e campos de corpo

| Parâmetro ou campo | Localização / tipo | Obrigatório/padrão | Significado |
| --- | --- | --- | --- |
| `id` | Caminho / cadeia de caracteres | Obrigatório | ID do grupo de destino |
| Corpo da solicitação | objeto JSON | Obrigatório | `data` obrigatório e `metadata` opcional |
| `data` | Corpo/matriz | Obrigatório | 1 a 20 identificadores de usuário; usar IDs distintas |
| `data[index].type` | Corpo / string | Obrigatório | Exatamente `user` |
| `data[index].id` | Corpo / string | Obrigatório | ID numérica de um usuário de conta válido; adição rejeita usuários excluídos |
| `metadata` | Corpo/objeto | Opcional | Informações de correlação; até 50 entradas e 1.000 caracteres de chave/valor combinados por padrão |
| `metadata.event_id` | Corpo / cadeia de caracteres não em branco | UUID opcional/gerado | Identificador de correlação do chamador quando fornecido como uma cadeia de caracteres que não está em branco |
| Parâmetros de consulta | Nenhum publicado | Não se aplica | Sem paginação, classificação ou inclusão |

Use valores de metadados de cadeia de caracteres não nulos. Os valores que não são de sequência de caracteres podem ser convertidos em sequências de caracteres, e os metadados malformados/que não são de objeto não são uma maneira suportada de preservar o estado do seu aplicativo. Os padrões de lote e metadados do usuário podem estar sujeitos às configurações do serviço da conta; não crie acima do tamanho documentado de 20 usuários.

### Pré-requisitos e valores para substituir

1. **Administrador:** confirme se o grupo de destino é editável e não Excluído, inspecione seus critérios e confirme as IDs de usuário na conta.
2. **Administrador de Integração:** confirme a permissão de gravação do administrador e configure o webhook de conclusão de adição antes de confiar nos resultados assíncronos.
3. **Desenvolvedor:** mantenha o grupo, a ação, os usuários e a ID de correlação desejados antes de enviar a solicitação.
4. Substitua `73120` e `48215` pelas IDs desejadas. Substitua o UUID fictício e o valor `sourceSystem` pelas suas próprias informações de correlação não sensíveis, ou omita `metadata` para permitir que o ALM gere o identificador.

Método e caminho:

```http
POST https://learningmanager.adobe.com/primeapi/v2/async/userGroups/73120/users
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Corpo JSON autônomo:

```json
{
  "metadata": {
    "event_id": "5d284c3c-846f-4e48-83f4-5b3fcf4a1f20",
    "sourceSystem": "Example HR"
  },
  "data": [
    {
      "type": "user",
      "id": "48215"
    }
  ]
}
```

### Resposta e confirmação imediatas

Uma resposta ilustrativa de envio **200 OK**:

```json
{
  "event_id": "5d284c3c-846f-4e48-83f4-5b3fcf4a1f20"
}
```

1. Registrar o `event_id` retornado. Não é um recurso do `userGroup`, uma ID da API de Trabalhos ou uma prova de associação concluída.
2. Aguarde `RESPONSE:ASYNCAPI_USERGROUP_USER_ADDED` e correlacione seu `eventId` com este envio.
3. Inspect o status relatado. Manipular uma falha sem marcar o lote como concluído.
4. Confirme a associação efetiva final por meio da API de usuário ou da interface do administrador relacionada quando o fluxo de trabalho exigir. Siga o [fluxo de trabalho de conclusão assíncrona](#track-asynchronous-completion).

### Paginação, classificação e inclusões

Não aplicável. Divida as alterações desejadas maiores em lotes separados de até 20 usuários e rastreie cada lote individualmente. Não há expansão `include` ou ordem de conclusão de lote garantida descrita aqui.

### Erros e advertências

Estrutura de corpo inválida, usuários inválidos e falhas de estado/capacidade de edição do grupo podem rejeitar uma solicitação antes do envio. As verificações de tamanho de lote e metadados podem retornar HTTP 400 com `Model size exceeded`, `Metadata counts exceeded` ou `Metadata size exceeded`. Consulte [Erros de validação de solicitação assíncrona](#async-request-validation-errors).

Diferentemente da adição síncrona, a adição assíncrona não rejeita a solicitação simplesmente porque uma ID já está em inclusões diretas. Esta não é uma garantia geral de solicitação duplicada. A reutilização de `event_id` não é um mecanismo de idempotência documentado, e o envio de alterações de adição/remoção sobrepostas pode dificultar a interpretação dos resultados.

Após a aceitação, o grupo pode alterar antes do processamento. Um resultado posterior de Excluído/somente leitura/grupo ausente é uma falha de conclusão, não uma contradição de envio bem-sucedido. Não tente novamente um envio incerto cegamente.

## Ponto de Extremidade 10

**DELETE /async/userGroups/{id}/users**

`DELETE /async/userGroups/{id}/users` envia a remoção de usuários de inclusões diretas. A forma do corpo corresponde à adição assíncrona, mas o evento de ação e conclusão é diferente.

| Contexto | Permissão | Taxa publicada | Disponibilidade |
| --- | --- | --- | --- |
| Aluno | Nenhum para esta operação | Não se aplica | Sem suporte |
| Administrador | `admin:write` | 500 solicitações por hora | Enviar remoções de inclusão direta para um grupo editável não excluído |

### Parâmetros e campos de corpo

| Parâmetro ou campo | Localização / tipo | Obrigatório/padrão | Significado |
| --- | --- | --- | --- |
| `id` | Caminho / cadeia de caracteres | Obrigatório | ID do grupo de destino |
| Corpo da solicitação | objeto JSON | Obrigatório | O DELETE **não requer um corpo** |
| `data` | Corpo/matriz | Obrigatório | 1 a 20 identificadores de usuário; usar IDs distintas |
| `data[index].type` | Corpo / string | Obrigatório | Exatamente `user` |
| `data[index].id` | Corpo / string | Obrigatório | ID numérica do usuário que resolve na conta |
| `metadata` | Corpo/objeto | Opcional | Até 50 entradas e 1.000 caracteres de chave/valor combinados por padrão; use strings não nulas |
| `metadata.event_id` | Corpo / cadeia de caracteres não em branco | UUID opcional/gerado | Identificador de correlação do chamador |
| Parâmetros de consulta | Nenhum publicado | Não se aplica | Sem paginação, classificação ou inclusão |

### Pré-requisitos e valores para substituir

1. **Administrador:** confirme as remoções diretas pretendidas e verifique se os usuários permanecerão como membros por meio dos grupos incluídos. Verifique se o grupo final pretendido não é um grupo vazio somente direto.
2. **Administrador de Integração:** confirme a permissão de gravação do administrador, o evento de conclusão da remoção, a autenticação de ouvinte e que o cliente/proxy HTTP preserva os corpos dos DELETE.
3. **Desenvolvedor:** registre esta remoção como seu próprio lote com uma ID de correlação distinta. Não reutilize a ID da amostra de adição para uma ação diferente no sistema de controle.
4. Substitua `73120`, `48215`, o UUID fictício e o rótulo do sistema de origem. Os exemplos de solicitação não estabelecem que o usuário de amostra é um membro removível de qualquer grupo real.

Método e caminho:

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/async/userGroups/73120/users
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Corpo JSON autônomo:

```json
{
  "metadata": {
    "event_id": "ac62110b-9240-49e4-a27a-2b41e5100439",
    "sourceSystem": "Example HR"
  },
  "data": [
    {
      "type": "user",
      "id": "48215"
    }
  ]
}
```

### Resposta e confirmação imediatas

Resposta de envio ilustrativa **200 OK**:

```json
{
  "event_id": "ac62110b-9240-49e4-a27a-2b41e5100439"
}
```

1. Registro `event_id` como enviado, não concluído.
2. Aguarde `RESPONSE:ASYNCAPI_USERGROUP_USER_REMOVED` e verifique a ID de correlação e o status correspondentes.
3. Confirme os resultados da associação direta e efetiva quando necessário. Um usuário pode permanecer um membro efetivo por meio de outros grupos ou critérios incluídos.
4. Se a remoção deixar um grupo somente direto vazio, trate da falha de conclusão. Não suponha que um lote aceito tenha renunciado às restrições de estado final do grupo.

### Paginação, classificação e inclusões

Não aplicável. Cada lote tem seu próprio identificador e resultado. Não há suporte para expansão `include`.

### Erros e advertências

As verificações de solicitação compartilhadas e os limites assíncronos de lote/metadados ainda se aplicam. O comportamento atual de associação direta e grupo vazio final difere da remoção síncrona: uma remoção pode ser aceita sem a verificação `USERS_NOT_EXIST_IN_GROUP` síncrona, e um problema de grupo vazio final pode ser relatado durante o processamento.

Use [Erros de validação de solicitação assíncrona](#async-request-validation-errors) para falhas de HTTP imediatas e [Falhas de conclusão assíncrona](#async-completion-failures) para resultados posteriores. Não crie um sucesso falso a partir da ausência de um erro de associação síncrona imediata. Essa API não exclui o usuário nem cria uma regra de exclusão.

## Ponto de Extremidade 11

**GET /userGroups/{userGroupId}/userGroups**

`GET /userGroups/{userGroupId}/userGroups` recupera grupos filho imediatos de um grupo. Use-o para inspecionar um nível de composição do grupo. Ele não retorna recursivamente todos os descendentes e não adiciona nem remove um grupo filho.

| Contexto | Permissão | Taxa publicada | Disponibilidade |
| --- | --- | --- | --- |
| Aluno | Nenhum para esta operação | Não se aplica | Sem suporte |
| Administrador | `admin:read` | Não publicado | Leitura de grupo pai e filho no escopo da conta |

### Parâmetros

| Parâmetro | Localização / tipo | Obrigatório/padrão | Significado e valores permitidos |
| --- | --- | --- | --- |
| `userGroupId` | Caminho / cadeia de caracteres | Obrigatório | ID do grupo pai |
| `page[offset]` | Consulta/inteiro | Opcional / 0 | Deslocamento inicial; não negativo |
| `page[limit]` | Consulta/inteiro | Opcional/10 | Tamanho da página; usar 10 inicialmente |
| `sort` | Consulta/cadeia de caracteres | Opcional / `name` | `name`, `-name`, `dateCreated`, `-dateCreated` |
| `filter.readOnly` | Consulta/cadeia de caracteres | Opcional | `true` ou `false` |
| `filter.states` | Consulta/cadeia de caracteres | Opcional | `Active` ou `Deleted` |
| `catalogId` | Consulta/cadeia de caracteres | Opcional | Restringir seleção de grupo filho à associação de catálogo especificada |
| Corpo da solicitação | Nenhum | Não se aplica | Sem corpo JSON |

### Limpar solicitação e resposta

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups/73130/userGroups?page[limit]=10&sort=name
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Resposta 200 reduzida ilustrativa:

```json
{
  "data": [
    {
      "id": "73120",
      "type": "userGroup",
      "attributes": {
        "name": "Safety cohort",
        "readOnly": false,
        "state": "Active"
      }
    }
  ]
}
```

Aqui `73130` é o pai e `73120` é um filho retornado. A lista não é um envelope de resposta contendo o pai seguido por todos os descendentes.

### Paginação, classificação e inclusões

Use a paginação de deslocamento e os quatro valores de classificação publicados. Nenhum parâmetro `ids` ou expansão `include` foi publicado aqui. Filtre um nível de cada vez; siga cada filho relevante separadamente apenas quando o fluxo de trabalho precisar de outro nível. Acompanhe as IDs visitadas e evite tratar várias referências como grupos distintos.

### Erros, advertências e confirmação

Um pai numérico inválido/ausente produz HTTP 400 com `Bad request. Check url, params and headers` e informações de origem `Invalid userGroupId`. Um pai existente sem filhos correspondentes pode produzir uma lista vazia de 200. Esses resultados têm significados diferentes.

Consulte [Erros de consulta e paginação](#query-and-pagination-errors) e [Existência de grupo e erros de estado](#group-existence-and-state-errors). Um resultado filtrado por catálogo vazio não valida o catálogo de forma independente. Não há garantia implícita de filhos somente Ativos; forneça o filtro de estado para essa finalidade.

1. **Desenvolvedor:** verifique a ID pai, os filtros e a paginação e diferencie um nível da passagem recursiva.
2. **Administrador:** inspecione o pai e seus grupos incluídos em **Usuários > Grupos de Usuários**. Verificar o compartilhamento de catálogo separadamente ao filtrar por catálogo.
3. **Administrador de Integração:** verifique a permissão de leitura do administrador para solicitações não autorizadas. Não tente reparar um pai inválido fornecendo uma ID de aluno.

## Ponto de Extremidade 12

**GET /users/{userId}/userGroups**

`GET /users/{userId}/userGroups` recupera grupos para o usuário do caminho. Esta é a única operação do aluno nesta tag. Ele lista os recursos do grupo, não as outras pessoas nesses grupos.

| Contexto | Permissão | Taxa publicada | Disponibilidade |
| --- | --- | --- | --- |
| Aluno | `learner:read` | 15 solicitações por minuto | Somente a ID de usuário do próprio aluno autenticado |
| Administrador | `admin:read` | Não publicado | Usuário de destino no contexto da conta |

### Parâmetros

| Parâmetro | Localização / tipo | Obrigatório/padrão | Disponível para | Significado e valores permitidos |
| --- | --- | --- | --- | --- |
| `userId` | Caminho / cadeia de caracteres | Obrigatório | Aluno/Administrador | O aluno deve usar a ID do usuário autenticado; o administrador seleciona o destino |
| `page[offset]` | Consulta/inteiro | Opcional / 0 | Aluno/Administrador | Deslocamento inicial para a lista de associação comum |
| `page[limit]` | Consulta/inteiro | Opcional/10 | Aluno/Administrador | Tamanho da página para a lista de associação comum |
| `sort` | Consulta/cadeia de caracteres | Opcional / `name` | Aluno/Administrador | `name` ou `-name` |
| `filter.announcedGroupsOnly` | Consulta/booleano | Opcional / `false` | Somente aluno | Selecionar grupos qualificados de anúncio de recomendação |
| Corpo da solicitação | Nenhum | Não se aplica | Aluno/Administrador | Sem corpo JSON |

### Limpar solicitação e resposta do aluno

Use `48213` somente se tiver sido substituído pela própria ID do aluno autenticado.

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userGroups?page[limit]=10&sort=name
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Resposta 200 reduzida ilustrativa:

```json
{
  "data": [
    {
      "id": "73120",
      "type": "userGroup",
      "attributes": {
        "name": "Safety cohort",
        "readOnly": false,
        "state": "Active",
        "userCount": 2
      }
    }
  ]
}
```

Solicitação do administrador para um usuário-alvo autorizado:

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userGroups?page[limit]=10&sort=name
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Filtro de comunicado-recomendação do aluno

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userGroups?filter.announcedGroupsOnly=true&sort=name
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Esse filtro é mais estreito do que todos os públicos-alvo do anúncio. Ele seleciona grupos associados a comunicados de **Recomendação** qualificados para o aluno, com exibição de nome de grupo habilitada e uma janela de tempo ao vivo/agendada aplicável. Uma audiência de Notificação, Manchete ou Email não é suficiente por si só.

O administrador deve inspecionar **Comunicados** e a configuração de visibilidade de nomes de grupo, publicação/agendamento e grupos de destino da recomendação disponíveis na conta. Os rótulos exatos da interface do usuário para essa configuração de visibilidade podem variar. Não interprete esse parâmetro como uma maneira de anunciar um grupo.

### Paginação, classificação e inclusões

As listas de associação comuns usam paginação de deslocamento com `name` ou `-name`. O caminho somente de comunicado do aluno (`filter.announcedGroupsOnly=true`) ignora o deslocamento e o limite, mesmo que os parâmetros de paginação estejam listados na operação. Não pagine esse resultado especial aumentando repetidamente o deslocamento ou use-o como uma exportação completa.

Nenhuma expansão de inclusão é suportada para qualquer função. `filter.announcedGroupsOnly` não é um parâmetro de administrador; não presuma que um token de administrador forneça a exibição filtrada pelo aluno. O caminho do administrador deve ser omitido.

### Erros, advertências e confirmação

Um aluno direcionado a outro usuário recebe HTTP 400 `User mismatch`. Use a identidade autenticada real, não um token de administrador, para imitar o filtro do aluno. Consulte [Erros de autenticação e de contexto](#authentication-and-context-errors).

Um destino de administrador numérico não existente pode produzir uma lista vazia em vez de um erro de objeto não encontrado. Confirme a identidade do usuário separadamente antes de concluir que um usuário real não tem grupos. O estado do grupo e a disponibilidade do atributo também precisam ser inspecionados; esta lista não é um mapa de edição de associação direta.

1. **Desenvolvedor:** confirme o usuário efetivo, a conta e a função do token; use a própria ID do aluno para solicitações do aluno e paginação suportada para leituras comuns.
2. **Administrador:** confirme a associação de usuário e grupo em **Usuários** e **Usuários > Grupos de Usuários**. Para o filtro do aluno, verifique a configuração de recomendação, a programação e o público-alvo qualificados.
3. **Administrador de Integração:** confirme a concessão de leitura adequada. Um autor não pode conceder acesso aos grupos de outro aluno.

## Rastrear conclusão assíncrona

### O envio e a conclusão são separados

Mantenha esses estados distintos em seu aplicativo: preparado, enviado, concluído com sucesso, com falha e resultado desconhecido. Um tempo limite não é o mesmo que uma operação com falha, e uma resposta imediata de 200 `event_id` não é uma alteração de associação concluída.

1. **Desenvolvedor:** registre a ID do grupo pretendido, a ação adicionar/remover, as IDs de usuário exatas, a ID de correlação e a referência de lote do sistema de origem antes de enviar.
2. Envie o POST ou o corpo do DELETE com suporte e registre o `event_id` retornado. Uma cadeia de caracteres não vazia `metadata.event_id` é reutilizada; caso contrário, o ALM gera um UUID.
3. Receba o webhook de conclusão apropriado por meio do ouvinte configurado do administrador de integração. Autentique e valide o retorno de chamada usando o método de webhook configurado.
4. Corresponda o retorno de chamada ao lote enviado usando `events[index].eventId` ou os metadados da solicitação ecoada; verifique também o nome e a conta do evento de operação esperados.
5. Inspect o status relatado para cada evento independentemente. Mantenha o resultado e quaisquer detalhes de erro com a solicitação enviada.
6. Confirme a associação efetiva com uma leitura autorizada paginada ou a interface do administrador, quando necessário. Uma contagem por si só não estabelece que o usuário específico foi adicionado ou removido.
7. Investigue um resultado desconhecido ou com falha antes de enviar alterações duplicadas ou sobrepostas. Não há nenhuma operação de sondagem de API de trabalhos documentada para essas IDs de evento.

### Exemplo de retorno de chamada bem-sucedido

O exemplo é ilustrativo e reduzido. Não trate o UUID de amostra ou a ID da conta como um envio real. Um webhook pode transportar vários eventos.

```json
{
  "accountId": 24680,
  "events": [
    {
      "eventId": "5d284c3c-846f-4e48-83f4-5b3fcf4a1f20",
      "eventName": "RESPONSE:ASYNCAPI_USERGROUP_USER_ADDED",
      "timestamp": "2026-01-15T09:05:00.000Z",
      "eventInfo": "5d284c3c-846f-4e48-83f4-5b3fcf4a1f20",
      "data": {
        "status": "SUCCESS",
        "request": {
          "metadata": {
            "event_id": "5d284c3c-846f-4e48-83f4-5b3fcf4a1f20",
            "sourceSystem": "Example HR"
          },
          "data": [
            {
              "type": "user",
              "id": "48215"
            }
          ]
        }
      }
    }
  ]
}
```

Uma conclusão com falha usa o mesmo envelope. `data.status` é `FAILURE`, e o evento adiciona `data.message` e um objeto `data.error` com um `errorCode` e um `description`:

```json
{
  "accountId": 24680,
  "events": [
    {
      "eventId": "9b3f7a10-52c8-4d1e-8a6b-0c4e2d7f1a35",
      "eventName": "RESPONSE:ASYNCAPI_USERGROUP_USER_ADDED",
      "timestamp": "2026-01-15T09:07:00.000Z",
      "eventInfo": "9b3f7a10-52c8-4d1e-8a6b-0c4e2d7f1a35",
      "data": {
        "status": "FAILURE",
        "message": "User group is read only",
        "request": {
          "metadata": {
            "event_id": "9b3f7a10-52c8-4d1e-8a6b-0c4e2d7f1a35",
            "sourceSystem": "Example HR"
          },
          "data": [
            {
              "type": "user",
              "id": "48215"
            }
          ]
        },
        "error": {
          "errorCode": "USER_GROUP_READ_ONLY",
          "description": "User group is read only"
        }
      }
    }
  ]
}
```

### Teclas de retorno de chamada exatas

| Caminho do JSON | Significado |
| --- | --- |
| `accountId` | Conta associada ao retorno de chamada |
| `events` | Array; manipula todos os eventos, não apenas os primeiros |
| `events[index].eventId` | Correlação com o lote enviado `event_id` |
| `events[index].eventName` | Evento de conclusão de adição ou remoção |
| `events[index].timestamp` | Hora do evento relatada; não é um prazo de processamento prometido |
| `events[index].eventInfo` | Informações de correlação quando retornadas |
| `events[index].data.status` | Resultado relatado: `SUCCESS` ou `FAILURE` |
| `events[index].data.message` | Mensagem de falha; presente somente quando o status é `FAILURE` |
| `events[index].data.error.errorCode` | Código de falha, presente apenas na falha: `USER_GROUP_NOT_FOUND`, `USER_GROUP_DELETED`, `USER_GROUP_READ_ONLY`, `GROUP_CANNOT_BE_EMPTY`, `UPDATE_FAILED` ou `INTERNAL_ERROR` |
| `events[index].data.error.description` | Texto de falha, presente somente em caso de falha. Para `INTERNAL_ERROR`, ele pode conter uma mensagem técnica |
| `events[index].data.request.metadata.event_id` | Valor de correlação ecoado |
| `events[index].data.request.data` | Matriz de identificadores de usuário enviada |

O caso de serpente `event_id` da resposta imediata difere do caso de camelo `eventId` do envelope de evento. A ID do grupo não é um substituto para nenhum. Mantenha sua própria associação de grupo/ação com o lote enviado, pois o corpo da associação ecoada não precisa identificar o grupo de caminhos.

Use metadados de string quando os valores exatos de ida e volta forem importantes. Os valores de metadados podem ser normalizados em strings e um ID de correlação gerado pode ser adicionado; não prometa metadados JSON arbitrários inalterados, byte por byte.

### Falhas, novas tentativas e associação final

Um grupo pode ficar ausente, Excluído ou ser somente leitura após o envio. Uma remoção também pode falhar porque o grupo somente direto final estaria vazio. Tratar uma falha de conclusão relatada separadamente das falhas de validação de HTTP imediatas. Se o ALM não puder aplicar o lote inteiro, ele tentará novamente cada usuário individualmente e relatará esses resultados individuais; portanto, trate cada evento e cada `data.status` isoladamente.

Um evento repetido não deve fazer com que o consumidor aplique o mesmo efeito secundário externo duas vezes. Mantenha seus próprios registros de processamento de eventos. Essa manipulação duplicada do lado do consumidor é separada do reenvio de uma solicitação de API: o chamador `event_id` fornecido não estabelece idempotência do lado do servidor.

Não inferir uma garantia de tempo de conclusão a partir do limite de taxa ou carimbos de data e hora de amostra. Se nenhum resultado chegar, o **Administrador de Integração** verificará a ativação do webhook, a seleção de gatilho, a autenticação e a conectividade do ouvinte. O **Administrador** verifica o estado atual do grupo e a associação efetiva. O **Desenvolvedor** correlaciona a solicitação armazenada e a resposta antes de decidir se outra solicitação é apropriada.

## Solução de problemas de erros

Use o status HTTP, o título retornado, o identificador de erros opcional e as informações de origem disponíveis juntos. Não suponha que cada solicitação com falha retorne HTTP 404, cada título de erro interno seja HTTP 500 ou cada resposta use o mesmo envelope JSON.

O modelo de erro da referência de API pode mostrar `meta.error` e `meta.detail`. Os erros de API podem retornar os `status` de nível superior, `title`, `errorId`, `code` e `source.info`. Nem todo campo está presente. As respostas do gateway e as falhas de downstream podem ser ainda mais diferentes. Trate um sucesso 204 como nenhum corpo, não JSON inválido.

Os nomes de validação nas tabelas ajudam a identificar as condições. Eles não são **uma promessa de que cada nome aparece em`code`**. Algumas condições retornam um `errorId`, outras apenas um título e informações de origem. Manter as grafias exatas nas mensagens, incluindo `INVALID_UNPORCESSABLE_USER`.

Erro ilustrativo de objeto ausente encurtado:

```json
{
  "status": "BAD_REQUEST",
  "code": "OBJECT_DOESNT_EXIST",
  "title": "Object doesn't exist",
  "source": {
    "info": "73199"
  }
}
```

Erro de grupo somente leitura ilustrativo de uma gravação:

```json
{
  "status": "BAD_REQUEST",
  "errorId": "READ_ONLY_USERGROUP",
  "title": "Error",
  "source": {
    "info": "UserGroup is read only"
  }
}
```

Uma resposta pode conter detalhes de diagnóstico adicionais. Remova segredos, informações pessoais e contexto de solicitação de diagnóstico antes de compartilhá-lo. Não publique respostas de erro completas que exponham URLs de solicitação ou dados de conta confidenciais.

As verificações de solicitação não são uma promessa de uma ordem de falha universal. As verificações genéricas podem inspecionar IDs e paginação antes da função ou dos valores permitidos; a vinculação do corpo pode falhar anteriormente. A análise do identificador de associação pode falhar antes do relatório de existência/estado do grupo. Corrija a falha retornada e reavalie o próximo resultado. Nunca inferir a autorização da qual o erro aparece primeiro.

### Erros de autenticação e de contexto

| Condição | HTTP e IDENTIFICADOR | Título ou mensagem | Solução de problemas e proprietário solicitados |
| --- | --- | --- | --- |
| Token do portador de região incorreta, ausente, expirado ou malformado | Normalmente 401; o corpo/status do gateway pode variar | Falha de autenticação; o envelope exato do gateway não foi corrigido aqui | &#x200B;1. **Desenvolvedor:** verifique o host regional e se o cabeçalho de Autorização contém o token de portador pretendido, sem registrá-lo. 2. **Administrador de Integração:** verifique o aplicativo registrado e sua autorização para a conta pretendida; renove a autorização por meio do fluxo OAuth suportado quando necessário. 3. **Desenvolvedor:** repita uma leitura permitida antes de uma gravação. Não há alterações na interface do usuário do autor ou do grupo que corrijam um token malformado ou expirado. |
| A função efetiva não oferece suporte à operação | 401; `UNAUTHORIZED_ACCESS` | `Unauthorized Access` | &#x200B;1. **Desenvolvedor:** compare a operação com a matriz de funções; um token de aluno não habilita as operações de administrador. 2. **Administrador de Integração:** verifique **Aplicativos**, os escopos solicitados e a função/conta autorizada. 3. **Desenvolvedor:** obtenha o token autorizado apropriado ou selecione uma operação de aluno com suporte; alterar apenas o seletor de função Swagger não concede acesso. |
| Permissão de aplicativo necessária ausente | Falha na autorização; normalmente 401 ou específico do gateway | Inspect a resposta real; nem todas as camadas retornam um código de escopo ausente exclusivo | &#x200B;1. **Desenvolvedor:** confirme se a operação precisa de `admin:read`, `admin:write` ou `learner:read`. 2. **Administrador de Integração:** inspecione **Aplicativos** e corrija a concessão/autorização por meio do processo aprovado. 3. **Desenvolvedor:** faça novamente o teste com as novas permissões efetivas; uma edição de Autor ou de associação a grupo não pode ignorar a concessão. |
| O aluno destina-se a grupos de outro usuário | 400; `USER_MISMATCH` | `User mismatch` | &#x200B;1. **Desenvolvedor:** compare a ID do caminho com a ID do próprio aluno autenticado. 2. **Administrador de Integração:** confirme a conta do token e o contexto de usuário se a identidade for inesperada. 3. **Desenvolvedor:** use o autoacesso ou um fluxo de trabalho de administrador aprovado; não peça a um Administrador ou Autor para alterar as regras do grupo para ignorar o acesso somente automático. |

### Erros de consulta e paginação

| Condição | HTTP e IDENTIFICADOR | Informações do título ou da fonte | Solução de problemas e proprietário solicitados |
| --- | --- | --- | --- |
| Mais de 10 `ids` na lista de grupos de contas | 400; `BAD_REQUEST` | Título `Bad request. Check url, params and headers`; informações `Max number of ids that can be passed at a time is 10` | &#x200B;1. **Desenvolvedor:** conta todas as entradas separadas por vírgula, incluindo repetições, e divide em lotes de no máximo 10. 2. **Desenvolvedor:** remova paginação e filtros da pesquisa de ID conhecida e reconcilie as IDs retornadas. 3. Nenhuma configuração de interface do administrador, autor ou administrador de integração é uma maneira documentada de aumentar essa permissão em lote. |
| O limite de páginas excede o máximo aplicável | 400; `PAGE_LIMIT_OVER_MAX` | `Page limit exceeded`; as informações de origem podem conter o máximo aplicável, como `100` ou `10` | &#x200B;1. **Desenvolvedor:** omite `include` sem suporte e reduza `page[limit]` para 10. 2. **Desenvolvedor:** verifique se um tamanho sem inclusão maior é apropriado para esta lista e mantenha o mesmo tamanho durante a continuação. 3. Nenhuma alteração de grupo ou IU de autor corrige a solicitação; peça ao **Administrador de integração** para coordenar o suporte apenas se a pequena solicitação documentada ainda falhar. |
| Deslocamento ou limite negativo | 400; `BAD_REQUEST` | `Bad request. Check url, params and headers` | &#x200B;1. **Desenvolvedor:** usa o deslocamento 0 ou maior e um tamanho de página positivo. 2. **Desenvolvedor:** redefiniu a paginação para uma consulta alterada em vez de subtrair de um cursor ou identificador. 3. Nenhuma alteração na interface do administrador, autor ou administrador de integração é necessária para uma correção de formato numérico. |
| Valor de consulta não inteiro ou malformado | 400; a resposta exata de vinculação/validação pode variar | Pode retornar `Generic Error. Check your input.` ou um título de formato de solicitação | &#x200B;1. **Desenvolvedor:** envia valores de paginação inteiros e formulários de parâmetro Booleanos/de cadeia de caracteres válidos. 2. **Desenvolvedor:** compare a ortografia e a codificação com a tabela da operação e tente novamente com uma solicitação de limpeza. 3. Não há correção na interface do usuário do gerenciamento de grupos; envolva o **administrador de integração** apenas para um problema de conta/autorização identificado separadamente. |
| Classificação, estado ou valor somente leitura sem suporte | 400; `FIELD_TYPE_INCORRECT` | `Field Type incorrect`; as informações identificam o parâmetro e seus valores permitidos | &#x200B;1. **Desenvolvedor:** usa somente os valores permitidos exatos e a capitalização da operação. 2. **Administrador:** verifique o estado/capacidade de edição pretendido do grupo em **Usuários > Grupos de Usuários** se escolher um filtro, sem alterar o grupo apenas para satisfazer a sintaxe malformada. 3. **Desenvolvedor:** envie um único valor com suporte e teste novamente; não copie as opções de classificação da API do Usuário. |
| O cursor de pesquisa não pode continuar | A resposta do erro pode variar; o mapeamento exato do cursor malformado/expirado não é especificado aqui | Inspect o status real e a mensagem | &#x200B;1. **Desenvolvedor:** usa o cursor exatamente retornado com a mesma conta, função, consulta, classificação e tamanho de página. 2. **Desenvolvedor:** reinicie na primeira página quando essa sequência não for mais utilizável; não decodifique nem invente um cursor. 3. Nenhuma alteração de interface do administrador ou autor corrige um cursor malformado; o **administrador de integração** pode coordenar o suporte para uma falha reproduzível com detalhes de solicitação ocultos. |
| `include` sem suporte ou outro parâmetro de consulta extra não tem efeito útil | Ainda podem retornar 200; nenhuma rejeição consistente é prometida | Nenhuma expansão de recursos relacionados é suportada aqui | &#x200B;1. **Desenvolvedor:** remova `include` e outros parâmetros não publicados. 2. **Desenvolvedor:** use os detalhes do grupo autorizado, a leitura do grupo filho ou a API de Usuário relacionada para obter as informações necessárias. 3. **Administrador:** inspecione a composição do grupo somente se a leitura com suporte ainda fornecer dados inesperados; não procure uma alternância de interface que adicione um caminho de inclusão de API. |

### Erros de corpo e identificador

| Condição | HTTP e IDENTIFICADOR | Informações do título ou da fonte | Solução de problemas e proprietário solicitados |
| --- | --- | --- | --- |
| JSON inválido, corpo ilegível ou formato de corpo incompatível | 400; falha no formato do corpo da solicitação | `Invalid format supplied for attributes/body, please check your input payload` | &#x200B;1. **Desenvolvedor:** valide a sintaxe JSON e use o corpo autônomo exato para o método. 2. **Desenvolvedor:** verifique se o corpo foi enviado, inclusive para DELETE de associação, e evite um wrapper `attributes` no estilo de recurso em solicitações flat create/PUT. 3. Nenhuma alteração na interface do administrador, autor ou administrador de integração corrige a sintaxe JSON, corrige o cliente ou proxy. |
| Associação ausente/nula `data` | 400; `DATA_OBJECT_MISSING` | `Data object missing` | &#x200B;1. **Desenvolvedor:** adicione a matriz de nível superior `data` necessária à solicitação de associação. 2. **Desenvolvedor:** inspecione qualquer intermediário que solte um corpo de DELETE. 3. O **Administrador de Integração** verifica a propriedade da infraestrutura apenas se necessário. As configurações de grupo ou Autor não fornecem um corpo ausente. |
| A associação `data` não é uma matriz | 400; `FIELD_TYPE_INCORRECT` | `Field Type incorrect`; informações `Expecting data list` | &#x200B;1. **Desenvolvedor:** torne `data` uma matriz de objetos de identificador, mesmo para um usuário. 2. **Desenvolvedor:** compare a amostra da operação e preserve as IDs de cadeia de caracteres. 3. Nenhuma ação da interface do administrador, autor ou administrador de integração altera o tipo de JSON necessário. |
| O identificador não tem `type` ou `id` | 400; `INCORRECT_RESOURCE_IDENTIFIER` | `Either type or id is missing. Check your input` | &#x200B;1. **Desenvolvedor:** inspecione cada entrada de matriz e forneça as duas chaves com valores de cadeia de caracteres. 2. **Administrador:** use **Usuários** para confirmar o registro de usuário real pretendido se a fonte não tiver uma ID. 3. **Desenvolvedor:** substitua IDs de espaço reservado antes de tentar novamente; endereços de email não são substitutos. |
| O tipo de identificador não é `user` | 400; `FIELD_TYPE_INCORRECT` | `Field Type incorrect`; as informações de origem podem mostrar o tipo fornecido | &#x200B;1. **Desenvolvedor:** use `type=user` para cada identificador de associação/usuário inicial. 2. **Administrador:** use a interface de usuário de regra de grupo com suporte se a intenção era incluir outro grupo. 3. **Desenvolvedor:** não rotule novamente uma ID de grupo como usuário para ignorar a verificação de tipo. |
| A ID do usuário está vazia, não numérica, desconhecida, de outra conta ou não é totalmente resolvível | 400; `INVALID_USER_IDS` | `Invalid User IDs.`; as informações de origem podem ser `Invalid userIds`, `Invalid User Ids` ou uma lista de IDs | &#x200B;1. **Desenvolvedor:** usa cadeias de caracteres numéricas, remove entradas duplicadas e compara as IDs com a conta correta. 2. **Administrador:** confirme cada usuário em **Usuários** e a população interna/externa pretendida; a criação também requer usuários ATIVOS. 3. **Administrador de Integração:** verifique a conta autorizada se todas as IDs estiverem erradas; não crie ou reative usuários sem o processo de ciclo de vida aprovado pelo Administrador. |
| ID de grupo malformado ou um identificador numérico fora do intervalo | Geralmente 400 ou uma pesquisa vazia/com falha; a resposta exata não é uniforme entre as operações | Inspect as informações reais do título e da origem | &#x200B;1. **Desenvolvedor:** use uma ID retornada pelo ALM, não um nome, tipo de pesquisa prefixado, email ou UUID. 2. **Administrador:** localize o grupo pretendido em **Usuários > Grupos de Usuários**. 3. **Desenvolvedor:** repita a leitura correta suportada; não trate uma ID malformada como um teste de existência confiável. |
| URL ou método HTTP incorreto | 400 no manipulador de solicitações da API ou em uma resposta específica de gateway | Pode retornar `Method Not Supported` ou `Invalid Url` | &#x200B;1. **Desenvolvedor:** verifique o host regional, o prefixo `/primeapi/v2`, o caminho que diferencia maiúsculas de minúsculas e o método exato; a atualização do grupo é PUT, não PATCH. 2. **Desenvolvedor:** compare com a referência da função correspondente. 3. Nenhuma alteração na interface do administrador ou autor cria uma rota não publicada; o **administrador de integração** verifica a infraestrutura de roteamento apenas em busca de um problema separado de proxy configurado. |
| Aceitação ou Tipo de Conteúdo sem Suporte | 400 no manipulador de solicitações da API; a resposta do gateway pode diferir | `Unsupported Media Types` | &#x200B;1. **Desenvolvedor:** use os cabeçalhos JSON do fornecedor publicado da operação. 2. **Desenvolvedor:** verifique se o Tipo de Conteúdo está incluído para um DELETE de suporte de corpo, bem como um POST/PUT. 3. Nenhuma alteração de conteúdo da interface do usuário do Administrador ou Autor reparará um cabeçalho de tipo de mídia; envolva o **Administrador de Integração** somente se um gateway o regravar. |

### Erros de criação

| Condição | HTTP e IDENTIFICADOR | Título ou informações exatas da fonte | Solução de problemas e proprietário solicitados |
| --- | --- | --- | --- |
| Nome ausente ou em branco na criação | 400; `MISSING_PARAM` | `Missing Param`; `name is required to create a user group` | &#x200B;1. **Desenvolvedor:** forneça um `name` de nível superior não vazio. 2. **Administrador:** aprove o nome do grupo e a audiência em **Usuários > Grupos de Usuários**. 3. **Desenvolvedor:** reenvia o corpo corrigido; uma alteração de função não fornece um valor ausente. |
| Usuários iniciais ausentes ou vazios | 400; `MISSING_PARAM` | `Missing Param`; `At least one user must be provided to create a user group` | &#x200B;1. **Desenvolvedor:** fornece uma lista não vazia de `data` de nível superior. 2. **Administrador:** escolha pelo menos um usuário ATIVO da mesma conta aprovado em **Usuários**. 3. **Desenvolvedor:** envie a ID numérica real e retenha os outros pré-requisitos de criação. |
| Mais de 100 usuários iniciais | 400; `USERGROUP_USERS_MAX_LIMIT_EXCEEDED` | `Maximum 100 users can be added while creating a user group` | &#x200B;1. **Desenvolvedor:** crie com 1 a 100 usuários iniciais qualificados distintos. 2. **Administrador:** revise o público completo planejado e quaisquer regras dependentes. 3. **Desenvolvedor:** adicione mais usuários por meio de solicitações de associação com suporte confirmadas separadamente; não assuma uma transação atômica em lotes de criação e subsequentes. |
| Os usuários iniciais não são todos ATIVOS, da mesma conta e distintos | 400; `INVALID_USER_IDS` | `Invalid User IDs.`; `One or more user IDs do not belong to this account or not in an active state` | &#x200B;1. **Desenvolvedor:** remova duplicatas e confirme a conta associada a cada ID. 2. **Administrador:** verifique o estado e a identidade do usuário em **Usuários**; resolva problemas legítimos do ciclo de vida por meio do processo aprovado. 3. **Desenvolvedor:** reenvia somente IDs qualificadas; não infere que a mesma regra somente ATIVA se aplica a todas as operações de remoção. |
| A conta atingiu o limite de criação de grupo personalizado ativo | Erro retornado pela criação; o envelope/mensagem público exato pode variar | Limite verificado: 15.000 grupos personalizados ativos | &#x200B;1. **Administrador:** revise grupos personalizados em **Usuários > Grupos de Usuários** e determine se um público existente pode ser reutilizado. 2. **Administrador:** revise as dependências antes de excluir um grupo não usado; não exclua grupos apenas para tentar novamente sem aprovação. 3. **Administrador de Integração:** coordene o suporte se a conta exigir mais capacidade ou se a contagem exibida não estiver clara. |
| O grupo criado não pode ser retornado com êxito | 400; `ERROR_GENERIC` para a falha específica | `Error`; `Failed to create user group` | &#x200B;1. **Desenvolvedor:** retenha a resposta e inspecione se a criação já ocorreu antes de tentar novamente. 2. **Administrador:** verifique **Usuários > Grupos de Usuários** e os usuários iniciais pretendidos. 3. O **Administrador de Integração:** coordena o suporte com detalhes da solicitação ocultos se o resultado permanecer desconhecido; não assuma que este erro prova que nada foi criado. |

### Existência de grupo e erros de estado

| Condição | HTTP e IDENTIFICADOR | Título ou informações exatas da fonte | Solução de problemas e proprietário solicitados |
| --- | --- | --- | --- |
| Grupo ausente na leitura de detalhes | 400; `OBJECT_DOESNT_EXIST` | `Object doesn't exist`; as informações de origem podem conter a ID solicitada | &#x200B;1. **Desenvolvedor:** verifique a ID exata, o host regional e a conta. 2. **Administrador:** localize o grupo e seu estado em **Usuários > Grupos de Usuários**. 3. **Administrador de Integração:** verifique a autorização da conta se o grupo existe em outro lugar; não reinterprete uma ID de conta diferente como acessível. |
| Grupo ausente em PUT ou group DELETE | 400; `OBJECT_DOESNT_EXIST`, também utilizável como ID de erro | `Object doesn't exist`; `UserGroup Id provided is invalid` | &#x200B;1. **Desenvolvedor:** verifique a ID do grupo de caminhos com uma leitura permitida. 2. **Administrador:** confirme o grupo em **Usuários > Grupos de Usuários** e se ele foi excluído ou substituído. 3. **Desenvolvedor:** use o destino existente correto; não repita as mutações em uma ID não confirmada. |
| Grupo ausente em uma gravação de associação | 400; `OBJECT_DOESNT_EXIST`, também utilizável como ID de erro | `Object doesn't exist`; `UserGroup id incorrect` | &#x200B;1. **Desenvolvedor:** confirme a ID do grupo separadamente e mantenha os identificadores do usuário distintos dela. 2. **Administrador:** inspecione **Usuários > Grupos de Usuários**. 3. **Administrador de Integração:** confirme a conta pretendida se a ID for válida em outro contexto; um token de aluno não pode conceder acesso de associação de administrador. |
| Pai ausente/inválido para a lista de grupos filhos | 400; `BAD_REQUEST` | `Bad request. Check url, params and headers`; `Invalid userGroupId` | &#x200B;1. **Desenvolvedor:** forneça a ID do grupo pai, não uma ID de usuário. 2. **Administrador:** confirme o pai e a composição pretendida em **Usuários > Grupos de Usuários**. 3. **Desenvolvedor:** repita uma leitura limpa de grupo filho; um pai existente sem filhos pode retornar legitimamente uma lista vazia. |
| Grupo Excluído | 400; `ERROR_GENERIC` com `errorId=DELETED_USERGROUP` | `Error`; `UserGroup is in Deleted state` | &#x200B;1. **Desenvolvedor:** pare a mutação e leia o estado atual do grupo. 2. **Administrador:** verifique se o grupo foi excluído intencionalmente e escolha um público ativo aprovado, se necessário. 3. **Desenvolvedor:** não repita o DELETE de grupo nem invente um corpo de restauração `state=Active`; nenhuma API de restauração é publicada aqui. |
| O grupo é somente leitura | 400; `ERROR_GENERIC` com `errorId=READ_ONLY_USERGROUP` | `Error`; `UserGroup is read only` | &#x200B;1. **Desenvolvedor:** confirme `readOnly` e pare a mutação. 2. **Administrador:** inspecione **Usuários > Grupos de Usuários** e use um grupo personalizado editável ou o fluxo de trabalho de atributo upstream com suporte. 3. **Desenvolvedor:** não envie `readOnly=false` ou peça a um Autor para substituir a propriedade do grupo. |
| O tipo de grupo não é compatível com a atualização ou exclusão de metadados | 400; `BAD_REQUEST` | `Only user groups of type HIGHER can be updated or deleted` | &#x200B;1. **Desenvolvedor:** trata isso como a restrição supported-custom-group, não um campo gravável. 2. **Administrador:** escolha o grupo personalizado editável correto em **Usuários > Grupos de Usuários**. 3. **Desenvolvedor:** não envie uma alteração de tipo/critério não documentada para converter o grupo. |
| O PUT contém `data` não nulo, incluindo uma matriz vazia | 400; `BAD_REQUEST` | `User addition or removal is not allowed in update. Use the dedicated add/remove users endpoints.` | &#x200B;1. **Desenvolvedor:** remova `data` do corpo do PUT e mantenha apenas campos de metadados com suporte. 2. **Administrador:** confirme se a intenção real é uma alteração de nome/descrição ou uma alteração de associação direta. 3. **Desenvolvedor:** use a solicitação de associação dedicada correspondente com suas próprias verificações e confirmação. |
| PUT fornece em branco `name` | 400; `BAD_REQUEST` | `name cannot be blank when provided` | &#x200B;1. **Desenvolvedor:** forneça um nome não vazio ou omita-o ao alterar apenas a descrição. 2. **Administrador:** confirme o nome do grupo aprovado em **Usuários > Grupos de Usuários**. 3. **Desenvolvedor:** leia de volta o resultado armazenado após a solicitação corrigida. |
| O grupo atualizado não pode ser retornado com êxito | 400; `ERROR_GENERIC` para a falha específica | `Error`; `Failed to update user group` | &#x200B;1. **Desenvolvedor:** leia os detalhes do grupo atual antes de tentar novamente. 2. **Administrador:** inspecione o nome, a descrição, o estado e as alterações concorrentes atuais do grupo. 3. **Administrador de Integração:** coordene o suporte para uma discrepância não resolvida com uma solicitação redigida; não considere que um erro retornado tenha desfeito todas as alterações. |

### Erros de associação

| Condição | HTTP e IDENTIFICADOR | Título ou informações exatas da fonte | Solução de problemas e proprietário solicitados |
| --- | --- | --- | --- |
| A lista de membros `data` está vazia | 400; `MISSING_PARAM` com `errorId=EMPTY_USER_IDS` | `Missing Param`; `UserIds empty` | &#x200B;1. **Desenvolvedor:** forneça pelo menos um identificador de usuário válido. 2. **Administrador:** confirme a ação de usuários e associação direta pretendidos em **Usuários > Grupos de Usuários**. 3. **Desenvolvedor:** não use uma matriz vazia como solicitação para limpar o grupo. |
| A adição síncrona inclui um usuário já incluído diretamente | 400; `INVALID_EXISTENT_USERIDS` | `User Id already Exists`; as informações de origem podem listar as IDs | &#x200B;1. **Desenvolvedor:** verifique se há uma solicitação anterior concluída, um lote duplicado ou um tempo limite ambíguo. 2. **Administrador:** inspecione inclusões diretas em **Usuários > Grupos de Usuários**, não apenas a contagem efetiva. 3. **Desenvolvedor:** reconcilie o resultado desejado e envie somente as novas adições necessárias. |
| A adição inclui um usuário excluído | 400; `INVALID_UNPORCESSABLE_USER` | `Deleted Users can not be processed.`; as informações de origem podem listar as IDs | &#x200B;1. **Desenvolvedor:** remova as IDs rejeitadas da adição planejada. 2. **Administrador:** verifique o estado de cada usuário em **Usuários** e siga o processo de ciclo de vida aprovado se uma reativação legítima for necessária. 3. **Desenvolvedor:** tente novamente somente depois que a qualificação for confirmada; um Autor não pode substituir uma verificação de usuário excluído. |
| Destinos de remoção síncrona de um usuário ausente das inclusões diretas | 400; `USERS_NOT_EXIST_IN_GROUP` | `Users do not belong to the Usergroup`; as informações de origem podem listar as IDs | &#x200B;1. **Desenvolvedor:** compare as IDs solicitadas com as remoções diretas pretendidas e qualquer solicitação anterior bem-sucedida. 2. **Administrador:** inspecione os grupos incluídos e as exclusões em **Usuários > Grupos de Usuários**; um membro efetivo pode ser herdado. 3. **Administrador/Desenvolvedor:** use a alteração de regra com suporte ou a solicitação de remoção direta corrigida; não exclua repetidamente a associação herdada. |
| A remoção síncrona deixaria um grupo somente direto vazio | 400; `PARAM_NOT_AS_EXPECTED` com `errorId=USERGROUP_CANNOT_BE_EMPTY` | `Param not as expected`; `Group should have atleast one user` | &#x200B;1. **Desenvolvedor:** pare e inspecione os usuários diretos finais pretendidos/grupos incluídos. 2. **Administrador:** mantenha uma audiência não vazia aprovada ou revise o fluxo de trabalho de exclusão de grupo separado se o grupo não for mais necessário. 3. **Desenvolvedor:** não adicione um membro de produção fictício ou assuma que a rota assíncrona renuncia à restrição de estado final. |
| A associação efetiva difere de uma alteração de inclusão direta bem-sucedida | Pode ter sucesso de 204/200, não necessariamente um erro de API | Regras de grupo incluído, exclusões ou um resultado posterior não confirmado podem explicar a diferença | &#x200B;1. **Desenvolvedor:** verifique o usuário exato por meio de uma leitura de associação com suporte completa, não apenas `userCount`. 2. **Administrador:** inspecione inclusões diretas, grupos incluídos e exclusões em **Usuários > Grupos de Usuários**. 3. **Desenvolvedor:** reconcilie o público-alvo pretendido com base em regras; não substitua critérios não relacionados nem repita gravações cegamente. |

### Erros de validação de solicitação assíncrona

As falhas de validação imediatas são diferentes dos resultados posteriores do webhook. Para uma falha ambígua de transporte ou envio, não presuma que nada tenha sido enfileirado.

| Condição | HTTP e IDENTIFICADOR | Título ou informações exatas da fonte | Solução de problemas e proprietário solicitados |
| --- | --- | --- | --- |
| A matriz de identificadores assíncrona é muito grande | 400; `BAD_REQUEST`, possivelmente com `errorId=BAD_REQUEST` | `Bad request. Check url, params and headers`; `Model size exceeded` | &#x200B;1. **Desenvolvedor:** dividido em lotes de no máximo 20 IDs de usuário distintas. 2. **Desenvolvedor:** dê a cada lote planejado seu próprio registro de correlação e retenha o contexto de grupo/ação. 3. Nenhuma configuração de grupo de Administradores ou Autores aumenta o tamanho da solicitação documentada; o **Administrador de Integração** coordena perguntas de limite de serviço. |
| Muitas entradas de metadados | 400; `BAD_REQUEST`, possivelmente com `errorId=BAD_REQUEST` | `Metadata counts exceeded` | &#x200B;1. **Desenvolvedor:** reduza os metadados para no máximo 50 entradas, incluindo sua chave de correlação. 2. **Desenvolvedor:** mantenha apenas cadeias de caracteres concisas não sensíveis necessárias para corresponder ao retorno de chamada. 3. Nenhuma alteração na interface do usuário do autor ou grupo é necessária; o **administrador de integração** verifica perguntas de serviço específicas da conta apenas se uma pequena solicitação válida falhar. |
| Chave combinada de metadados/comprimento do valor é muito grande | 400; `BAD_REQUEST`, possivelmente com `errorId=BAD_REQUEST` | `Metadata size exceeded` | &#x200B;1. **Desenvolvedor:** reduza a soma de todos os comprimentos de chave e valor para no máximo 1.000 caracteres, com espaço. 2. **Desenvolvedor:** armazene grandes registros de origem em seu próprio sistema e envie uma breve referência. 3. Não coloque as credenciais nos metadados; nenhuma interface do administrador ou do autor será alterada e reparará uma carga excessivamente grande. |
| Os metadados têm valores nulos/não suportados ou não preservam os tipos pretendidos | Pode retornar 400, ser ignorado em formulários não suportados ou ser normalizado | Nenhum identificador de erro exclusivo é prometido para cada problema de forma de metadados | &#x200B;1. **Desenvolvedor:** envie um objeto com valores de cadeia de caracteres não nulos e uma cadeia de caracteres não em branco `event_id` se o fornecer. 2. **Desenvolvedor:** compare a ID imediatamente retornada e a solicitação ecoada em vez de assumir a preservação JSON byte a byte. 3. Nenhuma alteração na interface do usuário do grupo corrige a forma dos dados; o **Administrador de Integração** verifica a configuração do retorno de chamada apenas para um problema de entrega separado. |
| O envio falha ou expira | A falha específica da API pode ser 400; `ERROR_INTERNAL` | `An internal error occurred`; `Failed to call API` | &#x200B;1. **Desenvolvedor:** retenha a ID de correlação pretendida e verifique se já existe um resultado ou uma alteração de associação. 2. **Administrador de Integração:** verifique a conectividade de ouvinte/serviço e coordene o suporte usando detalhes redigidos. 3. **Desenvolvedor:** decide repetir apenas depois de reconciliar o resultado incerto; a palavra interna não significa HTTP 500 ou repetição segura. |

Os erros de corpo compartilhado, ID de usuário e estado de grupo também se aplicam aos dois métodos assíncronos. Os nomes e erros de validação podem aparecer antes da verificação de tamanho, portanto, um lote grande malformado não precisa falhar primeiro com uma mensagem de tamanho.

### Falhas de conclusão assíncrona

Esses são os problemas de conclusão relatados após a aceitação. Eles não são o status HTTP da solicitação original. Uma conclusão com falha relata `data.status` como `FAILURE`, com o identificador em `data.error.errorCode` e o texto em `data.error.description` (consulte [Chaves de retorno de chamada exatas](#exact-callback-keys)). Processar o status real e os detalhes retornados.

| Problema de conclusão | Possível identificador/mensagem | Solução de problemas e proprietário solicitados |
| --- | --- | --- |
| O grupo está indisponível durante o processamento | `USER_GROUP_NOT_FOUND` / `User group not found` | &#x200B;1. **Desenvolvedor:** corresponda a conclusão ao lote de grupo/ação armazenado. 2. **Administrador:** verifique se o grupo foi removido ou se o destino estava errado em **Usuários > Grupos de Usuários**. 3. **Desenvolvedor:** escolha um destino existente aprovado antes de reenviar; não substitua um grupo diferente automaticamente. |
| O grupo foi excluído | `USER_GROUP_DELETED` / `User group is deleted` | &#x200B;1. **Desenvolvedor:** interrompa ações dependentes para o lote com falha. 2. **Administrador:** confirme o ciclo de vida pretendido do grupo e escolha um público ativo aprovado, se necessário. 3. **Desenvolvedor:** não repita uma gravação no grupo Excluído nem invente um corpo de restauração. |
| O grupo é somente leitura durante o processamento | `USER_GROUP_READ_ONLY` / `User group is read only` | &#x200B;1. **Desenvolvedor:** registra falha sem tratar o envio como sucesso. 2. **Administrador:** inspecione o grupo em **Usuários > Grupos de Usuários** e selecione um público editável com suporte. 3. **Desenvolvedor:** reenvie somente depois que o destino for apropriado; um Autor não pode conceder capacidade de edição. |
| A remoção deixaria um grupo vazio somente direto | `GROUP_CANNOT_BE_EMPTY` / `Group cannot be empty` | &#x200B;1. **Desenvolvedor:** reconcilie os usuários finais pretendidos e os grupos incluídos. 2. **Administrador:** aprove uma audiência não vazia ou uma decisão separada de exclusão de grupo. 3. **Desenvolvedor:** revise a operação planejada; não confie na aceitação para ignorar a verificação de estado final. |
| A atualização não foi concluída | `UPDATE_FAILED` / `Update failed` | &#x200B;1. **Desenvolvedor:** retenha a solicitação e o resultado real e verifique a associação atual. 2. **Administrador:** verifique o grupo e quaisquer edições simultâneas. 3. **Administrador de Integração:** coordene o suporte se o resultado permanecer incerto; tente novamente somente após a reconciliação. |
| Erro de processamento | `INTERNAL_ERROR`; o detalhe de acompanhamento pode variar | &#x200B;1. **Desenvolvedor:** registre o status/detalhes reais e inspecione a associação atual antes de repetir a solicitação. 2. **Administrador de Integração:** verifique o retorno de chamada e o problema de serviço com o suporte usando dados censurados. 3. **Administrador:** confirme o estado do grupo e o público pretendido; não altere as regras de grupo não relacionadas apenas para suprimir uma falha técnica. |
| Nenhum retorno de chamada de conclusão ou correlação pode ser encontrado | Nenhum resultado concluído estabelecido | &#x200B;1. **Desenvolvedor:** verifique o `event_id` imediato salvo, o nome do evento, a conta e os registros de retorno de chamada de cada evento. 2. **Administrador de Integração:** verifique **Webhooks**, seleção de gatilho, Status de Ativação, autenticação, URL de destino e **Webhooks de Teste**. 3. **Administrador/Desenvolvedor:** confirme a associação e reconcilie o resultado desconhecido antes de tentar novamente; um teste de conectividade não é um resultado em lotes. |

### Erros de serviço, downstream e gateway

| Condição | Tratamento de HTTP e mensagens | Solução de problemas e proprietário solicitados |
| --- | --- | --- |
| Outro erro de solicitação interna ou downstream | Algumas falhas da camada de API `ERROR_INTERNAL` / `ERROR_OTHER` são 400 com `An internal error occurred`; a conversão downstream exata pode variar | &#x200B;1. **Desenvolvedor:** inspecione o status/título real, preserve a operação pretendida e o estado de leitura antes de repetir uma gravação. 2. **Administrador:** verifique o estado do grupo/usuário relevante e se outro processo de conta aprovado está em execução. 3. **Administrador de Integração:** coordene o suporte se uma solicitação mínima válida continuar a falhar; forneça detalhes censurados, não tokens ou diagnósticos contendo informações pessoais. |
| Limitação | Um gateway pode retornar 429; o envelope de erro específico da operação desta família não é prometido | &#x200B;1. **Desenvolvedor:** honre Retry-After quando fornecido, reduza a simultaneidade e use backoff limitado para repetições apropriadas. 2. **Administrador de Integração:** revise o tráfego de aplicativo agregado e as taxas por operação publicadas. 3. **Desenvolvedor:** reconcilie uma gravação incerta antes de tentar novamente; nenhuma configuração de interface de usuário de grupo ou autor remove os limites de taxa. |
| Status do serviço de gateway, método, tipo de mídia ou upstream fora dos erros de API listados | Os gateways podem retornar 403, 404, 405, 406, 415, 5xx ou um corpo diferente | &#x200B;1. **Desenvolvedor:** verifique o host, o método, o caminho, os cabeçalhos e solicite identificadores sem registrar segredos. 2. **Administrador de Integração:** investigue a autorização, a política de gateway ou a disponibilidade do serviço conforme indicado pela resposta real. 3. **Administrador/Autor:** verifique a configuração de grupo ou conteúdo somente quando o erro identificar esse recurso; não use edições de interface do usuário como um reparo universal. |
| HTTP 200 com resultados ou avisos parciais/vazios | Inspect `data`, IDs solicitadas versus retornadas, continuação e `meta.errors` quando presentes | &#x200B;1. **Desenvolvedor:** não pressupõe que cada ID ou campo solicitado foi retornado; reconcilie a resposta completa. 2. **Administrador:** confirme o grupo/usuário/catálogo pretendido de forma independente na interface do usuário correspondente. 3. **Desenvolvedor:** repita apenas a leitura autorizada necessária ou escale uma discrepância reprodutível; uma lista vazia não é prova de entrada válida ou nenhum dado de conta. |

## Observações importantes sobre o uso

- **Escolha a função efetiva deliberadamente.** Um aluno pode listar apenas seus próprios grupos por meio de uma operação de aluno suportada. O acesso de administrador não torna o filtro de comunicado somente do aluno um parâmetro de administrador.
- **Tratar a associação direta e efetiva separadamente.** Um usuário pode aparecer por meio de um grupo incluído, e uma exclusão pode afetar o público final. Os corpos de adição/remoção direta não são um editor de critérios completo.
- **Não use modelos de resposta como corpos de gravação.** Criação e PUT usam campos de nome simples/descrição; a associação usa um wrapper de matriz de identificador de usuário. Uma ID de grupo não é uma ID de usuário.
- **Não inferir um tamanho máximo de grupo a partir de um limite de solicitação.** O limite de criação para 100 usuários, o tamanho de lote assíncrono para 20 usuários, o limite de pesquisa de 10 IDs e os tamanhos de página de leitura atendem a finalidades diferentes.
- **Manter pesquisas de ID conhecida separadas dos filtros.** Os filtros podem ser ignorados com `ids`; uma combinação de solicitações não é uma regra de autorização ou seleção de dados confiável.
- **Verifique a resposta que realmente chegou.** Um grupo criado usa 201; as três operações síncronas sem conteúdo usam 204; um envio assíncrono usa 200 com `event_id`. Não exija um recurso JSON em uma resposta sem conteúdo.
- **Um título de erro não é uma classe HTTP.** Várias falhas de camada de API com um título de erro interno são HTTP 400. Alguns objetos ausentes também retornam 400, não 404.
- **Não existe nenhum gráfico de inclusão aqui.** Relacionamentos ausentes não provam a ausência de membros. Use as leituras separadas suportadas, não os caminhos de inclusão inventados ou a pluralização de recursos genéricos.
- **Não transformar a pesquisa em uma garantia de exclusividade.** Ler os detalhes do grupo selecionado e confirmar sua adequação. A semântica de correspondência de nome exato e a política de nome duplicado não são garantidas por este guia.
- **Um cursor é um contexto de continuação temporária.** Não o mantenha como um ponto de verificação de sincronização durável. As listas de grupos não são um feed de exclusão/alteração ou um instantâneo atômico.
- **Use a correlação assíncrona com cuidado.** Preserve `event_id` e correlacione cada evento de retorno de chamada. Não presuma que a reutilização de um valor de chamador impede o envio duplicado ou que um carimbo de data/hora demonstra um prazo de processamento.
- **Coordenar alterações para o mesmo grupo.** Evite gravações sobrepostas não monitoradas ou uma mistura de edições de interface e API que seu aplicativo não consegue reconciliar. Essas operações não documentam um token de simultaneidade de cliente ou uma transação de várias solicitações.
- **Verifique separadamente o acesso de aprendizado downstream.** A associação a grupos, o compartilhamento de catálogos, a ativação de catálogos, as recomendações, a publicação de treinamento e a inscrição são configurações distintas.
- **Mantenha limites de segurança em sua integração.** IDs de grupo, dados de membros, tokens, autenticação de retorno de chamada e logs do Protect. Um campo de resposta ou filtro selecionado não é um limite de permissão.

## Crie fluxos de trabalho comuns

### Criar um público personalizado e confirmá-lo

1. **Administrador:** aprove a audiência e escolha os usuários iniciais qualificados na conta. Verifique se um grupo personalizado apropriado ainda não existe.
2. **Desenvolvedor:** envie o corpo de criação simples com 1 a 100 IDs de usuário ATIVAS distintas, usando um token autorizado de `admin:write`.
3. Registre a ID de grupo da resposta 201 e leia os detalhes do grupo com `admin:read`.
4. Confirme os metadados armazenados e os membros efetivos. Se a descrição foi omitida/vazia, inspecione o fallback armazenado em vez de presumir que ele permaneceu ausente.
5. Adicione mais usuários diretos por meio do fluxo de trabalho de associação compatível, confirmando cada solicitação ou lote. Não suponha que o grupo inicial e as gravações subsequentes sejam uma transação.
6. **Administrador:** configure separadamente qualquer compartilhamento de catálogo, recomendação, atribuição ou outro fluxo de trabalho dependente necessário.

### Reconciliar um público externo

1. **Desenvolvedor:** defina qual sistema possui a lista de usuários diretos pretendida. Não assuma que cada membro efetivo seja um membro direto que sua integração deve remover.
2. **Administrador:** inspecione inclusões e exclusões baseadas em grupo e concorde sobre como elas interagem com o público do sistema externo.
3. Leia os dados necessários de conta/usuário/grupo com a permissão apropriada, seguindo todas as páginas. Mapeie identidades externas para IDs de usuário numéricos ALM reais.
4. Separe as adições diretas planejadas das remoções diretas. Verifique a qualificação do usuário, a capacidade de edição do grupo e o requisito não vazio final antes de alterar qualquer coisa.
5. Use pequenas solicitações síncronas para um fluxo interativo aprovado ou envie lotes assíncronos de no máximo 20 usuários com registros de correlação separados.
6. Rastreie as falhas de maneira independente. Confirme a associação efetiva final após o processamento em vez de deduzi-la de uma contagem enviada.
7. Investigue a associação herdada ou excluída inesperada com o Administrador. Não substitua critérios não relacionados ou use um cursor de pesquisa salvo como ponto de partida da próxima sincronização.

### Alterar o nome de um grupo sem alterar a associação

1. **Administrador:** confirme o grupo personalizado editável exato e o novo nome/descrição aprovado.
2. **Desenvolvedor:** leia o grupo atual e envie PUT somente com os campos planos com suporte pretendidos. Omitir `data` inteiramente.
3. Verifique a ID do grupo retornada e leia os detalhes novamente. Confirme os valores armazenados em vez de confiar apenas em um status 200.
4. Deixe a associação direta, os grupos incluídos, as exclusões e o ciclo de vida do grupo inalterados. Uma descrição vazia não é uma operação de limpeza documentada.

### Investigar um catálogo ou recomendação ausente do aluno

1. **Desenvolvedor:** confirme o token do aluno e use a própria ID do aluno para a associação lida. Não use um token de aluno compartilhado para outra pessoa.
2. **Administrador:** verifique o aluno e a associação efetiva em **Usuários > Grupos de Usuários**, incluindo inclusões e exclusões.
3. Para acesso ao catálogo, marque **Catálogos > catálogo selecionado > Compartilhar internamente**, os grupos de destino e a habilitação do catálogo. Um resultado de grupo sozinho não concede acesso ao catálogo.
4. Para obter recomendações, verifique **Comunicados**, a configuração de exibição de público-alvo da Recomendação, publicação/agendamento e nome do grupo. O filtro somente de comunicado do aluno não é uma lista de todos os públicos-alvo do comunicado.
5. **Autor ou administrador proprietário do conteúdo:** verifique a publicação/disponibilidade do treinamento somente quando o problema de downstream identificar o conteúdo. A propriedade do conteúdo não concede permissões de edição de grupo.
6. Teste novamente a exibição apropriada do aluno. Não altere a associação de grupo apenas para contornar um token inválido, uma ID de usuário incorreta ou uma consulta sem suporte.

### Remover um público gerenciado por integração

1. **Desenvolvedor:** interrompa novas gravações automatizadas no grupo pretendido e reconcilie lotes assíncronos pendentes antes de uma alteração no ciclo de vida.
2. **Administrador:** revise o catálogo, a recomendação, a atribuição e as dependências de relatórios e decida se o grupo deve ser excluído.
3. Leia os detalhes do grupo para confirmar se o destino é um grupo personalizado editável e ainda não está Excluído.
4. Envie o DELETE de grupo suportado sem corpo e trate um 204 como um sucesso sem a análise JSON.
5. Confirme o estado do grupo por meio de uma leitura autorizada e atualize seus próprios registros. Não presuma que os registros de usuário foram excluídos, que as inscrições anteriores foram revertidas ou que existe um ponto de extremidade de restauração.
6. Se o resultado for incerto, inspecione o estado antes de tentar novamente. A exclusão repetida pode retornar um erro de grupo excluído.

## Preparar para inicialização

Use uma conta de teste e um pequeno conjunto de registros de teste aprovados. Exemplos de IDs neste guia não são dispositivos fixos de teste reais.

| Verificar | Proprietário | Critério de conclusão |
| --- | --- | --- |
| Região e autorização corretas | Administrador/Desenvolvedor de Integração | Os hosts de autorização e API correspondem à conta; os tokens são protegidos |
| Separação entre aluno/administrador | Desenvolvedor | A leitura automática do aluno funciona para o usuário conectado; operações de aluno não suportadas não são oferecidas |
| Ler solicitações | Desenvolvedor/Administrador | Listas de contas, detalhes, pesquisa, grupos filhos e grupos do usuário são interpretados como suas próprias formas de recursos |
| Paginação e filtros | Desenvolvedor | Os fluxos comuns de deslocamento e cursor de pesquisa são tratados separadamente; as pesquisas de ID não dependem de filtros; a exceção de comunicado do aluno é tratada |
| Corpo de criação plano | Desenvolvedor/Administrador | Um grupo personalizado de teste é criado com usuários iniciais qualificados, ID retornada registrada e valores armazenados confirmados |
| comportamento do PUT | Desenvolvedor/Administrador | O nome/descrição são lidos; os dados da associação não são enviados; valores nulos/vazios não são usados como uma garantia de compensação |
| Associação síncrona | Desenvolvedor/Administrador | Os resultados da adição/remoção são confirmados, incluindo casos de usuários já diretos, herdados, excluídos e últimos usuários |
| Envio assíncrono | Desenvolvedor | Cada lote fica dentro dos limites de usuários/metadados e é armazenado com seu próprio registro de grupo/ação/correlação |
| Conclusão assíncrona | Administrador/Desenvolvedor de Integração | Os retornos de chamada de adição e remoção reais são correspondidos, os status são processados e a associação pretendida é confirmada |
| Resultados e repetições desconhecidos | Desenvolvedor | Tempos limite, retornos de chamada repetidos, resultados ausentes e gravações ambíguas não produzem reenvio às cegas |
| Apresentação de erro | Desenvolvedor | O aplicativo aceita envelopes de erro variados, preserva títulos/IDs úteis e não expõe dados pessoais ou de diagnóstico |
| Exclusão de grupo | Administrador/Desenvolvedor | A exclusão de teste aprovada não retorna conteúdo e é confirmada separadamente do ciclo de vida do usuário ou da inscrição |
| Fluxos de trabalho dependentes | Administrador/Autor, onde aplicável | O compartilhamento do catálogo, os comunicados e os pré-requisitos de conteúdo são verificados independentemente |
| Controle de tráfego | Administrador/Desenvolvedor de Integração | As taxas de operação publicadas e as respostas de serviço observadas são respeitadas sem presumir endpoints não listados ilimitados |

Antes das alterações na produção, documente quem possui as regras do grupo, qual sistema possui associação direta, quem pode aprovar a exclusão e como a equipe resolverá um lote enviado com um resultado desconhecido. Nenhuma atomicidade de solicitação múltipla, entrega de uma única vez, garantia de tempo de conclusão ou capacidade ilimitada de lote/exportação é estabelecida por essas operações.

## Perguntas frequentes

**Um aluno pode criar ou modificar seu próprio grupo?**
Nenhuma operação nesta tag fornece esse recurso. A operação do aluno é `GET /users/{userId}/userGroups` para a própria ID do aluno autenticado. Criação, atualizações de metadados, alterações de associação, exclusão de grupo, listagem de conta, detalhes, pesquisa e leituras de grupo filho são operações de administrador aqui.

**O acesso de administrador inclui o filtro de comunicado do aluno?**
Não como um parâmetro de administrador publicado. `filter.announcedGroupsOnly` é somente do aluno e seu significado é específico para anúncios de recomendação qualificados. Não a adicione a uma solicitação de administrador esperando a visualização do aluno.

**Posso criar um grupo vazio ou criar um usando apenas um nome?**
Não por meio desta operação de criação. Envie um nome diferente de branco e entre 1 e 100 usuários ATIVOS distintos da mesma conta. O fluxo de trabalho de criação completo da interface do administrador baseado em regras é diferente do corpo público limitado mostrado aqui.

**Um grupo é limitado a 100 membros?**
O limite de 100 usuários se aplica à solicitação de criação inicial. Não estabelece um tamanho máximo de grupo permanente. O limite de solicitações assíncronas é separado por 20 usuários por lote, e um limite de associação síncrona não é especificado aqui.

**Por que a criação retorna 201 quando a referência mostra 200?**
A criação usa 201 Criado. Manipular o recurso de grupo retornado e registrar a ID de grupo real. Exclusão de grupo síncrono e adição/remoção de membro direto usam 204 sem corpo, mesmo quando a entrada de sucesso genérica da referência mostra 200.

**Devo colocar um corpo create ou PUT dentro de data.attributes?**
Não. Use a matriz de identificadores `name` simples, `description` e, para criação, a matriz inicial `data` mostrada na seção correspondente. PUT rejeita `data` não nulo. Um modelo de recurso de resposta não é um modelo de solicitação.

**DELETE sempre significa sem corpo?**
Não. A exclusão de grupo não tem corpo, mas as operações de DELETE de associação síncrona e assíncrona exigem o corpo de matriz `data`. Confirme se o cliente HTTP e os proxies o preservam.

**Posso usar include para recuperar membros do grupo ou grupos filhos?**
Não existe nenhum caminho de inclusão com suporte nesta família. Use a leitura separada de grupo filho imediato ou a API de usuário do administrador relacionada para membros efetivos. Uma inclusão ignorada não é uma expansão bem-sucedida e ainda pode afetar a validação genérica de tamanho de página.

**Por que a remoção de um usuário os deixa no grupo efetivo?**
A API remove uma inclusão direta, não um caminho baseado em regras, por meio de outro grupo incluído e não cria uma exclusão. O administrador deve inspecionar as regras de inclusão e exclusão. A remoção direta repetida não substitui essa alteração de regra.

**Por que a remoção do último usuário foi rejeitada?**
A operação não pode sair de um grupo somente direto sem nenhum usuário. Uma remoção assíncrona pode ser aceita primeiro e falhar essa condição de estado final posteriormente. Peça ao administrador para aprovar uma audiência não vazia apropriada ou uma decisão separada de exclusão de grupo.

**Um event_id assíncrono prova que os usuários foram alterados?**
Não. Reconhece a submissão. Aguarde o evento de conclusão de adição/remoção correspondente, inspecione seu status e confirme a associação pretendida onde necessário. Não é uma ID da API de trabalhos nem uma chave de idempotência documentada.

**Os metadados fornecidos voltarão inalterados?**
Usar valores concisos de cadeia não nulos. Outros valores podem ser normalizados em strings e o ALM pode adicionar ou gerar a ID de correlação. Compare o identificador retornado e a solicitação repetida real em vez de assumir a equivalência JSON arbitrária de ida e volta.

**Posso salvar um cursor de pesquisa e usá-lo para a próxima sincronização diária?**
Não trate um cursor como um ponto de verificação de sincronização durável. Ele pertence à sua sequência de solicitações e não estabelece um feed de alteração ou exclusão completo. Inicie uma nova verificação e reconcilie os resultados por identidade de recurso para uma sincronização posterior.

**Uma lista 200 vazia prova que as IDs de usuário, catálogo ou grupo eram válidas?**
Não. O comportamento de lista vazio ou parcial difere do comportamento de recurso único ausente. Confirme o recurso de destino separadamente. Um detalhe de grupo ausente pode retornar 400 `OBJECT_DOESNT_EXIST`, enquanto uma solicitação de grupos de usuários administrativos para um usuário numérico desconhecido pode retornar uma lista vazia.

**É garantido que nameStartsWith execute uma correspondência exata de prefixo?**
O nome do parâmetro e o texto de contenção de nome da referência não estabelecem a semântica de correspondência exata. Teste o comportamento de pesquisa de que seu aplicativo precisa, inspecione nomes retornados e use a ID do grupo selecionado para obter detalhes. Não use a pesquisa como uma verificação de exclusividade exata.

**Um autor pode reparar um erro OAuth ou um grupo somente leitura?**
Um autor não substitui permissões de grupo ou concessões OAuth. O administrador possui a configuração de grupo/usuário e o administrador de integração possui a autorização de aplicativos e a configuração de webhook. Envolva um autor de pré-requisitos específicos do conteúdo somente quando eles forem relevantes.

## Recursos adicionais

| Recurso | Use-o para |
| --- | --- |
| [Referência à API do Swagger dos EUA](https://learningmanager.adobe.com/docs/primeapi/v2/) | Selecionar a função e inspecionar a operação para uma conta dos EUA |
| [Referência à API do EU Swagger](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | Ponto de entrada de referência regional para uma conta UE |
| [Referência da API do Swagger APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | Ponto de entrada de referência regional para uma conta APAC |
| [Referência da API France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | Ponto de entrada de referência regional para uma conta da França |
| [Manual do Desenvolvedor do Adobe Learning Manager](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/integration/developer-manual) | Registro de aplicativo OAuth e conceitos gerais da API v2 |
| [Grupos de usuários no Adobe Learning Manager](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/admin/user-management/user-group) | Configuração de grupo do administrador, regras de inclusão/exclusão, edição, membros e exclusão |
| [Catálogos](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/admin/catalogs) | Configuração, ativação e compartilhamento de grupos do catálogo |
| [Comunicados](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/admin/announcements) | Público-alvo da recomendação e publicação/programação |
| [APIs públicas assíncronas para associação de grupo de usuários](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/api-changes/api-changes-alm#asynchronous-public-apis-for-user-group-membership) | Solicitação assíncrona pública e orientação de correlação |
| [Webhooks para adicionar e remover associação de grupo de usuários](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/integration/webhooks/webhooks#webhooks-for-adding-and-removing-user-group-membership) | Eventos de conclusão, exemplos de retorno de chamada e configuração do administrador de integração |

Use o host regional atribuído à conta para solicitações de autorização e API. Redija tokens e informações pessoais antes de compartilhar URL de solicitação, Curl, respostas ou registros de webhook. Testar alterações com registros de teste aprovados antes do uso da produção.
