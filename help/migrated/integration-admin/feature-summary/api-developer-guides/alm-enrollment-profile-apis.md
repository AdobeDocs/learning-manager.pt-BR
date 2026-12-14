---
title: APIs de perfil de registro do Adobe Learning Manager - Guia do desenvolvedor
description: Crie perfis de registro externos, integre alunos externos e mova alunos entre perfis.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: enrollment profile
guide_version: v3
endpoint_count: 7
http_methods:
  - GET
  - POST
  - PATCH
source-git-commit: 3c82d70e8e5056291636b22f0f03fc926236caca
workflow-type: tm+mt
source-wordcount: '12353'
ht-degree: 4%
---

# APIs do perfil de registro do Adobe Learning Manager

**URLs de solicitação regionais:** os exemplos de solicitação neste guia usam a região dos EUA. Confirme a região da sua conta e use os URLs de solicitação regionais correspondentes. Os exemplos foram testados em uma conta de região dos EUA e não foram testados separadamente nas outras regiões.

**Respostas e limites que se aplicam a cada operação deste guia**

- **Formato do erro.** Uma resposta de erro de API contém o status HTTP, um `title` em inglês e uma mensagem `source.info` com os detalhes. Um campo `code` é retornado apenas para erros “o objeto não existe”. Corresponder no status e `title`.
- **Falhas inesperadas.** Uma falha inesperada no lado do servidor retorna HTTP 400 com o título `Generic Error. Check your input.`
- **Token de acesso rejeitado.** Uma solicitação com um token de acesso inválido, expirado ou de escopo insuficiente é rejeitada pelo serviço de autorização com HTTP 401 e o título `Execution Error` antes de atingir a API.
- **Muitas solicitações.** As taxas de solicitação mostradas na referência da API são rótulos informativos. A taxa aplicada é configurada pela Adobe Learning Manager e pode variar por conta, aplicativo ou usuário. Operações que não têm uma taxa própria podem compartilhar um orçamento de solicitação para cada usuário e método HTTP. Uma solicitação acima do limite foi rejeitada com HTTP 429 e o corpo `{"message":"429 Too many requests"}`, que não segue o formato de erro acima. A resposta inclui `Retry-After` (o número de segundos de espera), `x-rate-limit` (a taxa configurada) e `x-burst` (o burst configurado). Aguarde `Retry-After` e tente novamente mais lentamente e com menor concorrência.

Conecte clientes, parceiros, fornecedores e outros alunos externos com a Adobe Learning Manager. As APIs de perfil de inscrição ajudam a criar perfis de registro externos, gerenciar suas configurações, adicionar alunos e mover alunos entre perfis.

Este guia aborda sete operações na família de API **perfil de inscrição**. Todos os sete exigem um token OAuth de contexto de administrador. Eles gerenciam o registro externo, não a inscrição em cursos ou caminhos de aprendizado.

**Antes de começar:** use uma conta de teste e identidades de teste aprovadas para alterações. As configurações do perfil podem afetar o registro, o estado do aluno, as atribuições do gerente e as notificações. Leia as configurações atuais antes de PATCH e leia o resultado após cada alteração.

