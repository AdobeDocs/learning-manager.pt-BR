---
title: APIs de usuário do Adobe Learning Manager - Guia do desenvolvedor
description: Conecte perfis do aluno, inscrições, conquistas, habilidades, notificações e recompensas com seus aplicativos.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: user
endpoint_count: 34
http_methods:
  - GET
  - POST
  - PATCH
  - DELETE
source-git-commit: ec9f7b8592f2b85937b45ed504c2c1465c9f8977
workflow-type: tm+mt
source-wordcount: '32405'
ht-degree: 2%
---

# APIs de usuário do Adobe Learning Manager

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

Conecte suas pessoas e fluxos de trabalho de aprendizado com as APIs de usuário do Adobe Learning Manager. Crie experiências personalizadas do aluno, automatize tarefas compatíveis de usuários e inscrições e traga conquistas, habilidades, notificações e recompensas para seus aplicativos.

Este guia explica 34 operações da API do usuário, incluindo acesso do aluno e do administrador, exemplos de solicitações, informações relacionadas, requisitos de configuração e solução de problemas. Use as tabelas de permissão de ponto de extremidade para escolher o acesso correto para cada tarefa.

**Antes de começar:** registre seu aplicativo e obtenha um token de acesso com as permissões necessárias. Teste as alterações do usuário, as inscrições, as redefinições de progresso, os níveis e as transações de ponto em uma conta de teste antes de usá-las com os dados do aluno.

