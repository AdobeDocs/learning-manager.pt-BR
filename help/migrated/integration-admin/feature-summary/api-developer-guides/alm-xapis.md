---
title: Adobe Learning Manager xAPI - Manual do desenvolvedor
description: Conecte experiências de aprendizado externas, conclusão de módulo e registros de aprendizado com o Adobe Learning Manager.
product: Adobe Learning Manager
api_version: xAPI 1.0.3
endpoint_count: 18
http_methods:
  - GET
  - POST
  - PUT
  - DELETE
source-git-commit: 3c6d3dec8801036d695bd80f9d862fbc79213b65
workflow-type: tm+mt
source-wordcount: '19706'
ht-degree: 2%
---

# Adobe Learning Manager xAPI

**URLs de solicitação regionais:** os exemplos de solicitação neste guia usam a região dos EUA. Confirme a região da sua conta e use os URLs de solicitação regionais correspondentes. Os exemplos foram testados em uma conta de região dos EUA e não foram testados separadamente nas outras regiões.

**Limites que se aplicam a cada operação neste guia**

- **Token de acesso rejeitado.** Uma solicitação com um token de acesso inválido, expirado ou de escopo insuficiente é rejeitada pelo serviço de autorização com HTTP 401 e o título `Execution Error` antes de atingir o repositório de registros.
- **Muitas solicitações.** Uma solicitação acima do limite foi rejeitada com HTTP 429 e o corpo `{"message":"429 Too many requests"}`. A resposta inclui `Retry-After` (o número de segundos de espera), `x-rate-limit` (a taxa configurada) e `x-burst` (o burst configurado). A taxa aplicada é configurada pela Adobe Learning Manager e pode variar por conta, aplicativo ou usuário. Aguarde `Retry-After` e tente novamente mais lentamente e com menor concorrência.

Traga experiências de aprendizado externas para o Adobe Learning Manager (ALM). Use instruções xAPI para registrar o que um aluno fez, capturar o resultado e conectar atividades externas qualificadas ao progresso do módulo ALM. Recupere registros de aprendizado para relatórios, salve dados de retomada de alunos/atividades por meio de Estado e armazene documentos de aplicativo por meio das APIs Perfil do agente e Perfil de atividade.

Este guia aborda 18 operações nesta ordem: **Instrução, Agentes, Atividade, Estado, Perfil do Agente, Perfil da Atividade, Sobre**. Ele explica o acesso do aluno e do administrador separadamente, corpos práticos de solicitações, descoberta do identificador, navegação de resposta e solução de problemas.

**Antes de começar:** use uma conta de teste e as permissões xAPI OAuth corretas. Substitua todos os emails de exemplo, IDs, UUIDs e IRIs de atividade por seus valores de teste autorizados. Um exemplo bem formado não autoriza um chamador nem cria uma inscrição de aluno.

## Tabela de conteúdos