[Abra a referência da API Swagger para a região da sua conta](#test-in-the-swagger-api-reference).

## Tabela de conteúdos

1. [Escopo e mapa de recursos](#scope-and-resource-map)
2. [Referência rápida e matriz de funções](#quick-reference-and-role-matrix)
3. [Dependências de configuração de administrador e integração](#admin-and-integration-setup-dependencies)
4. [Autenticação, regiões, privacidade e segurança para gravação](#authentication-regions-privacy-and-write-safety)
5. [Solicitações, paginação, classificação e limites](#requests-pagination-sorting-and-limits)
6. [Referência de campos de recurso e de identificador](#resource-fields-and-identifier-reference)
7. [Ponto de Extremidade 1: GET /externalProfiles](#endpoint-1)
8. [Ponto de Extremidade 2: POST /externalProfiles](#endpoint-2)
9. [Ponto de Extremidade 3: GET /externalProfiles/{id}](#endpoint-3)
10. [Ponto de extremidade 4: PATCH /externalProfiles/{id}](#endpoint-4)
11. [Ponto de extremidade 5: GET /externalProfiles/{id}/users](#endpoint-5)
12. [Ponto de extremidade 6: POST /externalProfiles/{id}/users](#endpoint-6)
13. [Ponto de Extremidade 7: POST /externalProfiles/{id}/users/{userId}](#endpoint-7)
14. [Recursos relacionados e incluem passo a passo](#related-resources-and-include-walkthrough)
15. [Solução de problemas de erros](#troubleshoot-errors)
16. [Observações importantes sobre o uso](#important-usage-notes)
17. [Crie fluxos de trabalho comuns](#build-common-workflows)
18. [Preparar para inicialização](#prepare-for-launch)
19. [Perguntas frequentes](#faq)
20. [Recursos adicionais](#additional-resources)

## Escopo e mapa de recursos

Um perfil de registro externo reúne um link de registro, um gerenciador de perfil, a alocação de vagas, a expiração e as configurações de registro para um público externo. Um perfil pode atender muitos alunos. Criar um perfil não cria um aluno nem atribui conteúdo de aprendizado.

| Recurso ou conceito | Significado | Distinção importante |
| --- | --- | --- |
| Perfil de registro externo | O recurso `externalProfile` retornado por esta família | Não é o atributo job-title `profile` em um `user` |
| Aluno externo | Um ALM `user` associado a um perfil de registro externo | Não é um visitante anônimo nem um recurso de inscrição no curso |
| Gerenciador de perfis | O aluno identificado pelo e-mail do gerente de perfil quando o usuário correspondente existe | Não enviar uma substituição de gerente ao criar um usuário de perfil |
| URL de registro | O `url` gerado para um perfil | Material de registro confidencial; não é um token de acesso OAuth |
| Chave de acesso | O `accessKey` gerado usado com a URL de registro | Não é a ID do perfil; não pode ser girado através do PATCH do perfil |
| Limite de vagas | A alocação de perfil definida por `seatLimit` | Não é um limite de vagas para instâncias de curso |
| Contagem de inscrições | O número de usuários ativos associados ao perfil | Não é uma contagem de inscrições no curso ou cada estado de usuário |
| Ativado | Controla a disponibilidade do perfil e participa da ativação/suspensão do aluno | Diferente de pausar novo registro |
| Pausado | Interrompe o novo registro por meio desse perfil | Não executa a ação de ativação/suspensão de `enabled` em todo o perfil |
| Expiração | A data de expiração do perfil | O processamento de perfil expirado pode desativar o perfil e suspender seus usuários |

### Limites desta família

Essas sete operações não fornecem exclusão de perfil, um GET de membro único no caminho do perfil, movimentações de usuários em massa, gerenciamento de senhas, uma API de logon, conclusão de verificação de e-mail ou gerenciamento de inscrição no curso. Use a interface do administrador compatível ou a família de API documentada separadamente para essas tarefas. Não inferir pontos de extremidade públicos de ações de interface do usuário.

## Referência rápida e matriz de funções

Os caminhos neste guia são relativos ao seu host regional seguido por `/primeapi/v2`. Os nomes e valores diferenciam maiúsculas de minúsculas. Os escopos OAuth são concessões de aplicativo, não simplesmente as funções que uma pessoa pode selecionar na interface do ALM.

| # | Operação | Contexto do aluno | Concessão OAuth do administrador | Resposta de sucesso |
| --- | --- | --- | --- | --- |
| 1 | `GET /externalProfiles` | Sem suporte | `admin:read` | `200`; matriz `data` de `externalProfile` |
| 2 | `POST /externalProfiles` | Sem suporte | `admin:write` | `200`; um `externalProfile` |
| 3 | `GET /externalProfiles/{id}` | Sem suporte | `admin:read` | `200`; um `externalProfile` |
| 4 | `PATCH /externalProfiles/{id}` | Sem suporte | `admin:write` | `200`; um `externalProfile` |
| 5 | `GET /externalProfiles/{id}/users` | Sem suporte | `admin:read` | `200`; matriz `data` de `user` |
| 6 | `POST /externalProfiles/{id}/users` | Sem suporte | `admin:write` | `200`; um `user` |
| 7 | `POST /externalProfiles/{id}/users/{userId}` | Sem suporte | `admin:write` | `201`; sem corpo de resposta |

A referência de API do aluno pode mostrar o modelo `externalProfile` sem expor essas operações. Uma definição de modelo não é permissão para chamar um ponto de extremidade. Somente o acesso à interface do autor, gerente ou administrador de integração não substitui o token de contexto do administrador e a concessão OAuth necessários. O acesso de administrador não é um superconjunto universal de APIs do aluno; siga as próprias regras de permissão da família de cada API.

Nenhuma taxa numérica de solicitações administrativas específicas do ponto de extremidade está listada para essas sete operações. Não aplique uma taxa da família de API do usuário ou dos pontos de extremidade do aluno. Mantenha a simultaneidade da solicitação limitada e siga a orientação de manipulação de resposta na seção [Solicitações, paginação, classificação e limites](#requests-pagination-sorting-and-limits).

## Dependências de configuração de administrador e integração

### Preparar a integração

1. O Administrador de Integração registra o aplicativo em **Aplicativos** e seleciona as permissões de leitura/gravação necessárias do administrador. Obtenha um token de contexto de administrador para a conta desejada.
2. O administrador confirma a região da conta, o público externo e o e-mail do gerente de perfil pretendido. Use endereços de e-mail de teste aprovados antes de enviar notificações ao aluno.
3. Em **Administradores > Usuários > Externos**, inspecione os perfis existentes, seu status, expiração, configurações de registro e **Vagas utilizadas**. Reutilize um perfil apropriado existente em vez de criar nomes duplicados.
4. Confirme se a conta requer um identificador exclusivo do usuário. Concorde com qual sistema de identidade fornece esse valor e quais campos ativos de aluno externo estão ativados.
5. Decida separadamente se o perfil deve ser ativado, se o registro deve ser pausado, se a verificação de email é necessária e quais domínios de email podem ser registrados.
6. Registre o URL da imagem atual e a configuração de inatividade antes de qualquer PATCH de perfil. Omitir essas configurações pode limpá-las.

### Criar ou inspecionar um perfil na interface do administrador

O administrador pode abrir **Usuários > Externos > Adicionar** para criar um perfil de registro externo. As configurações de perfil incluem **Nome do Perfil**, **Email do Gerente**, **Limite de Vagas** e **Expiração**. A opção de imagem e as **Configurações avançadas** fornecem a imagem do perfil, o requisito de logon, os domínios permitidos e a configuração de verificação de email.

A página Usuários Externos também fornece o controle de status, a URL de registro e as **Ações > Pausar/Retomar**. Selecione **Vagas usadas** para inspecionar alunos. Para mover um aluno selecionado na interface, use **Ações > Alterar Perfil**.

### Mapa de dependências de configuração para API

| Proprietário e configuração | Impacto da API | Diretrizes de integração |
| --- | --- | --- |
| Administrador de integração: permissões e token do aplicativo | Controla o acesso autorizado à API | Selecionar a concessão OAuth necessária; alterar um seletor de função de referência não altera um token |
| Administrador: estado ativado pelo perfil | A criação de usuários rejeita perfis desativados; alterar o estado pode ativar ou suspender usuários com perfis | Revise o impacto do aluno antes de alterar `enabled` |
| Administrador: pausar/retomar | A criação de usuários rejeita perfis pausados | Use `paused` para gerenciar novos registros, não como substituto de uma decisão de estado habilitado |
| Administrador: alocação de vagas | Afeta novos usuários e move-se para o perfil | Vagas **Usadas** do Inspect e entenda as diferentes regras de contagem na Seção 5 |
| Administrador: expiração do perfil | Afeta o registro e o processamento do ciclo de vida do perfil expirado | Estender apenas a data não reativa os usuários suspensos |
| Administrador: email e associação do gerente | Afeta as relações de subordinação; as alterações do gerente exigem um membro de perfil existente qualificado | Verificar a lista de membros antes de alterar `managerEmail` |
| Administrador: domínios permitidos | Restringe os domínios de email de novos usuários | Usar valores de domínio aprovados exatos, como `@example.com` |
| Administrador: verificação por email | Afeta os tokens de verificação e as notificações do aluno | Criar um usuário não é prova de que o aluno verificou o endereço de e-mail |
| Administrador: configuração de inatividade | Controla a exclusão automática de alunos externos inativos; consulte o aviso na Seção 6 | Preserve o valor `loginRequired` atual ao atualizar outra configuração. Não defina um valor, a menos que a exclusão de alunos inativos seja aprovada |
| Administrador: imagem de perfil | Um valor de imagem de PATCH omitido pode remover a imagem existente | Manter o `imageUrl` atual quando a imagem deve permanecer |
| Administrador: UUID da conta e configuração de campo ativo | Afeta os identificadores exclusivos necessários e os campos de usuário externo aceitos | Não suponha que as configurações de identidade de uma conta se apliquem a outra |
| Administrador: configurações de gamificação | A participação no perfil também depende da configuração da conta | `gamificationEnabled` neste recurso é uma configuração de perfil, não uma maneira de ignorar a configuração da conta |

Um Autor não possui configurações de perfil externo e não pode corrigir uma concessão OAuth, um token ou um erro de formato JSON por meio de controles de criação. A administração de perfis e a criação de conteúdo são tarefas separadas.

## Autenticação, regiões, privacidade e segurança para gravação

Use o host atribuído à sua conta do ALM para solicitações de autorização e API. Não selecione outra região para solucionar um problema de autorização ou visibilidade dos dados.

### Teste na referência da API do Swagger

| Região Conta | Referência da API do Swagger | Host da API |
| --- | --- | --- |
| EUA | [Abrir a referência da API Swagger dos EUA](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| UE | [Abrir a referência de API EU Swagger](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [Abrir a referência de API do Swagger APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| França | [Abrir a referência da API France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

1. Abra a referência para a região da sua conta. Em **Selecionar Função**, escolha **Administrador** para as sete operações deste guia. Selecionar **Aluno** não disponibiliza as operações para um token de aluno.
2. Selecione **Autorizar** e use a conta correspondente e as permissões de aplicativo aprovadas. Mantenha os tokens e os segredos do aplicativo privados.
3. Expanda o **perfil de registro**, abra a operação e insira o caminho e os valores de consulta. Para uma operação JSON-body, use o exemplo de corpo de solicitação separado em sua seção de ponto final após substituir os valores fictícios.
4. Selecione **Experimente!** para enviar a solicitação. A **URL de Solicitação** do Inspect, o valor de **Curl** gerado, o status HTTP e o corpo da resposta. O valor de Curl é exibido pela referência; este guia não requer sua cópia ou execução.
5. Confirme o host regional e a conta pretendida. Redija tokens de acesso, informações pessoais, chaves de acesso de registro e URLs de registro antes de compartilhar a solicitação ou resposta.

**Experimente! envia uma solicitação real.** Use uma conta de teste para criação, alterações de perfil, criação de usuário e movimentações. Os exemplos abaixo usam IDs fictícias, emails e identificadores exclusivos. Substitua-os por valores aprovados da sua conta. Exemplos de valores não estabelecem que uma solicitação será bem-sucedida. Os exemplos de respostas são ilustrações abreviadas, não exportações de contas ou a garantia de que cada atributo opcional será exibido.

### Cabeçalhos

```http
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Para as três gravações de corpo JSON, use também:

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

O POST de movimentação de usuário não tem **corpo**. Não substitua o parâmetro de consulta `targetEPId` necessário por um atributo JSON.

### Privacidade e menos privilégio

- Mantenha os tokens de administrador em um back-end confiável. Não exponha um ponto de extremidade de encaminhamento que permita que um navegador envie IDs de usuário ou perfis arbitrários com suas credenciais de administrador.
- Emails do gerenciador de perfis, listas de membros, campos ativos, metadados e relacionamentos de relatórios podem conter informações pessoais ou organizacionais. Recupere e retenha somente o que o aplicativo precisa.
- Tratar `accessKey` e o `url` gerado como material de registro. Compartilhe um URL de registro válido apenas com o público-alvo; não o coloque em logs públicos ou análises.
- Uma URL de registro não é permissão para chamar APIs administrativas. Não anexe tokens de portador ao compartilhar um link de registro.
- Usar as IDs de perfil e usuário retornadas para a conta desejada. Não tente mover usuários entre contas com esse fluxo de trabalho.

### Tratamento seguro de gravações

Leia o destino antes de atualizá-lo ou movê-lo. Mantenha as alterações desejadas e as configurações originais no registro de operações da integração. Essas solicitações não fornecem uma chave de prevenção de duplicação documentada.

Uma alteração do gerenciador de perfis pode ser concluída antes que outro campo de PATCH fornecido seja rejeitado. A criação de usuários externos também inclui atualizações de acompanhamento. Após um erro, tempo limite ou resposta interrompida, leia o perfil ou o estado do usuário antes de decidir se deseja tentar novamente. Não assumir uma resposta com falha significa que não ocorreu nenhuma alteração.

Para uma resposta de movimentação `201` sem corpo, não tente analisar uma cadeia vazia como JSON. Confirme o resultado com leituras separadas.

## Solicitações, paginação, classificação e limites

### Formatos de solicitação

| Operação | Formato de solicitação | Regra importante |
| --- | --- | --- |
| `POST /externalProfiles` | `data.type` e `data.attributes` | Tipo `externalProfile`; quatro atributos necessários |
| `PATCH /externalProfiles/{id}` | `data.id`, `data.type` e `data.attributes` | A ID do corpo deve identificar o mesmo perfil do caminho; mantenha configurações que não devem ser limpas |
| `POST /externalProfiles/{id}/users` | `data.type` e `data.attributes` | Tipo `user`; nome e email necessários; sem substituição de `data.id` ou gerente |
| `POST /externalProfiles/{id}/users/{userId}` | Parâmetros de caminho e consulta | Necessário `targetEPId`; **sem corpo** |
| Todas as operações do GET aqui | Parâmetros de caminho e de consulta compatíveis | Sem corpo de solicitação |

Use o objeto externo `data` exatamente como mostrado nos exemplos de gravação. Um estoque de campos de resposta não é uma lista de campos graváveis. Não copie uma resposta completa do GET, URL de registro gerado, chave de acesso, contagem ou relacionamentos para uma solicitação de criação.

### Paginação e classificação

Somente a lista de perfis e a lista de usuários são paginadas nessa família.

| Parâmetro ou comportamento | Lista de perfis | Perfil-lista de usuários |
| --- | --- | --- |
| `page[offset]` | Inteiro não negativo; padrão `0` | Inteiro não negativo; padrão `0` |
| `page[limit]` | Padrão `10`; até `100` sem `include` | Padrão `10`; até `100` sem `include` |
| `page[cursor]` | Não compatível | Não compatível |
| `ids` filtro de lote | Não compatível | Não compatível |
| `sort` controlado por solicitação | Sem suporte; os perfis são listados por nome em ordem crescente | Sem suporte; não depende de uma ordem de membros estável |
| `include` | Sem expansão de recursos relacionados | Sem expansão de recursos relacionados |

Comece com `page[limit]=10`. Use um tamanho de página positivo para a digitalização. Um valor `include` não vazio reduz a validação de limite de página para `10`, mas não habilita a expansão nesses pontos de extremidade; deixe `include` desativado.

Para uma página maior sem inclusão:

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalProfiles?page[offset]=0&page[limit]=100
```

Para a próxima página de deslocamento, mantenha a conta, a função, os filtros e o tamanho da página. Preferir um `links.next` retornado quando presente. Se o aplicativo avançar, deslocará a si mesmo de acordo com o tamanho de página solicitado, protegerá contra páginas repetidas e reconciliará resultados por tipo de recurso e ID.

As listas não são um feed de alteração durável ou um instantâneo estável. Registros simultâneos, movimentações, alterações de estado ou exclusões podem alterar uma varredura. Não armazene um deslocamento como um ponto de verificação de sincronização durável. Os cursores de outros pontos de extremidade do ALM também não são pontos de verificação de sincronização duráveis e não são entradas para essas listas.

### Estados de usuário e número de licenças

| Valor ou ação | Usuários contados ou retornados |
| --- | --- |
| Perfil `enrollmentCount` | Usuários de perfil ativos |
| Lista de membros sem `filter.userStates` | `ACTIVE`, `DELETED` e `SUSPENDED` |
| Lista de membros com `filter.userStates=ACTIVE` | Somente usuários ativos |
| Verificação de capacidade do perfil de novo usuário | Contagem ativa comparada com o limite de vagas |
| Mover para um perfil de destino | Os usuários de destino ativos e suspensos consomem a capacidade verificada pela movimentação |

Portanto, o comprimento da lista de membros padrão não é intercambiável com `enrollmentCount` ou a capacidade de movimentação disponível. Os usuários removidos são excluídos dos resultados dos membros, e as exclusões podem encurtar uma página. Uma lista vazia não é prova de que o perfil fornecido existe.

### Limites e tratamento da resposta

| Entrada ou comportamento | Regra |
| --- | --- |
| Nome do perfil | No máximo `25` caracteres; usar um valor cortado significativo |
| `seatLimit` | Número JSON integral de `1` a `99998` |
| Expiração do perfil fornecido | Data futura estritamente anterior a `2032-12-31T18:29:59.999Z` |
| IDs de perfil e de destino | Cadeias de caracteres numéricas obtidas de leituras ou criação de perfil |
| Movimentação de membro | Um usuário de caminho por solicitação, não um array ou lote |
| Tamanho da página sem `include` | Até `100`; padrão `10` |
| Inclusões aninhadas nesta família | Sem suporte; não há permissão para incluir profundidade |
| Taxa de administração específica do ponto de extremidade | Nenhuma taxa numérica listada |

Enviar datas no formulário de carimbo de data/hora estilo UTC demonstrado, por exemplo `2028-12-31T18:29:59.000Z`. Escolha um valor futuro dentro do limite permitido em vez de reutilizar uma data de exemplo antiga. Enviar números e booleanos como números JSON e booleanos, não strings entre aspas.

Não trate a ausência de uma taxa de pontos de extremidade numéricos como uso ilimitado. Para uma resposta HTTP `429`, honre `Retry-After` quando fornecido e reduza a simultaneidade. Reconcilie os resultados da gravação antes de tentar novamente; use repetições vinculadas somente onde a operação e a falha fizerem isso apropriado. Corrija erros de entrada antes de reenviá-los.

## Referência de campos de recurso e de identificador

### atributos externalProfile

Uma resposta de perfil coloca seu identificador e tipo de recurso em `data.id` e `data.type`. Os campos abaixo estão abaixo de `data.attributes`. Os valores opcionais podem estar ausentes; as respostas de criação não substituem uma GET de acompanhamento ao confirmar os padrões armazenados.

| Atributo | Tipo de JSON | Significado e orientação por escrito |
| --- | --- | --- |
| `name` | String | Necessário na criação; máximo de 25 caracteres; pode ser atualizado |
| `managerEmail` | String | Necessário na criação; alterá-lo posteriormente requer um membro ativo existente qualificado do perfil ativado |
| `seatLimit` | Inteiro | Necessário na criação; valores permitidos de `1` a `99998`; pode ser atualizado |
| `expiry` | Carimbo de data/hora da cadeia | Necessário na criação; um novo valor fornecido deve ser futuro e estar abaixo do limite superior |
| `enabled` | Booleano | O padrão é `true` para um novo perfil quando omitido; alterá-lo pode afetar o estado membro |
| `paused` | Booleano | Novos perfis iniciam sem pausa; altere pelo PATCH após a criação, não confiando em um valor de criação |
| `allowedDomains` | Matriz de cadeias de caracteres | Sufixos de email aprovados, como `@example.com`. Um endereço de email é aceito quando termina com qualquer valor listado; a comparação diferencia maiúsculas de minúsculas. Sempre inclua o `@` à esquerda: um valor como `example.com` também aceita `user@notexample.com` e `@example.com` não aceita subdomínios como `user@mail.example.com`. Uma matriz vazia remove a restrição de domínio |
| `verifyEmail` | Booleano | O padrão é `false` para um novo perfil; habilita o fluxo de trabalho de verificação de email quando verdadeiro |
| `gamificationEnabled` | Booleano | O padrão é `false` para um novo perfil; a participação do perfil funciona com a configuração da conta |
| `loginRequired` | Inteiro | Período de exclusão automática em dias; o intervalo armazenado é de 0 a 65.535. Aplica-se somente quando maior que 0 e um valor omitido significa sem limite. Consulte o aviso abaixo. Omitir do PATCH limpa a configuração atual |
| `imageUrl` | URL da string | Referência da imagem do perfil; omiti-la do PATCH pode remover a imagem atual |
| `enrollmentCount` | Inteiro | Contagem de usuários ativos; os valores fornecidos são ignorados na criação de perfis e no PATCH |
| `accessKey` | String | Chave de acesso de registro gerada; não pode ser alterada por meio do PATCH |
| `url` | URL da string | URL de registro gerado; use o valor retornado em vez de criar um |

>[!WARNING]
>
>`loginRequired` controla a exclusão automática.** Enquanto um perfil está habilitado e `loginRequired` é maior que 0, um processo agendado exclui os alunos externos ativos do perfil que não têm função adicional e cuja última entrada registrada é anterior a esse número de dias. Defina `loginRequired` somente quando o administrador aprovar a exclusão de alunos inativos. Omita-o quando não desejar a exclusão automática e não copie um valor de um exemplo ou de outro perfil.

O recurso de perfil não tem relações para expandir. Use `data.type = externalProfile`; não adicione `attributes.type` como uma configuração de registro ou um discriminador de recurso alternativo.

### Regras de preservação de PATCH de perfil

| Campo | Quando omitido do PATCH | Alteração deliberada |
| --- | --- | --- |
| `name`, `managerEmail`, `expiry` | Valor atual mantido; strings vazias também o retêm | Fornecer o novo valor e satisfazer suas regras de validação |
| `seatLimit` | Valor atual retido | Fornecer um inteiro permitido |
| `accessKey` | Valor atual mantido; uma sequência vazia também o retém | Rotação não é suportada; uma chave diferente fornecida não vazia é rejeitada |
| `allowedDomains` | Lista atual retida | Fornecer a lista de substituição; `[]` remove a restrição |
| `enabled`, `paused`, `verifyEmail`, `gamificationEnabled` | Valor atual retido | Forneça `true` ou `false` deliberadamente |
| `imageUrl` | A imagem atual pode ser removida | Copiar o URL atual se a imagem precisar permanecer |
| `loginRequired` | A configuração de inatividade atual está desmarcada | Copiar o valor do dia atual se ele precisar permanecer |
| `enrollmentCount` | Não é uma configuração gravável | Não enviar |

>[!IMPORTANT]
>
>Leia o perfil primeiro. Manter o URL da imagem atual e o período de inatividade ao atualizar um campo não relacionado. Manter os mesmos nomes de campo não faz com que todos os campos omitidos se comportem como uma atualização parcial comum.

### Campos de resposta do usuário

As listas de membros e as respostas de criação retornam `user`, não `externalProfile` e não um recurso composto de usuário de perfil. `data` é uma matriz para uma lista de membros e um objeto para criação do usuário.

| Atributo ou relacionamento | Tipo de JSON | Significado |
| --- | --- | --- |
| `attributes.name`, `attributes.email` | Strings | Identidade do aluno e nome de exibição |
| `attributes.userUniqueId` | String | Valor de identidade exclusivo definido pela conta; não `data.id` |
| `attributes.userType`, `attributes.state` | Strings | População de usuários e estado de usuário atual; criar entradas usa `EXTERNAL` e `ACTIVE` |
| `attributes.profile` | String | Valor do perfil do usuário/cargo; não é uma ID de perfil externa |
| `attributes.avatarUrl`, `attributes.bio` | Strings | Referência e biografia do avatar |
| `attributes.uiLocale`, `attributes.contentLocale`, `attributes.timeZoneCode` | Strings | Preferências de exibição do usuário, idioma do conteúdo e fuso horário |
| `attributes.fields`, `attributes.metadata` | Objetos | Campos ativos e metadados do usuário configurados |
| `attributes.roles` | Matriz de cadeias de caracteres | Etiquetas de função do usuário; não concessões OAuth |
| `attributes.lastLoginDate` | Cadeia de carimbo de data/hora | Data de logon gravada quando retornada |
| `attributes.pointsEarned`, `attributes.pointsRedeemed` | Inteiros | Valores do ponto de gamificação quando retornados |
| `attributes.gamificationEnabled` | Booleano | Valor de gamificação do usuário quando retornado |
| `attributes.enrollOnClick` | Booleano | Preferência de registro do usuário |
| `attributes.preferredResolution` | String | Preferência de resolução do usuário |
| `attributes.binUserId` | String | Identificador de usuário binário quando retornado; não a ID de usuário do caminho numérico |
| `relationships.account.data` | Objeto de identificador de recurso | Vinculação de conta com `type=account` e seu `id` |
| `relationships.manager.data` | Objeto de identificador de recurso | Vinculação de gerente com `type=user` e seu `id`, quando retornada |

Este é um inventário de campo de resposta, não uma permissão para enviar todos esses valores durante a criação do usuário. Use as entradas de criação documentadas no [Ponto de extremidade 6](#endpoint-6) e use as APIs de Usuário documentadas separadamente para outras tarefas de gerenciamento de usuários.

### Onde obter cada identificador

| Valor usado neste guia | Onde obter | Como é usado |
| --- | --- | --- |
| ID do perfil de origem, como `22001` | `GET /externalProfiles` -> cada `data[].id` ou `POST /externalProfiles` -> `data.id` | Detalhes do perfil/caminho do PATCH e perfil de origem para chamadas de membros |
| ID do perfil de destino, como `22002` | A mesma lista de perfis ou a resposta de criação do perfil de destino; confirme com `GET /externalProfiles/{id}` | `targetEPId` valor de consulta para uma movimentação |
| ID de usuário membro, como `74002` | `GET /externalProfiles/{id}/users` -> cada `data[].id` ou criação de membro -> `data.id` | O caminho de movimentação `{userId}` e a pesquisa de `GET /users/{id}` |
| ID de usuário do gerenciador de perfis, como `74001` | A lista de usuários do perfil ou a resposta de um usuário autorizado `relationships.manager.data.id` | Pesquisa de usuário separada; identifique o e-mail correto do gerente, não uma substituição de criação |
| ID da conta, como `1001` | Resposta do usuário autorizado -> `relationships.account.data.id` | Corresponder um recurso de conta incluído; não é um parâmetro de entrada para esses sete pontos de extremidade |
| `userUniqueId` Existente | Autorizado `GET /users/{id}` -> `data.attributes.userUniqueId` | Reconciliação de identidade; nunca a substitua por `data.id` numérico |
| `userUniqueId` de novo aluno | O sistema de identidade responsável pelo valor exclusivo aprovado do novo aluno | Forneça quando a conta de destino exigir; um novo usuário não tem ID de usuário do ALM existente para procurar |
| Email do gerente para uma alteração | O membro ativo existente retornou `attributes.email`; use um `GET /users/{id}` autorizado, se necessário | Forneça `managerEmail` somente após verificar a associação e o estado do perfil |

Armazenar IDs exatamente como retornados, como strings. Não derive uma ID de usuário de uma URL de registro, construa uma ID de um email, divida IDs de recurso não relacionadas ou confunda uma chave de acesso com uma ID de perfil. Essas operações não consomem IDs de curso, caminho de aprendizado, certificação, módulo ou inscrição no curso.

## Ponto de Extremidade 1

**GET /externalProfiles**

Liste os perfis de registro externos da conta do administrador autenticado. Use esta operação para descobrir IDs de perfil e inspecionar configurações de registro antes de fazer uma alteração.

| Acesso ou comportamento | Valor |
| --- | --- |
| Contexto do aluno | Sem suporte |
| Concessão OAuth do administrador | `admin:read` |
| Taxa específica do ponto de extremidade | Nenhuma taxa de administração numérica está listada |
| Corpo da solicitação | Nenhum |
| Êxito | `200`; matriz `data` de recursos `externalProfile` |
| Paginação | Deslocamento; deslocamento padrão `0`, limite `10` |
| Classificação | Nome de perfil crescente; nenhum parâmetro de consulta `sort` com suporte |
| Incluir | Sem expansão de recursos relacionados |

### Parâmetros

| Parâmetro | Localização | Obrigatório | Entrada padrão e aceita |
| --- | --- | --- | --- |
| `page[offset]` | Consulta | Não | `0`; inteiro não negativo |
| `page[limit]` | Consulta | Não | `10`; use um valor positivo até `100` sem `include` |

Nenhum parâmetro de ID de conta é necessário: o contexto autenticado determina a conta. Não há entrada de classificação com suporte para `ids`, `page[cursor]`, pesquisa de nome ou controle de solicitação nesta operação.

### Solicitação sem inclusão

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalProfiles?page[offset]=0&page[limit]=10
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Resposta abreviada

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/externalProfiles?page[offset]=0&page[limit]=10"
  },
  "data": [
    {
      "id": "22001",
      "type": "externalProfile",
      "attributes": {
        "name": "Partner Academy",
        "managerEmail": "casey.chen@example.com",
        "seatLimit": 50,
        "enrollmentCount": 0,
        "expiry": "2028-12-31T18:29:59.000Z",
        "enabled": false,
        "paused": false,
        "allowedDomains": ["@example.com"],
        "verifyEmail": true,
        "gamificationEnabled": false
      }
    }
  ]
}
```

Copiar `data[].id` para leitura de perfil, PATCH, lista de membros ou movimentação de origem/destino posterior. Leia `enrollmentCount` como a contagem de usuários ativos, não o tamanho de uma exportação de membros de todos os estados. Trate qualquer chave de acesso e URL de registro retornados como confidenciais, mesmo que sejam omitidos desta amostra.

### Paginação, erros e avisos

Siga `links.next` quando retornado, mantendo o mesmo contexto de solicitação. Uma lista vazia de perfis de conta é um resultado válido. Não use a ordem de páginas ou um deslocamento como ponto de verificação de sincronização.

Deslocamentos negativos, formatos de número inválidos e limites de página excessivos produzem erros de entrada; uma página acima do limite aceito produz `400` com o título `Page limit exceeded`. Uma função não autorizada produz `401` com o título `Unauthorized Access`. Use a seção [Solucionar erros](#troubleshoot-errors) para obter as etapas de resolução ordenadas.

Se os perfis esperados estiverem ausentes, confirme primeiro o contexto da conta e do token e, em seguida, peça ao Administrador para inspecionar **Usuários > Externos**. Alterar para um token de aluno ou adicionar `include=users` não transformará a lista de perfis em uma API de lista de alunos ou membros.

## Ponto de Extremidade 2

**POST /externalProfiles**

Crie um perfil de registro externo e obtenha sua ID de perfil e o URL de registro gerado. Isso não cria seu gerente como usuário nem inscreve ninguém no conteúdo de aprendizado.

| Acesso ou comportamento | Valor |
| --- | --- |
| Contexto do aluno | Sem suporte |
| Concessão OAuth do administrador | `admin:write` |
| Taxa específica do ponto de extremidade | Nenhuma taxa de administração numérica está listada |
| Corpo da solicitação | Objeto JSON necessário com o externo `data` |
| Êxito | `200`; um recurso `externalProfile` |
| Paginação, classificação, inclusão | Não aplicável; sem expansão de recursos relacionados |

### Pré-requisitos e valores para substituir

1. O Administrador de Integração fornece um token de contexto de administrador aprovado com `admin:write`.
2. O administrador verifica **Usuários > Externos** em busca de um perfil existente com o nome pretendido e revisa a alocação de vaga solicitada. Os nomes de perfil devem ser distintos na conta.
3. Escolha um email de gerente aprovado e configurações de domínio. O e-mail do gerente não precisa identificar um aluno já criado no momento da criação do perfil; a criação deste perfil não cria esse aluno.
4. Substitua o nome, o email, o domínio, a expiração, a contagem de estações e as configurações opcionais de exemplo pelos valores de teste desejados. O nome deve caber em 25 caracteres e a expiração deve ser datada no limite com suporte.
5. Este exemplo cria explicitamente um perfil **desabilitado** para que suas configurações possam ser revisadas antes de habilitá-lo. Se `enabled` for omitido, um novo perfil assumirá `true` como padrão.

### Campos de solicitação

| Campo | Obrigatório | Regra de entrada |
| --- | --- | --- |
| `data.type` | Sim | Literal `externalProfile` |
| `data.attributes.name` | Sim | Cadeia de caracteres não vazia, máximo de 25 caracteres |
| `data.attributes.managerEmail` | Sim | Cadeia de caracteres de email válida |
| `data.attributes.expiry` | Sim | Carimbo de data/hora futuro estritamente anterior a `2032-12-31T18:29:59.999Z` |
| `data.attributes.seatLimit` | Sim | Número JSON integral de `1` a `99998` |
| `data.attributes.enabled` | Não | Booleano; padrão `true` |
| `data.attributes.allowedDomains` | Não | Matriz de cadeias de caracteres de sufixo de domínio aprovadas; ausente/vazio significa que não há restrição de domínio |
| `data.attributes.verifyEmail` | Não | Booleano; padrão `false` |
| `data.attributes.gamificationEnabled` | Não | Booleano; padrão `false` |
| `data.attributes.loginRequired` | Não | Período de exclusão automática em dias; consulte o aviso na Seção 6. Omitir, a menos que pretenda excluir automaticamente |
| `data.attributes.imageUrl` | Não | Referência de perfil-imagem aprovada existente, quando usada; não é um upload de imagem |

Não enviar `data.id`, `enrollmentCount`, `accessKey` ou `url` como configurações de criação. O perfil inicia sem pausa; aplique uma pausa no PATCH após a criação, se necessário.

### Método e caminho

```http
POST https://learningmanager.adobe.com/primeapi/v2/externalProfiles
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

### Corpo da solicitação JSON

```json
{
  "data": {
    "type": "externalProfile",
    "attributes": {
      "name": "Partner Academy",
      "managerEmail": "casey.chen@example.com",
      "expiry": "2028-12-31T18:29:59.000Z",
      "seatLimit": 50,
      "enabled": false,
      "allowedDomains": ["@example.com"],
      "verifyEmail": true,
      "gamificationEnabled": false
    }
  }
}
```

### Resposta abreviada

A chave e o URL abaixo são valores de exemplo deliberadamente inutilizáveis. Use os valores retornados reais apenas em seu fluxo de trabalho de registro aprovado.

```json
{
  "data": {
    "id": "22001",
    "type": "externalProfile",
    "attributes": {
      "name": "Partner Academy",
      "managerEmail": "casey.chen@example.com",
      "expiry": "2028-12-31T18:29:59.000Z",
      "seatLimit": 50,
      "enabled": false,
      "accessKey": "example-access-key-not-valid",
      "url": "https://learningmanager.adobe.com/eplogin?groupid=22001&accesskey=example-access-key-not-valid"
    }
  }
}
```

### Confirmar o resultado

1. Registre o `data.id` retornado; não o calcule a partir do nome ou da URL de registro.
2. Chame `GET /externalProfiles/{id}` com essa ID e um token `admin:read`. Confirme o nome, o email do gerente, a expiração, as licenças, o estado ativado, a lista de domínios, a configuração de verificação e o período de inatividade.
3. Em **Administrador > Usuários > Externo**, inspecione o novo perfil e suas configurações. O exemplo permanece desativado até uma alteração intencional de estado ativado.
4. Ative-o por meio do PATCH ou Admin UI compatível somente quando estiver pronto para registro. Verifique o URL retornado/atual antes de compartilhá-lo com o público aprovado.

### Erros e advertências

Atributos necessários ausentes produzem `400` com o título `Field Missing`; o detalhe identifica um campo ausente. Tipos de atributo inválidos produzem `Field Type incorrect`. A validação de nome/email/data, nomes de perfil duplicados e verificações de alocação de licença da conta podem rejeitar a solicitação. O intervalo de assento inteiro é mais estreito do que simplesmente aceitar qualquer número positivo.

A validação dos quatro valores fornecidos continua por nome, email do gerente, expiração e limite de vagas depois que os campos de solicitação são analisados. Corrija todos os valores necessários; não faça com que um aplicativo dependa da ordenação de vários erros de campo ausente. Consulte a seção [Solução de problemas](#troubleshoot-errors).

A ativação de um perfil pode acionar notificações para o gerenciador de perfis. Se uma resposta for interrompida, leia a lista de perfis e corresponda ao registro pretendido antes de criar outro. Não reproduzir automaticamente a criação do perfil após um tempo limite.

## Ponto de Extremidade 3

**GET /externalProfiles/{id}**

Recupere as configurações de um perfil de registro externo. Use essa chamada antes de PATCH, antes de compartilhar um URL de registro e antes de selecionar um destino de movimentação.

| Acesso ou comportamento | Valor |
| --- | --- |
| Contexto do aluno | Sem suporte |
| Concessão OAuth do administrador | `admin:read` |
| Taxa específica do ponto de extremidade | Nenhuma taxa de administração numérica está listada |
| Corpo da solicitação | Nenhum |
| Êxito | `200`; um recurso `externalProfile` |
| Paginação, classificação, inclusão | Não aplicável; sem expansão de recursos relacionados |

### Parâmetros

| Parâmetro | Localização | Obrigatório | Entrada e origem |
| --- | --- | --- | --- |
| `id` | Caminho | Sim | ID do perfil numérico de `GET /externalProfiles` -> `data[].id` ou criação de perfil -> `data.id` |

### Solicitação sem inclusão

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Resposta abreviada

```json
{
  "data": {
    "id": "22001",
    "type": "externalProfile",
    "attributes": {
      "name": "Partner Academy",
      "managerEmail": "casey.chen@example.com",
      "seatLimit": 50,
      "enrollmentCount": 0,
      "expiry": "2028-12-31T18:29:59.000Z",
      "enabled": false,
      "paused": false,
      "allowedDomains": ["@example.com"],
      "verifyEmail": true,
      "gamificationEnabled": false
    }
  }
}
```

### Como usar o resultado

Leia `data.attributes`, não `data.relationships.manager` ou uma chave genérica `model`. O gerenciador de perfil é representado pelo atributo email; a lista de membros é um endpoint separado.

Mantenha a URL da imagem atual, se houver, e o valor `loginRequired` atual antes do PATCH. Inspect `enabled`, `paused` e `expiry` separadamente: um valor habilitado não cancela uma pausa ou uma data de registro expirada.

### Erros e advertências

Uma ID de perfil não numérica produz `400` com o título `Incorrect field value`. Uma ID numérica que não existe (por exemplo, em `GET /externalProfiles/{id}`) produz HTTP `404` com o título genérico `An internal error occurred`; não há um título não encontrado dedicado. Uma função não autorizada produz `401` com o título `Unauthorized Access`. Se uma ID fornecida não puder ser recuperada, redescubra o perfil com a lista de perfis da conta e peça para o administrador verificar **Usuários > Externos**.

Uma resposta vazia de `GET /externalProfiles/{id}/users` não substitui essa verificação de existência/configurações. Atributos e links opcionais podem ser omitidos de respostas encurtadas. Não inferir uma ID de usuário gerente de `managerEmail` ou uma configuração de imagem de um avatar de usuário não relacionado.

## Ponto de Extremidade 4

**PATCH /externalProfiles/{id}**

Atualize as configurações de registro de um perfil, incluindo estado ativado/pausado, licenças, expiração, domínios permitidos, verificação, configuração de inatividade, referência de imagem ou gerenciador de perfil qualificado.

| Acesso ou comportamento | Valor |
| --- | --- |
| Contexto do aluno | Sem suporte |
| Concessão OAuth do administrador | `admin:write` |
| Taxa específica do ponto de extremidade | Nenhuma taxa de administração numérica está listada |
| Corpo da solicitação | Objeto JSON necessário com `data.id`, `data.type` e atributos pretendidos |
| Êxito | `200`; um recurso `externalProfile` |
| Paginação, classificação, inclusão | Não aplicável; sem expansão de recursos relacionados |

**Ler antes de PATCH:** omitir `imageUrl` pode remover a imagem existente, incluindo seu ativo de imagem armazenado. A omissão de `loginRequired` limpa a configuração de inatividade. Copie seus valores atuais para a solicitação quando eles precisarem permanecer. Outros campos têm as regras de preservação separadas na seção [Regras de preservação de PATCH de perfil](#profile-patch-preservation-rules).

### Parâmetros e identificadores de corpo

| Parâmetro ou campo | Localização | Obrigatório | Entrada e origem |
| --- | --- | --- | --- |
| `id` | Caminho | Sim | ID numérica do perfil na lista de perfis ou na resposta de criação |
| `data.id` | corpo JSON | Sim | A mesma ID de perfil do caminho, como uma sequência de caracteres |
| `data.type` | corpo JSON | Sim | Literal `externalProfile` |
| `data.attributes` | corpo JSON | Sim, para uma alteração de configurações | Configurações desejadas, com valores de imagem/inatividade mantidos quando necessário |

Não há substituição somente consulta para este corpo JSON. Use os atributos permitidos e as regras específicas de campo na Seção 6, em vez de copiar toda a resposta GET.

### Pré-requisitos e valores para substituir

1. Obtenha `admin:write` para a alteração e `admin:read` para as verificações antes e depois.
2. Lido `GET /externalProfiles/22001`, substituindo `22001` pela ID retornada do perfil de teste pretendido. Mantenha as configurações atuais e analise o impacto com o administrador.
3. Este primeiro corpo destina-se ao **perfil de teste sem imagem criado no Ponto de Extremidade 2**, que não tem período de inatividade. Ele renomeia e ativa esse perfil. O corpo omite `loginRequired`, portanto, a exclusão automática permanece desativada para este perfil.
4. Para qualquer outro perfil, substitua o nome e as configurações deliberadamente. Se ele tiver uma imagem, adicione `imageUrl` com sua URL atual retornada para mantê-la. Se ele tiver um período de inatividade, adicione `loginRequired` com seu valor atual exato para mantê-lo; omiti-lo limpa o período.
5. Ativar ou desativar um perfil preenchido existente pode alterar os estados do aluno. Peça ao administrador para revisar **Usuários > Externos > Vagas usadas** antes de alterar `enabled`.

### Método e caminho

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

### Corpo da solicitação JSON

```json
{
  "data": {
    "id": "22001",
    "type": "externalProfile",
    "attributes": {
      "name": "Partner Academy East",
      "enabled": true
    }
  }
}
```

### Resposta abreviada

```json
{
  "data": {
    "id": "22001",
    "type": "externalProfile",
    "attributes": {
      "name": "Partner Academy East",
      "managerEmail": "casey.chen@example.com",
      "seatLimit": 50,
      "expiry": "2028-12-31T18:29:59.000Z",
      "enabled": true
    }
  }
}
```

Uma resposta de atualização pode omitir atributos que não foram fornecidos mesmo quando a configuração armazenada permanece inalterada. Leia o perfil novamente para confirmar todas as configurações, incluindo a imagem, a restrição de domínio, a verificação, o estado de pausa e a contagem atual de usuários ativos.

### Alterar o gerenciador de perfis

Uma alteração de email do gerente é compatível quando o perfil está ativado e o gerente proposto é um membro ativo existente do mesmo perfil. Um novo email arbitrário não é suficiente.

1. Use `GET /externalProfiles/22001/users?filter.userStates=ACTIVE` para identificar o gerenciador proposto. Se necessário, obtenha o email de um `GET /users/{id}` autorizado usando uma ID de usuário retornada.
2. Confirme o perfil pretendido e o aluno qualificado com o Administrador em **Usuários > Externos > Vagas usadas**. Use uma alteração aprovada por conta que não introduza um ciclo de relatório.
3. O próximo corpo novamente presume que o perfil de teste não tem imagem e nenhum período de inatividade. Substitua o email fictício pelo email real desse membro ativo existente. Se o perfil tiver um período de inatividade, adicione `loginRequired` com seu valor atual exato; omiti-lo limpa o período.

Método e caminho: `PATCH https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001`. Concessão OAuth necessária: `admin:write`; retenha os cabeçalhos JSON mostrados acima.

```json
{
  "data": {
    "id": "22001",
    "type": "externalProfile",
    "attributes": {
      "managerEmail": "morgan.patel@example.com"
    }
  }
}
```

Depois, GET o perfil para confirmar `managerEmail`. Leia os usuários afetados por meio de pesquisas de API de usuário autorizado para confirmar as relações de relatório e peça ao administrador para inspecionar os detalhes do membro.

**Importante:** uma alteração de gerente pode entrar em vigor antes que uma validação posterior de chave de acesso, nome, expiração ou estação falhe. Mantenha as alterações do gerente separadas das alterações não relacionadas onde for possível. Após qualquer atualização do gerenciador falhar ou ser interrompida, leia o perfil novamente antes de tentar novamente.

### Confirmar o resultado

1. GET a mesma ID de perfil com `admin:read` e compare cada configuração pretendida com o estado anterior.
2. Confirme se as configurações que você pretendia manter ainda estão presentes, especialmente `imageUrl` e `loginRequired`.
3. Para alterações de estado ativado, peça que o administrador inspecione os estados do aluno no perfil. Para uma alteração de gerente, inspecione o e-mail do gerente e os relacionamentos de relatório afetados.
4. Revise o URL de registro atual e as notificações conforme apropriado antes de abrir o registro para o público.

### Erros, ordem de validação e advertências

O caminho deve ser numérico, a ID do corpo deve identificar esse mesmo perfil e qualquer nome fornecido, e-mail do gerente, validade ou valor da estação deve atender às suas regras de validação. Um `accessKey` não vazio fornecido deve ser igual à chave existente; um valor omitido ou vazio a retém. Esta operação não pode girar a chave. `enrollmentCount` é ignorado como uma configuração de gravação.

Depois de analisar e corresponder o perfil, a validação/alteração do gerente ocorre antes da validação da chave de acesso, do nome, da expiração e do limite de vagas. É por isso que um erro de entrada posterior não deve ser tratado como uma reversão da alteração do gerente.

Os detalhes comuns de `400` incluem `Incorrect id supplied in the body`, `accessKey can not be updated` e `Given Email does not belong to a valid user for the given external profile`. Um perfil desabilitado, uma associação de gerente inválida ou uma condição de ciclo de relatório podem rejeitar uma alteração de gerente. Use a seção [Solucionar erros](#troubleshoot-errors) para etapas e propriedade específicas de erro.

Use `paused` para a configuração de registro de pausa/retomada. Estender uma expiração não reativa por si só os alunos suspensos; revise os resultados do estado ativado e dos membros separadamente. Renomear um perfil preenchido também afeta as informações vinculadas ao perfil/grupo, portanto coordene a alteração com o administrador.

## Ponto de Extremidade 5

**GET /externalProfiles/{id}/users**

Liste os usuários associados a um perfil de registro externo. Use as IDs de usuário retornadas para leituras de detalhes de usuário autorizado ou para uma mudança para outro perfil. Esse ponto de extremidade lista os usuários da plataforma, não as inscrições no curso.

| Acesso ou comportamento | Valor |
| --- | --- |
| Contexto do aluno | Não suportado, incluindo um aluno externo que solicitou seu próprio perfil |
| Concessão OAuth do administrador | `admin:read` |
| Taxa específica do ponto de extremidade | Nenhuma taxa de administração numérica está listada |
| Corpo da solicitação | Nenhum |
| Êxito | `200`; matriz `data` de recursos `user` |
| Paginação | Deslocamento; deslocamento padrão `0`, limite `10` |
| Classificação | Nenhum parâmetro de consulta `sort` com suporte; não depende da ordem de membros estáveis |
| Incluir | Sem expansão de recursos relacionados |

### Parâmetros

| Parâmetro | Localização | Obrigatório | Padrão e entrada |
| --- | --- | --- | --- |
| `id` | Caminho | Sim | ID do perfil na lista de perfis ou na resposta de criação |
| `page[offset]` | Consulta | Não | `0`; inteiro não negativo |
| `page[limit]` | Consulta | Não | `10`; use um valor positivo até `100` sem `include` |
| `filter.userStates` | Consulta | Não | Separados por vírgula `ACTIVE`, `DELETED`, `SUSPENDED`; todos os três são selecionados quando omitidos |

Use os valores exatos de estado maiúsculo. Não presuma que o padrão seja somente usuários ativos. Não há suporte para filtro `ids` ou entrada de cursor.

### Limpar solicitação sem filtro de inclusão ou estado

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001/users?page[offset]=0&page[limit]=10
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Esta chamada pode retornar usuários ativos, excluídos e suspensos.

### Solicitação somente ativa

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001/users?filter.userStates=ACTIVE&page[offset]=0&page[limit]=10
Authorization: Bearer <admin-read-token>
```

### Usuários ativos e suspensos

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001/users?filter.userStates=ACTIVE,SUSPENDED&page[offset]=0&page[limit]=10
Authorization: Bearer <admin-read-token>
```

### Resposta abreviada

O vínculo de gerente neste exemplo pressupõe que o usuário do gerenciador de perfil correspondente já existe.

```json
{
  "data": [
    {
      "id": "74002",
      "type": "user",
      "attributes": {
        "name": "Jordan Lee",
        "email": "jordan.lee@example.com",
        "userType": "External",
        "state": "ACTIVE"
      },
      "relationships": {
        "account": {
          "data": {"id": "1001", "type": "account"}
        },
        "manager": {
          "data": {"id": "74001", "type": "user"}
        }
      }
    }
  ]
}
```

Leia cada `data[].id` como uma ID de usuário do ALM. `relationships.manager.data` é apenas vínculo, não o registro completo do gerente. Para recuperar informações relacionadas, use uma pesquisa de API de Usuário autorizada, conforme mostrado na seção [Recursos relacionados e inclua o passo a passo](#related-resources-and-include-walkthrough); adicionar `include=manager` a este ponto de extremidade de membro de perfil não o expande.

### Paginação, erros e avisos

Reter `filter.userStates` e o tamanho da página durante uma verificação. Siga os links de continuação quando presentes e proteja-se contra páginas repetidas. As exclusões de usuários expurgados podem encurtar uma página e as alterações de associação simultâneas podem alterar os resultados. Reconcilie verificações de associação importantes com leituras novas de perfil/usuário em vez de tratar uma verificação de deslocamento como um instantâneo imutável.

Uma ID numérica de perfil sem associação correspondente pode retornar:

```json
{
  "data": []
}
```

Isso não prova que a ID do perfil é válida. Confirme o perfil separadamente com `GET /externalProfiles/{id}`.

Valores de estado incorretos produzem `400` com o título `Field Type incorrect`. Deslocamentos negativos, números malformados e limites excessivos de página também são erros de entrada. Uma ID de perfil não numérica produz `Incorrect field value`; uma função não autorizada produz `401` com o título `Unauthorized Access`. Consulte a seção [Solução de problemas](#troubleshoot-errors).

Se um aluno estiver inesperadamente ausente, verifique os estados selecionados, todas as páginas relevantes e o perfil pretendido. O administrador deve inspecionar **Usuários > Externos > Vagas utilizadas**. Não trate o `enrollmentCount` somente ativo do perfil como o tamanho esperado de uma lista com todos os estados.

## Ponto de Extremidade 6

**POST /externalProfiles/{id}/users**

Crie um novo aluno externo em um perfil de registro externo existente. Este não é um ponto de extremidade para anexar um usuário existente por ID ou converter um usuário interno. Um aluno externo existente pode ser movido pelo Ponto de extremidade 7 quando elegível.

| Acesso ou comportamento | Valor |
| --- | --- |
| Contexto do aluno | Sem suporte |
| Concessão OAuth do administrador | `admin:write` |
| Taxa específica do ponto de extremidade | Nenhuma taxa de administração numérica está listada |
| Corpo da solicitação | Objeto JSON necessário com externo `data` e tipo `user` |
| Êxito | `200`; um recurso `user` com sua ID |
| Paginação, classificação, inclusão | Não aplicável; sem expansão de recursos relacionados |

### Pré-requisitos e valores para substituir

1. Obtenha `admin:write` para criação e `admin:read` para leituras de confirmação.
2. Obtenha a ID do perfil de `GET /externalProfiles` ou da criação do perfil e, em seguida, GET esse perfil. Ele deve estar ativado, não pausado, não expirado e ter capacidade para um novo aluno ativo.
3. O administrador verifica **Usuários > Externos**, **Vagas utilizadas**, domínios permitidos e configurações de verificação. Confirme se a conta está disponível para criação de usuário.
4. Use um novo endereço de email aprovado que ainda não esteja registrado na conta. Verifique os registros internos, externos e de usuários excluídos existentes antes de tratar um conflito de email como um problema de novo registro.
5. Confirme o requisito de identificador exclusivo da conta. Use o corpo mínimo somente quando a conta não exigir `userUniqueId`; caso contrário, use a variante de identificador exclusivo abaixo.
6. Substitua `22001`, o nome da amostra, o email e qualquer identificador exclusivo fornecido com valores de teste aprovados. O nome é cortado e não pode ficar vazio nem conter somente espaços.

O perfil determina o fluxo de trabalho do gerente. Criar um perfil com um e-mail do gerente não cria esse registro de usuário do gerente. Para um relacionamento de gerente preenchido, verifique primeiro se o usuário do gerente pretendido existe nesse perfil.

### Parâmetros e campos de corpo

| Parâmetro ou campo | Localização | Obrigatório | Regra de entrada |
| --- | --- | --- | --- |
| `id` | Caminho | Sim | ID numérica existente do perfil de leitura ou criação do perfil |
| `data.type` | corpo JSON | Sim | Literal `user` |
| `data.attributes.name` | corpo JSON | Sim | Nome do aluno não vazio |
| `data.attributes.email` | corpo JSON | Sim | Endereço de email válido, não usado e aprovado |
| `data.attributes.userType` | corpo JSON | Não | Se fornecido, exato `EXTERNAL`; assume como padrão `EXTERNAL` quando omitido |
| `data.attributes.state` | corpo JSON | Não | Se fornecido, exato `ACTIVE`; assume como padrão `ACTIVE` quando omitido |
| `data.attributes.userUniqueId` | corpo JSON | Condicional | Necessário quando a conta exigir; use um valor de identidade exclusivo aprovado |

Não envie `data.id`, `attributes.manager` ou uma substituição de relação de gerente. Não copie função, progresso, pontos ou outros campos de resposta para a solicitação como um conjunto gravável assumido. Esses exemplos usam intencionalmente as entradas de registro documentadas.

### Método e caminho

```http
POST https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001/users
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

### Corpo mínimo de JSON

Use esse formulário quando a conta não exigir um identificador exclusivo de usuário separado.

```json
{
  "data": {
    "type": "user",
    "attributes": {
      "name": "Jordan Lee",
      "email": "jordan.lee@example.com",
      "userType": "EXTERNAL",
      "state": "ACTIVE"
    }
  }
}
```

### Corpo JSON quando um identificador exclusivo do usuário é necessário

O método e o caminho permanecem `POST https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001/users`, com `admin:write` e os mesmos cabeçalhos JSON. Substitua o identificador fictício pelo valor exclusivo pertencente ao sistema de identidade do aluno. Este é um corpo alternativo para a mesma criação, não uma segunda solicitação a ser enviada após o corpo mínimo.

```json
{
  "data": {
    "type": "user",
    "attributes": {
      "name": "Jordan Lee",
      "email": "jordan.lee@example.com",
      "userType": "EXTERNAL",
      "state": "ACTIVE",
      "userUniqueId": "11111111-2222-4333-8444-555555555555"
    }
  }
}
```

Se o recurso de identificador exclusivo da conta estiver desativado, um `userUniqueId` fornecido será ignorado como entrada de criação. Não depende do envio dele para ativar esse recurso de conta. Quando o recurso está ativado, um valor ausente, em branco ou duplicado deve ser corrigido para que a criação seja bem-sucedida.

### Resposta abreviada

Este exemplo presume que o usuário do gerente `74001` já existe no perfil. Leia as IDs retornadas reais; não reutilize essas IDs fictícias.

```json
{
  "data": {
    "id": "74002",
    "type": "user",
    "attributes": {
      "name": "Jordan Lee",
      "email": "jordan.lee@example.com",
      "userType": "External",
      "state": "ACTIVE"
    },
    "relationships": {
      "account": {
        "data": {"id": "1001", "type": "account"}
      },
      "manager": {
        "data": {"id": "74001", "type": "user"}
      }
    }
  }
}
```

A solicitação usa maiúsculas `EXTERNAL`; um valor de exibição retornado pode ser `External`. Use o valor de solicitação necessário em vez de copiar o valor de exibição de volta para um corpo de criação.

### Confirmar o resultado

1. Armazene o `data.id` retornado como a nova ID de usuário do ALM. Não substitua `userUniqueId` por ele.
2. Leia a lista de membros do perfil, selecionando `filter.userStates=ACTIVE` ao verificar a nova associação ativa, e localize a ID retornada.
3. Use um `GET /users/{id}` autorizado para a ID retornada para inspecionar a identidade, o estado e o vínculo do gerente. Se um identificador exclusivo necessário para a conta foi fornecido, confirme seu valor retornado.
4. O administrador verifica **Usuários > Externos > Vagas utilizadas**. Revise o fluxo de trabalho de verificação/notificação configurado; a criação não prova a verificação por e-mail, o logon ou uma interação de registro concluída pelo aluno.

### Ordem de validação e erros

A solicitação é verificada quanto a campos obrigatórios, ID de usuário/entrada de gerente proibida, população/estado permitidos, nome não vazio e email válido. As verificações de registro abrangem, então, a existência do perfil, a disponibilidade da conta, o estado ativado, o estado de pausa, a capacidade, a expiração, a validade/exclusividade do e-mail, a exclusividade do identificador exclusivo, os domínios permitidos e o identificador exclusivo obrigatório da conta.

Exemplos de informações de erro retornadas incluem `UserID should not be populated while creating the object.`, `UserType should be EXTERNAL only.`, `UserState should be ACTIVE only.`, `UUID is missing` e `User with this email-id is already registered`. O mesmo texto `email-id provided is invalid` pode identificar um domínio não permitido, bem como um problema de formato de email. Use as verificações ordenadas na seção [Solucionar erros](#troubleshoot-errors).

A criação inclui atualizações de acompanhamento do usuário. Uma falha durante essas atualizações pode deixar o aluno criado. Após um tempo limite ou erro, inspecione a lista de membros e o usuário correspondente antes de tentar novamente. Não crie uma segunda identidade ou altere o email de uma pessoa existente apenas para suprimir uma resposta de email duplicado.

## Ponto de Extremidade 7

**POST /externalProfiles/{id}/users/{userId}**

Mova um aluno externo existente de um perfil de registro externo de origem para outro perfil na conta pretendida. Esta não é uma solicitação para criar um usuário, transferir uma identidade entre contas do ALM ou mover registros de inscrição do curso.

| Acesso ou comportamento | Valor |
| --- | --- |
| Contexto do aluno | Sem suporte |
| Concessão OAuth do administrador | `admin:write` |
| Taxa específica do ponto de extremidade | Nenhuma taxa de administração numérica está listada |
| Corpo da solicitação | **Nenhum corpo** |
| Êxito | `201 Created`; sem corpo de resposta |
| Paginação, classificação, inclusão | Não aplicável; sem expansão de recursos relacionados |

### Pré-requisitos e valores para substituir

1. Obter IDs de perfil de origem e destino de `GET /externalProfiles`. Confirme cada um até `GET /externalProfiles/{id}` na conta desejada.
2. Obtenha a ID de usuário do aluno na lista de membros do perfil de origem, não de uma ID adivinhada, e-mail ou valor de cargo/perfil do usuário.
3. Confirme se o aluno pertence ao perfil de origem e não é seu gerente de perfil. As IDs dos perfis de origem e destino devem ser diferentes.
4. O administrador analisa a alocação de licença do perfil de destino e os usuários ativos/suspensos em **Usuários > Externos > Licenças usadas**. Contagem de usuários de destino ativos e suspensos para a capacidade verificada por uma movimentação.
5. Revise o estado de destino habilitado e as alterações esperadas de gerente/perfil. Uma movimentação para um perfil desabilitado define o aluno movido para `SUSPENDED`; um destino habilitado define o aluno para `ACTIVE`.
6. Substitua a origem `22001`, o usuário `74002` e o destino `22002` por IDs retornadas. Use um aluno por solicitação.

### Parâmetros

| Parâmetro | Localização | Obrigatório | Entrada e origem |
| --- | --- | --- | --- |
| `id` | Caminho | Sim | ID do perfil de origem da lista de perfis ou da resposta de criação |
| `userId` | Caminho | Sim | ID numérica do usuário do ALM na lista de membros desse perfil de origem ou na resposta de criação do usuário |
| `targetEPId` | Consulta | Sim | ID do perfil de destino diferente da lista de perfis ou da resposta de criação de destino |

### Solicitação: nenhum corpo

```http
POST https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001/users/74002?targetEPId=22002
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Não envie um corpo JSON, uma matriz `userIds` ou um atributo `targetEPId` de substituição. O destino pertence à sequência de consulta.

### Resposta de sucesso

```http
HTTP/1.1 201 Created
```

Não há nenhum recurso de resposta para analisar. Um cliente deve manipular este sucesso vazio sem um erro de análise JSON.

### Confirmar o resultado

1. Leia as listas de membros de origem e de destino usando os estados de usuário desejados e todas as páginas relevantes. Confirme se a ID de usuário retornada não é mais um membro da origem e se está presente no destino.
2. Use um `GET /users/74002` autorizado, substituindo a ID fictícia, para inspecionar o estado do aluno e o vínculo do gerente.
3. Peça ao administrador para confirmar a mudança por meio de **Usuários > Externos > Vagas utilizadas** para o perfil de destino.
4. Revise as notificações e quaisquer alterações de relatórios/perfis/grupos. O atributo `profile` do usuário não é uma ID de associação e pode manter um valor de cargo editado de forma independente; não use essa cadeia de caracteres sozinha como prova da movimentação.

### Erros e advertências

`targetEPId` ausente produz `400` com o título `Missing Parameter`. Valores iguais de origem/destino produzem `400` com título `Incorrect field value` e detalhe `External profile ids can't be same.`. Valores de origem/destino não numéricos produzem um erro de entrada; IDs de usuário malformadas podem produzir a resposta genérica de erro de entrada.

Um usuário fora do perfil de origem, um perfil ausente, o gerenciador de perfil de origem ou uma capacidade de destino insuficiente podem rejeitar a movimentação. Consulte a seção [Solucionar erros](#troubleshoot-errors) para obter as verificações e os proprietários correspondentes.

Mover não é uma atualização inofensiva de rótulo de diretório: o estado do aluno, as relações de relatório, os valores padrão de perfil/grupo e as notificações podem ser alterados. Se a resposta for interrompida, verifique as associações e o usuário antes de enviar a movimentação novamente.

## Recursos relacionados e incluem passo a passo

### Incluir suporte por operação e função

As sete operações do Perfil de Registro não se expandem `include`. Um perfil externo não tem relações para expandir. Uma resposta de membro que tenha vínculo de usuário não adiciona suporte de inclusão ao ponto de extremidade do membro ou à sua operação de criação.

| Operação | Contexto do aluno | Suporte a inclusão de administrador | Forma suportada para obter informações relacionadas |
| --- | --- | --- | --- |
| `GET /externalProfiles` | Sem suporte | Sem expansão | Ler atributos de perfil; usar o ponto de extremidade do membro separado para usuários |
| `POST /externalProfiles` | Sem suporte | Sem expansão | Ler a ID do perfil retornado |
| `GET /externalProfiles/{id}` | Sem suporte | Sem expansão | Ler as configurações do perfil e usar leituras de membro/API de usuário separadas |
| `PATCH /externalProfiles/{id}` | Sem suporte | Sem expansão | GET o perfil atualizado e os usuários afetados separadamente |
| `GET /externalProfiles/{id}/users` | Sem suporte | Sem expansão | Usar cada ID de usuário retornada em uma solicitação de detalhes de Usuário autorizado |
| `POST /externalProfiles/{id}/users` | Sem suporte | Sem expansão | Uso retornou `data.id` em uma solicitação de detalhes de Usuário autorizado |
| `POST /externalProfiles/{id}/users/{userId}` | Sem suporte | Sem expansão; êxito vazio | Ler as associações e o usuário movido separadamente |

Não anexe `include=users`, `include=manager` ou um caminho de perfil aninhado a essas operações como uma forma de recuperar uma resposta composta. A presença genérica de um modelo na referência da API não altera o suporte ao ponto de extremidade.

### Chaves JSON exatas

| Informações | Chave para inspecionar |
| --- | --- |
| Perfil principal em uma resposta detalhada/de criação/atualização | `data`, com `data.type = externalProfile` |
| Perfis em uma lista | Cada objeto em `data[]` |
| Configurações do perfil | `data.attributes` ou `data[index].attributes` |
| Email do gerenciador de perfis | `data.attributes.managerEmail`; não é uma relação de identificador de usuário |
| Usuários em uma lista de membros do perfil | Cada objeto em `data[]`, com `type = user` |
| Aluno recém-criado | `data`, com `data.type = user` |
| Identificador do gerente do aluno | `data.relationships.manager.data`, ou o caminho equivalente em cada item de lista |
| Identificador da conta do aluno | `data.relationships.account.data`, ou o caminho equivalente em cada item de lista |
| Os recursos expandidos de uma API de usuário de suporte incluem | Nível superior `included[]`, correspondido por `type` e `id` |

Um objeto de ligação como `{"type":"user","id":"74001"}` não é um registro completo de gerente. Um vínculo ausente não é permissão para inventar um, e uma matriz `included` ausente é normal nesses pontos de extremidade de família.

### Iniciar com a chamada profile-member

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001/users?filter.userStates=ACTIVE&page[limit]=10
Authorization: Bearer <admin-read-token>
```

Leia o `id` de cada membro. Quando presente, um link de gerente está em `data[index].relationships.manager.data`, não em `attributes.manager` e não em um campo `model` genérico.

Os exemplos de expansão a seguir usam a **API de Usuário separada**, não um ponto de extremidade de Perfil de Registro. Eles usam um contexto `admin:read` autorizado. Os detalhes de usuário também têm uma operação de leitura do aluno permitida separadamente, mas suas regras de visibilidade não tornam acessíveis aos alunos os pontos de extremidade do perfil do membro.

### Ler o usuário sem incluir

Usar a ID de usuário retornada pela listagem de membros ou criação:

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/74002
Authorization: Bearer <admin-read-token>
```

```json
{
  "data": {
    "id": "74002",
    "type": "user",
    "attributes": {"name": "Jordan Lee"},
    "relationships": {
      "account": {
        "data": {"id": "1001", "type": "account"}
      },
      "manager": {
        "data": {"id": "74001", "type": "user"}
      }
    }
  }
}
```

Essa resposta limpa fornece um vínculo, não os atributos completos do gerente. Use o mesmo contexto de usuário/conta na próxima etapa.

### Adicionar um relacionamento de API de usuário com suporte

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/74002?include=manager
Authorization: Bearer <admin-read-token>
```

```json
{
  "data": {
    "id": "74002",
    "type": "user",
    "attributes": {"name": "Jordan Lee"},
    "relationships": {
      "manager": {
        "data": {"id": "74001", "type": "user"}
      }
    }
  },
  "included": [
    {
      "id": "74001",
      "type": "user",
      "attributes": {
        "name": "Casey Chen",
        "email": "casey.chen@example.com"
      }
    }
  ]
}
```

1. Leia `data.relationships.manager.data.type` e `.id`.
2. Localize o objeto em `included[]` com **ambos** `type = user` e `id = 74001`. A posição da matriz não é a relação.
3. Ler o `attributes.name` do objeto correspondente e o `attributes.email` permitido. Não procure atributos de gerenciador dentro do objeto de ligação.
4. Se o objeto relacionado completo não estiver disponível, defina o vínculo como não resolvido. Não crie seu nome, email ou associação a uma conta.

### Adicionar outra relação ou um caminho da API do usuário aninhado

Para solicitar também a conta do usuário por meio desse endpoint de suporte:

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/74002?include=manager,account
Authorization: Bearer <admin-read-token>
```

Resolva o link da conta separadamente: corresponda `relationships.account.data.type = account` e sua ID retornada, como `1001`, a um objeto `included[]` do tipo `account` com essa ID. Não corresponda somente pela ID ou espere o objeto de conta dentro do objeto de gerenciador.

Se o próprio gerente retornado tiver um relacionamento de gerente autorizado, o caminho da API do usuário poderá ser estendido:

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/74002?include=manager,manager.manager
Authorization: Bearer <admin-read-token>
```

A segunda ID do gerenciador vem do próprio gerenciador `relationships.manager.data`; ela não é calculada a partir de `74001`. Todos os recursos expandidos permanecem na matriz plana de nível superior `included[]`. Parar quando nenhum gerente pai for retornado; um caminho de inclusão válido não cria uma relação de relatório ou substitui permissões.

Usar nomes de relação em caminhos: vírgula significa outro caminho solicitado; ponto significa seguir a próxima relação. `data.relationships.manager`, `manager.attributes.name` e `included.manager` são expressões de navegação JSON, não incluem caminhos.

### Tipos de recursos fixos e dados ausentes

Essas raízes de perfil/membro não têm uma relação polimórfica `model`. `externalProfile` é o tipo de perfil; um membro é `user`; o vínculo de gerente de um usuário é `user`; seu vínculo de conta é `account`. Não copie `include=model`, `modelType` ou um objeto de aprendizado para incluir a cadeia de outra família de API.

Ausência, nulo, vínculo vazio, um recurso relacionado não resolvido e um objeto principal não existente são casos diferentes. As permissões da API do usuário de suporte e a visibilidade do campo ainda se aplicam. Solicitar dados relacionados não é a autorização para expor dados pessoais publicamente ou o comprovante de verificação de e-mail, logon do aluno, conclusão do curso ou uma conquista obtida.

## Solução de problemas de erros

### Ler as informações de status e erros do HTTP em conjunto

Uma resposta de entrada-validação pode usar `status`, `title` e `source.info` de nível superior, por exemplo:

```json
{
  "status": "BAD_REQUEST",
  "title": "Incorrect field value",
  "source": {
    "info": "seatLimit must be greater than 0"
  }
}
```

O status HTTP para este exemplo é `400`. Um valor JSON `status` não substitui a verificação do status HTTP. Nem todos os erros têm um detalhe populado, `code` ou `errorId`; não exigem um envelope `meta.error` fixo ou usam nomes de erro de estilo interno como códigos de resposta universais. Mantenha os tokens, dados pessoais, links de registro e detalhes de diagnóstico fora dos registros compartilhados.

As tabelas distinguem erros de entrada local, erros de registro e outras falhas de perfil/movimentação. Uma rejeição de regra de negócios pode usar `500` ou `412`, não apenas `400`. Não reproduzir automaticamente uma gravação porque o status parece um erro de servidor.

Para qualquer gravação com falha, primeiro estabeleça se a alteração pretendida já ocorreu. Isso é especialmente importante para a criação de usuários, alterações no gerenciador de perfis e movimentações.

### Erros de solicitação e autorização

| HTTP e título | Detalhe ou condição | Aplica-se a | Solução de problemas e proprietário solicitados |
| --- | --- | --- | --- |
| `401` / `Unauthorized Access` | O chamador não tem o contexto de administrador necessário | Todas as sete operações | &#x200B;1. Desenvolvedor: confirme a região da conta e o contexto do token. 2. Administrador de Integração: inspecione **Aplicativos** e a concessão OAuth do administrador necessária; obtenha o token correto. 3. Não tente corrigir isso por meio de uma função de Autor ou alterando apenas **Selecionar Função**. |
| `400` / `Missing Parameter` | O parâmetro de consulta necessário `targetEPId` está ausente | Mover | &#x200B;1. Desenvolvedor: coloque `targetEPId` na cadeia de caracteres de consulta usando uma ID de destino da lista de perfis. 2. Remova uma tentativa de substituição de corpo JSON. 3. Nenhuma alteração na interface do administrador/autor corrige um parâmetro de consulta ausente. |
| `400` / `Data object missing` | Objeto `data` externo ausente | JSON-body escreve | &#x200B;1. Desenvolvedor: use o wrapper `data` completo do ponto de extremidade. 2. Mantenha o `data.type` correto e os atributos necessários. 3. Nenhuma alteração na interface do administrador/autor é necessária para este erro de formato. |
| `400` / `Field Missing` | Detalhe identifica um campo obrigatório ausente, como `name`, `email`, `expiry`, `seatLimit` ou PATCH `id` | JSON-body escreve | &#x200B;1. Desenvolvedor: use a tabela de campos obrigatórios para esta operação específica. 2. Adicione cada campo obrigatório com o tipo JSON correto. 3. Nenhuma alteração na interface do administrador/autor substitui um campo de solicitação ausente. |
| `400` / `Field Type incorrect` | Um atributo tem o tipo JSON incorreto | JSON-body escreve | &#x200B;1. Desenvolvedor: use números para campos de inteiros e verdadeiro/falso para booleanos. 2. Use matrizes/objetos somente onde a tabela de campos os especifica. 3. Nenhuma alteração na interface do administrador/autor corrige um número entre aspas ou um tipo de campo malformado. |
| `400` / `Field Type incorrect` | Detalhe identifica `filter.userStates` e seus valores permitidos | Lista de membros | &#x200B;1. Desenvolvedor: envie somente `ACTIVE`, `DELETED` ou `SUSPENDED` em maiúsculas, separados por vírgulas, conforme necessário. 2. Omita o filtro para solicitar todos os três estados. 3. Administrador: use **Usuários > Externo > Vagas utilizadas** somente para confirmar o estado pretendido do aluno, e não para alterar a sintaxe da consulta. |
| `400` / `Bad request. Check url, params and headers` | Entrada de paginação negativa | As duas listas | &#x200B;1. Desenvolvedor: defina `page[offset]` como zero ou um inteiro positivo e use um tamanho de página de verificação positivo. 2. Mantenha os mesmos filtros/tamanho de página ao digitalizar. 3. Nenhuma configuração de interface do administrador/autor substitui a validação da entrada de paginação. |
| `400` / `Page limit exceeded` | O detalhe é o limite aplicável, `100` sem `include` ou `10` com `include` não vazio | As duas listas | &#x200B;1. Desenvolvedor: comece com `page[limit]=10`. 2. Remova `include`, que não expande esses pontos de extremidade. 3. Use no máximo `100` para uma solicitação de lista sem inclusão; nenhuma substituição de interface de administrador/autor é necessária. |
| `400` / `Incorrect field value` | Um ID de perfil/origem/destino fornecido falha na verificação de ID numérica | Detalhes do perfil/PATCH/chamadas de membros e movimentação | &#x200B;1. Desenvolvedor: substitua o valor pelo perfil exatamente retornado `data.id`. 2. Administrador: confirme o perfil pretendido em **Usuários > Externos** se uma ID foi selecionada incorretamente. 3. Não o derive de um nome, chave de acesso ou ID de usuário. |
| `400` / `Invalid format supplied for attributes/body, please check your input payload` | O corpo do JSON não pode ser lido | JSON-body escreve | &#x200B;1. Desenvolvedor: verifique a sintaxe JSON válida, a estrutura do objeto e o tipo de conteúdo necessário. 2. Use um exemplo de corpo completo em vez de alternativas de concatenação. 3. Nenhuma alteração na interface do administrador/autor corrige JSON inválido. |
| `400` / `Unsupported Media Types` | Falha na negociação do tipo de conteúdo de solicitação/resposta | Solicitações com cabeçalhos incompatíveis | &#x200B;1. Desenvolvedor: use o cabeçalho Aceitar na Seção 4. 2. Para gravações de corpo JSON, use também o Tipo de Conteúdo demonstrado. 3. Não altere as configurações da conta ou do autor para corrigir cabeçalhos. |
| `400` / `Method Not Supported` | O método não tem suporte para o caminho solicitado | Combinação incorreta de método/caminho | &#x200B;1. Desenvolvedor: use uma das sete combinações exatas de método/caminho. 2. Não inferir um DELETE público ou um GET de detalhes de perfil do usuário. 3. Administrador: use a tarefa de IU suportada quando essa tarefa estiver fora dessa família de API. |
| `400` / `Generic Error. Check your input.` | Conversão de número inválida, forma de corpo incorreta ou outra falha de solicitação genérica | Solicitações com entrada malformada | &#x200B;1. Desenvolvedor: reduza a solicitação para a forma documentada de caminho/consulta/corpo e substitua IDs por valores retornados. 2. Valide tipos numéricos e `data.type`; leia o destino antes de repetir uma gravação. 3. Não há nenhuma opção geral de interface do administrador/autor que corrija a entrada malformada. |

Para um token ausente ou expirado, o administrador de integração deve usar o fluxo de trabalho de aplicativo/token compatível. Não assuma que cada falha de autenticação tenha o mesmo corpo JSON do exemplo de verificação de função acima.

### Validação do valor do perfil

Essas linhas abordam a criação de perfis e os valores verificados durante o PATCH de perfil. Em PATCH, as cadeias de caracteres omitidas ou vazias para `name`, `managerEmail` e `expiry` retêm o valor atual; as linhas de cadeia de caracteres vazias abaixo descrevem a criação, não uma maneira de limpar esses campos de PATCH. O texto exato da mensagem retornada é mantido, incluindo a ortografia da mensagem com número de assentos.

| HTTP e título | Detalhe ou condição exata | Solução de problemas e proprietário solicitados |
| --- | --- | --- |
| `400` / `Bad request. Check url, params and headers` | `profile name can not be left empty` | &#x200B;1. Desenvolvedor: forneça um nome aparado significativo. 2. Administrador: confirme o nome do perfil pretendido em **Usuários > Externos**. |
| `400` / `Bad request. Check url, params and headers` | `Maximum number of characters allowed in the profile name is 25` | &#x200B;1. Desenvolvedor: reduza o nome fornecido para no máximo 25 caracteres. 2. Administrador: aprove o nome e verifique **Usuários > Externos** para obter uma duplicata antes de reenviar. |
| `400` / `Bad request. Check url, params and headers` | `manager email id can not be left empty` | &#x200B;1. Desenvolvedor: forneça o email não vazio pretendido. 2. Administrador: verifique o email do gerenciador de perfis em **Usuários > Externos**; para obter uma alteração, selecione um membro ativo existente qualificado. |
| `400` / `Bad request. Check url, params and headers` | `Email id provided is not correct` | &#x200B;1. Desenvolvedor: corrija a sintaxe de email e remova espaços em branco não intencionais. 2. Administrador: confirme o e-mail do gerente pretendido nas configurações do perfil; um autor não pode substituir a sintaxe de e-mail. |
| `400` / `Incorrect field value` | `Only ISO-8601 date format is allowed e.g. (2032-12-31T18:29:59.999Z)` | &#x200B;1. Desenvolvedor: envie uma data real no formulário de carimbo de data/hora demonstrado, como `2028-12-31T18:29:59.000Z`. 2. Administrador: aprove a expiração pretendida nas configurações do perfil externo. |
| `400` / `Bad request. Check url, params and headers` | `Selected Date must be greater than the present date.` | &#x200B;1. Desenvolvedor: substitua a expiração fornecida por um valor futuro. 2. Administrador: revise a janela de registro do perfil em **Usuários > Externos**. |
| `400` / `Bad request. Check url, params and headers` | `Selected Date can not be greater than 2032-12-31T18:29:59.999Z` | &#x200B;1. Desenvolvedor: escolha um valor estritamente antes desse carimbo de data/hora; a igualdade também é rejeitada. 2. Administrador: aprove uma expiração na janela compatível nas configurações do perfil. |
| `400` / `Incorrect field value` | `seatLimit must be a valid numeber` | &#x200B;1. Desenvolvedor: use um número JSON integral na faixa permitida; valores negativos também falham nessa verificação. 2. Administrador: confirme a alocação pretendida em **Usuários > Externos**. |
| `400` / `Incorrect field value` | `seatLimit must be greater than 0` | &#x200B;1. Desenvolvedor: substitua zero por um valor aprovado de `1` a `99998`. 2. Administrador: revise as licenças de perfil e **Licenças Usadas**. |
| `400` / `Incorrect field value` | `seatLimit must be less than 99999` | &#x200B;1. Desenvolvedor: use no máximo `99998`. 2. Administrador: revise a alocação e quaisquer restrições de capacidade no nível da conta antes de aprovar a alteração. |
| `400` / `Bad request. Check url, params and headers` | `id can not be left empty` | &#x200B;1. Desenvolvedor: use a ID exata de perfil que não está em branco retornada por list/create. 2. Administrador: confirme o registro pretendido em **Usuários > Externos**; não substitua um nome de perfil. |
| `400` / `Creation failed. Check inputs.` | A criação do perfil não retornou o recurso criado esperado | &#x200B;1. Desenvolvedor: leia novamente a lista de perfis da conta para o nome pretendido antes de repetir. 2. Administrador: inspecione **Usuários > Externos** e as configurações de criação. 3. Transferir uma falha repetida com informações redigidas sobre solicitação/status. |

Um valor JSON numérico malformado pode ser rejeitado como `Field Type incorrect` antes das verificações numéricas específicas da estação. Um valor de criação necessário ausente pode ser rejeitado como `Field Missing` antes de o valor ser verificado. Não depende apenas de uma mensagem para cada entrada inválida.

### Erros de criação de usuário externo

As mensagens de registro abaixo se aplicam a `POST /externalProfiles/{id}/users`. Não aplique o mapeamento de status/mensagem indiscriminadamente a PATCH ou movimentações de perfil.

| HTTP e título | Detalhe ou condição exata | Solução de problemas e proprietário solicitados |
| --- | --- | --- |
| `400` / `Field Unexpected` | `UserID should not be populated while creating the object.` | &#x200B;1. Desenvolvedor: remove `data.id`; esta chamada cria um novo usuário. 2. Para um usuário externo existente, obtenha sua ID na lista de membros de origem e use o workflow mover quando apropriado. 3. Administrador: confirme a associação de origem em **Usuários > Externos > Vagas utilizadas**. |
| `400` / `Field Unexpected` | `Manager details should not be populated while creating the object.` | &#x200B;1. Desenvolvedor: remova `attributes.manager` e não envie uma substituição de relação de gerente. 2. Administrador: inspecione o e-mail e a associação do gerente do perfil externo; use o fluxo de trabalho de alteração qualificado do gerente do perfil, se necessário. |
| `400` / `Incorrect field value` | `UserType should be EXTERNAL only.` | &#x200B;1. Desenvolvedor: use `EXTERNAL` exato ou omita o campo para usar seu padrão. 2. Administrador: confirme se esta é uma tarefa de registro externa em **Usuários > Externos**, não criação de usuário interno. |
| `400` / `Incorrect field value` | `UserState should be ACTIVE only.` | &#x200B;1. Desenvolvedor: use `ACTIVE` ou omita o estado. 2. Administrador: use os controles de ciclo de vida do usuário suportados para outros estados; este campo de criação não é um desvio de gerenciamento de estado. |
| `400` / `Incorrect field value` | `User name cannot be set to empty or only spaces.` | &#x200B;1. Desenvolvedor: forneça o nome do aluno aprovado que não está em branco. 2. Nenhuma alteração de permissão de interface do administrador/autor corrige um valor de solicitação vazio. |
| `400` / `Incorrect field value` | `Email of the user is invalid.` | &#x200B;1. Desenvolvedor: corrija a sintaxe de email e os espaços em branco não intencionais. 2. Administrador: confirme a identidade pretendida; uma configuração de Autor não pode substituir a validação de email. |
| `400` / `Incorrect field value` | `User uuid cannot be set to empty or only spaces.` | &#x200B;1. Desenvolvedor e proprietário da identidade: use o valor exclusivo não em branco pretendido. 2. Administrador: confirme o requisito de identidade da conta e o aluno/perfil pretendido antes de tentar novamente. |
| `400` / `Bad request. Check url, params and headers` | `UUID is missing` | &#x200B;1. Desenvolvedor: use a variante de corpo de identificador exclusivo e o valor aprovado do sistema de identidade. 2. Administrador: confirme o requisito de identificador exclusivo da conta de destino e o perfil externo pretendido. 3. Não invente uma ID de usuário do ALM numérica nem desative os requisitos de identidade para reutilizar um corpo de amostra. |
| `400` / `Bad request. Check url, params and headers` | `User with this email-id is already registered` | &#x200B;1. Desenvolvedor: pesquise os resultados relevantes de usuário/membro autorizado para a identidade existente. 2. Administrador: inspecione **Usuários > Externos**, **Usuários > Internos** e **Usuários > Limpeza de Usuário** conforme aplicável. 3. Use o processo de usuário, movimentação ou restauração existente aprovado; não renomeie automaticamente o e-mail de uma pessoa real. |
| `400` / `Bad request. Check url, params and headers` | `User is already registered` | &#x200B;1. Desenvolvedor e proprietário da identidade: verifique se o identificador exclusivo fornecido já pertence a um usuário. 2. Administrador: inspecione o aluno e a conta desejados em vez de criar uma segunda identidade. 3. Reconcilie uma criação interrompida anteriormente antes de tentar novamente. |
| `400` / `Bad request. Check url, params and headers` | `email-id provided is invalid` | &#x200B;1. Desenvolvedor: verifique o formato do email. 2. Administrador: inspecione **Usuários > Externo > configurações do perfil > Configurações Avançadas** e a lista de domínios permitidos. 3. Use um domínio aprovado ou intencionalmente corrija a restrição de perfil; o texto pode representar uma sintaxe incorreta ou um domínio não permitido. |
| `400` / `Bad request. Check url, params and headers` | `External profile id is invalid` | &#x200B;1. Desenvolvedor: redescubra o perfil com `GET /externalProfiles` e GET a ID retornada. 2. Administrador: confirme esse perfil em **Usuários > Externos** na conta pretendida. |
| `400` / `Bad request. Check url, params and headers` | `Given external profile is disabled` | &#x200B;1. Desenvolvedor: leia `enabled` antes de reenviar. 2. Administrador: inspecione o status do perfil em **Usuários > Externos** e habilite somente quando aprovado. 3. Não substitua `state=ACTIVE` no corpo do usuário para substituir um perfil desabilitado. |
| `400` / `Bad request. Check url, params and headers` | `Given external profile is paused` | &#x200B;1. Desenvolvedor: leia o estado de pausa do perfil. 2. Administrador: inspecione **Usuários > Externo > Ações > Retomar** e retome o registro somente se desejar. 3. Mantenha o estado ativado e pause o estado como verificações separadas. |
| `400` / `Bad request. Check url, params and headers` | `External profile is expired` | &#x200B;1. Desenvolvedor: GET o perfil e inspecione a expiração e o estado atual. 2. Administrador: aprove qualquer extensão em **Usuários > Externos**. 3. Revise os resultados desativados/suspensos separadamente; estender a data por si só não reativa os usuários. |
| `400` / `Bad request. Check url, params and headers` | `Seat limit for the given external profile is exceeded` | &#x200B;1. Desenvolvedor: compare a contagem ativa com o limite de vagas do perfil. 2. Administrador: inspecione **Usuários > Externo > Vagas utilizadas** e aprove a capacidade ou um perfil pretendido diferente. 3. Não repita a criação repetidamente para competir por uma vaga. |
| `400` / `Bad request. Check url, params and headers` | `Account is locked` | &#x200B;1. Desenvolvedor: confirme a conta pretendida e pare de repetir a criação de usuários. 2. Administrador: confirme a disponibilidade da conta e coordene com o suporte do Adobe quando o acesso à conta precisar de ajuda. 3. Nenhuma configuração de autor ou campo JSON desbloqueia a conta. |

A verificação de email é um fluxo de trabalho separado, e não um erro a ser ignorado ao reenviar a criação do usuário. Quando a verificação é necessária, o administrador deve inspecionar a configuração configurada e o aluno deve seguir a notificação de verificação aprovada.

### Falhas de PATCH e movimentação de perfil

| HTTP e título | Detalhe ou condição | Aplica-se a | Solução de problemas e proprietário solicitados |
| --- | --- | --- | --- |
| `400` / `Bad request. Check url, params and headers` | `Incorrect id supplied in the body` | PATCH | &#x200B;1. Desenvolvedor: faça `data.id` ser igual à ID de perfil do caminho, usando o resultado atual do GET. 2. Administrador: confirme o perfil pretendido em **Usuários > Externos** antes de uma nova gravação. |
| `400` / `Bad request. Check url, params and headers` | `accessKey can not be updated` | PATCH | &#x200B;1. Desenvolvedor: remova a chave de acesso da alteração ou mantenha a chave atual exata, se incluída. 2. Administrador: inspecione o URL de registro existente; essa operação não fornece rotação de chaves. |
| `400` / `Bad request. Check url, params and headers` | `Given Email does not belong to a valid user for the given external profile` | Alteração de gerente | &#x200B;1. Desenvolvedor: obtenha membros ativos desse mesmo perfil e use o email do membro desejado. 2. Administrador: confirme o status da associação e do perfil por meio de **Usuários > Externos > Vagas utilizadas**. 3. Não use um novo email arbitrário como uma alteração de gerente. |
| `400` / `Bad request. Check url, params and headers` | Um detalhe relatado pode ler `User with email id morgan.patel@example.com has a cyclic dependency and hence managerEmail can not be updated`; o email é ilustrativo | Alteração de gerente | &#x200B;1. Desenvolvedor: leia novamente o perfil para estabelecer o gerente atual após a solicitação com falha. 2. Administrador: inspecione o gerente proposto e os relacionamentos de emissão de relatórios; selecione uma organização válida sem um ciclo. 3. Mantenha as configurações de imagem/inatividade na solicitação corrigida. |
| `400` / `An internal error occurred` | Alteração do gerente rejeitada durante o processamento do gerente relacionado | Alteração de gerente | &#x200B;1. Desenvolvedor: GET o perfil novamente antes de tentar novamente. 2. Administrador: confirme se está ativado e se o gerente proposto é um membro ativo; inspecione as relações de relatório nos detalhes do aluno. 3. Transferir uma falha repetida com informações de operação ocultadas. |
| `400` / `Bad request. Check url, params and headers` | `Updation failed` | PATCH | &#x200B;1. Desenvolvedor: leia as configurações atuais do perfil e compare-as com a alteração pretendida. 2. Administrador: inspecione o mesmo perfil e membros afetados em **Usuários > Externos**. 3. Não assuma que o trabalho relacionado ao gerente tenha sido submetido a rollback. |
| `400` / `Incorrect field value` | `External profile ids can't be same.` | Mover | &#x200B;1. Desenvolvedor: use IDs de origem e destino diferentes da lista de perfis. 2. Administrador: confirme o perfil de destino pretendido em **Usuários > Externos**. |
| `400` / `Bad request. Check url, params and headers` | O usuário não pertence ao perfil de origem fornecido | Mover | &#x200B;1. Desenvolvedor: inspecione as listas atuais de membros de origem e destino usando a ID de usuário retornada. 2. Administrador: confirme o perfil atual do aluno em **Usuários > Externo > Vagas utilizadas**. 3. Se uma movimentação anterior tiver sido concluída, não a reproduza novamente contra a origem antiga. |
| `412` / `An internal error occurred` | O aluno selecionado é o gerente do perfil de origem | Mover | &#x200B;1. Desenvolvedor: interrompa a movimentação e identifique o gerente atual a partir dos dados do perfil/membro. 2. Administrador: use um workflow de reatribuição do gerente aprovado primeiro se uma movimentação posterior for necessária. 3. Verifique novamente a associação e a capacidade antes de fazer qualquer movimentação separada. |
| `500` / `An internal error occurred` | Nome de perfil duplicado na criação ou atualização do perfil | Criação de perfil/PATCH | &#x200B;1. Desenvolvedor: leia novamente a lista de perfis para reconciliar qualquer tentativa anterior. 2. Administrador: inspecione nomes em **Usuários > Externos** e selecione um nome distinto aprovado. 3. Não reproduza repetidamente a mesma gravação como uma repetição de erro transitório. |
| `500` / `An internal error occurred` | A criação do perfil excede a verificação de alocação de licença da conta | Criação de perfil | &#x200B;1. Desenvolvedor: mantenha a alocação pretendida e pare as tentativas automáticas. 2. Administrador: revise as alocações de perfil e a capacidade da conta existentes. 3. Ajuste somente com aprovação ou busque suporte para a conta; não adivinhe um teto de conta suportado mais alto. |
| `500` / `An internal error occurred` | A atualização de estado habilitado para perfil está bloqueada enquanto outra atualização de perfil está em andamento | PATCH | &#x200B;1. Desenvolvedor: GET o perfil atual e reconcilie o estado solicitado. 2. Administrador: inspecione o perfil e a atividade em andamento em **Usuários > Externos**. 3. Tente novamente somente depois de resolver a alteração em andamento e confirmar o estado pretendido. |
| `500` / `An internal error occurred` | O perfil de destino tem capacidade insuficiente para a movimentação | Mover | &#x200B;1. Desenvolvedor: GET o destino e conte seus usuários ativos mais os suspensos pela lista de membros. 2. Administrador: inspecione o destino **Vagas utilizadas** e a alocação de vagas. 3. Aprove a capacidade ou um destino diferente e, em seguida, remarque a associação de origem antes de reenviar. |
| `500` / `An internal error occurred` | Não é possível localizar o perfil de destino durante a movimentação | Mover | &#x200B;1. Desenvolvedor: redescubra e GET as IDs de perfil na conta pretendida. 2. Administrador: confirme o destino em **Usuários > Externos**. 3. Não substitua o ID de perfil de outra conta nem tente novamente o destino antigo. |

Um título genérico não identifica uma causa única. As linhas acima dão condições para verificar a operação aplicável, não uma maneira de diagnosticar cada `500` somente de seu título. Mantenha o status HTTP real e as informações de solicitação aprovadas ao entrar em contato com o suporte. Um autor não pode substituir a associação de perfil, as restrições do gerente, a capacidade da conta ou o acesso OAuth.

### Verificar o resultado após uma falha

| Falha ou interrupção da operação | Recuperação ordenada |
| --- | --- |
| Criação de perfil | &#x200B;1. Desenvolvedor: leia a lista de perfis para o registro pretendido. 2. Administrador: confirme nome/configurações em **Usuários > Externos**. 3. Crie novamente somente depois de estabelecer que o perfil desejado ainda não foi criado. |
| PATCH de perfil | &#x200B;1. Desenvolvedor: crie o perfil e compare as configurações desejadas e mantidas. 2. Administrador: inspecione os efeitos de gerente e estado do aluno. 3. Submeta apenas a alteração aprovada pendente, retendo os valores de imagem/inatividade. |
| Criação de usuário | &#x200B;1. Desenvolvedor: inspecione os membros do perfil e qualquer usuário existente correspondente. 2. Administrador: verifique os registros de usuário externo/interno/excluído, conforme aplicável. 3. Continue com o processo de usuário existente aprovado, em vez de criar automaticamente outra identidade. |
| Movimentação de usuário | &#x200B;1. Desenvolvedor: leia as associações e o usuário. 2. Administrador: confirme o perfil atual e o estado do aluno. 3. Tente novamente apenas quando o usuário permanecer na origem e todas as condições de movimentação ainda forem atendidas. |

## Observações importantes sobre o uso

- **Um perfil não é um aluno.** Criar um prepara as configurações de registro e um URL; ele não cria seu gerente como um usuário ou atribui conteúdo de aprendizado.
- **Habilitado e pausado são separados.** Um novo perfil é habilitado por padrão quando `enabled` é omitido, mas inicia sem pausa. Pausar por PATCH após a criação quando necessário.
- **A expiração pode afetar usuários existentes.** O processamento de perfil expirado pode desativar perfis e suspender seus usuários. Não use a expiração como promessa de impacto apenas no registro.
- **A extensão de expiração não é reativação.** O estado ativado do Inspect e os estados de usuário afetados após estender uma data.
- **O PATCH não preserva todos os campos omitidos.** Reter `imageUrl` e `loginRequired` quando forem necessários.
- **As alterações do gerente podem preceder um erro posterior.** Leitura após um PATCH com falha; uma rejeição de validação posterior não estabelece uma reversão.
- **As contagens têm finalidades diferentes.** `enrollmentCount` são usuários ativos; a associação padrão inclui três estados; a capacidade de movimentação conta usuários ativos e suspensos.
- **Uma lista de membros vazia não é uma verificação de existência.** Confirme o perfil por meio de seu ponto de extremidade de detalhes.
- **Usar IDs retornadas.** Uma string de perfil/cargo do usuário, UUID, chave de registro e ID de usuário numérico do ALM não são intercambiáveis.
- **Nenhuma expansão de inclusão é fornecida aqui.** As informações relacionadas ao usuário pertencem às leituras da API do usuário autorizadas separadamente.
- **As permissões de leitura/gravação são concessões separadas.** Peça para o administrador de integração fornecer as permissões de leitura necessárias para confirmação, não apenas a concessão de gravação usada para enviar uma alteração.
- **O sucesso não prova a atividade do aluno.** A criação do usuário não estabelece e-mail verificado, logon bem-sucedido, inscrição no curso, progresso do aprendizado ou conclusão.

## Crie fluxos de trabalho comuns

### Preparar um novo perfil de registro de parceiro

1. O administrador aprova o público, o email do gerente, a alocação de vagas, a janela de registro, os domínios permitidos e as configurações de verificação.
2. A integração lista os perfis existentes e verifica o nome desejado.
3. Crie o perfil usando a Empresa 2. Use `enabled=false` explícito quando o fluxo de trabalho aprovado chamar um estágio de instalação desabilitado.
4. Armazene `data.id` e GET o novo perfil. Confirme os padrões/configurações reais; não depende de um valor de pausa somente criação.
5. Manter as configurações atuais de imagem/inatividade no PATCH aprovado que ativa ou, de outra forma, atualiza o perfil.
6. O administrador confirma as configurações de **Usuários > Externos** e compartilha somente a URL de registro atualmente retornada com o público-alvo pretendido.

### Criar o gerenciador de perfil e outros alunos externos

1. Leia o perfil ativado, não pausado e não expirado e sua capacidade.
2. Se o email do gerente ainda não tiver um usuário nesse perfil, conclua o fluxo de trabalho de registro/criação de usuário aprovado para essa identidade. Criar apenas um perfil não criava o gerente.
3. Para cada novo aluno, obtenha os valores de identidade aprovados e o identificador exclusivo exigido pela conta.
4. Envie uma solicitação de criação de membro com o tipo `user`, nenhuma ID de usuário e nenhuma substituição de gerente.
5. Armazene o ALM `data.id` retornado, confirme a associação e o estado do usuário e inspecione a ligação do gerenciador por meio de leituras da API do Usuário autorizado.
6. Siga o fluxo de trabalho de verificação e notificação configurado. Não reenvie a criação para solucionar uma interação de verificação incompleta.

### Mover um aluno para um perfil de parceiro diferente

1. Descubra as IDs de origem e destino na lista de perfis da conta. GET ambos os perfis.
2. Descubra a ID do aluno na lista de membros de origem. Confirme se o aluno não é seu gerente.
3. Revise a associação ativa e a suspensa de destino em relação à capacidade de destino, juntamente com o efeito do estado ativado esperado.
4. Envie o POST de movimentação somente consulta com `targetEPId`, sem corpo.
5. Aceite a resposta vazia do `201` e verifique as associações e os detalhes atuais de estado/relatório do usuário.
6. Após uma resposta interrompida, execute essas leituras antes de tentar novamente. O administrador confirma o perfil final por meio de **Vagas utilizadas**.

### Pausar o registro sem alterar o estado habilitado em todo o perfil

1. GET o perfil e mantenha o URL da imagem e o período de inatividade.
2. O administrador aprova uma pausa ou retomada no fluxo de trabalho de registro externo.
3. PATCH o valor pretendido de `paused` junto com as configurações mantidas. Mantenha `enabled` inalterado, a menos que seja pretendida uma alteração de estado separada.
4. GET o perfil para confirmar as configurações de `paused`, `enabled`, imagem e inatividade.

Pausar o registro é diferente de desativar um perfil preenchido, o que pode suspender os alunos.

### Renovar um perfil prestes a expirar ou expirado

1. GET o perfil e inspecione a expiração, o estado ativado, a imagem, a configuração de inatividade e os membros ativos/suspensos.
2. O administrador aprova uma expiração futura estritamente dentro do limite permitido.
3. PATCH a data de aprovação enquanto mantém as configurações que devem permanecer.
4. GET o perfil novamente. Revise o estado ativado e os estados do aluno separadamente; a extensão de data em si não reativa os usuários suspensos.
5. Faça qualquer alteração de estado habilitado aprovada separada deliberadamente e inspecione os resultados e notificações dos membros.

### Alterar o gerenciador de perfis

1. Confirme se o perfil está ativado e descubra membros ativos por meio de sua lista de membros.
2. Obtenha o email do gerente proposto do registro de usuário retornado apropriado.
3. O administrador analisa as relações de associação e de relatório.
4. Envie um PATCH focado de e-mail do gerente com configurações de imagem/inatividade mantidas.
5. GET o perfil e os usuários afetados para confirmar a alteração. Faça as mesmas leituras após um erro, uma vez que o trabalho do gerente pode ser concluído antes de outra falha de validação.

### Reconciliar associação ao perfil externo

1. Inicie uma nova varredura da lista de perfis para a conta desejada. Não retomar um deslocamento salvo como um ponto de verificação durável.
2. Para cada ID de perfil, verifique os membros com uma seleção de estado explícita que corresponda à finalidade do relatório.
3. Mantenha cada ID de perfil separadamente da ID de usuário de cada membro. Corresponder registros por tipo de recurso e ID, não por ordem de matriz.
4. Manter contagens somente ativas separadas de todos os cálculos de associação de estado e capacidade de movimentação.
5. Verifique novamente os registros alterados ou excepcionais com leituras novas e a exibição **Vagas utilizadas** do administrador. Não interprete uma página curta ou vazia como prova universal de exclusão.

## Preparar para inicialização

Use essa lista de verificação com o administrador e o administrador de integração antes de ativar as gravações de produção.

- [ ] A região atribuída é usada para autorização, teste de referência e solicitações de API.
- [ ] concessões OAuth de leitura e gravação de contexto de administrador correspondem às operações pretendidas.
- [ ] tokens de aluno não são usados para esses sete pontos de extremidade administrativos.
- [ ] Cada ID de perfil/usuário vem de uma resposta com suporte para a conta pretendida.
- [ ] Emails de exemplo, identificadores exclusivos, IDs, datas e configurações foram substituídos por valores aprovados.
- [ ] A criação do perfil tem configurações explícitas de habilitação/verificação/domínio apropriadas ao fluxo de trabalho.
- [ ] Os nomes de perfil se ajustam ao limite de 25 caracteres e evitam nomes duplicados.
- [ ] Limites de estações são inteiros de `1` a `99998`, com verificações de capacidade apropriadas.
- [ A expiração do ] é datada no futuro e estritamente antes do limite superior com suporte.
- [ O PATCH ] preserva as configurações de imagem e inatividade quando necessário.
- [ ] As alterações do gerente usam um membro de perfil ativo existente qualificado e aprovaram relações de relatórios.
- [ A criação do usuário ] usa os valores de identidade necessários para a conta, sem substituição de gerente ou ID de usuário do ALM fornecidos.
- [ ] Movimenta a revisão da associação de origem, restrições do gerente, capacidade ativa/suspensa de destino e efeitos do estado do aluno.
- [ ] Clientes manipulam as respostas de recurso `200` e a resposta vazia `201` da movimentação.
- [ A paginação ] retém o contexto e tem proteções de páginas repetidas/finalização.
- [ ] gravações com falha são reconciliadas com leituras antes de novas tentativas.
- [ ] tokens de administrador, dados de gerente/membro, chaves de acesso, URLs de registro e detalhes de diagnóstico estão protegidos.
- [ ] Um fluxo de trabalho de conta de teste exerceu as configurações pretendidas e as etapas de confirmação antes do uso da produção.

## Perguntas frequentes

**Um aluno externo pode chamar essas APIs para seu próprio perfil?**
Não. Todas as sete operações exigem a concessão OAuth de contexto de administrador apropriada. A lista de modelos do aluno não concede acesso ao ponto de extremidade.

**A criação de um perfil cria um aluno ou inscreve alguém em um curso?**
Não. Isso cria configurações de registro e um URL gerado. Crie/registre alunos separadamente. A inscrição de conteúdo de aprendizado é um fluxo de trabalho de API diferente.

**O userType deve ser fornecido para criação de usuário externo?**
Se omitido neste ponto de extremidade, o padrão será `EXTERNAL`. Se fornecido, use `EXTERNAL` exato. O guia mostra-o explicitamente para tornar clara a população pretendida. `ACTIVE` é o único estado de criação fornecido com suporte.

**Posso criar um usuário com uma ID de usuário ou email existente?**
Não forneça uma ID de usuário do ALM para esta operação de criação. Um email existente/identidade exclusiva deve ser reconciliado com o fluxo de trabalho de usuário existente aprovado. Para um usuário externo qualificado em outro perfil, use a operação de movimentação em vez de criar uma identidade duplicada.

**O email do gerente pode ser alterado?**
Sim, para um perfil ativado e um membro ativo existente elegível desse mesmo perfil, sujeito a relacionamentos de emissão de relatórios válidos. Leitura após falha porque alterações relacionadas ao gerente podem preceder um erro de validação posterior.

**Por que um PATCH pequeno removeu uma imagem ou um requisito de inatividade?**
Essas configurações não são mantidas automaticamente quando omitidas. Leia o perfil primeiro e forneça os valores `imageUrl` e `loginRequired` atuais quando eles precisarem permanecer.

**A extensão da expiração reativa os alunos?**
Não por si só. Revise o estado ativado e os estados do aluno separadamente e faça deliberadamente qualquer alteração relacionada à reativação aprovada.

**Por que enrollmentCount é diferente da lista de membros ou da capacidade de movimentação?**
A contagem de perfis é de usuários ativos. O padrão da lista de membros é usuários ativos, excluídos e suspensos. A verificação da capacidade de destino de uma movimentação conta os usuários ativos mais os suspensos.

**Posso usar include=users ou include=manager em um ponto de extremidade de perfil?**
Nenhuma expansão de recursos relacionados é fornecida nessas sete operações. Liste membros separadamente e use uma solicitação de detalhes de Usuário autorizado para expansão de gerente/conta com suporte.

**Posso usar um userUniqueId como userId no caminho de movimentação?**
Não. Use a cadeia de caracteres numérica do ALM `data.id` retornada para esse usuário. O valor de identidade exclusivo definido para a conta é um campo diferente.

**Uma resposta de movimentação 201 vazia é um problema de análise?**
Não. É a forma de sucesso esperada para esta operação de movimentação. Não o analise como JSON; confirme o resultado por meio de leituras de membro de origem/destino e de uma pesquisa de usuário.

**Uma chave de acesso de registro pode ser girada através do PATCH?**
Não. Um `accessKey` diferente fornecido foi rejeitado. Use o URL de registro gerado atual e o fluxo de trabalho de registro administrativo suportado; não trate uma chave de entrada como um novo valor gerado.

**Uma lista de membros vazia prova que o perfil é válido e está vazio?**
Não. Uma ID de perfil numérico sem associação correspondente pode produzir uma lista vazia. Confirme a existência e as configurações por meio do ponto de extremidade de detalhes do perfil.

## Recursos adicionais

- [Manual do desenvolvedor do Adobe Learning Manager](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/integration/developer-manual)
- [Adicionar e gerenciar usuários, incluindo perfis de registro externos](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/admin/user-management/add-users-user-groups)
- [Resolver conflitos de registro de usuário externo](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/knowledge-base/register-issue-external-user)
- [Escolha sua referência de API regional do Swagger e teste uma operação](#test-in-the-swagger-api-reference)

Use as configurações de usuário externo do administrador para tarefas de perfil e associação e as configurações do aplicativo do administrador de integração para concessões e tokens OAuth. Use a referência de API de usuário separada para operações adicionais de gerenciamento de usuários; não considere que esses endpoints de perfil herdem seus parâmetros ou permissões.