[Abra a referência da API Swagger para a região da sua conta](#test-in-the-swagger-api-reference).

## Tabela de conteúdos

1. [Escopo e mapa de recursos](#scope-and-resource-map)
2. [Referência rápida e matriz de funções](#quick-reference-and-role-matrix)
3. [Dependências de configuração de administrador, autor e integração](#admin-author-and-integration-setup-dependencies)
4. [Autenticação, regiões, privacidade e segurança para gravação](#authentication-regions-privacy-and-write-safety)
5. [Convenções, famílias de carga útil, paginação e limites](#conventions-payload-families-pagination-and-limits)
6. [Campo de recurso e referência de relacionamento](#resource-field-and-relationship-reference)
7. [Ponto de extremidade 1: GET /user](#endpoint-1)
8. [Ponto de extremidade 2: GET /userGroups/{userGroupId}/users](#endpoint-2)
9. [Ponto de extremidade 3: GET /users](#endpoint-3)
10. [Ponto de extremidade 4: POST /users](#endpoint-4)
11. [Ponto de extremidade 5: GET /users/{email}/accounts](#endpoint-5)
12. [Ponto de extremidade 6: DELETE /users/{id}](#endpoint-6)
13. [Ponto de extremidade 7: GET /users/{id}](#endpoint-7)
14. [Ponto de extremidade 8: PATCH /users/{id}](#endpoint-8)
15. [Ponto de extremidade 9: GET /users/{id}/enrollments](#endpoint-9)
16. [Ponto de extremidade 10: POST /users/{id}/enrollments](#endpoint-10)
17. [Ponto de extremidade 11: DELETE /users/{id}/enrollments/{enrollmentId}](#endpoint-11)
18. [Ponto de extremidade 12: GET /users/{id}/enrollments/{enrollmentId}](#endpoint-12)
19. [Ponto de extremidade 13: PATCH /users/{id}/enrollments/{enrollmentId}](#endpoint-13)
20. [Ponto de Extremidade 14: POST /users/{id}/userRedeemGamificationPoints](#endpoint-14)
21. [Ponto de extremidade 15: GET /users/{userId}/learningObjects/{loId}/userBadges](#endpoint-15)
22. [Ponto de Extremidade 16: POST /users/{userId}/moduleResetPost](#endpoint-16)
23. [Ponto de Extremidade 17: GET /users/{userId}/skillInterests](#endpoint-17)
24. [Ponto de extremidade 18: GET /users/{userId}/userBadges](#endpoint-18)
25. [Ponto de extremidade 19: GET /users/{userId}/userBadges/{id}](#endpoint-19)
26. [Ponto de extremidade 20: GET /users/{userId}/userGroups](#endpoint-20)
27. [Ponto de extremidade 21: POST /users/{userId}/userModuleGrade](#endpoint-21)
28. [Ponto de extremidade 22: GET /users/{userId}/userNotifications](#endpoint-22)
29. [Ponto de extremidade 23: GET /users/{userId}/userSkills](#endpoint-23)
30. [Ponto de extremidade 24: GET /users/{userId}/userSkills/{id}](#endpoint-24)
31. [Ponto de extremidade 25: POST /users/externalGamificationPoint](#endpoint-25)
32. [Ponto de extremidade 26: POST /avatar](#endpoint-26)
33. [Ponto de extremidade 27: DELETE /avatar](#endpoint-27)
34. [Ponto de extremidade 28: GET /users/{id}/calendar](#endpoint-28)
35. [Ponto de extremidade 29: GET /users/userNotifications/{id}](#endpoint-29)
36. [Ponto de extremidade 30: PATCH /users/{userId}/userNotifications/{id}](#endpoint-30)
37. [Ponto de Extremidade 31: PUT /users/{userId}/userNotificationsMarkRead](#endpoint-31)
38. [Ponto de extremidade 32: GET /userSettings](#endpoint-32)
39. [Ponto de extremidade 33: PATCH /userSettings](#endpoint-33)
40. [Ponto de extremidade 34: GET /loResourceGrades/{id}](#endpoint-34)
41. [Solução de problemas de erros](#troubleshoot-errors)
42. [Observações importantes sobre o uso](#important-usage-notes)
43. [Crie fluxos de trabalho comuns](#build-common-workflows)
44. [Resolver problemas e preparar para iniciar](#resolve-issues-and-prepare-for-launch)
45. [Perguntas frequentes](#faq)
46. [Recursos adicionais](#additional-resources)

Para obter as chaves JSON exatas e as etapas de expansão de chamada limpa, consulte [Usar include para recuperar informações relacionadas](#use-include-to-retrieve-related-information).

## Escopo e mapa de recursos

A marca **user** é um agrupamento de referência de API, não um limite de autorização uniforme. Essas operações abrangem vários tipos de recursos e fluxos de trabalho de aplicativos.

| Área | Operações | Principal preocupação |
| --- | --- | --- |
| Identidade e ciclo de vida do usuário | Usuário atual; lista/detalhes/criação/atualização/exclusão de usuários; descoberta de contas de e-mail | Identidade, propriedade pelo sistema responsável por esses detalhes, privacidade, capacidade de edição de campo |
| Grupos | Membros do grupo; grupos do usuário | Associação de público-alvo e visibilidade, não inscrição automática |
| Inscrições | Listar/criar/detalhe/atualizar/excluir em /users/{id}/enrollments | Atribuição administrativa e datas de acesso ao conteúdo do curso |
| Credenciais | Lista/detalhes de crachás por usuário e crachás por OA | Prêmios ganhos versus definições de emblema configuradas |
| Habilidades | Interesses de habilidade e habilidades de usuário adquiridas/em andamento | O interesse não é uma conquista e uma habilidade do usuário não é uma definição de habilidade |
| Notificações | Lista de notificações do usuário, detalhes, atualização e leitura de marcas | A lista é somente automática na API, incluindo o contexto do administrador; detalhes, atualizações e leitura de marca são somente do aluno |
| Progressos e classificação | moduleResetPost; userModuleGrade | Alterações destrutivas de progresso, efeitos colaterais de conquistas, identidade de conteúdo/instância |
| Gamificação | Resgatar pontos; adicionar pontos externos | Disciplina de transação financeira e verificações de resultados |
| Autoatendimento para alunos | Avatar; calendário; configurações de não incomodar; um nível de recurso do módulo | Operações somente do aluno que atuam no aluno conectado |

### Terminologia importante

- **Usuário**: um usuário de conta do ALM, identificado por uma ID de usuário de cadeia de caracteres. Uma pessoa/email pode estar associada a várias contas. Um registro de usuário do ALM não é uma API de exclusão de identidade de Adobe.
- **Internos/Externos**: populações de usuários; não funções OAuth. A operação create-user aceita apenas INTERNAL, embora a interface do usuário ofereça suporte a outros fluxos de trabalho de integração de usuário externo.
- **Aluno/Administrador**: funções de API efetivas. Uma pessoa que ocupa ambas as funções na interface do usuário não faz com que um token de contexto do aluno se comporte como um token de administrador.
- **Objeto de aprendizado (LO)**: curso, programa de aprendizado, certificação ou ajuda de tarefa. Os Programas de aprendizado (também chamados de Caminhos de aprendizado) mantêm o termo Programa de aprendizado da API.
- **Instância do OA**: uma instância/agenda concreta de um OA. Uma ID de instância pública não é uma ID de inscrição de usuário.
- **Registro**: um registro de usuário específico em uma instância. As IDs de retorno devem ser preservadas; não as derive dividindo outras IDs no código do aplicativo.
- **Inscrição primária e adicional**: quando um curso permite várias inscrições, um aluno tem uma inscrição primária no curso e pode ter inscrições adicionais em outras instâncias do mesmo curso. Cada um tem sua própria ID de inscrição. A lista de inscrição padrão retorna somente inscrições principais. Consulte o Ponto de Extremidade 10.
- **Medalha do usuário/habilidade do usuário/interesse de habilidade**: respectivamente um registro de prêmio, um registro de habilidade/progresso do aluno e um interesse do aluno. Nenhuma é intercambiável com sua definição subjacente de medalha/habilidade.

## Referência rápida e matriz de funções

Todos os caminhos são relativos ao host regional seguido por **/primeapi/v2**. Os caminhos e os nomes de parâmetro diferenciam maiúsculas de minúsculas. “Não suportado” significa ausente da referência da API Swagger dessa função, não que a adição de mais parâmetros de consulta a autorize.

| # | Operação | Contexto do aluno | Contexto do administrador | Restrição principal |
| --- | --- | --- | --- | --- |
| 1 | `GET /user` | aluno:read | administrador:read | Chamador autenticado |
| 2 | `GET /userGroups/{userGroupId}/users` | Sem suporte | administrador:read | Leitura de associação a grupo de administradores |
| 3 | `GET /users` | aluno:read | administrador:read | Visibilidade do aluno e regras de gamificação |
| 4 | `POST /users` | Sem suporte | administrador:write | Somente criação ATIVA interna |
| 5 | `GET /users/{email}/accounts` | Sem escopo específico de função | Sem escopo específico de função | Declaração especial de descoberta de conta (ver Ponto de Extremidade 5) |
| 6 | `DELETE /users/{id}` | Sem suporte | administrador:write | 204 na API; não é uma operação de remoção permanente |
| 7 | `GET /users/{id}` | aluno:read | administrador:read | Destino explícito, visibilidade e restrições de campo de mesmo nível |
| 8 | `PATCH /users/{id}` | aluno:write | administrador:write | Subconjunto autoeditável/do aluno; o administrador é diferente |
| 9 | `GET /users/{id}/enrollments` | Sem suporte | administrador:read | Somente administrador; curso do tipo LO padrão |
| 10 | `POST /users/{id}/enrollments` | Sem suporte | administrador:write | Atribuição de administrador; parâmetros de consulta, sem corpo JSON |
| 11 | `DELETE /users/{id}/enrollments/{enrollmentId}` | Sem suporte | administrador:write | Somente administrador; cancelamento de inscrição de jobAid rejeitado |
| 12 | `GET /users/{id}/enrollments/{enrollmentId}` | Sem suporte | administrador:read | O registro deve pertencer ao usuário do caminho |
| 13 | `PATCH /users/{id}/enrollments/{enrollmentId}` | Sem suporte | administrador:write | Somente lastAccessDate do curso |
| 14 | `POST /users/{id}/userRedeemGamificationPoints` | Sem suporte | administrador:write | Gravação de resgate de ponto do administrador |
| 15 | `GET /users/{userId}/learningObjects/{loId}/userBadges` | Sem suporte | administrador:read | Somente administrador; paginação do cursor |
| 16 | `POST /users/{userId}/moduleResetPost` | aluno:write, aluno:read | admin:read, admin:write | Altera o progresso do aluno; controles específicos da função |
| 17 | `GET /users/{userId}/skillInterests` | aluno:read | administrador:read | Filtro de tipo de juros necessário |
| 18 | `GET /users/{userId}/userBadges` | aluno:read | administrador:read | Deslocamento do aluno; cursor do administrador |
| 19 | `GET /users/{userId}/userBadges/{id}` | aluno:read | administrador:read | Autoaluno; verificações de propriedade de prêmio |
| 20 | `GET /users/{userId}/userGroups` | aluno:read | administrador:read | Autoaluno; filtro de comunicado somente para aluno |
| 21 | `POST /users/{userId}/userModuleGrade` | Sem suporte | administrador:write | Nível do módulo; não é uma atualização parcial |
| 22 | `GET /users/{userId}/userNotifications` | aluno:read | administrador:read | Somente autoatendimento para administradores |
| 23 | `GET /users/{userId}/userSkills` | aluno:read | administrador:read | Autoconhecimento do aluno; verificações de propriedade de ID explícita |
| 24 | `GET /users/{userId}/userSkills/{id}` | aluno:read | administrador:read | Autoconhecimento do aluno; propriedade da ID de habilidade do usuário |
| 25 | `POST /users/externalGamificationPoint` | Sem suporte | administrador:write | Gravação de evento de ponto externo do administrador |
| 26 | `POST /avatar` | aluno:write | Sem suporte | Próprio aluno; a imagem é fornecida pelo URL |
| 27 | `DELETE /avatar` | aluno:write | Sem suporte | O próprio aluno; remove o avatar |
| 28 | `GET /users/{id}/calendar` | aluno:read | Sem suporte | Calendário do aluno; escolha uma janela de mês, trimestre ou ano |
| 29 | `GET /users/userNotifications/{id}` | aluno:read | Sem suporte | Uma notificação; nenhuma ID de usuário no caminho |
| 30 | `PATCH /users/{userId}/userNotifications/{id}` | aluno:write | Sem suporte | Autoaluno; estado de leitura e ação |
| 31 | `PUT /users/{userId}/userNotificationsMarkRead` | aluno:write | Sem suporte | Próprio aluno; corpo da matriz JSON |
| 32 | `GET /userSettings` | aluno:read | Sem suporte | As configurações do chamador para não incomodar |
| 33 | `PATCH /userSettings` | aluno:write | Sem suporte | Atualização parcial das configurações do chamador |
| 34 | `GET /loResourceGrades/{id}` | aluno:read | Sem suporte | O nível deve pertencer ao chamador |

### Regras de autorização não óbvias

- Todas as cinco operações /users/{id}/enrollments são **somente para administrador**. Existem pontos de extremidade de inscrição de aluno separados em outro lugar; eles não são disponibilizados substituindo a ID de um aluno nesses caminhos.
- GET /user sempre resolve o chamador autenticado. GET /users/{id} é um perfil explicitamente direcionado lido sujeito a visibilidade, não necessariamente uma operação somente para si mesmo.
- O PATCH de perfil de um aluno é somente automático, com um subconjunto editável restrito. O PATCH de administrador não é um superconjunto dele: as duas funções podem alterar campos diferentes (consulte o Ponto de extremidade 8).
- GET /users/{userId}/userNotifications é **somente para si mesmo, mesmo para um token de administrador** na API. O administrador :read listado não significa “ler a caixa de entrada de cada usuário”.
- Interesses de habilidades, habilidades do usuário, medalhas do usuário e grupos do usuário restringem as chamadas do aluno a si mesmo. As leituras do administrador estão sujeitas a verificações específicas da conta e da operação.
- `moduleResetPost` altera o progresso mesmo que a referência à API Swagger liste permissões de leitura e gravação. Use-o somente em um fluxo de trabalho de suporte ou aluno aprovado. Peça ao administrador de integração para confirmar as permissões do aplicativo. Não trate a ação como somente leitura devido a um rótulo de permissão.
- A descoberta de conta de email é descrita na referência da API como não exigindo uma verificação de autenticação e não declara nenhum escopo específico de função. Confirme os requisitos de gateway ou de rede antes de expor o gateway e consulte o Ponto de extremidade 5 para obter os cuidados de privacidade aplicáveis.
- Os endpoints 26 a 34 (avatar, calendário, detalhes da notificação, atualização e leitura da marca, configurações e nível do recurso) são **somente para o aluno**. Eles estão ausentes da referência da API do administrador, portanto, um token de administrador não pode chamá-los, mesmo com a ID do aluno.

## Dependências de configuração de administrador, autor e integração

### Configuração de gerenciamento de identidade e usuário

1. Registre o aplicativo de integração/OAuth somente com as permissões necessárias. Mantenha as credenciais administrativas em um back-end confiável.
2. Confirme a conta regional do ALM, a população de usuários, os requisitos de licenciamento/registro e o sistema pretendido responsável pelos dados de cada campo.
3. Na interface do administrador, inspecione **Usuários > Internos/Externos**, campos ativos/personalizados, valores permitidos, regras de identificador exclusivo, atribuições de gerente e políticas de conta aplicáveis.
4. Se uma integração de RH, diretório, CSV, SSO ou conector gerenciar detalhes do usuário, concorde com qual sistema possui cada valor. Atualize o sistema responsável ou coordene as alterações para que a próxima sincronização não substitua os valores de perfil pretendidos.
5. Para usuários externos, configure o fluxo de trabalho **perfil de registro externo** compatível: habilitação, limites de vagas, expiração, domínios permitidos e verificação de email conforme aplicável. POST /users não é um ponto de extremidade de registro de usuário externo.
6. Configure regras de grupos de usuários/público-alvo e perfis de inscrição externos antes de assumir que um aluno pode descobrir outro aluno ou que um usuário aparece no catálogo/quadro de classificação desejado.
7. Teste com os tokens reais efetivos de aluno/administrador separadamente. A visibilidade da interface do administrador não é um teste adequado de visibilidade do aluno.

### Mapa de dependências de configuração para API

| Proprietário/configuração | Impacto da API | Regra de integração |
| --- | --- | --- |
| Administrador: campos ativos / metadados personalizados | Campos de perfil graváveis, valores permitidos, agrupamento, possíveis falhas de exclusividade/validação | Use nomes de campo exatos e valores compatíveis com a conta; não invente a lista de campos de uma conta |
| Sistema de identidade do administrador/upstream: email e ID exclusiva | Colisões de identidade, vínculo de logon, sincronização futura | Tratar as alterações como operações de identidade, não edições somente de exibição |
| Administrador: tipo de usuário/perfil de registro externo | Limites de visibilidade ponto a ponto da descoberta de usuários e do aluno | Não presuma que os alunos internos e externos compartilhem um diretório global |
| Administrador: gerente e funções | Hierarquia organizacional e permissões | Um campo de resposta não é prova de que todo chamador pode alterá-lo |
| Administrador: ativação de gamificação/escopo/confidencialidade | Lista de usuários e comportamento do quadro de classificação; apresentação de pontos | Os resultados vazios/restritos do aluno podem ser intencionais; respeite usuários confidenciais e concorrência no escopo |
| Administrador: configurações de Aprendizado social e visibilidade do aluno | Pode afetar a descoberta do aluno de outros usuários na lógica de visibilidade | Não use a lista de alunos como uma exportação administrativa irrestrita |
| Administrador: grupos / regras de agrupamento dinâmico | Listas de membros de grupos e associação de grupos de usuários | Atualizar campos pode afetar os grupos após o processamento; a associação não implica automaticamente uma inscrição direta no curso |
| Autor: publicação do LO, módulos, tags de habilidade, medalhas | O que pode ser atribuído, redefinido, classificado ou ganho final | Ler a configuração primeiro; um anexo de medalha/habilidade não é uma credencial obtida |
| Administrador/Autor: instâncias, licenças, prazos, tipo de inscrição | Elegibilidade para inscrição/cancelamento de inscrição e seleção de instância | A visibilidade ou apenas um ID de LO é insuficiente para identificar a inscrição pretendida |
| Administrador/Autor: várias configurações de inscrição/opção de instância | Várias instâncias de curso e atribuição de nível | Selecione explicitamente a instância correta; allowMultiEnrollment não é uma renúncia universal da política de conta |
| Administrador/Autor: redefinição de módulo / várias tentativas | Controles de redefinição do aluno e fluxos de trabalho de tentativas permitidos | Usar semântica de reprodutor/redefinição suportada; não fabricar carimbos de data/hora de tentativa ou ignorar regras de bloqueio/política |
| Administrador: fluxo de trabalho de gamificação/recompensa externa | Prêmios de ponto e verificações do resultado do resgate | Manter seu próprio diário de eventos/resgates; nenhuma chave de prevenção de duplicatas é estabelecida por essas cargas |
| Administrador: habilidades internas/alinhadas ao setor | Tipos de habilidade-interesse e definições disponíveis | Interesses alinhados ao setor exigem o recurso/configuração aplicável |
| Administrador: canais de notificação e localização | Quais notificações existem e seu idioma renderizado | A listagem não envia notificações nem as marca como lidas |
| Administrador: exclusão de usuário/política de retenção | Ciclo de vida e efeitos downstream | DELETE /users/{id} é uma exclusão reversível e não prova de exclusão ou limpeza irreversível de cada sistema de Adobe; a limpeza é uma etapa de administrador separada |

### Pré-requisitos de inscrição e conteúdo

Antes de uma gravação de inscrição, leia o LO pretendido e suas instâncias por meio das APIs de conteúdo documentadas separadamente. Use as IDs retornadas para a conta de destino e verifique o tipo de OA, a publicação/ciclo de vida, o estado da instância, as datas e a política de inscrição relevante. Para relatórios, inclua o recurso de instância/OA relacionado apropriado em vez de inferi-lo de uma ID de inscrição.

Antes de publicar graus ou redefinir o progresso, confirme o aluno, a inscrição, a instância do curso e a ID atual do módulo/recurso. Peça ao autor para confirmar a versão do módulo e os requisitos de conclusão. Verifique o resultado depois, pois essas alterações podem afetar o progresso da aprendizagem e as realizações relacionadas.

### Interface versus limites de API

A interface do administrador pode oferecer suporte a importações em massa, registro externo, gerenciamento de funções, limpeza, relatórios e configuração de notificação além desse conjunto de 34 operações. A interface do autor gerencia conteúdo/ocorrências e a configuração de conclusão. Essas APIs de usuário não substituem cada ação de interface e não estabelecem pontos de extremidade de gravação não documentados para habilidades, medalhas, notificações ou criação de conta.

## Autenticação, regiões, privacidade e segurança para gravação

A maioria das operações usa tokens do portador OAuth com aluno:read, aluno:write, administrador:read ou administrador:write, conforme mostrado por ponto de extremidade. A descoberta de conta de email tem uma declaração distinta: a referência da API diz que não requer uma verificação de autenticação. Consulte a seção do ponto final. O seletor de função de referência altera a referência de API exibida, não os privilégios de um token existente.

### Teste na referência da API do Swagger

Abra a referência da região que hospeda sua conta da Adobe Learning Manager. Use o mesmo host regional para solicitações de autorização e API. Se não souber qual região usar, peça ao administrador para confirmar a região de logon da conta.

| Região Conta | Referência da API do Swagger | Host da API |
| --- | --- | --- |
| EUA | [Abrir a referência da API Swagger dos EUA](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| UE | [Abrir a referência de API EU Swagger](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [Abrir a referência de API do Swagger APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| França | [Abrir a referência da API France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

1. Em **Selecionar função**, escolha **Aluno** ou **Administrador** conforme especificado para o ponto de extremidade. Selecione **Autorizar** e entre na conta correspondente. Selecionar uma função na referência de API altera os pontos de extremidade mostrados; isso não concede ao seu aplicativo permissões adicionais.
2. Expanda **usuário** e abra o ponto de extremidade que deseja testar. Insira o caminho e os valores de consulta necessários. Para pontos finais que aceitam um corpo JSON, cole o corpo de exemplo no campo do corpo da solicitação depois de substituir os valores de amostra pelos detalhes da conta de teste.
3. Selecione **Experimente!** para enviar a solicitação. Você pode tentar os endpoints disponíveis para sua função e conta. Verifique a **URL da Solicitação**, o valor de **Curl** gerado e o status e o corpo da resposta na mesma página. Confirme se o URL de solicitação usa o host regional da sua conta.
4. Remova todos os tokens de acesso e dados pessoais do URL de solicitação, valor de ondulação ou resposta antes de compartilhá-los.

**Importante:** use uma conta de teste e teste registros para solicitações que alterem dados. **Experimente!** envia uma solicitação real e pode alterar perfis, inscrições, níveis, andamento ou pontos.

### Cabeçalhos

```http
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Para gravações JSON-body, use também:

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

POST nem sempre significa um corpo JSON. A criação da inscrição administrativa e a redefinição de módulo usam parâmetros de consulta; seus exemplos não devem ser regravados em um corpo JSON não documentado.

### Privacidade e menos privilégio

- Use as APIs do aluno para alunos registrados e conectados. Mantenha o acesso de cada aluno individual; não use um token de aluno compartilhado para fornecer um feed de dados anônimo.
- Imponha a autorização em sua própria infraestrutura. Não exponha um ponto de extremidade que aceite IDs de usuário arbitrárias e as encaminhe sob um token de administrador avançado.
- Endereços de email, perfis, campos personalizados, histórico de inscrição, notificações, registros de habilidades, afirmações e associação a grupos podem ser confidenciais de maneira pessoal ou organizacional. Retorne dados aprovados e minimize o registro/cache.
- A pesquisa de conta pode revelar associações de conta. Não o transforme em enumeração de e-mail; proteja o fluxo de descoberta ao redor e limite a taxa dele.
- Não publique tokens do portador, segredos de clientes, objetos de usuário incluídos inteiros, URLs assinados, conteúdo de notificação ou diagnósticos de depuração do servidor. Redija exemplos e registros.
- O compartilhamento de credenciais públicas precisa de consentimento separado, referências de compartilhamento com escopo, expiração/revogação e verificação com suporte do emissor. include=apenas medalha não busca o nome do aluno; include=o aluno não autoriza a divulgação pública de cada campo retornado.

### Tratamento seguro das alterações

Mantenha uma referência de operação e o destino pretendido no seu aplicativo antes de enviar uma alteração. Essas solicitações não fornecem uma chave de prevenção de duplicação documentada. Após um tempo limite, verifique se a ação já foi concluída antes de enviá-la novamente. Isso é especialmente importante para criar usuários, alterar notas ou tentativas e conceder ou resgatar pontos. Corrija falhas de validação identificáveis antes de enviar outra solicitação. Um HTTP 400 genérico por si só não identifica a causa; se um resultado de gravação for incerto, verifique o resultado primeiro.

Use uma conta de teste e uma confirmação deliberada do operador para workflows destrutivos. Um DELETE sem um corpo de resposta pode ser um sucesso, não uma falha de análise JSON. Não confunda todas as respostas HTTP 200 para um recurso JSON e não use repetições de GET como modelo de política para todas as chamadas POST/PATCH/DELETE.

## Convenções, famílias de carga útil, paginação e limites

### Identificadores e envelopes de recursos

Use IDs de string exatamente como retornados. Uma ID de usuário, ID de grupo, ID de conta, ID de inscrição, ID de módulo/recurso e userBadge/userSkill ID identificam recursos diferentes. Use um construtor de URLs para codificar valores de caminho/consulta; para a pesquisa de email, codifique o segmento de caminho de email, incluindo caracteres especiais, como + (codificado como %2B), em vez de concatenar um URL sem escape.

A descoberta do LO usa IDs públicas prefixadas, como course:77341 e learningProgram:9102. Instâncias e inscrições têm seus próprios formulários de ID pública. **As cargas de nível de módulo usam as relações course / module / courseInstance separadas mostradas no exemplo**; não substitua mecanicamente um identificador learningObject ou loResource nessas relações.

Estrutura típica de resposta do recurso:

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {"name": "Jordan Lee", "email": "jordan.lee@example.com"},
    "relationships": {
      "manager": {"data": {"id": "48001", "type": "user"}}
    }
  }
}
```

Esse exemplo de perfil administrativo/próprio abreviado não é uma garantia de que um aluno de mesmo nível possa ler e-mail/gerente. Lista normalmente os dados retornados como uma matriz. As solicitações de inclusão retornam recursos relacionados em incluídos quando disponíveis; unir por (tipo, id), não somente posição de matriz ou id. Manipular dados relacionados ausentes, nulos, vazios, censurados e parcialmente indisponíveis.

### Os corpos de solicitação não são uniformes

| Operação | Formato de solicitação | Regra importante |
| --- | --- | --- |
| POST /users | Dados/tipo/atributos JSON:API-style | type=user; sem data.id; email, nome, userType=INTERNAL necessário |
| PATCH /users/{id} | Relacionamentos de dados/id/tipo/atributos e com suporte JSON:API-style | data.id deve ser igual à ID do caminho; o aluno não pode modificar cada campo de usuário legível |
| POST /users/{id}/enrollments | Parâmetros de consulta | O loId e o loInstanceId necessários; incluem allowMultiEnrollment deliberadamente; nenhum corpo JSON é publicado |
| inscrição de PATCH | Dados/id/tipo/atributos JSON:API-style | Somente lastAccessDate do curso; não é um PATCH de progresso/pontuação/estado arbitrário |
| POST pontos resgatados | JSON plano | pointsToBeRedeem; sem wrapper de dados |
| POST moduleResetPost | Parâmetros de consulta | Identificadores de curso/recurso; controles de tentativa do aluno; não um corpo JSON |
| POST userModuleGrade | Dados/tipo/atributos/relações JSON:API-style | aluno, módulo, curso obrigatório; courseInstance não é exigido pela API, mas envie a instância pretendida para classificação específica da instância |
| POST externalGamificationPoint | JSON plano | userId, eventTime, pontos, origem; sem wrapper de dados |
| POST /avatar | JSON plano | Atributo único `imageUrl`; sem wrapper de dados |
| PATCH /users/{userId}/userNotifications/{id} | Dados/id/tipo/atributos JSON:API-style | `attributes.read` é necessário |
| PUT /users/{userId}/userNotificationsMarkRead | Matriz JSON de IDs de notificação | tipo de conteúdo `application/json`; sem wrapper de dados |
| PATCH /userSettings | Dados/id/tipo/atributos JSON:API-style | `data.id` é `<userId>_setting`; somente os valores DND enviados são alterados |
| Operações GET / DELETE aqui | Nenhum corpo de solicitação JSON publicado | Não inventar um corpo para substituir parâmetros de caminho/consulta |

Chaves ou atributos de carga desconhecidos podem ser ignorados em partes da API em vez de serem rejeitados de forma confiável. JSON nulo também pode ser tratado de forma diferente de “limpar este campo”. Não inferir a semântica de atualização/exclusão de uma resposta 200; usar campos específicos de ponto de extremidade e ler de volta os valores pretendidos.

### A paginação é específica de função e ponto final

| Lista | Referência da API do aluno | Referência da API do administrador | Notas |
| --- | --- | --- | --- |
| /users | Deslocamento (use deslocamento; um cursor retornado não é usado para alunos) | Cursor para `sort=id` ou `sort=-id` sem `ids`; caso contrário, deslocamento | Prefira a continuação retornada; o deslocamento é limitado por um limite máximo (500 por padrão, pode ser diferente por conta) e as classificações de nome são rejeitadas por padrão |
| /userGroups/{userGroupId}/users | Sem suporte | Deslocamento | Usa paginação de deslocamento, não paginação de cursor |
| /users/{id}/enrollments | Sem suporte | Cursor | O padrão é filter.loTypes=course, nem todos os quatro tipos de objeto de aprendizado |
| /users/{userId}/learningObjects/{loId}/userBadges | Sem suporte | Cursor | A referência da API de função não publica o deslocamento aqui |
| /users/{userId}/skillInterests | Deslocamento | Deslocamento | Filtro de tipo obrigatório; default sort=dateCreated |
| /users/{userId}/userBadges | **Deslocamento** | **Cursor** | Não copiar o esquema de continuação de uma função para a outra |
| /users/{userId}/userGroups | Deslocamento | Deslocamento | O filtro somente de comunicado do aluno não é um parâmetro de administrador |
| /users/{userId}/userNotifications | Cursor | Cursor, somente para si | O cursor é uma posição de número inteiro; trate os valores retornados como continuação, não como uma alimentação de alterações |
| /users/{id}/calendar | Não paginado | Sem suporte | Escolha um mês, trimestre, ano com mês ou o mês atual em vez de paginação |
| /users/{userId}/userSkills | Deslocamento | Deslocamento | Classificação padrão=dateAchieve; IDs têm verificações de propriedade |
| Pesquisa de conta de email | Nenhum parâmetro de página publicado | Nenhum parâmetro de página publicado | Não inventar uma interface de paginação/exportação |

Inicie uma nova sequência de solicitações para varreduras programadas. Repassar cursores retornados somente no mesmo contexto de solicitação: região/conta, função/usuário, filtros, inclusões e classificação. Um cursor não é uma posição salva para uma sincronização posterior, um instantâneo estável, um feed de exatamente uma vez ou um fluxo de exclusão. Remover registros duplicados e comparar resultados por tipo de recurso e ID. Não combine esquemas de deslocamento/cursor nem analise IDs para criar um cursor.

Para varreduras de deslocamento, prefira os próximos links de serviço quando fornecidos; caso contrário, avance de acordo com o tamanho de página solicitado, use proteções de terminação e verifique novamente os resultados quando a lista for alterada. Uma pequena página filtrada/parcialmente carregada não estabelece universalmente conclusão; inspecione a continuação e os erros. Rejeite cursores/links repetidos para evitar loops infinitos.

### Limites de página, limites de lote e unidades de taxa

- Descrições de páginas publicadas geralmente assumem o padrão de 10 e indicam um máximo de 10. Os exemplos neste guia usam 10 portáteis.
- Use `page[limit]=10` como ponto de partida padrão. Vários endpoints de lista (`/users`, membros do grupo, inscrições, interesses de habilidades, grupos de usuários, habilidades de usuários e listas de medalhas) também aceitam até 100 quando `include` não é usado; qualquer solicitação com `include` está limitada a 10. Verifique o ponto final na referência da API do Swagger antes de usar uma página maior.
- Use um tamanho de página de 10 para solicitações de notificação. Não copie uma configuração maior de tamanho de página de um ponto final de lista diferente.
- Habilidades do usuário publicam `restrictPageLimitIncludes`. Está reservado e não tem efeito, então deixe-o desmarcado. Procure PAGE\_LIMIT\_OVER\_MAX e volte para 10.
- Os lotes de ids explícitos são limitados a 10 na validação padrão compartilhada para essas operações, contados como valores separados por vírgula (uma id repetida é contada novamente). Páginas não incluídas maiores não elevam o limite das IDs. Os IDs podem ignorar a paginação comum ou usar um caminho de pesquisa direta; não considere que a semântica normal de página/classificação/filtro permaneça idêntica.
- Cada caminho de inclusão individual é limitado a 7 segmentos separados por pontos. O arremate é aplicado por caminho, não à sequência de caracteres de inclusão total separada por vírgulas.
- As listas de membros de usuário/grupo assumem como padrão a classificação de id / -id na referência da API; name / -name são preteridos e são rejeitados, a menos que a classificação de nome herdado esteja habilitada para a conta. Não faça um cliente depender de uma classificação de nome que não esteja nos valores permitidos no momento.
- O deslocamento `/users` tem um limite máximo: 500 por padrão, e uma conta pode ter um valor diferente. Um deslocamento maior retorna `BAD_REQUEST` com a mensagem “O valor de deslocamento de página com suporte é N”, onde N é o teto que se aplica. Use a paginação do cursor (admin, `sort=id`) para verificações mais detalhadas.

Cada seção de ponto de extremidade lista suas próprias taxas anunciadas. **rpm** significa solicitações por minuto e **rph** solicitações por hora. Várias operações de GET de usuário/inscrição do administrador anunciam 500 rpm, não 500 rpm. A ausência de um número publicado não é um uso ilimitado; limites de conta/aplicativo/gateway compartilhado podem ser aplicáveis. Respeitar Retry-After quando fornecido, reduzir a simultaneidade e usar recuo limitado com tremulação para limitação apropriada/falhas transitórias.

### Incluir informações relacionadas

Usar nomes de relação em `include`. Por exemplo, um usuário tem `manager` e `account`; uma inscrição tem `learningObject` e `loInstance`; um emblema de usuário tem `badge`, `learner` e `model`. Adicionar inclui somente quando o ponto final lista o parâmetro. Leituras de notificação não têm suporte, o calendário publica as relações `course`, `containerLO`, `instructors` e `room` e a lista de grupos do usuário a ignora.

```text
/user?include=manager,account
/users/48213/enrollments?include=learningObject,loInstance
/users/48213/userBadges?include=badge,model
/users/48213/userSkills?include=skill,skillLevel
```

Cada exemplo ainda requer a função e o contexto de usuário apropriados. Solicitar um usuário por meio de outro recurso não remove as restrições de privacidade/visibilidade do campo. Os campos selecionados, quando suportados pela estrutura compartilhada, não são um limite de autorização e não garantem que todos os dados não especificados/obrigatórios desapareçam. Mantenha cada inclusão proposital; grandes gráficos de relacionamento aumentam o custo e a superfície de falha.

### Usar include para recuperar informações relacionadas

**Observação:** os exemplos usam IDs de amostra e respostas encurtadas. Substitua IDs pelos valores da sua conta. Os campos disponíveis e informações relacionadas dependem das permissões do chamador e das configurações da conta.

#### Chaves JSON a serem lidas antes de adicionar uma inclusão

| Pergunta | Resposta de recurso único | Listar resposta |
| --- | --- | --- |
| Onde está o recurso principal? | **dados** | Cada entrada em **data\[]**; data\[0] é apenas um exemplo, não o resultado inteiro |
| Que tipo de recurso é este? | **data.type** | **dados\[índice].tipo** |
| Onde está a ID? | **data.id** | **dados\[índice].id** |
| Onde estão os valores de campo comuns? | **data.attributes** | **dados\[índice].atributos** |
| Onde está o vínculo de um relacionamento? | `data.relationships.<relationship>.data` | `data[index].relationships.<relationship>.data` |
| Onde estão incluídos os recursos relacionados? | **Incluído\[]** de nível superior | O mesmo **incluído\[]** de nível superior, compartilhado por todos os registros primários |
| Onde está a dica de modelo de ganhos de um prêmio de medalha? | **data.attributes.modelType** | **data\[index].attributes.modelType** |
| Onde está o identificador exato do modelo de ganho? | **dados.relações.modelo.dados** quando retornados | **dados\[índice].relacionamentos.modelo.dados** quando retornados |

**o modelo não é uma chave JSON universal.** É um relacionamento no userBadge. Um perfil de usuário usa relacionamentos como gerente/conta; uma inscrição usa learningObject/loInstance; um LO usa habilidades/instâncias/subLOs. Os atributos modelIds/modelTypes/modelNames de notificação não são um relationship.model genérico que você pode expandir usando include=model.

Os dados de uma relação podem ser um objeto **{type,id}**, uma matriz desses objetos ou nulo/vazio. Um objeto de vinculação tipo/id não é o objeto relacionado completo. Seus atributos completos, quando retornados, são encontrados pela correspondência de **tipo e id** em incluído, não usando incluído\[0].

#### Comece com uma chamada limpa e expanda deliberadamente

1. Chame o ponto de extremidade com suporte **sem inclusão** e confirme a função/conta, o tipo de dados principal, os atributos necessários e qualquer vínculo de relação realmente retornado.
2. Se o relacionamento desejado estiver ausente, não conclua imediatamente que não existe nenhum registro relacionado. Algumas respostas padrão/parciais omitem o vínculo. Inspect o modelo de recurso na referência sob a **mesma função** e confirme se as publicações de ponto de extremidade incluem.
3. Solicite um nome de relacionamento válido, por exemplo, include=model em um userBadge ou include=manager em um usuário. Mantenha os filtros, a classificação, o tamanho da página e a função existentes inalterados. Use **?include=...** quando não houver parâmetros de consulta; use **\&amp;include=...** quando uma cadeia de caracteres de consulta já existir.
4. Leia o `relationships.<name>.data` do recurso primário. Resolva cada vínculo com a matriz simples incluída pelo par **(type,id)** e, em seguida, leia os atributos do recurso correspondente.
5. Inspect os relacionamentos próprios do recurso correspondente ou sua lista de campos. Estenda o caminho de inclusão original com um ponto e o **próximo nome de relação**, não seu tipo, ID ou nome de atributo.
6. Repita esse procedimento apenas para as informações de que realmente precisa. A profundidade do caminho de inclusão está limitada a sete segmentos; um caminho sintaticamente válido ainda não substitui permissões, dados indisponíveis, restrições de ponto de extremidade ou configuração de recurso.

Os exemplos listam explicitamente os caminhos pai ao lado de caminhos mais profundos para facilitar a leitura. Não confie em uma suposta ordem em incluído. Uma resposta composta mais profunda permanece **plana no nível superior incluída**; o ALM não precisa aninhar o objeto de habilidade completo dentro do objeto skillLevel completo.

#### Gramática de caminho: somente nomes de relacionamento

| Incluir valor | Interpretação |
| --- | --- |
| **medalha,modelo** | Dois relacionamentos irmãos do userBadge principal |
| **model.skill** | Seguir modelo, depois o relacionamento de habilidades do skillLevel incluído |
| **habilidades.nívelhabilidade.habilidade** | Siga as habilidades do OA, depois learningObjectSkill.skillLevel, depois skillLevel.skill |
| **gerente.gerente** | Siga user.manager, o gerente desse usuário, sujeito à visibilidade |
| **data.relationship.model** | Errado: as chaves do contêiner de resposta JSON não são segmentos de caminho de inclusão |
| **model.attributes.name** | Errado: name é um atributo a ser lido após resolver o objeto relacionado |
| **included.model** | Errado: incluído é um contêiner de resposta, não um relacionamento |
| **model.skillLevel** | Não é uma maneira de selecionar o tipo do modelo; use o tipo de recurso retornado real e sua lista de relacionamentos |

Vírgula significa “incluir também este caminho separado”. Ponto significa “continuar ao longo desta cadeia de relacionamento”. Uma cadeia de caracteres **modelType** é uma dica sobre a forma de recurso do modelo; ela própria não é uma relação ou um segmento de inclusão.

#### Adicionar inclusões sem alterar a solicitação

Mantenha os filtros, a classificação e o tamanho da página originais ao adicionar `include`. Comece na primeira página ao alterar os caminhos de inclusão e mantenha os mesmos caminhos ao ler as páginas restantes.

#### Dados ausentes e inclusões sem suporte

- Nenhuma chave incluída em uma resposta limpa é normal. Nenhuma ligação de relacionamento em uma resposta limpa não é uma garantia universal de “nenhum relacionamento”.
- Se uma relação for explicitamente nula/vazia, talvez não haja nenhum registro associado nesse contexto. Se um link válido estiver presente, mas seu objeto completo estiver ausente, trate-o como não resolvido, em vez de fingir que seus atributos existem.
- Um modelo com relações não prova, por si só, que **este ponto de extremidade/função** dá suporte à inclusão. Primeiro verifique a tabela de parâmetros de ponto final.
- Não construa pontos finais de acompanhamento pluralizando tipo ou dividindo IDs. Use apenas APIs detalhadas documentadas separadamente para a família de recursos retornada e a função permitida ou um link relacionado compatível. Antes de enviar um token de portador para um URL retornado, imponha sua origem aprovada e a política de autorização.
- Nomes de relação inválidos podem produzir MODEL\_PATH\_DOESNT\_EXIST; caminhos muito profundos podem produzir TOO\_LONG\_MODEL\_PATH. Outras restrições de ponto de extremidade podem falhar como BAD\_REQUEST. Campos de erro reais do Inspect em vez de assumir que cada resposta tem uma propriedade de erro simples.
- Uma inclusão reduz uma página maior permitida para o limite normal de 10 registros. Comece com page\[limit]=10 e mantenha a paginação normal; incluir uma coleção relacionada não é prova de que cada registro relacionado é retornado sem seus próprios limites.
- Uma falha ao carregar um recurso incluído nem sempre produz uma resposta de erro; `included` pode ser parcial. Compare cada vínculo em `data` com `included` antes de confiar no resultado.
- Trata-se de guias em forma de leitura, não de comprovante de aprendizado concluído, de uma credencial obtida, da qualificação atual ou da permissão para expor os dados publicamente.

#### Incluir suporte para todas as 34 operações de usuário

Os números correspondem à referência do ponto final. “Não publicado” significa que **não confia na inclusão para esta operação**, não que cada servidor necessariamente retorne a mesma rejeição para um parâmetro de consulta desconhecido. Uma resposta create/PATCH contendo relacionamentos não adiciona um parâmetro include não documentado a essa gravação.

| # | Operação | Incluir publicado para | Primeira expansão/expansão mais profunda ou alternativa compatível | Ligação JSON / chave para inspecionar |
| --- | --- | --- | --- | --- |
| 1 | GET /user | Aluno/Administrador | gerente, conta; depois gerente.gerente onde permitido | dados.relacionamentos.gerenciador.dados |
| 2 | GET /userGroups/{userGroupId}/users | Administrador | manager; em seguida, manager.manager | dados\[].relacionamentos.gerenciador.dados |
| 3 | GET /users | Aluno/Administrador | gerente, conta; depois gerente.gerente onde permitido | dados\[].relacionamentos.gerenciador.dados |
| 4 | POST /users | Não publicado | Não incluir; seguir um GET /users/{id} autorizado após a criação | Os dados de criação não são uma solicitação de inclusão |
| 5 | GET /users/{email}/accounts | Não publicado | Não incluir na pesquisa de conta | data\[].attributes; não inferir uma relação de modelo genérico |
| 6 | DELETE /users/{id} | Não publicado | Não incluir; o sucesso vazio pode ser normal | Nenhuma expansão de recursos relacionados no DELETE |
| 7 | GET /users/{id} | Aluno/Administrador | gerente, conta; depois gerente.gerente onde permitido | dados.relacionamentos.gerenciador.dados |
| 8 | PATCH /users/{id} | Não publicado | Não inclui; leia novamente com GET /users/{id} com suporte | Os campos de carga gravável são separados das inclusões de leitura |
| 9 | GET /users/{id}/enrollments | Administrador | learningObject; em seguida, learningObject.skills.skillLevel.skill | data\[].relationship.learningObject.data |
| 10 | POST /users/{id}/enrollments | Não publicado | Não incluir; usar a ID de inscrição retornada em seu GET suportado | Manter inalterados os parâmetros de consulta de inscrição necessários |
| 11 | DELETE /users/{id}/enrollments/{enrollmentId} | Não publicado | Não incluir no cancelamento da inscrição | Nenhuma resposta de recurso relacionado é necessária |
| 12 | GET /users/{id}/enrollments/{enrollmentId} | Administrador | learningObject, loInstance; depois loInstance.badge | data.relationship.loInstance.data |
| 13 | PATCH /users/{id}/enrollments/{enrollmentId} | Não publicado | Não incluir; usar a GET de inscrição compatível para expansão | A gravação de lastAccessDate do curso não é uma consulta de relação |
| 14 | POST /users/{id}/userRedeemGamificationPoints | Não publicado | Não incluir; manter a carga de pontos planos | Nenhum corpo de recurso JSON:API é necessário em caso de sucesso |
| 15 | GET /users/{userId}/learningObjects/{loId}/userBadges | Administrador | medalha, aluno, modelo; em seguida, model.skills.skillLevel.skill para um modelo LO | dados\[].relacionamentos.modelo.dados |
| 16 | POST /users/{userId}/moduleResetPost | Não publicado | Não incluir na redefinição; usar leituras de progresso/detalhes autorizadas separadamente | A resposta de redefinição é um corpo de serviço bruto, possivelmente JSON ou vazio, não um gráfico incluído |
| 17 | GET /users/{userId}/skillInterests | Aluno/Administrador | userSkills; em seguida userSkills.skillLevel.skill | data\[].relationship.userSkills.data\[]; manter filtro de tipo de juros necessário |
| 18 | GET /users/{userId}/userBadges | Autoadministrador/administrador do aluno | medalha, aluno, modelo; escolha model.skill ou model.skills pelo tipo de modelo real | dados\[].relacionamentos.modelo.dados |
| 19 | GET /users/{userId}/userBadges/{id} | Autoadministrador/administrador do aluno | medalha, aluno, modelo; escolha sua forma de recurso real antes de estender | dados.relacionamentos.modelo.dados |
| 20 | GET /users/{userId}/userGroups | Não publicado | Não há inclusão nesta operação de associação; um valor de inclusão é ignorado | data\[].attributes; não é uma lista de usuários a ser expandida com include=users |
| 21 | POST /users/{userId}/userModuleGrade | Não publicado | Não incluir; as relações de nível são controles de entrada/eco, não de expansão | Verificar o resultado por meio de inscrições autorizadas compatíveis/leituras de níveis |
| 22 | GET /users/{userId}/userNotifications | Não publicado | Não inclui; modelIds/modelTypes/modelNames são atributos | data\[].attributes.modelIds / modelTypes / modelNames |
| 23 | GET /users/{userId}/userSkills | Autoadministrador/administrador do aluno | skill, skillLevel; em seguida, skillLevel.skill; ou learnerBadge.badge | dados\[].relacionamentos.nívelhabilidade.dados |
| 24 | GET /users/{userId}/userSkills/{id} | Autoadministrador/administrador do aluno | skill, skillLevel; em seguida, skillLevel.skill; ou learnerBadge.badge | data.relationship.skillLevel.data |
| 25 | POST /users/externalGamificationPoint | Não publicado | Não incluir; manter evento simples JSON | Nenhum recurso devolvido ou ID de transação prometida |
| 26 | POST /avatar | Não publicado | Não incluir; a resposta é o recurso do usuário | data.attributes.avatarUrl |
| 27 | DELETE /avatar | Não publicado | Não incluir; a resposta é o recurso do usuário | data.attributes.avatarUrl |
| 28 | GET /users/{id}/calendar | Aluno | curso, containerLO, instrutores, sala | dados\[].relacionamentos.curso.dados |
| 29 | GET /users/userNotifications/{id} | Não publicado | Não inclui; modelIds/modelTypes/modelNames são atributos | data.attributes.modelIds / modelTypes / modelNames |
| 30 | PATCH /users/{userId}/userNotifications/{id} | Não publicado | Não incluir; ler novamente com o Ponto de Extremidade 29 | A gravação não tem resposta de recurso relacionado |
| 31 | PUT /users/{userId}/userNotificationsMarkRead | Não publicado | Não incluir; ler novamente com a lista de notificações | A gravação não tem resposta de recurso relacionado |
| 32 | GET /userSettings | Não publicado | Não incluir | data.attributes.dndSetting |
| 33 | PATCH /userSettings | Não publicado | Não incluir; ler novamente com o Ponto de Extremidade 32 | data.attributes.dndSetting |
| 34 | GET /loResourceGrades/{id} | Não publicado | Não incluir; siga o vínculo loResource com os detalhes do OA | data.relationship.loResource.data |

Todas as restrições de visibilidade do aluno/ponto a ponto e da conta de administrador ainda se aplicam. O gráfico de lista de campos mostra como um caminho é construído; ele não promete que a cadeia de gerentes privados ou os dados do usuário de outra pessoa estejam disponíveis. Para skillInterests, retenha o **filter.skillInterestTypes=ADMIN\_DEFINED** ou o outro tipo obrigatório compatível, e para listas, retenha a paginação correta da função.

#### Exemplo de usuário A: um perfil limpo lido

Os próximos exemplos de cadeia de gerentes usam um contexto de **administrador autorizado:read** para o usuário de destino. Um aluno pode usar /user para si mesmo e solicitar um relacionamento de gerente permitido, mas o gerente do próximo par pode ser redigido. Um caminho manager.manager válido não é uma maneira de contornar essa restrição.

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213
Authorization: Bearer <admin-read-token>
```

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {
      "name": "Jordan Lee"
    }
  }
}
```

Ler **data.type = user** e os atributos do perfil. Esta resposta não tem relação de modelo genérico e omite deliberadamente a ligação do gerenciador. A lista de campos do usuário publica o gerenciador e as publicações de detalhes do usuário do GET incluem, portanto, solicite **include=manager** em seguida.

#### Exemplo de usuário B: resolver o gerente direto

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213?include=manager
Authorization: Bearer <admin-read-token>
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
          "id": "48001",
          "type": "user"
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

Leia **data.relationship.manager.data**, depois corresponda type=user/id=48001 em incluído e leia **attributes.name**. Não espere um objeto de usuário completo em data.attributes.manager ou data.relationship.manager.data.attributes.

#### Exemplo de usuário C: solicite o gerente do gerente

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213?include=manager,manager.manager
Authorization: Bearer <admin-read-token>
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
          "id": "48001",
          "type": "user"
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
      },
      "relationships": {
        "manager": {
          "data": {
            "id": "47001",
            "type": "user"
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

O primeiro segmento começa no perfil principal. O segundo gerente é um relacionamento do usuário correspondente 48001, não um segundo campo de gerente no usuário principal. Ambos os recursos completos do gerente permanecem entradas separadas em incluídos.

O vínculo nulo/ausente/redigido deve permanecer distinguível de um usuário totalmente resolvido no aplicativo. Não fabrique um nome, assuma que nenhum gerente exista globalmente ou divulgue campos de pares simplesmente porque o mesmo campo público os lista.

#### Exemplo de inscrição A: limpar lista de inscrição administrativa

Este caminho de registro de usuário é somente administrativo. Solicitar a própria ID do aluno não a transforma em uma chamada de aluno.

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course&page[limit]=10
Authorization: Bearer <admin-read-token>
```

```json
{
  "data": [
    {
      "id": "course:77341_81401_48213",
      "type": "learningObjectInstanceEnrollment",
      "attributes": {
        "state": "ENROLLED"
      }
    }
  ]
}
```

O tipo de dados principal é **learningObjectInstanceEnrollment**, não learningObject. Sua relação **learningObject** aponta para a definição de conteúdo. Começar com:

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course&page[limit]=10&include=learningObject
Authorization: Bearer <admin-read-token>
```

Em seguida, resolva data\[index].relationship.learningObject.data por tipo/id e leia os atributos.localizedMetadata do OA correspondentes para um título de exibição. Não use include=model: o modelo de inscrição tem learningObject/loInstance, não um relacionamento de modelo genérico.

#### Exemplo de inscrição B: fazer drill da inscrição às habilidades do curso

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course&page[limit]=10&include=learningObject,learningObject.skills,learningObject.skills.skillLevel,learningObject.skills.skillLevel.skill
Authorization: Bearer <admin-read-token>
```

```json
{
  "data": [
    {
      "id": "course:77341_81401_48213",
      "type": "learningObjectInstanceEnrollment",
      "attributes": {
        "state": "ENROLLED"
      },
      "relationships": {
        "learningObject": {
          "data": {
            "id": "course:77341",
            "type": "learningObject"
          }
        }
      }
    }
  ],
  "included": [
    {
      "id": "course:77341",
      "type": "learningObject",
      "attributes": {
        "loType": "course",
        "state": "Published",
        "localizedMetadata": [
          {
            "locale": "en_US",
            "name": "Spreadsheet Foundations"
          }
        ]
      },
      "relationships": {
        "skills": {
          "data": [
            {
              "id": "course:77341_410",
              "type": "learningObjectSkill"
            }
          ]
        }
      }
    },
    {
      "id": "course:77341_410",
      "type": "learningObjectSkill",
      "attributes": {
        "credits": 10
      },
      "relationships": {
        "skillLevel": {
          "data": {
            "id": "410_2",
            "type": "skillLevel"
          }
        }
      }
    },
    {
      "id": "410_2",
      "type": "skillLevel",
      "attributes": {
        "name": "Advanced",
        "level": "2"
      },
      "relationships": {
        "skill": {
          "data": {
            "id": "410",
            "type": "skill"
          }
        }
      }
    },
    {
      "id": "410",
      "type": "skill",
      "attributes": {
        "name": "Spreadsheet Analysis"
      }
    }
  ]
}
```

Siga a sequência exata:

1. **relationship.learningObject.data** de inscrição primária -> learningObject completo incluído.
2. Este OA inclui **relationship.skills.data\[]** -> registros completos de learningObjectSkill.
3. Cada marca de habilidade é **relationship.skillLevel.data** -> skillLevel.
4. Cada **relationship.skill.data** -> definição de habilidade do nível; leia seu attributes.name.

Este caminho tem quatro segmentos de relação. Nenhum dos segmentos é um atributo, uma ID, dados, relacionamentos ou incluído. Em cada etapa, corresponda o `type` e o `id` vinculados ao objeto correspondente em `included`. A ordem dos objetos pode variar.

Para configuração de instância, uma ramificação diferente é **include=loInstance,loInstance.badge** em um GET de inscrição administrativa com suporte. Uma medalha configurada não é um prêmio ganho; a relação learnerBadge da inscrição, quando disponível e permitida, aponta para uma userBadge real.

#### Mais chamadas diretas e acréscimos deliberados

```text
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userSkills?page[offset]=0&page[limit]=10
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userSkills?page[offset]=0&page[limit]=10&include=skillLevel,skillLevel.skill

GET https://learningmanager.adobe.com/primeapi/v2/users/48213/skillInterests?filter.skillInterestTypes=ADMIN_DEFINED&page[limit]=10
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/skillInterests?filter.skillInterestTypes=ADMIN_DEFINED&page[limit]=10&include=userSkills,userSkills.skillLevel,userSkills.skillLevel.skill
```

Essas linhas emparelhadas ilustram a alteração do URL, não uma única solicitação HTTP combinada; use os cabeçalhos de autorização do ponto de extremidade e corrija o contexto de autoaprendizagem/administração. Um interesse não precisa ter um userSkill obtido, portanto, a ramificação userSkills pode estar vazia. Uma userSkill não é a definição da habilidade; siga suas relações skill/skillLevel.

Para registros de userBadge, inspecione **attributes.modelType** e **relationship.model.data.type** antes de estender. Use **model.skill** para um modelo skillLevel ou **model.skills.skillLevel.skill** para um modelo learningObject. As mesmas regras de resolução de ligação se aplicam como nos exemplos clean/model/deep do guia da medalha.

#### Quando a resposta tem modelIds, mas nenhum parâmetro include

As notificações publicam **attributes.modelIds**, **modelTypes** e **modelNames** para referências de mensagem. Essas matrizes não são vínculos de relação JSON:API genéricos e esta GET de notificação não publica include. Não adicione include=model ou construa URLs de acompanhamento arbitrários desses tipos. Use os dados de exibição permitidos já retornados ou uma API de detalhes autorizada documentada separadamente para a família de recursos real quando o fluxo de trabalho oferecer suporte a um.

A lista de grupos do usuário (Ponto de extremidade 20) ignora `include` e a pesquisa de email/conta não dá suporte a ela. Para uma gravação, use sua carga documentada e siga com uma leitura suportada separadamente se precisar de mais informações relacionadas. Não adicione `include` a um grau, pontos, redefinição, criação ou solicitação de exclusão, a menos que o ponto de extremidade liste esse parâmetro.

## Campo de recurso e referência de relacionamento

As tabelas a seguir descrevem os principais campos de resposta para o acesso do aluno e do administrador. Um campo que pode ser lido não é gravável automaticamente. Procure valores ausentes ou vazios e siga o exemplo de solicitação do ponto final ao enviar alterações.

### Perfil de usuário (`user`)

| Atributo | Tipo | Disponível para | Descrição |
| --- | --- | --- | --- |
| `avatarUrl` | cadeia de caracteres | Ambas | A URL do avatar do usuário |
| `binUserId` | cadeia de caracteres | Ambas | UserId no binário |
| `bio` | cadeia de caracteres | Ambas | Biografia do usuário |
| `contentLocale` | cadeia de caracteres | Ambas | O idioma do conteúdo preferencial usado pelo usuário |
| `email` | cadeia de caracteres | Ambas | Id de email do usuário |
| `enrollOnClick` | booleano | Ambas | Se um clique em um módulo inscreve o usuário e inicia o LO |
| `fields` | objeto | Ambas | O conjunto de campos de usuário definidos por conta |
| `gamificationEnabled` | booleano | Ambas | Sinalizador booliano que indica se a gamificação está habilitada para o usuário ou não |
| `lastLoginDate` | cadeia de caracteres | Ambas | Hora do último logon do usuário |
| `metadata` | objeto | Ambas | O conjunto de atributos de usuário que não formam atributos agrupáveis |
| `name` | cadeia de caracteres | Ambas | Nome do usuário |
| `pointsEarned` | número inteiro | Ambas | Pontos obtidos pelo usuário |
| `pointsRedeemed` | número inteiro | Ambas | Pontos resgatados pelo usuário até agora |
| `preferredResolution` | cadeia de caracteres | Ambas | Resolução preferencial do usuário. Os valores possíveis são AUTO, 1080px, 720px, 480px, 360px, 240px, 144px |
| `profile` | cadeia de caracteres | Ambas | Perfil do usuário na organização |
| `roles` | matriz | Ambas | Funções associadas ao usuário no Adobe Learning Manager. Os valores possíveis em uma resposta são Administrador, Autor, Gerente, Aluno e Administrador de integração. Os nomes de função que uma solicitação aceita são diferentes; consulte Ponto de Extremidade 8 |
| `state` | cadeia de caracteres | Ambas | Valor do ciclo de vida do usuário retornado, por exemplo ATIVO ou EXCLUÍDO; preserve seu uso de maiúsculas/minúsculas. A criação aceita somente ATIVO e o PATCH ignora esse campo |
| `timeZoneCode` | cadeia de caracteres | Ambas | Fuso horário do usuário conforme registrado no Adobe Learning Manager |
| `uiLocale` | cadeia de caracteres | Ambas | O idioma preferido usado pelo usuário para a interface do usuário |
| `userType` | cadeia de caracteres | Ambas | Tipo de usuário interno ou externo |
| `userUniqueId` | cadeia de caracteres | Ambas | ID exclusiva do usuário |

| Relacionamento | Destino / descrição |
| --- | --- |
| `account` | conta: id da conta do usuário |
| `manager` | usuário: id do usuário do gerente do usuário |

### Registro (`learningObjectInstanceEnrollment`)

| Atributo | Tipo | Disponível para | Descrição |
| --- | --- | --- | --- |
| `completionDeadline` | cadeia de caracteres | Ambas | Data do prazo de conclusão da inscrição do objeto de aprendizado |
| `dateCompleted` | cadeia de caracteres | Ambas | Data na qual a inscrição no objeto de aprendizado foi concluída. A data está no formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `dateEnrolled` | cadeia de caracteres | Ambas | Data de inscrição do objeto de aprendizado. A data está no formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `dateStarted` | cadeia de caracteres | Ambas | Data de início da inscrição no objeto de aprendizado. A data está no formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `enrollmentSource` | cadeia de caracteres | Ambas | Origem da inscrição no objeto de aprendizado. Os valores possíveis são SELF\_ENROLL, ADMIN\_ENROLL, MGR\_ENROLL, MGR\_APPROVAL, AUTO\_ENROLL e LMS\_MIGRATION |
| `hasPassed` | booleano | Ambas | \[imposto] Se a inscrição do objeto de aprendizado foi aprovada |
| `lastAccessDate` | cadeia de caracteres | Ambas | Última data até a qual o conteúdo pode ser acessado (aplicável apenas para cursos) |
| `previousExpiryDate` | cadeia de caracteres | Ambas | \[aplicada] data de expiração anterior da certificação |
| `previousState` | cadeia de caracteres | Ambas | \[imposto] estado de certificação anterior |
| `progressPercent` | número inteiro | Ambas | \[imposto] Porcentagem de progresso da inscrição do objeto de aprendizado |
| `purchasedPrice` | número | Ambas | Preço comprado do objeto de aprendizado |
| `rating` | número | Ambas | \[obrigatório] Classificação de um objeto de aprendizado fornecida pelo aluno |
| `score` | número | Ambas | \[imposto] Pontuação obtida nesta inscrição no objeto de aprendizado |
| `state` | cadeia de caracteres | Ambas | Estado atual da inscrição do objeto de aprendizado. Os valores possíveis são STARTED, ENROLLED, WAITING, PENDING\_APPROVAL, PENDING\_ACCEPTANCE, COMPLETED, EXPIRED, REJECTED, EXPIRING |
| `url` | cadeia de caracteres | Ambas | Url do arquivo a ser carregado como prova. |

| Relacionamento | Destino / descrição |
| --- | --- |
| `learner` | usuário: id do aluno da inscrição no objeto de aprendizado |
| `learnerBadge` | userBadge: medalha associada à inscrição no objeto de aprendizado |
| `learningObject` | learningObject: ID do objeto de aprendizado da inscrição do objeto de aprendizado |
| `loInstance` | learningObjectInstance: instância de objeto de aprendizado para inscrição de objeto de aprendizado |
| `loResourceGrades` | \[imposto] learningObjectResourceGrade: IDs de nível de recurso de objeto de aprendizado válidas para este objeto de aprendizado. Disponível apenas para cursos. |

### Crachá de usuário (`userBadge`)

| Atributo | Tipo | Disponível para | Descrição |
| --- | --- | --- | --- |
| `assertionUrl` | cadeia de caracteres | Ambas | URL de afirmação de medalha para o usuário |
| `dateAchieved` | cadeia de caracteres | Ambas | Data de obtenção da medalha para o usuário. A data está no formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `expiryDate` | cadeia de caracteres | Ambas | Data de expiração da medalha para o usuário. A data está no formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `modelType` | cadeia de caracteres | Ambas | Tipo do modelo vinculado |

| Relacionamento | Destino / descrição |
| --- | --- |
| `badge` | medalha: ID da medalha associada ao usuário |
| `learner` | usuário: nome do aluno associado à medalha |
| `model` | learningObject\|skillLevel: objeto de aprendizado ou habilidade através da qual esta medalha é adquirida ou obtida |

### Interesse de habilidade (`userSkillInterest`)

| Atributo | Tipo | Disponível para | Descrição |
| --- | --- | --- | --- |
| `dateCreated` | cadeia de caracteres | Ambas | Data de criação dos juros de habilidade do usuário. A data está no formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `externalSkillName` | cadeia de caracteres | Ambas | Nome da habilidade externa associada a um objeto de aprendizado |
| `source` | cadeia de caracteres | Ambas | Descrição da fonte de interesse de habilidade do usuário quando adicionada |

| Relacionamento | Destino / descrição |
| --- | --- |
| `skill` | habilidade: id da habilidade |
| `user` | usuário: o aluno associado a este modelo |
| `userSkills` | userSkill: ID de habilidade do usuário |

### Habilidade do usuário (`userSkill`)

| Atributo | Tipo | Disponível para | Descrição |
| --- | --- | --- | --- |
| `dateAchieved` | cadeia de caracteres | Ambas | Data de obtenção da habilidade do usuário. A data está no formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `dateCreated` | cadeia de caracteres | Ambas | Data de criação dos juros de habilidade do usuário. A data está no formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `pointsEarned` | número | Ambas | Pontos de habilidade do usuário |

| Relacionamento | Destino / descrição |
| --- | --- |
| `learnerBadge` | userBadge: medalha associada à habilidade do usuário |
| `learningObject` | learningObject: habilidade do curso do usuário |
| `skill` | habilidade: descrição da habilidade |
| `skillLevel` | skillLevel: nível de habilidade do usuário |
| `user` | usuário: o aluno associado a este modelo |

### Notificação de usuário (`userNotification`)

| Atributo | Tipo | Disponível para | Descrição |
| --- | --- | --- | --- |
| `actionTaken` | booleano | Ambas | Se o usuário tomou medidas ou não. O valor é true se o usuário tiver realizado uma ação |
| `channel` | cadeia de caracteres | Ambas | Canais de comunicação com o usuário. Atualmente, oferece suporte a inscrições de administradores, inscrições automáticas e comunicados |
| `dateCreated` | cadeia de caracteres | Ambas | Data em que a notificação foi criada. A data está no formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `message` | cadeia de caracteres | Ambas | Mensagem de notificação do usuário. #idX, #typeX, #nameX são variáveis. X pode ser um número que começa em 0. Para cada X, haverá uma entidade correspondente nos três arrays: modelIds, modelTypes e modelNames. |
| `metadata` | matriz de objetos | Ambas | Entradas de metadados de notificação com `id` e `type`; não é uma matriz de cadeias de caracteres |
| `modelIds` | matriz | Ambas | Uma matriz de IDs de modelo referenciadas na mensagem |
| `modelNames` | matriz | Ambas | Uma matriz de nomes de modelo referenciados na mensagem |
| `modelTypes` | matriz | Ambas | Uma matriz de tipos de modelo referenciados na mensagem |
| `read` | booleano | Ambas | Se a notificação é lida |
| `role` | cadeia de caracteres | Ambas | Função de usuário associada à notificação |
| `announcement` | objeto | Ambas | objeto de anúncio: metadados de anúncio |

### Grupo de usuários (`userGroup`)

| Atributo | Tipo | Disponível para | Descrição |
| --- | --- | --- | --- |
| `dateCreated` | cadeia de caracteres | Ambas | Data de criação do grupo de usuários. A data está no formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `description` | cadeia de caracteres | Ambas | Descrição do Grupo de Usuários |
| `name` | cadeia de caracteres | Ambas | Nome do grupo de usuários |
| `readOnly` | booleano | Ambas | Se o grupo de usuários é somente leitura; `true` significa que o grupo não é editável |
| `state` | cadeia de caracteres | Ambas | Estado do Grupo de Usuários. Os valores possíveis são Ativo e Excluído |
| `userCount` | número inteiro | Ambas | \[imposto] número de usuários no grupo de usuários |

### Grau do módulo (`userModuleGrade`)

| Atributo | Tipo | Disponível para | Descrição |
| --- | --- | --- | --- |
| `completed` | booleano | Administrador | Concluído |
| `dateCompleted` | cadeia de caracteres | Administrador | Data de conclusão |
| `dateStarted` | cadeia de caracteres | Administrador | Data de início |
| `dateSuccess` | cadeia de caracteres | Administrador | Data da obtenção |
| `duration` | número inteiro | Administrador | Duração |
| `highestScore` | número inteiro | Administrador | Maior Pontuação Bruta |
| `maxScore` | número inteiro | Administrador | Pontuação Máxima |
| `minScore` | número inteiro | Administrador | Pontuação mínima |
| `score` | número inteiro | Administrador | pontuação |
| `started` | booleano | Administrador | Iniciado |
| `success` | booleano | Administrador | Obtido |

| Relacionamento | Destino / descrição |
| --- | --- |
| `course` | curso: id do curso para o nível do módulo |
| `courseInstance` | courseInstance: id da instância do curso para o grau do módulo |
| `learner` | usuário: id do aluno do nível do módulo |
| `module` | courseModule: id do módulo para o nível do módulo |

### Modelo de carga de gamificação externa (`externalGamificationPoint`)

| Atributo | Tipo | Disponível para | Descrição |
| --- | --- | --- | --- |
| `eventTime` | cadeia de caracteres | Administrador | O carimbo de data/hora de quando os pontos foram obtidos (formato ISO 8601) |
| `points` | número inteiro | Administrador | O número de pontos ganhos (entre 1 e 100000) |
| `source` | cadeia de caracteres | Administrador | O sistema de origem em que os pontos foram obtidos (máx. 128 caracteres) |
| `userId` | cadeia de caracteres | Administrador | A ID do usuário que ganhou os pontos |

### Conta retornada pela descoberta (`account`)

| Atributo | Tipo | Disponível para | Descrição |
| --- | --- | --- | --- |
| `catalogsVisible` | booleano | Ambas | Se os catálogos estão visíveis para os alunos |
| `complianceLabelDefaultValueId` | número inteiro | Ambas | Identificação de Valor Padrão definida para o Rótulo de conformidade |
| `currencyCode` | cadeia de caracteres | Administrador | Código de moeda da conta. As respostas do aluno não retornam esse valor |
| `customDomain` | cadeia de caracteres | Ambas | Domínio personalizado da conta |
| `dateCreated` | cadeia de caracteres | Ambas | Data de criação da conta no Adobe Learning Manager. A data está no formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `disabledApps` | Definir | Ambas | Conjunto de aplicativos que estão desabilitados para esta conta (por exemplo: celular) |
| `elthorLocation` | cadeia de caracteres | Ambas | Baixar local do aplicativo de desktop Elthor |
| `enableAiCoach` | booleano | Aluno | Se ativados, os filtros da Instrução virtual ficarão visíveis para os alunos |
| `enableCardIcons` | booleano | Ambas | Se os ícones do cartão estão habilitados para os alunos |
| `enableCreditDuration` | booleano | Ambas | Se a duração do crédito está habilitada para a conta |
| `enableECommerce` | booleano | Ambas | Se o comércio eletrônico está habilitado |
| `enableEnhancedLp` | booleano | Ambas | Se os Programas de aprendizado aprimorados estão ativados nesta conta |
| `enableExternalLearning` | booleano | Ambas | Se o aprendizado externo está ativado para a conta |
| `enableExternalSkills` | booleano | Ambas | Se as habilidades externas estão habilitadas |
| `enableLaunchMode` | booleano | Ambas | \[enforced] Se o modo de inicialização está habilitado |
| `enableModulePreview` | booleano | Ambas | Se a visualização do módulo está habilitada |
| `enableOffline` | booleano | Ambas | Habilitar relatórios offline para esta conta |
| `enableSidebar` | booleano | Ambas | Se a barra lateral está habilitada |
| `enableSocialAsHome` | booleano | Ambas | Se social é a página de aterrissagem padrão da conta |
| `enableSocialLearning` | booleano | Ambas | Se o aprendizado social está ativado pelo administrador ou não |
| `evcEnabled` | booleano | Aluno | Se ativado, o recurso de canais de vídeo estará disponível para os alunos |
| `expireSubmissionDuration` | número inteiro | Aluno | Número de dias após os quais os envios expirarão |
| `exploreSkills` | booleano | Ambas | Se a exploração de habilidades está habilitada |
| `flexLPValidationsEnabled` | booleano | Ambas | Verifica se as validações em Programas de Aprendizado flexíveis, como limite de vagas e prazo de inscrição, estão ativadas |
| `gamificationEnabled` | booleano | Ambas | Se a gamificação está habilitada para a conta |
| `gradebookVisibleLearner` | booleano | Ambas | Se o livro de notas está visível para os alunos |
| `hasExternalLearningSubmissions` | booleano | Aluno | Se o aluno tem algum envio de aprendizado externo anterior |
| `hideRetiredTrainings` | booleano | Ambas | Se os treinamentos retirados estão ocultos para os alunos |
| `lastSyncedDateCreatedForMagento` | cadeia de caracteres | Ambas | Data de criação do Magento na última sincronização |
| `learnerLayout` | cadeia de caracteres | Ambas | Tipo de layout do aluno (Clássico, Imersivo) |
| `lmsBaseUrl` | cadeia de caracteres | Ambas | URL base para lms |
| `locale` | cadeia de caracteres | Ambas | Localidade padrão desta conta |
| `loginInBrowser` | booleano | Ambas | Impor o logon do usuário por meio de um navegador da Web no aplicativo para dispositivos móveis |
| `loginUrl` | cadeia de caracteres | Ambas | URL de logon para esta conta |
| `logoStyling` | cadeia de caracteres | Ambas | Estilo do logotipo da conta especificada |
| `logoUrl` | cadeia de caracteres | Ambas | URL do logotipo desta conta |
| `moduleResetEnabled` | booleano | Ambas | Habilitar redefinição de progresso de módulo para esta conta |
| `multiItemCartEnabled` | booleano | Ambas | Se ativado, o aluno pode adicionar vários itens ao carrinho e comprá-los juntos |
| `multienrollmentEnabled` | booleano | Ambas | Se várias inscrições estiverem habilitadas para a conta |
| `name` | cadeia de caracteres | Ambas | Nome da conta da Adobe Learning Manager |
| `pageSetting` | cadeia de caracteres | Ambas | Configuração de página para o tipo de exibição |
| `personalizedPathEnabled` | booleano | Aluno | Se ativadas, os alunos podem criar e gerenciar caminhos de aprendizado personalizados |
| `recommendationAccountType` | cadeia de caracteres | Ambas | Tipo de conta de recomendação (Geral, CPE, LMS) |
| `reportingUserIdPreference` | cadeia de caracteres | Ambas | Define a preferência de relatório para identificadores de usuário no nível da conta — especificando se usará user\_id, user\_uuid ou user\_email ao fazer a chamada de API de relatório do LMS |
| `shouldPreReqConsiderPassStatus` | booleano | Ambas | Se os critérios de conclusão devem considerar o status aprovado |
| `showComplianceLabel` | booleano | Ambas | Mostrar ou não o rótulo de conformidade |
| `showEffectiveness` | booleano | Ambas | Mostra a eficácia dos objetos de aprendizado |
| `showLoRatingInPlayer` | booleano | Ambas | Se a classificação baixa precisar ser mostrada no reprodutor |
| `showRating` | booleano | Ambas | Se as classificações do LO estão habilitadas |
| `socialPostApprovalType` | cadeia de caracteres | Ambas | Tipo de aprovação de curadoria de conteúdo de publicação para redes sociais viz. AUTO,MANUAL,NENHUM |
| `subdomain` | cadeia de caracteres | Ambas | Subdomínio desta conta |
| `themeData` | cadeia de caracteres | Ambas | Dados de URL de tema usados por esta conta |
| `timeZoneCode` | cadeia de caracteres | Ambas | Código de fuso horário padrão para esta conta |
| `viewType` | cadeia de caracteres | Ambas | tipos de exibição do aluno |
| `accountTerminologies` | matriz | Ambas | Matriz de objetos accountTerminology: terminologias usadas em uma conta do usuário |
| `contentLocales` | matriz | Ambas | Matriz de objetos localizationMetadata: localidades de conteúdo com suporte para esta conta |
| `extensions` | matriz | Ambas | \[enforced] Matriz de objetos nativeExtension: extensões nativas configuradas |
| `filterPanelSetting` | objeto | Ambas | objeto filterPanelSetting: configurações para o painel de filtro |
| `gamificationLevels` | matriz | Ambas | Matriz de objetos gamificationLevel: níveis de gamificação para esta conta |
| `learnerHelpLinks` | matriz | Ambas | Matriz de objetos helpLink: links de ajuda da conta |
| `prlCriteria` | objeto | Ambas | objeto prlCriteria: se os critérios de PRL estão ativados na conta |
| `templateResources` | objeto | Ambas | Objeto \[imposto] templateResources: campo de injeções personalizado para o aluno definido pelo administrador para o modelo |
| `timeZones` | matriz | Ambas | Matriz de objetos de fuso horário: fusos horários com suporte para esta conta |
| `uiLocales` | matriz | Ambas | Matriz de objetos localizationMetadata: localidades de interface do usuário com suporte para esta conta |

### Sessão de calendário (`userCalendar`)

| Atributo | Tipo | Disponível para | Descrição |
| --- | --- | --- | --- |
| `course` | cadeia de caracteres | Aluno | \[DEPRECATED] Nome do curso da sessão. Usar `courseName` |
| `courseInstanceName` | cadeia de caracteres | Aluno | Nome da instância do curso da sessão |
| `courseName` | cadeia de caracteres | Aluno | Nome do curso da sessão |
| `courseType` | cadeia de caracteres | Aluno | Tipo do curso: ONLINE, F2F, MISTO, VC ou ATIVIDADE |
| `dateEnd` | cadeia de caracteres | Aluno | Data final agendada da sessão. A data está no formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `dateStart` | cadeia de caracteres | Aluno | Data de início agendada da sessão. A data está no formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `enrolled` | booleano | Aluno | Se o aluno está inscrito no curso que contém a sessão |
| `enrolledToCourseInstance` | booleano | Aluno | Se o aluno está inscrito na instância do curso que contém a sessão |
| `instructorNames` | matriz | Aluno | Nomes dos professores da sessão. Aplicável somente a sessões de aula virtual. Os professores podem ser externos ao Adobe Learning Manager |
| `location` | cadeia de caracteres | Aluno | Local da sessão. O nome da sala quando o gerenciamento de sala está disponível para a conta |
| `month` | número inteiro | Aluno | O mês do calendário em que a sessão cai |
| `quarter` | número inteiro | Aluno | O trimestre, com base na data de início financeira definida nas configurações de administrador da conta |
| `sessionName` | cadeia de caracteres | Aluno | Nome da sessão |

| Relacionamento | Destino / descrição |
| --- | --- |
| `containerLO` | learningObject: um objeto de aprendizagem que contém outro objeto de aprendizagem |
| `course` | learningObject: o curso da sessão |
| `instructors` | usuário: os professores da sessão |
| `room` | sala: a sala da sessão. Preenchido quando o gerenciamento de salas estiver ativado para a conta |

### Configuração de usuário (`userSetting`)

| Atributo | Tipo | Disponível para | Descrição |
| --- | --- | --- | --- |
| `type` | cadeia de caracteres | Aluno | O grupo de configurações. `dnd` é o único grupo que as operações retornam |
| `dndSetting.blockDirectEmail` | booleano | Aluno | `true` bloqueia emails diretos e `false` os desbloqueia |
| `dndSetting.blockDirectReportsEmail` | booleano | Aluno | `true` bloqueia emails de relatório direto e `false` os desbloqueia |
| `dndSetting.blockEscalationEmailToMgr` | booleano | Aluno | `true` bloqueia emails de escalonamento e `false` os desbloqueia |
| `dndSetting.blockSkipLevelReportsEmail` | booleano | Aluno | `true` bloqueia emails de relatório de nível ignorado e `false` os desbloqueia |

O recurso `id` é a ID de usuário do aluno seguida por `_setting`. Não tem relações.

### Nível de recurso (`learningObjectResourceGrade`)

| Atributo | Tipo | Disponível para | Descrição |
| --- | --- | --- | --- |
| `completed` | booleano | Aluno | Se a classificação foi concluída para o recurso do objeto de aprendizado |
| `dateCompleted` | cadeia de caracteres | Aluno | Data na qual a inscrição de recurso foi concluída. A data está no formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `dateStarted` | cadeia de caracteres | Aluno | Data inicial da inscrição do recurso. A data está no formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `dateSuccess` | cadeia de caracteres | Aluno | Data de êxito da inscrição de recurso. A data está no formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `duration` | número | Aluno | Tempo em segundos gasto no recurso |
| `hasPassed` | booleano | Aluno | Se a inscrição do recurso foi aprovada |
| `highestScore` | número | Aluno | Pontuação mais alta obtida na inscrição de recurso |
| `maxScore` | número | Aluno | Pontuação máxima que pode ser obtida na inscrição de recurso |
| `progressPercent` | número inteiro | Aluno | Porcentagem de progresso da inscrição de recurso |
| `score` | número | Aluno | Pontuação obtida na inscrição de recurso |

| Relacionamento | Destino / descrição |
| --- | --- |
| `loResource` | learningObjectResource: o recurso (módulo) de objeto de aprendizado do nível |

### Notas de interpretação que substituem pressupostos inseguros

- Um aluno que lê o perfil de outra pessoa não pode receber campos pessoais, como e-mail, ID exclusiva, funções, campos personalizados, perfil ou gerente. As informações disponíveis dependem do chamador e da exibição de perfil permitida. Leia os campos e relacionamentos retornados; solicitar informações relacionadas não autoriza a divulgação pública.
- A chave do campo ativo no modelo de usuário público é **campos**. Enviar `fields`, não `activeFields`, em uma carga JSON. `fields` e `metadata` são estruturas distintas e podem ser controladas por conta.
- GET /user não tem ID de caminho e resolve o chamador. Uma ID de caminho em GET /users/{id} não seleciona “usuário atual” a menos que seja realmente a ID do chamador.
- Os valores do estado de inscrição são publicados em maiúsculas, por exemplo, ENROLLED, STARTED, COMPLETED, WAITING, PENDING\_APPROVAL e EXPIRED. Eles não são o vocabulário de filtro de pesquisa do aluno em minúsculas.
- A inscrição **lastAccessDate** significa a última data até a qual o conteúdo do curso pode ser acessado, não o carimbo de data/hora da exibição de conteúdo mais recente. Não o redefina como “último logon” ou “última atividade”.
- progressPercent, score, hasPassed, state, completed dates e campos de inscrição legíveis semelhantes não oferecem suporte para gravações arbitrárias por meio do PATCH de inscrição documentado aqui.
- userBadge.assertionUrl é uma asserção JSON, não uma imagem de medalha feita bake ou PDF. Leia modelType e a relação do modelo vinculado em vez de dividir a ID de userBadge. Campos de expiração/afirmação podem estar ausentes.
- Os registros de juros de habilidade não podem ter nenhum userSkill obtido. pointsEarned em um userSkill não é o saldo de gamificação geral do usuário; são os créditos obtidos pela habilidade. userSkill.dateAchieve pode estar ausente quando um registro de interesse/progresso não se tornou uma habilidade obtida.
- As mensagens de notificação podem conter espaços reservados indexados (#idX, #typeX, #nameX) ligados a modelIds/modelTypes/modelNames. Preserve a correspondência e escape do texto/links renderizados; não renderize o texto de notificação não confiável como HTML executável.
- Um recurso de conta retornado durante a descoberta são metadados de conta, não prova de um logon novo, função de usuário, consentimento ou acesso a cada registro de usuário. Trate as associações de conta como confidenciais e verifique o contexto real da conta autenticada posteriormente.
- Algumas descrições publicadas são genéricas. Use o contexto de recurso para interpretar um campo em vez de depender de um único substantivo em sua descrição.
- Os campos marcados como \[imposto] na referência são deixados de fora da resposta, a menos que você os solicite com o parâmetro de consulta `enforcedFields`, por exemplo `enforcedFields[learningObjectInstanceEnrollment]=progressPercent` (uma lista separada por vírgulas de nomes de campos para um tipo de recurso). Alguns campos marcados ainda são retornados sem serem solicitados, portanto, trate-os como opcionais. Eles também podem ser indisponíveis, dependentes de recursos ou apenas vinculados, em vez de recursos totalmente incluídos. Nenhum analisador deve assumir que todos os recursos relacionados estão preenchidos em cada resposta.
- A tabela do modelo externalGamificationPoint não altera o **corpo de solicitação simples** do ponto de extremidade; não o quebre apenas porque a lista de campos renderiza um modelo de recurso.

## Ponto de Extremidade 1

**GET /usuário**

Leia o perfil de usuário do chamador autenticado. Esta é a chamada de bootstrap preferencial para determinar a relação real de ID de usuário/conta associada ao token atual.

| Contexto | Permissões | Taxa anunciada |
| --- | --- | --- |
| Aluno | aluno:read | 15 rpm |
| Administrador | administrador:read | Não publicado |

### Parâmetros

| Parâmetro | Localização / tipo | Obrigatório/padrão | Disponível para | Significado/valores permitidos |
| --- | --- | --- | --- | --- |
| `include` | consulta / string | Opcional | Ambas | Recursos relacionados para retornar com o usuário, como `manager` e `account` |

### Comportamento e dependências

Não há ID de destino ou seletor de consulta userId. Ambas as funções podem solicitar relacionamentos de usuário suportados, como gerente e conta. O mesmo ser humano pode ter IDs de usuário ou contextos de conta diferentes nas contas; não identifique o chamador apenas por um email fornecido pelo navegador.

**Êxito:** um recurso de usuário em dados, mais os recursos incluídos quando solicitado e disponível. Use essa identidade retornada para chamadas subsequentes de aluno próprio. Não iguale a manutenção de uma função de administrador no conjunto de funções retornado à solicitação atual que tem uma permissão OAuth administrativa.

**Falhas/avisos:** token/escopo efetivo inválido, inclusão inválida/profunda, contexto regional/de conta incorreto, registros relacionados indisponíveis. Mantenha dados de autoperfil privados; alterações de perfil/função em cache precisam de revalidação apropriada para o aplicativo.

### Resolver um erro de solicitação

1. Verifique o status/mensagem da resposta e siga as etapas correspondentes em [Solucionar erros](#troubleshoot-errors). Confirme as permissões de ponto de extremidade e o exemplo de solicitação antes de tentar novamente.
2. Peça ao administrador de integração para confirmar as permissões do aplicativo e ao administrador para confirmar o usuário e a conta conectados.
3. Nenhuma alteração de conteúdo do Autor é necessária para um erro de autoperfil ou token.

### Exemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/user?include=manager,account
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Ponto de Extremidade 2

**GET /userGroups/{userGroupId}/users**

Recuperar membros de um grupo de usuários válido. Essa direção do relacionamento é somente de administrador; é diferente de perguntar a quais grupos um aluno pertence.

| Contexto | Permissões | Taxa anunciada |
| --- | --- | --- |
| Aluno | Sem suporte | Não se aplica |
| Administrador | administrador:read | Não publicado |

### Parâmetros

| Parâmetro | Localização / tipo | Obrigatório/padrão | Disponível para | Significado/valores permitidos |
| --- | --- | --- | --- | --- |
| `include` | consulta / string | Opcional | Administrador | Recursos relacionados para retornar com cada usuário, como `manager` |
| `userGroupId` | caminho / string | Obrigatório | Administrador | A ID do grupo de usuários cujos usuários devem ser recuperados |
| `page[offset]` | consulta / inteiro | Opcional; `0` | Administrador | Índice inicial dos registros a serem exibidos na página |
| `page[limit]` | consulta / inteiro | Opcional; `10` | Administrador | Número máximo de registros a serem exibidos por página. A referência de API indica um máximo de 10; até 100 podem ser aceitos quando `include` não for usado |
| `sort` | consulta / string | Opcional; `"id"` | Administrador | Tipo de classificação a ser aplicada aos resultados. Permitido: `id`, `-id` |

### Comportamento e dependências

- userGroupId deve identificar um grupo válido na conta autorizada. A API rejeita um grupo inválido com BAD\_REQUEST e “userGroupId inválido”.
- A paginação de deslocamento foi publicada. A classificação padrão é id; use id ou -id. As classificações de nome herdadas podem ser rejeitadas quando a compatibilidade de conta não está habilitada.
- As solicitações de inclusão usam os relacionamentos do modelo de usuário, não um relacionamento fictício de usuários nesta lista de usuários.
- Populações estáticas/personalizadas, derivadas de regras e de perfis externos podem afetar a associação. Uma leitura de grupo bem-sucedida não é uma atribuição de inscrição e não altera o compartilhamento de catálogo.

**Êxito:** uma lista de recursos do usuário. **Falhas típicas:** função do aluno, ID de grupo ausente/inválida, valores de página incorretos, erros de inclusão, classificação obsoleta/inválida. Nenhum cursor foi publicado para este ponto de extremidade.

### Resolver um erro de solicitação

1. Verifique o status/mensagem da resposta e siga as etapas correspondentes em [Solucionar erros](#troubleshoot-errors). Confirme as permissões de ponto de extremidade e o exemplo de solicitação antes de tentar novamente.
2. Peça ao administrador para confirmar o grupo e seus membros na interface do administrador. Use a ID de grupo retornada para essa conta.
3. Nenhuma alteração de autor é necessária para erros de identidade de grupo, associação ou paginação.

### Exemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups/210/users?page[offset]=0&page[limit]=10&sort=id&include=manager
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Ponto de Extremidade 3

**GET /users**

Liste os usuários da conta no contexto de diretório/gamificação permitido do chamador efetivo. Uma resposta do aluno não é uma exportação completa do diretório administrativo.

| Contexto | Permissões | Taxa anunciada |
| --- | --- | --- |
| Aluno | aluno:read | 15 rpm |
| Administrador | administrador:read | 500 rph |

### Parâmetros

| Parâmetro | Localização / tipo | Obrigatório/padrão | Disponível para | Significado/valores permitidos |
| --- | --- | --- | --- | --- |
| `include` | consulta / string | Opcional | Ambas | Recursos relacionados para retornar com cada usuário, como `manager` e `account` |
| `page[offset]` | consulta / inteiro | Opcional; `0` | Ambas | Índice inicial dos registros a serem exibidos na página. Sujeito a um limite de compensação (ver abaixo) |
| `page[limit]` | consulta / inteiro | Opcional; `10` | Ambas | Número máximo de registros a serem exibidos por página. A referência de API indica um máximo de 10; até 100 podem ser aceitos quando `include` não for usado |
| `page[cursor]` | consulta / string | Opcional | Ambas | Cursor retornado pela página anterior. Usado por administradores com `sort=id` ou `sort=-id` |
| `sort` | consulta / string | Opcional; `"id"` | Ambas | Tipo de classificação a ser aplicada aos resultados. Permitido: `id`, `-id` |
| `filter` | consulta / string | Opcional | Ambas | Escolha `gamification` para buscar 10 usuários ao redor do usuário especificado por `userId`. Escolha `gamificationAll` para buscar todos os usuários no escopo do aluno atual. Permitido: `gamification`, `gamificationAll` |
| `userId` | consulta / string | Opcional | Ambas | A ID do usuário ao redor do qual recuperar os usuários vinculados com gamificação, sujeita a permissões. Este campo funciona apenas se `gamification` estiver selecionado no parâmetro `filter` |
| `ids` | consulta/array | Opcional | Ambos (IDs de usuário); Admin (`email:` e `uuid:` formulários) | Identificadores de usuário separados por vírgula. Um aluno ou administrador pode enviar IDs de usuário. No contexto do administrador, cada valor também pode ser `email:<email address>` (por exemplo, `email:jordan.lee@example.com`) ou `uuid:<user unique ID>` (por exemplo, `uuid:emp102029`), e valores de formulários diferentes podem ser misturados em uma solicitação. Um token de aluno não pode usar os formulários `email:` ou `uuid:`. Os valores `uuid:` são usados somente quando a conta está habilitada para UUIDs. Em uma conta que não esteja, os valores `uuid:` são removidos da pesquisa e a resposta inclui um aviso com o título `Failed to load some resources` em suas informações `meta`; eles não são relatados como IDs inválidas. `filter` e `userId` não podem ser usados com este campo. `page[offset]` e `page[limit]` não são respeitados quando este campo é fornecido. Máximo de 10 valores |

### Regras de filtro e visibilidade

| Formulário de consulta | Significado / restrição |
| --- | --- |
| Nenhum filtro | Listagem comum de usuários visíveis na conta/função atual |
| filter=gamificação | Vizinhança/contexto de gamificação ao redor de um usuário; o conjunto/ordem/paginação retornado não é um subconjunto de diretório genérico |
| filter=gamificationAll | Somente contexto do aluno, apesar de aparecer na lista de campos do administrador |
| userId=`<id>` | Permitido somente com um filtro de gamificação; não é um seletor comum de “pesquisar um usuário” |
| ids=\&lt;até 10 valores> | Pesquisa direta de lote por ID de usuário; os administradores também podem usar `email:<email>` ou `uuid:<unique ID>` (o formulário `uuid:` precisa de uma conta habilitada para UUID). Não pode ser combinado com userId ou filtro na API |
| filter=gamificationAll plus userId | Rejeitado |

Para os alunos, a API considera se a descoberta de diretório está disponível por meio da gamificação/capacidade social e da população de usuários do aluno. A visibilidade de usuários externos pode ser limitada pelo perfil de inscrição. Não simplifique isso para “o aluno pode ler todos” ou “o aluno só pode ver a si mesmo”. Uma lista vazia bem-sucedida pode ser um resultado de visibilidade intencional, não um token incorreto. A exceção de visibilidade de autor/professor se aplica a `GET /users/{id}`, não a esta lista.

Quando outro perfil de usuário está visível para um aluno, os campos confidenciais ainda podem ser removidos. As configurações de confidencialidade e escopo da gamificação podem alterar ainda mais a população visível do quadro de classificação. Não inferir usuários confidenciais das diferenças de contagem nem republicar uma lista com escopo como um quadro de classificação público global.

### Paginação, classificação e respostas

- Página **Alunos** somente com deslocamento; não é usado um cursor para alunos.
- **Administradores** podem usar a página com um cursor somente quando `sort` for `id` ou `-id` e `ids` não for fornecido. Caso contrário, use offset.
- **Limite de deslocamento:** o deslocamento máximo padrão é 500, e uma conta pode ter um valor diferente. Um deslocamento maior retorna `BAD_REQUEST` com a mensagem “O valor de deslocamento de página com suporte é N”. A verificação também se aplica quando `ids` é fornecido.
- **Classificação:** os valores de classificação atuais são `id` e `-id`. `name` e `-name` são rejeitados, a menos que a classificação de nome herdado esteja habilitada para a conta.
- Os caminhos de gamificação podem ter sua própria ordenação baseada em pontos, e combinações de deslocamento/filtro não suportadas podem aparecer como avisos de metadados em vez de uma resposta limpa somente de recursos.

**Êxito:** matriz de dados de usuário, recursos incluídos opcionais e links/meta. Compare as IDs retornadas com as IDs solicitadas; as IDs diretas não dispensam as verificações de privacidade. **Falhas:** IDs mais userId/filter, gamificationAll em admin, userId sem filtro, contagem excessiva de deslocamentos/limites/IDs, classificação/inclusão inválida, função insuficiente ou usuários indisponíveis.

### Resolver um erro de solicitação

1. Verifique o status/mensagem da resposta e siga as etapas correspondentes em [Solucionar erros](#troubleshoot-errors). Confirme as permissões de ponto de extremidade e o exemplo de solicitação antes de tentar novamente.
2. Peça ao administrador para confirmar a população de usuários, o perfil externo, quando aplicável, e as configurações de gamificação/visibilidade social.
3. Para um perfil do autor do curso, confirme se o curso relacionado está disponível para o aluno; não exponha campos ocultos pares.

### Exemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/users?page[limit]=10&sort=id&include=manager
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users?filter=gamificationAll&page[limit]=10
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users?ids=48213,48214
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Procurar um usuário por ID exclusiva (o `:` está codificado como `%3A`):

```http
GET https://learningmanager.adobe.com/primeapi/v2/users?page[offset]=0&page[limit]=10&sort=id&ids=uuid%3Aemp102029
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Procure dois usuários por endereço de email (os valores são separados por uma vírgula, codificados como `%2C`, e `@` é codificado como `%40`):

```http
GET https://learningmanager.adobe.com/primeapi/v2/users?page[offset]=0&page[limit]=10&sort=id&ids=email%3Ajordan.lee%40example.com%2Cemail%3Acasey.chen%40example.com
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Procure usuários com uma combinação de ID de usuário, endereço de email e ID exclusiva em uma solicitação:

```http
GET https://learningmanager.adobe.com/primeapi/v2/users?page[offset]=0&page[limit]=10&sort=id&ids=48213%2Cemail%3Acasey.chen%40example.com%2Cuuid%3Aemp102029
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Ponto de Extremidade 4

**POST /usuários**

Crie um usuário interno. Esta é uma gravação de provisionamento administrativo, não um autorregistro anônimo, importação de CSV em massa ou registro de perfil externo.

| Contexto | Permissões | Taxa anunciada |
| --- | --- | --- |
| Aluno | Sem suporte | Não se aplica |
| Administrador | administrador:write | Não publicado |

### Parâmetros

Nenhum parâmetro de caminho ou consulta; envie o corpo JSON abaixo.

### Campos de carga obrigatórios e opcionais

| Localização | Requisito | Significado |
| --- | --- | --- |
| dados | Objeto necessário | wrapper JSON:API-style |
| data.type | Obrigatório; usuário | Seleciona o modelo do usuário |
| data.id | Deve estar ausente | A API atribui a ID do usuário; preenchê-la previamente é rejeitado |
| data.attributes.email | Obrigatório | Email de usuário válido e exclusivo; a política de identidade e os usuários existentes podem causar colisões. Sempre envie: um email em branco é rejeitado com a mensagem “O email do usuário é inválido”. |
| data.attributes.name | Obrigatório | Nome para exibição do usuário |
| data.attributes.userType | Obrigatório; **INTERNO** (maiúsculo) | EXTERNAL foi rejeitado. Um valor em outra letra maiúscula, como `Internal`, também é rejeitado com HTTP 400 e a mensagem “UserType deve ser apenas INTERNAL”. As respostas retornam `Internal` |
| data.attributes.state | Omitir para ATIVE padrão ou fornecer ATIVE | Novos usuários estão restritos a ATIVO por esta API |
| Perfil/campos/metadados compatíveis e relacionamento do gerente | Dependente de conta/fluxo de trabalho | Campos ativos obrigatórios adicionais, política de identificador, validade do gerente e propriedade do sistema responsável por esses detalhes ainda se aplicam |

A referência da API base publicada chama a atenção para três atributos obrigatórios: email, nome, userType. Não descreva esse mínimo como uma garantia de que cada conta aceitará um usuário sem seus campos ativos/identificador exclusivo ou política de conector necessários. O fluxo de trabalho de integração/registro/e-mail de boas-vindas da interface não é idêntico à validação base da API; o sucesso da criação por si só não é prova de que a pessoa concluiu a autenticação, a verificação de email ou todas as etapas de registro.

**Êxito:** a API retorna um recurso de usuário (normalmente HTTP 200 aqui, não um 201 universal assumido). Manter a ID retornada. Não suponha que uma solicitação atribua automaticamente funções de administrador arbitrárias ou inscreva o usuário no conteúdo.

**Problemas comuns:** valores necessários ausentes, um email inválido, um email existente ou uma ID exclusiva, `EXTERNAL` em vez de `INTERNAL`, uma ID fornecida pelo chamador ou valores de perfil sem suporte. Um email duplicado, uma ID exclusiva duplicada ou caracteres inválidos em campos ativos retornam HTTP 400 `ERROR_GENERIC` com a mesma mensagem: “A ID de Email ou UUID já existe ou caracteres inválidos em campos ativos.”; portanto, verifique cada uma dessas causas. Peça ao administrador para confirmar o perfil desejado e os campos obrigatórios. Os conflitos de identidade retornam HTTP 400, não HTTP 409.

**Segurança de repetição:** esta não é uma solicitação de criação ou atualização documentada que possa ser repetida com segurança. As funções são anexadas em uma segunda etapa após a criação do usuário, para que uma solicitação que falha tarde possa deixar um usuário que existe sem as funções desejadas. Após um tempo limite ou uma falha tardia, resolva se o usuário já existe por meio de um fluxo de trabalho de pesquisa/exportação autorizado e com suporte antes de emitir outra criação. Não use o ponto de extremidade de descoberta de conta como um substituto para a autorização do usuário ou a lógica completa de resolução de duplicatas.

### Resolver um erro de solicitação

1. Verifique o status/mensagem da resposta e siga as etapas correspondentes em [Solucionar erros](#troubleshoot-errors). Confirme as permissões de ponto de extremidade e o exemplo de solicitação antes de tentar novamente.
2. Peça ao administrador para verificar Usuários > Email interno, existente/ID exclusiva, campos ativos necessários e o proprietário do perfil.
3. Nenhuma alteração de conteúdo do Autor é necessária. Confirme se o usuário já foi criado antes de tentar novamente.

### Exemplos

#### Criar um usuário de teste interno

**Antes de testar:** selecione **Administrador** e autorize com `admin:write`. Substitua o email de amostra por um endereço de email exclusivo controlado por você. Se o **Administrador > Usuários** exigir campos ativos, um identificador exclusivo ou um gerente, use os valores da conta. Não adicione uma ID de usuário ao corpo.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Amostra do corpo da solicitação (JSON)**

```json
{
  "data": {
    "type": "user",
    "attributes": {
      "email": "jordan.lee@example.com",
      "name": "Jordan Lee",
      "userType": "INTERNAL"
    }
  }
}
```

**Verifique o resultado:** verifique a resposta para a nova ID de usuário. Use-o para testes posteriores.

## Ponto de Extremidade 5

**GET /users/{email}/accounts**

Descubra contas do ALM associadas a um endereço de email. Esta é uma descoberta de metadados de seleção de conta, não um logon de usuário, uma operação de criação de conta ou uma pesquisa de usuário administrativo.

| Contexto | Permissões | Taxa anunciada |
| --- | --- | --- |
| Aluno | Nenhum escopo específico de função (a referência da API indica que nenhuma verificação de autenticação é necessária) | 15 rpm |
| Administrador | Nenhum escopo específico de função (a referência da API indica que nenhuma verificação de autenticação é necessária) | Não publicado |

### Parâmetros

| Parâmetro | Localização / tipo | Obrigatório/padrão | Disponível para | Significado/valores permitidos |
| --- | --- | --- | --- | --- |
| `email` | caminho / string | Obrigatório | Ambas | Email do usuário para o qual as contas estão sendo solicitadas |
| `onlyActive` | query / booleano | Opcional; `true` | Ambas | Somente contas ativas |
| `socialEnabledAccounts` | query / booleano | Opcional; `false` | Ambas | Contas habilitadas para redes sociais |

### Limite de autenticação e privacidade

A referência de API declara que essa operação não requer uma verificação de autenticação e não declara nenhum escopo. Mesmo assim, aplique seu próprio gateway e controles de rede e use a pesquisa de conta apenas como parte do fluxo de trabalho de seleção de conta compatível para o seu aplicativo. O exemplo abaixo é enviado sem um cabeçalho Authorization; adicione um somente se o gateway exigir. Uma associação de conta retornada não é um logon ou permissão para ler o perfil dessa pessoa. Protect a pesquisa da enumeração de email.

Codifique o email como um segmento de caminho: codifique `+` como `%2B` e `@` como `%40` e mantenha outros caracteres válidos. `onlyActive` padrões true; `socialEnabledAccounts` padrões false. Os filtros selecionam associações/recursos de contas retornados, não se o endereço de email consentiu na divulgação de dados.

**Êxito:** uma lista de recursos de conta. Uma pessoa pode ter várias associações; não escolha a primeira conta ou assuma o mesmo ID de usuário em todas as contas. Restabeleça o contexto de usuário/conta autenticado após a seleção por meio do fluxo de logon/OAuth suportado.

**Falhas/avisos:** email malformado ou codificado incorretamente, valores de solicitação sem suporte, restrições de gateway, back-end indisponível e resultados de associação vazios. Não assuma uma garantia de existência de email ou do 404. Protect contra enumeração de conta/email, evite registrar desnecessariamente URLs portadores de email e divulgue apenas as informações mínimas de seleção de conta.

Conclua o fluxo de entrada com suporte antes de solicitar informações específicas do usuário.

### Resolver um erro de solicitação

1. Verifique o status/mensagem da resposta e siga as etapas correspondentes em [Solucionar erros](#troubleshoot-errors). Confirme as permissões de ponto de extremidade e o exemplo de solicitação antes de tentar novamente.
2. Peça ao administrador para confirmar a associação de conta e o email desejados e use o fluxo de trabalho de seleção de conta/logon compatível.
3. Nenhuma alteração de autor é necessária. Uma associação de conta não estabelece um usuário conectado.

### Exemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/jordan.lee%2Btraining%40example.com/accounts?onlyActive=true&socialEnabledAccounts=false
Accept: application/vnd.api+json;charset=UTF-8
```

## Ponto de Extremidade 6

**DELETE /users/{id}**

Exclua o usuário do ALM identificado por meio da operação do ciclo de vida administrativo. Trate-a como uma alteração destrutiva de usuário da conta com implicações de registro, relatório e identidade downstream.

| Contexto | Permissões | Taxa anunciada |
| --- | --- | --- |
| Aluno | Sem suporte | Não se aplica |
| Administrador | administrador:write | Não publicado |

### Parâmetros

| Parâmetro | Localização / tipo | Obrigatório/padrão | Disponível para | Significado/valores permitidos |
| --- | --- | --- | --- | --- |
| `id` | caminho / string | Obrigatório | Administrador | A ID do usuário a ser excluído, sujeita a permissões |

### Comportamento e salvaguardas

- Defina o destino da ID retornada pelo ALM na conta correta; não mapeie um e-mail para uma ID de conta cruzada arbitrária armazenada em cache.
- Não há corpo JSON ou sinalizador de modo de exclusão/limpeza publicado aqui.
- Uma exclusão de usuário bem-sucedida retorna **HTTP 204 Sem Conteúdo**. Aceite o status bem-sucedido sem tentar analisar um corpo vazio como JSON.
- A exclusão é uma exclusão reversível. Um usuário excluído não pode mais ser atualizado ou inscrito por meio da API.
- Este ponto de extremidade **não é uma limpeza de privacidade irreversível documentada**, não é uma exclusão do Adobe ID da pessoa e não é prova de que todos os dados históricos de aprendizado/relatório desaparecem. A remoção é uma etapa separada do administrador; use o fluxo de trabalho de retenção e remoção suportado, quando necessário.
- Coordene com o proprietário da identidade/RH/conector upstream para que uma sincronização posterior não recrie ou altere inesperadamente o usuário da conta excluída. Confirmar os requisitos de retenção e auditoria antes da execução.

**Problemas comuns:** permissões incorretas, uma política de conta que impede a ação, um usuário que tem a função Gerente (rejeitado com `INCORRECT_FIELD_VALUE` “O gerente não pode ser excluído”) ou um usuário desconhecido (HTTP 400 “O usuário não pôde ser encontrado.”). Os dois últimos não são temporários, portanto, não os repita sem alterações. Se o resultado de uma solicitação for incerto, peça ao administrador para verificar o status atual do usuário antes de tentar novamente. Usar o processo administrativo de retenção/eliminação compatível para requisitos de eliminação permanente.

### Resolver um erro de solicitação

1. Verifique o status/mensagem da resposta e siga as etapas correspondentes em [Solucionar erros](#troubleshoot-errors). Confirme as permissões de ponto de extremidade e o exemplo de solicitação antes de tentar novamente.
2. Peça ao administrador para confirmar a pessoa correta em Usuários e coordenar a remoção pretendida com qualquer sistema de identidade conectado.
3. Nenhuma alteração de conteúdo do Autor é necessária. A exclusão do usuário é separada da remoção irreversível.

### Exemplos

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/users/48213
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Ponto de Extremidade 7

**GET /users/{id}**

Ler um usuário específico por ID. Apesar do resumo genérico referindo-se ao “usuário atual”, o caminho identifica um destino explícito; GET /user é a operação de autoperfil inequívoca.

| Contexto | Permissões | Taxa anunciada |
| --- | --- | --- |
| Aluno | aluno:read | 15 rpm |
| Administrador | administrador:read | 500 rph |

### Parâmetros

| Parâmetro | Localização / tipo | Obrigatório/padrão | Disponível para | Significado/valores permitidos |
| --- | --- | --- | --- | --- |
| `include` | consulta / string | Opcional | Ambas | Recursos relacionados para retornar com o usuário, como `manager` e `account` |
| `id` | caminho / string | Obrigatório | Ambas | A ID do usuário cujos dados estão sendo solicitados, sujeita a permissões |

### Visibilidade da função e do campo

As leituras do administrador operam na conta autorizada. As leituras do aluno de outro usuário são restritas pelas regras de descoberta do usuário/visibilidade ponto a ponto, incluindo autor/professor relevante, população interna/externa e lógica de perfil de inscrição. Uma ID conhecida não concede acesso.

Quando uma função não administrativa lê o perfil de outro usuário, estes campos são removidos: `email`, `userUniqueId`, `timeZoneCode`, `uiLocale`, `contentLocale`, `userType`, `roles`, `fields`, `metadata`, `profile`, `lastLoginDate` e `manager`. A relação `account` não foi removida. O mesmo modelo de usuário geral aparece nas duas exibições de função da referência da API, portanto, não considere que esses campos estejam presentes apenas porque o próprio recurso do usuário está visível.

**Êxito:** um recurso de usuário em dados e recursos incluídos permitidos. **Falhas/avisos:** conta/região incorreta, usuário indisponível ou invisível, inclusões inválidas, escopo sem suporte e dados relacionados parcialmente indisponíveis. Recursos ausentes/invisíveis podem ser reportados com HTTP 400 em vez de um uniforme 404; use o corpo e o status do erro real.

Não use campos de inclusão ou selecionados como uma maneira de ignorar a privacidade de mesmo nível. As chaves de cache devem incluir o contexto autenticado, não apenas a ID de usuário de destino.

### Resolver um erro de solicitação

1. Verifique o status/mensagem da resposta e siga as etapas correspondentes em [Solucionar erros](#troubleshoot-errors). Confirme as permissões de ponto de extremidade e o exemplo de solicitação antes de tentar novamente.
2. Peça ao administrador para confirmar o perfil de destino e a visibilidade pretendida. As leituras do aluno de um colega podem omitir campos pessoais.
3. Normalmente, não é necessário fazer alterações no conteúdo do autor. Use as informações de perfil permitidas.

### Exemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213?include=manager,account
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Ponto de Extremidade 8

**PATCH /users/{id}**

Modifique um usuário existente com permissões de campo específicas da função. A carga é um recurso de usuário JSON:API-style, não um objeto simples e não uma matriz de operação de Patch JSON.

| Contexto | Permissões | Taxa anunciada |
| --- | --- | --- |
| Aluno | aluno:write | 10 rpm |
| Administrador | administrador:write | Não publicado |

### Parâmetros

| Parâmetro | Localização / tipo | Obrigatório/padrão | Disponível para | Significado/valores permitidos |
| --- | --- | --- | --- | --- |
| `id` | caminho / string | Obrigatório | Ambas | A ID do usuário a ser modificado, sujeita a permissões |

### Carga útil necessária e verificações de identidade

| Campo | Regra |
| --- | --- |
| data.type | usuário |
| data.id | Obrigatório; deve ser exatamente igual à ID do caminho |
| data.attributes | Somente as alterações aceitas pretendidas |
| attributes.email, quando não estiver vazio | Deve ser aprovado na validação de e-mail; a capacidade de edição do aluno ainda é restrita |
| relationship.manager, se autorizado/suportado | Um identificador de recursos do usuário, não um nome de exibição do gerente |

**`state`nunca é aplicado por esta operação.** Um valor `state` no corpo é ignorado para ambas as funções; portanto, o PATCH não pode ativar, suspender ou desativar um usuário. A única proteção é que um usuário excluído não pode ser atualizado (HTTP 400 `OBJECT_DOESNT_EXIST` “Usuário excluído não pode ser atualizado.”). Não use PATCH para alterações de ciclo de vida.

### Aluno versus campos editáveis pelo administrador

O PATCH de administrador **não é um superconjunto** do PATCH de aluno. Cada função pode alterar um conjunto diferente de campos.

| Contexto | Comportamento |
| --- | --- |
| A ID do caminho do aluno não é própria | Rejeitado com HTTP 401 `UNAUTHORIZED_ACCESS`, “O usuário conectado não é o mesmo que o usuário solicitado!” |
| Preferências básicas do aluno | Os alunos podem atualizar bio, uiLocale, contentLocale, timeZoneCode, enrollOnClick e preferredResolution em seus próprios perfis |
| Campos/metadados do aluno | Comportamento de autoatualização condicional com suporte da conta; pode ser processado de forma assíncrona. Não prometer que cada campo ativo é editável pelo aluno |
| Nome do aluno/e-mail/funções/gerente/estado e outros campos lidos | O exemplo amplo na referência da API não é uma lista de campos aprovados; não prometa que eles são editáveis por meio do PATCH do aluno |
| Administrador | Pode definir **name**, **email**, **profile**, **preferredResolution**, **enrollOnClick**, **userUniqueId** (ignorado silenciosamente quando o recurso de ID exclusiva está desativado), **campos** (somente campos habilitados para a conta, caso contrário, `INCORRECT_FIELD_VALUE`; os valores são mesclados por campo), **metadados** (substitui todo o mapa), **gerente** (o gerente deve existir, não deve ser excluído e não deve ser o usuário; ele não pode ser alterado para usuários autorregistrados, registrados externamente ou raiz) e **funções** (consulte o parágrafo abaixo). O PATCH do administrador ignora bio, uiLocale, contentLocale, timeZoneCode, avatarUrl, userType e state, e um atributo ignorado não causa um erro |

**Funções em uma solicitação.** Use os nomes de função `Admin`, `Author` e `Integration Admin` (a letra maiúscula não é significativa). Os rótulos `Administrator` e `Integration Administrator` que aparecem em respostas não são aceitos em uma solicitação: eles retornam HTTP 400 com o título `Incorrect field value` e a mensagem “Algumas das funções não existem e não podem ser definidas.” Uma lista `roles` não vazia **substitui** o conjunto dessas três funções, de modo que uma função que o usuário detém e que você deixa de fora da lista seja removida. O envio de `Learner` não tem efeito. Adicionar `Manager` retorna HTTP 400 com a mensagem “A função do gerente não pode ser adicionada do campo de funções”, e `Instructor` também não pode ser adicionado por meio desse campo. O administrador só pode ser concedido ou revogado para usuários internos. Sempre leia primeiro as funções atuais do usuário e envie a lista completa que deseja manter.

Deixar um campo ou defini-lo como `null` não necessariamente o limpa. Após atualizar uma preferência ou um campo ativo, leia o perfil novamente para confirmar o novo valor. As alterações no campo ativo podem levar tempo para serem exibidas.

**Êxito:** um recurso de usuário; verifique os valores graváveis pretendidos por meio de uma leitura de retorno devidamente autorizada. **Falhas:** corpo/dados/id ausentes, incompatibilidade de ID de corpo/caminho, email/tipos/relações inválidos, identidade do aluno incorreta, colisões ou campos ativos inválidos, escopo insuficiente, validação de upstream ou recarregamento de resposta com falha após a alteração. Se o recarregamento falhar após uma gravação, leia novamente o usuário, em vez de reenviar cegamente uma alteração de identidade. Um email duplicado, uma ID exclusiva ou caracteres inválidos em um campo ativo retornam HTTP 400 `ERROR_GENERIC` com a mensagem “A ID de Email ou a UUID já existe ou caracteres inválidos em campos ativos.”

### Resolver um erro de solicitação

1. Verifique o status/mensagem da resposta e siga as etapas correspondentes em [Solucionar erros](#troubleshoot-errors). Confirme as permissões de ponto de extremidade e o exemplo de solicitação antes de tentar novamente.
2. Peça ao administrador para verificar Editar perfil, status da conta, campos obrigatórios e qual sistema gerencia os valores.
3. Nenhuma alteração de autor é necessária. Confirme o resultado da atualização antes de repetir uma alteração de perfil.

### Exemplos

#### Atualizar o perfil do aluno de teste

**Antes de testar:** selecione **Aluno** e autorize com `learner:write`. Execute `GET /user` com acesso de leitura do aluno para o mesmo aluno conectado. Substitua `48213` no caminho e `data.id` pela ID dessa chamada.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/48213
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Amostra do corpo da solicitação (JSON)**

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {
      "bio": "Learning Manager test profile"
    }
  }
}
```

**Verifique o resultado:** leia novamente o perfil do aluno para confirmar a biografia.

#### Atualizar um campo definido pela conta em um usuário de teste

**Antes de testar:** selecione **Administrador** e autorize com `admin:write`. Usar um usuário de teste. Pergunte ao administrador quais campos ativos estão habilitados em **Administrador > Usuários** e quais valores eles aceitam. Substitua `48213` em ambos os locais com a ID do usuário de teste e substitua `<enabledFieldName>` e `<value>` por um nome de campo habilitado e um valor permitido. Um campo não habilitado para a conta retorna `INCORRECT_FIELD_VALUE`.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/48213
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Amostra do corpo da solicitação (JSON)**

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {
      "fields": {
        "<enabledFieldName>": "<value>"
      }
    }
  }
}
```

**Verifique o resultado:** leia o usuário novamente com `GET /users/{id}` para confirmar o valor do campo. As alterações nos campos ativos podem levar tempo para serem exibidas.

## Ponto de Extremidade 9

**GET /users/{id}/enrollments**

Liste as inscrições de um usuário especificado no objeto de aprendizado-instância usando uma leitura administrativa. Um token de aluno não pode usar esse ponto de extremidade mesmo quando a ID do caminho é sua própria.

| Contexto | Permissões | Taxa anunciada |
| --- | --- | --- |
| Aluno | Sem suporte | Não se aplica |
| Administrador | administrador:read | 500 rph |

### Parâmetros

| Parâmetro | Localização / tipo | Obrigatório/padrão | Disponível para | Significado/valores permitidos |
| --- | --- | --- | --- | --- |
| `include` | consulta / string | Opcional | Administrador | Recursos relacionados para retornar com cada inscrição, como `learningObject` e `loInstance` |
| `id` | caminho / string | Obrigatório | Administrador | A ID do usuário cujas inscrições estão sendo solicitadas, sujeita a permissões |
| `page[cursor]` | consulta / string | Opcional | Administrador | Cursor retornado pela página anterior |
| `page[limit]` | consulta / inteiro | Opcional; `10` | Administrador | Número máximo de registros a serem exibidos por página. A referência de API indica um máximo de 10; até 100 podem ser aceitos quando `include` não for usado |
| `filter.loTypes` | consulta/array | Opcional; `"course"` | Administrador | Filtre com base no tipo de objeto de aprendizado. Permitido: `course`, `learningProgram`, `jobAid`, `certification` |
| `filter.states` | consulta / string | Opcional | Administrador | Selecione Ativo para obter apenas inscrições ativas. Permitido: `active` |
| `sort` | consulta / string | Opcional; `"dateEnrolled"` | Administrador | Tipo de classificação a ser aplicada aos resultados. Permitido: `dateEnrolled`, `-dateEnrolled` |

### Filtros e semântica de resultado

- filter.loTypes assume **curso** como padrão, nem todos os tipos de aprendizado inscritos. Solicitar curso,learningProgram,certification,jobAid explicitamente quando esse for o escopo de relatório pretendido.
- O valor de filter.states publicado é **ativo**. Não é um filtro geral que aceita cada estado de resposta de inscrição como COMPLETED ou STARTED. Restringe somente as inscrições no curso.
- A classificação suporta dateEnroll e -dateEnroll; o padrão é crescente. Isso é separado da classificação da medalha/data de conclusão da habilidade.
- A continuação do cursor deve manter o mesmo usuário, tipos de objeto de aprendizado, filtros, inclusão e classificação. Não é um feed de inscrição incremental durável.
- learningObject e loInstance são inclusões úteis para o contexto de rótulos/instância de relatório. O recurso de inscrição pode expor o progresso e a vinculação de níveis; isso não autoriza gravações arbitrárias nesses campos.

**O que a lista deixa de fora por padrão.** A lista mostra as inscrições diretas do próprio usuário. Não inclui os cursos que o usuário faz somente como parte de um programa de aprendizado ou inscrição de certificação e não inclui os programas de aprendizado aninhados em outro programa de aprendizado. Inscrições adicionais que um usuário tem em outras instâncias do mesmo curso (criadas com `allowMultiEnrollment=true`) não fazem parte desta lista padrão. Mantenha as IDs de inscrição retornadas ao criá-las e leia cada uma por ID (consulte Várias inscrições em um curso no Ponto de Extremidade 10). As linhas de ajuda de tarefa são geradas pela API: elas sempre mostram CONCLUÍDO, 100% de progresso e aprovadas. A inscrição `state` também pode ser `OTHER` para um estado que não tem nenhum valor listado.

**Êxito:** matriz learningObjectInstanceEnrollment, recursos incluídos opcionais e metadados/links de continuação. Não recolha várias inscrições de instância em uma única linha apenas pelo ID do OA. **Falhas:** escopo do aluno, usuário de destino indisponível, valores permitidos inválidos/página/inclusão, conta incorreta e erros de carregamento/visibilidade. Um conjunto vazio e bem-sucedido não é prova de que o usuário não tem histórico de aprendizado fora do escopo do tipo/estado solicitado.

Use apenas os parâmetros publicados neste guia, a menos que haja suporte separado.

### Resolver um erro de solicitação

1. Verifique o status/mensagem da resposta e siga as etapas correspondentes em [Solucionar erros](#troubleshoot-errors). Confirme as permissões de ponto de extremidade e o exemplo de solicitação antes de tentar novamente.
2. Peça ao administrador para confirmar o aluno e o curso pretendido ou a instância do Programa de aprendizado e ao autor para confirmar a disponibilidade do conteúdo/instância.
3. Verifique os tipos de objetos de aprendizado solicitados; curso é o padrão.

### Exemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course,learningProgram,certification,jobAid&page[limit]=10&sort=-dateEnrolled&include=learningObject,loInstance
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Ponto de Extremidade 10

**POST /users/{id}/enrollments**

Inscreva administrativamente o usuário de destino em uma instância do LO. Essa operação não é o fluxo de trabalho de autoinscrição do aluno documentado separadamente.

| Contexto | Permissões | Taxa anunciada |
| --- | --- | --- |
| Aluno | Sem suporte | Não se aplica |
| Administrador | administrador:write | Não publicado |

### Parâmetros

| Parâmetro | Localização / tipo | Obrigatório/padrão | Disponível para | Significado/valores permitidos |
| --- | --- | --- | --- | --- |
| `id` | caminho / string | Obrigatório | Administrador | A ID do usuário a ser inscrito, sujeita a permissões |
| `loId` | consulta / string | Obrigatório | Administrador | A ID do objeto de aprendizado, sujeita a permissões |
| `loInstanceId` | consulta / string | Obrigatório | Administrador | A ID da instância do objeto de aprendizado |
| `allowMultiEnrollment` | query / booleano | Obrigatório | Administrador | Se uma inscrição adicional é permitida quando se aplica a várias inscrições. O padrão é false. Enviar explicitamente |

### Forma de solicitação necessária

| Entrada | Regra |
| --- | --- |
| ID do caminho | ID do usuário ALM de destino |
| Consultar loId | ID do OA público obrigatório |
| Consultar loInstanceId | Instância necessária pertencente a esse OA |
| Consultar allowMultiEnrollment | Publicado conforme exigido com falso padrão; envie-o explicitamente. Aplica-se aos cursos e não ignora a política da conta |
| Corpo da solicitação | Nenhum corpo JSON foi publicado |

A API confirma que o OA e a instância correspondem antes de enviar por curso/programa de aprendizado/certificação/tipo de ajuda de tarefa. Use IDs retornadas por leituras de conteúdo/instância, não uma ID de módulo simples ou uma instância padrão adivinhada. A manipulação de várias inscrições é específica do curso na API; não assuma que a configuração allowMultiEnrollment ignora a política ou se aplica de forma idêntica a cada tipo de OA.

### Dependências e resultados

Antes de atribuir o aprendizado, confirme o aluno, o conteúdo e a instância selecionada. Regras de conta, licenças, datas, aprovações, pré-requisitos e acesso pago podem afetar o resultado. Leia o estado de inscrição retornado e siga o fluxo de trabalho do administrador com suporte para a atribuição pretendida. Um usuário excluído não pode ser inscrito.

**Êxito:** um recurso de inscrição para o usuário/instância de destino. A referência de API pública lista 200; não assuma que todas as operações de criação retornem 201. Para um curso com uma inscrição já válida, a API pode retornar essa inscrição existente mesmo quando a etapa de inscrição relata um erro, portanto 200 não é a prova de que uma nova inscrição foi criada durante esta solicitação.

**Falhas:** par de OA/instância inválido, campos de consulta ausentes, usuário/instância/OA indisponível, função sem suporte e erros de política de registro. O serviço pode mapear a inscrição, o prazo e as condições da estação em erros de aplicativo; inspecionar diagnósticos reais em vez de inventar um status universal para cada falha.

**Tente novamente a segurança:** verifique a inscrição exata de usuário/OA/instância após um tempo limite. Não habilite acidentalmente várias inscrições ou crie atribuições repetidas por meio de um loop de repetição não associado.

### Várias inscrições em um curso

Um curso pode permitir que um aluno mantenha mais de uma inscrição: uma **inscrição principal** e **inscrições adicionais** em outras instâncias do mesmo curso. Isso se aplica apenas aos cursos. A inscrição múltipla deve estar ativada para a conta e para o curso. O guia do desenvolvedor do objeto de aprendizado descreve as regras em mais detalhes.

Uma inscrição adicional é criada somente quando todas estas são verdadeiras:

1. O aluno já tem uma inscrição principal ativa em uma instância diferente do curso.
2. O curso permite várias inscrições.
3. A solicitação envia `allowMultiEnrollment=true`. Com o `false` padrão, a solicitação é rejeitada.
4. O aluno ainda não tem inscrição na instância solicitada.
5. A nova inscrição estará ativa imediatamente. Uma solicitação que colocaria o aluno em uma lista de espera ou em um estado de aprovação é rejeitada.

| As inscrições do aluno no curso | `allowMultiEnrollment` | Resultado |
| --- | --- | --- |
| Nenhum | Qualquer | A inscrição é criada como a inscrição principal |
| Uma inscrição na instância solicitada, em qualquer estado | Qualquer | Uma resposta de sucesso com essa inscrição existente. Nada é criado |
| Inscrição principal ativa em outra instância e o curso permite várias inscrições | `true` | Uma inscrição adicional é criada |
| A inscrição principal em outra instância e o curso permite várias inscrições | `false` | HTTP 400, `errorId` `ERROR_LEARNER_ALREADY_ENROLLED` |
| Inscrição principal em outra instância e o curso não permite várias inscrições | Qualquer | HTTP 400, `errorId` `ERROR_CRS_DOESNT_SUPPORT_ME` |
| A inscrição principal em outra instância que não está ativa e o curso permite várias inscrições | `true` | HTTP 400, `errorId` `ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE` |

Essas falhas usam o título `Creation failed. Check inputs.`, o `errorId` mostrado e uma mensagem em `source.info`: `Course doesn't support Multi enrollments` para `ERROR_CRS_DOESNT_SUPPORT_ME`, `Learner is already enrolled into this instance` para `ERROR_LEARNER_ALREADY_ENROLLED` e `Learner is already enrolled into another instance` para `ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE`. Uma solicitação que não pode criar uma inscrição adicional porque não estaria ativa imediatamente retorna o mesmo título com a mensagem `Given (Course, Learning Path OR Certification) is not available for enrollment.` e nenhuma `errorId`.

**Leia e remova inscrições adicionais.** A lista padrão (Ponto de Extremidade 9) retorna somente inscrições primárias; portanto, mantenha a ID de inscrição que a solicitação de criação retorna e leia-a com o Ponto de Extremidade 12. `DELETE` (Ponto de extremidade 11) usa a instância na ID de inscrição. A remoção de uma inscrição adicional deixa a inscrição principal em vigor. Remover a inscrição principal enquanto houver inscrições adicionais promoverá uma delas para a primária; portanto, liste as inscrições do aluno novamente e substitua as IDs que você armazena.

### Resolver um erro de solicitação

1. Verifique o status/mensagem da resposta e siga as etapas correspondentes em [Solucionar erros](#troubleshoot-errors). Confirme as permissões de ponto de extremidade e o exemplo de solicitação antes de tentar novamente.
2. Peça ao administrador para verificar a inscrição do aluno, as licenças da instância, os prazos e qualquer fluxo de trabalho de aprovação.
3. Peça ao autor para verificar a publicação, o tipo de inscrição, os pré-requisitos e a instância pretendida.

### Exemplos

#### Inscrever um aluno em teste em uma instância do curso

**Antes de testar:** selecione **Administrador** e autorize com `admin:write`. Obtenha a ID do aluno de teste e a ID do curso da mesma conta. Leia o curso com `include=instances` e use uma ID de instância retornada para esse curso. Peça ao administrador ou autor para confirmar que a instância aceita a inscrição e que o aluno pode ser atribuído. Mantenha `allowMultiEnrollment=false` para uma inscrição inicial.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?loId=course:77341&loInstanceId=course:77341_81401&allowMultiEnrollment=false
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Corpo da solicitação:** nenhum. Insira o caminho e os valores de consulta nos campos correspondentes da referência da API.

**Verifique o resultado:** verifique a inscrição e a instância retornadas. Use a ID de inscrição da resposta, não uma ID montada a partir do exemplo.

## Ponto de Extremidade 11

**DELETE /users/{id}/enrollments/{enrollmentId}**

Cancele a inscrição administrativa do usuário de destino na inscrição especificada. Isso não exclui o usuário ou o objeto de aprendizado.

| Contexto | Permissões | Taxa anunciada |
| --- | --- | --- |
| Aluno | Sem suporte | Não se aplica |
| Administrador | administrador:write | Não publicado |

### Parâmetros

| Parâmetro | Localização / tipo | Obrigatório/padrão | Disponível para | Significado/valores permitidos |
| --- | --- | --- | --- | --- |
| `id` | caminho / string | Obrigatório | Administrador | A ID do usuário cujo registro está sendo removido, sujeita a permissões |
| `enrollmentId` | caminho / string | Obrigatório | Administrador | A ID de inscrição a ser removida |

### Regras relativas à propriedade e ao tipo de OA

A ID de usuário do caminho deve corresponder ao usuário associado ao identificador de inscrição. Uma inscrição válida de outro usuário não é aceita apenas porque o chamador é um administrador; a API retorna USER\_MISMATCH. Preserve a ID de inscrição retornada pelo ALM e valide o destino do aplicativo antes da exclusão.

A API é compatível com o cancelamento de inscrição em cursos, programas de aprendizado e certificações. **O cancelamento de inscrição da ajuda de tarefa foi rejeitado explicitamente como BAD\_REQUEST**, apesar de a ajuda de tarefa ser um tipo com suporte em alguns caminhos de leitura/criação de inscrição. Não descreva cada tipo de inscrição como simetricamente deletável.

**Êxito:** a API retorna um corpo de resposta vazio (listas de referência pública 200). Não exija um objeto de dados JSON nem assuma o status 204 explícito de DELETE /users/{id} desta operação.

Confirme a conta, o aluno e a inscrição exata antes de cancelar a inscrição. Use um curso suportado, um programa de aprendizado ou uma certificação de destino; o cancelamento de inscrição com ajuda de tarefa não é suportado aqui. O cancelamento da inscrição não garante a remoção de todo o histórico de aprendizado. Após um tempo limite ambíguo, verifique o estado de inscrição atual por meio de uma leitura administrativa autorizada antes de repetir. Se o registro já estiver ausente/indisponível, classifique esse resultado deliberadamente, em vez de tentar novamente continuamente.

**Mais de uma inscrição no curso.** A instância na ID de inscrição seleciona o que foi removido. A remoção de uma inscrição adicional deixa a inscrição principal e as outras inscrições adicionais em vigor. Remover a inscrição principal enquanto houver inscrições adicionais promoverá uma delas para a primária; liste as inscrições do aluno novamente e substitua as IDs armazenadas. Consulte o Ponto de Extremidade 10.

### Resolver um erro de solicitação

1. Verifique o status/mensagem da resposta e siga as etapas correspondentes em [Solucionar erros](#troubleshoot-errors). Confirme as permissões de ponto de extremidade e o exemplo de solicitação antes de tentar novamente.
2. Peça ao administrador para confirmar a inscrição exata do aluno e a ação de cancelamento de inscrição permitida.
3. Não altere o conteúdo para solucionar problemas com uma ID de inscrição incorreta ou com uma exclusão de ajuda de tarefa sem suporte.

### Exemplos

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_81401_48213
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Ponto de Extremidade 12

**GET /users/{id}/enrollments/{enrollmentId}**

Leia a inscrição de um usuário de destino específico no contexto administrativo. Isso não é uma leitura do perfil do usuário ou uma solicitação para todas as instâncias de um curso.

| Contexto | Permissões | Taxa anunciada |
| --- | --- | --- |
| Aluno | Sem suporte | Não se aplica |
| Administrador | administrador:read | 500 rph |

### Parâmetros

| Parâmetro | Localização / tipo | Obrigatório/padrão | Disponível para | Significado/valores permitidos |
| --- | --- | --- | --- | --- |
| `include` | consulta / string | Opcional | Administrador | Recursos relacionados para retornar com a inscrição, como `learningObject` e `loInstance` |
| `id` | caminho / string | Obrigatório | Administrador | A ID do usuário cuja inscrição está sendo solicitada, sujeita a permissões |
| `enrollmentId` | caminho / string | Obrigatório | Administrador | A ID de inscrição para a qual as informações estão sendo solicitadas |

### Interpretação e controlos

Use uma ID de registro retornada para o usuário de destino. Verificações de propriedade/conta são aplicadas; uma incompatibilidade de usuário/inscrição é um erro, não uma pesquisa da inscrição em um usuário diferente. Inclua learningObject e loInstance quando o consumidor precisar do título do curso e da identidade da instância.

**Êxito:** um recurso learningObjectInstanceEnrollment em dados, mais dados relacionados selecionados. os campos state, score, progressPercent, dates e pass/grade podem ser dependentes do tipo ou do fluxo de trabalho. lastAccessDate é a data de término do acesso de conteúdo para os cursos, não a “última visualização”.

**Falhas:** contexto de aluno/administrador insuficiente, inscrição/usuário indisponível, incompatibilidade de propriedade, identificadores malformados/inválidos e inclusões inválidas/profundas. Não suponha que um registro ausente sempre produza 404 ou que todos os campos obrigatórios marcados sejam não nulos.

Para várias inscrições, leia o ID de inscrição retornado específico em vez de substituir uma inscrição principal armazenada em cache ou derivar um ID do OA e números de usuário.

### Resolver um erro de solicitação

1. Verifique o status/mensagem da resposta e siga as etapas correspondentes em [Solucionar erros](#troubleshoot-errors). Confirme as permissões de ponto de extremidade e o exemplo de solicitação antes de tentar novamente.
2. Peça ao administrador para confirmar se a inscrição pertence ao aluno de destino e à instância selecionada.
3. Peça ao autor para verificar a disponibilidade do conteúdo/instância somente quando o erro identificar esse conteúdo.

### Exemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_81401_48213?include=learningObject,loInstance
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Ponto de Extremidade 13

**PATCH /users/{id}/enrollments/{enrollmentId}**

Atualize a **data de término do acesso ao conteúdo da inscrição do curso**. Este não é um estado de inscrição genérico, pontuação, progresso, conclusão ou API de edição de prazo.

| Contexto | Permissões | Taxa anunciada |
| --- | --- | --- |
| Aluno | Sem suporte | Não se aplica |
| Administrador | administrador:write | Não publicado |

### Parâmetros

| Parâmetro | Localização / tipo | Obrigatório/padrão | Disponível para | Significado/valores permitidos |
| --- | --- | --- | --- | --- |
| `id` | caminho / string | Obrigatório | Administrador | A ID do usuário cuja inscrição está sendo atualizada, sujeita a permissões |
| `enrollmentId` | caminho / string | Obrigatório | Administrador | A ID de inscrição a ser atualizada |

### Carga e alteração com suporte

| Localização | Requisito |
| --- | --- |
| dados | Objeto JSON:API-style necessário |
| data.type | learningObjectInstanceEnrollment |
| data.id | Obrigatório; use a mesma ID de inscrição do URL |
| data.atributos.dataDoÚltimoAcesso | Carimbo de data e hora ISO 8601 não vazio obrigatório |
| Limite superior | **2038-01-19T03:14:07.000Z**, inclusive |

A API valida o carimbo de data/hora e o limite superior, verifica o usuário codificado pela inscrição no URL de destino e atualiza a data de acesso ao conteúdo do curso. Rejeita as atualizações do **learningProgram, da certificação e da ajuda de tarefa**. Ele não estabelece uma API geral para alterar progressPercent, state, score, dateCompleted, completionDeadline ou outros campos legíveis.

Use a ID de inscrição real retornada pelo ALM e coloque a mesma ID no URL e no corpo. Verifique esse par no aplicativo antes de alterar a data de acesso para que a solicitação seja direcionada à inscrição do aluno pretendida.

A API não requer que a data esteja no futuro. Ele verifica apenas se o valor é um carimbo de data e hora ISO 8601 não vazio que não excede o limite superior; portanto, aplique sua própria política de negócios antes de reduzir ou estender o acesso.

**Êxito:** recarregou o recurso de inscrição. **Falhas típicas:** dados/id/data ausentes, carimbo de data/hora inválido, data acima do máximo de 2038, incompatibilidade de usuário de caminho, destino fora do curso, inscrição indisponível, função incorreta ou falha ao atualizar/recarregar. Um tempo limite ambíguo precisa de verificações de resultados antes de outra gravação de janela de acesso.

### Resolver um erro de solicitação

1. Verifique o status/mensagem da resposta e siga as etapas correspondentes em [Solucionar erros](#troubleshoot-errors). Confirme as permissões de ponto de extremidade e o exemplo de solicitação antes de tentar novamente.
2. Peça ao administrador para confirmar a inscrição no curso e a data de término aprovada do acesso ao conteúdo.
3. Nenhuma alteração de conteúdo do Autor é necessária para um carimbo de data/hora inválido, uma ID incompatível ou um tipo de destino sem suporte.

### Exemplos

#### Atualizar a data de término do acesso em uma inscrição de curso

**Antes de testar:** selecione **Administrador** e autorize com `admin:write`. Use `GET /users/{id}/enrollments?filter.loTypes=course` com acesso de leitura de administrador. Substitua `48213` por essa ID de usuário de teste e use a ID de inscrição retornada na URL e em `data.id`. Substitua a data pela data de término de acesso aprovado em UTC, até `2038-01-19T03:14:07.000Z`.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_81401_48213
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Amostra do corpo da solicitação (JSON)**

```json
{
  "data": {
    "id": "course:77341_81401_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "lastAccessDate": "2027-12-31T23:59:59.000Z"
    }
  }
}
```

**Verifique o resultado:** Leia o mesmo registro novamente e verifique `lastAccessDate`. Isso não altera a conclusão ou o andamento.

## Ponto de Extremidade 14

**POST /users/{id}/userRedeemGamificationPoints**

Pontos de registro a serem resgatados para o usuário de destino por uma gravação administrativa. Não é um ponto final para a concessão de pontos ganhos, a compra de uma recompensa ou a definição de todos os pontos diretamente.

| Contexto | Permissões | Taxa anunciada |
| --- | --- | --- |
| Aluno | Sem suporte | Não se aplica |
| Administrador | administrador:write | Não publicado |

### Parâmetros

| Parâmetro | Localização / tipo | Obrigatório/padrão | Disponível para | Significado/valores permitidos |
| --- | --- | --- | --- | --- |
| `id` | caminho / string | Obrigatório | Administrador | A ID do usuário cujos pontos estão sendo resgatados, sujeita a permissões |

### Carga JSON simples

| Propriedade | Requisito | Interpretação |
| --- | --- | --- |
| pointsToBeRedeem | Valor numérico não nulo obrigatório | Pontos solicitados para resgate |

Forneça um valor `pointsToBeRedeemed` positivo aprovado pelo fluxo de trabalho de premiação. Verifique os registros do aluno e da premiação antes do resgate, trate de qualquer saldo ou erro de política retornado pelo ALM e não use essa solicitação para definir ou redefinir o total de pontos do usuário.

Manter o diário de autorização de premiação, atendimento e resgate em um serviço confiável. Uma ação da interface do usuário acionada pelo aluno não deve se tornar um proxy de token de administrador não autenticado. Nunca repetir cegamente uma redenção após um tempo limite: estabeleça se ela foi aplicada antes de emitir outra solicitação.

**Êxito esperado:** nenhum corpo de recurso foi retornado; a referência lista 200. Aceite uma resposta vazia real de sucesso e confirme o resgate com uma leitura de retorno. **Falhas:** função do aluno, corpo/valor ausente/inválido, usuário de destino indisponível e validação de pontos/conta. Atualizar um token de aluno não o converte em administrador:write.

**Se um aluno verificado receber “UserID não encontrada”:** HTTP 400 com `OBJECT_DOESNT_EXIST` e `source.info` de “UserID não encontrada”. pode ocorrer mesmo quando `GET /users/{id}` confirma um usuário ATIVO com `gamificationEnabled=true` e pontos disponíveis suficientes. Capture o erro exato e encaminhe-o como um problema de serviço. Não trate a mensagem como prova de que o usuário não existe, altere uma ID já verificada como a primeira correção ou apresente a amostra abaixo como um resgate bem-sucedido garantido. A causa precisa requer investigação por parte do Suporte Adobe.

### Resolver um erro de solicitação

1. **Usuário verificado rejeitado com “UserID não encontrado”** (Proprietário: Desenvolvedor): capture o status HTTP, o corpo/código de resposta exato, o método e o caminho da solicitação, a região da conta, o tempo da solicitação e o identificador da solicitação, se retornado. Redija tokens de portador e dados pessoais. Transfira esta evidência antes de alterar uma ID de usuário já verificada.
2. **Verificações de conta e escalonamento** (Proprietário: Administrador): confirme o mesmo usuário em Usuários e verifique a habilitação de gamificação, o escopo aplicável, a qualificação e os pontos disponíveis. Se eles já estiverem verificados ou a rejeição persistir, entre em contato com o Suporte da Adobe como um problema do serviço; não substitua outro aluno apenas para evitar o erro.
3. **Outros erros de solicitação** (Proprietário: Desenvolvedor; Administrador de Integração para permissões): siga [Solucionar erros](#troubleshoot-errors) e verifique o corpo, o ponto de extremidade, a região e a permissão `admin:write` antes de tentar novamente. Um autor não pode corrigir permissões de token ou esta rejeição de pesquisa de usuário.
4. **Leitura antes da repetição** (Proprietário: Desenvolvedor e Administrador): leia o mesmo usuário e revise o diário de premiação/resgate. Compare os totais de pontos com os valores registrados antes da solicitação. Confirme se ocorreu algum resgate antes de reenviá-lo.

### Exemplos

#### Registrar um resgate de pontos de teste

**Antes de testar:** selecione **Administrador** e autorize com `admin:write`. Substitua `48213` por um aluno de teste qualificado da mesma conta. Leia `GET /users/{id}` com acesso de leitura de administrador e registre o estado do usuário, a qualificação de gamificação e os totais de pontos. Peça ao administrador para confirmar a configuração da recompensa, o escopo de gamificação aplicável e os pontos disponíveis suficientes. Use um número inteiro positivo que o aluno esteja qualificado para resgatar. Uma solicitação válida ainda pode encontrar a rejeição do usuário verificado descrita acima.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/userRedeemGamificationPoints
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Amostra do corpo da solicitação (JSON)**

```json
{
  "pointsToBeRedeemed": 10
}
```

**Verifique o resultado:** uma resposta bem-sucedida pode estar vazia. Leia `GET /users/{id}` novamente com o acesso de leitura do administrador e compare `pointsEarned` e `pointsRedeemed` com os valores registrados. Confirmar o diário de premiação/resgate com o administrador. Se ocorrer a rejeição do usuário verificado, capture-a e encaminhe-a para segundo plano; não reporte um resgate concluído ou repita a solicitação sem verificar o resultado.

## Ponto de Extremidade 15

**GET /users/{userId}/learningObjects/{loId}/userBadges**

Ler medalhas obtidas por um usuário especificado por meio de um objeto de aprendizado. Esta é uma leitura administrativa, não uma visualização de medalha configurada ou atalho de autoatendimento do aluno.

| Contexto | Permissões | Taxa anunciada |
| --- | --- | --- |
| Aluno | Sem suporte | Não se aplica |
| Administrador | administrador:read | Não publicado |

### Parâmetros

| Parâmetro | Localização / tipo | Obrigatório/padrão | Disponível para | Significado/valores permitidos |
| --- | --- | --- | --- | --- |
| `include` | consulta / string | Opcional | Administrador | Recursos relacionados para retornar com cada medalha, como `badge`, `learner` e `model` |
| `page[limit]` | consulta / inteiro | Opcional; `10` | Administrador | Número máximo de registros a serem exibidos por página. A referência de API indica um máximo de 10; até 100 podem ser aceitos quando `include` não for usado |
| `page[cursor]` | consulta / string | Opcional | Administrador | Cursor retornado pela página anterior |
| `sort` | consulta / string | Opcional; `"dateAchieved"` | Administrador | Tipo de classificação a ser aplicada aos resultados. Permitido: `dateAchieved`, `-dateAchieved` |
| `userId` | caminho / string | Obrigatório | Administrador | A ID do usuário cujas medalhas estão sendo solicitadas |
| `loId` | caminho / string | Obrigatório | Administrador | A ID do objeto de aprendizado **com seu prefixo de tipo**, por exemplo `course:77341` (também `learningProgram:<id>` e `certification:<id>`). Uma id sem o prefixo ou uma id `jobAid:` retorna HTTP 400 |

### Dependências e resposta

Use a ID de usuário da conta correta e o identificador do LO retornado pela API de conteúdo, incluindo seu prefixo de tipo. O usuário de destino está validado: um usuário inválido retorna HTTP 400 “userId inválida” em vez de um êxito vazio.

**Êxito:** matriz de dados userBadge, opcionalmente com recursos de medalha, aluno e modelo vinculado. **Quando o usuário não tem prêmio para o objeto de aprendizado, a API retorna HTTP 400 com a mensagem “Não existe emblema de usuário para a combinação de usuário e objeto de aprendizado fornecida”, e não uma lista vazia.** A mesma mensagem é retornada para uma id `jobAid:` ou não definida, portanto, verifique primeiro o formato da id. Não recolha “nenhuma premiação” em “o curso não foi concluído”, porque a conclusão e a configuração/emissão da medalha são fatos separados.

A função de administrador publica a paginação do cursor, não a página\[deslocamento]. Não há filtro de IDs aqui. Solicitação sort=-dateAchieve para a primeira saída mais recente, se apropriado. Colocar em lote uma população de usuários deliberadamente e colocar solicitações; não há chamada de crachá de vários usuários em toda a organização nesta operação.

**Falhas/avisos:** token do aluno (mesmo próprio), usuário inválido, conta incorreta/identificador de OA, valores de inclusão/classificação/página inválidos, erros de carregamento de recursos e um usuário sem prêmio para o objeto de aprendizado. Nenhuma medalha não fornece um novo recurso de API para emitir uma. A asserção JSON não é uma exportação de imagem/PDF feita bake.

### Resolver um erro de solicitação

1. Verifique o status/mensagem da resposta e siga as etapas correspondentes em [Solucionar erros](#troubleshoot-errors). Confirme as permissões de ponto de extremidade e o exemplo de solicitação antes de tentar novamente.
2. Peça ao administrador para confirmar o aluno e a medalha nas medalhas e ao autor para confirmar a instância correta do curso e a configuração da conquista.
3. Confirmar a conclusão real; um prêmio retornado não é o mesmo que uma medalha configurada.

### Exemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/learningObjects/course:77341/userBadges?include=badge,model&page[limit]=10&sort=-dateAchieved
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Ponto de Extremidade 16

**POST /users/{userId}/moduleResetPost**

Redefina/feche a tentativa de módulo do curso de um aluno ou execute uma redefinição do módulo administrativo, de acordo com a função. Esta é uma alteração de progresso mesmo que a declaração de escopo publicada inclua escopos de leitura.

| Contexto | Permissões | Taxa anunciada |
| --- | --- | --- |
| Aluno | aluno:write, aluno:read | 20 rpm |
| Administrador | admin:read, admin:write | Não publicado |

### Parâmetros

| Parâmetro | Localização / tipo | Obrigatório/padrão | Disponível para | Significado/valores permitidos |
| --- | --- | --- | --- | --- |
| `loId` | consulta / string | Obrigatório | Ambas | ID do LO para o qual a redefinição de módulo é necessária |
| `loResourceId` | consulta / string | Obrigatório | Ambas | loResource id para o qual a redefinição de módulo é necessária |
| `userId` | caminho / string | Obrigatório | Ambas | ID do usuário para quem a redefinição do módulo no LO é necessária |
| `i_qp_reset` | query / booleano | Necessário para solicitações do aluno (veja abaixo) | Aluno | Se verdadeiro, ele fechará a tentativa atual e criará uma nova tentativa. i\_qp\_started\_time será usado como hora de término da tentativa atual e hora de início da nova tentativa. |
| `i_qp_started_time` | consulta / inteiro | Necessário para solicitações do aluno (veja abaixo) | Aluno | Valor do tempo de época em segundos |
| `close` | query / booleano | Necessário para solicitações do aluno (veja abaixo) | Aluno | Se for true, ele fechará a tentativa atual e definirá i\_qp\_started\_time como a hora de fechamento da tentativa atual. Nenhuma nova tentativa será criada. Observe que se i\_qp\_reset e close estiverem definidas como true, o fechamento terá precedência, o que significa que a tentativa atual será fechada com o i\_qp\_started\_time como a hora de término, mas uma nova tentativa não será criada. |

### Pré-requisitos compartilhados

loId e loResourceId são necessários. A API confirma que os identificadores de OA/recurso correspondem e aceita somente **curso**; destinos learningProgram, certificação e jobAid são rejeitados. Use a ID da `learningObjectResource` retornada para a instância do curso pretendido, por exemplo `course:77341_81401_3532430_1`. Seu objeto `resource` relacionado pode ter uma ID que termina em `_resource`; esse objeto relacionado não é o `loResourceId` para essa solicitação. Faça a correspondência entre a instância e a relação de recurso na resposta do detalhe do curso em vez de criar uma ID a partir de números de módulo.

### Controles de tentativa do aluno

| Campo Consulta | Descrição publicada | Requisito do aluno |
| --- | --- | --- |
| i\_qp\_reset | Fechar tentativa atual e iniciar uma nova quando for verdadeiro | Obrigatório na prática (não deve estar vazio), embora a referência da API a marque como opcional. Um valor ausente retorna BAD\_REQUEST “Valor i_qp_reset inválido” |
| i\_qp\_started\_time | Carimbo de data/hora da época **em segundos** | Obrigatório na prática, embora marcado como opcional na referência da API. Um valor ausente retorna BAD_REQUEST “Valor i_qp_started_time inválido” |
| fechar | Fecha a tentativa atual sem criar outra | Obrigatório na prática, embora marcado como opcional na referência da API. Um valor ausente retorna BAD_REQUEST “Valor i_qp_close inválido”. Tem precedência quando close e i_qp_reset são verdadeiros |

Envie todos os três controles do aluno usando os nomes da consulta pública `i_qp_reset`, `i_qp_started_time` e `close`. Um erro pode se referir a `i_qp_close`, mas o parâmetro de consulta publicado é `close`, não `i_qp_close`. Esses controles não são publicados para solicitações do administrador.

O caminho do aluno `userId` deve ser o aluno conectado; caso contrário, a API retorna BAD\_REQUEST “ID de usuário inválida”. A API também requer um registro de curso válido para o recurso e retorna “Nenhum registro encontrado para o loResource fornecido” quando não há nenhum. Não invente um carimbo de data/hora, use milissegundos por acidente ou redefina a chamada como uma forma de ignorar regras de tentativa, bloqueio ou conteúdo.

### Redefinição administrativa

As solicitações de administrador publicam apenas loId, loResourceId e userId. A referência da API afirma que uma redefinição do administrador se aplica somente quando várias tentativas são desativadas para o curso ou todas as tentativas são esgotadas e que uma tentativa extra é creditada ao aluno. Peça ao administrador ou autor para confirmar as configurações de tentativa do curso antes de confiar nele.

A API verifica essas condições na ordem e retorna:

| Condição | Erro |
| --- | --- |
| O usuário não tem inscrição no curso | `FIELD_TYPE_INCORRECT` (`UNENROLLED_COURSE`) |
| A ID do módulo e a versão não estão na lista de módulos atual do curso | `FIELD_TYPE_INCORRECT` (`COURSE_MODULE_MISMATCH`) |
| A inscrição no curso pertence a um programa de aprendizado ou certificação | `BAD_REQUEST` (`MODULE_RESET_NON_EXCLUSIVE_COURSE`) |

Um curso que possa ser usado na interface do usuário não é necessariamente redefinível por esse caminho. A redefinição da disponibilidade depende das configurações do curso, da inscrição, do módulo e da conta. Peça ao administrador ou autor para confirmar as opções de redefinição e tentativa para o aluno pretendido. Use o fluxo de trabalho permitido e resolva qualquer mensagem de política antes de tentar novamente.

**Resposta:** o ponto de extremidade retorna o corpo bruto do serviço de aprendizado com HTTP 200, não um recurso de dados JSON:API. Seus tipos de mídia declarados são `application/json;charset=UTF-8` e `application/vnd.api+json;charset=UTF-8`; o corpo bruto pode ser JSON, uma mensagem de erro ou vazio. Não exija `data` ou classifique-o como `text/plain` somente porque o corpo é retornado como texto. Leia o corpo da resposta e o status: uma redefinição que o serviço de aprendizado recusa pode retornar com a mensagem no corpo. **Falhas:** usuário incorreto, controles de aluno ausentes, registro ausente, emparelhamento inválido de curso/recurso, módulo/versão incorreto, curso não inscrito, destino fora do curso, restrição de curso de programa de aprendizado ou certificação, escopo e falhas de redefinição relatadas pelo serviço de aprendizado. Uma falha causada por sua entrada, como uma incompatibilidade de usuário, é um HTTP 400 sem nova tentativa.

**Confirme o resultado:** HTTP 200 sozinho não prova que uma tentativa foi redefinida ou a conclusão foi removida. Uma resposta do aluno pode ser metadados de capacidade em vez de um registro de progresso alterado. Por exemplo, o corpo a seguir relata `canReset=false`; não é evidência de que ocorreu uma redefinição. Não inferir um significado não documentado para `attemptsRemaining=-1`.

```json
{
  "canReset": false,
  "canLaunch": true,
  "attemptsRemaining": -1,
  "statusCode": 0
}
```

Uma solicitação de administrador também pode retornar o HTTP 200 com um corpo vazio, enquanto o andamento do módulo e da inscrição permanece inalterado. Registre a inscrição e o estado do módulo antes da solicitação, leia a mesma inscrição e inspecione o módulo/tente novamente depois. Compare `state`, `progressPercent` e `dateCompleted` onde retornado, com o estado do módulo ou da tentativa. Se o estado não for alterado, a redefinição não será confirmada; não reporte a conclusão com base apenas no status ou reproduza a redefinição automaticamente.

**Segurança de repetição:** confirme a tentativa atual e o progresso após cada solicitação de redefinição/fechamento, incluindo uma resposta bem-sucedida ou vazia. A repetição de uma solicitação de redefinição/fechamento pode alterar a sequência de tentativas. Use seus próprios valores de teste, curso e tentativa.

### Resolver um erro de solicitação

1. Verifique o status/mensagem da resposta e siga as etapas correspondentes em [Solucionar erros](#troubleshoot-errors). Confirme as permissões de ponto de extremidade e o exemplo de solicitação antes de tentar novamente.
2. Peça ao administrador para verificar a inscrição, a ação de redefinição disponível e a participação no programa de aprendizado/certificação.
3. Peça ao autor para verificar a versão do módulo e as configurações de redefinição/várias tentativas.

### Exemplos

#### Redefinir uma tentativa de aluno de teste

**Antes de testar:** selecione **Aluno** e autorize para o fluxo de trabalho de redefinição aprovado. Use a ID do aluno de teste conectado, a ID do curso e sua `learningObjectResource` ID atual da instância do curso pretendido. Peça ao autor para confirmar se existe uma tentativa de teste e se a redefinição é permitida. Substitua `{attemptTimeInSeconds}` pelo tempo de redefinição real em segundos desde 1º de janeiro de 1970, não em milissegundos. Para este exemplo, insira `true` para `i_qp_reset` e `false` para `close`.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/moduleResetPost?loId=course:77341&loResourceId=course:77341_81401_3532430_1&i_qp_reset=true&i_qp_started_time={attemptTimeInSeconds}&close=false
Authorization: Bearer <authorized-learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Corpo da solicitação:** nenhum. Insira o caminho e os valores de consulta nos campos correspondentes da referência da API.

**Verifique o resultado:** leia `GET /enrollments/{id}` para obter a mesma inscrição de aluno conectado e verifique o módulo/tentativa no reprodutor do aluno. Compare o resultado com o estado registrado antes da solicitação. HTTP 200 ou `canLaunch=true` não estabelece uma redefinição; uma resposta com `canReset=false` não deve ser apresentada como conclusão de redefinição.

#### Redefinir um módulo como administrador

**Antes de testar:** selecione **Administrador** e autorize para o fluxo de trabalho de redefinição aprovado. Use a ID do aluno de teste inscrito e a ID do recurso atual para o curso e a instância. Peça ao administrador e ao autor para confirmar que a inscrição no curso não faz parte de um programa de aprendizado ou certificação e que o módulo é aquele que você pretende redefinir. Não envie os campos de tentativa do aluno para este exemplo.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/moduleResetPost?loId=course:77341&loResourceId=course:77341_81401_3532430_1
Authorization: Bearer <authorized-admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Corpo da solicitação:** nenhum. Insira o caminho e os valores de consulta nos campos correspondentes da referência da API.

**Verifique o resultado:** Leia `GET /users/{id}/enrollments/{enrollmentId}` com acesso de leitura de administrador para obter o aluno e a inscrição exatos. Verifique o estado do módulo/tentativa, bem como os `state`, `progressPercent` e `dateCompleted` da inscrição que foram retornados. Um corpo HTTP 200 vazio pode acompanhar um progresso inalterado. Se nenhuma alteração for confirmada, peça ao administrador e ao autor para revisar a qualificação de redefinição antes de repetir a solicitação.

## Ponto de Extremidade 17

**GET /users/{userId}/skillInterests**

Leia os interesses de habilidade do usuário de destino para uma taxonomia de interesses explicitamente selecionada. Um interesse significa que o aluno está interessado em uma habilidade, não que a tenha alcançado.

| Contexto | Permissões | Taxa anunciada |
| --- | --- | --- |
| Aluno | aluno:read | 15 rpm |
| Administrador | administrador:read | Não publicado |

### Parâmetros

| Parâmetro | Localização / tipo | Obrigatório/padrão | Disponível para | Significado/valores permitidos |
| --- | --- | --- | --- | --- |
| `include` | consulta / string | Opcional | Ambas | Recursos relacionados para retornar com cada interesse, como `skill` e `userSkills` |
| `page[offset]` | consulta / inteiro | Opcional; `0` | Ambas | Índice inicial dos registros a serem exibidos na página |
| `page[limit]` | consulta / inteiro | Opcional; `10` | Ambas | Número máximo de registros a serem exibidos por página. A referência de API indica um máximo de 10; até 100 podem ser aceitos quando `include` não for usado |
| `sort` | consulta / string | Opcional; `"dateCreated"` | Ambas | Tipo de classificação a ser aplicada aos resultados. Permitido: `dateCreated`, `-dateCreated` |
| `userId` | caminho / string | Obrigatório | Ambas | A ID do usuário cujos interesses de habilidade estão sendo solicitados |
| `filter.skillInterestTypes` | consulta / string | Obrigatório | Ambas | Escolha um tipo de interesse de habilidade. AdminDefined e IndustryAligned são compatíveis. Permitido: `ADMIN_DEFINED`, `INDUSTRY_ALIGNED` |

### Tipo obrigatório e regras de função

filter.skillInterestTypes é **necessário**, mesmo para uma solicitação sem qualquer outro filtro. Use os valores exatos permitidos **ADMIN\_DEFINED** ou **INDUSTRY\_ALIGNED**, não os rótulos em prosa AdminDefined/IndustryAligned.

Os alunos podem ler seus próprios interesses; os administradores podem ler os usuários permitidos na conta. Interesses alinhados ao setor exigem que esse recurso esteja ativado. Quando não está, a solicitação retorna `BAD_REQUEST` com `EXTERNAL_SKILLS_UNSUPPORTED` (um erro, não uma lista vazia) e essa verificação ocorre antes da autoverificação do aluno. Uma lista vazia significa que nenhum interesse do tipo selecionado foi retornado, não que o aluno não tenha habilidades adquiridas.

### Inclusões e paginação

Paginação de deslocamento e sort=dateCreated / -dateCreated são publicados. habilidade, usuário e userSkills são relacionamentos. Para um interesse definido pelo administrador, userSkills pode vincular a registros reais de progresso/conquista de habilidade; não suponha que cada interesse já tenha um ou que interesses alinhados ao setor resolvam por meio exatamente da mesma estrutura de habilidade.

**Êxito:** matriz userSkillInterest. **Falhas:** tipo de interesse necessário ausente/inválido, recurso sem suporte, aluno solicitando outro usuário, usuário indisponível, inclusões/página/classificação inválidas e erros downstream. Esta GET não adiciona/remove um interesse; APIs de habilidade separadas estão fora deste guia.

### Resolver um erro de solicitação

1. Verifique o status/mensagem da resposta e siga as etapas correspondentes em [Solucionar erros](#troubleshoot-errors). Confirme as permissões de ponto de extremidade e o exemplo de solicitação antes de tentar novamente.
2. Peça ao administrador para confirmar o tipo de habilidade selecionado e os recursos de conta disponíveis.
3. Se você precisar do progresso da habilidade obtida, peça ao autor para confirmar as atribuições de habilidade/crédito e ler userSkills.

### Exemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/skillInterests?filter.skillInterestTypes=ADMIN_DEFINED&page[offset]=0&page[limit]=10&sort=-dateCreated&include=skill,userSkills
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/skillInterests?filter.skillInterestTypes=INDUSTRY_ALIGNED&page[limit]=10
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Ponto de Extremidade 18

**GET /users/{userId}/userBadges**

Lista registros de medalhas obtidas para um usuário. Isso não retorna o catálogo de medalhas da conta ou blocos de medalhas bloqueados/não auferidos.

| Contexto | Permissões | Taxa anunciada |
| --- | --- | --- |
| Aluno | aluno:read | 21 rpm |
| Administrador | administrador:read | Não publicado |

### Parâmetros

| Parâmetro | Localização / tipo | Obrigatório/padrão | Disponível para | Significado/valores permitidos |
| --- | --- | --- | --- | --- |
| `include` | consulta / string | Opcional | Ambas | Recursos relacionados para retornar com cada medalha, como `badge`, `learner` e `model` |
| `page[offset]` | consulta / inteiro | Opcional; `0` | Aluno | Índice inicial dos registros a serem exibidos na página |
| `page[limit]` | consulta / inteiro | Opcional; `10` | Ambas | Número máximo de registros a serem exibidos por página. A referência de API indica um máximo de 10; até 100 podem ser aceitos quando `include` não for usado |
| `sort` | consulta / string | Opcional; `"dateAchieved"` | Ambas | Tipo de classificação a ser aplicada aos resultados. Permitido: `dateAchieved`, `-dateAchieved` |
| `userId` | caminho / string | Obrigatório | Ambas | A ID do usuário cujas medalhas estão sendo solicitadas |
| `ids` | consulta/array | Opcional | Ambas | IDs de userBadges para os quais os dados estão sendo solicitados. Máximo de 10 IDs |
| `page[cursor]` | consulta / string | Opcional | Administrador | Cursor retornado pela página anterior |

### Paginação e propriedade específicas da função

| Contexto | Target | Continuação publicada |
| --- | --- | --- |
| Aluno | Próprio userId apenas | page\[offset]; não há page\[cursor] na referência de API desta função |
| Administrador | Destino de conta autorizada | page\[cursor]; nenhuma página\[deslocamento] na referência de API desta função |

A classificação padrão é dateAchieve (mais antigo primeiro); use -dateAchieve para o mais recente primeiro. as ids aceitam no máximo 10 **IDs de registro userBadge**, não IDs de definição de medalha. A API verifica se as IDs de prêmio solicitadas pertencem ao usuário do caminho: um aluno que passa as IDs de prêmio de outro usuário recebe `INCORRECT_FIELD_VALUE`, enquanto a função de administrador não aplica essa verificação de propriedade. Os parâmetros de paginação não são aplicados quando as IDs são fornecidas.

include=emblema retorna a definição necessária para o trabalho artístico/nome; include=model retorna o aprendizado ou o nível de habilidade; include=learner solicita dados do usuário sob as regras de privacidade aplicáveis. Leia modelType e o vínculo de relação em vez de dividir as IDs de userBadge. São sequências compostas, não números sequenciais ou uma lista de campos públicos para extrair IDs de curso/habilidade.

**Sucesso:** lista userBadge; nenhum prêmio pode ser um resultado vazio normal para um usuário válido. Um resultado de prêmio vazio não estabelece que o usuário existe; confirme o destino por meio de `GET /users/{id}` antes de interpretá-lo. **Falhas:** condições USER\_MISMATCH/INCORRECT\_FIELD\_VALUE, usuário/prêmio indisponível, inclusão/página/classificação incorreta e lotes de ID superdimensionados.

**Advertência de sincronização:** inicie uma nova sequência de solicitações para execuções agendadas, use o esquema de continuação para a função real e adicione ou atualize registros e remova duplicatas por ID de prêmio. Não há ponto de verificação de cursor durável ou promessa garantida sem ignorar/sem duplicar em um conjunto de dados de alteração. O assertionUrl é uma asserção JSON, não um download de imagem/PDF em massa.

### Resolver um erro de solicitação

1. Verifique o status/mensagem da resposta e siga as etapas correspondentes em [Solucionar erros](#troubleshoot-errors). Confirme as permissões de ponto de extremidade e o exemplo de solicitação antes de tentar novamente.
2. Peça ao administrador para confirmar o aluno e a medalha e ao autor para verificar a instância pretendida ou a configuração de conquista de nível de habilidade.
3. Use a paginação de deslocamento do aluno ou a paginação do cursor do administrador conforme listado para este ponto final.

### Exemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges?include=badge,model&page[offset]=0&page[limit]=10&sort=-dateAchieved
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges?include=badge,model&page[limit]=10&sort=-dateAchieved
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Ponto de Extremidade 19

**GET /users/{userId}/userBadges/{id}**

Ler um registro userBadge obtido. A ID do caminho identifica o registro de prêmio do usuário, não a definição de medalha subjacente.

| Contexto | Permissões | Taxa anunciada |
| --- | --- | --- |
| Aluno | aluno:read | 15 rpm |
| Administrador | administrador:read | Não publicado |

### Parâmetros

| Parâmetro | Localização / tipo | Obrigatório/padrão | Disponível para | Significado/valores permitidos |
| --- | --- | --- | --- | --- |
| `include` | consulta / string | Opcional | Ambas | Recursos relacionados para retornar com a medalha, como `badge`, `learner` e `model` |
| `userId` | caminho / string | Obrigatório | Ambas | A ID do usuário cuja medalha está sendo solicitada |
| `id` | caminho / string | Obrigatório | Ambas | A ID do userBadge para o qual os detalhes estão sendo solicitados |

### Autorização e resposta

As chamadas do aluno são somente ele. Os chamadores administradores ainda devem fornecer um registro pertencente à conta/usuário de destino; a incompatibilidade de propriedade pode ser relatada como USER\_MISMATCH ou INCORRECT\_FIELD\_VALUE, dependendo da verificação. O parâmetro include suporta os caminhos de relacionamento emblema, aluno e modelo vinculado onde for válido.

**Êxito:** um recurso userBadge com os dados incluídos selecionados. modelType distingue learningObject de skillLevel; para um LO, o loType do modelo incluído distingue curso, learningProgram e certificação. dateAchieve, expiryDate e assertionUrl não são uma substituição para um processo separado de verificação de validade/revogação suportado pelo emissor/provedor.

**Privacidade:** include=apenas a medalha não busca o nome do aluno. Se um fluxo de trabalho de compartilhamento de credenciais autorizado e autorizado precisar de um nome, solicite ao aluno um back-end confiável e exponha apenas uma carga útil de exibição aprovada. Nunca publique o objeto de aluno completo incluído ou deixe IDs de usuário/prêmio públicas arbitrárias no proxy por meio de um token de administrador. A própria API do ALM não se torna anônima por uma página de credencial pública.

**Falhas:** identidade errada do aluno, incompatibilidade de registro/usuário, prêmio indisponível, erros de caminho de inclusão, conta/região errada e escopo insuficiente. Registros ausentes geralmente usam 400 em vez de um 404 garantido. A obtenção de assertionUrl recupera a asserção JSON; a arte configurada não é necessariamente uma imagem de emblema feita bake específica do aluno.

### Resolver um erro de solicitação

1. Verifique o status/mensagem da resposta e siga as etapas correspondentes em [Solucionar erros](#troubleshoot-errors). Confirme as permissões de ponto de extremidade e o exemplo de solicitação antes de tentar novamente.
2. Peça ao administrador para confirmar se o prêmio pertence ao aluno e à conta de destino.
3. Pergunte ao autor sobre a conclusão do conteúdo apenas se o prêmio esperado não tiver sido recebido.

### Exemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges/48213_1067320_COURSE_3750881_4186917?include=badge,learner,model
Authorization: Bearer <authorized-token-for-this-user-context>
Accept: application/vnd.api+json;charset=UTF-8
```

## Ponto de Extremidade 20

**GET /users/{userId}/userGroups**

Lista grupos associados a um usuário especificado. Essa é a direção inversa da lista somente de membros do grupo do administrador e não é uma API para adicionar o usuário a um grupo.

| Contexto | Permissões | Taxa anunciada |
| --- | --- | --- |
| Aluno | aluno:read | 15 rpm |
| Administrador | administrador:read | Não publicado |

### Parâmetros

| Parâmetro | Localização / tipo | Obrigatório/padrão | Disponível para | Significado/valores permitidos |
| --- | --- | --- | --- | --- |
| `page[offset]` | consulta / inteiro | Opcional; `0` | Ambas | Índice inicial dos registros a serem exibidos na página |
| `page[limit]` | consulta / inteiro | Opcional; `10` | Ambas | Número máximo de registros a serem exibidos por página. A referência da API indica um máximo de 10; até 100 podem ser aceitos |
| `sort` | consulta / string | Opcional; `"name"` | Ambas | Tipo de classificação a ser aplicada aos resultados. Permitido: `name`, `-name` |
| `filter.announcedGroupsOnly` | query / booleano | Opcional; `false` | Aluno | Filtrar apenas grupos de usuários anunciados pelo administrador. O valor padrão é false. |
| `userId` | caminho / string | Obrigatório | Ambas | A ID do usuário cujos grupos estão sendo solicitados |

### Regras de função e filtro

As solicitações do aluno são restritas à sua própria userId no caminho atual. As solicitações administrativas operam na conta autorizada. filter.announcgroupsOnly é publicado **apenas para o contexto do aluno**, o padrão é false; não é um parâmetro de seleção de grupo de administrador geral, embora uma solicitação de administrador que a envie não seja rejeitada.

A paginação de deslocamento e a classificação de nome / -name são publicadas aqui, diferentemente da lista de membros de grupo com ID classificada. Nenhum parâmetro include é publicado para esta operação e um valor include é ignorado. Não copie as opções de lista de usuários/inclusão/cursor nele apenas porque outras APIs relacionadas ao grupo as suportam.

**Êxito:** matriz de dados userGroup com metadados de grupo, como nome, estado, readOnly, userCount, onde retornada. Um grupo com readOnly definido como true não é editável; a exibição de qualquer grupo não autoriza as edições de associação direta. A filtragem de grupo anunciado não é a mesma que todos os grupos de conta ou todos os públicos-alvo do catálogo.

**Dependências/falhas:** grupos configurados/direcionamento de comunicado, associação atual/processamento de regra, usuário válido, função/conta correta, página/classificação inválida ou incompatibilidade de aluno/usuário. Uma alteração na associação de grupo pode exigir um processamento de catálogo/atribuição separado; essa leitura não prova uma permissão específica de inscrição ou visibilidade.

### Resolver um erro de solicitação

1. Verifique o status/mensagem da resposta e siga as etapas correspondentes em [Solucionar erros](#troubleshoot-errors). Confirme as permissões de ponto de extremidade e o exemplo de solicitação antes de tentar novamente.
2. Peça ao administrador para verificar a associação ao grupo atual do usuário e quaisquer regras de associação baseadas em campo na interface do administrador.
3. Nenhuma alteração de conteúdo do Autor é necessária para associação de grupo de usuários ou erros de classificação/paginação.

### Exemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userGroups?page[offset]=0&page[limit]=10&sort=name&filter.announcedGroupsOnly=true
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userGroups?page[offset]=0&page[limit]=10&sort=name
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Ponto de Extremidade 21

**POST /users/{userId}/userModuleGrade**

Envie um nível do módulo do aluno por meio de uma gravação administrativa. O resumo do “nível do aluno” descreve qual nível está escrito, não a permissão para que um token de aluno o envie.

| Contexto | Permissões | Taxa anunciada |
| --- | --- | --- |
| Aluno | Sem suporte | Não se aplica |
| Administrador | administrador:write | Não publicado |

### Parâmetros

| Parâmetro | Localização / tipo | Obrigatório/padrão | Disponível para | Significado/valores permitidos |
| --- | --- | --- | --- | --- |
| `userId` | caminho / string | Obrigatório | Administrador | A ID do usuário para o qual o nível de módulo está sendo enviado, sujeito a permissões |
| `sourceUserId` | consulta / string | Opcional | Administrador | ID de usuário de origem opcional de quem está atualizando o nível do módulo de usuário |
| `sourceUserRole` | consulta / string | Opcional | Administrador | Função de usuário de origem opcional de quem está atualizando o nível do módulo de usuário. Os valores válidos de sourceUserRole podem ser ADMIN,MANAGER,INSTRUCTOR,MIGRATION,CONFIG\_ROLE,SELF |

### Carga JSON:API-style necessária

| Localização | Requisito / significado |
| --- | --- |
| data.type | **userModuleGrade**; necessário para selecionar o modelo de nível. Não usar usuário ou outro tipo de recurso |
| relationship.learner | Relação de usuário necessária; o destino deve corresponder ao caminho userId |
| relationship.module | Relacionamento courseModule necessário; use o identificador do módulo real dessa família de recursos |
| relacionamentos.curso | Relação de curso obrigatória; não é learningObject |
| relationship.courseInstance | Envie-o para casos de uso de registro de várias instâncias. A API não exige isso e o ignora quando está em branco, portanto, omiti-lo não estabelece um padrão seguro para cada conta |
| atributos | Sinalizadores de nota, pontuações, duração e carimbos de data e hora correspondentes para a atualização pretendida. Os valores numéricos devem ser números JSON inteiros |
| par de consultas sourceUserId / sourceUserRole | Opcional em conjunto; o fornecimento de apenas um é rejeitado. Usar somente atribuição de origem autorizada com suporte; não se trata de um bypass de representação |

O exemplo envia um registro em cada matriz `data` da relação. Um único objeto de relação também é aceito para esses links de registro único; quando uma lista é enviada, apenas o primeiro item é usado e uma lista vazia retorna `MISSING_PARAM`. Envie um aluno, curso e módulo por solicitação; adicionar várias entradas não cria uma atualização de nível em massa.

Use `data.type=userModuleGrade` e inclua os relacionamentos necessários do aluno, curso e módulo. Adicione a instância do curso para uma inscrição em várias instâncias. Esta é uma solicitação de nível de módulo, não uma atualização de perfil de usuário.

### Não é uma atualização parcial

Inclua todos os valores de nível que você pretende salvar. Os sinalizadores `started`, `completed` e `success` omitidos se tornam `false` e os valores de pontuação omitidos, incluindo `highestScore`, se tornam zero. `duration` e os campos de data permanecem vazios quando omitidos. Prepare o resultado completo pretendido e verifique a inscrição ou a classificação processada posteriormente.

Mantenha as pontuações, os sinalizadores de início/conclusão/êxito e `dateStarted`, `dateCompleted` e `dateSuccess` consistentes com o resultado pretendido do aluno. Confirme a unidade de duração exigida pelo fluxo de trabalho de nível antes de converter valores. Use strings ISO 8601 para os campos de data; em vez disso, a redefinição do aluno usa segundos de época.

**Aviso de duração de leitura para gravação:** uma duração retornada por uma inscrição ou leitura de grau pode ser fracionária, como `621.09`. O POST `userModuleGrade` espera uma duração inteira. Não cole um valor de GET fracional diretamente neste corpo. Converta-o em um número JSON inteiro usando a unidade de duração acordada e a política de arredondamento da integração antes de enviar a solicitação. Um inteiro numérico como `621` atende ao requisito de tipo do campo; `621.09` e a cadeia de caracteres entre aspas `"621"` não atendem. Um valor fracionário pode retornar HTTP 400 “Tipo de Campo incorreto” com `source.info` de `duration`. A correção de tipo inteiro por si só não estabelece a qualificação de módulo, instância ou grau.

### Validação, efeitos colaterais e resposta

O relacionamento do aluno é obrigatório, deve corresponder ao caminho e deve identificar um usuário de conta válido. Um aluno no corpo que difere do usuário do caminho retorna HTTP 400 (`ERROR_INTERNAL`, “A ID do aluno não corresponde à ID na URL”). antes de qualquer coisa ser escrita; não é possível tentar novamente, portanto corrija a solicitação. A validade do conteúdo/módulo/instância, o estado da inscrição, as regras de conclusão, o comportamento do quiz/gradebook e o processamento de conquistas downstream podem afetar o resultado real. Uma submissão de nota bem-sucedida não é prova de que cada efeito colateral de curso/medalha/habilidade/notificação já pode ser observado em cada leitura.

**Êxito:** a resposta ecoa os dados enviados, incluindo todos os atributos que a API não reconhece, com um identificador criado a partir das IDs do aluno, curso, instância do curso e módulo. Esse identificador não é uma ID de nível salva, portanto, não a armazene como uma. Leia a inscrição ou a nota resultante após o processamento para confirmar o resultado final da aprendizagem e quaisquer realizações relacionadas.

**Falhas:** relações ausentes, incompatibilidade de caminho/aluno, aluno inválido, atribuição de origem não emparelhada, tipos/conteúdo/instância inválidos, escopo errado e erros de validação de nível. Nenhuma garantia de prevenção exatamente uma vez/duplicada é estabelecida; após um tempo limite ambíguo, leia a inscrição processada ou o registro de nível do aluno antes de reenviar uma gravação com alteração de progresso.

### Resolver um erro de solicitação

1. **”Tipo de Campo incorreto” para duração** (Proprietário: Desenvolvedor): inspecione `data.attributes.duration`. Se ele tiver sido copiado de uma resposta de leitura, converta qualquer valor fracional em um inteiro usando a unidade acordada e a política de arredondamento. Envie um número JSON inteiro, não uma sequência entre aspas, e verifique o corpo antes de tentar novamente. Uma alteração de configuração de Administrador ou Autor não corrige um tipo de campo JSON inválido.
2. **Outros erros de solicitação** (Proprietário: Desenvolvedor; Administrador de Integração para permissões): siga [Solucionar erros](#troubleshoot-errors) e confirme as permissões de ponto de extremidade, IDs de relação e conclua os valores de grau pretendidos.
3. **Verificações de inscrição** (Proprietário: Administrador): confirme a instância selecionada do curso do aluno.
4. **Verificações de conteúdo** (Proprietário: Autor): verifique a versão do módulo, os requisitos de conclusão e as configurações de aprovação/catálogo aplicáveis.

### Exemplos

#### Enviar uma nota para um módulo de teste

**Antes de testar:** selecione **Administrador** e autorize com `admin:write`. Use a mesma ID de aluno no caminho e `relationships.learner`. Use as IDs do curso, módulo e instância do curso para o mesmo módulo inscrito, exatamente como sua conta as retorna (a API transmite as IDs conforme fornecidas, portanto as IDs de exemplo são apenas espaços reservados). Peça ao autor para confirmar o módulo e ao administrador para confirmar a inscrição. Não cole um `learningObject` ou `loResourceId` nesses relacionamentos. Substitua os sinalizadores de amostra, as pontuações, a duração e os carimbos de data e hora UTC pelos valores da tentativa de teste. Use um inteiro para `duration`; não copie uma duração fracionária diretamente de uma resposta GET. O exemplo registra uma tentativa de aprovação.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/userModuleGrade
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Amostra do corpo da solicitação (JSON)**

```json
{
  "data": {
    "type": "userModuleGrade",
    "attributes": {
      "score": 100,
      "minScore": 10,
      "maxScore": 100,
      "started": true,
      "completed": true,
      "success": true,
      "duration": 10,
      "dateCompleted": "2025-06-10T11:02:07.000Z",
      "dateSuccess": "2025-06-10T11:02:07.000Z",
      "dateStarted": "2025-06-10T11:02:07.000Z",
      "highestScore": 100
    },
    "relationships": {
      "learner": {
        "data": [
          {
            "id": "48213",
            "type": "user"
          }
        ]
      },
      "module": {
        "data": [
          {
            "id": "3334461_3532430",
            "type": "courseModule"
          }
        ]
      },
      "course": {
        "data": [
          {
            "id": "3334461",
            "type": "course"
          }
        ]
      },
      "courseInstance": {
        "data": [
          {
            "id": "3516053",
            "type": "courseInstance"
          }
        ]
      }
    }
  }
}
```

**Verifique o resultado:** verifique a inscrição do aluno ou o relatório de nota para confirmar o resultado. A resposta por si só não confirma se todos os detalhes do andamento e da conclusão foram atualizados.

## Ponto de Extremidade 22

**GET /users/{userId}/userNotifications**

Leia as notificações do usuário conectado. As solicitações do aluno e do administrador devem usar a ID de usuário desse chamador.

| Contexto | Permissões | Taxa anunciada |
| --- | --- | --- |
| Aluno | aluno:read | 27 rpm |
| Administrador | administrador:read | Não publicado |

### Parâmetros

| Parâmetro | Localização / tipo | Obrigatório/padrão | Disponível para | Significado/valores permitidos |
| --- | --- | --- | --- | --- |
| `page[cursor]` | consulta / string | Opcional | Ambas | Cursor retornado pela página anterior |
| `page[limit]` | consulta / inteiro | Opcional; `10` | Ambas | Número máximo de registros a serem exibidos por página. Máximo 10; use 10 para esta extremidade |
| `read` | query / booleano | Opcional | Ambas | Escolha verdadeiro para todas as notificações de leitura e falso para todas as notificações não lidas. |
| `announcementsOnly` | query / booleano | Opcional; `false` | Ambas | Escolha verdadeiro para obter somente comunicados. |
| `userId` | caminho / string | Obrigatório | Ambas | A ID do usuário cujas notificações estão sendo solicitadas; deve ser o usuário conectado |
| `language` | consulta / string | Opcional; `"en_US"` | Ambas | Obtenha notificações no idioma especificado. As abreviações en\_US, de\_DE, fr\_FR, es\_ES, zh\_CN, it\_IT, pt\_BR e ja\_JP representam inglês, alemão, francês, espanhol, chinês simplificado, italiano, português e japonês, respectivamente. |
| `userSelectedChannels` | consulta/array | Opcional | Ambas | Escolha um ou mais canais de notificação na lista. Permitido: `jobAid::adminEnrollment`, `certification::adminEnrollment`, `certification::autoEnrollment`, `certification::completed`, `certification::badgeIssued`, `certification::completionReminder`, `certification::expired`, `certification::recurrenceEnrollment`, `certification::republished`, `certification::learnerCertificationApprovalRequestApproved`, `certification::learnerCertificationApprovalRequestDenied`, `certification::deadlineMissed`, `course::adminEnrollment`, `course::autoEnrollment`, `course::badgeIssued`, `course::l1FeedbackPrompt`, `course::deadlineMissed`, `course::completed`, `course::completionReminder`, `course::sessionReminder`, `course::republished`, `course::courseOpenForEnrollment`, `course::learnerEnrollmentRequestApproved`, `course::learnerEnrollmentRequestDenied`, `course::waitListCleared`, `course::learnerNominationRequest`, `learningProgram::adminEnrollment`, `learningProgram::autoEnrollment`, `learningProgram::badgeIssued`, `learningProgram::republished`, `learningProgram::deadlineMissed`, `learningProgram::completionReminder`, `learningProgram::completed`, `learningProgram::l1Feedback`, `competency::assigned`, `competency::badgeIssued`, `competency::achieved`, `manager::added`, `admin::added`, `author::added`, `integrationAdmin::added`, `social::commentedOnPost`, `social::curationRequest`, `social::commentedOnComment`, `social::postLive`, `social::postRejected`, `social::reportAbuse`, `social::addedAsModerator`, `social::postUploadFailed`, `social::userTaggedOnPostCommentReply`, `announcement::received` |

### Acesso somente por conta própria e comportamento de filtro

- Um token de administrador não autoriza a leitura das notificações de outro usuário por meio deste caminho; a verificação de igualdade de userId retorna USER\_MISMATCH (HTTP 400), inclusive para tokens de administrador.
- read=true filtra notificações de leitura; read=false filtra notificações não lidas. A omissão da leitura é diferente da seleção explícita de qualquer um dos subconjuntos.
- announcementsOnly assume o valor padrão false. Quando verdadeiro, apenas as notificações de anúncio (o canal announce::received) são retornadas, e um valor userSelectedChannels enviado também não restringe o resultado, embora ainda deva ser válido.
- userSelectedChannels aceita os valores totais permitidos reproduzidos na tabela de parâmetros. Uma lista vazia ou omitida seleciona um conjunto padrão interno de canais; ela não é uma promessa para cada categoria de notificação histórica.
- padrões de idioma **en\_US**. Use valores de localidade documentados, como en\_US, de\_DE, fr\_FR, es\_ES, zh\_CN, it\_IT, pt\_BR, ja\_JP; um valor não suportado retorna ao inglês. Isso afeta o conteúdo de notificação renderizado, não o limite de autorização.

### Advertências de paginação e resposta

A paginação do cursor é publicada. O cursor é uma posição de número inteiro. Um cursor que não seja um número é redefinido para zero, portanto um cursor malformado repete a primeira página em vez de falhar corretamente, e um número negativo é rejeitado com HTTP 400. Um cursor seguinte é emitido apenas quando a página retornada está cheia, portanto uma última página pode ser seguida por uma página vazia. Não há parâmetro de classificação, portanto, não assuma a ordenação mais recente. Siga a continuação retornada, valide localmente, detecte repetições e não redefina seu objetivo como um token de carimbo de data/hora/fluxo de alteração.

**Êxito:** lista userNotification. Esse GET não envia notificações, as marca como lidas, confirma uma ação ou exporta a caixa de entrada de cada usuário. Nenhum parâmetro include é publicado aqui.

A mensagem pode conter espaços reservados indexados que se referem a modelIds/modelTypes/modelNames. Preserve a correspondência e escape de todo o conteúdo renderizado. A descrição do canal na tabela de atributos é menor do que a lista permitida acima; use a lista permitida.

**Problemas comuns:** o usuário do caminho não é o usuário conectado, um valor de canal ou página é inválido ou o serviço de notificação não pode retornar os dados solicitados. Primeiro verifique o usuário e os filtros. As notificações refletem os eventos e canais que foram ativados; use registros de inscrição ou de conquista para relatórios do histórico de aprendizado.

### Resolver um erro de solicitação

1. Verifique o status/mensagem da resposta e siga as etapas correspondentes em [Solucionar erros](#troubleshoot-errors). Confirme as permissões de ponto de extremidade e o exemplo de solicitação antes de tentar novamente.
2. Peça ao administrador para verificar o público do evento; use apenas as notificações do usuário conectado.
3. Para lembretes de curso, peça ao administrador ou autor para verificar os Alertas de notificação da instância.

### Exemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userNotifications?read=false&announcementsOnly=false&language=en_US&page[limit]=10
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userNotifications?announcementsOnly=true&language=fr_FR&page[limit]=10
Authorization: Bearer <token-whose-current-user-is-48213>
Accept: application/vnd.api+json;charset=UTF-8
```

## Ponto de Extremidade 23

**GET /users/{userId}/userSkills**

Liste os registros de progresso/conquista de habilidades do usuário de destino. Esta não é uma lista de todas as definições de habilidade da conta e não é idêntica a interesses de habilidade.

| Contexto | Permissões | Taxa anunciada |
| --- | --- | --- |
| Aluno | aluno:read | 20 rpm |
| Administrador | administrador:read | Não publicado |

### Parâmetros

| Parâmetro | Localização / tipo | Obrigatório/padrão | Disponível para | Significado/valores permitidos |
| --- | --- | --- | --- | --- |
| `include` | consulta / string | Opcional | Ambas | Recursos relacionados para retornar com cada registro, como `skill`, `skillLevel` e `learnerBadge` |
| `page[offset]` | consulta / inteiro | Opcional; `0` | Ambas | Índice inicial dos registros a serem exibidos na página |
| `page[limit]` | consulta / inteiro | Opcional; `10` | Ambas | Número máximo de registros a serem exibidos por página. A referência de API indica um máximo de 10; até 100 podem ser aceitos quando `include` não for usado |
| `restrictPageLimitIncludes` | query / booleano | Opcional; `false` | Ambas | Reservado. Não tem efeito; deixe-a desmarcada |
| `sort` | consulta / string | Opcional; `"dateAchieved"` | Ambas | Tipo de classificação a ser aplicada aos resultados. Permitido: `dateAchieved`, `-dateAchieved` |
| `userId` | caminho / string | Obrigatório | Ambas | A ID do usuário cujas habilidades estão sendo solicitadas |
| `ids` | consulta/array | Opcional | Ambas | IDs de UserSkill para as quais os dados estão sendo solicitados. Máximo de 10 IDs |

### Autorização e IDs

Os alunos podem solicitar apenas sua própria userId. As leituras do administrador ainda operam na conta. as ids contêm no máximo 10 **IDs de registro userSkill**, não IDs de definição de habilidade simples; IDs que não pertencem ao usuário de destino são rejeitadas com `INCORRECT_FIELD_VALUE` (”Algumas das ids não pertencem ao usuário.”).

A paginação de deslocamento foi publicada. A classificação padrão é dateAchieve; use -dateAchieve para os registros obtidos mais recentes primeiro. Podem ocorrer datas de conquista nulas/ausentes. Use 10 portáteis e manipule PAGE\_LIMIT\_OVER\_MAX com fallback para 10. As respostas podem ser armazenadas em cache, portanto, uma alteração feita alguns momentos atrás pode não aparecer imediatamente.

### Progresso da habilidade de leitura

skill, skillLevel, user, learnerBadge e learningObject são relacionamentos publicados. Uma userSkill pode se conectar a uma medalha obtida por meio do learnerBadge; os detalhes de definição da medalha podem ser buscados por meio desse relacionamento de prêmio, onde houver suporte. `pointsEarned` são os créditos obtidos pela habilidade. Não é um equilíbrio geral de pontos de gamificação e a ausência de uma data de realização não é automaticamente uma solicitação com falha.

**Êxito:** matriz userSkill com recursos incluídos selecionados. **Falhas:** incompatibilidade de aluno/usuário, incompatibilidade de propriedade de ID de prêmio/usuário, IDs superdimensionadas, inclusão/classificação/página inválida, registro de usuário ou habilidade de conta indisponível e falhas de carregamento.

A leitura desses registros não concede créditos nem define um nível de proficiência. Use os fluxos de trabalho de aprendizado/habilidade compatíveis fora dessa GET para alterar conquistas; não invente cargas de POST/PATCH da lista de campos lidos.

### Resolver um erro de solicitação

1. Verifique o status/mensagem da resposta e siga as etapas correspondentes em [Solucionar erros](#troubleshoot-errors). Confirme as permissões de ponto de extremidade e o exemplo de solicitação antes de tentar novamente.
2. Peça ao administrador para confirmar os registros de habilidade e do aluno.
3. Peça ao autor para verificar o nível de habilidade/atribuições de crédito e que o aprendizado relevante foi concluído.

### Exemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userSkills?include=skill,skillLevel,learnerBadge&page[offset]=0&page[limit]=10&sort=-dateAchieved
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userSkills?page[offset]=0&page[limit]=10&sort=dateAchieved
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Ponto de Extremidade 24

**GET /users/{userId}/userSkills/{id}**

Ler um registro userSkill para o usuário de destino. A ID é um identificador de registro de habilidade específico do aluno retornado pela lista userSkills, não a ID da definição de habilidade.

| Contexto | Permissões | Taxa anunciada |
| --- | --- | --- |
| Aluno | aluno:read | 15 rpm |
| Administrador | administrador:read | Não publicado |

### Parâmetros

| Parâmetro | Localização / tipo | Obrigatório/padrão | Disponível para | Significado/valores permitidos |
| --- | --- | --- | --- | --- |
| `include` | consulta / string | Opcional | Ambas | Recursos relacionados para retornar com o registro, como `skill`, `skillLevel` e `learnerBadge` |
| `userId` | caminho / string | Obrigatório | Ambas | A ID do usuário cujo registro de habilidade está sendo solicitado |
| `id` | caminho / string | Obrigatório | Ambas | A ID da userSkill para a qual os detalhes estão sendo solicitados |

### Identidade e resposta

A API verifica se a ID userSkill pertence ao usuário do caminho e, para o contexto do aluno, se o usuário do caminho é o chamador. Um token de administrador não renuncia à consistência de registro/usuário. Trate a ID como uma sequência de caracteres opaca; não crie-a associando IDs de usuário e de habilidade.

**Êxito:** o recurso userSkill mais os dados skill/skillLevel/learnerBadge solicitados, quando disponíveis. dateAchieve, pointsEarned e relacionamentos descrevem o registro, não um limite universal de “especialista” ou um saldo de carteira de gamificação.

**Falhas:** incompatibilidade de usuário/caminho/registro, registro inválido ou indisponível, inclusões inválidas, conta/função incorreta e falhas de carregamento. Os símbolos USER\_MISMATCH e INCORRECT\_FIELD\_VALUE podem aparecer ao longo de verificações diferentes; analise os campos de erro reais em vez de assumir uma estrutura de resposta de erro simples.

Use uma ID de registro retornada pelo Ponto de extremidade 23 no lugar do espaço reservado ilustrativo abaixo.

### Resolver um erro de solicitação

1. Verifique o status/mensagem da resposta e siga as etapas correspondentes em [Solucionar erros](#troubleshoot-errors). Confirme as permissões de ponto de extremidade e o exemplo de solicitação antes de tentar novamente.
2. Peça ao administrador para confirmar se a ID de habilidade do usuário pertence ao aluno de destino.
3. Peça ao autor para verificar a configuração relevante de habilidade/crédito se a conquista esperada estiver ausente.

### Exemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userSkills/<user-skill-id>?include=skill,skillLevel,learnerBadge
Authorization: Bearer <authorized-token-for-this-user-context>
Accept: application/vnd.api+json;charset=UTF-8
```

## Ponto de Extremidade 25

**POST /users/externalGamificationPoint**

Adicione pontos de gamificação obtidos em um sistema externo à conta ALM do aluno identificado por meio de uma gravação administrativa. Este é um fluxo de trabalho de eventos aditivo, não um definidor geral para totais de pontos.

| Contexto | Permissões | Taxa anunciada |
| --- | --- | --- |
| Aluno | Sem suporte | Não se aplica |
| Administrador | administrador:write | Não publicado |

### Parâmetros

Nenhum parâmetro de caminho ou consulta; envie o corpo JSON abaixo.

### Carga útil e limites simples de JSON

| Propriedade | Necessidade/validação |
| --- | --- |
| userId | ID do aluno da conta de destino como uma sequência de caracteres. A API não verifica se o usuário existe, portanto, confirme a ID com uma API do usuário primeiro |
| eventTime | Obrigatório: carimbo de data e hora ISO 8601 para o evento de ganho externo real. Um valor não analisável não é rejeitado; os pontos são registrados em 1970-01-01. Os valores válidos estão truncados para segundos inteiros |
| pontos | Número inteiro de 1 a 100000 |
| source | Cadeia de caracteres necessária, máximo de **128 caracteres**. Um valor ausente retorna “O máximo de 128 caracteres é permitido na origem”; uma sequência de caracteres vazia é aceita |

A prosa de referência diz “três atributos obrigatórios”, mas lista quatro. Forneça **todos os quatro**. Não há wrapper de dados JSON:API e nenhuma propriedade de ID externa por evento publicada/chave de prevenção duplicada nesta carga.

Envie um ISO 8601 `eventTime` válido, um inteiro JSON para `points`, valores de cadeia de caracteres para `userId` e `source` e um `source` dentro de 128 caracteres. Valide-os em sua aplicação antes de contabilizar. A API não rejeita um `eventTime` digitado incorretamente, portanto, os pontos seriam silenciosamente gravados em 1970-01-01, e um `userId` ou `source` que não seja de cadeia de caracteres, ou um valor `points` ausente, causa um erro de servidor genérico em vez de uma mensagem de limpeza.

### Verificações de configuração, duplicatas e resultados

A ativação da gamificação, as configurações internas/externas do aluno, o escopo/confidencialidade e a integração de recompensas planejadas determinam a apresentação/qualificação na conta. A atribuição de pontos não emite uma medalha, conclui um curso, adiciona um interesse de habilidade ou inscreve o aluno. Não use o ponto de extremidade para emular todas as regras de tarefa de gamificação nativas.

Mantenha seu próprio identificador de eventos externo estável e um log de processamento durável, sem fingir que a sua chave de evento foi desduplicada de forma nativa pelo ALM. Repetir uma solicitação pode duplicar pontos. O carimbo de data/hora mais a origem não é uma chave de prevenção de duplicação documentada. Um tempo limite após o lançamento é um resultado de transação desconhecido, não prova de que nenhum ponto foi aplicado.

**Êxito:** a API retorna um corpo vazio; a referência lista 200. Não exigir um recurso de usuário/pontos ou uma ID de transação retornada. Ler totais/relatórios autorizados relevantes para confirmar o resultado de acordo com o fluxo de trabalho de premiação compatível. **Falhas:** função incorreta, pontos fora de 1 a 100000, uma origem ausente ou muito longa, uma não cadeia de caracteres `userId` ou `source`, um valor `points` ausente e erros de política de conta. A entrada inválida deve ser impedida localmente, mesmo quando os diagnósticos do servidor são genéricos.

### Resolver um erro de solicitação

1. Verifique o status/mensagem da resposta e siga as etapas correspondentes em [Solucionar erros](#troubleshoot-errors). Confirme as permissões de ponto de extremidade e o exemplo de solicitação antes de tentar novamente.
2. Peça ao administrador para verificar Gamificação > Configurações e os registros externos de evento/premiação do aluno.
3. Nenhuma alteração de conteúdo do Autor é necessária. Corrija o corpo do evento e verifique se há um prêmio anterior bem-sucedido antes de reenviar.

### Exemplos

#### Adicionar pontos de um evento de aprendizado de teste

**Antes de testar:** selecione **Administrador** e autorize com `admin:write`. Substitua a ID do aluno e `eventTime` pelo aluno de teste e a hora real do evento em UTC. Envie `points` como um número inteiro de 1 a 100000 e use um `source` com no máximo 128 caracteres. Peça ao administrador para confirmar a configuração de gamificação pretendida.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/externalGamificationPoint
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Amostra do corpo da solicitação (JSON)**

```json
{
  "userId": "48213",
  "eventTime": "2026-11-20T08:00:00.000Z",
  "points": 10,
  "source": "External Training Portal"
}
```

**Verifique o resultado:** uma resposta bem-sucedida pode estar vazia. Verifique se os pontos foram aplicados antes de reenviar um evento.

## Ponto de Extremidade 26

**POST /avatar**

Substitua o avatar do aluno conectado por uma imagem fornecida por URL. A operação atua no aluno que possui o token. Não há ID de usuário no caminho.

| Contexto | Permissões | Taxa anunciada |
| --- | --- | --- |
| Aluno | aluno:write | 20 rpm |
| Administrador | Sem suporte | Não se aplica |

### Parâmetros

Nenhum parâmetro de caminho ou consulta; envie o corpo JSON abaixo.

### Corpo da solicitação

| Propriedade | Tipo | Requisito |
| --- | --- | --- |
| `imageUrl` | cadeia de caracteres | Obrigatório. O URL da nova imagem do avatar. A referência da API a descreve como um URL S3 |

Envie um objeto JSON simples com o único atributo `imageUrl`. Não há wrapper JSON:API `data`. Um corpo sem um `imageUrl` não vazio foi rejeitado com HTTP 400, o título `Bad request. Check url, params and headers` e a mensagem `Missing attribute imageUrl in the request body`.

### Resultado

**Êxito:** HTTP 200 com o recurso `user` do aluno (`data.type` é `user`). Leia `data.attributes.avatarUrl` na resposta e, em seguida, leia o perfil novamente com `GET /user` para confirmar o avatar armazenado. Esta operação não tem parâmetro `include`.

### Resolver um erro de solicitação

1. Verifique o status/mensagem da resposta e siga as etapas correspondentes em [Solucionar erros](#troubleshoot-errors). Confirme as permissões de ponto de extremidade e o exemplo de solicitação antes de tentar novamente.
2. Verifique se o corpo é um objeto JSON com um `imageUrl` não vazio e se a URL da imagem é aquela que o serviço pode ler.
3. Nenhuma configuração de Administrador ou Autor corrige um `imageUrl` ausente; corrija a solicitação. Peça ao Administrador de Integração para verificar a permissão `learner:write` se a resposta for HTTP 401.

### Exemplos

**Antes de testar:** selecione **Aluno** e autorize com `learner:write`. Use um URL de imagem do armazenamento controlado e substitua o URL de amostra.

```http
POST https://learningmanager.adobe.com/primeapi/v2/avatar
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Amostra do corpo da solicitação (JSON)**

```json
{
  "imageUrl": "https://example-bucket.s3.amazonaws.com/avatars/jordan-lee.png"
}
```

**Resposta abreviada**

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {
      "name": "Jordan Lee",
      "avatarUrl": "https://example.com/avatars/48213.png"
    }
  }
}
```

**Verifique o resultado:** confirme `data.attributes.avatarUrl`, depois ligue para `GET /user`. O valor `avatarUrl` na resposta é a URL que o Learning Manager retorna; ele não precisa ser igual à `imageUrl` que você enviou.

## Ponto de Extremidade 27

**DELETE /avatar**

Remova o avatar do aluno conectado. A operação atua no aluno que possui o token. Não há ID de usuário no caminho.

| Contexto | Permissões | Taxa anunciada |
| --- | --- | --- |
| Aluno | aluno:write | 15 rpm |
| Administrador | Sem suporte | Não se aplica |

### Parâmetros

Nenhum parâmetro de caminho, consulta ou corpo.

### Resultado

**Êxito:** HTTP 200 com o recurso `user` do aluno (`data.type` é `user`). O serviço limpa o URL do avatar. Leia `GET /user` depois e confirme se `avatarUrl` está vazio antes de atualizar a interface. Se o usuário não puder ser encontrado, a solicitação retornará HTTP 400 com a mensagem `User doesn't exist`.

### Resolver um erro de solicitação

1. Verifique o status/mensagem da resposta e siga as etapas correspondentes em [Solucionar erros](#troubleshoot-errors). Confirme as permissões de ponto de extremidade e o exemplo de solicitação antes de tentar novamente.
2. Não envie um corpo. Verifique se o token pertence ao aluno cujo avatar você pretende remover e se ele tem `learner:write`.
3. Nenhuma configuração do administrador ou autor altera esta operação. Um token de administrador não pode remover o avatar de outro aluno por este caminho.

### Exemplos

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/avatar
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Verifique o resultado:** Chame `GET /user` e confirme se `data.attributes.avatarUrl` está vazio.

## Ponto de Extremidade 28

**GET /users/{id}/calendar**

Liste as sessões agendadas no calendário de um aluno. Escolha um mês, um trimestre, um ano com um mês ou o mês atual. Por padrão, a resposta contém apenas a primeira sessão de cada curso; defina `filter.allSessions=true` para receber cada sessão.

| Contexto | Permissões | Taxa anunciada |
| --- | --- | --- |
| Aluno | aluno:read | 12 rpm |
| Administrador | Sem suporte | Não se aplica |

### Parâmetros

| Parâmetro | Localização / tipo | Obrigatório/padrão | Disponível para | Significado/valores permitidos |
| --- | --- | --- | --- | --- |
| `id` | caminho / string | Obrigatório | Aluno | A ID de usuário do aluno. Usar a ID do aluno conectado de `GET /user` |
| `include` | consulta / string | Opcional | Aluno | Recursos relacionados a serem retornados com cada sessão. Relações: `course`, `containerLO`, `instructors`, `room` |
| `month` | consulta / inteiro | Opcional | Aluno | O mês a ser listado, de 1 a 12 |
| `year` | consulta / inteiro | Opcional | Aluno | O ano a ser listado. Requer `month`. A janela pode começar no máximo 2 anos após o mês atual |
| `quarter` | consulta / inteiro | Opcional | Aluno | A lista de trimestres a serem listados, de 1 a 4. Os trimestres seguem a data de início financeira configurada pelo administrador para a conta. Não combinar com `month` |
| `currentMonthOnly` | query / booleano | Opcional; `false` | Aluno | `true` lista somente o mês atual. Não combinar com `month`, `year` ou `quarter` |
| `filter.allSessions` | query / booleano | Opcional; `false` | Aluno | `true` retorna todas as sessões. `false` retorna apenas a primeira sessão de cada curso |
| `filter.catalogIds` | consulta/array | Opcional | Aluno | IDs de catálogo separados por vírgula. Limita a lista aos cursos nos catálogos que o aluno pode ver. O filtro é ignorado quando a lista inclui o catálogo padrão da conta |

### Regras e validação da janela

- `month` sem `year` usa o ano atual quando o mês é o mês atual ou posterior (UTC) e o próximo ano quando o mês é anterior ao mês atual.
- `year` sem `month` retorna HTTP 400 com a mensagem `Month must be provided when year is specified.`
- Uma janela mais de 2 anos após o mês atual retorna HTTP 400 com a mensagem `Requested date exceeds maximum allowed queryable duration. Maximum allowed is 2 years from current month.`
- `currentMonthOnly=true` com `month`, `year` ou `quarter` retorna HTTP 400 com a mensagem `currMonthOnly parameter cannot be used with month, year, or quarter parameters.`
- `month` junto com `quarter` retorna HTTP 400 com a mensagem `Both quarter and month field can not be set.`

Esses erros de validação usam o título `Bad request. Check url, params and headers`, com a mensagem em `source.info`.

### Resultado

**Êxito:** uma lista de `userCalendar` recursos, classificados por `dateStart` com a primeira sessão. Consulte [Sessão de calendário (`userCalendar`)](#calendar-session-usercalendar) para obter os campos. A entrada `id` é um valor opaco; não a use como uma ID de sessão, curso ou inscrição. Leia `courseType`, `sessionName`, `dateStart` e `dateEnd` para exibição. Use `enrolled` e `enrolledToCourseInstance` para informar uma sessão na instância do próprio aluno de uma sessão de outra instância do mesmo curso.

- As sessões de um curso que usam a inscrição nomeada pelo gerente aparecem somente para as instâncias nas quais o aluno está inscrito.
- Uma matriz `data` vazia não é prova de que o aluno não tem sessões. Uma falha ao ler o calendário pode retornar uma lista vazia, e a janela, `filter.catalogIds` e as inscrições do aluno também restringem o resultado.
- A lista não tem parâmetros de paginação. Restrinja a janela em vez de solicitar mais registros.

### Resolver um erro de solicitação

1. Verifique o status/mensagem da resposta e siga as etapas correspondentes em [Solucionar erros](#troubleshoot-errors). Confirme as permissões de ponto de extremidade e o exemplo de solicitação antes de tentar novamente.
2. Compare os parâmetros da janela com as regras acima e envie uma janela de cada vez. Peça ao administrador para confirmar as inscrições do aluno e o acesso ao catálogo, além da data de início financeira da conta para os trimestres.
3. Nenhuma alteração de conteúdo do Autor é necessária para corrigir uma janela. Verifique as sessões do curso com o autor somente quando uma sessão esperada estiver ausente da inscrição do próprio aluno.

### Exemplos

**Antes de testar:** selecione **Aluno** e autorize com `learner:read`. Substitua a ID do usuário pela ID do aluno conectado.

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/calendar?month=11&year=2026&filter.allSessions=true
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/calendar?quarter=4&include=course
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/calendar?currentMonthOnly=true
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Resposta abreviada**

```json
{
  "data": [
    {
      "id": "userCalendar_48213_90011",
      "type": "userCalendar",
      "attributes": {
        "courseName": "Workplace Safety Essentials",
        "courseInstanceName": "November Cohort",
        "courseType": "F2F",
        "sessionName": "Day 1: Equipment Safety",
        "dateStart": "2026-11-18T09:00:00.000Z",
        "dateEnd": "2026-11-18T12:00:00.000Z",
        "enrolled": true,
        "enrolledToCourseInstance": true,
        "location": "Room 4B",
        "month": 11,
        "quarter": 4
      },
      "relationships": {
        "course": {
          "data": {
            "id": "course:77341",
            "type": "learningObject"
          }
        }
      }
    }
  ]
}
```

**Verifique o resultado:** Leia `data[].attributes` para cada sessão. Resolva o vínculo `course` somente quando você solicitou `include=course`, correspondendo a `type` e `id` em `included`.

## Ponto de Extremidade 29

**GET /users/userNotifications/{id}**

Leia uma notificação por sua ID. Use-a para abrir uma notificação localizada na lista de notificações (Ponto de extremidade 22).

| Contexto | Permissões | Taxa anunciada |
| --- | --- | --- |
| Aluno | aluno:read | 15 rpm |
| Administrador | Sem suporte | Não se aplica |

### Parâmetros

| Parâmetro | Localização / tipo | Obrigatório/padrão | Disponível para | Significado/valores permitidos |
| --- | --- | --- | --- | --- |
| `id` | caminho / string | Obrigatório | Aluno | A ID de notificação, conforme retornada por `GET /users/{userId}/userNotifications` |
| `language` | consulta / string | Opcional; `"en_US"` | Aluno | Idioma da mensagem de notificação. Permitido: `en_US`, `de_DE`, `fr_FR`, `es_ES`, `zh_CN`, `it_IT`, `pt_BR`, `ja_JP` |

### Comportamento e resultado

O caminho não tem ID de usuário: é `/users/userNotifications/{id}`. Use uma ID da lista de notificações do próprio aluno conectado.

**Êxito:** HTTP 200 com um recurso `userNotification`. Consulte [Notificação de usuário (`userNotification`)](#user-notification-usernotification) para obter os campos. A mensagem usa as mesmas variáveis `#idX`, `#typeX` e `#nameX` que a lista, e `modelIds`, `modelTypes` e `modelNames` são atributos, não relações. Esta GET não marca a notificação como lida e não tem parâmetro `include`. Uma ID desconhecida retorna HTTP 400 com o código `OBJECT_DOESNT_EXIST` e a ID em `source.info`.

### Resolver um erro de solicitação

1. Verifique o status/mensagem da resposta e siga as etapas correspondentes em [Solucionar erros](#troubleshoot-errors). Confirme as permissões de ponto de extremidade e o exemplo de solicitação antes de tentar novamente.
2. Copie a ID de notificação da resposta da lista e não adicione uma ID de usuário ao caminho.
3. Peça ao administrador para verificar o público do evento se uma notificação esperada não existir. Nenhuma alteração de conteúdo do Autor é necessária.

### Exemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/userNotifications/5403117?language=en_US
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Resposta abreviada**

```json
{
  "data": {
    "id": "5403117",
    "type": "userNotification",
    "attributes": {
      "actionTaken": false,
      "channel": "course::adminEnrollment",
      "dateCreated": "2026-11-18T08:00:00.000Z",
      "message": "You have been enrolled in #name0.",
      "modelIds": ["course:77341"],
      "modelNames": ["Workplace Safety Essentials"],
      "modelTypes": ["learningObject"],
      "read": false
    }
  }
}
```

## Ponto de Extremidade 30

**PATCH /users/{userId}/userNotifications/{id}**

Defina o estado de leitura de uma notificação e registre se o aluno executou a ação solicitada pela notificação.

| Contexto | Permissões | Taxa anunciada |
| --- | --- | --- |
| Aluno | aluno:write | 60 rpm |
| Administrador | Sem suporte | Não se aplica |

### Parâmetros

| Parâmetro | Localização / tipo | Obrigatório/padrão | Disponível para | Significado/valores permitidos |
| --- | --- | --- | --- | --- |
| `userId` | caminho / string | Obrigatório | Aluno | A ID de usuário do aluno conectado |
| `id` | caminho / string | Obrigatório | Aluno | A ID da notificação, conforme retornada pela lista de notificações |
| body | corpo / objeto JSON:API-style | Obrigatório | Aluno | O corpo do `userNotification` descrito abaixo |

### Corpo da solicitação

| Propriedade | Necessidade/validação |
| --- | --- |
| `data.id` | A ID da notificação |
| `data.type` | `userNotification` |
| `data.attributes.read` | Booleano obrigatório. Um corpo sem `read` foi rejeitado com HTTP 400 |
| `data.attributes.actionTaken` | Booleano opcional. `true` registros em que o aluno executou a ação |
| `data.attributes.announcement` | Ignorado. Não confiar nesta operação para alterar dados de comunicado |

Envie somente `read` e, quando necessário, `actionTaken`. Os outros atributos de notificação que uma leitura retorna não são edições.

### Resultado e erros

**Êxito:** HTTP 204 com corpo vazio (a referência da API lista 200). Não analise um corpo JSON e leia a notificação novamente (Ponto de Extremidade 29) para confirmar o novo estado.

**Falhas:** um `userId` que não seja o aluno conectado retorna HTTP 401 com o título `Unauthorized Access` e a mensagem `Logged in user is not same as requested user!`. Uma ID de notificação desconhecida retorna HTTP 400 com o código `OBJECT_DOESNT_EXIST`.

### Resolver um erro de solicitação

1. Verifique o status/mensagem da resposta e siga as etapas correspondentes em [Solucionar erros](#troubleshoot-errors). Confirme as permissões de ponto de extremidade e o exemplo de solicitação antes de tentar novamente.
2. Use `GET /user` para confirmar a ID do aluno conectado e usá-la no caminho. Um token de administrador não altera a notificação de outro aluno.
3. Enviar `Content-Type: application/vnd.api+json;charset=UTF-8` com um corpo que tenha `data.attributes.read`. Nenhuma configuração do administrador ou autor altera esta operação.

### Exemplos

**Antes de testar:** selecione **Aluno** e autorize com `learner:write`. Use uma ID de notificação da sua própria lista de notificações.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/48213/userNotifications/5403117
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Amostra do corpo da solicitação (JSON)**

```json
{
  "data": {
    "id": "5403117",
    "type": "userNotification",
    "attributes": {
      "read": true,
      "actionTaken": false
    }
  }
}
```

**Verifique o resultado:** uma resposta bem-sucedida está vazia. Leia `GET /users/userNotifications/5403117` e verifique `read` e `actionTaken`.

## Ponto de Extremidade 31

**PUT /users/{userId}/userNotificationsMarkRead**

Marcar várias notificações lidas em uma solicitação.

| Contexto | Permissões | Taxa anunciada |
| --- | --- | --- |
| Aluno | aluno:write | 5 rpm |
| Administrador | Sem suporte | Não se aplica |

### Parâmetros

| Parâmetro | Localização / tipo | Obrigatório/padrão | Disponível para | Significado/valores permitidos |
| --- | --- | --- | --- | --- |
| `userId` | caminho / string | Obrigatório | Aluno | A ID de usuário do aluno conectado. A ID de outro usuário retorna `USER_MISMATCH` (HTTP 400) |
| body | body / matriz JSON | Obrigatório | Aluno | As IDs de notificação para marcar como lidas |

### Corpo da solicitação

Enviar uma matriz JSON de cadeias de caracteres de ID de notificação. Esta operação não usa um objeto `data` e usa um tipo de conteúdo diferente das outras operações de gravação neste guia:

```http
Content-Type: application/json;charset=UTF-8
```

A referência lista 5 rpm, a menor taxa entre as operações de notificação, portanto marque um lote de IDs em uma solicitação, em vez de enviar uma solicitação para cada ID. Envie IDs que seu aplicativo leu na lista de notificações do próprio aluno.

### Resultado e erros

**Êxito:** HTTP 204 com corpo vazio (a referência da API lista 200). Não analise um corpo JSON. Leia a lista de notificações com `read=false` para confirmar quais notificações ainda não foram lidas.

**Falhas:** um `userId` que não seja o aluno conectado retorna HTTP 400 com o título `User mismatch`.

### Resolver um erro de solicitação

1. Verifique o status/mensagem da resposta e siga as etapas correspondentes em [Solucionar erros](#troubleshoot-errors). Confirme as permissões de ponto de extremidade e o exemplo de solicitação antes de tentar novamente.
2. Verifique se o corpo é uma matriz JSON simples e se `Content-Type` é `application/json;charset=UTF-8`, não o tipo de mídia JSON:API.
3. Nenhuma configuração do administrador ou autor altera esta operação. Use `GET /user` para confirmar a ID do aluno conectado.

### Exemplos

**Antes de testar:** selecione **Aluno** e autorize com `learner:write`. Substitua as IDs por IDs de notificação da sua própria lista.

```http
PUT https://learningmanager.adobe.com/primeapi/v2/users/48213/userNotificationsMarkRead
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/json;charset=UTF-8
```

**Amostra do corpo da solicitação (JSON)**

```json
["5403117", "5403118"]
```

**Verifique o resultado:** uma resposta bem-sucedida está vazia. Liste as notificações com `read=false` e confirme se as IDs não são mais retornadas.

## Ponto de Extremidade 32

**GET /userSettings**

Leia as configurações do aluno conectado. Essa operação retorna um grupo de configurações: as configurações de email não perturbar (DND).

| Contexto | Permissões | Taxa anunciada |
| --- | --- | --- |
| Aluno | aluno:read | 15 rpm |
| Administrador | Sem suporte | Não se aplica |

### Parâmetros

Nenhum parâmetro de caminho, consulta ou corpo. A operação resolve o aluno conectado.

### Resultado

**Êxito:** HTTP 200 com um recurso `userSetting`. Consulte [Configuração do usuário (`userSetting`)](#user-setting-usersetting) para obter os campos. Leia `data.id` (a ID de usuário do aluno seguida por `_setting`) e `data.attributes.dndSetting`. Cada valor DND é um booliano; `true` bloqueia esse tipo de email.

### Resolver um erro de solicitação

1. Verifique o status/mensagem da resposta e siga as etapas correspondentes em [Solucionar erros](#troubleshoot-errors). Confirme as permissões de ponto de extremidade e o exemplo de solicitação antes de tentar novamente.
2. Verifique se o token é um token de aluno com `learner:read`. Um token de administrador não pode ler as configurações de um aluno por meio deste caminho.
3. Nenhuma configuração do administrador ou autor altera esta operação.

### Exemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/userSettings
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Resposta abreviada**

```json
{
  "data": {
    "id": "48213_setting",
    "type": "userSetting",
    "attributes": {
      "type": "dnd",
      "dndSetting": {
        "blockDirectEmail": false,
        "blockDirectReportsEmail": false,
        "blockEscalationEmailToMgr": false,
        "blockSkipLevelReportsEmail": false
      }
    }
  }
}
```

## Ponto de Extremidade 33

**PATCH /userSettings**

Altere as configurações de e-mail não perturbe (DND) do aluno conectado. A atualização é parcial: apenas as configurações enviadas são alteradas.

| Contexto | Permissões | Taxa anunciada |
| --- | --- | --- |
| Aluno | aluno:write | 15 rpm |
| Administrador | Sem suporte | Não se aplica |

### Parâmetros

Nenhum parâmetro de caminho ou consulta; envie o corpo JSON:API-style abaixo.

### Corpo da solicitação

| Propriedade | Necessidade/validação |
| --- | --- |
| `data.id` | Obrigatório. O `id` que `GET /userSettings` retorna: a ID de usuário do aluno conectado seguida por `_setting`. Um `id` ausente retorna HTTP 400 com o título `Data object missing` e a mensagem `userSetting id not found`. Um `id` para outro usuário retorna `USER_MISMATCH` |
| `data.type` | `userSetting` |
| `data.attributes.type` | `dnd` |
| `data.attributes.dndSetting` | Objeto necessário. Envie um ou mais de `blockDirectEmail`, `blockDirectReportsEmail`, `blockEscalationEmailToMgr` e `blockSkipLevelReportsEmail`, cada um como booleano. Somente os valores enviados são alterados |

Um corpo sem um valor DND com suporte foi rejeitado com HTTP 400, o título `Bad request. Check url, params and headers` e a mensagem `Either some of the DND settings are not allowed or request payload not provided`.

### Resultado

**Êxito:** HTTP 200 com o recurso `userSetting` atualizado. Leia `data.attributes.dndSetting` para confirmar os valores.

### Resolver um erro de solicitação

1. Verifique o status/mensagem da resposta e siga as etapas correspondentes em [Solucionar erros](#troubleshoot-errors). Confirme as permissões de ponto de extremidade e o exemplo de solicitação antes de tentar novamente.
2. Leia `GET /userSettings` e copie seu `data.id` no corpo. Enviar booleanos como `true` ou `false`, não cadeias de caracteres.
3. Nenhuma configuração do administrador ou autor altera esta operação. Um token de administrador não pode alterar as configurações de um aluno por meio deste caminho.

### Exemplos

**Antes de testar:** selecione **Aluno** e autorize com `learner:write`. Use o `id` da sua própria resposta `GET /userSettings`.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/userSettings
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Amostra do corpo da solicitação (JSON)**

```json
{
  "data": {
    "id": "48213_setting",
    "type": "userSetting",
    "attributes": {
      "type": "dnd",
      "dndSetting": {
        "blockDirectEmail": true
      }
    }
  }
}
```

**Verifique o resultado:** leia a resposta ou chame `GET /userSettings` e confirme se `blockDirectEmail` é `true` e se os outros valores não foram alterados.

## Ponto de Extremidade 34

**GET /loResourceGrades/{id}**

Leia o resultado de um módulo para o aluno conectado: o tempo gasto, o status de aprovação, o progresso e a pontuação de um recurso de objeto de aprendizado (módulo) em uma inscrição.

| Contexto | Permissões | Taxa anunciada |
| --- | --- | --- |
| Aluno | aluno:read | 15 rpm |
| Administrador | Sem suporte | Não se aplica |

### Parâmetros

| Parâmetro | Localização / tipo | Obrigatório/padrão | Disponível para | Significado/valores permitidos |
| --- | --- | --- | --- | --- |
| `id` | caminho / string | Obrigatório | Aluno | UMA ID `learningObjectResourceGrade`. Leia-o de `data.relationships.loResourceGrades.data[]` de `GET /enrollments/{id}?include=loResourceGrades` (a operação de inscrição do aluno no guia Objeto de Aprendizado). Usar a ID exatamente como foi retornada |

### Comportamento e resultado

**Êxito:** HTTP 200 com um recurso `learningObjectResourceGrade`. Consulte [Nível de recurso (`learningObjectResourceGrade`)](#resource-grade-learningobjectresourcegrade) para os campos e siga `relationships.loResource` para identificar o módulo. Não crie uma ID de nível a partir de outras IDs e não divida uma para localizar seu módulo. Um grau que pertence a outro usuário retorna HTTP 400 com o título `User mismatch` e a mensagem `Requested grade for another user!`. Esta operação não tem parâmetro `include` e é uma leitura: a gravação no nível de administrador no Ponto de Extremidade 21 é uma operação diferente.

### Resolver um erro de solicitação

1. Verifique o status/mensagem da resposta e siga as etapas correspondentes em [Solucionar erros](#troubleshoot-errors). Confirme as permissões de ponto de extremidade e o exemplo de solicitação antes de tentar novamente.
2. Leia a inscrição do aluno novamente com `include=loResourceGrades` e copie a ID de nível do mesmo token de aluno.
3. Peça ao administrador para confirmar a inscrição do aluno na instância desejada. Peça ao autor para verificar o módulo somente quando a inscrição não tiver nota para um módulo esperado.

### Exemplos

**Antes de testar:** selecione **Aluno** e autorize com `learner:read`. Substitua o espaço reservado por uma ID de nível retornada pela própria inscrição do aluno.

```http
GET https://learningmanager.adobe.com/primeapi/v2/loResourceGrades/<grade-id-from-enrollment>
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Resposta abreviada**

```json
{
  "data": {
    "id": "<grade-id-from-enrollment>",
    "type": "learningObjectResourceGrade",
    "attributes": {
      "completed": true,
      "dateCompleted": "2026-11-20T10:15:00.000Z",
      "dateStarted": "2026-11-18T09:05:00.000Z",
      "duration": 2700,
      "hasPassed": true,
      "highestScore": 90,
      "maxScore": 100,
      "progressPercent": 100,
      "score": 90
    }
  }
}
```

## Solução de problemas de erros

Verifique o status da resposta e as informações de erro retornadas com a solicitação. Os detalhes do erro podem aparecer em `code`, `title`, `source.info` ou `meta`; nem todas as respostas contêm os mesmos campos. Corresponda a mensagem às etapas abaixo.

Erros de solicitação de validação normalmente usam HTTP 400, e verificações de função de API usam HTTP 401. As falhas de serviço podem retornar outros status, incluindo HTTP 503; não classifique cada 5xx como uma resposta somente de gateway. Inspect o status HTTP real e os campos de erro disponíveis.

**Importante:** corrija falhas de validação identificáveis antes de tentar novamente. Um HTTP 400 genérico por si só não identifica a causa; inspecione a mensagem e a configuração de destino em vez de assumir que cada falha é permanente. Não repita uma alteração de pontos, de nível, de redefinição ou de inscrição sem verificar o resultado anterior.

### Problema de logon ou token de acesso (`UNAUTHORIZED_ACCESS`, HTTP 401)

1. Verifique se a solicitação inclui `Authorization: Bearer <access-token>` e se o token pertence à conta regional correta. Atualize um token expirado por meio do fluxo OAuth suportado.
2. Um token cujas permissões concedidas não correspondem à função exigida pelo ponto de extremidade também foi rejeitado com HTTP 401. Peça ao **Administrador de Integração** para abrir **Aplicativos**, selecionar o aplicativo e verificar suas permissões de aluno ou administrador. Peça ao **Administrador** para confirmar que a pessoa que autoriza o aplicativo tem a função necessária e uma conta ativa.
3. Ligue para `GET /user` com o token para confirmar o usuário conectado antes de repetir a solicitação original. Um autor não precisa alterar o conteúdo do curso para resolver um problema de token.

### O aplicativo não tem permissão para usar esta operação (HTTP 401 ou HTTP 403)

1. Verifique a tabela de permissões de ponto de extremidade. Um token de aluno não se torna um token de administrador quando você altera uma ID de usuário no URL.
2. Peça ao **Administrador de Integração** para verificar as permissões do aplicativo em **Aplicativos**. Peça ao **Administrador** para confirmar a função de usuário pretendida em **Usuários** e o acesso aprovado para essa integração.
3. Use uma operação com suporte para essa função. Não conceda ao aluno acesso mais amplo apenas para contornar uma restrição de ponto de extremidade.

### O registro está indisponível (`OBJECT_DOESNT_EXIST`, HTTP 400)

1. Verifique o host e a conta regionais e copie a ID de uma resposta de lista autorizada. Use a ID completa e o tipo de recurso correto. Um registro ausente ou oculto retorna HTTP 400 em vez de 404.
2. Peça ao **administrador** para confirmar se o usuário ou item existe na conta e se o aluno tem o acesso pretendido.
3. Peça ao **Autor** para confirmar se o conteúdo foi publicado e se a instância pretendida está disponível. Se o registro for intencionalmente excluído, retirado ou não compartilhado com esse aluno, use o registro disponível apropriado em vez de tentar novamente a mesma ID.

### O usuário e o registro não correspondem (`USER_MISMATCH`, `INCORRECT_FIELD_VALUE` ou uma mensagem de propriedade)

1. Use `GET /user` para identificar o chamador atual. Para autoacesso somente do aluno, use essa ID de usuário. Para uma solicitação do administrador, confirme se o registro da inscrição, medalha ou habilidade pertence ao usuário no URL.
2. Peça ao **Administrador** para confirmar o aluno pretendido em **Usuários** e, quando relevante, a inscrição ou a realização desse aluno. Copie as IDs de registro da API de leitura específica do usuário apropriada em vez de criá-las.
3. Corrija o par usuário/registro e tente novamente. Para o ponto de extremidade de notificações, use a ID do chamador atual mesmo com um token de administrador; uma alteração de função de Autor ou IU não pode remover essa restrição de ponto de extremidade.

### Informações necessárias ausentes (`DATA_OBJECT_MISSING`, `FILED_MISSING`, `MISSING_PARAM` ou parâmetro ausente)

1. Compare a solicitação com o exemplo de ponto final. Forneça os valores de caminho/consulta necessários e a estrutura de corpo correta. Algumas gravações usam um objeto `data`; transações de ponto usam um objeto JSON simples.
2. Para um campo de usuário ausente, peça ao **Administrador** para verificar o perfil necessário e as informações do campo ativo para essa conta. Para informações ausentes do curso ou instância, peça ao **Autor** ou ao **Administrador** para confirmar o conteúdo e a instância desejados.
3. Envie a solicitação corrigida. Não é necessário alterar uma configuração da interface quando o problema é simplesmente um parâmetro ou campo de corpo omitido.

### Um valor ou tipo de dados não é aceito (`FIELD_TYPE_INCORRECT`, `INCORRECT_FIELD_VALUE` ou HTTP 400)

1. Verifique o nome do campo, a capitalização, os valores permitidos e o tipo JSON na tabela de pontos finais. Envie um número como número, um booleano como `true` ou `false` e IDs como cadeias de caracteres.
2. Se o valor vier da configuração da conta, peça ao **Administrador** para confirmar o nome do campo e as opções permitidas. Se se referir a um curso, módulo, habilidade ou instância, peça ao **Autor** para verificar se o item está configurado como esperado.
3. Recupere novas IDs por meio da API de leitura apropriada e tente novamente depois que a solicitação for corrigida. Não altere as configurações da conta não relacionada para fazer um passe de valor inválido.

### Um caminho de informações relacionadas não está disponível (`MODEL_PATH_DOESNT_EXIST`)

1. Remova `include` e confirme se a chamada básica foi bem-sucedida. Verifique se o ponto de extremidade e a função oferecem suporte a `include`.
2. Use os relacionamentos de resposta e o modelo na referência da API Swagger para adicionar um relacionamento de cada vez. Use apenas nomes de relação, não `data`, `included`, nomes de atributo ou IDs.
3. Se o caminho for válido, mas um valor relacionado estiver vazio, peça ao **Autor** para verificar a habilidade, medalha, instância ou associação de conteúdo aplicável. Peça ao **Administrador** para verificar o acesso. Uma alteração de configuração não pode tornar válido um nome de relação sem suporte.

### Um caminho de inclusão é muito longo (`TOO_LONG_MODEL_PATH`)

1. Conte os nomes das relações separadas por ponto em cada caminho de inclusão separado por vírgula. Mantenha cada caminho dentro de sete segmentos.
2. Divida uma solicitação longa em uma inclusão menor e uma chamada de detalhes suportada separadamente. Mantenha a mesma conta e permissões de usuário.
3. Nenhuma alteração na interface do administrador ou autor é necessária para o comprimento do caminho. Confirme o acesso separadamente se a solicitação mais curta ainda não puder recuperar o item relacionado.

### Foram fornecidas muitas IDs (`BAD_REQUEST`; mensagem: o número máximo de IDs que podem ser transmitidas por vez é 10)

1. Contar as IDs enviadas, incluindo as duplicatas. Mantenha cada solicitação em no máximo 10 IDs e use o formato de lista exato exigido pelo endpoint.
2. Remova entradas vazias, colchetes ou aspas de listas de consultas separadas por vírgula. Mantenha matrizes JSON reais somente onde o corpo da solicitação as espera.
3. Divida pesquisas maiores em lotes. Nenhuma configuração de administrador ou autor aumenta esse limite de solicitações.

### O tamanho de página solicitado é muito grande (`PAGE_LIMIT_OVER_MAX`)

1. Defina `page[limit]=10` e tente novamente. Qualquer solicitação com `include` está limitada a 10 registros por página.
2. Mantenha a mesma função, os mesmos filtros e os valores de continuação compatíveis ao ler as páginas subsequentes. Verifique a referência da API do Swagger antes de usar uma página maior sem `include`.
3. Nenhuma configuração de conteúdo precisa ser alterada por um administrador ou autor.

### Campo selecionado não reconhecido (`INCORRECT_FIELD_KEY` ou `INCORRECT_FIELD_VALUE`)

1. Verifique `fields[resourceType]` e os nomes de campo selecionados na referência da API do Swagger. Um atributo é lido de `attributes`; ele não é automaticamente uma relação `include`.
2. Se você estiver trabalhando com campos de usuário personalizados, peça ao **Administrador** para confirmar seus nomes exatos e valores permitidos. Para conteúdo traduzido ausente, peça ao **Autor** para verificar a entrada de idioma do curso ou do Programa de Aprendizado.
3. Corrija a seleção ou remova-a para inspecionar a resposta padrão. Um erro ortográfico ou de tipo de recurso deve ser corrigido na solicitação, não alterando as permissões de um aluno.

### Não há suporte para a ordem de classificação selecionada (`INCORRECT_SORT_FIELD` ou `SORT_FIELD_NOT_SUPPORTED`)

1. Use um dos valores de classificação listados para a extremidade e a função. Não assuma que todos os tipos suportam um sinal de menos à esquerda.
2. Peça ao **Administrador** para verificar a inscrição do aluno e ao **Autor** para verificar as datas da instância relevantes apenas quando os dados esperados estiverem ausentes; uma classificação que não está listada para o ponto de extremidade não pode ser habilitada por uma alteração na interface do usuário.
3. Escolha uma classificação compatível diferente. Alterar o prazo de um curso não ativa uma classificação que não está disponível para esse ponto de extremidade ou função. Em `/users` e na lista de membros do grupo, a classificação `name` será rejeitada, a menos que a classificação de nome herdado esteja habilitada para a conta.

### Os filtros não podem ser combinados (`INCORRECT_FILTER`, `FILED_UNEXPECTED` ou `BAD_REQUEST`)

1. Comece com a chamada básica e adicione filtros, um de cada vez. Siga as regras de ponto de extremidade para tipos de IDs, gamificação e habilidades de interesse.
2. Peça ao **Administrador** para verificar os valores de conta usados pelo filtro, como grupos de usuários ou configurações de gamificação.
3. Use solicitações separadas para seleções incompatíveis. Uma configuração de interface do usuário não pode tornar válida uma combinação de filtros sem suporte.

### O corpo, método ou cabeçalhos da solicitação estão incorretos (HTTP 400; outros status HTTP também podem ocorrer)

HTTP 400 pode usar `Method Not Supported`, `Unsupported Media Types`, `Missing Parameter` ou `Invalid format supplied for attributes/body, please check your input payload`. Corrija a solicitação de acordo com o título e as informações retornados.

1. Verifique o método HTTP, a URL, o cabeçalho `Accept` e o exemplo de solicitação do ponto de extremidade. Para um corpo JSON, use o tipo de conteúdo necessário e um JSON válido.
2. Não mova parâmetros de consulta para um corpo JSON ou adicione um wrapper `data` para uma operação de corpo simples. Verifique os tipos de relacionamento e as IDs de caminho/corpo necessários.
3. Não é necessário alterar o conteúdo do autor ou administrador. Peça ao **Administrador de Integração** para verificar um proxy ou middleware somente se ele estiver regravando o método, cabeçalhos ou corpo.

### As solicitações estão sendo limitadas (HTTP 429)

1. Pausar solicitações e seguir `Retry-After` quando for retornado. Verifique se o limite do ponto de extremidade é por minuto ou por hora.
2. Peça ao **Administrador de Integração** para verificar trabalhos paralelos, sondagem repetida e outros aplicativos usando a mesma conta. Reduza solicitações paralelas e use paginação ou lotes dentro dos limites aceitos.
3. Tente novamente com um atraso limitado. Um autor não precisa alterar o conteúdo de aprendizado. Para uma gravação com um resultado incerto, verifique o resultado antes de enviá-lo novamente.

### Não foi possível concluir a solicitação (`ERROR_OTHER`, `ERROR_INTERNAL`, `CREATION_FAILED` ou HTTP 5xx)

1. Registre o status da resposta, a mensagem de erro e qualquer ID de solicitação. Remova tokens, segredos, URLs assinados e dados pessoais antes de compartilhar diagnósticos.
2. Para uma resposta HTTP 5xx ou um resultado desconhecido após um timeout, verifique se a alteração de usuário, inscrição, grau, redefinição ou pontos já teve efeito antes de repeti-la. Um HTTP 400 com um nome de erro genérico por si só não identifica a causa. Corrija falhas de validação conhecidas antes de tentar novamente. Exemplos são a exclusão de um usuário desconhecido (”Usuário não encontrado.”) e uma solicitação de nível de módulo cujo aluno difere do usuário do caminho. Corrija a solicitação em vez de tentar fazer a solicitação novamente sem alterações.
3. Peça ao **Administrador** para verificar o registro de destino e ao **Autor** para verificar o conteúdo relacionado quando a mensagem identificar um problema de conteúdo. Se o problema continuar, entre em contato com o suporte da Adobe Learning Manager com a solicitação e a resposta ocultas.

### Um usuário já existe ou os valores de perfil necessários são inválidos (`ERROR_GENERIC`)

1. Verifique o email, `userUniqueId` e os campos personalizados necessários. A mesma mensagem, “A ID de e-mail ou a UUID já existe ou há caracteres inválidos nos campos ativos”, abrange um e-mail duplicado, uma ID exclusiva duplicada e caracteres inválidos nos campos ativos. Não tente criar novamente com uma ortografia diferente apenas para ignorar uma identidade existente.
2. Peça ao **Administrador** para pesquisar **Usuários > Internos** e **Usuários > Externos**, inspecionar o perfil correspondente e confirmar os valores corretos do campo ativo. Coordene com o proprietário do RH, diretório, CSV ou conector quando o sistema gerenciar o perfil.
3. Use o usuário existente e uma atualização compatível quando apropriado. Um autor não precisa alterar o conteúdo do curso. Após um tempo limite, confirme se o usuário foi criado antes de enviar outra solicitação de criação.

### Uma atualização de perfil foi rejeitada ou uma alteração não está visível

1. Corresponda `data.id` à ID de usuário da URL e envie apenas campos com suporte para o chamador. Um aluno pode atualizar suas preferências compatíveis, nem todos os campos retornados em um perfil e o PATCH de administrador altera um conjunto diferente de campos (consulte o Ponto de extremidade 8).
2. Peça ao **Administrador** para abrir a exibição **Editar Perfil** do usuário e verificar os valores pretendidos, o status atual da conta, os campos ativos necessários e o sistema que possui esses detalhes. O PATCH nunca altera o status de um usuário; um valor `state` no corpo é ignorado.
3. Leia o perfil novamente após o processamento. Se uma integração de upstream restaurar um valor anterior, resolva o conflito de propriedade de dados. Nenhuma alteração de Autor é necessária para um campo de perfil de usuário ou erro de permissão.

### Uma solicitação de inscrição está bloqueada

1. Confirme o usuário de destino, conclua `loId` e corresponda a `loInstanceId`. Essas operações de inscrição de usuários exigem acesso de administrador; a criação usa parâmetros de consulta, não um corpo JSON.
2. Peça ao **Administrador** para inspecionar a inscrição do aluno no curso pretendido ou na instância do Programa de Aprendizado e verifique todas as restrições de vaga, prazo, aprovação ou conta identificadas pela resposta.
3. Peça ao **Autor** para verificar a publicação, a configuração da instância, o tipo de inscrição e os pré-requisitos. Tente novamente por meio do fluxo de trabalho compatível depois que a configuração pretendida for confirmada. O cancelamento de inscrição de ajuda de tarefa e o PATCH de inscrição fora do curso não são habilitados pela alteração das configurações da interface do usuário.

### A atualização da data de acesso ao curso falha

1. Use a mesma ID de inscrição no URL e no corpo. Forneça `attributes.lastAccessDate` como um carimbo de data/hora ISO 8601 válido até `2038-01-19T03:14:07.000Z`.
2. Peça ao **administrador** para confirmar a inscrição do curso do aluno e a data final pretendida para o acesso ao conteúdo. Esta não é uma última exibição de carimbo de data/hora ou uma atualização geral de conclusão.
3. Corrija a data ou o destino na solicitação e leia novamente a inscrição. Um autor não precisa alterar o conteúdo do curso para corrigir uma data malformada ou um tipo de objeto de aprendizado não suportado.

### Uma redefinição de módulo foi rejeitada

1. Use um curso e seu `loResourceId` atual. Em uma solicitação de aluno, use a ID do próprio chamador (caso contrário, `BAD_REQUEST` “ID de usuário inválida”) e forneça `i_qp_reset`, `i_qp_started_time` em segundos de época e `close`. Para uma solicitação de administrador, os nomes de erro `UNENROLLED_COURSE`, `COURSE_MODULE_MISMATCH` e `MODULE_RESET_NON_EXCLUSIVE_COURSE` apontam para a inscrição ausente, um módulo que não está na lista de módulos atual do curso e um curso que pertence a um Programa de Aprendizado ou certificação.
2. Peça ao **Administrador** para confirmar se o aluno está inscrito, se o módulo selecionado pertence a essa instância do curso e se a ação de redefinição está disponível para essa inscrição. Verifique se o curso faz parte de um programa de aprendizado ou certificação e se várias tentativas estão desativadas ou esgotadas.
3. Peça ao **Autor** para confirmar a versão do módulo e as configurações relevantes de redefinição/várias tentativas. Não altere a conclusão ou a associação simplesmente para ignorar uma restrição de redefinição. Verifique a tentativa atual antes de repetir uma solicitação de redefinição incerta e leia o corpo da resposta, não apenas o status.

### Um nível de módulo foi rejeitado ou o progresso não foi o esperado

1. Corresponda o caminho do aluno à relação `learner` e use as IDs corretas `course`, `module` e, para inscrição em várias instâncias, `courseInstance`. Forneça as pontuações e os indicadores de nível pretendidos completos. Um aluno no corpo que difere do usuário do caminho retorna HTTP 400 (`ERROR_INTERNAL`) antes de qualquer coisa ser gravada; corrija-o em vez de tentar novamente.
2. Peça ao **Administrador** para confirmar a inscrição do aluno na instância selecionada. Peça ao **Autor** para verificar a versão do módulo, os requisitos de conclusão, os critérios de aprovação e as configurações do catálogo de notas, onde aplicável.
3. Leia o grau ou a inscrição processada antes de tentar novamente. O identificador na resposta não é uma ID de nível salva e não significa que todos os cursos, habilidades, medalhas e notificações já foram atualizados. Se a atribuição de origem for usada, forneça os dois parâmetros de origem suportados juntos.

### Os pontos de gamificação são rejeitados, ausentes ou duplicados

1. Para pontos externos, envie JSON simples com `userId`, um carimbo de data/hora ISO válido em `eventTime`, inteiro `points` de 1 a 100000 e um `source` de no máximo 128 caracteres. Verifique você mesmo `eventTime`, pois a API registra um valor inanalisável em 1970-01-01 em vez de rejeitá-lo. Para resgate, envie o valor `pointsToBeRedeemed` aprovado no corpo plano necessário.
2. Peça ao **Administrador** para verificar as **Configurações de gamificação**, incluindo o **Recurso de gamificação**, escopo e configurações de confidencialidade para o aluno interno ou externo pretendido. Compare os pontos do ALM do aluno com os registros de premiação externa.
3. Verifique se o prêmio ou resgate anterior já foi aplicado antes de reenviá-lo. Mantenha sua própria referência de evento/resgate para evitar duplicações. Um autor não precisa alterar o conteúdo de aprendizado para corrigir o formato de solicitação de pontos ou recompensar a autorização.

### Interesses de habilidade ou habilidades adquiridas estão ausentes

1. Use `filter.skillInterestTypes=ADMIN_DEFINED` ou `INDUSTRY_ALIGNED` para interesses e a própria ID do chamador para solicitações do aluno. Leia `userSkills` separadamente quando precisar de conquista ou progresso.
2. Peça ao **administrador** para verificar as definições de habilidades da conta e se as habilidades alinhadas ao setor estão disponíveis para os alunos (quando não estiverem, a solicitação retornará `EXTERNAL_SKILLS_UNSUPPORTED`). Para obter uma habilidade adquirida, peça ao **Autor** para verificar o nível de habilidade e os créditos atribuídos ao conteúdo concluído.
3. Repita a leitura correta após confirmar o resultado da aprendizagem. Um interesse por si só não concede créditos nem prova que um nível de habilidade foi alcançado.

### As notificações estão ausentes ou a solicitação do usuário errada falha

1. Use `GET /user` e solicite notificações para a mesma ID de usuário, inclusive com um token de administrador. Marque `read`, `announcementsOnly`, `language` e os canais selecionados.
2. Peça ao **Administrador** para verificar a notificação ou o público do comunicado relevante para o evento. Para saber o tempo de lembrete do curso, peça ao **Administrador** ou ao **Autor** para verificar os **Alertas de notificação** na instância do curso pretendido.
3. Use um cursor retornado e verifique se há páginas repetidas. Uma alteração de função de interface do usuário não pode fazer este ponto de extremidade ler a caixa de entrada de outro usuário e as notificações de listagem não os marcam como lidos ou enviados.

### Uma solicitação de autoatendimento do aluno é rejeitada (avatar, calendário, atualização de notificação, configurações ou nível de recurso)

1. Verifique o corpo para a operação. O carregamento do avatar pega um objeto JSON simples com `imageUrl`. Uma atualização de notificação leva um corpo JSON:API-style com `attributes.read`. Mark-read usa uma matriz JSON simples com `Content-Type: application/json;charset=UTF-8`. Uma atualização de configurações assume `data.id` na forma `<userId>_setting` e um objeto `dndSetting` com pelo menos um booliano.
2. Use a ID do aluno conectado. Um usuário diferente retorna `Unauthorized Access` para uma atualização de notificação e `USER_MISMATCH` para mark-read, uma atualização de configurações e um nível de recurso. Um token de administrador não é aceito por essas operações.
3. Para o calendário, envie uma janela e siga suas regras: `year` precisa de `month`, `currentMonthOnly` não está combinado com `month`, `year` ou `quarter` e `month` não está combinado com `quarter`. Peça ao **Administrador** para verificar as inscrições do aluno, o acesso ao catálogo e a data de início financeira. Nenhuma alteração de autor é necessária para um erro de formato de solicitação.

### Exemplos de resposta

Use o status HTTP e todos os detalhes da resposta para escolher as etapas apropriadas de solução de problemas. O exemplo abaixo mostra uma resposta de erro. Uma resposta vazia bem-sucedida não precisa ser analisada como JSON.

```json
{
  "status": "BAD_REQUEST",
  "code": "OBJECT_DOESNT_EXIST",
  "title": "Object doesn't exist",
  "source": {"info": "48213"}
}
```

## Observações importantes sobre o uso

1. As operações do usuário têm permissões diferentes. Algumas são somente do administrador e várias operações do aluno são limitadas às próprias informações do chamador. Verifique cada ponto de extremidade antes de escolher as permissões do aplicativo.
2. **O administrador não é uma substituição de dados ilimitada.** As notificações são somente automáticas mesmo em admin:read; as verificações de propriedade de registro/usuário ainda se aplicam a inscrições, habilidades e medalhas.
3. **Escopos de leitura listados em uma operação de redefinição não tornam a redefinição segura.** Classifique-o por sua alteração e use um fluxo de trabalho explicitamente autorizado.
4. **Modelos de leitura não são listas de permissões de gravação.** Um PATCH de perfil do aluno não pode ser construído editando campos de usuário retornados arbitrariamente.
5. **Questões de usuário atual versus usuário de destino.** /user não tem destino de caminho. /users/{id} é uma leitura explicitamente direcionada com verificações de visibilidade.
6. **Populações internas/externas não são intercambiáveis.** A visibilidade do aluno externo pode ser vinculada ao perfil de inscrição e POST /users cria SOMENTE INTERNO.
7. **A descoberta de usuário pode retornar êxito vazio intencionalmente.** As regras de gamificação da conta/visibilidade social e população podem restringir a listagem dos alunos independentemente de autenticação válida.
8. **Campos de usuário de mesmo nível estão redigidos.** Uma lista de campos compartilhados na referência de API não garante ao aluno acesso a e-mail, ID exclusiva, funções, campos ativos/personalizados, perfil, local/fuso horário, última data de logon ou gerente para outro usuário. O relacionamento da conta não foi redigido.
9. **Os campos ativos são configuração de conta.** Os nomes/valores dos campos, a capacidade de edição, os identificadores obrigatórios e a propriedade upstream diferem; a carga de uma conta não é a lista de campos de outra.
10. **o PATCH nunca altera o status e as duas funções editam campos diferentes.** Um valor `state` é ignorado. O PATCH do administrador não é um superconjunto do PATCH do aluno e o processamento de campo assíncrono condicional é um motivo para a leitura de volta em vez de uma suposição de atualizações parciais atômicas.
11. **Todos os cinco caminhos de registro de usuário são somente de administrador.** Uma self userId não as converte em pontos de extremidade do aluno.
12. **A criação de registro usa parâmetros de consulta.** Um corpo JSON copiado de uma API diferente pode ser ignorado ou falhar a associação.
13. **O PATCH de inscrição é apenas lastAccessDate de curso.** Esse campo é a data de término do acesso ao conteúdo, não a última atividade, o progresso, a pontuação ou o estado de conclusão.
14. **As operações de inscrição de ajuda de tarefa não são simétricas.** Ser listável/criável por meio de um caminho de inscrição genérico não oferece suporte ao cancelamento de inscrição de ajuda de tarefa.
15. **Várias instâncias exigem identidade explícita.** Uma inscrição de OA principal não é o histórico completo de várias instâncias. A atribuição de nível de módulo precisa de courseInstance para inscrição em várias instâncias. Uma inscrição adicional precisa de `allowMultiEnrollment=true` na operação do administrador, tem sua própria ID de inscrição e não está na lista padrão. A remoção da inscrição principal pode promover uma inscrição adicional.
16. **A redefinição do módulo é somente do curso e específica da função.** O aluno controla se as marcas de referência da API opcionais são obrigatórias na prática; a redefinição do administrador rejeita cursos que fazem parte de um programa de aprendizado ou certificação.
17. **O grau do módulo não é parcial.** Os sinalizadores/pontuações ausentes se tornam falsos/zero. Crie um estado pretendido completo e use as relações exatas course/module/courseInstance.
18. **A resposta de nível ecoa a solicitação.** Seu identificador não é uma ID de grau salva, uma transcrição recalculada ou prova de que cada medalha/habilidade/notificação downstream esteja imediatamente visível.
19. **Os interesses não são conquistas.** skillInterests e userSkills respondem a perguntas diferentes; o suporte alinhado ao setor é uma dependência e o tipo de interesse é obrigatório.
20. **A paginação da lista de medalhas difere por função.** Deslocamento do aluno, cursor do administrador; emblemas por LO são somente do administrador e relatam “sem prêmio” como HTTP 400. Nenhum cursor deve ser descrito como uma posição salva para uma sincronização posterior.
21. **Asserções não são downloads.** assertionUrl aponta para JSON, não para uma imagem ou PDF feita bake. A arte é uma definição de medalha, não é automaticamente uma credencial para download específica do aluno.
22. **A GET de notificação é somente leitura.** Ele não marca mensagens de leitura ou envio; um fluxo de notificação não é um razão de conclusão/prêmio canônico.
23. **Cursores de notificação malformados podem repetir dados.** Um cursor não numérico é redefinido para a primeira página; proteja localmente e detecte a continuação repetida.
24. **Os erros de escopo/visibilidade podem ser 400.** Nem toda condição de autorização adjacente usa 401, e registros ausentes geralmente não usam 404.
25. **As formas de resposta a erros variam.** Manipula código/título/origem de nível superior, diagnósticos de metadados, gravações bem-sucedidas em branco e gateways não-JSON.
26. **Os arremates de página publicados e o comportamento real podem diferir.** Use 10 portavelmente; algumas listas aceitam até 100 sem inclusão e qualquer solicitação com inclusão está limitada a 10. As IDs de lote permanecem separadas.
27. **As taxas têm unidades.** 500 rpm é muito mais estreita do que 500 rpm. Não coloque uma exportação por usuário em paralelo como se cada ponto de extremidade compartilhasse uma cota.
28. **Os eventos de ponto externo são sensíveis a duplicatas.** Nenhuma propriedade de chave de prevenção duplicada/ID de evento está estabelecida aqui; carimbo de data/hora/origem não são uma garantia de eliminação de duplicatas.
29. **O resgate não é um definidor de saldo total.** Manter aprovação/cumprimento de premiação e um log de processamento; não usar valores negativos/ambíguos como uma API de redefinição de pontos.
30. **Excluir não é limpar.** A remoção do usuário é uma exclusão reversível e não uma promessa de eliminação irreversível de informações sobre identidade, relatórios, histórico de aprendizagem ou todos os sistemas conectados.
31. **A criação não concluiu o registro.** Um registro criado não é prova de verificação de email, logon, integração concluída ou direito de conteúdo automático.
32. **A descoberta de conta de email não é autenticação.** Uma associação de conta não estabelece um usuário conectado nem autoriza a leitura do perfil dessa pessoa.
33. **Os prêmios configurados e os prêmios ganhos reais são diferentes.** Uma medalha/habilidade na configuração do curso não é prova de que um usuário a ganhou; escrever uma nota pode ter efeitos downstream regidos por regras de conclusão.
34. **Modelos de leitura atrasados precisam de verificações de resultados.** Processamento de campo de conta, relatórios, cache e realizações não precisam ser atualizados ao mesmo tempo; nenhum compromisso de propagação universal é publicado aqui.
35. **As operações de autoatendimento do aluno são somente do aluno.** Avatar, calendário, detalhes de notificação, atualização de notificação, leitura de marca, configurações e leituras de nível de recurso (Pontos de extremidade 26 a 34) não estão disponíveis no contexto de administrador. Um token de administrador não pode agir em nome de um aluno por meio dele.
36. **Algumas das novas gravações não retornam corpo.** A atualização da notificação e o retorno de mark-read HTTP 204. O upload e a remoção de avatar retornam o recurso do usuário e a atualização de configurações retorna a configuração. Não exija JSON de um 204.
37. **Marcar-leitura não é JSON:API.** Ele usa uma matriz JSON simples com o tipo de conteúdo `application/json`, diferentemente das outras operações de gravação neste guia.
38. **O calendário é uma janela, não um feed.** Ele não tem paginação; escolha um mês, trimestre, ano com mês ou mês atual. Uma lista vazia não é prova de nenhuma sessão.

### Comportamento da interface do usuário versus comportamento da API

| Observação da interface do usuário | Interpretação da API | Ação correta |
| --- | --- | --- |
| O administrador pode criar perfis de registro externos | POST /users ainda aceita apenas INTERNAL | Usar o fluxo de trabalho de integração externo compatível |
| A interface mostra o nome de um colega | O perfil do aluno ainda pode redigir campos personalizados/de e-mail | Renderizar campos opcionais e respeitar a privacidade de pares |
| O usuário pode editar as preferências de perfil selecionadas | O PATCH do aluno não é uma edição arbitrária de perfil do administrador | Usar o conjunto de campos específicos da função e o recurso de autoatualização configurado |
| A interface oferece muitas ações de inscrição | Esses caminhos têm escopos de administrador e limitações específicas de tipo | Usar a operação autorizada real e validar a identidade da instância |
| A interface exibe a atividade do “último acesso” | Última data de acesso da inscrição na API aqui significa data de término do acesso | Usar um campo de atividade/relatório compatível separadamente para a última exibição |
| O aluno vê várias tentativas | Controles de redefinição do aluno gerenciam o comportamento de tentativa/novo | Usar segundos de época real e corrigir precedência de fechamento |
| O administrador tem uma opção de redefinição | A inscrição no curso/módulo/versão e as verificações do Programa de aprendizado ou da certificação ainda podem rejeitar a chamada da API | Verificar pré-requisitos antes de oferecer a redefinição |
| A interface mostra uma habilidade como um interesse | Pode não ser alcançado e pode não ter data | Ler skillInterests separadamente de userSkills |
| A interface do usuário baixa um PDF/imagem de medalha | userBadge retorna a URL da asserção e a definição relacionada | Não substitua asserção JSON para download de interface |
| O administrador pode ver os dados organizacionais | O ponto de extremidade de notificações ainda verifica a ID de autousuário | Não criar um proxy de caixa de entrada de usuário arbitrário |
| A interface atualiza uma exibição de pontos/recompensas | O prêmio e o resgate externos são escritos distintos | Manter um diário de eventos/resgates e verificar o resultado de resultados ambíguos |
| A interface do usuário tem gerenciamento de exclusão/limpeza | O usuário do DELETE é uma exclusão reversível, não um fluxo de trabalho de remoção documentado | Seguir ações compatíveis de ciclo de vida/retenção |

## Crie fluxos de trabalho comuns

### Perfil e painel do aluno autenticado

1. Bootstrap a identidade com GET /user e mantenha o contexto real de chamador/conta.
2. Recupere dados de emblema, interesse de habilidade, habilidade, grupo e notificação usando a paginação específica da função e os filtros necessários de cada ponto de extremidade.
3. Mantenha o interesse versus a conquista e a definição da medalha versus o prêmio recebido distintos.
4. Renderizar normalmente campos ausentes/censurados e listas vazias; inspecionar erros de carregamento parcial.
5. Atualize apenas as preferências de aluno com suporte por meio de PATCH /users/{id} usando a própria ID do chamador; leia novamente os valores afetados pelo processamento de campo assíncrono/configurado.

**Dependências:** aluno autenticado licenciado, recursos de conta, interesses/grupos/conteúdo configurados. **Evite:** credenciais de administrador no código do navegador, seletores de usuário arbitrários, um esquema de paginação copiado em todos os lugares e campos de atividade/realização fabricados.

### Provisionamento controlado de usuários internos

1. Determine a fonte de identidade oficial e um mapeamento estável de pessoas do lado da integração.
2. Crie POST /users sem data.id e os valores INTERNAL/name/email necessários, além dos campos de conta obrigatórios compatíveis.
3. Em caso de sucesso, mantenha a ID do ALM retornada. Realize atualizações de gerente/campo/perfil com suporte separado somente quando autorizado e de propriedade dessa integração.
4. Após um tempo limite, resolva se o registro já existe antes de tentar novamente. Não altere o e-mail/UUID casualmente para “fazer a criação funcionar”.
5. Verifique o registro/logon/direito separadamente; um recurso de usuário retornado não conclui todas as tarefas de integração.

**Dependências:** política ative-field/unique-ID, gerente válido, propriedade do conector de identidade, permissões OAuth. **Evite:** tratar o POST como uma API de registro externo ou de adição ou atualização.

### Lista administrativa e auditoria de grupo

1. Use as leituras de usuário administrador e membro do grupo; mantenha as solicitações de diretório e filtro de gamificação separadas.
2. Percorra páginas com os limites de continuação/deslocamento reais compatíveis e a classificação de ID atual.
3. Compare a associação de grupo e o estado do usuário sem somar duplicatas como pessoas distintas.
4. Manipular alterações de ciclo de vida e registros excluídos/ocultos deliberadamente; não chamar uma varredura de leitura de um feed de exclusão durável.
5. Redija campos pessoais/personalizados em registros/exportações e acesso ao relatório de escopo.

**Dependências:** IDs de grupo válidas, permissões de conta, política de retenção/privacidade. **Evite:** uma exportação de diretório de aluno, suposições de classificação de nome obsoletas e o tratamento de grupos readOnly como diretamente editáveis.

### Atribua um curso e verifique a inscrição real da instância

1. Descubra o curso desejado e suas instâncias por meio de APIs de conteúdo.
2. Valide o usuário/conta de destino e a política de atribuição; escolha explicitamente o comportamento allowMultiEnrollment. Use `true` apenas para adicionar uma inscrição em uma segunda instância para um aluno que já tenha uma inscrição principal ativa no curso.
3. POST os parâmetros de consulta de registro de administrador.
4. Persista a ID de inscrição retornada, leia-a com as inclusões de learningObject/loInstance e inspecione seu estado real.
5. Verifique a inscrição atual antes de reenviar uma atribuição ambígua. Mantenha as alterações de conclusão/notas do curso e prazo de acesso ao conteúdo separadas da atribuição.

**Dependências:** publicação, configuração de instância, validade do usuário, licenças/prazos/política, configuração de várias inscrições. **Evite:** identificações de instância adivinhadas e o tratamento de 200 como prova de uma nova inscrição concluída.

### Alterar uma janela de acesso ao curso

1. Leia a inscrição do usuário correto e confirme se o destino é uma inscrição no curso.
2. Obtenha aprovação para a data de término de acesso de conteúdo pretendida.
3. PATCH lastAccessDate com URL/ID de corpo correspondente e um carimbo de data/hora ISO válido dentro do limite de 2038.
4. Leia a data; não inferir uma alteração em completionDeadline ou na última atividade visualizada.

**Dependências:** autorização de conta e política de acesso pretendida. **Evite:** campos de progresso/conclusão arbitrários e destinos fora do curso.

### Ingestão de grau de módulo externo

1. Mapeie o aluno externo, o curso, a instância do curso e o módulo para as identidades exatas de recursos de nível suportados.
2. Leia/construa o estado completo pretendido de sinalizador/pontuação/carimbo de data/hora; não emita cargas parciais somente de pontuação.
3. Forneça os relacionamentos do aluno/módulo/curso e a instância necessária para a inscrição em várias instâncias.
4. Publique com atribuição de origem autorizada somente quando ambos os parâmetros de origem compatíveis forem necessários.
5. Verificar inscrição/nível/relatório após o processamento; a carga/ID da resposta não é uma transcrição recalculada autoritativa.

**Dependências:** inscrição, versão de conteúdo correta, regras de conclusão/gradebook, autoridade de gravação. **Evite:** repetição cega, instância incorreta e tratamento da ingestão de nota como um atalho de emissão de medalha.

### Fluxo de trabalho de suporte para redefinição segura

1. Verifique o aluno/inscrição, a versão do recurso/módulo do curso, a tentativa atual e a política de redefinição permitida.
2. Distinguir controles de fechamento/novo da tentativa do aluno da redefinição administrativa.
3. Para o fluxo do aluno, forneça segundos da época real e booleanos explícitos; entenda a precedência próxima.
4. Para o fluxo do administrador, verifique a restrição do curso de programa de aprendizado/certificação e as configurações de tentativa (várias tentativas desativadas ou esgotadas).
5. Confirme o progresso/resultado da tentativa antes de qualquer repetição; mantenha uma trilha de auditoria oculta da intenção de redefinição aprovada.

**Dependências:** destino somente do curso, registro válido, conta/conteúdo redefinir/tentar configuração. **Evite:** tratar a redefinição como somente leitura devido aos seus escopos de leitura e carimbos de data/hora fabricados.

### Ponte de evento de gamificação externa

1. Valide eventos externos confiáveis usando uma ID de evento externo estável no seu próprio sistema.
2. Manter um log durável de desduplicação/processamento; registrar exatamente o aluno, a hora, os pontos e a origem.
3. Envie um JSON simples com todos os quatro campos, pontos inteiros 1..100000, origem &lt;=128 caracteres e um carimbo de data/hora de evento válido que você mesmo validou (a API aceita um tempo inanalisável).
4. Marcar resultados incertos para verificações de resultados, em vez de repetição imediata.
5. Mantenha os prêmios por pontos separados do resgate, da pontuação de tarefas nativas, das habilidades, das medalhas e da conclusão do aprendizado.

**Dependências:** autorização de recompensa, configuração de gamificação de conta, aluno de destino válido. **Evite:** presumindo que source+timestamp seja uma chave de prevenção duplicada suportada pelo servidor.

### Resgate de recompensa autorizado

1. Autentique/autorize o solicitante e premie a seleção em um back-end confiável.
2. Verifique o saldo/política da conta compatível e crie seu próprio registro de intenção de resgate.
3. Envie o campo pointsToBeRedeem obrigatório em admin:write.
4. Aceite uma resposta vazia bem-sucedida, verifique o atendimento e aponte os resultados por meio do fluxo de trabalho compatível.
5. Nunca faça um resgate duplo após um tempo limite sem verificar se a ação anterior foi aplicada.

**Dependências:** política de recompensa/equilíbrio, administração segura, manutenção de registros e requisitos de privacidade. **Evite:** IDs de usuário arbitrárias fornecidas pelo cliente, truques de pontos negativos ou uma expectativa total retornada que não esteja na referência da API.

### Compartilhamento de credenciais sem expor o diretório de usuário

1. Use leituras de auto/administrador autorizadas para resolver a userBadge e a definição reais.
2. Adicione include=learner somente quando um nome autorizado for necessário e permitido.
3. Vincule uma referência de compartilhamento a um aluno/prêmio autorizado; publique apenas campos de exibição aprovados.
4. Dar suporte à expiração/revogação e usar a verificação do emissor/provedor para validade.
5. Não exponha um proxy anônimo de token de administrador ou um feed de aluno genérico; confirme se o compartilhamento externo pretendido é suportado.

**Dependências:** consentimento, prêmio legítimo, controles de privacidade, verificação do provedor. **Evite:** divulgação completa de usuários incluídos, suposições de asserção como PDF e IDs de prêmio público irrestritas.

### Trabalhar com as notificações de um aluno

1. Liste as notificações do aluno conectado (Ponto de extremidade 22), por exemplo, com `read=false`, e mantenha as IDs retornadas.
2. Abra uma notificação por sua ID (Ponto de extremidade 29) quando o aplicativo precisar da mensagem completa e suas referências.
3. Quando o aluno lê ou age nele, envie `PATCH` (Ponto de extremidade 30) com `read` e, se relevante, `actionTaken`. Para limpar um lote, envie um `PUT` (Ponto de Extremidade 31) com uma matriz JSON de IDs.
4. Liste as notificações com `read=false` novamente para confirmar o resultado. Trate o HTTP 204 como sucesso e não analise um corpo.

**Dependências:** um token de aluno com `learner:read` e `learner:write` e a ID do aluno conectado de `GET /user`. **Evite:** um token de administrador, uma ID de usuário no caminho de detalhes de notificação e uma solicitação de leitura de marca por notificação.

## Resolver problemas e preparar para iniciar

### Tabela de solução de problemas

| Sintoma | Explicação/ação provável |
| --- | --- |
| A solicitação de inscrição do aluno falha mesmo com a própria ID | Esses cinco caminhos de inscrição de usuário são somente de administrador |
| Falha nas notificações do administrador para outro usuário | A verificação somente automática se aplica a ambas as funções |
| /users retorna uma lista de alunos vazia | A visibilidade pode depender da gamificação/redes sociais e população de usuários; não falha automática de token |
| Email/funções/gerente de outro usuário ausente | Redação entre alunos e campos; a lista de campos compartilhados não garante esses valores |
| falha na consulta do usuário ids | Lote > 10 ou combinado com filtro/userId; separe a pesquisa direta das exibições de gamificação. Cada valor deve ser uma ID de usuário, email:<address> ou uuid:<unique ID>, com : codificado como %3A na URL |
| gamificationAll falha como administrador | Está disponível somente no contexto do aluno, apesar de aparecer na lista de campos do administrador |
| Falha na classificação de nome | Rejeitado por padrão; usar o id/- id onde foi publicado |
| O deslocamento grande falha | /users teto de deslocamento (500 por padrão, pode diferir por conta); use a paginação do cursor com sort=id para administradores |
| A criação do usuário falha com EXTERNO | Operação somente INTERNA; usar integração externa suportada |
| A criação mínima de usuários ainda falha | Campos ativos necessários à conta, UUID, colisão de identidade, gerente ou política upstream |
| As alterações de perfil desaparecem mais tarde | Outra origem de RH/diretório/conector pode possuir e substituir campos |
| O PATCH do aluno ignora os campos de administrador copiados | Subconjunto editável estreito; modelo legível não é gravação de lista de campos aprovados |
| O PATCH não alterou o status do usuário | O PATCH ignora o estado; o status não pode ser alterado com esta operação |
| Campos ativos atualizados não refletidos imediatamente | Processamento/cache assíncrono condicional; releitura sem supor um atraso fixo |
| O usuário do DELETE tem êxito, mas a análise JSON falha | 204 explícitos/nenhum conteúdo na API |
| O usuário DELETE retorna 400 “Usuário não encontrado.” | ID de usuário desconhecida; a condição não é temporária, portanto, corrija o ID |
| O cancelamento da inscrição não retorna nenhum dado | O corpo vazio com êxito pode ser normal; não requer dados JSON:API |
| O cancelamento de inscrição do jobAid falha | Explicitamente não suportado por esta API |
| Cursos ausentes na lista de inscrição do administrador | Por padrão, oculta cursos realizados por meio do Programa de aprendizado ou de inscrições de certificação e Programas de aprendizado aninhados em outros programas; também podem estar ausentes inscrições extras criadas com allowMultiEnrollment=true |
| O PATCH de inscrição de pontuação/progresso não faz nada | A alteração suportada é apenas lastAccessDate do curso |
| lastAccessDate parece diferente da última atividade da interface do usuário | Significa data de término do acesso ao conteúdo, não visualizada pela última vez |
| Data do PATCH de inscrição rejeitada | Formato ISO obrigatório / limite superior 2038-01-19T03:14:07.000Z |
| Falha na redefinição sem booleanos/tempo do aluno | A referência da API as marca como opcionais, mas as solicitações do aluno as exigem |
| Redefinir rejeita um curso visível | Registro/módulo/versão, destino fora do curso ou Programa de aprendizado/restrição de certificação |
| Tempo de tentativa incorreto após redefinição | A época milissegundos foi enviada em vez de segundos, o tempo fabricado ou a precedência de fechamento não foi compreendida |
| Falha na lista de interesses de habilidade | Filtro ADMIN\_DEFINED/INDUSTRY\_ALIGNED necessário ausente ou com recurso desativado |
| Existem interesses, mas não há data de obtenção de habilidades | O interesse não é uma habilidade obtida; inspecionar userSkills separadamente |
| A paginação da lista de medalhas difere por token | Deslocamento do aluno versus cursor do administrador |
| A chamada de medalha por LO retorna 400 “Não existe medalha de usuário...” | O usuário não tem prêmio para esse objeto de aprendizado ou o loId não tem seu prefixo de tipo (por exemplo, curso:77341) |
| Downloads de JSON de asserção de medalha | Esperado; não é uma imagem/PDF feita bake |
| ID de habilidade/medalha do usuário rejeitada sob administrador | O registro ainda deve pertencer ao usuário/conta de destino |
| A notificação da primeira página se repete | Um cursor não numérico é redefinido para zero; valida e detecta a repetição |
| A solicitação de calendário retorna 400 | `year` precisa de `month`; `currentMonthOnly` não é combinado com `month`, `year` ou `quarter`; `month` não é combinado com `quarter`; uma janela com mais de 2 anos de antecedência é rejeitada |
| A lista de calendários está vazia | Uma lista vazia não é prova de nenhuma sessão: verifique a janela, `filter.catalogIds`, `filter.allSessions` e as inscrições do aluno |
| O carregamento de avatar retorna 400 com `Missing attribute imageUrl in the request body` | Enviar um objeto JSON simples com um `imageUrl` não vazio |
| O PATCH de notificação ou leitura de marca não retorna nenhum corpo | HTTP 204 é a resposta de sucesso; não analise JSON |
| Marcar leitura ou atualização de configurações rejeitada com incompatibilidade de usuário | Use a ID do aluno conectado; para configurações, `data.id` é `<userId>_setting` |
| A inscrição adicional não foi criada | O POST do administrador precisa de `allowMultiEnrollment=true`, uma inscrição primária ativa em outra instância, um curso que permita várias inscrições e uma instância que torne a inscrição ativa imediatamente |
| Um evento de notificação está ausente | O canal/configuração/geração/filtro/histórico não é uma garantia completa do histórico de aprendizagem |
| A gravação de nível redefine os sinalizadores/pontuações inesperadamente | Campos omitidos mapeados para falso/zero; construir estado pretendido completo |
| O grau retornou uma ID, mas a conclusão de downstream é diferente | A resposta ecoa a solicitação; verifique a inscrição/nível/relatório processado |
| Nível de várias instâncias aplicado ao contexto errado | Identidade de módulo ou courseInstance ausente/incorreta |
| Pontos resgatados/externos duplicados | A solicitação ambígua foi repetida sem verificações de resultados; nenhuma prevenção duplicada é estabelecida na referência da API |
| Pontos externos mostram uma data de 1970 | A API aceita um eventTime não analisável e o registra em 1970-01-01; aplicar validação de entrada local rigorosa |
| Corpo de pontos externos rejeitado | Forma simples, todos os quatro campos, inteiro 1..100000, origem &lt;=128, string userId e origem |
| Êxito vazio confundido com erro | Ponto de extremidade sem corpo de resposta; decodifique o corpo somente quando não estiver vazio |
| 400 usado em vez do esperado 404/409 | Mapeamento de erros do aplicativo; inspecionar código/título/origem/meta disponível |
| O erro de gateway não JSON trava o cliente | Preservar diagnósticos de status/redigidos antes de analisar suposições |
| Limitações de exportação do administrador rapidamente | Verificar o rph em comparação ao rpm e cotas compartilhadas; solicitações de ritmo |

### Antes de começar a transmissão

Use a seguinte lista de verificação em uma conta de teste que representa os fluxos de trabalho de aluno e administrador pretendidos.

- [ ] Corrija a conta regional, as permissões/funções efetivas OAuth e o uso do aluno licenciado.
- [ ] Alunos internos e externos separados, incluindo diferentes perfis externos, além de exemplos de autor/professor quando relevante para a visibilidade.
- [ ] Autoperfil, perfil de mesmo nível permitido, par oculto, perfil do administrador e verificações de redação de campos confidenciais.
- [ ] grupos válidos/inválidos, grupos derivados de regra/somente leitura, grupos direcionados a comunicado e pelo menos duas páginas de usuários/membros.
- [ ] Pesquisa de usuário com IDs por ID de usuário, email:<address> e uuid:<unique ID>, incluindo uma lista mista e um valor desconhecido.
- [ ] Usuário criado com campos/identificadores ativos obrigatórios, identidade duplicada, email inválido, ID fornecida proibida e rejeição EXTERNA.
- [ ] Lista de campos aprovados pelo administrador versus PATCH do aluno, incompatibilidade de ID de caminho/corpo, confirmação de que o PATCH não altera o status, a propriedade de sincronização upstream e o comportamento de leitura.
- [ ] usuário DELETE em uma correção descartável, manipulação esperada em 204 e política de limpeza/retenção explicitamente separada.
- [ ] inscrição Course/learningProgram/certification/jobAid lê com tipos LO explícitos; comportamento padrão do curso verificado.
- [ ] IDs de OA/instância válidas e incompatíveis; propriedade exata de usuário/inscrição; seleção de inscrição de várias instâncias.
- [ ] curso de DELETE de inscrição versus jobAid sem suporte; manipulação de resposta vazia-bem-sucedida.
- [ ] atualização de lastAccessDate de curso, formato inválido, limite acima de 2038, validação de igualdade de corpo/URL e rejeição de destinos não relacionados ao curso.
- [ ] O aluno foi redefinido com booleanos/segundos necessários, teve precedência fechada, registro inválido, módulo/versão corretos e restrições de programa de aprendizado/certificação do administrador.
- [ ] consultas de interesses ADMIN\_DEFINED e INDUSTRY\_ALIGNED habilitadas/desabilitadas, autorestrições e interesse versus distinção de habilidade obtida.
- [ ] Deslocamento da medalha do aluno e cursor da medalha de administrador; lotes de prêmios/habilidades válidos e de proprietário incorreto; chamada de medalha por LO com uma loId prefixada, com e sem uma premiação.
- [ ] Comportamento de notificação próprio versus outro usuário em funções, filtros de canal, localização, cursores inválidos/repetidos e página de terminal vazia.
- [ ] operações de autoatendimento do aluno: carregamento e remoção de avatar, janelas de calendário e caso de lista vazia, detalhes de notificação, atualização e leitura de marca (204, corpo de matriz simples), atualização parcial de configurações DND e uma classificação de recurso para o chamador e para outro usuário.
- [ ] Várias inscrições: administrador `allowMultiEnrollment=true` e `false`, uma inscrição existente na instância solicitada, remoção de uma inscrição adicional e da primária e reinscrição das IDs depois.
- [ ] Tipos de recursos/relações de nível de módulo, instância necessária, sinalizadores/pontuações completas, atribuição de origem emparelhada e verificações de resultados downstream.
- [ ] Limites de pontos externos 1 e 100.000; zero/negativo/cadeia/flutuante/pontos superdimensionados, um tempo não analisável (gravado em 1970-01-01), origem ausente, >128 origem e recuperação de eventos duplicados.
- [ ] Fluxo de trabalho de validação/equilíbrio de resgate de ponto, prevenção de duplicatas, resposta vazia e verificações de resultado de tempo limite ambíguo.
- [ ] Inclusão/profundidade/arremates de página, modo opcional sem inclusão maior, validação de filtro local restrito e diagnóstico de carga parcial.
- [ ] Espaçamento de cota, Retry-After, falhas de rede, êxito vazio, erros não-JSON e nenhuma repetição de gravação automática.
- [ ] Sem tokens de portador/segredos de cliente/objetos pessoais completos em pacotes de cliente, logs, URLs, análises ou compartilhamentos públicos.

## Perguntas frequentes

**Um administrador pode chamar cada ponto de extremidade para cada usuário?**
Não. A lista de notificações é somente automática mesmo com o administrador:read; a propriedade do registro/conta e outras verificações de ponto de extremidade ainda se aplicam. A descoberta de conta é descrita como não exigindo uma verificação de autenticação; não se trata de um recurso de administrador em aberto.

**Como inscrever um aluno em uma segunda instância do mesmo curso?**
Use a operação de registro de administrador (Ponto de extremidade 10) com a ID da outra instância e `allowMultiEnrollment=true`. O curso deve permitir várias inscrições e a inscrição principal do aluno deve estar ativa. A lista padrão não retorna a inscrição adicional, portanto, mantenha a ID que a solicitação retorna.

**Meu aplicativo pode alterar as configurações de avatar ou notificação de um aluno?**
Sim, somente em um token de aluno. Use o `POST /avatar` com `imageUrl`, `DELETE /avatar` e `PATCH /userSettings` para as configurações de email não perturbar. Os tokens de administrador não são aceitos por essas operações.

**A operação do calendário retorna cada sessão na qual o aluno está inscrito?**
Não por padrão. Retorna a primeira sessão de cada curso na janela escolhida, a menos que você defina `filter.allSessions=true`. Escolha um mês, trimestre, ano com mês ou o mês atual, porque a operação não tem paginação.

**Um aluno pode usar os caminhos de inscrição aqui para autoinscrição?**
Não. As operações /users/{id}/enrollments são somente administrativas. Em vez disso, use o fluxo de trabalho de inscrição do aluno documentado separadamente.

**/users/{id} sempre significa o usuário atual?**
Não. /user resolve o chamador atual. /users/{id} identifica um destino explícito sujeito à visibilidade e /users/{id} PATCH tem permissões específicas de função.

**Posso procurar usuários por endereço de email ou ID exclusiva em vez de ID de usuário?**
Sim Em GET /users, cada valor em `ids` pode ser uma ID de usuário, `email:<email address>` ou `uuid:<unique ID>`, e os formulários podem ser combinados em uma solicitação de até 10 valores. Codifique `:` como `%3A`, `,` como `%2C` e `@` como `%40` na URL (veja os exemplos no Ponto de Extremidade 3).

**Por que um aluno pode ver o nome de um colega, mas não o email ou o gerente?**
Alguns campos de perfil pessoal não estão disponíveis na exibição do aluno de outro usuário. Exibir os campos permitidos retornados pela API e manter as informações privadas fora das páginas públicas.

**POST /users pode criar alunos externos?**
Não esta operação. Requer userType=INTERNAL. O registro/provisionamento externo usa um fluxo de trabalho/configuração separado compatível.

**O exemplo de criação de usuário em três campos é suficiente para cada conta?**
Forneça `name`, `email` e `userType=INTERNAL`, além de quaisquer valores de perfil adicionais necessários para sua conta. Peça ao administrador para confirmar os campos ativos necessários, identificadores exclusivos e informações do gerente.

**O PATCH de perfil é uma matriz de patch JSON ou uma edição arbitrária de usuário retornado?**
Nem. Use uma carga de dados/id/tipo/atributos do usuário, corresponda à ID do caminho e respeite os campos editáveis da função. Campos desconhecidos/somente leitura e nulos não são comandos “set/clear” garantidos.

**O PATCH pode alterar o status de um usuário?**
Não. Um valor `state` no corpo é ignorado; portanto, não é possível ativar, suspender ou desativar um usuário por meio dessa operação.

**A PATCH de inscrição pode marcar a conclusão de um curso?**
Nenhuma gravação de conclusão geral é estabelecida aqui. A API altera apenas a lastAccessDate do curso (data final do acesso de conteúdo), com o limite superior documentado.

**Por que algumas gravações bem-sucedidas não têm objeto de dados?**
Várias operações não retornam nenhum corpo ou um corpo de serviço bruto em vez de um recurso JSON:API, e o usuário DELETE retorna explicitamente 204. Um requisito de resposta JSON:API genérico está incorreto para essas operações.

**Por que a lista moduleResetPost lê permissões?**
A operação ainda altera o andamento. Use um fluxo de trabalho de redefinição aprovado e solicite ao administrador de integração que confirme as permissões do aplicativo antes de ativá-lo no aplicativo.

**Os booleanos de redefinição do aluno são opcionais?**
A referência da API os marca como opcionais, mas as solicitações do aluno exigem i\_qp\_reset, i\_qp\_started\_time e close. O tempo é de segundos de época e o fechamento tem precedência sobre o início de uma nova tentativa.

**O userModuleGrade preserva valores omitidos?**
Não com segurança. Os padrões da API de sinalizadores omitidos são falsos e as pontuações omitidas são zeradas. Não é um PATCH de grau parcial; prepare e verifique todo o estado pretendido.

**Qual formato de solicitação devo usar para um nível de módulo?**
Use `type=userModuleGrade` com as relações de aluno, curso e módulo no exemplo. Incluir `courseInstance` para registro de várias instâncias.

**Por que skillInterests e userSkills são diferentes?**
Um deles expressa interesse; o outro acompanha o progresso/conquista de habilidades específicas do usuário. Um interesse não precisa ter um registro/data de habilidade alcançado.

**Posso reutilizar o cursor da noite anterior para buscar apenas novos registros?**
Inicie uma nova verificação para uma nova execução de sincronização ou use um fluxo de trabalho de alteração/sincronização com suporte separado. Use cursores retornados para continuar a sequência de solicitações atual, não como um ponto de partida salvo garantido para uma execução posterior.

**A assertionUrl baixa um PDF ou prova que uma credencial é válida no momento?**
Não. Identifica a afirmação JSON. Usar fluxos de trabalho de download e verificação de emissor/provedor compatíveis; o compartilhamento público precisa de consentimento e autorização.

**O servidor impede pontos externos duplicados com a mesma source e eventTime?**
Não presuma que sim. Mantenha seu próprio ID/diário de evento estável e verifique o resultado de resultados incertos; a carga não tem uma chave de prevenção de duplicação estabelecida.

**Um 400 significa que meu JSON está sempre malformado?**
Não. Isso pode significar validação de entrada, incompatibilidade de usuários/registros, dados indisponíveis/ocultos, operação não compatível ou falha genérica. Campos de diagnóstico e status reais do Inspect.

**O usuário do DELETE é a API de limpeza do GDPR?**
Tal garantia não está estabelecida. DELETE é uma exclusão reversível. Use o fluxo de trabalho compatível de retenção e remoção de contas/usuários para obter requisitos de eliminação irreversíveis.

**A pesquisa de conta de email autentica uma pessoa?**
Não. Retorna associações de conta, não prova de identidade ou autorização para o perfil de outro usuário.

## Recursos adicionais

Continue desenvolvendo sua integração com estes recursos da Adobe Learning Manager:

- [Manual do desenvolvedor: autenticação, modelos de API, parâmetros e exemplos](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/integration/developer-manual).
- [Referência da API do Swagger por região](#test-in-the-swagger-api-reference). Selecione a função que corresponde ao seu aplicativo.
- [Adicionar e gerenciar usuários](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/admin/user-management/add-users-user-groups).
- [Configurar catálogos e compartilhamento](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/admin/catalogs).
- [Criar cursos e configurar instâncias](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/authors/courses).
- [Configurar gamificação](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/admin/gamification).

Em caso de erro persistente, entre em contato com o suporte da Adobe Learning Manager com o ponto de extremidade, as IDs de conta/registro afetadas, o status da resposta e os detalhes do erro ocultado. Nunca inclua tokens de acesso ou segredos de cliente.