1. [Objetivo e mapa de recursos](#purpose-and-resource-map)
2. [Referência rápida e matriz de funções](#quick-reference-and-role-matrix)
3. [Configurar um módulo xAPI e testar o curso](#set-up-an-xapi-module-and-test-course)
4. [Autenticação, regiões e cabeçalhos de solicitação](#authentication-regions-and-request-headers)
5. [Identificadores, cargas, paginação e limites](#identifiers-payloads-pagination-and-limits)
6. [Carga de conclusão e referência de campo JSON](#completion-payload-and-json-field-reference)
7. [Demonstrativo](#statement)
8. [Agentes](#agents)
9. [Atividade](#activity)
10. [Estado](#state)
11. [Perfil do agente](#agent-profile)
12. [Perfil de Atividade](#activity-profile)
13. [Sobre o](#about)
14. [Navegação de resposta e suporte incluído](#response-navigation-and-include-support)
15. [Erros e solução de problemas](#errors-and-troubleshooting)
16. [Fluxos de trabalho comuns e verificações de inicialização](#common-workflows-and-launch-checks)
17. [Perguntas frequentes](#faq)
18. [Recursos adicionais](#additional-resources)

## Objetivo e mapa de recursos

### O que a xAPI faz

A API de experiência, comumente chamada de **xAPI**, descreve as experiências de aprendizado como um **ator, verbo e objeto**: um aluno concluiu um módulo, respondeu a uma pergunta ou praticou um procedimento. Um resultado opcional registra a conclusão, a aprovação ou reprovação, as pontuações, a duração e as respostas. O contexto e as extensões adicionam detalhes úteis ao aplicativo de aprendizado e às ferramentas de relatório.

Um **LRS (Armazenamento de Registros de Aprendizagem)** aceita e recupera essas instruções. O ALM tem um LRS integrado que recebe instruções de provedores de atividades de xAPI externos. O player do ALM não grava instruções xAPI do conteúdo hospedado no ALM; use um provedor de atividades xAPI externo para enviar instruções ao LRS. Ele é compatível com xAPI 1.0.3. Não presuma que o suporte para xAPI 1.0.3 também estabelece suporte para xAPI 2.0, um perfil xAPI específico ou um fluxo de trabalho de inicialização cmi5.

Consulte [xAPI.com](https://xapi.com/) e sua [Visão geral do desenvolvedor](https://xapi.com/developer-overview/) para obter o padrão mais amplo. Use as permissões, identificadores e regras de conclusão específicas do ALM neste guia para solicitações do ALM.

### Onde isso ajuda

- Conecte uma plataforma de treinamento, avaliação ou simulador externo a um módulo xAPI do ALM.
- Capture resultados mais detalhados do que apenas um sinalizador de conclusão, incluindo dados de resposta e tempo gasto.
- Correlacione uma experiência em várias instruções usando um UUID de registro.
- Recuperar registros de aprendizado para um fluxo de trabalho de data warehouse ou relatório aprovado.
- Armazene as preferências do aplicativo para um agente ou metadados compartilhados de uma atividade sem tratar esses documentos como uma configuração de curso do ALM.

Registrar uma experiência no LRS e atualizar um módulo ALM estão relacionados, mas os resultados são diferentes. Uma instrução pode ser armazenada sem alterar o progresso do curso se seu aluno, IRI do módulo, curso ou instância do curso não puder ser resolvido. A conclusão do curso ainda depende dos requisitos configurados do curso.

### Glossário de recursos

| Recurso | Significado | Identidade |
| --- | --- | --- |
| Demonstrativo | Um registro de uma experiência. Uma instrução existente não é editada por meio de PATCH. | UUID da instrução. |
| Agente | A pessoa representada em uma instrução do aluno do ALM. | Use o email registrado em `mbox`, com o prefixo `mailto:`. |
| Pessoa | A resposta de informações combinadas de GET /agents. | Os valores de identidade aparecem em matrizes como `mbox`. |
| Verbo | O que ocorreu, como concluído ou respondido. | Um IRI de vocabulário em `verb.id`. |
| Atividade | A experiência ou atividade de aprendizado. | Um IRI em `object.id` ou `activityId`. |
| Definição de atividade | Detalhes estruturados e legíveis para pessoas sobre uma Atividade. | Parte da atividade, não um novo curso ALM. |
| Documento de estado | Dados de currículo/marcador/resposta de aplicativo para um Agente e Atividade, com registro opcional. | Uma UUID de estado distinta; o esquema de corpo pertence ao seu aplicativo. |
| Perfil do agente | Um documento de solicitação associado a um Agente. | Um novo UUID de perfil e um valor de consulta do agente. |
| Perfil de Atividade | Um documento de aplicativo usado para uma Atividade. | Um UUID de perfil novo e um IRI de atividade. |
| Inscrição | Um identificador de correlação para uma determinada experiência ou tentativa. | Um UUID; não é uma ID de inscrição composta do ALM. |
| Objeto de aprendizado do ALM, instância, inscrição, recurso do módulo | O curso do ALM e a atribuição do aluno usados para conectar um resultado de aprendizado. | Separe as IDs v2; não as substitua por um IRI de atividade. |

## Referência rápida e matriz de funções

Os caminhos abaixo são relativos à base LRS mostrada na referência da API xAPI para sua conta. Para a referência dos EUA, a base é `https://captivateprimelrs.adobe.com/api/xapi`. Consulte [regiões e cabeçalhos](#authentication-regions-and-request-headers).

Os escopos OAuth são concessões de aplicativo, não funções de conta. Manter o Administrador na interface do usuário não adiciona `admin:xapi` a um token e selecionar uma função na referência de API não altera um token existente. Não trate o acesso de administrador como um superconjunto universal do acesso do aluno.

| Definir | Operação | Permissão e limite do aluno | Permissão e limite do administrador |
| --- | --- | --- | --- |
| Demonstrativo | `POST https://captivateprimelrs.adobe.com/api/xapi/statements` | `learner:xapi`; ator deve ser o chamador. | `admin:xapi`; o ator deve ser um usuário registrado na conta. |
| Demonstrativo | `PUT https://captivateprimelrs.adobe.com/api/xapi/statements` | `learner:xapi`; ator deve ser o chamador. | `admin:xapi`; o ator deve ser um usuário registrado na conta. |
| Demonstrativo | `GET https://captivateprimelrs.adobe.com/api/xapi/statements` | `learner:xapi`; coleção relacionada ao chamador; leituras individuais também validam a identidade do aluno. Leituras de instrução anulada são restritas. | `admin:xapi`; registros de conta, com filtros suportados. |
| Agentes | `GET https://captivateprimelrs.adobe.com/api/xapi/agents` | `learner:xapi`; pesquisa de agente de conta registrada. Este não é um diretório público irrestrito. | `admin:xapi`; pesquisa de agente de conta registrada. |
| Atividade | `GET https://captivateprimelrs.adobe.com/api/xapi/activities` | `learner:xapi`; Atividade armazenada na conta por IRI. | `admin:xapi`; Atividade armazenada na conta por IRI. |
| Estado | `GET https://captivateprimelrs.adobe.com/api/xapi/activities/state` | `learner:xapi`; o Agente fornecido deve ser o chamador; selecione o UUID por meio do mapeamento de aplicativo correto. | `admin:xapi`; Agente de conta qualificado; advertências de associação de UUID único se aplicam. |
| Estado | `PUT https://captivateprimelrs.adobe.com/api/xapi/activities/state` | `learner:xapi`; o Agente fornecido deve ser o chamador; nova UUID de Estado. | `admin:xapi`; Agente de conta qualificado; nova UUID de Estado. |
| Estado | `POST https://captivateprimelrs.adobe.com/api/xapi/activities/state` | `learner:xapi`; o Agente fornecido deve ser o chamador; crie/atualize o documento selecionado. | `admin:xapi`; Agente de conta qualificado; criar/atualizar documento selecionado. |
| Estado | `DELETE https://captivateprimelrs.adobe.com/api/xapi/activities/state` | `learner:xapi`; o Agente fornecido deve ser o chamador; aprovação explícita de documento/coleção. | `admin:xapi`; agente de conta qualificado; aprovação explícita de documento/coleção. |
| Perfil do agente | `GET https://captivateprimelrs.adobe.com/api/xapi/agents/profile` | `learner:xapi`; o Agente fornecido deve ser o chamador. | `admin:xapi`; o Agente fornecido deve ser registrado na conta. |
| Perfil do agente | `PUT https://captivateprimelrs.adobe.com/api/xapi/agents/profile` | `learner:xapi`; o Agente fornecido deve ser o chamador. | `admin:xapi`; o Agente fornecido deve ser registrado na conta. |
| Perfil do agente | `POST https://captivateprimelrs.adobe.com/api/xapi/agents/profile` | `learner:xapi`; o Agente fornecido deve ser o chamador. | `admin:xapi`; o Agente fornecido deve ser registrado na conta. |
| Perfil do agente | `DELETE https://captivateprimelrs.adobe.com/api/xapi/agents/profile` | `learner:xapi`; o Agente fornecido deve ser o chamador. | `admin:xapi`; o Agente fornecido deve ser registrado na conta. |
| Perfil de Atividade | `GET https://captivateprimelrs.adobe.com/api/xapi/activities/profile` | `learner:xapi`; documento de Atividade com escopo de conta. | `admin:xapi`; documento de Atividade com escopo de conta. |
| Perfil de Atividade | `PUT https://captivateprimelrs.adobe.com/api/xapi/activities/profile` | `learner:xapi`; documento de Atividade com escopo de conta. | `admin:xapi`; documento de Atividade com escopo de conta. |
| Perfil de Atividade | `POST https://captivateprimelrs.adobe.com/api/xapi/activities/profile` | `learner:xapi`; documento de Atividade com escopo de conta. | `admin:xapi`; documento de Atividade com escopo de conta. |
| Perfil de Atividade | `DELETE https://captivateprimelrs.adobe.com/api/xapi/activities/profile` | `learner:xapi`; documento de Atividade com escopo de conta. | `admin:xapi`; documento de Atividade com escopo de conta. |
| Sobre o | `GET https://captivateprimelrs.adobe.com/api/xapi/about` | Descoberta de versão; nenhum dado específico do aluno. | Descoberta de versão; sem dados específicos do administrador. |

**Taxas para todas as 18 operações:** Um valor fixo por operação de solicitações por minuto não foi estabelecido aqui. Use volumes de solicitação associados, respeite `429` e `Retry-After` quando retornados e pergunte ao Suporte do ALM sobre os limites aplicáveis à sua conta. Não use a ausência de uma taxa declarada como permissão para chamadas ilimitadas. Esta mesma regra se aplica a cada seção de ponto de extremidade.

**Incluir para ambas as funções:** essas operações xAPI não fornecem o recurso `include` relacionado ao v2. A [navegação de resposta](#response-navigation-and-include-support) explica as formas JSON raw corretas e o passo a passo separado da descoberta v2.

## Configurar um módulo xAPI e testar o curso

As etapas do módulo/curso abaixo oferecem suporte a fluxos de trabalho vinculados de resultados de aprendizado. Para o armazenamento independente de dados de currículos, use [Preparar um fluxo de trabalho de estado](#prepare-a-state-workflow); uma publicação ou inscrição de curso não é um pré-requisito apenas para esse armazenamento de documentos.

### Administrador de integração: registre e autorize o aplicativo

1. Faça logon como Administrador de Integração e abra **Aplicativos > Registrar**.
2. Registre o aplicativo e seus domínios de redirecionamento permitidos.
3. Habilite o **acesso de leitura e gravação xAPI da função do aluno** pretendido e/ou as permissões de **acesso de leitura e gravação xAPI da função de administrador**. Conceda somente o que o aplicativo precisa.
4. Salve o aplicativo. Mantenha o segredo do cliente em seu ambiente de integração confiável.
5. Conclua a autorização para a concessão `learner:xapi` ou `admin:xapi` necessária na região da conta. Gere e verifique cada token de função efetivo separadamente.
6. Se a integração também descobrir usuários, recursos do curso ou inscrições por meio da v2, conceda a permissão `learner:read` ou `admin:read` correspondente. Uma concessão xAPI não concede automaticamente leituras v2, e uma concessão de leitura v2 não concede automaticamente acesso xAPI.

A alteração da permissão de um aplicativo por si só não substitui a obtenção da concessão aprovada pretendida. A atualização de um token não deve ser presumida para adicionar um escopo ausente.

### Autor: crie o módulo de atividade

1. Abra o fluxo de trabalho de criação do curso e adicione um **Módulo de atividade**.
2. Em **Tipo**, escolha **Módulo baseado em xAPI**.
3. Insira o IRI de Atividade que a plataforma externa enviará como `object.id` ou deixe que o ALM gere um IRI.
4. Retorne à página Módulo de atividade e copie o IRI salvo exatamente. Manter a configuração da plataforma externa e do módulo ALM sincronizada.
5. Publish o módulo e o curso através do fluxo de trabalho de criação normal.

Um IRI identifica uma atividade lógica e deve ser exclusivo para a configuração do módulo relevante. Não reutilize um IRI para módulos não relacionados. Fluxos de trabalho de conta compartilhada e certificação recorrente podem produzir um IRI diferente; descubra o destino atual em vez de transportar um valor antigo.

### Administrador: prepare o aluno e a instância do curso

1. Em **Usuários > Internos** ou **Usuários > Externos**, confirme se o aluno está registrado e qualificado na conta de destino.
2. Abra o curso e confirme seu estado de publicação e a instância desejada.
3. Inscreva o aluno em teste nessa instância por meio do fluxo de trabalho de inscrição normal.
4. Confirme se o módulo xAPI é o módulo de destino e verifique outros módulos obrigatórios, pré-requisitos, prazos finais e requisitos de conclusão.
5. Se várias inscrições ou instâncias do curso estiverem envolvidas, identifique a inscrição pretendida explicitamente antes de enviar a conclusão. Um UUID de registro personalizado sozinho não seleciona uma instância do curso ALM. Consulte [6.11 Alunos com mais de uma inscrição em um curso](#learners-with-more-than-one-enrollment-in-a-course).

### Conectar o provedor de atividades externo

Forneça ao provedor de atividades o ponto de extremidade LRS correto, o mecanismo de autorização aprovado, a identidade do aluno registrado e o IRI de atividade do módulo. Um IRI de atividade é um identificador; não precisa ser o mesmo URL que abre o treinamento. Não coloque tokens do portador no IRI de atividade, corpo do documento, extensões ou capturas de tela compartilhadas.

Para um teste de módulo mapeado simples, use a [carga de conclusão](#complete-an-alm-xapi-module) após substituir sua caixa de correio e IRI de Atividade. Leia a instrução retornada e confirme o resultado do módulo no ALM. Um sucesso do HTTP confirma o processamento de solicitações, não que todos os requisitos do curso tenham sido atendidos.

### Baixar o relatório da xAPI

**Administrador:** abra **Relatórios > Relatórios do Excel > relatório de atividades da xAPI**. Gere e baixe o relatório usando os controles de relatório disponíveis e verifique o aluno, a atividade e o período de relatório relevantes. O relatório é separado da transcrição do aluno e da resposta de GET de instrução raw.

**Administrador de Integração:** os fluxos de trabalho do conector FTP e Box podem gerar ou agendar um **relatório de Atividades da xAPI** para uma integração downstream aprovada. Configure o destino e agende pelo conector, não por meio de um endpoint não documentado nesta família.

Os `result.response` opcionais, os metadados descritivos e as extensões personalizadas permanecem úteis nas instruções recuperadas mesmo quando não são renderizados como colunas de transcrição dedicadas. Não prometa que cada chave personalizada se tornará uma interface do usuário do ALM ou uma coluna de relatório separada.

Consulte [xAPI no Learning Manager](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/admin/xapi) para a configuração do produto e o fluxo de trabalho de relatório.

## Autenticação, regiões e cabeçalhos de solicitação

### Abrir a referência para a região da sua conta

| Região Conta | Referência da API Swagger xAPI | Referência da API do Swagger v2 para oferecer suporte à descoberta |
| --- | --- | --- |
| EUA | [Referência xAPI dos EUA](https://learningmanager.adobe.com/docs/primeapi/xapi/) | [Referência v2 dos EUA](https://learningmanager.adobe.com/docs/primeapi/v2/) |
| UE | [Referência xAPI da UE](https://learningmanagereu.adobe.com/docs/primeapi/xapi/) | [Referência da UE v2](https://learningmanagereu.adobe.com/docs/primeapi/v2/) |
| APAC | [Referência da xAPI do APAC](https://learningmanagerapac.adobe.com/docs/primeapi/xapi/) | [Referência APAC v2](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) |
| França | [Referência da xAPI da França](https://learningmanagerfr.adobe.com/docs/primeapi/xapi/) | [Referência v2 da França](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) |

Use o host ALM regional atribuído por conta para logon e autorização OAuth. Use o **host de solicitação LRS mostrado por essa referência xAPI regional** para operações xAPI. O host de autorização do ALM e o host de solicitação do LRS podem diferir. Não anexe estes caminhos xAPI a `/primeapi/v2` e não inferir um nome de host UE ou APAC LRS editando o nome de host US.

### Teste na referência da API do Swagger

1. Abra a referência xAPI da região da sua conta. Se necessário, use o seletor de API para escolher **xAPI**.
2. Em **Selecionar função**, escolha **Aluno** ou **Administrador** para a operação que você está testando.
3. Selecione **Autorizar** e autorize a conta correspondente e o escopo da xAPI. O seletor altera o contexto de função exibido; ele não atualiza o token.
4. Expanda o conjunto e a operação desejados. Insira o cabeçalho exato, os valores de consulta e o corpo da solicitação exigidos pelo ponto de extremidade.
5. Selecione **Experimente!**. Verifique a **URL de Solicitação**, a **Curl** gerada, o status da resposta, os cabeçalhos de resposta e o corpo da resposta. A curva gerada é útil para inspecionar o que foi enviado; este guia não requer uma solicitação de linha de comando.
6. Remova tokens, informações pessoais e URLs protegidos antes de compartilhar qualquer um desses detalhes.

**Experimente! envia uma solicitação real.** Use uma conta de teste para gravações de instruções, atualizações de Perfil e exclusões. Se um campo de consulta opcional não estiver disponível no formulário de teste, use uma ferramenta de API HTTP com os parâmetros documentados aqui; não invente um corpo de solicitação JSON para uma GET somente de consulta.

### Cabeçalhos padrão

Para operações xAPI protegidas:

```http
Authorization: Bearer <access-token>
X-Experience-API-Version: 1.0.3
Accept: application/json
```

Para gravações JSON-body, envie também:

```http
Content-Type: application/json
```

Use o tipo de mídia `application/json` exato para os exemplos de Perfil e Estado JSON. A adição de um sufixo de conjunto de caracteres altera o tratamento de mesclagem do documento e pode causar uma falha de tipo de mídia incompatível. Para um documento de Perfil ou Estado recuperado, use sua `Content-Type` retornada para escolher o analisador. Para instruções solicitadas com `attachments=true`, manipule uma resposta `multipart/mixed` em vez de assumir que toda a resposta é JSON.

Para solicitações de Perfil com `If-Match` ou `If-None-Match`, use um back-end confiável ou um cliente de API HTTP se o navegador bloquear a comprovação entre origens. A política entre origens do LRS pode rejeitar esses cabeçalhos condicionais antes que o ponto de extremidade receba a solicitação. Não remova uma condição de simultaneidade necessária para contornar essa restrição do navegador.

A operação Sobre pode ser chamada sem um token de função ou um cabeçalho de versão de solicitação. Ele relata somente a capacidade da versão; seu sucesso não verifica as concessões necessárias para endpoints protegidos.

Enviar `X-Experience-API-Version` em cada solicitação protegida. A solicitação é roteada de acordo com a presença do cabeçalho, e seu valor é verificado posteriormente. Uma solicitação autenticada que omite o cabeçalho é tratada como uma solicitação herdada: para solicitações de instruções, atividades e agentes, ela retorna HTTP 400 sem corpo, portanto, um cabeçalho ausente é fácil de confundir com um problema de token ou parâmetro.

### Privacidade e alterações seguras

- Use a autorização individual do aluno para fluxos de trabalho de alunos registrados e conectados. Não publique um token de aluno compartilhado como um feed de dados anônimo.
- Mantenha a autorização administrativa em um back-end confiável e aplique verificações de permissão em seu próprio aplicativo.
- Declarações, respostas, documentos de perfil, nomes, emails e anexos podem conter informações pessoais ou confidenciais. Colete apenas detalhes aprovados.
- Use uma nova UUID de instrução para um evento genuinamente novo e reutilize sua UUID original ao verificar ou repetir esse evento.
- Não tente novamente um evento de aprendizado com uma nova UUID após o tempo limite: um segundo evento pode adicionar duração ou atualizar uma nota novamente.
- Use um UUID novo e distinto para cada documento independente de Estado, Perfil do agente e Perfil de atividade. Mantenha UUIDs de estado separados entre atividades e registros e imponha o mapeamento do documento no seu aplicativo. Não use valores de Agente/atividade fornecidos pelo chamador como o único mecanismo de isolamento para um UUID reutilizado.
- Mantenha os tokens e a configuração de aplicativos confidenciais longe de extensões e documentos personalizados.

## Identificadores, cargas, paginação e limites

### De onde vem cada identificador

| Entrada ou filtro | Onde obter | Regra de uso e substituição |
| --- | --- | --- |
| `statementId` ou Instrução `id` | A matriz UUID retornada por POST /statement; `statements[].id` de GET /statement; ou um UUID novo gerado pelo aplicativo para PUT. | Mantenha a UUID retornada. Para PUT, um corpo `id` opcional deve corresponder ao UUID de consulta. |
| `voidedStatementId` | O UUID da instrução original obtido antes da anulação, ou o `object.id` do StatementRef de anulação. | Este é o ID original anulado, não o ID da nova instrução de anulação. As leituras do aluno usando esse filtro são restritas. |
| `agent`, `actor.mbox` | v2 GET /user para si mesmo ou um administrador autorizado GET /users/{id}; use `data.attributes.email`. GET /agents fornece informações combinadas sobre a Pessoa. | Prefixe o email registrado com `mailto:` e envie o Agente como JSON estrito para uma consulta `agent`. GET /agents não cria um aluno do ALM nem aloca uma nova ID de usuário. |
| `activity`, `activityId`, Atividade `object.id` | O IRI do Módulo de Atividade de Autor salvo; o recurso v2 relacionado correto `attributes.location`; ou a Activity ID em uma instrução existente/resposta GET /activities. | Copiar o IRI atual exatamente. `activity` é o nome do filtro de Instrução; `activityId` é usado pelos pontos de extremidade de Atividade e Perfil de Atividade. |
| `verb`, `verb.id` | O vocabulário xAPI escolhido, como o IRI concluído de ADL ou um `statements[].verb.id` existente. | Não há ponto final de lista de verbos nesses sete conjuntos. Preserve o IRI do vocabulário e seu significado. |
| Agente/Atividade `profileId` | Uma nova UUID gerada pelo aplicativo ao criar um documento; em seguida, GET o ponto de extremidade do Perfil relevante sem `profileId` para listar as UUIDs armazenadas. | Não há ponto de extremidade de emissão UUID de Perfil. Mantenha UUIDs separados para documentos separados e reutilize apenas a UUID do documento que está sendo atualizado. |
| `stateId` | Gere uma UUID de aplicativo nova para um documento de estado; GET /activities/state sem stateId lista UUIDs armazenados correspondentes. | Nenhum ponto de extremidade de emissão de ID de Estado. Mantenha uma UUID distinta e o mapeamento correto de conta/agente/atividade/registro para cada documento independente. |
| `registration`, `context.registration` | O UUID de registro atribuído pelo provedor de atividades ou `context.registration` de uma instrução recuperada anteriormente. | Não há ponto de extremidade de criação de registro nesta família. Mantenha um UUID para a experiência que pretende correlacionar. Não substitua uma ID de inscrição no ALM. |
| ID do curso do ALM | v2 GET /learningObjects ou uma leitura autorizada de detalhes do curso. | Apenas para configuração de suporte, por exemplo `course:70001`. Não é o IRI de atividade da xAPI. |
| ID da instância do curso ALM | A relação `instances` ou instância incluída na leitura de detalhes do curso. | Selecione a instância desejada. Sua ID pública não é um UUID de registro. |
| ID de inscrição no ALM | Aluno: v2 GET /enrollments. Admin: v2 GET /users/{id}/enrollments. | Use o ponto de extremidade de inscrição específico da função apropriada. Não divida uma ID de inscrição composta para fabricar a identidade da xAPI. |
| ID do módulo/recurso | A instância do curso `loResources` e cada relação do módulo `resources` na v2. | Use-o para localizar o módulo correto e seu IRI; não use essa ID composta como a ID de objeto da xAPI. |
| IDs de Atividade de Contexto e chaves de extensão personalizadas | Seu vocabulário de provedor de atividades aprovado, o contexto existente em uma instrução recuperada ou um namespace controlado por sua organização. | Nenhum ponto final nesses conjuntos emite IRIs de vocabulário personalizados. Uma chave de extensão é um IRI, não uma ID de objeto do ALM. |
| Anexo `fileUrl`, `length`, `sha2` | Seu armazenamento de evidência aprovado, comprimento exato de byte de arquivo e hash desses bytes. | Nenhum ponto final aqui fabrica metadados de anexo válidos. Substituir todos os valores quando o arquivo for alterado. |

[O passo a passo da descoberta v2](#discover-the-module-iri-through-v2) mostra a navegação exata de `data`, `attributes`, `relationships` e `included`. As leituras de suporte precisam de seu próprio escopo v2.

### Consultar valores e famílias de corpo

A xAPI usa instrução raw e documento JSON, não um envelope v2 `data.type.attributes`. Exemplos de GET e DELETE são **somente consulta: nenhum corpo**. POST /statement aceita um objeto de Instrução ou uma matriz. PUT /statement aceita um objeto Statement. PUT/POST de perfil e PUT/POST de estado aceitam o documento do aplicativo em si, não um wrapper `content` obrigatório. Use um objeto JSON raiz para os exemplos exatos de documentos JSON; matrizes aninhadas são permitidas. Não há operação de PATCH neste escopo de sete conjuntos.

Por exemplo, o valor lógico de uma consulta `agent` é:

```json
{
  "mbox": "mailto:xyzuser@example.com",
  "objectType": "Agent"
}
```

Codifique o valor JSON completo por URL uma vez ao inseri-lo em uma sequência de caracteres de consulta. Mantenha os booleanos como `true`/`false` e os valores numéricos como números em JSON; não os coloque entre aspas. Use matrizes em que a carga defina matrizes, incluindo `attachments` e `contextActivities.parent`, `grouping`, `category` e `other`.

### Paginação e classificação de instruções

| Parâmetro ou comportamento | Regra |
| --- | --- |
| `limit` | O padrão efetivo é 5. Valores ausentes, zero ou negativos usam o padrão; envie um valor limitado positivo para paginação previsível. Um máximo positivo universal não é estabelecido aqui. |
| `offset` | O padrão é 0. Valores não positivos começam em 0. Preferir seguir a URL `more` retornada para recompilar a próxima consulta. |
| `ascending` | O padrão é `false`: tempo armazenado em ordem decrescente. `true` solicitações de tempo armazenado em ordem crescente. |
| `since` | Seleciona instruções armazenadas estritamente após o carimbo de data/hora fornecido. |
| `until` | Seleciona instruções armazenadas no carimbo de data/hora fornecido ou antes dele. |
| `more` | Um URL de continuação que transporta parâmetros baseados em deslocamento; ele pode estar ausente quando nenhuma continuação é fornecida. Uma página inteira ainda pode ser seguida por uma página vazia. |
| Tempos armazenados iguais | Não presuma uma ordem secundária estável para registros com o mesmo tempo armazenado. |
| Cursor, classificar, incluir | Não adicione `page[cursor]`, `page[limit]`, `page[offset]`, `sort` ou `include` a uma Instrução xAPI GET. Eles não são essa sintaxe de parâmetro de ponto de extremidade. |

Uma URL `more` não é um ponto de verificação de sincronização durável. Antes de encaminhar a autorização, valide seu host HTTPS, caminho público e parâmetros de consulta em relação aos pontos de extremidade aprovados para a região da conta. Uma continuação pode usar um nome de host LRS de Adobe diferente da referência da API. Se esse nome de host não tiver sido aprovado para sua integração, mantenha o ponto de extremidade HTTPS LRS conhecido e aplique a consulta de paginação validada ao mesmo caminho `https://captivateprimelrs.adobe.com/api/xapi/statements`; não envie um token para uma origem não verificada. Preserva cada filtro retornado e o deslocamento atualizado.

Para a extração incremental, use uma janela de tempo armazenado limitada aprovada, preserve os UUIDs de instrução para desduplicação, siga cada continuação validada e leve em conta a visibilidade atrasada e os registros de tempo igual. Não use o evento de aprendizado `timestamp` como se ele fosse o filtro de tempo armazenado LRS.

As listas de IDs de perfil e estado não têm parâmetros expostos de tamanho de página, deslocamento, cursor ou classificação. Seu `since` opcional filtra a hora de atualização do documento. A seleção da lista de estados também usa o agente, a atividade e o registro opcional; omitir o registro pode incluir documentos correspondentes entre os registros. Agentes e leituras de detalhes de Atividade não são coleções paginadas.

### Tamanho da carga útil e segurança do lote

Nenhuma contagem de lotes de instruções universais, byte de instruções ou byte de perfis máximo é estabelecido aqui. Mantenha os lotes pequenos e as cargas concentradas e siga as orientações da conta e os erros retornados. As gravações do Perfil de Atividade podem rejeitar um corpo excessivamente grande com `403`; não assuma o mesmo limite numérico para cada conta ou para Perfis de Agente.

Não envie um lote misto de novas instruções e IDs de instrução armazenadas anteriormente considerando que cada item será processado. Uma ID comparável existente pode retornar `204` sem a matriz new-ID normal. Verifique as IDs desejadas após uma nova tentativa ou uma resposta incomum. Uma matriz de POST vazia pode retornar `200` com `[]`, o que não é evidência de que um evento de conclusão ocorreu.

### Regras de mesclagem de perfil e concorrência

| Operação | Comportamento |
| --- | --- |
| PUT de perfil, novo UUID | Forneça `If-None-Match: *` para uso somente criação. Um PUT incondicional de novo documento falha. |
| PUT de perfil, UUID existente | Leia o documento e reutilize a ETag citada exata em `If-Match`. Ocorre conflito entre uma atualização incondicional e uma tag obsoleta falha na pré-condição. |
| PUT ou POST de perfil, exato `application/json` | Mesclagem superficial de chaves JSON de nível superior. Novos valores substituem as mesmas chaves; chaves de nível superior ausentes permanecem. Objetos e matrizes aninhados são substituídos em sua chave de nível superior, e não mesclados recursivamente. |
| PUT ou POST de perfil, outro tipo de conteúdo | Substituição do conteúdo bruto em vez da regra de mesclagem JSON. A alteração entre conteúdo JSON e não JSON pode falhar. |
| POST de perfil | Não impõe o `If-Match` ou `If-None-Match` fornecido. Prefira o PUT para atualizações protegidas. |
| DELETE de perfil | Não impõe esses cabeçalhos condicionais. Confirme o documento pretendido antes da exclusão. |
| GET de perfil, UUID ausente | Uma resposta bem-sucedida não pode ter corpo de documento. Não trate um `200` vazio como um documento JSON preenchido. |

A semântica de atualização de estado é separada da semântica de Perfil: o PUT cria um novo UUID de estado e entra em conflito se já existir; o POST cria/atualiza-o. Não aplique as condições de atualização da ETag de Perfil ao Estado. Consulte [Estado](#state) para ver seu escopo de mesclagem e exclusão JSON.

## Carga de conclusão e referência de campo JSON

### Concluir um módulo xAPI do ALM

**Método e caminho:** `POST https://captivateprimelrs.adobe.com/api/xapi/statements` na base LRS da conta. **Corpo:** uma instrução JSON bruta. **Permissão:** `learner:xapi` para o aluno autenticado ou `admin:xapi` para um fluxo de trabalho de aluno autorizado com a mesma conta.

**Pré-requisitos:** um aluno registrado, uma inscrição qualificada na instância do curso pretendido e um Módulo de Atividade xAPI publicado cujo IRI salvo é exatamente igual a `object.id`. Substitua `xyzuser@example.com` pelo e-mail registrado do aluno e substitua o IRI de Atividade de amostra pelo IRI de módulo salvo. Não há garantia de que esses valores de exemplo existam em sua conta.

**JSON pronto para colagem:**

```json
{
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/completed"
  },
  "actor": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent"
  },
  "object": {
    "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
    "objectType": "Activity"
  },
  "result": {
    "score": {
      "max": 100,
      "min": 30,
      "raw": 70,
      "scaled": 0.77
    },
    "success": true,
    "completion": true
  }
}
```

O demonstrativo registra uma atividade concluída com êxito com os valores de pontuação fornecidos. `result.completion` e `result.success` expressam fatos diferentes: concluído e aprovado. Uma pontuação por si só não é uma instrução de conclusão.

**Confirme o resultado:**
1. Verifique a resposta do POST e mantenha a UUID da instrução retornada. Uma resposta de nova instrução normal é uma matriz JSON UUID.
2. Leia essa UUID com GET /statement?statementId={returned-uuid}; verifique o ator, o IRI da Atividade, o resultado, o carimbo de data/hora e a hora armazenada.
3. Confirme o resultado do módulo de destino e a instância do curso no fluxo de trabalho do aluno/curso. Outros módulos necessários podem manter o curso incompleto.
4. Peça ao administrador para gerar o relatório de atividades da xAPI para o período apropriado e inspecionar a experiência registrada.

### Cada chave na amostra de conclusão

| Caminho do JSON | Tipo | Valor de exemplo e finalidade |
| --- | --- | --- |
| `verb` | objeto | Contém a ação. |
| `verb.id` | String IRI | A ADL concluída identifica a ação de conclusão; não a substitua pelo texto de exibição. |
| `actor` | objeto | Identifica a pessoa cuja experiência foi registrada. |
| `actor.mbox` | cadeia de caracteres | `mailto:xyzuser@example.com`; email ALM registrado, com o prefixo mailto. |
| `actor.objectType` | cadeia de caracteres | `Agent`; a representação de pessoa usada para a conclusão deste módulo. |
| `object` | objeto | A atividade de aprendizado que foi concluída. |
| `object.id` | String IRI | A IRI de atividade do módulo xAPI salva, não uma ID de curso, ID de recurso ou ID de inscrição. |
| `object.objectType` | cadeia de caracteres | `Activity`; o distingue de um objeto Agent, StatementRef ou SubStatement. |
| `result` | objeto | Resultado medido associado a esta atividade. |
| `result.score` | objeto | Valores de pontuação fornecidos; ele mesmo não marca o término. |
| `result.score.max` | número | 100 é o limite superior da escala de pontuação bruta. |
| `result.score.min` | número | 30 é o limite inferior da escala de pontuação bruta. Não é um limiar de passagem. |
| `result.score.raw` | número | 70 é a pontuação bruta alcançada. Quando os limites são fornecidos, eles devem estar dentro deles. |
| `result.score.scaled` | número | 0,77 é uma pontuação normalizada fornecida separadamente. O intervalo permitido é de -1 a 1; para a pontuação percentual comum, ele representa 77%. O ALM não o deriva dos três valores de pontuação bruta nesta solicitação. |
| `result.success` | booleano | `true` declara que o aluno passou ou alcançou a condição de sucesso pretendida. |
| `result.completion` | booleano | `true` indica que a atividade foi concluída. |

**Consistência de pontuação:** este exemplo preserva uma pontuação bruta de 70 e uma pontuação dimensionada de 0,77. Envie-os juntos somente se representarem com precisão a política de pontuação da sua plataforma externa. Se o seu propósito for simplesmente 70%, escolha o valor escalonado correspondente de 0,70. A API não reinterpreta `min: 30` como uma marca de passagem nem calcula uma pontuação dimensionada para você.

### Adicionar informações descritivas, contexto e resultados personalizados

O exemplo a seguir mantém os mesmos valores de conclusão e pontuação e adiciona propriedades opcionais. É um exemplo separado do mesmo design de payload, não um segundo evento a ser publicado imediatamente após o primeiro. Substitua sua UUID e data/hora pelos valores do evento real e use apenas os campos opcionais relevantes para sua integração. Deixe `stored` gerenciado pelo servidor e normalmente `authority` fora da solicitação.

**Método e caminho:** `POST https://captivateprimelrs.adobe.com/api/xapi/statements`. **Pré-requisitos de permissões e módulos:** igual ao da seção 6.1. Os IRIs de extensão personalizados do `example.com` ilustram um esquema de aplicativo; substitua-os pelo seu vocabulário aprovado. Os IRIs de atividade de contexto descrevem a experiência e não criam nem inscrevem um curso ALM.

**JSON expandido pronto para colar:**

```json
{
  "id": "2b5581fa-413c-4f11-8ad8-fa604c408d16",
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/completed",
    "display": {
      "en-US": "completed"
    }
  },
  "actor": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent",
    "name": "Jordan Learner"
  },
  "object": {
    "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
    "objectType": "Activity",
    "definition": {
      "name": {
        "en-US": "Safe equipment operation"
      },
      "description": {
        "en-US": "Complete the external equipment safety module."
      },
      "type": "http://adlnet.gov/expapi/activities/lesson",
      "moreInfo": "https://example.com/module-guides/safe-operation",
      "extensions": {
        "https://example.com/xapi/extensions/module-category": "safety",
        "https://example.com/xapi/extensions/content-version": "2.0"
      }
    }
  },
  "result": {
    "score": {
      "max": 100,
      "min": 30,
      "raw": 70,
      "scaled": 0.77
    },
    "success": true,
    "completion": true,
    "duration": "PT12M30S",
    "extensions": {
      "https://example.com/xapi/extensions/attempt-number": 1,
      "https://example.com/xapi/extensions/competency-breakdown": {
        "procedure": 0.8,
        "judgement": 0.7
      },
      "https://example.com/xapi/extensions/feedback": "All required safety steps completed."
    }
  },
  "context": {
    "registration": "6a170993-6b78-4c77-9399-1f1a62a478ca",
    "platform": "External learning platform",
    "language": "en-US",
    "revision": "2.0",
    "contextActivities": {
      "parent": [
        {
          "id": "https://example.com/xapi/courses/equipment-safety",
          "objectType": "Activity"
        }
      ],
      "grouping": [
        {
          "id": "https://example.com/xapi/programs/onboarding",
          "objectType": "Activity"
        }
      ],
      "category": [
        {
          "id": "https://example.com/xapi/profiles/safety-training",
          "objectType": "Activity"
        }
      ],
      "other": [
        {
          "id": "https://example.com/xapi/campaigns/new-starter-training",
          "objectType": "Activity"
        }
      ]
    },
    "extensions": {
      "https://example.com/xapi/extensions/delivery-mode": "external-platform",
      "https://example.com/xapi/extensions/tags": [
        "onboarding",
        "safety"
      ]
    }
  },
  "timestamp": "2026-01-15T10:30:00.000Z",
  "version": "1.0.3"
}
```

**Confirme:** mantenha a UUID e leia a instrução exata por essa ID. Verifique os metadados adicionados e o resultado pretendido do módulo separadamente. As extensões personalizadas não adicionam colunas da interface do usuário do ALM automaticamente nem criam novas regras de correção.

### Propriedades opcionais de nível superior

| Propriedade | Tipo | Finalidade e uso do ALM |
| --- | --- | --- |
| `id` | String do UUID | Identidade de instrução atribuída pelo cliente para rastreamento e repetições. O POST pode alocá-lo quando omitido. O PUT usa um UUID de consulta necessário. |
| `timestamp` | Sequência de caracteres de data-hora ISO | Quando a experiência ocorreu. Use um valor UTC com milissegundos, por exemplo `2026-01-15T10:30:00.000Z`. Se omitida, a hora atual é fornecida. Use a hora do evento, não uma data de inscrição fabricada. |
| `stored` | Sequência de caracteres de data-hora ISO em respostas | Quando o LRS armazenou o registro. Para uma gravação pública, o ALM fornece esse valor; não tente antedatá-lo. |
| `version` | cadeia de caracteres | Versão da instrução xAPI; use `1.0.3`. Se omitida, o ALM fornecerá sua versão xAPI. |
| `authority` | Agente ou Grupo | Atribuição de envio. Normalmente omita-o e permite que o ALM preencha as informações do remetente/aplicativo autenticado. Não é uma maneira de representar um aluno ou conceder uma autorização. |
| `attachments` | matriz de metadados de anexo | Elementos de prova relacionados com uma declaração. Consulte a tabela de campos de anexo; uma referência de arquivo não é uma medalha ou certificado emitido pelo ALM. |
| `result` | objeto | Opcional para registros gerais de aprendizado. Inclua o resultado apropriado para um fluxo de trabalho de resultados do módulo ALM. As propriedades de conclusão, sucesso e pontuação omitidas não se tornam falsas ou zero simplesmente porque a DTO da instrução existe. |
| `context` | objeto | Informações opcionais que conectam esse evento à experiência mais ampla. |
| Propriedades arbitrárias de nível superior | não é um local de extensão com suporte | Não adicione uma propriedade de nível superior personalizada `attributes`, `extensions`, `voided` ou não relacionada. Colocar dados personalizados nos locais de extensão definidos. |

### Propriedades do agente, verbo e atividade

| Propriedade | Tipo | Objetivo e limites |
| --- | --- | --- |
| `actor.name` | cadeia de caracteres | Nome legível por humanos opcional. Isso não identifica ou renomeia um usuário do ALM. |
| `actor.mbox` | cadeia de caracteres | Identidade da caixa de correio registrada para a instrução do aluno do ALM. Use uma identidade compatível, não identificadores concorrentes. |
| `actor.objectType` | cadeia de caracteres | Use `Agent` nos exemplos de conclusão. Um Grupo não é um substituto para a conclusão de um aluno mapeado. |
| `verb.id` | String IRI | Identidade de vocabulário estável da ação. |
| `verb.display` | mapa de idiomas | Texto de ação localizado opcional, por exemplo `{"en-US":"completed"}`. |
| `object.id` | String IRI | Identidade da Atividade Estável. Copie o IRI do módulo ALM salvo ao atualizar esse módulo. |
| `object.objectType` | cadeia de caracteres | `Activity` para o exemplo de conclusão. Quando omitido para um objeto com forma de atividade, o formulário de atividade é usado. |
| `object.definition` | objeto | Dados opcionais descritivos/de interação sobre essa atividade lógica. |
| `object.definition.name` | mapa de idiomas | Título da Atividade Localizada. Não renomeia o curso ALM. |
| `object.definition.description` | mapa de idiomas | Descrição da Atividade Localizada. |
| `object.definition.type` | String IRI | Tipo de atividade do vocabulário, como lição, avaliação ou cmi.interaction; não é um parâmetro de tipo de curso ALM. |
| `object.definition.moreInfo` | String de URL | Um local com informações legíveis, separado do identificador de atividades. |
| `object.definition.extensions` | Objeto JSON com chave IRI | Metadados de definição de Atividade Personalizada. |
| `object.definition.interactionType` | cadeia de caracteres | Categoria de interação para registros de pergunta/interação. Use os valores de interação compatíveis correspondentes descritos abaixo. |
| `object.definition.correctResponsesPattern` | matriz de strings | Padrões de resposta para uma interação. Inclua um tipo de interação ao fornecer padrões de resposta corretos. |
| `object.definition.choices` | matriz de componentes | Opções de escolha para uma escolha ou interação de sequenciamento. |
| `object.definition.scale` | matriz de componentes | Opções de dimensionamento para uma interação do likert. |
| `object.definition.source` | matriz de componentes | Componentes de origem para interações correspondentes. |
| `object.definition.target` | matriz de componentes | Componentes de destino para interações correspondentes. |
| `object.definition.steps` | matriz de componentes | Etapas para interações de desempenho. |
| Componente `id` | cadeia de caracteres | Um identificador local de escolha/escala/etapa definido pelo provedor de atividades. Não é um UUID de instrução ou uma ID de usuário do ALM. |
| Componente `description` | mapa de idiomas | Descrição localizada do componente de interação. |
| Chave do mapa de idiomas, como `en-US` | tag de idioma | Identificador de idiomas. Cada valor é uma string; um mapa de idioma não é um valor de texto simples. |

Para instruções do aluno do ALM e operações do Perfil do Agente, use a identidade `mbox` registrada. Somente `mbox` é suportado pelo ator: uma identidade `account`, `openid` ou `mbox_sha1sum` copiada de um exemplo geral de xAPI foi rejeitada com HTTP 400 e um corpo vazio. A caixa de correio deve pertencer a um usuário ativo na mesma conta e um token de aluno deve usar a própria caixa de correio do aluno. Uma autoridade preenchida pelo servidor ou um modelo de Pessoa pode ter uma forma de identidade diferente.

Os valores de interação usados para definições de interação xAPI incluem `true-false`, `choice`, `fill-in`, `long-fill-in`, `matching`, `performance`, `sequencing`, `likert`, `numeric` e `other`. Mantenha a codificação de resposta e as matrizes de componentes consistentes com a interação selecionada. Um registro de nível de pergunta, por si só, não conclui o módulo ALM cujo IRI identifica todo o treinamento.

### Propriedades de resultado e efeitos de aprendizado

| Propriedade | Tipo | Finalidade e comportamento |
| --- | --- | --- |
| `result.completion` | booleano | Estado de conclusão da atividade/módulo mapeado. Não o deduza de uma pontuação. |
| `result.success` | booleano | Estado de êxito/aprovação, separado da conclusão. |
| `result.score.scaled` | número | Pontuação normalizada; deve estar entre -1 e 1. Forneça uma fração não negativa para um resultado de porcentagem normal. |
| `result.score.raw` | número | Pontuação obtida na escala do provedor. |
| `result.score.min` | número | Limite inferior de escala bruta, não um limite de passagem. |
| `result.score.max` | número | Limite superior de escala bruta. Manter o máximo no mínimo ou acima dele e o bruto dentro dos limites fornecidos. |
| `result.response` | cadeia de caracteres | Resposta do aluno ou resposta específica da atividade. Isso enriquece o registro; ele não é um ponto de extremidade de configuração de pergunta do quiz do ALM automático. |
| `result.duration` | Sequência de caracteres de duração ISO | Tempo decorrido, por exemplo, `PT12M30S` por 12 minutos e 30 segundos. Para um resultado de módulo mapeado, a duração pode ser adicionada ao tempo de aprendizado acumulado. |
| `result.extensions` | Objeto JSON com chave IRI | Dados de resultado personalizados. Uma extensão de classificação reconhecida pelo ALM pode ter um efeito diferente da sua própria extensão descritiva. |

Use horas/minutos/segundos decorridos para o tempo de aprendizado do módulo em vez de meses ou anos corridos. Não use uma pontuação para codificar o progresso, não envie uma duração como um número não qualificado e não reproduza novamente um evento em um novo UUID apenas para verificar a conclusão.

O ALM resolve o aluno, curso, módulo e instância do curso antes de aplicar o resultado do módulo. Um resultado correspondente pode marcar o aprendizado como iniciado, atualizar os valores de conclusão/sucesso/pontuação fornecidos, adicionar duração e acionar verificações de conclusão. Ainda pode haver outros requisitos do curso. Não prometa que um resultado armazenado é equivalente a um curso concluído.

**O que decide o progresso do módulo.** O `verb` da instrução não é usado para atualizar o progresso do módulo. Qualquer instrução cuja `object.id` corresponda ao IRI de Atividade de um módulo e que carregue um `result` pode atualizar esse módulo para o aluno resolvido e a instância do curso:

- `result.completion: true` marca o módulo como concluído e registra a instrução `timestamp` como a data de conclusão. Uma instrução posterior com `result.completion: false` substitui o estado de conclusão armazenado, portanto, não envie `completion: false` para um módulo que o aluno já concluiu, a menos que você pretenda essa alteração.
- `result.success` e os valores `result.score` substituem os valores armazenados de instruções anteriores. `result.duration` foi adicionado ao tempo acumulado.
- A primeira instrução com um `result` para um módulo que não foi iniciado registra a instrução `timestamp` como a data de início.

**Como a instância do curso é escolhida.** Quando você enviá-lo, o ALM usará a extensão `courseInstanceId` no `object.definition.extensions` (um IRI que termina em `/object/extensions/courseInstanceId`; solicite ao Suporte do ALM o IRI exato para o seu ambiente). Caso contrário, o ALM usará a única inscrição do aluno no curso. Se o aluno não estiver inscrito ou tiver mais de um, o ALM não poderá escolher uma instância. A solicitação ainda é bem-sucedida com uma resposta normal e a instrução é armazenada, mas o resultado do módulo é **não** atualizado. Quando um aluno tem mais de uma inscrição em um curso, incluindo uma inscrição adicional criada por meio de várias inscrições, sempre envie a extensão `courseInstanceId`. Consulte [6.11 Alunos com mais de uma inscrição em um curso](#learners-with-more-than-one-enrollment-in-a-course).

### Propriedades do contexto

| Propriedade | Tipo | Objetivo e limites |
| --- | --- | --- |
| `context.registration` | String do UUID | Correlaciona instruções relacionadas para uma experiência ou tentativa. Não é uma ID de registro do ALM nem um comutador de instância automático. |
| `context.instructor` | Agente ou Grupo | O contexto do professor. A validação do ator também se aplica a esta identidade: um administrador pode usar um agente da mesma conta qualificado; um aluno não deve usar este campo para enviar uma identidade do agente não autorizada de outra forma. |
| `context.team` | Grupo | O contexto da equipe; os membros permanecem sujeitos às verificações de identidade e permissão aceitas. Não insira identidades de Grupo no exemplo de conclusão do aluno na linha de base sem testar o fluxo de trabalho pretendido. |
| `context.contextActivities` | objeto | Associações de atividade usando os quatro arrays abaixo. |
| `context.contextActivities.parent` | matriz de Atividades | Uma atividade que contém diretamente, como o curso externo que contém esta lição. |
| `context.contextActivities.grouping` | matriz de Atividades | Associações mais amplas, como um programa ou agrupamento organizacional de aprendizado. |
| `context.contextActivities.category` | matriz de Atividades | Um vocabulário de categoria/perfil que descreve a convenção da instrução; não um documento de perfil do usuário do ALM. |
| `context.contextActivities.other` | matriz de Atividades | Associações de Atividade Adicionais não representadas pelas categorias anteriores. |
| Atividade de Contexto `id` e `objectType` | String e string de IRI | Os mesmos campos de identidade da Atividade usados em `object`; esses exemplos usam `objectType: Activity`. |
| `context.revision` | cadeia de caracteres | Revisão do conteúdo com experiência. Isso não altera a versão do módulo ALM. |
| `context.platform` | cadeia de caracteres | A plataforma em que a experiência ocorreu. |
| `context.language` | cadeia de caracteres da marca de idioma | O idioma da experiência, por exemplo, `en-US`. Isso não altera a preferência de interface do usuário do aluno. |
| `context.statement` | Objeto StatementRef | Referência a outra instrução relacionada; use sua UUID real e `objectType: StatementRef`. |
| `context.extensions` | Objeto JSON com chave IRI | Circunstâncias personalizadas desta experiência. |

Se `revision` ou `platform` for incluído, o objeto de instrução deverá ser uma Atividade. Não os adicione a um objeto Agent, Group, StatementRef ou SubStatement esperando o mesmo comportamento.

### Extensões: escolha o local certo e as teclas estáveis

| Localização | Use-o para | Exemplos na carga expandida |
| --- | --- | --- |
| `object.definition.extensions` | Propriedades da atividade/conteúdo lógico. | `.../module-category` = `safety`; `.../content-version` = `2.0`. |
| `context.extensions` | As circunstâncias desta experiência específica. | `.../delivery-mode` = `external-platform`; `.../tags` = matriz de cadeia de caracteres de integração/segurança. |
| `result.extensions` | Resultados ou feedback medidos. | `.../attempt-number` = 1; `.../competency-breakdown` = o objeto numérico; `.../feedback` = a cadeia de comentários. |

Cada chave de extensão deve ser um IRI completo. Prefira um vocabulário existente ou um namespace que sua organização possua ou tenha permissão para usar. Mantenha o mesmo significado e forma de valor JSON para cada tecla nas instruções. Os valores podem ser strings, números, booleanos, matrizes ou objetos; o ALM não exige que cada valor de extensão seja uma string.

As chaves `procedure` e `judgement` dentro do valor de detalhamento de competência são nomes de métrica definidos pelo aplicativo, cada um com um valor numérico. Eles não são IDs de habilidades do ALM e não conferem uma habilidade do ALM. O valor `tags` é uma matriz de cadeias de caracteres, não uma cadeia de caracteres separada por vírgulas. Nenhuma dessas chaves personalizadas de exemplo fornece um token, altera uma função, cria uma inscrição ou substitui a política do curso.

O ALM pode reconhecer extensões de resultados designadas para o progresso e os comentários do módulo. Seus IRIs exatos devem ser os identificadores do ALM configurados e aprovados para seu ambiente. Não adivinhe esses IRIs de um nome de host nem trate uma chave personalizada arbitrária que termine em `progress` ou `comment` como uma instrução de classificação ALM. As chaves `example.com` acima são dados personalizados descritivos.

Confirme uma extensão adicionada lendo a instrução armazenada exata e verificando seu posicionamento, chave IRI, tipo de valor e valor. Não presuma que uma chave personalizada seja um filtro de Instrução suportado ou uma coluna de relatório dedicada.

### Atribuição e objetos de instrução polimórfica

| `object.objectType` | Campos-chave | Significado e cuidado no ALM |
| --- | --- | --- |
| `Activity` | `id`, `definition` opcional | O formulário de conclusão do módulo mapeado. |
| `Agent` | `mbox`, `name` opcional | Uma experiência sobre uma pessoa. As verificações de identidade do Agente aceitas ainda são aplicáveis; não é o formulário de Atividade usado para a conclusão do módulo. |
| `Group` | Identidade e membros do grupo | Um modelo geral de xAPI. Não o substitua pela conclusão de um aluno individual do ALM ou assuma o suporte irrestrito do fluxo de trabalho do grupo. |
| `StatementRef` | UUID `id` | Uma referência a uma instrução armazenada, incluindo o destino de uma instrução de anulação. |
| `SubStatement` | `actor`, `verb`, `object`, resultado/contexto/carimbo de data/hora opcional | Uma instrução incorporada. Ele não pode conter outra SubStatement como objeto e não tem um LRS UUID autônomo. |

Uma resposta `authority` pode ser um Agente ou um Grupo representando o aplicativo e o remetente autenticado. Para um Grupo, `member` é uma matriz; um membro pode incluir um aplicativo `account` com `homePage` e `name`. Esses são valores de atribuição, não credenciais ou IDs de conta do ALM recém-emitidas. Leia o tipo de objeto antes de assumir que cada autoridade é um Agente somente de email.

### Propriedades do anexo

| Propriedade | Tipo | Finalidade e requisitos |
| --- | --- | --- |
| `attachments` | matriz | Um ou mais objetos de metadados, não os bytes do arquivo binário. |
| `attachments[].usageType` | String IRI | Por que o anexo acompanha a declaração. Obrigatório. |
| `attachments[].display` | mapa de idiomas | Nome do anexo legível por humanos. Obrigatório. |
| `attachments[].description` | mapa de idiomas | Descrição mais completa opcional. |
| `attachments[].contentType` | Cadeia de caracteres MIME | O tipo de mídia de arquivo real. Obrigatório. |
| `attachments[].length` | número inteiro | Comprimento de byte diferente de zero real. Necessário para estes exemplos/fluxos de trabalho. |
| `attachments[].sha2` | cadeia de caracteres de hash | Hash dos bytes de anexo reais. Obrigatório; nunca invente um hash fictício para um upload real. |
| `attachments[].fileUrl` | String de URL | Local aprovado para recuperação do arquivo quando ele não é fornecido como conteúdo com várias partes. |
| Várias partes `X-Experience-API-Hash` | valor do cabeçalho | Corresponde uma parte de anexo fornecida ao seu hash de metadados. |

As amostras de conclusão intencionalmente omitem anexos para que não dependam de um arquivo indisponível, hash falso ou URL de prova de exemplo. Se você adicionar um anexo, forneça os metadados reais necessários e o conteúdo do arquivo na solicitação de várias partes suportada ou a referência de arquivo apropriada. O manuseio de anexos multipartes do ALM não é uma interface em lote binária de várias instruções gerais. Use uma única instrução para um upload de várias partes e verifique os bytes carregados e o hash durante a recuperação.

Manter os metadados, o hash, o comprimento de bytes e o URL do arquivo do anexo original no diário de integração. As respostas GET da Instrução ALM podem omitir a matriz de metadados `attachments`, incluindo da parte JSON de uma resposta com várias partes `attachments=true`. O conteúdo carregado ainda pode ser retornado em partes múltiplas separadas com cabeçalhos de conteúdo e um hash correspondente. Uma referência `fileUrl` sozinha não significa que o ALM baixe ou espelhe esse arquivo; não espere uma parte adicional do conteúdo do arquivo apenas porque a referência foi aceita.

Para obter orientações adicionais de design de campo, consulte [Instruções 101](https://xapi.com/statements-101/), [Resultado](https://xapi.com/blog/deep-dive-result/), [Contexto](https://xapi.com/blog/deep-dive-context/), [Extensões](https://xapi.com/blog/deep-dive-extensions/) e [Anexos](https://xapi.com/blog/deep-dive-attachments/).

### Alunos com mais de uma inscrição em um curso

Um aluno pode manter mais de uma inscrição no mesmo curso: uma inscrição principal e, quando o curso permite várias inscrições, inscrições adicionais em outras instâncias. A seção de várias inscrições do guia do desenvolvedor do Objeto de aprendizado descreve como essas inscrições são criadas. O ALM aplica um resultado de módulo a uma instância do curso, portanto, uma instrução para esse aluno deve identificar a instância desejada.

**Como o ALM escolhe a instância.** Para uma instrução de um provedor de atividades externo, o ALM resolve a instância nesta ordem:

1. **A extensão `courseInstanceId`.** Se `object.definition.extensions` contiver a extensão `courseInstanceId`, o ALM usará seu valor como a instância. O valor é a ID da instância numérica, por exemplo `81401`, não a ID pública `course:70001_81401`.
2. **As inscrições do aluno no curso.** Sem a extensão, o ALM analisa todas as inscrições do aluno no curso: a inscrição principal e todas as inscrições adicionais, em qualquer estado, incluindo inscrições concluídas. Ele usa a instância somente quando há exatamente uma inscrição.
3. **Um IRI de módulo específico de instância.** Se o IRI de atividade do módulo pertencer a uma instância específica do curso em vez do módulo como um todo, o ALM poderá obter a instância do IRI quando as duas primeiras etapas não derem nenhuma instância. Pergunte ao autor ou administrador se o IRI do módulo é específico da instância; não confie nesta etapa.
4. **Nenhuma instância.** Se nenhuma das etapas fornecer uma instância, o ALM não atualizará o resultado do módulo. A solicitação ainda retorna uma resposta de sucesso e a instrução é armazenada.

`context.registration` não participa desta escolha.

| As inscrições do aluno no curso | Extensão `courseInstanceId` | Resultado do módulo |
| --- | --- | --- |
| Exatamente uma inscrição | Não enviado | Aplicado à instância dessa inscrição |
| Uma inscrição principal e uma ou mais inscrições adicionais | Não enviado | Não aplicado, a menos que o módulo IRI seja específico da instância |
| Qualquer número | Enviado | Aplicado à instância na extensão. Enviar uma instância na qual o aluno está inscrito |
| Nenhum | Não enviado | Não aplicado. O aluno deve estar inscrito |

**O que enviar.**

- Envie a extensão `courseInstanceId` em cada instrução de conclusão ou progresso de um curso que permita várias inscrições, mesmo quando o aluno tiver apenas uma inscrição hoje. Adicionar uma inscrição adicional posteriormente altera como as instruções sem a extensão são resolvidas: elas param de atualizar o módulo.
- Use a ID numérica da instância na qual o aluno está inscrito. Leia-o de `data.relationships.loInstance.data.id` da inscrição pretendida (por exemplo, `course:70001_81401`) e mantenha o número após o sublinhado. A lista de alunos retorna inscrições adicionais somente com `includeMultiInstanceEnrollments=true`. Você também pode ler as IDs de instância nos detalhes do curso com `include=instances`, conforme mostrado em [Descobrir o IRI do módulo até a v2](#discover-the-module-iri-through-v2).
- Peça ao suporte do ALM a extensão exata do IRI para seu ambiente. Termina em `/object/extensions/courseInstanceId`.

**Exemplo.** A extensão está na definição de Atividade de `object`. Substitua a base de extensão pelo IRI exato do suporte a ALM e substitua a caixa de correio, o IRI de atividade e a ID da instância pelos valores da sua conta.

```json
{
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/completed"
  },
  "actor": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent"
  },
  "object": {
    "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
    "objectType": "Activity",
    "definition": {
      "extensions": {
        "https://REPLACE-WITH-BASE-FROM-ALM-SUPPORT/object/extensions/courseInstanceId": 81401
      }
    }
  },
  "result": {
    "success": true,
    "completion": true
  }
}
```

**Confirme o resultado.**

1. Leia a UUID da instrução retornada com `GET /statements?statementId={returned-uuid}`.
2. Leia a inscrição da instância pretendida pela sua própria ID de inscrição, com `include=loResourceGrades.loResource`, e confirme o resultado do módulo. Verifique se as outras inscrições do aluno no curso não foram alteradas.
3. Se o módulo não foi alterado e a resposta foi um sucesso, verifique primeiro o número de inscrições e o valor da extensão. Um resultado de módulo ignorado não é relatado como um erro.

## Demonstrativo

Use Demonstrativos para registrar, recuperar e invalidar experiências de aprendizado. Um evento completed-module pertence a esse conjunto. POST e PUT armazenam registros; nem é uma edição de estilo PATCH de uma instrução existente.

### Ponto de extremidade 1: POST /statement

**Finalidade:** armazenar uma instrução de aprendizado ou uma pequena matriz de instruções. O corpo de conclusão de um objeto é útil quando uma plataforma externa conclui um módulo xAPI do ALM.

| Item | Regra |
| --- | --- |
| Aluno | `learner:xapi`; cada Agente de Aluno relevante deve ser aprovado na validação de identidade do chamador. |
| Administrador | `admin:xapi`; Agentes de conta registrados qualificados. |
| Corpo da solicitação | Instrução ou array JSON bruto; obrigatório. |
| Paginação | Nenhuma para a resposta write; normalmente é uma matriz de UUIDs de instrução. |
| Classificação | Não aplicável à gravação. |
| Incluir | Sem suporte para qualquer função; somente resposta xAPI/documento bruta. |
| Tratamento de taxa | Nenhuma taxa numérica fixa estabelecida aqui; use volumes associados e siga [orientação de limitação](#server-errors-and-throttling). |

| Parâmetro/cabeçalho | Obrigatório | Finalidade |
| --- | --- | --- |
| `X-Experience-API-Version` | Sim | Enviar `1.0.3`. |
| `Content-Type` | Sim para este exemplo | Enviar `application/json`. |
| `Authorization` | Sim | Correspondência da concessão do portador da xAPI. |
| corpo JSON | Sim | A instrução em si ou uma matriz; sem envelope `data` ou `attributes`. |
| Instrução `id` | Não para POST | UUID nova para um novo evento; mantenha o mesmo UUID para nova tentativa/verificação. |

**Pré-requisitos e substituições:** siga a [configuração do módulo](#set-up-an-xapi-module-and-test-course). Substitua a caixa de correio pelo aluno registrado autorizado e o IRI de atividade pelo IRI de módulo da xAPI salvo. As chamadas de contexto do aluno não podem atribuir o evento a outro aluno. Um IRI correspondente não cria uma inscrição.

**Solicitação HTTP:**

```http
POST https://captivateprimelrs.adobe.com/api/xapi/statements
Authorization: Bearer <access-token>
X-Experience-API-Version: 1.0.3
Content-Type: application/json
Accept: application/json
```

**JSON pronto para colagem:**

```json
{
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/completed"
  },
  "actor": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent"
  },
  "object": {
    "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
    "objectType": "Activity"
  },
  "result": {
    "score": {
      "max": 100,
      "min": 30,
      "raw": 70,
      "scaled": 0.77
    },
    "success": true,
    "completion": true
  }
}
```

Todas as chaves são explicadas em [a tabela de campo de conclusão](#every-key-in-the-completion-sample). Para valores opcionais de nome, definições localizadas, duração, contexto e extensão personalizada, use a [carga expandida](#add-descriptive-information-context-and-custom-results) explicada separadamente. Não publique ambos os exemplos como dois registros do mesmo evento.

**Resposta típica a novo evento:** `200 OK`, com uma matriz UUID:

```json
[
  "2b5581fa-413c-4f11-8ad8-fa604c408d16"
]
```

O UUID é a nova identidade de declaração. Não é uma ID de usuário, atividade ou inscrição. Para uma solicitação de matriz, retenha as IDs retornadas e confirme os registros desejados em vez de depender apenas da extensão da matriz após uma nova tentativa incomum.

**Corpo de lote pequeno:** a matriz abaixo mostra a forma JSON para um evento. Adicione somente eventos genuinamente distintos com seus próprios UUIDs.

```json
[
  {
    "verb": {
      "id": "http://adlnet.gov/expapi/verbs/completed"
    },
    "actor": {
      "mbox": "mailto:xyzuser@example.com",
      "objectType": "Agent"
    },
    "object": {
      "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
      "objectType": "Activity"
    },
    "result": {
      "score": {
        "max": 100,
        "min": 30,
        "raw": 70,
        "scaled": 0.77
      },
      "success": true,
      "completion": true
    },
    "id": "2b5581fa-413c-4f11-8ad8-fa604c408d16"
  }
]
```

**Confirme o resultado:**
1. Manter cada UUID retornado.
2. Leia cada registro pretendido usando instruções GET /apenas com `statementId`, além de todas as opções de formato de resposta com suporte.
3. Confirme a identidade do ator, o IRI da atividade e o resultado; permita a visibilidade do registro após o processamento.
4. Verifique o módulo mapeado e a instância relevante do curso separadamente.

**Erros e avisos:**
- `401` ou outra falha de autorização: Falhas de autenticação e concessão: consulte [permissões](#authentication-and-permissions). Um token v2 válido sozinho não estabelece acesso xAPI.
- `400`: JSON malformado/sem suporte, identidade inválida, IDs conflitantes dentro de um lote, pontuações/vezes inválidas ou anexos inválidos. Siga [verificações JSON](#headers-query-values-and-json) e [verificações de identidade](#identity-course-and-activity-checks).
- `409`: uma UUID existente está em conflito com o registro enviado. Siga [as verificações de ID de instrução](#statement-ids-duplicates-and-voiding).
- `500`: falha no processamento; siga a [orientação sobre erro do servidor](#server-errors-and-throttling) e verifique as IDs originais antes de tentar novamente.
- Uma matriz vazia pode retornar `200` com `[]`. Uma UUID comparável armazenada anteriormente pode retornar `204` em vez de uma nova matriz de UUID. Nenhuma resposta prova que todos os novos eventos em um lote de repetições mistas foram armazenados.
- **UUID existente em um lote.** Se qualquer ID de instrução na matriz já estiver armazenada com conteúdo comparável, toda a solicitação retornará `204` sem corpo e nenhuma das outras instruções na matriz será armazenada, incluindo as novas. Uma ID armazenada com conteúdo diferente retorna `409`. Uma ID repetida na mesma matriz, ou qualquer instrução inválida, retorna `400` para toda a solicitação e nada é armazenado; a verificação de uma ID já armazenada é executada primeiro, de modo que um lote que contém uma pode retornar `204` antes que as outras instruções sejam validadas. Envie instruções que você não enviou antes em uma solicitação separada.
- **O armazenamento é assíncrono.** Uma instrução é armazenada logo após a solicitação ser aceita, portanto, a verificação de duplicatas de uma nova tentativa imediata pode não ser feita. Repetir imediatamente com o mesmo ID de instrução pode aplicar a pontuação e a duração do resultado uma segunda vez, e uma GET logo após um POST bem-sucedido pode temporariamente não encontrar a instrução. Aguarde antes de ler a instrução novamente e não a reenvie apenas porque ainda não está visível.
- A duração e os efeitos de correção tornam uma nova tentativa de UUID insegura para o mesmo evento de aprendizado. Não há garantia transacional automática ou máxima de contagem de lotes neste guia.

### Ponto de extremidade 2: PUT /statement

**Finalidade:** armazene uma única Instrução na UUID que seu aplicativo atribuiu. Use-o para um novo evento com uma identidade conhecida, e não para alterar um registro armazenado.

| Item | Regra |
| --- | --- |
| Aluno | `learner:xapi`; o ator do aluno deve corresponder ao chamador. |
| Administrador | `admin:xapi`; o ator deve estar qualificado na conta. |
| Corpo da solicitação | Uma instrução JSON bruta; obrigatório. |
| Paginação | Nenhum. |
| Classificação | Nenhum. |
| Incluir | Sem suporte para qualquer função; somente resposta xAPI/documento bruta. |
| Tratamento de taxa | Nenhuma taxa numérica fixa estabelecida aqui; use volumes associados e siga [orientação de limitação](#server-errors-and-throttling). |

| Parâmetro/cabeçalho | Obrigatório | Finalidade |
| --- | --- | --- |
| `statementId` | Sim | Consulte o UUID para o registro. Gere um UUID novo para um novo evento ou use o UUID de evento original para uma repetição controlada. |
| `X-Experience-API-Version` | Sim | `1.0.3`. |
| `Authorization` | Sim | Correspondência da concessão do portador da xAPI. |
| `Content-Type` | Sim para JSON | `application/json`. |
| corpo JSON | Sim | Uma declaração. Se o corpo `id` estiver presente, ele deverá ser igual a `statementId`. |

**Pré-requisitos e substituições:** use o mesmo aluno registrado, IRI do módulo salvo, inscrição e condições de função como POST. Substitua o UUID da consulta pelo UUID deste evento. O corpo a seguir deliberadamente omite `id`, portanto, não há incompatibilidade de identidade de caminho/corpo.

**Solicitação HTTP:**

```http
PUT https://captivateprimelrs.adobe.com/api/xapi/statements?statementId=2b5581fa-413c-4f11-8ad8-fa604c408d16
X-Experience-API-Version: 1.0.3
Content-Type: application/json
Authorization: Bearer <access-token>
```

**JSON pronto para colagem:**

```json
{
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/completed"
  },
  "actor": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent"
  },
  "object": {
    "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
    "objectType": "Activity"
  },
  "result": {
    "score": {
      "max": 100,
      "min": 30,
      "raw": 70,
      "scaled": 0.77
    },
    "success": true,
    "completion": true
  }
}
```

**Resposta:** `204 No Content` em êxito; não o analise como um objeto JSON. Um evento comparável repetido também pode produzir `204` sem alterar a instrução armazenada.

**Confirme:** GET /statement?statementId={the-same-uuid}, em seguida, verifique o registro e o módulo mapeado separadamente. Para um evento armazenado, preserve a identidade e o conteúdo originais em vez de tentar substituí-los.

**Erros e avisos:** UUID inválido/ausente, versão/cabeçalho inválido, corpo malformado, falha de identidade ou incompatibilidade de ID de corpo/consulta podem retornar `400`; uma UUID conflitante reutilizada pode retornar `409`; falhas de processamento podem retornar `500`. Siga [verificações de consulta/JSON](#headers-query-values-and-json), [verificações de identidade](#identity-course-and-activity-checks) e [verificações de ID/repetição de instrução](#statement-ids-duplicates-and-voiding). Falhas de autenticação e concessão: consulte [permissões](#authentication-and-permissions). Um token v2 válido sozinho não estabelece acesso xAPI.

### Ponto de extremidade 3: GET /statement

**Finalidade:** recuperar uma instrução normal ou anulada por UUID ou uma coleção filtrada para um fluxo de trabalho de registro de aprendizado aprovado.

| Item | Regra |
| --- | --- |
| Aluno | `learner:xapi`; o filtro de coleção está restrito ao Agente autenticado. As leituras individuais também validam a identidade do aluno. `voidedStatementId` não está disponível como leitura irrestrita de aluno. |
| Administrador | `admin:xapi`; registros de conta, incluindo leituras de instrução anulada qualificadas. |
| Corpo da solicitação | Somente consulta: sem corpo. |
| Paginação | `limit`, `offset` e retornou `more` continuação. Limite por defeito efetivo 5. |
| Classificação | O tempo armazenado é decrescente por padrão; `ascending=true` solicita ordem crescente. |
| Incluir | Sem suporte para qualquer função; somente resposta xAPI/documento bruta. |
| Tratamento de taxa | Nenhuma taxa numérica fixa estabelecida aqui; use volumes associados e siga [orientação de limitação](#server-errors-and-throttling). |

| Consulta/cabeçalho | Obrigatório | Padrão/tipo | Objetivo e restrições |
| --- | --- | --- | --- |
| `X-Experience-API-Version` | Sim | `1.0.3` | Cabeçalho de versão necessário. |
| `Authorization` | Sim | Token do portador | Correspondência da concessão xAPI. |
| `statementId` | Não | String do UUID | Recuperar um registro não anulado. Não combine com filtros de coleção. |
| `voidedStatementId` | Não | String do UUID | Recupera um registro original que foi anulado. Mutuamente exclusivo com `statementId`; as leituras do aluno são restritas. |
| `agent` | Não | Agente estripado JSON | O administrador seleciona um agente de conta registrado; a identidade do aluno é restrita ao chamador. |
| `verb` | Não | String IRI | Filtrar por `verb.id` a partir do vocabulário ou de um registro anterior. |
| `activity` | Não | String IRI | Filtrar por ID de Atividade. Ele não está nomeado como `activityId` neste ponto de extremidade. |
| `registration` | Não | String do UUID | Filtrar pelo `context.registration` gravado. |
| `related_agents` | Não | `false`, booleano | Expanda a Correspondência do agente para posições relacionadas do agente, como autoridade e contexto. Não concede permissões adicionais. |
| `related_activities` | Não | `false`, booleano | Chave opcional de correspondência de atividade. Não dependa dele para descobrir correspondências de Atividade somente de contexto; use a orientação abaixo. |
| `since` | Não | Data e hora ISO | Armazenado estritamente após este período. |
| `until` | Não | Data e hora ISO | Armazenado neste horário ou antes. |
| `limit` | Não | Efetivo 5, inteiro | Tamanho de página limitado positivo; valores não positivos usam o padrão. |
| `offset` | Não | 0, inteiro | Número de linhas ignoradas; prefira a continuação retornada. |
| `ascending` | Não | `false`, booleano | Ordenar por hora armazenada. |
| `format` | Não | `exact`, cadeia de caracteres | Valores permitidos: `exact`, `ids`, `canonical`. Mantenha `exact` para verificação completa do registro original. |
| `attachments` | Não | `false`, booleano | `true` solicita uma resposta com várias partes com manipulação de conteúdo de anexo. |
| `Accept-Language` | Não | Preferências de idioma | Relevante para renderização localizada/canônica; não é uma configuração de interface do usuário de autorização ou do aluno. |

**Restrições de registro único:** `statementId` e `voidedStatementId` não podem ser usados juntos. Não combine a ID com `agent`, `verb`, `activity`, `registration`, os sinalizadores relacionados, `since`, `until`, `offset`, `limit` ou `ascending`. `format` e `attachments` são opções de resposta, mas usam `format=exact` e nenhum anexo para a verificação de identidade mais simples.

**Descoberta de Atividade de Contexto:** uma resposta bem-sucedida com `related_activities=true` não é uma garantia de que todos os pais, grupos, categorias ou outras Atividades `contextActivities` correspondentes serão retornados. Mantenha a Activity ID principal como o filtro de Atividade confiável para os exemplos deste guia. Para um requisito de relatório somente de contexto, recupere o tempo armazenado/conjunto de registros autorizado apropriado e inspecione as matrizes `context.contextActivities` retornadas. Não interprete uma consulta somente de contexto vazia como prova de que nenhuma instrução foi gravada.

**Limpar chamada de coleta:**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/statements
X-Experience-API-Version: 1.0.3
Authorization: Bearer <access-token>
Accept: application/json
```

**Resposta típica da coleção:**

```json
{
  "statements": [
    {
      "verb": {
        "id": "http://adlnet.gov/expapi/verbs/completed"
      },
      "actor": {
        "mbox": "mailto:xyzuser@example.com",
        "objectType": "Agent"
      },
      "object": {
        "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
        "objectType": "Activity"
      },
      "result": {
        "score": {
          "max": 100,
          "min": 30,
          "raw": 70,
          "scaled": 0.77
        },
        "success": true,
        "completion": true
      },
      "id": "2b5581fa-413c-4f11-8ad8-fa604c408d16",
      "timestamp": "2026-01-15T10:30:00.000Z",
      "stored": "2026-01-15T10:30:02.000Z",
      "authority": {
        "mbox": "mailto:xyzuser@example.com",
        "objectType": "Agent"
      },
      "version": "1.0.3"
    }
  ],
  "more": "https://captivateprimelrs.adobe.com/api/xapi/statements?offset=1&limit=1"
}
```

Esta é uma página ilustrativa de uma linha com uma continuação. A URL `more` real transporta os parâmetros dessa solicitação; use a URL retornada em vez dessa URL de exemplo. `more` pode estar ausente. Uma consulta válida sem registros correspondentes pode retornar `{"statements":[]}`.

**Adicione um filtro e uma janela de tempo limitada:**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/statements?activity=https%3A%2F%2Fapp.externalPlatform.com%2Factivity%2F66422d385d73557e2c85ce9c1111&limit=5

GET https://captivateprimelrs.adobe.com/api/xapi/statements?activity=https%3A%2F%2Fapp.externalPlatform.com%2Factivity%2F66422d385d73557e2c85ce9c1111&since=2026-01-15T00%3A00%3A00.000Z&until=2026-01-15T23%3A59%3A59.000Z&limit=5&ascending=true
```

Substitua o IRI da atividade e a janela de tempo pelo seu alvo real de relatório. Um filtro de aluno da coleção pode corresponder ao agente autenticado no ator ou outra posição de agente direta suportada; isso não significa que cada instrução da conta esteja visível. Uma leitura de ID individual pode aplicar uma validação de identidade do aluno mais rigorosa do que uma associação de coleção.

**Chamada de registro único:**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/statements?statementId=2b5581fa-413c-4f11-8ad8-fa604c408d16
```

**Resposta de registro único:** a própria Instrução, não um wrapper de um elemento `statements`:

```json
{
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/completed"
  },
  "actor": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent"
  },
  "object": {
    "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
    "objectType": "Activity"
  },
  "result": {
    "score": {
      "max": 100,
      "min": 30,
      "raw": 70,
      "scaled": 0.77
    },
    "success": true,
    "completion": true
  },
  "id": "2b5581fa-413c-4f11-8ad8-fa604c408d16",
  "timestamp": "2026-01-15T10:30:00.000Z",
  "stored": "2026-01-15T10:30:02.000Z",
  "authority": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent"
  },
  "version": "1.0.3"
}
```

`id` é o registro UUID, `timestamp` é a hora do evento, `stored` é a hora de armazenamento LRS, `authority` é a atribuição de envio e `version` é a versão xAPI. Os campos de ator/verbo/objeto/resultado são explicados na seção 6. Os valores de autoridade podem diferir entre envios do aluno e do administrador.

**Formatos de resposta:** `exact` é a representação de registro padrão. `ids` reduz a identificação de objetos e pode omitir detalhes de exibição/nome/definição. `canonical` usa as definições armazenadas disponíveis e as preferências de idioma. Não exija as mesmas chaves descritivas ou detalhes de anexo de todos os formatos e não transforme esses formatos em solicitações v2 `include`.

Use `exact` para verificação de registro de rotina. Se uma leitura não exata falhar ou atingir o tempo limite, tente novamente o mesmo UUID com `format=exact` em vez de alterar ou postar novamente o evento de aprendizado. Uma leitura exata bem-sucedida não garante que outra representação do mesmo registro seja bem-sucedida. Se a falha for específica de uma representação, mantenha os detalhes do status/solicitação ocultos e entre em contato com o suporte do ALM.

**Erros e avisos:**
- Versão inválida, parâmetro desconhecido, Agent/UUID/time malformado ou filtros de ID única incompatíveis podem retornar `400`. Siga [as verificações de solicitação](#headers-query-values-and-json).
- Um UUID de instrução normal não existente pode retornar `404`. A leitura de um original anulado até `statementId` também pode retornar `404`; uma solicitação de registro anulado incorreta retorna `400`, e um token de aluno que lê com `voidedStatementId` sempre retorna `400`. Siga [verificações de ID/anulação](#statement-ids-duplicates-and-voiding).
- A incompatibilidade de chamador/agente pode retornar `400`, mesmo que o token seja válido. Siga [verificações de identidade](#identity-course-and-activity-checks).
- Erros de processamento podem retornar `500`. Falhas de autenticação e concessão: consulte [permissões](#authentication-and-permissions). Um token v2 válido sozinho não estabelece acesso xAPI.
- Não adicione os parâmetros `include`, `ids`, `sort` ou v2 `page[...]`. Siga `more` somente no contexto de solicitação LRS/conta confiável e não o trate como um ponto de verificação de sincronização durável.

## Agentes

### Ponto de extremidade 4: GET /agents

**Finalidade:** obter informações combinadas de Pessoa para um Agente de conta registrado. Isso não cria um usuário do ALM, emite uma UUID de usuário ou enumera cada aluno.

| Item | Regra |
| --- | --- |
| Aluno | `learner:xapi`; pesquisa de agente de conta registrada. Informações pessoais da Protect no aplicativo em volta. |
| Administrador | `admin:xapi`; pesquisa de agente de conta registrada. |
| Corpo da solicitação | Somente consulta: sem corpo. |
| Paginação | Nenhuma; As informações pessoais são um objeto que contém matrizes de identidade. |
| Classificação | Nenhum. |
| Incluir | Sem suporte para qualquer função; somente resposta xAPI/documento bruta. |
| Tratamento de taxa | Nenhuma taxa numérica fixa estabelecida aqui; use volumes associados e siga [orientação de limitação](#server-errors-and-throttling). |

| Parâmetro/cabeçalho | Obrigatório | Finalidade |
| --- | --- | --- |
| `agent` | Sim | Agente estripado JSON. Use o `mbox` registrado com `mailto:`; obtenha o email por meio de um usuário autorizado lido. |
| `X-Experience-API-Version` | Sim | `1.0.3`. |
| `Authorization` | Sim | Correspondência da concessão xAPI. |

**Valor de consulta lógica:**

```json
{
  "mbox": "mailto:xyzuser@example.com",
  "objectType": "Agent"
}
```

**Solicitação HTTP codificada:**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/agents?agent=%7B%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%2C%22objectType%22%3A%22Agent%22%7D
X-Experience-API-Version: 1.0.3
Authorization: Bearer <access-token>
```

**Resposta ilustrativa:** `200 OK`:

```json
{
  "objectType": "Person",
  "name": [
    "Jordan Learner"
  ],
  "mbox": [
    "mailto:xyzuser@example.com"
  ]
}
```

`objectType` é **Pessoa**, não Agente. `name` e `mbox` são matrizes de valores combinados. O nome pode ser obtido do perfil da conta registrada em vez do texto opcional na consulta. Um modelo Person também pode representar matrizes de identidade padrão, como `account`, `openid` ou `mbox_sha1sum`; não suponha que elas possam substituir a caixa de correio ALM registrada em uma gravação de conclusão.

**Confirme:** verifique a caixa de correio e o nome registrados retornados, usando manipulação de dados aprovada. Mantenha a descoberta da ID de usuário do ALM no fluxo de trabalho de usuário v2 separado.

**Erros e advertências:** dados de versão/consulta/agente inválidos ou uma caixa de correio de aluno registrada desconhecida pode retornar `400`; uma resposta com falha pode ser `{}`. Não há `404` assumido para um Agente não registrado. Siga [verificações de consulta](#headers-query-values-and-json) e [verificações de usuário registrado](#identity-course-and-activity-checks). Falhas de autenticação e concessão: consulte [permissões](#authentication-and-permissions). Um token v2 válido sozinho não estabelece acesso xAPI.

## Atividade

### Ponto de extremidade 5: GET /activities

**Finalidade:** leia a definição armazenada de uma Atividade de conta por seu IRI. Use-a para inspecionar uma Atividade já representada no LRS; ela não é a API de criação de curso/módulo do ALM.

| Item | Regra |
| --- | --- |
| Aluno | `learner:xapi`; pesquisa de Atividade de conta. |
| Administrador | `admin:xapi`; pesquisa de Atividade de conta. |
| Corpo da solicitação | Somente consulta: sem corpo. |
| Paginação | Nenhuma; uma atividade. |
| Classificação | Nenhum. |
| Incluir | Sem suporte para qualquer função; somente resposta xAPI/documento bruta. |
| Tratamento de taxa | Nenhuma taxa numérica fixa estabelecida aqui; use volumes associados e siga [orientação de limitação](#server-errors-and-throttling). |

| Parâmetro/cabeçalho | Obrigatório | Finalidade |
| --- | --- | --- |
| `activityId` | Sim | IRI de Atividade Exata da configuração do módulo salvo ou de uma instrução Activity recuperada anteriormente. |
| `X-Experience-API-Version` | Sim | `1.0.3`. |
| `Authorization` | Sim | Correspondência da concessão xAPI. |

**Solicitação HTTP:**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/activities?activityId=https%3A%2F%2Fapp.externalPlatform.com%2Factivity%2F66422d385d73557e2c85ce9c1111
X-Experience-API-Version: 1.0.3
Authorization: Bearer <access-token>
```

**Resposta ilustrativa:** `200 OK`:

```json
{
  "objectType": "Activity",
  "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
  "definition": {
    "name": {
      "en-US": "Safe equipment operation"
    },
    "description": {
      "en-US": "External equipment safety module."
    },
    "type": "http://adlnet.gov/expapi/activities/lesson"
  }
}
```

O `id` é o IRI da Atividade. `definition` contém dados descritivos armazenados; seus `name` e `description` são mapas de linguagem e `type` é um IRI de vocabulário do tipo Atividade. Nem todas as atividades têm todas as chaves de definição opcionais. Esta resposta não retorna as relações de módulo ou inscrição v2.

**Confirme:** compare o IRI retornado exato com a configuração do módulo Autor e a Atividade na instrução armazenada. Um módulo publicado pode existir antes que sua definição de Atividade esteja disponível por meio da leitura de detalhes do LRS.

**Erros e advertências:** versão/consulta/IRI inválida pode retornar `400`; uma Atividade não armazenada para a conta retorna `404`. Uma ID de curso como `course:70001` não é um substituto para o IRI de módulo pretendido. Siga [Verificações de identidade de atividade](#identity-course-and-activity-checks). Falhas de autenticação e concessão: consulte [permissões](#authentication-and-permissions). Um token v2 válido sozinho não estabelece acesso xAPI.

## Estado

Documentos de estado mantêm dados de aplicativo para um **Agente e Atividade**, com uma UUID de registro opcional para uma experiência ou tentativa. Use este conjunto para marcadores, respostas salvas, páginas visitadas ou informações necessárias ao aplicativo externo para retomar uma experiência. Seu aplicativo escolhe o esquema do documento e lê os valores salvos ao retomar.

O estado é separado de um resultado de Instrução, um Perfil do Agente e um Perfil de Atividade. O armazenamento de `resumePosition`, `answers` ou outras chaves personalizadas não marca a conclusão de um módulo ALM, adiciona tempo de aprendizado, altera um perfil de aluno ou cria uma Instrução de aprendizado. Use as APIs de instrução para resultados de aprendizado e eventos de relatório.

### Preparar um fluxo de trabalho de estado

1. O **Administrador de Integração:** registra/autoriza o aplicativo para a concessão pretendida de `learner:xapi` ou `admin:xapi` na região da conta. Uma concessão somente v2 não é suficiente.
2. **Administrador:** confirme se a caixa de correio do aluno selecionado está registrada e qualificada na conta. Para um token de aluno, o agente fornecido deve corresponder ao aluno conectado.
3. **Provedor de atividades ou Autor:** forneça o IRI de Atividade absoluto exato usado por este fluxo de trabalho de aplicativo. O estado requer um esquema como `https:` ou `urn:`. Um identificador de módulo sem esquema não pode ser usado diretamente. Não anexe um esquema apenas para passar na validação, pois isso altera a identidade da Atividade.
4. Decida se o documento pertence a uma atividade entre tentativas ou a um registro. Omita `registration` para o primeiro; use o UUID de registro atribuído pelo provedor para o segundo. Um UUID de registro xAPI não é uma ID de registro composta do ALM.
5. Gere um UUID de estado novo para cada documento independente. Mantenha o mapeamento entre conta, agente, atividade, registro opcional, finalidade do documento lógico e UUID em seu aplicativo. O ALM não emite a UUID de Estado nem aceita um nome arbitrário, como `bookmark`, em seu lugar.
6. Crie com PUT, verifique com GET e use POST para obter atualizações. Processe o JSON ou documento raw retornado em seu aplicativo para restaurar a posição salva ou as respostas.

Nenhum curso ou inscrição publicado é necessário apenas para armazenar um documento estatal independente. Para o Estado vinculado a um módulo ALM, alinhe o aplicativo externo com o IRI absoluto salvo desse módulo. Um IRI válido separado usado para testar o documento não é vinculado automaticamente a um curso.

### Identificadores, esquemas e limites de identidade

| Valor | Onde obter | Usar |
| --- | --- | --- |
| `activityId` | Configuração do provedor de atividade, o IRI do módulo Autor salvo quando absoluto ou um registro de Atividade/Instrução existente. | IRI de atividade absoluto exato; não é uma ID de recurso/curso composto ou uma URL de inicialização automaticamente normalizada. |
| `agent` | Caixa de correio registrada de uma leitura de usuário v2 autorizado ou do fluxo de identidade do aplicativo aprovado. | Agente JSON isolado com `mbox: mailto:...`; URL-codifique-o uma vez. |
| `stateId` | Gere um UUID novo em seu aplicativo ao criar; GET a lista de estados específicos do contexto para recuperar UUIDs armazenados. | Necessário para PUT/POST e leituras/exclusões de documentos individuais. Não existe ponto de extremidade de emissão de ID de Estado. |
| `registration` | A UUID atribuída pelo provedor de atividades ou uma `context.registration` gravada anteriormente de uma Instrução. | Escopo de correlação opcional; não emitido por uma gravação de Estado e não intercambiável com uma ID de inscrição ALM. |
| ETag | Cabeçalho de resposta de uma GET de Estado preenchida. | Marca de conteúdo opaca; mantenha-a exatamente como retornada. Isso não faz do PUT ou POST de Estado uma atualização protegida. |
| Última modificação | Cabeçalho de resposta de um documento ou lista preenchida quando disponível. | Metadados de tempo de atualização do documento, não hora de armazenamento da instrução ou seu carimbo de data/hora de sessão personalizado. |

**Importante:** as UUIDs do documento de estado devem ser distintas para documentos independentes, incluindo entre atividades e registros. Uma pesquisa de Estado individual resolve a conta e a UUID após validar o contexto de solicitação e o Agente fornecidos; não é uma verificação de associação para os valores de Atividade/registro fornecidos. Use uma lista filtrada por contexto e seu próprio mapeamento para selecionar a UUID correta. Não encaminhe UUIDs arbitrários sob um token de administrador nem reutilize um UUID para alunos ou tentativas diferentes.

Uma lista sem `registration` pode conter documentos correspondentes entre registros, incluindo documentos criados sem um registro. Ao selecionar uma tentativa, forneça o UUID exato de registro. O `since` filtra as listas por hora de atualização do documento; ele não condiciona uma UUID de documento único lida.

### Ponto de extremidade 6: GET /activities/state

**Finalidade:** leia um documento de Estado ou descubra seus UUIDs armazenados para o Agente/Atividade fornecido e o registro opcional.

| Item | Regra |
| --- | --- |
| Aluno | `learner:xapi`; o Agente registrado fornecido deve ser o aluno autenticado. |
| Administrador | `admin:xapi`; o Agente fornecido deve ser um usuário registrado qualificado na conta. |
| Corpo da solicitação | Somente consulta: sem corpo. |
| Paginação e classificação | Sem parâmetro de página, deslocamento, cursor ou classificação; não depende da ordem da lista. |
| Incluir | Nenhum recurso de inclusão de recursos relacionados para nenhuma das funções. |
| Taxas e tamanho da carga | Nenhuma taxa numérica universal ou limite de tamanho do documento de estado é estabelecido aqui. Mantenha os documentos do aplicativo compactados e os volumes de solicitação limitados. |

| Parâmetro/cabeçalho | Obrigatório | Finalidade |
| --- | --- | --- |
| `activityId` | Sim | IRI de Atividade Absoluta. |
| `agent` | Sim | Agente registrado JSON isolado. |
| `stateId` | Não | UUID Presente: leia um documento. Omitidos: liste os UUIDs de estado. |
| `registration` | Não | Filtro UUID para a lista; use o contexto real do documento ao ler um UUID. |
| `since` | Não | Filtro de data e hora ISO para listas: documento atualizado estritamente após esta hora. Use um valor UTC com milissegundos, por exemplo `2026-01-15T00:00:00.000Z`. |
| `X-Experience-API-Version` | Sim | `1.0.3`. |
| `Authorization` | Sim | Correspondência da concessão xAPI do aluno/administrador. |
| `Accept` | Recomendado | Escolha o analisador de documentos usando o Content-Type retornado. |

**Solicitação de lista de contexto limpa: nenhum corpo.** Substitua o IRI de Atividade e a caixa de correio registrada. Mantenha os cabeçalhos de autorização/versão padrão em todos os exemplos abreviados.

```http
GET https://captivateprimelrs.adobe.com/api/xapi/activities/state?activityId=https%3A%2F%2Fexample.com%2Fxapi%2Factivities%2Fequipment-safety&agent=%7B%22objectType%22%3A%22Agent%22%2C%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%7D
Authorization: Bearer <access-token>
X-Experience-API-Version: 1.0.3
Accept: application/json
```

**Resposta de lista ilustrativa:** `200 OK`, com cadeias de caracteres UUID:

```json
[
  "08b998c3-5f25-4f4d-a4d2-6b5d7f31d6a8",
  "34f0e26e-8398-4f15-a055-83ea4fcbdb2c"
]
```

Essas cadeias de caracteres são IDs de estado, não IDs de agente ou de registro. A ordem não é uma garantia. Um contexto sem documentos pode retornar `[]`. Não use um analisador v2 `data`, `relationships` ou `included`.

**Limite a lista a um registro e a uma janela de tempo: sem corpo.**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/activities/state?activityId=https%3A%2F%2Fexample.com%2Fxapi%2Factivities%2Fequipment-safety&agent=%7B%22objectType%22%3A%22Agent%22%2C%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%7D&registration=7bcbdcce-8c75-41f2-9773-f240fd4da75b&since=2026-01-15T00%3A00%3A00.000Z
```

**Ler o UUID selecionado: nenhum corpo.** Use uma ID da lista apropriada ou seu próprio registro de criação.

```http
GET https://captivateprimelrs.adobe.com/api/xapi/activities/state?activityId=https%3A%2F%2Fexample.com%2Fxapi%2Factivities%2Fequipment-safety&agent=%7B%22objectType%22%3A%22Agent%22%2C%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%7D&stateId=08b998c3-5f25-4f4d-a4d2-6b5d7f31d6a8
```

**Resposta do documento JSON preenchida de forma ilustrativa:**

```json
{
  "schemaVersion": 1,
  "resumePosition": {
    "page": 2,
    "offsetSeconds": 30
  },
  "visitedPages": [
    1,
    2
  ],
  "answers": [
    {
      "questionId": "safety-check-1",
      "response": "stop"
    }
  ],
  "preferences": {
    "captions": true,
    "textSize": "large"
  },
  "sessionNotes": "Resume data for the external learning application."
}
```

Uma leitura preenchida retorna o corpo do documento, seu Content-Type armazenado e metadados ETag/Last-Modified quando disponível. Um UUID válido ausente pode retornar `200` com um corpo vazio; não trate isso como JSON preenchido ou exija um 404.

**Confirme:** compare os valores do aplicativo retornados com o documento pretendido e o mapeamento de identidade salvo. Para um fluxo de trabalho de retomada, o aplicativo usa esses valores para restaurar sua própria página/posição/respostas. A leitura de um documento de estado não retoma automaticamente um player de ALM.

**Erros e avisos:** atividade ou agente inválido/ausente, UUID/registro/data/versão inválido ou um parâmetro GET desconhecido pode retornar `400`, geralmente sem corpo. Não adicione o parâmetro `page[...]`, `sort`, `include` ou uma Instrução `format`. Os erros de token/concessão são separados. Siga a [Solução de problemas de estado](#state-errors-and-troubleshooting) e as [diretrizes de autenticação](#authentication-and-permissions).

### Ponto de extremidade 7: PUT /activities/state

**Finalidade:** crie um documento de Estado com uma nova UUID atribuída ao aplicativo. Este não é o padrão de atualização protegida de Perfil: o PUT rejeita um UUID de Estado existente, mesmo se um cabeçalho If-Match for fornecido.

| Item | Regra |
| --- | --- |
| Aluno | `learner:xapi`; o Agente registrado fornecido deve ser o aluno autenticado. |
| Administrador | `admin:xapi`; o Agente fornecido deve ser um usuário registrado qualificado na conta. |
| Corpo da solicitação | Corpo do documento bruto; obrigatório. Use um objeto com `application/json` exato para o exemplo JSON. |
| Paginação e classificação | Sem parâmetro de página, deslocamento, cursor ou classificação; não depende da ordem da lista. |
| Incluir | Nenhum recurso de inclusão de recursos relacionados para nenhuma das funções. |
| Taxas e tamanho da carga | Nenhuma taxa numérica universal ou limite de tamanho do documento de estado é estabelecido aqui. Mantenha os documentos do aplicativo compactados e os volumes de solicitação limitados. |

| Parâmetro/cabeçalho | Obrigatório | Finalidade |
| --- | --- | --- |
| `activityId` | Sim | IRI de Atividade Absoluta. |
| `agent` | Sim | Agente registrado JSON isolado. |
| `stateId` | Sim | UUID novo para este documento independente. |
| `registration` | Não | UUID de experiência/tentativa opcional. Mantenha a consistência com o mapeamento do documento. |
| `X-Experience-API-Version` | Sim | `1.0.3`. |
| `Content-Type` | Sim para JSON | Exato `application/json`; objeto JSON raiz, com objetos/matrizes aninhados conforme necessário. |
| `Authorization` | Sim | Correspondência da concessão xAPI. |
| `If-Match` / `If-None-Match` | Não é uma condição de criação/atualização de estado | Não copie o fluxo de trabalho da ETag de perfil. Uma nova UUID de estado não precisa desses cabeçalhos; uma UUID existente ainda entra em conflito. |
| Corpo do documento | Sim | Os dados do aplicativo em si não são necessários `content`, `data` ou o wrapper de instruções. |

**Pré-requisitos e substituições:** uma concessão xAPI aprovada, um Agente registrado, um IRI de Atividade absoluto e um UUID de Estado novo. Substitua o email de amostra/IRI/UUID pelos valores aprovados. O UUID de registro opcional pertence à consulta, não apenas como um campo de corpo personalizado. Não há garantia da existência desses valores fictícios.

**Método e caminho:** `PUT https://captivateprimelrs.adobe.com/api/xapi/activities/state` na base LRS da conta.

```http
PUT https://captivateprimelrs.adobe.com/api/xapi/activities/state?activityId=https%3A%2F%2Fexample.com%2Fxapi%2Factivities%2Fequipment-safety&agent=%7B%22objectType%22%3A%22Agent%22%2C%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%7D&stateId=08b998c3-5f25-4f4d-a4d2-6b5d7f31d6a8
Authorization: Bearer <access-token>
X-Experience-API-Version: 1.0.3
Content-Type: application/json
Accept: application/json
```

**JSON pronto para colagem:**

```json
{
  "schemaVersion": 1,
  "resumePosition": {
    "page": 2,
    "offsetSeconds": 30
  },
  "visitedPages": [
    1,
    2
  ],
  "answers": [
    {
      "questionId": "safety-check-1",
      "response": "stop"
    }
  ],
  "preferences": {
    "captions": true,
    "textSize": "large"
  },
  "sessionNotes": "Resume data for the external learning application."
}
```

**Resposta:** `204 No Content`. Mantenha a UUID que você enviou; o servidor não retorna uma ID recém-alocada. GET esse documento exato e verifique seu conteúdo. Para um documento específico de registro, adicione o UUID real do `registration` à consulta e mantenha um UUID de estado separado.

**Tratamento de conflitos:** um UUID existente pode retornar `409` com texto como `document with id: <state-uuid>, already exists`. Se a operação pretendida for uma atualização do seu documento conhecido, use o POST. Se for realmente um novo documento independente, use um UUID novo e o mapeamento. Após um tempo limite, GET a UUID original antes de criar outro documento.

**Erros:** UUID, IRI, Agente, registro, versão ou tipo de corpo/conteúdo ausente/inválido pode retornar `400`. Agente desconhecido/inelegível e identidade errada do aluno também falham na validação. Consulte [Solução de problemas de estado](#state-errors-and-troubleshooting).

### Ponto de extremidade 8: POST /activities/state

**Finalidade:** crie ou atualize o documento na UUID fornecida pelo aplicativo. As atualizações exatas de MIME JSON executam uma mesclagem superficial de nível superior.

| Item | Regra |
| --- | --- |
| Aluno | `learner:xapi`; o Agente registrado fornecido deve ser o aluno autenticado. |
| Administrador | `admin:xapi`; o Agente fornecido deve ser um usuário registrado qualificado na conta. |
| Corpo da solicitação | Corpo do documento bruto; obrigatório. O JSON MIME exato mescla as chaves de objeto; os documentos de texto bruto são substituídos. |
| Paginação e classificação | Sem parâmetro de página, deslocamento, cursor ou classificação; não depende da ordem da lista. |
| Incluir | Nenhum recurso de inclusão de recursos relacionados para nenhuma das funções. |
| Taxas e tamanho da carga | Nenhuma taxa numérica universal ou limite de tamanho do documento de estado é estabelecido aqui. Mantenha os documentos do aplicativo compactados e os volumes de solicitação limitados. |

| Parâmetro/cabeçalho | Obrigatório | Finalidade |
| --- | --- | --- |
| `activityId` | Sim | IRI de Atividade Absoluta. |
| `agent` | Sim | Agente registrado JSON isolado. |
| `stateId` | Sim | UUID do documento a ser criado/atualizado. |
| `registration` | Não | Use o escopo real desse documento independente. |
| `X-Experience-API-Version` | Sim | `1.0.3`. |
| `Content-Type` | Sim para mesclagem JSON | Exato `application/json`. |
| `Authorization` | Sim | Correspondência da concessão xAPI. |
| Cabeçalhos condicionais | Não imposta para POST de Estado | Não presuma que If-Match obsoleto impeça a atualização. |
| corpo JSON | Sim | As chaves do aplicativo a serem gravadas; sem matriz de patch JSON ou envelope necessário. |

**Pré-requisitos e substituições:** para este exemplo de atualização, primeiro crie/leia seu Documento de estado conforme descrito acima e verifique seu mapeamento de identidade. Substitua o UUID da consulta, a caixa de correio e o IRI de atividade. O novo POST de documento ainda precisa de um UUID novo atribuído pelo cliente; nenhuma ID é emitida na resposta.

**Método e caminho:** `POST https://captivateprimelrs.adobe.com/api/xapi/activities/state`.

```http
POST https://captivateprimelrs.adobe.com/api/xapi/activities/state?activityId=https%3A%2F%2Fexample.com%2Fxapi%2Factivities%2Fequipment-safety&agent=%7B%22objectType%22%3A%22Agent%22%2C%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%7D&stateId=08b998c3-5f25-4f4d-a4d2-6b5d7f31d6a8
Authorization: Bearer <access-token>
X-Experience-API-Version: 1.0.3
Content-Type: application/json
```

**JSON pronto para colagem:**

```json
{
  "resumePosition": {
    "page": 3
  },
  "visitedPages": [
    1,
    2,
    3
  ],
  "sessionNotes": "Updated resume position."
}
```

**Resposta:** `204 No Content`. Com o JSON MIME exato, as teclas de nível superior omitidas permanecem, enquanto um objeto aninhado ou matriz fornecido substitui todo esse valor de nível superior. Neste exemplo, o `resumePosition.offsetSeconds` antigo foi removido porque `resumePosition` foi substituído por um objeto somente de página. Forneça o valor aninhado completo quando precisar reter os dois campos.

**Documento mesclado esperado em GET:**

```json
{
  "schemaVersion": 1,
  "resumePosition": {
    "page": 3
  },
  "visitedPages": [
    1,
    2,
    3
  ],
  "answers": [
    {
      "questionId": "safety-check-1",
      "response": "stop"
    }
  ],
  "preferences": {
    "captions": true,
    "textSize": "large"
  },
  "sessionNotes": "Updated resume position."
}
```

**Confirme:** o mesmo documento e verifique as chaves desejadas, os valores de nível superior preservados e a substituição de valores aninhados. ETag pode mudar após a gravação, mas State POST não impõe uma pré-condição ETag. Coordene as atualizações de vários gravadores em seu aplicativo em vez de depender de um campo de versão JSON personalizado ou de um cabeçalho condicional ignorado como um bloqueio atômico.

**Alternativa de texto bruto:** use uma UUID distinta e `Content-Type: text/plain` para um documento bruto. O POST usando o mesmo tipo de mídia armazenada substitui o texto antigo; ele não o acrescenta nem mescla com JSON. Mantenha o tipo de conteúdo consistente. Não alterne um documento existente entre JSON e não-JSON nem adicione um sufixo de conjunto de caracteres considerando que seja o MIME de mesclagem JSON exato.

**Erros:** identidade/UUID/registro/versão inválida, JSON malformado, uma matriz JSON raiz com MIME JSON exato ou tipos de conteúdo incompatíveis podem retornar `400`. Siga a [Solução de problemas de estado](#state-errors-and-troubleshooting).

### Ponto de extremidade 9: DELETE /activities/state

**Finalidade:** remova um documento de Estado selecionado ou uma coleção de documentos explicitamente aprovados para o Agente/Atividade fornecido e o registro opcional. A exclusão afeta os dados de aplicativos salvos, não o progresso do curso do ALM ou as Instruções de aprendizado.

| Item | Regra |
| --- | --- |
| Aluno | `learner:xapi`; o Agente registrado fornecido deve ser o aluno autenticado. |
| Administrador | `admin:xapi`; o Agente fornecido deve ser um usuário registrado qualificado na conta. |
| Corpo da solicitação | Somente consulta: sem corpo. |
| Paginação e classificação | Sem parâmetro de página, deslocamento, cursor ou classificação; não depende da ordem da lista. |
| Incluir | Nenhum recurso de inclusão de recursos relacionados para nenhuma das funções. |
| Taxas e tamanho da carga | Nenhuma taxa numérica universal ou limite de tamanho do documento de estado é estabelecido aqui. Mantenha os documentos do aplicativo compactados e os volumes de solicitação limitados. |

| Parâmetro/cabeçalho | Obrigatório | Finalidade |
| --- | --- | --- |
| `activityId` | Sim | IRI de Atividade Absoluta. |
| `agent` | Sim | Agente registrado JSON. |
| `stateId` | Opcional, mas necessária para a exclusão de um documento | Presente: exclua a UUID selecionada. Omitido ou vazio: use o escopo de exclusão de coleção. |
| `registration` | Não | Os filtros coletam a exclusão desse registro quando fornecidos. Sem ela, os documentos de estado correspondentes entre registros podem ser removidos. |
| `X-Experience-API-Version` | Sim | `1.0.3`. |
| `Authorization` | Sim | Correspondência da concessão xAPI. |
| Cabeçalhos condicionais | Não é um mecanismo de segurança de exclusão | Use a aprovação explícita de aplicativos e o UUID/contexto correto; não assuma que as condições ETag sejam impostas. |

**Excluir um documento: sem corpo.** Leia/liste-o primeiro, confirme o mapeamento e obtenha aprovação explícita antes de remover respostas salvas ou retomar dados.

```http
DELETE https://captivateprimelrs.adobe.com/api/xapi/activities/state?activityId=https%3A%2F%2Fexample.com%2Fxapi%2Factivities%2Fequipment-safety&agent=%7B%22objectType%22%3A%22Agent%22%2C%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%7D&stateId=08b998c3-5f25-4f4d-a4d2-6b5d7f31d6a8
Authorization: Bearer <access-token>
X-Experience-API-Version: 1.0.3
```

**Resposta:** `204 No Content`. Um UUID válido ausente pode produzir a mesma resposta no-op. Confirme a remoção listando o contexto correto e manipulando uma GET individual vazia, que ainda pode retornar 200.

**Exclusão de coleção: nenhum corpo.** Usar somente após aprovação explícita para toda a coleção selecionada. Liste primeiro o escopo de agente/atividade/registro idêntico.

```http
DELETE https://captivateprimelrs.adobe.com/api/xapi/activities/state?activityId=https%3A%2F%2Fexample.com%2Fxapi%2Factivities%2Fequipment-safety&agent=%7B%22objectType%22%3A%22Agent%22%2C%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%7D&registration=7bcbdcce-8c75-41f2-9773-f240fd4da75b
```

**Segurança de exclusão:** ao remover ou esvaziar `stateId`, uma solicitação de documento único é alterada para uma solicitação de coleção. O descarte de `registration` amplia essa coleção entre os registros do Agente/Atividade. Não remova nenhum dos valores para solucionar um erro de entrada. Mantenha o conteúdo de recuperação e aplique sua política de retenção de dados antes da exclusão aprovada. Esta API não fornece uma operação de cancelamento de exclusão.

**Erros:** identidade/IRI/versão necessária ausente ou inválida, UUID/registro malformado ou contexto de Agente não autorizado pode retornar `400` ou uma falha de autorização. Consulte [Solução de problemas de estado](#state-errors-and-troubleshooting).

### Erros de estado e solução de problemas

| Condição | Resposta ao identificador | Verificações do proprietário e encomendadas |
| --- | --- | --- |
| Token ausente/expirado ou concessão xAPI ausente | Falha na autorização, geralmente 401. | O desenvolvedor de integração verifica o host/token/função; o administrador de integração verifica a permissão da xAPI dos aplicativos e a autorização aprovada; tente novamente um pequeno GET antes de gravar. |
| Agente ausente/inválido ou caixa de correio inelegível | 400, possivelmente vazio. | O administrador verifica os Usuários > Qualificação interna/externa; o desenvolvedor verifica a identidade exata do remetente e a autoregra do aluno. |
| ActivityId inválida ou sem esquema | 400. | O provedor de atividades/autor fornece o IRI absoluto exato; o desenvolvedor verifica o esquema e a codificação. Não fabrique uma identidade diferente ao anexar um esquema. |
| StateId ausente/inválido em PUT/POST; registro inválido | 400. | O desenvolvedor usa o mapeamento UUID do aplicativo e o registro opcional real. Nenhuma configuração de interface do administrador/autor corrige a sintaxe da UUID. |
| UUID de estado existente usado com o PUT | 409; o texto do documento existente pode ser retornado. | O desenvolvedor primeiro verifica o documento conhecido; use POST para sua atualização ou um UUID novo apenas para um documento genuinamente novo. If-Match não altera o PUT em uma atualização. |
| JSON malformado, matriz JSON raiz ou MIME incompatível | 400, muitas vezes vazio. | O Developer valida um objeto JSON e o tipo de mídia JSON exato ou mantém um documento de texto bruto distinto e seu tipo de mídia. Nenhuma interface do usuário corrige a formatação de solicitações. |
| Parâmetro GET desconhecido ou inválido desde | 400. | O desenvolvedor remove os parâmetros include/page/sort/Statement-format e verifica um filtro válido para tempo de atualização de documento. |
| UUID de estado válido ausente | Pode ser um 200 vazio; a lista pode ser []. | O desenvolvedor lida com conteúdo ausente, verifica o mapeamento específico do contexto e evita analisar um corpo vazio como JSON. |
| Tempo limite ou falha de serviço | Nenhum status HTTP capturado pelo cliente ou um status de serviço retornado. | O desenvolvedor verifica a UUID original e o estado do documento antes de tentar novamente uma gravação; coordene problemas persistentes de serviço com o administrador de integração e o suporte ao ALM. |

Aplicar este procedimento ordenado:
1. **Desenvolvedor de integração:** identifique o método exato, o host, o cabeçalho da versão, os valores de consulta, o tipo de conteúdo, o status da resposta e qualquer mensagem segura. Não suponha que um corpo vazio tenha uma matriz de erros v2.
2. **Administrador de Integração:** somente para falhas de autorização, confirme a concessão do aplicativo e a função efetiva. Um Autor não pode reparar a permissão OAuth por meio de uma configuração de módulo.
3. **Administrador:** para falhas de Agente, confirme se o aluno registrado selecionado está qualificado. Uma chamada de aluno deve usar sua própria identidade de agente.
4. **Provedor de atividades/Autor:** para falhas de IRI, forneça o identificador absoluto pretendido. Para o armazenamento de estado independente, não há nenhum requisito para criar ou inscrever um curso apenas para corrigir uma solicitação de documento.
5. **Desenvolvedor de integração:** valide UUIDs de estado/registro, o objeto JSON bruto, as regras de mesclagem/MIME e os seletores de lista versus único. Use POST para um documento State existente. A formatação, as suposições obsoletas ou uma UUID reutilizada não têm uma correção de permissão de interface.
6. Leia a lista/documento de Estado apropriado para confirmar o resultado. Não use um UUID diferente ou amplie um escopo de DELETE simplesmente porque uma resposta foi inesperada.

### Cada chave no exemplo de estado

O documento JSON é o esquema do seu aplicativo, não um modelo de estado fixo do ALM. Essas chaves de amostra ilustram dados úteis de retomada; seu aplicativo deve interpretá-los.

| Chave/caminho JSON | Tipo | Finalidade |
| --- | --- | --- |
| `schemaVersion` | número | Versão do esquema do documento de aplicativo; não a versão do ALM ou da API xAPI. |
| `resumePosition` | objeto | A posição do aplicativo salvo. Um POST com essa tecla de nível superior substitui todo o objeto. |
| `resumePosition.page` | número | Valor de página/índice definido pelo aplicativo. Concorde com a convenção de indexação no seu próprio player. |
| `resumePosition.offsetSeconds` | número | Posição opcional na mídia ou página, em segundos; não inclui o tempo de aprendizado acumulado do ALM. |
| `visitedPages` | matriz de números | Páginas de inscrição já visitadas. POST substitui a matriz quando fornecida. |
| `answers` | matriz de objetos | Respostas salvas definidas por aplicativos; não uma carga de avaliação ou criação de quiz do ALM. |
| `answers[].questionId` | cadeia de caracteres | Seu aplicativo questiona o identificador, não uma Instrução ou UUID de recurso do ALM. |
| `answers[].response` | cadeia de caracteres | A resposta do aplicativo salvo. |
| `preferences` | objeto | Preferências de aplicativo externo, não configurações de conta/usuário do ALM. |
| `preferences.captions` | booleano | Sua preferência de legenda do aplicativo. |
| `preferences.textSize` | cadeia de caracteres | A preferência de tamanho de texto do aplicativo; a amostra usa caracteres grandes. |
| `sessionNotes` | cadeia de caracteres | Nota de inscrição associada a este documento de estado. |

Mantenha os valores de consulta de identidade e registro no mapeamento do aplicativo. A inserção de campos personalizados com nomes semelhantes no corpo não fornece os parâmetros de consulta necessários. Evite armazenar tokens, segredos, detalhes pessoais desnecessários ou respostas sensíveis de texto livre sem uma finalidade aprovada.

### Retomar, atualizar e reter o documento

1. Resolva o Agente conectado, o IRI de atividade exato, o registro opcional e a UUID de estado armazenada por meio de seu fluxo de identidade/mapeamento aprovado.
2. GET o documento ou liste o contexto correto para recuperar sua UUID. Trate um resultado vazio como nenhum estado salvo, não como uma falha do curso.
3. Restaurar a posição/respostas através da lógica do aplicativo. Não presuma que a State GET altere a interface do usuário do aluno do ALM.
4. Para um documento existente, POST os valores completos de nível superior que você pretende alterar; inclua objetos/matrizes aninhados completos quando necessário.
5. GET novamente para verificar os valores salvos do aplicativo. Mantenha a UUID e o mapeamento de escopo para a próxima sessão.
6. Reter o documento de acordo com a política do aplicativo. Use DELETE somente após aprovação explícita para esse documento ou coleção. Não trate a exclusão de Estado como uma maneira de redefinir um módulo ALM.

Para obter os conceitos gerais da xAPI, consulte [APIs de Perfil de Atividade e Estado](https://xapi.com/blog/deep-dive-state-activity/). Use as regras de UUID, identidade, atualização e resposta do ALM acima para solicitações reais.

## Perfil do agente

Um perfil de agente é um documento do aplicativo, como as preferências de exibição de um aplicativo de aprendizado externo. Seu JSON personalizado não modifica um perfil de usuário, funções, email ou configurações de conta do ALM. Use UUIDs diferentes e mantenha o mapeamento de agente para documento em seu aplicativo.

### Ponto de extremidade 10: GET /agents/profile

**Finalidade:** recupere um documento de Perfil ou liste UUIDs de Perfil para o Agente fornecido.

| Item | Regra |
| --- | --- |
| Aluno | `learner:xapi`; o Agente fornecido deve corresponder ao chamador. |
| Administrador | `admin:xapi`; o Agente fornecido deve estar qualificado na conta. |
| Corpo da solicitação | Somente consulta: sem corpo. |
| Paginação | Nenhum parâmetro de página/deslocamento/cursor. Omitir `profileId` para a lista UUID. |
| Classificação | Sem parâmetro de classificação; não depende da ordenação de listas. |
| Incluir | Sem suporte para qualquer função; somente resposta xAPI/documento bruta. |
| Tratamento de taxa | Nenhuma taxa numérica fixa estabelecida aqui; use volumes associados e siga [orientação de limitação](#server-errors-and-throttling). |

| Parâmetro/cabeçalho | Obrigatório | Finalidade |
| --- | --- | --- |
| `agent` | Sim | Agente registrado JSON isolado. |
| `profileId` | Não | UUID Presente: um documento. Ausente: lista os UUIDs de perfil armazenados. |
| `since` | Não | Filtro de data e hora ISO para listas de documentos: atualizado estritamente após esta hora. Não é um filtro de tempo armazenado de instrução. |
| `X-Experience-API-Version` | Sim | `1.0.3`. |
| `Authorization` | Sim | Correspondência da concessão xAPI. |

**Solicitação de lista limpa:**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/agents/profile?agent=%7B%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%2C%22objectType%22%3A%22Agent%22%7D
```

**Resposta ilustrativa da lista:**

```json
[
  "77153109-e065-48ab-aafb-98a88eecdc51"
]
```

Os valores de matriz são armazenados em UUIDs de Perfil, não em IDs de Agente ou de usuário. Uma lista sem registros pode retornar `[]`.

**Recuperar o UUID retornado:**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/agents/profile?agent=%7B%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%2C%22objectType%22%3A%22Agent%22%7D&profileId=77153109-e065-48ab-aafb-98a88eecdc51
```

**Resposta do documento ilustrativo:** `200 OK`, com o corpo do documento armazenado:

```json
{
  "schemaVersion": 1,
  "preferredLanguage": "en-US",
  "preferences": {
    "textSize": "large",
    "captions": true
  }
}
```

Um documento populado pode retornar `ETag`, `Last-Modified` e seu `Content-Type` armazenado. Mantenha a ETag citada exata para um PUT protegido posterior; não calcule uma tag a partir de uma cópia impressa do JSON. As chaves de documento são definidas pelo aplicativo: `schemaVersion` identifica seu esquema; `preferredLanguage` é uma preferência de aplicativo; `preferences.textSize` e `preferences.captions` configuram o aplicativo externo, não o ALM.

**Erros e avisos:** parâmetros de consulta de identidade, UUID, data, versão ou desconhecidos inválidos podem retornar `400`. Um UUID de documento válido, mas ausente, pode produzir `200` sem corpo ou cabeçalhos de documento úteis; não tente a análise JSON de um corpo vazio. Siga as [verificações de identidade](#identity-course-and-activity-checks) e as [verificações de conteúdo do perfil](#profile-preconditions-content-and-size). Falhas de autenticação e concessão: consulte [permissões](#authentication-and-permissions). Um token v2 válido sozinho não estabelece acesso xAPI.

### Ponto de extremidade 11: PUT /agents/profile

**Finalidade:** crie ou atualize um documento de Perfil com uma condição que ajuda a evitar substituições acidentais. Exatamente `application/json` atualizações usam mesclagem superficial de nível superior.

| Item | Regra |
| --- | --- |
| Aluno | `learner:xapi`; o Agente fornecido deve ser o chamador. |
| Administrador | `admin:xapi`; o Agente fornecido deve estar qualificado na conta. |
| Corpo da solicitação | Documento raw JSON; obrigatório. |
| Paginação | Nenhum. |
| Classificação | Nenhum. |
| Incluir | Sem suporte para qualquer função; somente resposta xAPI/documento bruta. |
| Tratamento de taxa | Nenhuma taxa numérica fixa estabelecida aqui; use volumes associados e siga [orientação de limitação](#server-errors-and-throttling). |

| Parâmetro/cabeçalho | Obrigatório | Finalidade |
| --- | --- | --- |
| `agent` | Sim | Agente registrado JSON isolado. |
| `profileId` | Sim | UUID do documento novo para criação; UUID do documento existente para uma atualização. |
| `X-Experience-API-Version` | Sim | `1.0.3`. |
| `Content-Type` | Sim para este corpo | Exato `application/json`. |
| `If-None-Match` | Usar para criação | `*` solicita tratamento somente criação. |
| `If-Match` | Usar para atualizar | ETag citado exato do GET do documento. Use a condição apropriada, e não valores adivinhados. |
| `Authorization` | Sim | Correspondência da concessão xAPI. |
| Documento JSON | Sim | O documento em si; nenhum envelope `content` é necessário. |

**Pré-requisitos e substituições:** valide o Agente e a função registrados. Substitua o UUID do perfil por um novo UUID exclusivo para um novo documento; não reutilize um UUID associado a um agente ou perfil de atividade diferente. Essas configurações afetam apenas o documento do aplicativo externo.

**Solicitação HTTP somente criação:**

```http
PUT https://captivateprimelrs.adobe.com/api/xapi/agents/profile?agent=%7B%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%2C%22objectType%22%3A%22Agent%22%7D&profileId=77153109-e065-48ab-aafb-98a88eecdc51
X-Experience-API-Version: 1.0.3
Content-Type: application/json
If-None-Match: *
Authorization: Bearer <access-token>
```

**JSON pronto para colagem:**

```json
{
  "schemaVersion": 1,
  "preferredLanguage": "en-US",
  "preferences": {
    "textSize": "large",
    "captions": true
  }
}
```

**Resposta:** `204 No Content`.

**Atualização protegida:** leia o documento, preserve a ETag atual exatamente e envie o documento pretendido com `If-Match: <quoted-etag-from-get>` em vez da condição somente criação. Os objetos aninhados de mesma chave são substituídos, portanto inclua todas as preferências aninhadas que você pretende manter se estiver atualizando `preferences`.

**Confirme:** o mesmo UUID de Perfil do Agente, verifique as chaves desejadas e as chaves de nível superior preservadas e mantenha a nova ETag.

**Erros e advertências:** o novo PUT de documento sem uma condição pode retornar `400` com `expected etag not found`; um PUT de documento existente incondicional pode retornar `409` com `document conflict`; uma marca obsoleta/incompatível ou um destino existente somente criação pode retornar `412` com `precondition match failed`. Outros erros de identidade/UUID/cabeçalho/conteúdo podem retornar `400`. Siga as [Pré-condições e o conteúdo do perfil](#profile-preconditions-content-and-size). Falhas de autenticação e concessão: consulte [permissões](#authentication-and-permissions). Um token v2 válido sozinho não estabelece acesso xAPI.

### Ponto de extremidade 12: POST /agents/profile

**Finalidade:** crie/atualize o documento de Perfil de aplicativo sem uma condição de PUT protegida. Use somente quando o aplicativo tiver escolhido deliberadamente esse comportamento de concorrência.

| Item | Regra |
| --- | --- |
| Aluno | `learner:xapi`; o Agente fornecido deve ser o chamador. |
| Administrador | `admin:xapi`; o Agente fornecido deve estar qualificado na conta. |
| Corpo da solicitação | Documento raw JSON; obrigatório. MESCLAGENS rasas JSON MIME exatas mesclam chaves de nível superior. |
| Paginação | Nenhum. |
| Classificação | Nenhum. |
| Incluir | Sem suporte para qualquer função; somente resposta xAPI/documento bruta. |
| Tratamento de taxa | Nenhuma taxa numérica fixa estabelecida aqui; use volumes associados e siga [orientação de limitação](#server-errors-and-throttling). |

| Parâmetro/cabeçalho | Obrigatório | Finalidade |
| --- | --- | --- |
| `agent` | Sim | Agente registrado JSON isolado. |
| `profileId` | Sim | UUID deste documento. |
| `X-Experience-API-Version` | Sim | `1.0.3`. |
| `Content-Type` | Sim para mesclagem JSON | Exato `application/json`. |
| `Authorization` | Sim | Correspondência da concessão xAPI. |
| corpo JSON | Sim | Chaves do documento a serem gravadas. |
| Cabeçalhos condicionais | Não é um mecanismo de segurança aqui | O POST não impõe o `If-Match` ou `If-None-Match` fornecido. Use PUT para uma atualização protegida. |

**Pré-requisitos e substituições:** escolha o UUID de documento e Agente registrado pretendido. Para o exemplo de atualização, primeiro crie/leia o documento da seção 11.2. Substitua o valor de preferência personalizado por um compatível com seu próprio aplicativo.

**Solicitação HTTP:**

```http
POST https://captivateprimelrs.adobe.com/api/xapi/agents/profile?agent=%7B%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%2C%22objectType%22%3A%22Agent%22%7D&profileId=77153109-e065-48ab-aafb-98a88eecdc51
X-Experience-API-Version: 1.0.3
Content-Type: application/json
Authorization: Bearer <access-token>
```

**JSON pronto para colagem:**

```json
{
  "preferredLanguage": "fr-FR"
}
```

**Resposta:** `204 No Content`. `preferredLanguage` é uma preferência de aplicativo externo personalizada, não a configuração local do aluno do ALM. Com este MIME JSON exato, os `schemaVersion` e `preferences` de nível superior existentes permanecem quando apenas `preferredLanguage` é fornecido.

**Confirme:** GET o documento e verifique a nova preferência mais as chaves que pretendia preservar. Se não houver nenhum documento, o corpo enviado poderá ser o novo documento; não assuma um esquema de preferência padrão criado pelo servidor.

**Erros e avisos:** conteúdo de Agente, UUID, versão, JSON ou JSON/não-JSON inválido pode retornar `400`. Não espere proteção ETag obsoleta do POST. Siga [Verificações de conteúdo/simultaneidade do perfil](#profile-preconditions-content-and-size). Falhas de autenticação e concessão: consulte [permissões](#authentication-and-permissions). Um token v2 válido sozinho não estabelece acesso xAPI.

### Ponto de extremidade 13: DELETE /agents/profile

**Finalidade:** remova o documento de Perfil de aplicativo selecionado. Isso não exclui um usuário do ALM nem limpa o progresso do aprendizado.

| Item | Regra |
| --- | --- |
| Aluno | `learner:xapi`; o Agente fornecido deve ser o chamador. |
| Administrador | `admin:xapi`; o Agente fornecido deve estar qualificado na conta. |
| Corpo da solicitação | Somente consulta: sem corpo. |
| Paginação | Nenhum. |
| Classificação | Nenhum. |
| Incluir | Sem suporte para qualquer função; somente resposta xAPI/documento bruta. |
| Tratamento de taxa | Nenhuma taxa numérica fixa estabelecida aqui; use volumes associados e siga [orientação de limitação](#server-errors-and-throttling). |

| Parâmetro/cabeçalho | Obrigatório | Finalidade |
| --- | --- | --- |
| `agent` | Sim | Agente registrado JSON isolado. |
| `profileId` | Sim | UUID do documento a ser removido; obtenha-o na lista/leitura de Perfil ou no mapeamento de aplicativo. |
| `X-Experience-API-Version` | Sim | `1.0.3`. |
| `Authorization` | Sim | Correspondência da concessão xAPI. |
| Cabeçalhos condicionais | Não imposta | Confirme a UUID pretendida antes de excluí-la. |

**Solicitação HTTP:**

```http
DELETE https://captivateprimelrs.adobe.com/api/xapi/agents/profile?agent=%7B%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%2C%22objectType%22%3A%22Agent%22%7D&profileId=77153109-e065-48ab-aafb-98a88eecdc51
X-Experience-API-Version: 1.0.3
Authorization: Bearer <access-token>
```

**Resposta:** `204 No Content`. Uma UUID válida que já está ausente pode produzir o mesmo sucesso no-op.

**Confirme:** liste os Perfis do Agente e verifique se a UUID pretendida não está mais presente. Uma GET subsequente de documento único pode ser um `200` vazio, portanto, não exija um `404` para confirmar a exclusão.

**Erros e avisos:** omitido `profileId`, UUID/Agente/versão malformado ou identidade de Agente não autorizado pode retornar `400`. Não omita o UUID para tentar excluir tudo e não confie nos cabeçalhos DELETE ETag para proteção de simultaneidade. Siga [Verificações de perfil](#profile-preconditions-content-and-size). Falhas de autenticação e concessão: consulte [permissões](#authentication-and-permissions). Um token v2 válido sozinho não estabelece acesso xAPI.

## Perfil de Atividade

Os perfis de atividade armazenam metadados de aplicativo compartilhados para uma atividade, como os objetivos de aplicativo externo e a duração estimada. Elas não alteram o módulo Autor, os requisitos de conclusão do curso do ALM ou as notas do aluno. O acesso ao documento no escopo da conta é diferente de um perfil de agente específico do aluno.

As solicitações de Perfil de Atividade exigem um IRI de Atividade absoluto com um esquema, como `https:` ou `urn:`. Um identificador de módulo salvo sem um esquema pode ser aceito em uma Declaração de conclusão de módulo, mas não é válido para uma solicitação de Perfil de Atividade. Não anexe um esquema apenas para passar na validação: isso cria uma identidade de Atividade diferente. Use um IRI de atividade absoluto adequadamente projetado para o fluxo de trabalho do documento e mantenha-o diferente do identificador do módulo original.

### Ponto de extremidade 14: GET /activities/profile

**Finalidade:** recupere um documento de Perfil de Atividade ou liste seus UUIDs de documento armazenados.

| Item | Regra |
| --- | --- |
| Aluno | `learner:xapi`; solicitação de documento de Atividade com escopo de conta. |
| Administrador | `admin:xapi`; solicitação de documento de Atividade com escopo de conta. |
| Corpo da solicitação | Somente consulta: sem corpo. |
| Paginação | Nenhum parâmetro de página, deslocamento ou cursor. Omitir `profileId` para a lista UUID. |
| Classificação | Sem parâmetro de classificação; a ordenação de listas não é uma garantia. |
| Incluir | Sem suporte para qualquer função; somente resposta xAPI/documento bruta. |
| Tratamento de taxa | Nenhuma taxa numérica fixa estabelecida aqui; use volumes associados e siga [orientação de limitação](#server-errors-and-throttling). |

| Parâmetro/cabeçalho | Obrigatório | Finalidade |
| --- | --- | --- |
| `activityId` | Sim | IRI de atividade exata do módulo/configuração do aplicativo ou registro de atividade existente. |
| `profileId` | Não | UUID para um único documento; omitir para uma lista. |
| `since` | Não | Hora da atualização do documento estritamente após o carimbo de data/hora ISO, para recuperação de lista. |
| `X-Experience-API-Version` | Sim | `1.0.3`. |
| `Authorization` | Sim | Correspondência da concessão xAPI. |

**Solicitação de lista limpa:**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/activities/profile?activityId=https%3A%2F%2Fapp.externalPlatform.com%2Factivity%2F66422d385d73557e2c85ce9c1111
```

**Resposta ilustrativa da lista:**

```json
[
  "314accc8-88d6-4f7b-8985-819170fc0a5b"
]
```

**Recuperar um documento listado:**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/activities/profile?activityId=https%3A%2F%2Fapp.externalPlatform.com%2Factivity%2F66422d385d73557e2c85ce9c1111&profileId=314accc8-88d6-4f7b-8985-819170fc0a5b
```

**Resposta ilustrativa do documento:**

```json
{
  "schemaVersion": 1,
  "estimatedMinutes": 20,
  "difficulty": "introductory",
  "objectives": [
    "Identify safe operating steps",
    "Complete the safety assessment"
  ]
}
```

`schemaVersion`, `estimatedMinutes`, `difficulty` e `objectives` são o esquema do seu aplicativo. `objectives` é uma matriz de valores de texto. Não são identificadores de habilidades do ALM ou uma maneira de substituir a duração do curso do autor. Uma resposta preenchida pode incluir o tipo MIME armazenado, ETag e Last-Modified; retenha o ETag citado exato para o PUT.

**Erros e advertências:** IRI/UUID/data/versão inválidos ou chaves de consulta desconhecidas podem retornar `400`; um UUID de documento válido ausente pode retornar um `200` vazio e uma lista vazia pode retornar `[]`. Mantenha UUIDs independentes para documentos de agente/atividade independentes e imponha o acesso a documentos no aplicativo ao redor. Siga as [Verificações de conteúdo do perfil](#profile-preconditions-content-and-size). Falhas de autenticação e concessão: consulte [permissões](#authentication-and-permissions). Um token v2 válido sozinho não estabelece acesso xAPI.

### Ponto de extremidade 15: PUT /activities/profile

**Finalidade:** crie ou atualize um documento de Atividade compartilhado com uma solicitação protegida. MESCLAGENS rasas JSON MIME exatas mesclam chaves de nível superior.

| Item | Regra |
| --- | --- |
| Aluno | `learner:xapi`; solicitação de documento de Atividade com escopo de conta. |
| Administrador | `admin:xapi`; solicitação de documento de Atividade com escopo de conta. |
| Corpo da solicitação | Documento raw JSON; obrigatório. |
| Paginação | Nenhum. |
| Classificação | Nenhum. |
| Incluir | Sem suporte para qualquer função; somente resposta xAPI/documento bruta. |
| Tratamento de taxa | Nenhuma taxa numérica fixa estabelecida aqui; use volumes associados e siga [orientação de limitação](#server-errors-and-throttling). |

| Parâmetro/cabeçalho | Obrigatório | Finalidade |
| --- | --- | --- |
| `activityId` | Sim | IRI de Atividade Exata. |
| `profileId` | Sim | UUID nova para criação; UUID deste documento para atualização. |
| `X-Experience-API-Version` | Sim | `1.0.3`. |
| `Content-Type` | Sim para mesclagem JSON | Exato `application/json`. |
| `If-None-Match` | Usar para criação | `*` para tratamento somente criação. |
| `If-Match` | Usar para atualizar | Exato citado ETag de GET. |
| `Authorization` | Sim | Correspondência da concessão xAPI. |
| corpo JSON | Sim | O documento do aplicativo em si. |

**Pré-requisitos e substituições:** identifique a Atividade, use um novo UUID de Perfil independente para um novo documento e aprove o esquema de metadados personalizado em seu aplicativo externo. Essas gravações não são um fluxo de trabalho de configuração do autor.

**Solicitação HTTP somente criação:**

```http
PUT https://captivateprimelrs.adobe.com/api/xapi/activities/profile?activityId=https%3A%2F%2Fapp.externalPlatform.com%2Factivity%2F66422d385d73557e2c85ce9c1111&profileId=314accc8-88d6-4f7b-8985-819170fc0a5b
X-Experience-API-Version: 1.0.3
Content-Type: application/json
If-None-Match: *
Authorization: Bearer <access-token>
```

**JSON pronto para colagem:**

```json
{
  "schemaVersion": 1,
  "estimatedMinutes": 20,
  "difficulty": "introductory",
  "objectives": [
    "Identify safe operating steps",
    "Complete the safety assessment"
  ]
}
```

**Resposta:** `204 No Content`. Para uma atualização, GET o documento atual e substitua a condição de somente criação pela sua ETag cotada exata `If-Match`.

**Confirme:** o documento, verifique os metadados e as chaves de nível superior preservadas e mantenha a ETag atualizada.

**Erros e avisos:** um novo PUT sem uma condição pode retornar `400` com `expected etag not found`; um PUT incondicional existente pode retornar `409` com `document conflict`; uma marca obsoleta ou um destino existente somente criação pode retornar `412` com `precondition match failed`. Um documento de Atividade muito grande pode retornar `403`; o tamanho aplicável depende da conta e não deve ser inferido de outro ponto de extremidade. Outros erros IRI/UUID/header/JSON podem retornar `400`. Siga [As condições de perfil e as verificações de tamanho](#profile-preconditions-content-and-size). Falhas de autenticação e concessão: consulte [permissões](#authentication-and-permissions). Um token v2 válido sozinho não estabelece acesso xAPI.

### Ponto de extremidade 16: POST /activities/profile

**Finalidade:** grave metadados de aplicativo sem a condição protegida fornecida pelo PUT.

| Item | Regra |
| --- | --- |
| Aluno | `learner:xapi`; solicitação de documento de Atividade com escopo de conta. |
| Administrador | `admin:xapi`; solicitação de documento de Atividade com escopo de conta. |
| Corpo da solicitação | Documento JSON bruto; obrigatório. MESCLAGENS rasas JSON MIME exatas mesclam chaves de nível superior. |
| Paginação | Nenhum. |
| Classificação | Nenhum. |
| Incluir | Sem suporte para qualquer função; somente resposta xAPI/documento bruta. |
| Tratamento de taxa | Nenhuma taxa numérica fixa estabelecida aqui; use volumes associados e siga [orientação de limitação](#server-errors-and-throttling). |

| Parâmetro/cabeçalho | Obrigatório | Finalidade |
| --- | --- | --- |
| `activityId` | Sim | IRI de Atividade Exata. |
| `profileId` | Sim | UUID deste documento de aplicativo. |
| `X-Experience-API-Version` | Sim | `1.0.3`. |
| `Content-Type` | Sim para mesclagem JSON | Exato `application/json`. |
| `Authorization` | Sim | Correspondência da concessão xAPI. |
| corpo JSON | Sim | Valores do documento personalizado. |
| Cabeçalhos condicionais | Não imposta | Use PUT se a atualização precisar de proteção ETag. |

**Pré-requisitos e substituições:** identifique primeiro a Atividade e a UUID do documento. Para este exemplo, crie/leia o documento da seção 12.2; substitua o valor personalizado de minutos estimados pelo valor que o aplicativo pretende exibir.

**Solicitação HTTP:**

```http
POST https://captivateprimelrs.adobe.com/api/xapi/activities/profile?activityId=https%3A%2F%2Fapp.externalPlatform.com%2Factivity%2F66422d385d73557e2c85ce9c1111&profileId=314accc8-88d6-4f7b-8985-819170fc0a5b
X-Experience-API-Version: 1.0.3
Content-Type: application/json
Authorization: Bearer <access-token>
```

**JSON pronto para colagem:**

```json
{
  "estimatedMinutes": 25
}
```

**Resposta:** `204 No Content`. Com o JSON MIME exato, outras chaves de metadados de nível superior permanecem. Essa estimativa personalizada não atualiza o tempo de transcrição do ALM ou a duração do curso do Autor.

**Confirme:** o mesmo documento e verifique as chaves estimadas e preservadas.

**Erros e advertências:** IRI/UUID/version/JSON inválido ou tipos de conteúdo incompatíveis podem retornar `400`; dados de Perfil de Atividade muito grandes podem retornar `403`. O POST não impõe uma condição ETag fornecida. Siga as [Verificações de conteúdo/simultaneidade/tamanho do perfil](#profile-preconditions-content-and-size). Falhas de autenticação e concessão: consulte [permissões](#authentication-and-permissions). Um token v2 válido sozinho não estabelece acesso xAPI.

### Ponto de extremidade 17: DELETE /activities/profile

**Finalidade:** remova o documento de metadados do aplicativo selecionado sem excluir uma Atividade, módulo, curso ou instrução de aprendizado.

| Item | Regra |
| --- | --- |
| Aluno | `learner:xapi`; solicitação de documento de Atividade com escopo de conta. |
| Administrador | `admin:xapi`; solicitação de documento de Atividade com escopo de conta. |
| Corpo da solicitação | Somente consulta: sem corpo. |
| Paginação | Nenhum. |
| Classificação | Nenhum. |
| Incluir | Sem suporte para qualquer função; somente resposta xAPI/documento bruta. |
| Tratamento de taxa | Nenhuma taxa numérica fixa estabelecida aqui; use volumes associados e siga [orientação de limitação](#server-errors-and-throttling). |

| Parâmetro/cabeçalho | Obrigatório | Finalidade |
| --- | --- | --- |
| `activityId` | Sim | IRI de Atividade Exata. |
| `profileId` | Sim | UUID na lista de documentos/leitura ou no mapeamento do aplicativo. |
| `X-Experience-API-Version` | Sim | `1.0.3`. |
| `Authorization` | Sim | Correspondência da concessão xAPI. |
| Cabeçalhos condicionais | Não imposta | Verifique o documento desejado antes da exclusão. |

**Solicitação HTTP:**

```http
DELETE https://captivateprimelrs.adobe.com/api/xapi/activities/profile?activityId=https%3A%2F%2Fapp.externalPlatform.com%2Factivity%2F66422d385d73557e2c85ce9c1111&profileId=314accc8-88d6-4f7b-8985-819170fc0a5b
X-Experience-API-Version: 1.0.3
Authorization: Bearer <access-token>
```

**Resposta:** `204 No Content`, incluindo uma operação no-op para uma UUID válida já ausente.

**Confirmar:** liste os Perfis de Atividade e confirme se a UUID selecionada está ausente. Uma leitura individual pode retornar um `200` vazio após a exclusão.

**Erros e avisos:** UUID ausente/malformado, IRI/versão inválida ou processamento de solicitação pode retornar `400`. Não omita `profileId` para tentar uma ação excluir tudo. Um cabeçalho condicional não é imposto. Siga [Verificações de perfil](#profile-preconditions-content-and-size). Falhas de autenticação e concessão: consulte [permissões](#authentication-and-permissions). Um token v2 válido sozinho não estabelece acesso xAPI.

## Sobre o

### Ponto de extremidade 18: GET /about

**Finalidade:** descubra a versão da xAPI com suporte no LRS. Este não é um detalhe de atividade lido ou um teste de permissão de token.

| Item | Regra |
| --- | --- |
| Aluno | Nenhum dado específico do aluno ou concessão do aluno necessária para esta resposta de versão pública. |
| Administrador | Não há dados específicos do administrador ou concessão do administrador necessária para esta resposta de versão pública. |
| Corpo da solicitação | Somente consulta: sem corpo. |
| Paginação | Nenhum. |
| Classificação | Nenhum. |
| Incluir | Sem suporte para qualquer função; somente resposta xAPI/documento bruta. |
| Tratamento de taxa | Nenhuma taxa numérica fixa estabelecida aqui; use volumes associados e siga [orientação de limitação](#server-errors-and-throttling). |

| Parâmetro/cabeçalho | Obrigatório | Finalidade |
| --- | --- | --- |
| Parâmetros de consulta | Nenhum | Nenhum identificador ou filtro é necessário. |
| `X-Experience-API-Version` | Não para Sobre | A descoberta de versão não requer adivinhação da versão primeiro. |
| `Authorization` | Não para esta resposta de versão | Uma resposta Sobre bem-sucedida não autoriza solicitações xAPI protegidas. |
| `Accept` | Recomendado | `application/json`. |

**Solicitação HTTP:**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/about
Accept: application/json
```

**Resposta:** `200 OK`:

```json
{
  "version": [
    "1.0.3"
  ]
}
```

`version` é uma matriz de cadeias de caracteres de versão xAPI com suporte, não uma única cadeia de caracteres, UUID de Instrução ou versão principal da API ALM. Não é necessário uma resposta em forma de instrução, um gráfico `included` ou um cabeçalho de versão retornada para analisar essa resposta.

**Confirme:** use a versão com suporte relatada para o cabeçalho de versão de solicitação protegida e verifique a concessão xAPI real por meio de uma leitura protegida.

**Erros e advertências:** erros de ponto de extremidade/rede/servidor são separados da autorização do aluno. Verifique a URL do LRS da conta e a disponibilidade do serviço usando a [orientação de erro do servidor](#server-errors-and-throttling). Filtros extras não adicionam recursos relacionados ou expandem Sobre nas informações de conta/Atividade.

## Navegação de resposta e suporte incluído

### Incluir suporte para todas as operações e funções

As instruções xAPI contêm suas próprias estruturas de ator, verbo, objeto, resultado e contexto. Os perfis retornam um documento ou uma lista UUID. Estes não são gráficos de relação v2 e adicionar `include` não recupera um curso ALM, usuário ou inscrição com a resposta xAPI.

| Operação | Inclusão do aluno | Inclusão do administrador | Família de resposta correta |
| --- | --- | --- | --- |
| POST /statement | Não compatível | Não compatível | Normalmente, matriz UUID; o tratamento de registros existentes não retorna corpo. |
| PUT /statement | Não compatível | Não compatível | 204 sem corpo. |
| GET /statement | Não compatível | Não compatível | Uma Instrução ou uma coleção `statements` com `more` opcional. |
| GET /agents | Não compatível | Não compatível | Objeto de pessoa; matrizes de nome e identidade. |
| GET /activities | Não compatível | Não compatível | Objeto de atividade. |
| GET /agents/profile | Não compatível | Não compatível | Documento bruto ou lista UUID. |
| PUT /agents/profile | Não compatível | Não compatível | 204 sem corpo ou com um erro. |
| POST /agents/profile | Não compatível | Não compatível | 204 sem corpo ou com um erro. |
| DELETE /agents/profile | Não compatível | Não compatível | 204 sem corpo ou com um erro. |
| GET /activities/profile | Não compatível | Não compatível | Documento bruto ou lista UUID. |
| PUT /activities/profile | Não compatível | Não compatível | 204 sem corpo ou com um erro. |
| POST /activities/profile | Não compatível | Não compatível | 204 sem corpo ou com um erro. |
| DELETE /activities/profile | Não compatível | Não compatível | 204 sem corpo ou com um erro. |
| GET /activities/state | Não compatível | Não compatível | Documento de estado bruto ou lista de UUIDs correspondente. |
| PUT /activities/state | Não compatível | Não compatível | 204 sem corpo; uma UUID de estado existente pode entrar em conflito. |
| POST /activities/state | Não compatível | Não compatível | 204 sem corpo após uma gravação de documento. |
| DELETE /activities/state | Não compatível | Não compatível | 204 sem corpo; o escopo difere quando stateId é omitido. |
| GET /about | Não compatível | Não compatível | Matriz `version`. |

Para pontos de extremidade GET xAPI com uma lista de exceções de consulta definida, um parâmetro `include` desconhecido pode retornar `400`. A ausência de um recurso de inclusão não significa que o recurso ALM correspondente não existe. Recupere esse recurso por meio de um endpoint v2 autorizado separadamente.

### Descobrir o módulo IRI através da v2

Este fluxo de trabalho de suporte usa **v2**, não a base xAPI. **Aluno:** `learner:read`, de um curso acessível. **Administrador:** `admin:read`, para o curso de conta. Mantenha a mesma região da conta e verifique os dois contextos separadamente.

As IDs abaixo são ilustrativas. Use IDs retornados para sua conta; não construa uma inscrição real ou um recurso de módulo concatenando esses segmentos de exemplo. O JSON mostrado é abreviado para as teclas de navegação; campos de resposta não relacionados são omitidos.

**Etapa 1: leia o curso sem incluir.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:70001
Accept: application/vnd.api+json
Authorization: Bearer <v2-access-token>
```

**Resposta abreviada:**

```json
{
  "data": {
    "id": "course:70001",
    "type": "learningObject",
    "attributes": {
      "loType": "course"
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:70001_71001",
            "type": "learningObjectInstance"
          }
        ]
      }
    }
  }
}
```

Leia `data.id` e `data.type`. `data.attributes.loType` descreve o objeto de aprendizado ALM. `data.relationships.instances.data` é uma matriz de objetos de ligação: cada um tem um `id` e um `type`. Este é o vínculo, não os dados completos da instância.

**Etapa 2: incluir as instâncias.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:70001?include=instances
```

**Resposta abreviada:**

```json
{
  "data": {
    "id": "course:70001",
    "type": "learningObject",
    "attributes": {
      "loType": "course"
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:70001_71001",
            "type": "learningObjectInstance"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "course:70001_71001",
      "type": "learningObjectInstance",
      "relationships": {
        "loResources": {
          "data": [
            {
              "id": "course:70001_71001_72001_1",
              "type": "learningObjectResource"
            }
          ]
        }
      }
    }
  ]
}
```

Localize o objeto incluído cujo **tipo e id coincidem** com o vínculo para a instância pretendida. Não escolha o primeiro item em `included` nem corresponda apenas por `id`. Leia essa instância `relationships.loResources.data` para descobrir seus recursos de módulo.

**Etapa 3: expanda o caminho do módulo aninhado.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:70001?include=instances.loResources
```

**Resposta abreviada:**

```json
{
  "data": {
    "id": "course:70001",
    "type": "learningObject",
    "attributes": {
      "loType": "course"
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:70001_71001",
            "type": "learningObjectInstance"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "course:70001_71001",
      "type": "learningObjectInstance",
      "relationships": {
        "loResources": {
          "data": [
            {
              "id": "course:70001_71001_72001_1",
              "type": "learningObjectResource"
            }
          ]
        }
      }
    },
    {
      "id": "course:70001_71001_72001_1",
      "type": "learningObjectResource",
      "attributes": {
        "resourceType": "Activity",
        "resourceSubType": "XAPI"
      },
      "relationships": {
        "resources": {
          "data": [
            {
              "id": "course:70001_71001_72001_1_resource",
              "type": "resource"
            }
          ]
        }
      }
    }
  ]
}
```

Corresponda a ligação do módulo usando `(type, id)`. Para um Módulo de Atividade xAPI, inspecione os atributos retornados do módulo para `resourceType: Activity` e `resourceSubType: XAPI`. Leia seu `relationships.resources.data`, que está vinculado ao recurso real. Um atributo é um valor no objeto; um relacionamento é um link para outro recurso.

**Etapa 4: expanda para o recurso e copie o IRI da Atividade.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:70001?include=instances.loResources.resources
```

**Resposta abreviada:**

```json
{
  "data": {
    "id": "course:70001",
    "type": "learningObject",
    "attributes": {
      "loType": "course"
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:70001_71001",
            "type": "learningObjectInstance"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "course:70001_71001",
      "type": "learningObjectInstance",
      "relationships": {
        "loResources": {
          "data": [
            {
              "id": "course:70001_71001_72001_1",
              "type": "learningObjectResource"
            }
          ]
        }
      }
    },
    {
      "id": "course:70001_71001_72001_1",
      "type": "learningObjectResource",
      "attributes": {
        "resourceType": "Activity",
        "resourceSubType": "XAPI"
      },
      "relationships": {
        "resources": {
          "data": [
            {
              "id": "course:70001_71001_72001_1_resource",
              "type": "resource"
            }
          ]
        }
      }
    },
    {
      "id": "course:70001_71001_72001_1_resource",
      "type": "resource",
      "attributes": {
        "contentType": "Activity",
        "location": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111"
      }
    }
  ]
}
```

Siga a mesma correspondência de `(type, id)` da instância do curso ao módulo para o recurso. No recurso correspondente, leia **`attributes.location`** e compare-o com o IRI do módulo xAPI Author salvo. Esse é o valor a ser usado como a Atividade da Instrução de conclusão `object.id` ou como `activity`/`activityId` na consulta xAPI relevante. Um recurso `id` não é um substituto para `location`.

Um caminho de inclusão pontilhado é um caminho transversal na v2; ele não é um filtro xAPI. Os dados relacionados podem estar indisponíveis ou ausentes devido à configuração do recurso, conta, função ou exibição solicitada. A ausência de ligação não estabelece que um objeto nunca existiu. Dados incluídos vazios ou ausentes não autorizam o chamador a usar outro token de função ou fabricar um IRI.

### Ler xAPI JSON nativo corretamente

| Resposta | Onde ler | Identidade/regra de navegação |
| --- | --- | --- |
| Instrução POST | Array UUID de nível superior | Cada valor é uma identidade de instrução; use-o como `statementId` em uma leitura autorizada separadamente. |
| GET de instrução única | Nível superior `id`, `actor`, `verb`, `object`, `result`, `context` | Nenhum wrapper `data`. Leia o `object.objectType` real antes de interpretar `object.id`. |
| Coleção de demonstrativos | `statements[]` e `more` opcional | Leia cada Instrução raw. Siga a continuação retornada; nenhum gráfico v2 `links.next` ou `included` é necessário. |
| Objeto de atividade | `id`, `objectType`, `definition` opcional | O ID é um IRI. A definição contém mapas de linguagem e dados opcionais de interação/extensão. |
| Objeto do agente | `objectType`, `mbox`, `name` opcional | IFI da caixa de correio para instruções do aluno; não uma ID de usuário numérica do ALM. |
| Objeto StatementRef | `objectType: StatementRef`, `id` | ID é um UUID de instrução, não um IRI de atividade. |
| Objeto SubStatement | `objectType: SubStatement`, `actor`, `verb`, `object` | Instrução incorporada; nenhuma ID de registro LRS independente separada. |
| GET/agentes da pessoa | `objectType: Person`, matrizes como `name` e `mbox` | Informações combinadas, não um agente com propriedades de identidade escalares. |
| Lista de IDs de perfil | Array UUID de nível superior | Localize e mantenha a UUID do documento do aplicativo desejado. |
| Perfil do documento | Corpo mais `Content-Type` armazenado, ETag e Last-Modified quando populado | Analisar de acordo com MIME e seu esquema. Um 200 pode estar vazio. |
| Lista de UUIDs do estado | Array UUID de nível superior | Use a lista correta de Agente/Atividade/registro e o mapeamento do aplicativo; nenhum tipo/id JSON:API se associa. |
| Documento de estado | Corpo bruto mais Content-Type, ETag e Last-Modified quando preenchido | Esquema definido pelo aplicativo. 200 vazio pode significar nenhum documento. Os valores de identidade da consulta não são campos de envelope de corpo. |
| Sobre o | `version[]` | Somente cadeias de caracteres da versão com suporte. |

Para um objeto de instrução em forma de Atividade sem um tipo de objeto explícito, use a interpretação de Atividade. Para objetos Agent e Group, a identidade pode usar os campos e membros da caixa de correio em vez de uma Activity ID. Não tente uma junção universal `(type, id)` nestes modelos xAPI nativos: a regra `(type, id)` se aplica ao gráfico de relação v2 de suporte.

Propriedades opcionais podem estar ausentes. Não iguale `result.success` ausente com falha, `result.completion` ausente com um comando para redefinir o progresso ou `definition` ausente com uma Activity ID inválida. Leia a resposta real e preserve as chaves de extensão desconhecidas para o seu aplicativo ao arquivar um registro completo.

## Erros e solução de problemas

Use o status HTTP, o tipo de conteúdo da resposta, a mensagem disponível e a operação/função que está sendo chamada. Algumas falhas não têm corpo e algumas mensagens são texto sem formatação. Não é necessário que cada falha corresponda a uma matriz v2 `errors` ou que tenha um código de erro xAPI de nome universal. Redija valores de autorização, informações pessoais, URLs protegidos e detalhes de diagnóstico antes de compartilhar um erro.

Cada condição abaixo aponta para um procedimento ordenado com o proprietário responsável da integração/IU.

| Condição | HTTP/status ou mensagem disponível | Procedimento ordenado |
| --- | --- | --- |
| Autorização ausente, expirada ou não aprovada | 401; uma falha na concessão pode dizer `Approved scopes doesn't have permission to access this resource`. | [Autenticação e permissões do &#x200B;](#authentication-and-permissions).1. |
| Versão xAPI incorreta ou cabeçalho obrigatório ausente | 400, possivelmente corpo vazio. | [Formato de solicitação 15.2](#headers-query-values-and-json). |
| Chave de consulta desconhecida, parâmetro de página/inclusão/classificação v2 ou filtros de ID única incompatíveis | 400, possivelmente corpo vazio. | [Formato de solicitação 15.2](#headers-query-values-and-json). |
| JSON malformado, tipo de valor incorreto, chave de extensão inválida, marca de idioma, pontuação ou duração | 400, possivelmente corpo vazio. | [Formato de solicitação 15.2](#headers-query-values-and-json). |
| Incompatibilidade de agente ou ator do aluno desconhecida/inelegível | 400; GET /agents podem retornar `{}` em caso de falha. | [15.3 Identidade/configuração](#identity-course-and-activity-checks). |
| Atividade não armazenada para a conta | 404. | [15.3 Identidade/configuração](#identity-course-and-activity-checks). |
| UUID da instrução ausente, inválido ou não encontrado | Entrada inválida pode retornar 400; registro normal inexistente pode retornar 404. | [15.4 IDs e duplicatas](#statement-ids-duplicates-and-voiding). |
| A ID do corpo do PUT difere da statementId da consulta ou IDs duplicadas ocorrem dentro de um lote | 400. | [15.4 IDs e duplicatas](#statement-ids-duplicates-and-voiding). |
| A UUID existente entra em conflito com a Instrução enviada | 409, normalmente sem uma resposta de Instrução preenchida. | [15.4 IDs e duplicatas](#statement-ids-duplicates-and-voiding). |
| Método incorreto de ler um aluno original ou restrito anulado lido | Leitura anulada de ID normal pode retornar 404; leituras anuladas inválidas/restritas podem retornar 400. | [15.4 Anulando](#statement-ids-duplicates-and-voiding). |
| Novo PUT de perfil não tem condição | 400; `expected etag not found` pode ser retornado. | [Pré-condições do perfil 15.5](#profile-preconditions-content-and-size). |
| O PUT de Perfil Existente não tem condição | 409; `document conflict` pode ser retornado. | [Pré-condições do perfil 15.5](#profile-preconditions-content-and-size). |
| Perfil If-Match é obsoleto ou destino de somente criação já existe | 412; `precondition match failed` pode ser retornado. | [Pré-condições do perfil 15.5](#profile-preconditions-content-and-size). |
| O UUID do perfil/JSON/tipo de conteúdo é inválido ou o DELETE omitiu seu UUID | 400. | [Conteúdo do perfil 15.5](#profile-preconditions-content-and-size). |
| Perfil de atividade superdimensionado | 403; uma mensagem de rejeição de tamanho pode mencionar conteúdo maior que 1MB. Confirme o limite de conta real aplicável em vez de tratar essa redação como um limite universal. | [15.5 Tamanho do perfil](#profile-preconditions-content-and-size). |
| Falha no processamento do servidor | 500 ou outro erro de serviço. | [Erros do 15.6 Server](#server-errors-and-throttling). |
| Limitação de solicitação, quando retornada | 429; siga Retry-After quando fornecido. | Limitação de [15.6](#server-errors-and-throttling). |
| Instrução armazenada, mas módulo/curso não concluído | Pode ser um sucesso de HTTP, não um envelope de erro. | [15.3 Identidade/configuração](#identity-course-and-activity-checks). |
| O PUT de estado reutiliza um UUID existente | 409; o texto do documento existente pode ser retornado. | [Solução de problemas de estado](#state-errors-and-troubleshooting); use POST para uma atualização de documento conhecida. |
| A identidade do estado, UUID, corpo, MIME ou consulta de lista é inválida | 400, muitas vezes vazio. | [Solução de problemas de estado](#state-errors-and-troubleshooting); não há erros de formato de reparos de configurações de interface do usuário. |
| State DELETE omite ou esvazia stateId | Pode ocorrer uma exclusão de coleção, não uma nova tentativa de documento único. | Confirme o escopo e a aprovação pretendidos em [DELETE de estado](#endpoint-9-delete-activitiesstate) antes de enviar. |
| Resultado vazio com êxito | A consulta de instrução pode ter `statements: []`; as listas de Perfil/Estado podem ser `[]`; um único documento ausente pode ser um 200 vazio; o DELETE de um UUID ausente pode ser 204. | Verifique as formas de resposta esperadas antes de aplicar um procedimento de erro. |

Uma falha de autorização abreviada, com omissão de diagnósticos confidenciais, pode se parecer com:

```json
{
  "status": "UNAUTHORIZED",
  "title": "Execution Error",
  "source": {
    "info": "Approved scopes doesn't have permission to access this resource"
  }
}
```

`status` descreve o resultado da autorização, `title` descreve a resposta e `source.info` explica a falha na concessão. Não copie nem compartilhe um token ou uma URL de diagnóstico da resposta completa.

### Autenticação e permissões

**Proprietário:** desenvolvedor de integração para tratamento de solicitação/token; Administrador de Integração para permissões de aplicativo. Um Autor não pode reparar uma concessão OAuth alterando um módulo.

1. Confirme se a solicitação usa o URL LRS regional correto e um token do portador atual, sem espaços em branco acidentais ou credenciais de conta alternativa.
2. Confirme se a função de token efetiva é o aluno ou administrador pretendido. Um seletor de função ou uma função de interface do usuário do administrador não é prova de um escopo de xAPI concedido.
3. **Interface do Usuário do Administrador de Integração:** abra **Aplicativos**, selecione a integração e verifique a permissão de leitura/gravação xAPI específica da função pretendida. Não substitua uma concessão somente v2.
4. Conclua o fluxo de autorização aprovado para `learner:xapi` ou `admin:xapi`; obtenha e verifique a credencial apropriada. Não suponha que uma atualização adicione uma concessão ausente.
5. Tente novamente uma pequena GET protegida antes de enviar uma gravação de conclusão ou documento. Se ainda falhar, compartilhe apenas um status/mensagem redigido e a operação/função com seu proprietário do suporte.

### Cabeçalhos, valores de consulta e JSON

**Proprietário:** desenvolvedor de integração. Não há configuração de interface do administrador ou autor que corrija JSON malformado, uma consulta codificada incorretamente, um cabeçalho de versão incorreta ou um tipo de valor inválido.

1. Faça a correspondência entre o método HTTP, o caminho da xAPI, o cabeçalho da versão necessária e a família de corpo com a tabela de ponto de extremidade. Manter cabeçalhos padrão em exemplos de GET abreviados.
2. Remova chaves de consulta desconhecidas, incluindo v2 `page[...]`, `sort`, `ids` e `include`. Para uma única ID de demonstrativo, remova os filtros de coleta e não forneça IDs normais e anuladas.
3. Verifique se Agent JSON está codificado com URL uma vez. Verifique os UUIDs, as datas-horas, os limites positivos de página e os booleanos em relação à tabela de parâmetros.
4. Validar sintaxe JSON e tipos de valor: `object` em vez de um envelope fabricado; conclusão/sucesso booliano; pontuações numéricas; matrizes para matrizes; valores de mapa de idioma como cadeias de caracteres. Omita valores opcionais desconhecidos em vez de inserir nulos nos campos Instrução comuns.
5. Verifique os limites de pontuação e o intervalo dimensionado; use uma duração ISO decorrida, como `PT12M30S`; use IRIs completos para chaves de extensão e o tipo de valor JSON pretendido.
6. Repita apenas a solicitação corrigida. Se uma gravação já tiver sido aceita, verifique sua UUID original antes de reenviar.

### Verificações de identidade, curso e atividade

**Proprietários:** administrador para alunos registrados e inscrição; autor para IRI de módulo e publicação; desenvolvedor de integração para identidades de solicitação correspondentes.

1. **Interface do usuário do administrador > Usuários > Interno/Externo:** confirme se a caixa de correio pertence ao aluno qualificado e registrado pretendido nesta conta. Não use um email de teste não relacionado ou um usuário de outra conta.
2. Compare a caixa de correio com o detentor do token efetivo para uma chamada do aluno. Verifique as identidades do agente nas posições opcionais do professor/equipe/objeto; adicionar contexto não ignora a validação da identidade.
3. **Interface do usuário do autor > curso > Módulo de atividade:** confirme o IRI do módulo xAPI salvo, o tipo de módulo xAPI e a publicação. Copie o IRI exatamente, em vez de usar uma ID de recurso composta ou o URL de inicialização externo sem marcar.
4. **Fluxo de trabalho de curso/inscrição do administrador:** verifique a inscrição do aluno e a instância do curso pretendidas, especialmente quando várias instâncias ou cursos recorrentes estão envolvidos. O UUID de registro não é um seletor de instância automático. Quando o aluno tiver uma inscrição principal e adicional, envie a extensão `courseInstanceId`; consulte [6.11 Alunos com mais de uma inscrição em um curso](#learners-with-more-than-one-enrollment-in-a-course).
5. Leia a Instrução armazenada, compare seu ator/IRI/resultado, depois verifique o módulo e outros requisitos de conclusão do curso. Um registro LRS válido pode permanecer um registro informativo se o mapeamento do ALM não for resolvido.
6. Para a Atividade GET 404, confirme se uma Atividade relevante foi realmente registrada nesta conta. A publicação do módulo sozinha não é prova de que o detalhe da Atividade LRS existe.
7. Para relatar diferenças, peça ao administrador para comparar o relatório de atividades da xAPI e a transcrição do aluno no período correto. Verifique os valores dimensionados/brutos/máximos fornecidos antes de alterar a configuração de Autor.

### IDs de demonstrativo, duplicatas e anulação

**Proprietário:** desenvolvedor de integração; administrador/proprietário de suporte somente para o fluxo de trabalho de correção de progresso do ALM aprovado separado. Não há nenhuma configuração de interface que repare um UUID de Instrução malformado ou reutilizado.

1. Recupere o UUID pretendido da resposta do POST original, de uma Instrução recuperada anteriormente ou do seu diário de eventos original. Não o fabrique a partir de um curso, usuário ou ID de inscrição.
2. Para PUT, compare um corpo `id` opcional com a consulta `statementId`. Para um lote, remova IDs duplicadas dentro dessa solicitação.
3. Se já existir um UUID de evento, recupere o original autorizado e compare o evento pretendido. Não use PUT para editar o evento armazenado e não repita o mesmo evento com uma nova UUID apenas para evitar um conflito.
4. Após um tempo limite ambíguo, lote misto ou resposta de 204 POST, verifique cada UUID original pretendido antes de decidir o que precisa ser reenviado.
5. Para um original anulado, diferencie seu UUID do novo UUID da declaração de anulação. Não solicitá-lo com o filtro `statementId` normal. A recuperação anulada pelo administrador usa `voidedStatementId`; as leituras do aluno que usam esse filtro são restritas.
6. **Interface do usuário do administrador/autor:** nenhuma configuração de módulo anula uma instrução ou altera a UUID. Se o progresso do ALM precisar de correção, coordene o fluxo de trabalho administrativo compatível separadamente; a anulação de um registro não desfaz os efeitos de aprendizado já processados.

### Pré-condições, conteúdo e tamanho do perfil

**Proprietário:** desenvolvedor de integração para identidade, esquema, conteúdo e concorrência do documento; administrador de integração para concessões de acesso; suporte a ALM para o limite de tamanho do serviço aplicável. Esses documentos não são configurações do curso do autor.

1. Obtenha a UUID da lista de perfis desejada ou do mapeamento do seu aplicativo. Mantenha-o distinto de todos os outros documentos independentes de agente/atividade. Confirme o contexto de atividade/Agente e a permissão antes de atualizar ou excluir.
2. Para criação, envie um UUID novo com `If-None-Match: *`. Para um PUT de documento existente, GET o documento atual e copie seu ETag citado exato para `If-Match`.
3. Em 409/412, leia novamente o documento e reconcilie as alterações pretendidas. Não descarte a pré-condição apenas para forçar uma substituição. POST e DELETE não impõem a condição anunciada, portanto, use um PUT protegido quando apropriado.
4. Use o `Content-Type: application/json` exato para uma mesclagem de objetos JSON. Não alterne entre JSON e outros tipos de conteúdo acidentalmente. Inclua todo o conteúdo pretendido de objetos/matrizes aninhados ao substituir essa chave de nível superior.
5. Para um perfil de atividade muito grande, remova o conteúdo desnecessário ou divida o design do aplicativo em documentos adequadamente independentes com UUIDs diferentes. Peça ao suporte do ALM para confirmar o limite da conta. Um campo de interface do administrador/autor não substitui uma rejeição de tamanho da carga do serviço.
6. Para uma GET vazia bem-sucedida, trate um documento ausente em vez de analisar um corpo JSON inexistente. Para o DELETE, mantenha a UUID necessária e confirme a remoção na lista.
7. **Interface do Usuário do Administrador de Integração:** verifique as permissões dos aplicativos somente se a falha for um problema de autorização/concessão. Não trate uma alteração de token como a solução para JSON inválido ou ETag obsoleto.

### Erros e limitação do servidor

**Proprietário:** desenvolvedor de integração para disciplina de repetição; Administrador de Integração para coordenação de suporte; Suporte ALM para falha de serviço persistente ou perguntas de limite de conta. Não há correção da interface do usuário do autor para uma falha no servidor.

1. Registre o status, a operação, o tempo e qualquer identificador de correlação seguro do HTTP; redija tokens, registros pessoais e URLs de diagnóstico protegidas.
2. Se uma resposta de taxa incluir Retry-After, siga-a. Caso contrário, use um backoff limitado e reduza o volume de solicitação paralelo em vez de repetir imediatamente.
3. Repetir a leitura quando apropriado. Para uma gravação, primeiro leia/verifique a UUID original ou o estado do documento para evitar a criação de outro evento de aprendizado ou a aplicação de uma duração duas vezes.
4. Preserve a mesma UUID de evento e carga pretendida para uma repetição justificada. Não repita 400, 409 ou 412 como se fossem erros temporários do servidor.
5. Se as falhas persistirem, peça para o administrador de integração coordenar com o suporte do ALM. Forneça os fatos de configuração relevantes, e não as credenciais, da operação/função/status censurada.

## Fluxos de trabalho comuns e verificações de inicialização

### Conclua um módulo, recupere e reporte o registro

1. O administrador de integração aprova a concessão xAPI específica da função; o autor publica o módulo xAPI; o administrador inscreve o aluno de teste.
2. Descubra o IRI do módulo atual exato e a caixa de correio do aluno registrado usando o fluxo de trabalho de configuração/leitura autorizado.
3. POST a amostra de conclusão uma vez, com seus valores reais. Mantenha a UUID do evento retornado.
4. GET a Instrução exata e confirme o resultado de entrada mais os metadados de armazenamento gerados.
5. Confirme o resultado do módulo e os requisitos restantes do curso e gere o relatório de atividades da xAPI do administrador.
6. Arquive o registro de acordo com sua política de retenção e privacidade.

### Gravar uma interação mais rica no nível de pergunta

Use um IRI de atividade separado para uma pergunta distinta. Esse identificador de perguntas e as IDs de opção locais abaixo são definidos pelo seu provedor de atividades; nenhum ponto de extremidade do ALM as emite automaticamente. Não substitua todo o IRI do módulo por um IRI de pergunta e assuma que a conclusão do módulo ainda será mapeada.

**Método e caminho:** `POST https://captivateprimelrs.adobe.com/api/xapi/statements`. **Permissão:** aluno `learner:xapi` com a caixa de correio do chamador ou administrador `admin:xapi` com um Agente de conta qualificado. **Pré-requisitos:** aprovou a autorização xAPI, registrou o Agente e um esquema de pergunta/resposta acordado. Substitua a UUID do evento, a caixa de correio, o IRI de pergunta, as opções e o carimbo de data/hora.

**JSON pronto para colagem:**

```json
{
  "id": "6f7cf43d-2907-4f77-a6e8-bc7b4fab2e44",
  "actor": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent"
  },
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/answered",
    "display": {
      "en-US": "answered"
    }
  },
  "object": {
    "id": "https://example.com/xapi/activities/safety-check-question-1",
    "objectType": "Activity",
    "definition": {
      "name": {
        "en-US": "Safety check"
      },
      "type": "http://adlnet.gov/expapi/activities/cmi.interaction",
      "interactionType": "choice",
      "correctResponsesPattern": [
        "stop"
      ],
      "choices": [
        {
          "id": "stop",
          "description": {
            "en-US": "Stop and complete the safety check"
          }
        },
        {
          "id": "continue",
          "description": {
            "en-US": "Continue without checking"
          }
        }
      ]
    }
  },
  "result": {
    "response": "stop",
    "success": true,
    "duration": "PT8S"
  },
  "timestamp": "2026-01-15T10:20:00.000Z"
}
```

`answered` identifica a ação; `definition.type` identifica uma Atividade de interação; `interactionType: choice` seleciona o formato de escolha; `correctResponsesPattern` lista cadeias de caracteres de resposta locais corretas; `choices` define a opção `id` e o mapa de linguagem `description`; `result.response: stop` é a ID local selecionada. `success: true` descreve o resultado da resposta e `duration: PT8S` é oito segundos. Nenhuma dessas IDs de opção é um UUID de instrução ou ID de usuário do ALM.

**Confirmar:** mantenha o novo UUID e GET o registro exato. Verifique a resposta escolhida e a definição de interação. Este é um registro de aprendizado detalhado, não uma solicitação de criação de curso ou uma garantia de que o ALM criará as colunas correspondentes de perguntas do quiz/relatório.

### Adicionar metadados personalizados sem inventar uma instrução de gradação

1. Reutilize o design de conclusão expandido para um evento real; escolha apenas as propriedades relevantes.
2. Coloque metadados de conteúdo em `object.definition.extensions`, circunstâncias em `context.extensions` e métricas de resultado em `result.extensions`.
3. Use chaves IRI aprovadas e formas de valor JSON estáveis e documentadas. Prefira campos de resultado/contexto padrão quando eles já expressam o significado.
4. Confirme as chaves e os valores exatos armazenados com a Instrução GET. Use a lógica de relatórios downstream para suas métricas personalizadas em vez de presumir que o ALM expõe cada chave como uma coluna de filtro, pontuação, habilidade ou transcrição.

### Manter perfis de aplicativo

1. Escolha a família apropriada de agentes ou perfis de atividade. Não use os dois como um ponto de extremidade de configurações de usuário/curso do ALM não documentado.
2. Gere um UUID de perfil independente para um documento; mantenha o mapeamento em seu aplicativo.
3. Crie com PUT e `If-None-Match: *`; GET e mantenha a ETag atual.
4. Para obter uma atualização, use PUT com a `If-Match` atual exata e as chaves JSON desejadas. Reconcilie objetos/matrizes aninhados antes de substituir sua chave de nível superior.
5. GET para confirmar o novo conteúdo e ETag. Use POST somente se o aplicativo aceitar intencionalmente a mesclagem não protegida.
6. Exclua apenas a UUID pretendida e, a seguir, verifique a lista de Perfis relevante.

### Anular um registro de aprendizado incorreto sem presumir uma redefinição de progresso

Um registro de anulação invalida um registro de aprendizado anterior; ele não é uma redefinição de módulo ALM. Use esta instrução somente em um fluxo de trabalho de correção aprovado. Uma instrução não pode anular a si mesma ou anular uma instrução que é, ela própria, uma instrução de anulação. As verificações de propriedade do aluno ainda são aplicáveis.

**Método e caminho:** `POST https://captivateprimelrs.adobe.com/api/xapi/statements`. **Permissão:** `learner:xapi` para uma correção autorizada do registro do chamador ou `admin:xapi` para uma correção de conta autorizada. **Pré-requisitos:** recupere o original por meio de uma GET de Instrução autorizada, confirme sua UUID e propriedade reais e concorde com o processo de correção de progresso separado do ALM, se necessário. Substitua os dois UUIDs: o nível superior `id` é novo; `object.id` é o UUID do registro original.

**JSON pronto para colagem:**

```json
{
  "id": "07d5420b-22cb-4d55-9d42-a8b6d5ff3f42",
  "actor": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent"
  },
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/voided",
    "display": {
      "en-US": "voided"
    }
  },
  "object": {
    "objectType": "StatementRef",
    "id": "2b5581fa-413c-4f11-8ad8-fa604c408d16"
  }
}
```

A ação é ADL `voided`. O objeto é um `StatementRef`: seu `id` é o UUID de destino existente, não o IRI do módulo. O novo UUID de nível superior identifica o registro de correção.

**Confirmar:** mantenha a nova UUID e leia o registro de anulação. Para uma verificação do original feita pelo administrador autorizado, use:

```http
GET https://captivateprimelrs.adobe.com/api/xapi/statements?voidedStatementId=2b5581fa-413c-4f11-8ad8-fa604c408d16
```

Não use essa leitura anulada de estilo de administrador como uma chamada de aluno irrestrita. Não assuma que a anulação reverta pontuações do ALM, tempo de aprendizado, conclusão, medalhas ou outros efeitos processados. Coordene todas as correções de progresso necessárias com o administrador usando o fluxo de trabalho compatível separadamente.

### Iniciar lista de verificação

- Verifique a região exata da conta, o URL do LRS, a versão da xAPI e as concessões efetivas do aluno/administrador.
- Teste cada função separadamente; não inferir a visibilidade do aluno a partir de uma resposta do administrador.
- Verifique o IRI do módulo salvo, a caixa de correio do aluno, a inscrição e a instância do curso pretendido.
- Para cursos que permitem várias inscrições, envie a extensão numérica `courseInstanceId` e confirme o resultado na inscrição da instância pretendida.
- Mantenha os UUIDs de evento para tentativas e reconciliação; mantenha os UUIDs de perfil distintos para documentos independentes.
- Usar semântica de pontuação real: conclusão versus sucesso, limites brutos versus limite de passagem, pontuação dimensionada fornecida versus suposições derivadas.
- Validar JSON, codificação de consulta, mapas de idioma, cadeias de caracteres de duração e formas de chave/valor de extensão.
- Confirme o resultado no registro exato da Instrução e no fluxo de trabalho relevante do módulo/curso do ALM.
- Verifique o tratamento de corpos vazios, 204, listas vazias, conflitos, ETags obsoletos e qualquer continuação retornada.
- Mantenha os lotes e os volumes de solicitação limitados; confirme a orientação aplicável de taxa/tamanho do serviço.
- Minimize dados confidenciais em registros, perfis, anexos, registros e solicitações de suporte.

### Salvar e retomar um documento de estado do aplicativo

1. Use o agente aprovado, o IRI de atividade absoluto, o registro opcional e o mapeamento distinto de UUID de estado.
2. Crie o estado inicial do JSON com PUT; GET o mesmo contexto/UUID e verifique o corpo.
3. Antes de retomar uma experiência externa, GET o documento salvo e deixe que o aplicativo interprete resumePosition e as respostas salvas.
4. Use POST para alterações, incluindo objetos/matrizes totalmente aninhados quando eles precisarem ser preservados. GET para confirmar os valores salvos.
5. Reter os dados de acordo com a política do aplicativo. Use um único documento ou DELETE de coleção somente após aprovação explícita para esse escopo.

O armazenamento de estado é independente da conclusão do aprendizado. Mantenha o fluxo de trabalho do Demonstrativo para notas/conclusão e o fluxo de trabalho Estado para os dados salvos do aplicativo. Consulte as [instruções completas sobre o estado](#state).

## Perguntas frequentes

**A postagem de algum verbo concluído conclui um curso ALM?**
Não. Use o IRI do módulo mapeado pretendido, o aluno registrado, a instância de inscrição/curso e o resultado apropriado. O resultado do módulo e os requisitos de conclusão do curso são diferentes. Uma instrução informativa armazenada não estabelece a conclusão do curso.

**Por que uma declaração de conclusão foi bem-sucedida, mas o módulo não foi atualizado para um aluno com duas inscrições?**
O ALM não pôde escolher uma instância do curso. Quando um aluno tem uma inscrição principal e uma inscrição adicional no curso, o ALM não escolhe uma para você: ele armazena a instrução e deixa o resultado do módulo inalterado. Envie a extensão numérica `courseInstanceId` em `object.definition.extensions`. Consulte [Alunos com mais de uma inscrição em um curso](#learners-with-more-than-one-enrollment-in-a-course).

**Posso adicionar `attributes` ou um objeto `extensions` de nível superior?**
Não use um envelope v2 `attributes` ou invente um local de extensão personalizada de nível superior. Use as propriedades de Instrução nativas e `object.definition.extensions`, `result.extensions` ou `context.extensions`.

**`min: 30` torna 30 a marca de passagem?**
Não. É o limite inferior da pontuação bruta. Declarar o resultado real de aprovação/reprovação por meio de `result.success` e manter a pontuação consistente com a política de plataforma externa.

**O 0,77 é calculado automaticamente a partir do 70 bruto?**
Não. É a pontuação normalizada fornecida. Para um percentual comum, ele representa 77%. Preserva-o somente quando ele corresponder à política de pontuação do provedor; use 0,70 se o resultado desejado for simplesmente 70%.

**Posso deixar de fora a duração, o contexto ou a definição de atividade?**
Sim, quando essas propriedades opcionais não são relevantes. Mantenha o ator/verbo/objeto principal válido e o resultado adequado ao fluxo de trabalho do módulo. Não substitua valores nulos ou falsos por propriedades desconhecidas. Adicionar duração pode afetar o tempo de aprendizado acumulado do módulo.

**O progresso personalizado ou os campos de habilidade alteram o progresso do ALM ou conferem uma habilidade?**
Não apenas porque uma chave é chamada progresso ou habilidade. Suas extensões personalizadas são dados descritivos, a menos que uma instrução ALM configurada e explicitamente suportada se aplique. Não adivinhe um IRI de extensão reservada ou use-o para ignorar o registro ou as permissões.

**Um IRI de atividade é igual à URL de inicialização ou à ID do curso do ALM?**
Não necessariamente. Copie o IRI do módulo salvo, compare-o com o local correto do recurso v2 e preserve-o exatamente. Um URL de inicialização, uma ID de curso e uma ID de recurso composto têm finalidades diferentes.

**Onde posso obter IDs de agente, verbo, instrução, perfil e registro?**
Use a [tabela de identificadores](#where-each-identifier-comes-from). A identidade do agente vem da caixa de correio registrada, identidade verbal do vocabulário acordado, IDs de instrução da criação/recuperação e UUIDs de perfil/registro do fluxo de trabalho de aplicativo/registro correspondente. Nem todos os identificadores têm um ponto de extremidade de emissão de ALM.

**Posso usar o acesso de administrador para ler ou alterar todos os recursos do aluno?**
Não presuma isso. Cada operação tem seu próprio limite, e as concessões OAuth são separadas das funções de conta. Perfis de agente, Perfis de atividade e Instruções têm regras de identidade diferentes. Use a tabela de função por operação e teste o fluxo de trabalho exato.

**Por que sobre o trabalho enquanto o demonstrativo falha?**
Sobre o recurso de versão de relatórios. Ele não verifica a concessão de xAPI necessária para solicitações protegidas. Verifique a permissão do aplicativo e o token de função aprovado antes de testar as gravações.

**O PUT e o POST de perfil funcionam como substituição genérica e APIs de mesclagem?**
Usar o comportamento do ALM documentado: exato `application/json` executa uma mesclagem superficial de nível superior para ambos. O PUT suporta a condição necessária para criação/atualização protegida; o POST não impõe a condição ETag fornecida. Outros tipos MIME usam o comportamento de substituição bruto.

**Por que minha UUID de perfil está ausente, mas retornou 200?**
Um Perfil ausente individual pode retornar um corpo vazio bem-sucedido. Use a forma de resposta lista/documento e não analise cegamente o conteúdo vazio. O DELETE de um UUID válido ausente pode ser um 204 no-op.

**Posso adicionar inclusão à xAPI ou manter mais como cursor de sincronização?**
Nenhum recurso de inclusão de recursos relacionado à v2 é fornecido aqui. `more` é uma continuação baseada em deslocamento, não um ponto de verificação de sincronização durável. Use o fluxo de trabalho de descoberta v2 separado para recursos do ALM relacionados.

**A anulação desfaz a conclusão de um módulo ou baixa um certificado?**
Não. A anulação diz respeito ao registro de aprendizado. Um anexo ou StatementRef não é uma medalha ALM emitida automaticamente, asserção feita bake ou download de certificado. Use o fluxo de trabalho do ALM aprovado apropriado para esses resultados.

**Onde o administrador pode baixar o relatório?**
Abra **Relatórios > Relatórios do Excel > Relatório de atividades da xAPI**. Os administradores de integração também podem usar o fluxo de trabalho de relatório de FTP/Box xAPI para agendamento de downstream.

**O estado é necessário para concluir um módulo xAPI do ALM?**
Não. O estado armazena dados de aplicativo, como marcadores e respostas. O fluxo de trabalho de conclusão usa o resultado da instrução do módulo mapeado e os requisitos do curso.

**Como atualizo um documento de estado quando o PUT retorna 409?**
Use POST para o documento de estado conhecido depois de verificar sua UUID e o mapeamento de identidade. O PUT cria um novo documento e não se torna uma atualização quando um cabeçalho ETag é fornecido. Não escolha uma nova UUID apenas para evitar um conflito se pretende atualizar o estado salvo existente.

**Posso usar marcador como ID de estado ou reutilizar um UUID para cada tentativa?**
As solicitações de estado do ALM exigem uma UUID. Gere uma UUID distinta para cada documento independente e mantenha o mapeamento de atividade/agente/registro. O registro é um filtro de lista; não é uma garantia de que uma única leitura de UUID verifique essa associação.

**Um DELETE de estado sem stateId significa que nada acontecerá?**
Não. Omitir ou esvaziar stateId seleciona a exclusão da coleção para o Agente/Atividade, opcionalmente restrito pelo registro. Confirme a lista correspondente e a aprovação de exclusão explícita primeiro. Omitir o registro amplia essa coleção entre os registros.

## Recursos adicionais

- [Configuração e relatórios da xAPI do ALM](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/admin/xapi).
- [Conceitos de Perfil de Estado e de Atividade](https://xapi.com/blog/deep-dive-state-activity/), com regras de UUID/atualização de Estado específicas do ALM explicadas neste guia.
- [Manual do Desenvolvedor do ALM](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/integration/developer-manual), para o registro do aplicativo e a família separada de API v2.
- [xAPI.com](https://xapi.com/) e [Visão geral do desenvolvedor](https://xapi.com/developer-overview/).
- [Instruções 101](https://xapi.com/statements-101/).
- [Definições de atividade](https://xapi.com/deep-dive-activity/).
- [Objetos de instrução](https://xapi.com/blog/deep-dive-object/).
- [Campos de resultado](https://xapi.com/blog/deep-dive-result/).
- [Campos de contexto](https://xapi.com/blog/deep-dive-context/).
- [Design de extensão](https://xapi.com/blog/deep-dive-extensions/).
- [Metadados do anexo](https://xapi.com/blog/deep-dive-attachments/).
- [Especificação xAPI do ADL](https://github.com/adlnet/xAPI-Spec), para a especificação de dados e comunicação xAPI 1.0.3 aplicável.
- Referências de API xAPI regionais: [EUA](https://learningmanager.adobe.com/docs/primeapi/xapi/), [UE](https://learningmanagereu.adobe.com/docs/primeapi/xapi/), [APAC](https://learningmanagerapac.adobe.com/docs/primeapi/xapi/), [França](https://learningmanagerfr.adobe.com/docs/primeapi/xapi/).
