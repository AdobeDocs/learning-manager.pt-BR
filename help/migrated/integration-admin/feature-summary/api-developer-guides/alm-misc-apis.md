---
title: Adobe Learning Manager Misc APIs - Manual do desenvolvedor
description: Conecte ferramentas de pesquisa, comunicados, filtros de dados, relatórios de ajuda de tarefa e importação em massa aos seus aplicativos.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: misc
endpoint_count: 18
http_methods:
  - GET
  - POST
source-git-commit: d532865971673541bf5dc2d36bc0307bd01e1f9b
workflow-type: tm+mt
source-wordcount: '11455'
ht-degree: 3%
---

# Adobe Learning Manager Misc APIs - Manual do desenvolvedor

**URLs de solicitação regionais:** os exemplos de solicitação neste guia usam a região dos EUA. Confirme a região da sua conta e use os URLs de solicitação regionais correspondentes. Os exemplos foram testados em uma conta de região dos EUA e não foram testados separadamente nas outras regiões.

**Respostas e limites que se aplicam a cada operação deste guia**

- **Formato do erro.** Uma resposta de erro de API contém o status HTTP, um `title` em inglês e uma mensagem `source.info` com os detalhes. Um campo `code` é retornado apenas para erros “o objeto não existe”. Corresponder no status e `title`.
- **Falhas inesperadas.** Uma falha inesperada no lado do servidor retorna HTTP 400 com o título `Generic Error. Check your input.`
- **Token de acesso rejeitado.** Uma solicitação com um token de acesso inválido, expirado ou de escopo insuficiente é rejeitada pelo serviço de autorização com HTTP 401 e o título `Execution Error` antes de atingir a API.
- **Muitas solicitações.** As taxas de solicitação mostradas na referência da API são rótulos informativos. A taxa aplicada é configurada pela Adobe Learning Manager e pode variar por conta, aplicativo ou usuário. Operações que não têm uma taxa própria podem compartilhar um orçamento de solicitação para cada usuário e método HTTP. Uma solicitação acima do limite foi rejeitada com HTTP 429 e o corpo `{"message":"429 Too many requests"}`, que não segue o formato de erro acima. A resposta inclui `Retry-After` (o número de segundos de espera), `x-rate-limit` (a taxa configurada) e `x-burst` (o burst configurado). Aguarde `Retry-After` e tente novamente mais lentamente e com menor concorrência.

Importe as ferramentas de descoberta de aprendizado e de fluxo de trabalho útil para seus aplicativos com APIs diversas do Adobe Learning Manager. Ajude os alunos a encontrar o conteúdo certo com pesquisas e sugestões, mostre comunicados oportunos, crie menus de filtro, registre downloads de ajuda de tarefa e execute tarefas de importação em massa compatíveis.

Este guia explica as 18 operações de API diversas, incluindo acesso do aluno e do administrador, exemplos de solicitação, paginação, inclusões, requisitos de configuração e solução de problemas. Use a matriz de funções na seção [Referência rápida e matriz de funções](#quick-reference-and-role-matrix) para escolher o acesso de que cada tarefa precisa.

**Antes de começar:** registre seu aplicativo e obtenha um token de acesso com os escopos listados para cada operação. Atualizações de conclusão de teste, relatórios de download de ajuda de tarefa e execuções de importação em massa em uma conta de teste antes de usá-los com dados de conta ou aluno em tempo real.

[Abra a referência da API Swagger para a região da sua conta](#test-in-the-swagger-api-reference).

## Tabela de conteúdos

1. [Escopo e mapa de recursos](#scope-and-resource-map)
2. [Referência rápida e matriz de funções](#quick-reference-and-role-matrix)
3. [Dependências de configuração de administrador, autor e integração](#admin-author-and-integration-setup-dependencies)
4. [Autenticação, regiões e segurança de gravação](#authentication-regions-and-write-safety)
5. [Convenções, paginação, classificação e limites](#conventions-pagination-sorting-and-limits)
6. [Campo de recurso e referência de relacionamento](#resource-field-and-relationship-reference)
7. [Ponto de extremidade 1: GET /account](#endpoint-1)
8. [Ponto de extremidade 2: GET /go](#endpoint-2)
9. [Ponto de Extremidade 3: POST /jobAid/{jobAidId}/jobAidDownloaded](#endpoint-3)
10. [Ponto de extremidade 4: POST /learningObjects/{loId}/instâncias/{loInstanceId}/refreshCompletion](#endpoint-4)
11. [Ponto de extremidade 5: GET /announcements](#endpoint-5)
12. [Ponto de extremidade 6: GET /announcements/{id}](#endpoint-6)
13. [Ponto de extremidade 7: GET /data](#endpoint-7)
14. [Ponto de extremidade 8: GET /data/filters](#endpoint-8)
15. [Ponto de extremidade 9: GET /search](#endpoint-9)
16. [Ponto de extremidade 10: POST /search/query](#endpoint-10)
17. [Ponto de extremidade 11: GET /search/tips](#endpoint-11)
18. [Ponto de extremidade 12: GET /social/search](#endpoint-12)
19. [Ponto de extremidade 13: GET /uploadInfo](#endpoint-13)
20. [Ponto de extremidade 14: GET /uploadSignature](#endpoint-14)
21. [Ponto de extremidade 15: GET /elthor/check](#endpoint-15)
22. [Ponto de Extremidade 16: GET /bulkimport/cansync](#endpoint-16)
23. [Ponto de extremidade 17: GET /bulkimport/runStatus](#endpoint-17)
24. [Ponto de extremidade 18: POST /bulkimport/startrun](#endpoint-18)
25. [Solução de problemas de erros](#troubleshoot-errors)
26. [Observações importantes sobre o uso](#important-usage-notes)
27. [Crie fluxos de trabalho comuns](#build-common-workflows)
28. [Resolver problemas e preparar para iniciar](#resolve-issues-and-prepare-for-launch)
29. [Perguntas frequentes](#faq)
30. [Recursos adicionais](#additional-resources)

Para obter detalhes da estrutura de paginação, inclusão e resposta, consulte [Convenções, paginação, classificação e limites](#conventions-pagination-sorting-and-limits).

## Escopo e mapa de recursos

A marca **misc** agrupa operações que não pertencem a uma família de recursos. Elas abordam o contexto da conta, um auxiliar de link que não precisa de logon, pesquisa do aluno, comunicados, listas de filtros, relatórios de ajuda de tarefa, auxiliares de upload de conteúdo, verificação de aplicativo de desktop e tarefas de importação em massa do administrador. As operações não compartilham um limite de autorização; portanto, verifique a matriz de funções de cada tarefa.

| Área | Operações | Principal preocupação |
| --- | --- | --- |
| Conta e links | `GET /account`; `GET /go` | Contexto de conta para o token; um link para páginas ALM que não precisa de logon |
| Atividade de aprendizado | `POST /jobAid/{jobAidId}/jobAidDownloaded`; `POST refreshCompletion` | Registra um download de ajuda de tarefa ou atualiza o status de conclusão de um aluno |
| Comunicados | `GET /announcements`; `GET /announcements/{id}` | Comunicados atribuídos ao aluno |
| Filtrar listas | `GET /data`; `GET /data/filters` | Valores para criar seletores e menus de filtro |
| Pesquisa | `GET /search`; `POST /search/query`; `GET /search/suggestions`; `GET /social/search` | Descoberta do aluno em conteúdo de aprendizado e publicações e painéis sociais |
| Auxiliares de upload de conteúdo | `GET /uploadInfo`; `GET /uploadSignature` | Informações de atualização de conteúdo e uma assinatura para uma ferramenta de upload |
| Aplicativo de desktop | `GET /elthor/check` | Verificação de suporte de versão do aplicativo de desktop |
| Importação em massa | `GET /bulkimport/cansync`; `GET /bulkimport/runStatus`; `POST /bulkimport/startrun` | O administrador verifica, inicia a execução e status da execução |

### Terminologia importante

- **ID público**: um identificador prefixado, como course:77341 ou jobAid:12345. Use o valor exato que o ALM retorna e não adicione ou remova prefixos.
- **Objeto de aprendizado (LO)**: um curso, um learningProgram (programa de aprendizado, também chamado de caminho de aprendizado), uma certificação ou uma ajuda de tarefa.
- **Instância**: uma entrega específica de um objeto de aprendizado. Obtenha IDs de instância da documentação de APIs de conteúdo.
- **Comunicado**: uma mensagem de manchete que um administrador atribui aos alunos.
- **Filtro**: um valor que restringe uma pesquisa ou uma lista de dados. Os alunos veem apenas os valores permitidos pelas configurações da conta.
- **Resultado da pesquisa**: um objeto de aprendizado, habilidade, medalha, catálogo, quadro, publicação ou usuário que corresponde a uma pesquisa. Suas relações apontam para o recurso relacionado.
- **Projeto e execução de migração**: o projeto de importação em massa configurado para sua conta e uma importação executada dentro desse projeto.

## Referência rápida e matriz de funções

Todos os caminhos são relativos ao host regional seguido por **/primeapi/v2**. Os caminhos e os nomes de parâmetro diferenciam maiúsculas de minúsculas. “Sem suporte” significa que a operação não está listada na referência de API para essa função. Taxas são os valores de solicitações por minuto mostrados na referência da API.

| # | Operação | Contexto do aluno | Contexto do administrador | Restrição principal |
| --- | --- | --- | --- | --- |
| 1 | `GET /account` | aluno:read (15 por minuto) | administrador:read | Retorna a conta vinculada ao token |
| 2 | `GET /go` | Nenhum logon listado (15 por minuto) | Nenhum logon listado | Abre uma página do ALM; a resposta é um redirecionamento |
| 3 | `POST /jobAid/{jobAidId}/jobAidDownloaded` | aluno:read (15 por minuto) | administrador:read | Registra um download, embora o escopo seja de leitura |
| 4 | `POST /learningObjects/{loId}/instances/{loInstanceId}/refreshCompletion` | aluno:write (10 por minuto) | Sem suporte | A inscrição do próprio aluno em um curso ou instância do programa de aprendizado |
| 5 | `GET /announcements` | aluno:read (15 por minuto) | Sem suporte | Comunicados atribuídos ao aluno |
| 6 | `GET /announcements/{id}` | aluno:read (15 por minuto) | Sem suporte | Mesma regra de atribuição da lista |
| 7 | `GET /data` | aluno:read (12 por minuto) | Sem suporte | Um parâmetro de filtro por solicitação |
| 8 | `GET /data/filters` | aluno:read (15 por minuto) | Sem suporte | o tipo é obrigatório; os resultados dependem das configurações da conta |
| 9 | `GET /search` | aluno:read (10 por minuto) | Sem suporte | Parâmetros de consulta; paginação do cursor |
| 10 | `POST /search/query` | aluno:read (20 por minuto) | Sem suporte | Filtros no corpo do JSON; paginação e classificação no URL |
| 11 | `GET /search/suggestions` | aluno:read (20 por minuto) | Sem suporte | learnerHistory ou accountHistory |
| 12 | `GET /social/search` | aluno:read (15 por minuto) | Sem suporte | Um tipo social por solicitação |
| 13 | `GET /uploadInfo` | aluno:read (15 por minuto) | Sem suporte | Informações de atualização de conteúdo |
| 14 | `GET /uploadSignature` | aluno:read (15 por minuto) | Sem suporte | Requer to_sign e datetime |
| 15 | `GET /elthor/check` | Sem suporte | administrador:read | A versão deve ter quatro números separados por pontos |
| 16 | `GET /bulkimport/cansync` | Sem suporte | administrador:write | Verificar antes de copiar arquivos para sincronização |
| 17 | `GET /bulkimport/runStatus` | Sem suporte | administrador:write | Três IDs inteiras são necessárias |
| 18 | `POST /bulkimport/startrun` | Sem suporte | administrador:write | Consultar somente parâmetros; sem corpo de solicitação |

### Regras de autorização não óbvias

- As operações de verificação e status de importação em massa (`GET /bulkimport/cansync` e `GET /bulkimport/runStatus`) exigem admin:write, não admin:read. Dê-os apenas a aplicativos que já executam importações.
- O relatório de download de ajuda de tarefa é um POST que usa escopos de leitura (aluno:read ou administrador:read). Ligue apenas quando o download realmente acontecer.
- A conclusão da atualização requer aluno:write. Um token com apenas o aluno :read não pode chamá-lo.
- As consultas de pesquisa usam POST, mas somente dados lidos, portanto `POST /search/query` requer aluno:read, não um escopo de gravação.
- Pesquisa, comunicados, dados e pesquisa social são listados somente para o contexto do aluno. Um token de administrador não as transforma em listas de administradores.
- `GET /account` retorna somente a conta à qual seu token pertence. O documento de identidade não é aceito.

## Dependências de configuração de administrador, autor e integração

### Lista de verificação de configuração

1. Registre a integração somente com os escopos listados para cada operação. Mantenha os tokens de administrador em um back-end confiável.
2. Confirme a conta regional para a qual seu aplicativo liga (EUA, UE ou APAC) e use esse host regional para cada solicitação.
3. Peça a um administrador para confirmar as configurações da conta na seção [Mapa de dependências de Configuração para API](#configuration-to-api-dependency-map) que afetam os recursos que seu aplicativo mostra.
4. Peça a um autor para publicar o conteúdo de aprendizado que os alunos devem encontrar. O conteúdo oculto ou não publicado não aparece nos resultados do aluno.
5. Teste os tokens do aluno e do administrador separadamente, com uma conta de teste do aluno e uma conta de teste do administrador.

### Mapa de dependências de configuração para API

| Proprietário e configuração | Impacto da API | Regra de integração |
| --- | --- | --- |
| Administrador: atribuição de comunicado e datas ao vivo | Os alunos veem apenas os comunicados atribuídos que estão ativos | Uma lista de anúncios vazia é um resultado válido |
| Administrador: visibilidade da etiqueta do catálogo para alunos | catalogLabel resulta em `GET /data/filters` | Se os alunos não puderem ver os rótulos do catálogo, a lista de filtros estará vazia |
| Administrador: configuração de locais estruturados | StructuredLocations resulta em `GET /data/filters` e filtros de local na pesquisa | Sem essa configuração, a solicitação retorna um erro 400 |
| Administrador: recursos de recomendação | recommendationCriteria resulta em `GET /data` | Produto, função e critérios de nível precisam que o recurso correspondente esteja habilitado |
| Administrador: aprendizado social e associação ao painel | Resultados de `GET /social/search` | Os alunos veem apenas os painéis e as publicações que podem acessar |
| Administrador: visibilidade do aluno e grupos de usuários | Resultados de pesquisa, sugestão e comunicado | Os resultados seguem as regras de visibilidade, portanto a pesquisa não é uma ferramenta de exportação |
| Autor: publicação de conteúdo e configurações de instância | Resultados da pesquisa, downloads de ajuda de tarefa e atualização de conclusão | O conteúdo deve ser publicado e a instância deve estar ativa para o aluno |
| Administrador: política de registro e conclusão | Resultados da atualização de conclusão | O aluno deve estar inscrito e o item deve atender às regras de conclusão |
| Administrador: projetos de migração | Operações de importação em massa | O projeto deve existir e estar pronto. Fornecer migrationProjectId quando sua conta tiver mais de um projeto |
| Proprietário da versão do aplicativo de desktop | `GET /elthor/check` | Usar a string de versão da compilação que o aluno instalou |

### Pré-requisitos de conteúdo, inscrição e importação

- Antes de uma atualização concluída, confirme se o aluno está inscrito na instância, se a instância é atual e se o autor publicou o curso ou programa de aprendizado.
- Antes de relatar um download de ajuda de tarefa, confirme se a ajuda de tarefa foi publicada e está disponível para o aluno.
- Antes de iniciar uma execução de importação em massa, confirme o projeto de migração e qualquer catálogo de destino com seu administrador. Execute a operação de verificação primeiro.

### Interface versus limites de API

A interface do administrador e a interface do autor gerenciam comunicados, configurações de conta, publicação de conteúdo, políticas de inscrição e projetos de migração. As APIs diversas leem dados ou acionam os fluxos de trabalho compatíveis neste guia. Eles não criam comunicados, não alteram as configurações da conta, não publicam conteúdo nem criam projetos de migração.

## Autenticação, regiões e segurança de gravação

A maioria das operações usa tokens do portador OAuth com aluno:read, aluno:write, administrador:read ou administrador:write, conforme mostrado para cada ponto de extremidade. `GET /go` não requer um token. O seletor de funções na referência da API altera as operações exibidas. Isso não altera as permissões do seu token.

### Teste na referência da API do Swagger

| Região Conta | Referência da API do Swagger | Host da API |
| --- | --- | --- |
| EUA | [Referência à API do Swagger dos EUA](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| UE | [Referência à API do EU Swagger](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [Referência da API do Swagger APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| França | [Referência da API France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

Use a referência para a região que hospeda sua conta e use o mesmo host regional para solicitações de autorização e API. Se você não tiver certeza de qual região sua conta usa, pergunte ao seu administrador.

1. Em **Selecionar função**, escolha **Aluno** ou **Administrador** para a operação que deseja testar. Selecione **Autorizar** e entre com a conta de teste correspondente.
2. Expanda o grupo **diversos** e abra a operação. Insira o caminho e os valores de consulta necessários. Para `POST /search/query`, cole o corpo de amostra do [Ponto de extremidade 10](#endpoint-10) depois de substituir os valores de amostra.
3. Selecione **Experimente!** para enviar a solicitação. Na mesma página, verifique a **URL de Solicitação**, o valor de **Curl** e o status e o corpo da resposta. Confirme se o URL de solicitação usa o host regional da sua conta.
4. Remova tokens de acesso e dados pessoais do URL de solicitação, o valor Curl e a resposta antes de compartilhá-los.

**Importante:** use uma conta de teste para execuções de importação em massa, atualizações de conclusão e relatórios de ajuda de trabalho. **Experimente!** envia uma solicitação real.

### Cabeçalhos

```http
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Para `POST /search/query`, envie também:

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

POST nem sempre significa um corpo de solicitação. `POST /jobAid/{jobAidId}/jobAidDownloaded`, `POST refreshCompletion` e `POST /bulkimport/startrun` usam somente os valores de caminho ou consulta.

### Privacidade e menos privilégio

- Chame as operações do aluno com o próprio token de cada aluno. Não compartilhe um token de aluno entre vários alunos.
- Imponha a autorização em seu back-end antes de encaminhar uma solicitação. Não aceite uma ID de usuário do navegador e envie-a com um token de administrador.
- O texto da pesquisa e os resultados da pesquisa podem incluir informações pessoais ou sigilosas. Limitar o log do texto da consulta e do conteúdo do resultado.
- O status da importação em massa pode incluir links para arquivos com erros. Trate esses links como confidenciais e não os publique em canais compartilhados.
- Não publique tokens de acesso, segredos de cliente ou corpos de resposta de administrador completos.

### Tratamento seguro das alterações

- Atualizações de conclusão, relatórios de download de ajuda de tarefa e importação em massa iniciam registros de alteração ou iniciam o processamento. Registre a hora da solicitação, as IDs enviadas e o resultado no aplicativo.
- A referência de API não descreve uma chave de prevenção de duplicação para essas operações. Após um tempo limite, verifique o resultado no ALM antes de enviar a solicitação novamente.
- O início de uma importação em massa inicia uma execução. Verifique `GET /bulkimport/cansync` e `GET /bulkimport/runStatus` antes de iniciar outra execução.
- Uma resposta HTTP 400 significa que a solicitação precisa de correção. Corrija a solicitação antes de enviá-la novamente.

## Convenções, paginação, classificação e limites

### Identificadores e estrutura de resposta

- Usar IDs exatamente como retornado. As IDs públicas têm um prefixo, como curso:, programa de aprendizado:, certificação: ou ajuda de tarefa:.
- Codifique o caminho e os valores de consulta. Colchetes em nomes como [limite] podem ser enviados como %5B e %5D.
- Exemplos usam o host dos EUA, learningmanager.adobe.com. Substituí-lo pelo host regional da sua conta em cada solicitação.
- A maioria das respostas usa o formato JSON:API, com um objeto de dados ou uma matriz de dados. Cada recurso tem uma ID e um tipo. Atributos e relacionamentos aparecem onde o recurso os inclui. Algumas operações retornam outros formatos, conforme observado em cada seção.
- Os recursos relacionados aparecem em uma matriz incluída somente quando você os solicita com o parâmetro include.

```json
{
  "data": {
    "id": "course:77341",
    "type": "searchResult",
    "attributes": {
      "modelType": "learningObject",
      "modelSubType": "course",
      "name": "Example course name"
    },
    "relationships": {
      "model": {
        "data": {"id": "course:77341", "type": "learningObject"}
      }
    }
  }
}
```

Os valores acima são exemplos. As IDs e os nomes em sua conta de teste serão diferentes.

- Os atributos descrevem o recurso em si, como um nome ou uma data. As relações são vinculadas a outro recurso por tipo e ID.
- Uma relação ausente não prova que o objeto relacionado não existe. Isso pode significar que o relacionamento não está visível para sua função ou não foi solicitado.

### Paginação

| Operação | Estilo de paginação | Parâmetros | Como obter a próxima página |
| --- | --- | --- | --- |
| `GET /announcements` | Deslocamento | página[deslocamento] (padrão 0); página[limite] (padrão 10) | Adicione o [limite] da página[deslocamento]. Por exemplo, deslocamento 0, depois 10, depois 20 |
| `GET /search`, `POST /search/query`, `GET /social/search` | Cursor | page[cursor]; page[limit] (padrão 10) | Enviar o valor da página[cursor] do próximo link na resposta |
| `GET /search/suggestions` | Somente limite | limit (padrão 10) | Não paginado; altere o limite |
| Outras operações | Não paginado | Nenhum | Não se aplica |

Os cursores movem você por um conjunto de resultados. Não armazene um cursor como ponto de verificação de longo prazo para sincronização. Os resultados podem ser alterados entre as chamadas, e não há garantia de que os cursores sejam duráveis.

Cada objeto de links de resposta contém self e, quando outra página pode existir, next. Uma página inteira pode retornar um próximo link mesmo quando não houver resultados. Pare quando a resposta não tiver próximo link ou a lista de dados estiver vazia.

### Limites de página

- O tamanho padrão da página é 10.
- A referência da API indica um máximo de 10 para comunicados, pesquisa e pesquisa social.
- A referência da API indica um máximo de 10 para sugestões de accountHistory e 200 para sugestões de learnerHistory.
- Mantenha o [limite] da página em 10 ou menos no seu aplicativo para essas operações.

### Inclui

- Com suporte: `GET /search`, `POST /search/query` e `GET /social/search`.
- Sem suporte: todas as outras operações Misc, que não têm parâmetro include na referência da API.
- Iniciar todas as chamadas sem incluir. Em seguida, adicione uma inclusão de cada vez e verifique cada adição.
- Valores de inclusão múltiplos separados com vírgulas.

### Classificação

- Comunicados: `liveDate` (crescente) ou `-liveDate` (decrescente, o padrão). A referência da API lista apenas esses dois valores.
- Pesquisa (GET e POST): relevância (padrão), nome, -nome, -data, classificação, -avaliação, efetividade, data de criação e -data de criação.
- Pesquisa social: somente relevância.

### Limites de taxa

- Cada seção de operação mostra o valor de solicitações por minuto da referência da API. Esses valores são rótulos informativos, não os limites impostos, que podem diferir por conta, aplicativo ou usuário (consulte a nota sobre limites de solicitação na parte superior deste guia).
- Se você exceder o limite imposto, o serviço retornará HTTP 429 com corpo `{"message":"429 Too many requests"}` e cabeçalhos `Retry-After`, `x-rate-limit` e `x-burst`. Aguarde `Retry-After` e tente novamente mais lentamente.

## Campo de recurso e referência de relacionamento

### Resultado da pesquisa (digite searchResult)

| Nome | Gênero | Notas |
| --- | --- | --- |
| id de catálogo padrão | Identificador de recursos | ID pública do recurso correspondente. Usar o valor como retornado |
| attributes.modelType | Atributo | Tipo do recurso correspondente. Para cursos, programas de aprendizado, certificações e ajudas de tarefa, o valor é learningObject. Outros resultados usam seu próprio tipo, como catálogo, habilidade, medalha, quadro, publicação ou usuário |
| attributes.modelSubType | Atributo | Para um objeto de aprendizado, o tipo específico: curso, programa de aprendizado, certificação ou ajuda de tarefa. Para outros tipos de resultado, tem o mesmo valor que modelType |
| attributes.name | Atributo | Nome para exibição |
| attributes.description | Atributo | Texto de descrição, quando fornecido |
| attributes.state | Atributo | Valor do estado que o ALM fornece para o recurso |
| attributes.skillType | Atributo | Tipo de habilidade do resultado da pesquisa |
| attributes.completionDeadline | Atributo | Prazo de conclusão da inscrição do aluno, se houver |
| attributes.progressPercent | Atributo | Porcentagem de progresso da inscrição do aluno, se houver |
| attributes.imageUrl | Atributo | URL de miniatura do modelo de pesquisa, se houver |
| attributes.actionUrl | Atributo | Link de ação para o modelo de pesquisa, se houver |
| attributes.effectivenessIndex | Atributo | Índice de eficácia de um objeto de aprendizado, quando disponível |
| attributes.retireOn | Atributo | Data em que o objeto de aprendizado foi desativado, quando definido, no formato ISO 8601 |
| attributes.snippets | Atributo incorporado | Corresponder fragmentos de texto quando o destaque está ativado |
| attributes.email | Atributo | Endereço de email do usuário. A referência da API não indica quais contextos a retornam |
| relationship.model | Relacionamento | Recurso vinculado. Seu tipo segue modelType, por exemplo learningObject de um curso. Esta é a única relação de um resultado de pesquisa, e cada caminho de inclusão deve começar com o modelo |

Quando o serviço retorna contagens, o metaobjeto de nível superior inclui formalCount e informalCount.

### Dados (dados de tipo)

- **id**: um identificador para esta resposta de dados. A referência de API não descreve como ela é compilada, portanto, use-a como retornada.
- **attributes.names**: uma lista de valores de texto para este conjunto de dados. A referência de API não descreve a ordem, portanto, não confie na ordem das listas de habilidades ou tags.

### Filtro de dados (tipo dataFilter)

- **id**: um identificador para esta resposta de filtro.
- **attributes.filters**: uma lista de objetos de filtro. Cada filtro tem uma ID e um nome. Os filtros de etiqueta de catálogo retornam um único valor de texto em valor. Os filtros de localização estruturada retornam uma lista de objetos de localização no valor.
- O filtro de locais estruturados usa a id locationId. Na pesquisa, envie-a como filter.lo.locationId com um caminho de local no formato país, país|estado ou país|estado|cidade. No URL, codifique o Caractere | como %7C.

### Outros tipos de resposta

- **Os comunicados** usam o nome do tipo adminAnnouncement na referência da API. A referência não lista nomes de atributo de comunicado nesta exibição, portanto, mapeie campos de uma resposta em sua conta de teste.
- **A conta** usa o tipo de conta. A ID de dados é a ID da sua conta. A referência não lista nomes de atributo de conta nesta exibição.
- **As sugestões de pesquisa** usam o tipo searchSuggestion. A referência não lista seus nomes de atributo nesta exibição.
- As respostas de **Informações de carregamento** podem ser um objeto vazio ou detalhes de carregamento. A referência não define os campos, portanto, não codifique-os.
- As respostas de **Carregar assinatura** incluem um campo de assinatura de nível superior que contém o valor da assinatura.

### Recursos incluídos

- Os recursos incluídos aparecem somente quando você os solicita com inclusão. Cada item incluído tem um tipo e uma ID.
- Vincule um item incluído a um relacionamento por tipo e ID. Não coincidir com a posição na matriz.

## Ponto de Extremidade 1

**GET /conta**

**Finalidade.** Retorna a conta vinculada ao seu token de acesso, incluindo o recurso da conta e sua ID. Use-o para confirmar a qual conta e região seu token pertence antes de chamar outras operações.

**Acesso.** Contexto do aluno: aluno:read. Contexto de administrador: admin:read.

**Taxa.** Contexto do aluno: 15 solicitações por minuto. Contexto de administração: nenhum listado.

**Incluir.** Não suportado.

**Parâmetros.** Nenhum parâmetro de consulta.

**Exemplo de solicitação.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/account HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Substitua o host pelo host regional da sua conta.

**Resposta.**

```json
{
  "data": {
    "id": "<your-account-id>",
    "type": "account",
    "attributes": {}
  }
}
```

A referência de API não lista nomes de atributo de conta nesta exibição. Leia os campos da resposta do teste.

**Solucionar problemas desta operação.**

1. **401 Não Autorizado** (Proprietário: Desenvolvedor, depois Administrador de Integração): confirme se o token é atual e se foi emitido para o mesmo host regional que a sua solicitação. Confirme se o aplicativo tem aluno:read para chamadas de aluno ou administrador:read para chamadas de administrador. Peça ao administrador de integração para verificar as permissões concedidas ao aplicativo. Um autor não pode substituir essas permissões.
2. **Solicitação Incorreta 400** (Proprietário: Desenvolvedor): remova quaisquer parâmetros de consulta que a referência da API não liste para esta operação.
3. **Conta incorreta retornada** (Proprietário: Desenvolvedor): confirme a região e a conta do token e use o host regional que corresponde à sua conta.

## Ponto de Extremidade 2

**GET /go**

**Finalidade.** Abre uma página do ALM a partir de um link. Use-o em e-mails, notificações ou botões em seu aplicativo para enviar os alunos a um curso, programa de aprendizado, certificação, ajuda de tarefa ou página do aluno. A resposta é um redirecionamento para a página solicitada, não para JSON.

**Acesso.** Esta operação é aberta em um navegador por um aluno conectado. Ele usa a sessão do navegador ALM do aluno, não um token de acesso OAuth e não usa escopos de API. A referência da API não lista nenhum logon para o contexto do aluno ou do administrador.

**Taxa.** A referência da API mostra 15 solicitações por minuto. Trate isso como um rótulo informativo.

**Incluir.** Não aplicável.

**Parâmetros.**

| Nome | Obrigatório | Tipo | Padrão | Descrição |
| --- | --- | --- | --- | --- |
| objectType | Não | cadeia de caracteres | curso | Tipo de objeto, como curso, certificação, ajuda de tarefa ou programa de aprendizado |
| objectId | Não | cadeia de caracteres | Nenhum | ID do objeto nomeado por objectType. Usar a ID que o ALM retorna para esse objeto |
| deepLink | Não | booleano | Nenhum | Válido apenas para certificações. Quando verdadeiro, abre a versão de certificação que se aplica ao aluno. A referência da API não descreve totalmente outros valores |
| resumeContent | Não | booleano | falso | Continua o objeto de aprendizado. Requer objectType e objectId |
| showEnrollmentPage | Não | booleano | Nenhum | Mostra a página de inscrição do objeto. Requer objectType. objectId é opcional |
| showLearnerCatalog | Não | booleano | Nenhum | Mostra o catálogo do aluno. objectType é opcional |
| showLearnerBadges | Não | booleano | Nenhum | Mostra a página de medalhas do aluno |
| showLearnerGamification | Não | booleano | Nenhum | Mostra a página de gamificação do aluno |
| showLearnerSkills | Não | booleano | Nenhum | Mostra a página de habilidades do aluno |
| showLearnerNotifications | Não | booleano | Nenhum | Mostra a página de notificações do aluno |
| showLearnerPage | Não | booleano | Nenhum | Mostra a página do aluno |

**Solicitar exemplos.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/go?objectType=course&objectId=<course-id>&resumeContent=true HTTP/1.1
Host: learningmanager.adobe.com
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/go?showLearnerGamification=true HTTP/1.1
Host: learningmanager.adobe.com
```

**Resposta.** A operação responde com um redirecionamento HTTP 302 para a página solicitada. Ele não retorna JSON. Uma solicitação com parâmetros que não podem ser combinados retorna HTTP 400. Abra a solicitação em um navegador que tenha uma sessão de aluno conectada para testá-la, usando uma conta de aluno de teste.

**Solucionar problemas desta operação.**

1. **A página solicita o logon** (Proprietário: Aluno): o aluno faz logon na conta ALM dessa região. Se o link abrir em um host regional diferente, use o host para a conta do aluno (Proprietário: Desenvolvedor).
2. **O objeto errado é aberto** (Proprietário: Desenvolvedor): verifique objectType e objectId e use o ALM de ID retornado para esse objeto.
3. **Uma certificação abre uma versão inesperada** (Proprietário: Autor): confirme as versões de certificação em sua conta de teste e teste deepLink com um aluno de teste.
4. **400 Solicitação Incorreta** (Proprietário: Desenvolvedor): remova os parâmetros conflitantes, como resumeContent sem objectId.
5. **401 aparece** mesmo que nenhum logon esteja listado (Proprietário: Desenvolvedor): remova qualquer cabeçalho de Autorização inesperado e tente novamente. Se o erro persistir, entre em contato com a equipe de suporte do ALM.

## Ponto de Extremidade 3

**POST /jobAid/{jobAidId}/jobAidDownloaded**

**Finalidade.** Registra um relatório de download para uma ajuda de tarefa. Chame-o quando um aluno ou administrador baixar a ajuda de tarefa para que o download apareça no relatório de ajuda de tarefa.

**Acesso.** Contexto do aluno: aluno:read. Contexto de administrador: admin:read. Esta operação registra a atividade, mas usa um escopo de leitura na referência da API.

**Taxa.** Contexto do aluno: 15 solicitações por minuto. Contexto de administração: nenhum listado.

**Incluir.** Não aplicável.

**Parâmetros.**

| Nome | Em | Obrigatório | Tipo | Descrição |
| --- | --- | --- | --- | --- |
| jobAidId | Caminho | Sim | cadeia de caracteres | ID público da ajuda de tarefa, incluindo o prefixo jobAid, como jobAid:12345 |

**Corpo da solicitação.** Nenhum. Esta operação usa somente o caminho.

**Exemplo de solicitação.**

```http
POST https://learningmanager.adobe.com/primeapi/v2/jobAid/jobAid:<job-aid-id>/jobAidDownloaded HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Resposta.** A referência de API descreve uma resposta bem-sucedida com um objeto vazio. Tratar HTTP 200 como sucesso.

**Confirme o resultado.** Peça ao administrador para verificar o relatório de ajuda de tarefa em sua conta de teste. O novo download deve aparecer após a chamada.

**Solucionar problemas desta operação.**

1. **400 Solicitação incorreta ou ID rejeitada** (Proprietário: Desenvolvedor): envie a ID pública com o prefixo jobAid. Um valor sem o prefixo pode falhar.
2. **O aluno não pode acessar a ajuda de trabalho** (Proprietário: Autor, depois Administrador): confirme se a ajuda de trabalho foi publicada e atribuída ao público do aluno.
3. **O relatório não mostra o download** (Proprietário: Administrador): confirme se a chamada retornou êxito e se o download de teste ocorreu após a chamada.
4. **401 Não Autorizado** (Proprietário: Desenvolvedor, depois Administrador de Integração): siga as etapas de token e permissão no [Ponto de extremidade 1](#endpoint-1).

## Ponto de Extremidade 4

**POST /learningObjects/{loId}/instâncias/{loInstanceId}/refreshCompletion**

**Finalidade.** Reverte a conclusão do aluno conectado para um curso adaptável ou uma instância do programa de aprendizado adaptável. Ele limpa o resultado de conclusão e aprovação dessa instância, que é uma alteração no registro do aluno e não uma atualização somente leitura. Para um curso, ele também retorna as inscrições do módulo inativo do aluno a um estado ativo ou em espera, envia uma notificação de progresso e aciona a reversão de qualquer conclusão alternativa que dependa dele. Use-o somente quando seu aplicativo pretender redefinir a conclusão.

**Acesso.** Contexto do aluno: aluno:write. Contexto de administrador: sem suporte.

**Taxa.** 10 solicitações por minuto.

**Incluir.** Não aplicável.

**Parâmetros.**

| Nome | Em | Obrigatório | Tipo | Descrição |
| --- | --- | --- | --- | --- |
| loID | Caminho | Sim | cadeia de caracteres | ID público do curso ou programa de aprendizado, como curso:77341 ou programa de aprendizado:9102 |
| loInstanceId | Caminho | Sim | cadeia de caracteres | ID pública de uma instância desse curso ou programa de aprendizado. Obtê-lo da documentação de APIs de conteúdo |

**Regras.** loId e loInstanceId devem ser do mesmo tipo. Somente cursos adaptáveis e programas de aprendizado adaptáveis são compatíveis. Um curso ou programa de aprendizado que não é adaptativo é rejeitado com HTTP 400 e o título `An internal error occurred`.

**Corpo da solicitação.** Nenhum. Esta operação usa somente o caminho.

**Exemplo de solicitação.**

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:<course-id>/instances/<instance-id>/refreshCompletion HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <learner-access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Resposta.** A referência de API descreve uma resposta 200 OK com um corpo vazio em caso de sucesso.

**Erros listados na referência de API.** Todos retornam 400: ERROR_NOT_ENROLLED, ERROR_NOT_COMPLETED, ERROR_NOT_ELIGIBLE_FOR_ROLLBACK, ERROR_NOT_FOUND e ERROR_BAD_REQUEST. Esses nomes vêm da referência da API. Na resposta, uma solicitação rejeitada pode aparecer com o título `An internal error occurred`, portanto, corresponda ao status HTTP e às `title` e `source.info` recebidas, não ao nome em maiúsculas.

**Confirme o resultado.** Após a chamada, verifique o status de conclusão do aluno do curso ou programa de aprendizado em sua conta de teste.

**Solucionar problemas desta operação.**

1. **ERROR_NOT_ENROLLED** (Proprietário: Administrador): confirme se o aluno está inscrito nesta instância. Essa operação não inscreve o aluno.
2. **ERROR_NOT_COMPLETED** (Proprietário: Autor): confirme os requisitos de conclusão do curso ou programa de aprendizado e confirme se o aluno os atendeu antes de ligar novamente.
3. **ERROR_NOT_ELIGIBLE_FOR_ROLLBACK** (Proprietário: Administrador ou Autor): a política de instância não permite esta atualização. Não tente forçá-lo. Peça ao proprietário para confirmar a política.
4. **ERROR_NOT_FOUND** (Proprietário: Desenvolvedor, Autor): verifique as duas IDs, confirme se a instância pertence ao curso ou programa de aprendizado e confirme se a instância está ativa.
5. **ERROR_BAD_REQUEST** (Proprietário: Desenvolvedor): confirme se loId e loInstanceId são do mesmo tipo e se o objeto é um curso adaptável ou um programa de aprendizado adaptável.
6. **401 Não autorizado com um token de aluno** (Proprietário: Administrador de Integração): confirme se o aplicativo tem aluno:write. Um token com apenas o aluno :read não pode chamar esta operação.
7. **Muitas Solicitações** do  (Proprietário: Desenvolvedor): aguarde antes de tentar novamente. O limite é de 10 solicitações por minuto.

## Ponto de Extremidade 5

**GET /announcements**

**Finalidade.** Lista os comunicados de manchete atribuídos ao aluno para que seu aplicativo possa mostrar as mensagens atuais.

**Acesso.** Contexto do aluno: aluno:read. Contexto de administrador: sem suporte.

**Taxa.** 15 solicitações por minuto.

**Incluir.** Não suportado.

**Parâmetros.**

| Nome | Obrigatório | Tipo | Padrão | Valores permitidos | Descrição |
| --- | --- | --- | --- | --- | --- |
| página[deslocamento] | Não | número inteiro | 0 | Número inteiro, 0 ou maior | Posição do primeiro registro a ser retornado |
| página[limite] | Não | número inteiro | 10 | Até 10 | Número de registros por página |
| classificar | Não | cadeia de caracteres | -liveDate | liveDate, -liveDate | Classifique por data em tempo real. liveDate é crescente e -liveDate é decrescente |

**Exemplo de solicitação.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/announcements?page[offset]=0&page[limit]=10&sort=-liveDate HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Resposta.** O array de dados contém recursos de anúncio. A referência de API não lista nomes de atributo de comunicado nesta exibição, portanto, mapeie os campos da resposta do teste.

**Paginação.** Percorra os resultados adicionando o limite de páginas ao deslocamento. Por exemplo, solicite o deslocamento 0 com limite 10, depois o deslocamento 10 com limite 10.

**Solucionar problemas desta operação.**

1. **A lista está vazia** (Proprietário: Administrador): confirme se o comunicado está atribuído a um grupo ao qual o aluno pertence e se sua data ao vivo já passou.
2. **Solicitação 400 Incorreta para o [limite]** da página (Proprietário: Desenvolvedor): use 10 ou menos.
3. **Solicitação Incorreta 400 para classificação** (Proprietário: Desenvolvedor): use somente liveDate ou -liveDate, os valores que a referência da API lista.
4. **Os comunicados se repetem nas páginas** (Proprietário: Desenvolvedor): confirme se o deslocamento aumenta de acordo com o limite de páginas a cada vez.

## Ponto de Extremidade 6

**GET /announcements/{id}**

**Finalidade.** Retorna um comunicado atribuído ao aluno. Use-a para obter uma exibição detalhada depois que o aluno selecionar um item na lista.

**Acesso.** Contexto do aluno: aluno:read. Contexto de administrador: sem suporte.

**Taxa.** 15 solicitações por minuto.

**Incluir.** Não suportado.

**Parâmetros.**

| Nome | Em | Obrigatório | Tipo | Descrição |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | cadeia de caracteres | ID do comunicado, tirada da resposta da lista. O comunicado deve ser atribuído ao aluno |

**Exemplo de solicitação.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/announcements/<announcement-id> HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Resposta.** O objeto de dados contém um recurso de comunicado. A referência de API não lista nomes de atributo de comunicado nesta exibição.

**Solucionar problemas desta operação.**

1. **Solicitação Incorreta 400 com o código OBJECT_DOESNT_EXIST** (Proprietário: Desenvolvedor, depois Administrador): confirme se a ID veio da lista para o mesmo aluno e região. Peça ao administrador para confirmar se o comunicado existe e se está atribuído ao grupo do aluno.
2. **Solicitação Incorreta 400 sem um código** (Proprietário: Desenvolvedor): verifique o caminho. Não adicione parâmetros de consulta que a referência da API não listar.
3. **401 Não Autorizado** (Proprietário: Desenvolvedor, depois Administrador de Integração): siga as etapas de token e permissão no [Ponto de extremidade 1](#endpoint-1).

## Ponto de Extremidade 7

**GET /dados**

**Finalidade.** Retorna uma lista de valores para um filtro ou seletor, como nomes de habilidades, nomes de tags, nomes de cidades ou critérios de recomendação. Cada solicitação retorna uma lista.

**Acesso.** Contexto do aluno: aluno:read. Contexto de administrador: sem suporte.

**Taxa.** 12 solicitações por minuto.

**Incluir.** Não suportado.

**Parâmetros.**

| Nome | Obrigatório | Tipo | Padrão | Valores permitidos | Descrição |
| --- | --- | --- | --- | --- | --- |
| filter.skillName | Não | booleano | Nenhum | verdadeiro ou falso | Retorna nomes de habilidades. A referência da API limita esta lista a 100 nomes de habilidade |
| filter.enrolled.skillName | Não | booleano | Nenhum | verdadeiro ou falso | Retorna os nomes das habilidades nos quais o aluno está inscrito. A referência da API limita esta lista a 100 nomes de habilidade |
| filter.tagName | Não | booleano | Nenhum | verdadeiro ou falso | Retorna nomes de tag |
| filter.cityName | Não | booleano | Nenhum | verdadeiro ou falso | Retorna nomes de cidades |
| filter.recommendationCriteria | Não | cadeia de caracteres | Nenhum | produto, função, nível | Retorna os nomes dos critérios de recomendação para o tipo escolhido |
| filter.showAllrecommendationCriteria | Não | booleano | falso | verdadeiro ou falso | Mostra todos os critérios de recomendação, independentemente da visibilidade do aluno. Use-o somente com filter.recommendationCriteria |

**Regras.**

- Enviar exatamente um seletor por solicitação. Para um seletor Booleano, defina-o como `true` e omita os outros parâmetros do seletor em vez de defini-los como `false`. `filter.showAllRecommendationCriteria` é uma opção para `filter.recommendationCriteria`, não um segundo seletor.
- Um filtro Booleano selecionado combinado com outro seletor pode retornar HTTP 400 “Filtro incorreto”, incluindo um segundo seletor Booleano definido como `false`. Não presuma que cada par de parâmetros foi rejeitado: `filter.tagName=false&filter.cityName=false` pode retornar HTTP 200 com uma lista `names` vazia.
- Para um único seletor Booleano, use `true` para obter sua lista; `false` pode retornar uma lista vazia. Uma solicitação sem qualquer sequência de caracteres de consulta pode retornar HTTP 400 com “Erro Genérico. Verifique sua entrada.”. Uma consulta não vazia não relacionada pode retornar HTTP 200 com uma lista vazia; portanto, nem uma resposta vazia nem HTTP 200 estabelecem que um seletor com suporte foi usado.
- filter.showAllrecommendationCriteria não tem efeito quando você envia outros filtros.

**Exemplo de solicitação.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/data?filter.tagName=true HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Resposta.**

```json
{
  "data": {
    "id": "<identifier-for-this-query>",
    "type": "data",
    "attributes": {
      "names": ["Example tag one", "Example tag two"]
    }
  }
}
```

**Solucionar problemas desta operação.**

1. **400 Solicitação Incorreta com “Filtro incorreto”** (Proprietário: Desenvolvedor): remova todos os outros parâmetros de seletor, incluindo os seletores Booleanos definidos como `false`. Envie um seletor com suporte, como `filter.tagName=true`, e verifique a URL de Solicitação exata antes de tentar novamente.
2. **400 com “Erro Genérico. Verifique sua opinião.” em uma solicitação livre de consulta** (Proprietário: Desenvolvedor): verifique se a URL de solicitação não tem cadeia de caracteres de consulta. Adicione um seletor compatível e envie-o sozinho. Não generalize esta falha para todas as consultas não vazias não reconhecidas; elas podem retornar uma resposta HTTP 200 vazia. Nenhuma alteração de configuração do administrador ou autor é uma correção para um seletor ausente.
3. **Solicitação Incorreta 400 para recommendationCriteria** (Proprietário: Admin): confirme se os recursos de recomendação estão habilitados para a conta e se o tipo de critério solicitado está ativado.
4. **Solicitação Incorreta 400 para o nível** (Proprietário: Administrador): confirme se os critérios de nível estão habilitados para a conta.
5. **Nomes vazios** (Proprietário: Desenvolvedor, depois Administrador): confirme se um seletor com suporte está presente e se seu valor Booleano é `true` onde aplicável. Em seguida, peça ao administrador para confirmar se a conta tem dados para esse seletor, como habilidades ou tags publicadas.
6. **Os nomes de habilidades esperados estão ausentes** (Proprietário: Autor): confirme se as habilidades estão anexadas ao conteúdo de aprendizado publicado que o aluno pode ver.

## Ponto de Extremidade 8

**GET/dados/filtros**

**Finalidade.** Retorna valores de filtro para etiquetas de catálogo ou locais estruturados. Use os valores para criar menus de filtro para pesquisa.

**Acesso.** Contexto do aluno: aluno:read. Contexto de administrador: sem suporte.

**Taxa.** 15 solicitações por minuto.

**Incluir.** Não suportado.

**Parâmetros.**

| Nome | Obrigatório | Tipo | Valores permitidos | Descrição |
| --- | --- | --- | --- | --- |
| type | Sim | cadeia de caracteres | catalogLabel, structureLocations | O tipo de filtro a ser retornado |
| localidade | Não | cadeia de caracteres | Um código de localidade ao qual sua conta oferece suporte | Idioma para nomes de locais estruturados. Se você omiti-lo, a localidade padrão será usada. Isso não altera os resultados da etiqueta do catálogo |

**Regras.**

- catalogLabel retorna os rótulos que os alunos podem ver. Se a conta não permitir que os alunos vejam etiquetas de catálogo, a lista de filtros estará vazia.
- StructuredLocations requer a configuração de locais estruturados para a conta. Sem ela, a solicitação retorna um erro 400.

**Exemplo de solicitação.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/data/filters?type=structuredLocations&locale=<locale-code> HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Resposta.**

```json
{
  "data": {
    "id": "<identifier-for-this-response>",
    "type": "dataFilter",
    "attributes": {
      "filters": [
        {
          "id": "locationId",
          "name": "Locations",
          "value": [
            {
              "id": "<location-id>",
              "countryId": "<country-id>",
              "countryStateId": "<country-state-id>",
              "countryStateCityId": "<country-state-city-id>",
              "country": "<country-name>",
              "state": "<state-name>",
              "city": "<city-name>"
            }
          ]
        }
      ]
    }
  }
}
```

Os filtros de etiqueta de catálogo retornam um único valor de texto em valor. Os filtros de localização estruturada retornam uma lista de objetos de localização no valor. Para locais estruturados, a ID do filtro é locationId. Use-o na pesquisa como filter.lo.locationId. Os campos countryId, countryStateId e countryStateCityId permanecem os mesmos em todos os locais. Os campos de país, estado e cidade usam o código do idioma solicitado ou o código do idioma padrão se você omitir o código do idioma.

**Solucionar problemas desta operação.**

1. **Solicitação Incorreta 400 para o tipo** (Proprietário: Desenvolvedor): use catalogLabel ou structureLocations exatamente como gravado.
2. **400 Solicitação incorreta para StructuredLocations** (Proprietário: Administrador): peça a um Administrador para confirmar se os locais estruturados estão habilitados para a conta. As operações deste guia não alteram as configurações da conta.
3. **Filtros vazios para catalogLabel** (Proprietário: Administrador): confirme se os rótulos de catálogo existem e estão visíveis para os alunos nas configurações da conta.
4. **Os nomes de locais não estão no idioma esperado** (Proprietário: Desenvolvedor, depois Administrador): teste um código de localidade diferente. Confirme se os nomes de localização estão disponíveis nesse idioma para a conta.

## Ponto de Extremidade 9

**GET /search**

**Finalidade.** Pesquisa conteúdo de aprendizado, habilidades, medalhas, catálogos e etiquetas do aluno conectado usando os parâmetros de consulta. Use-a para páginas de pesquisa simples. Para conjuntos de filtros grandes, use o [Ponto de extremidade 10](#endpoint-10).

**Acesso.** Contexto do aluno: aluno:read. Contexto de administrador: sem suporte.

**Taxa.** A referência da API mostra 10 solicitações por minuto. Trate isso como um rótulo informativo.

**Incluir.** Compatível. A única relação de um resultado de pesquisa é `model`, portanto, cada caminho de inclusão deve começar com `model`. Separe vários caminhos por vírgulas.

**Parâmetros.** Para parâmetros de matriz, separe vários valores com vírgulas.

| Nome | Obrigatório | Tipo | Padrão | Formato ou valores permitidos | Descrição |
| --- | --- | --- | --- | --- | --- |
| incluir | Não | cadeia de caracteres | Nenhum | `model` ou um caminho que começa com `model` | Adiciona o recurso correspondente ao array incluído. Um valor que não começa com `model`, como `course`, retorna HTTP 400 com o título `Model path doesn't exist` |
| página[cursor] | Não | cadeia de caracteres | Nenhum | Cursor de um próximo link anterior | Obtém a próxima página de resultados |
| página[limite] | Não | número inteiro | 10 | Até 10 | Registros por página |
| consulta | Não | cadeia de caracteres | Nenhum | Qualquer texto de pesquisa | Pesquisar texto |
| filter.loTypes | Não | matriz | curso | curso, learningProgram, jobAid, certificação, medalha, habilidade, catálogo, tag | Tipos de resultados para retornar |
| filter.catalogIds | Não | matriz | Nenhum | IDs de catálogo | Limita os resultados aos catálogos listados |
| filter.learnerState | Não | matriz | Nenhum | inscrito, concluído, iniciado, não inscrito | Estados do aluno a serem retornados |
| filter.snippetTypes | Não | matriz | Nenhum | Um ou mais de: catalogName, catalogDescription, courseDescription, courseOverview, courseTag, badgeName, skillName, skillDescription, moduleName, moduleDescription, moduleTag, lpName, lpDescription, lpOverview, jobAidName, jobAidDescription, jobAidTag, certificationName, certificationDescription, certificationOverview, certificationOverview, note, discussão, embedLpTag, embedLpDesc, embedLpName, embedLpOverview, certificationTag, certificationTag, lpTag, recProductName, recRoleName, loMetadata | Campos para pesquisar |
| classificar | Não | cadeia de caracteres | relevância | relevância, nome, -nome, -data, classificação, -classificação, efetividade, data de criação, -data de criação | Ordem de classificação |
| filter.skillName | Não | matriz | Nenhum | Nomes exatos de habilidades | Limita os resultados às habilidades listadas |
| filter.skill.level | Não | matriz | Nenhum | Nomes exatos de níveis de habilidade | Limita os resultados aos níveis de habilidade listados |
| filter.tagName | Não | matriz | Nenhum | Nomes de tag exatos | Limita os resultados às marcas listadas |
| idioma | Não | matriz | Nenhum | Códigos de idioma, como en, fr ou ja | Idiomas a serem incluídos |
| filter.skill.type | Não | cadeia de caracteres | Nenhum | Tipo de habilidade | Limita os resultados da habilidade a um tipo de habilidade |
| filter.skill.external.all | Não | booleano | Nenhum | verdadeiro ou falso | Quando verdadeiro, inclui todas as habilidades externas |
| filter.duration.range | Não | matriz | Nenhum | Intervalos como 0-200,300-1200 | Intervalos de duração a serem incluídos |
| filter.loFormat | Não | matriz | Nenhum | Atividade, Mesclado, Sala de aula, Ritmo individualizado, Sala de aula virtual | Formatos de entrega a serem incluídos |
| filter.ignoreHigherOrderLOEnrollment | Não | booleano | falso | verdadeiro ou falso | Quando verdadeiro, lista os cursos que pertencem a um objeto de aprendizado de ordem superior quando o aluno está inscrito neles |
| filter.ignoreEnhancedLP | Não | booleano | verdadeiro | verdadeiro ou falso | Quando falso, inclui programas de aprendizado aprimorados |
| filter.priceRange | Não | matriz | Nenhum | Intervalos como 0-200,300-1200 | Faixas de preços a serem incluídas |
| filter.cityName | Não | matriz | Nenhum | Nomes exatos da cidade | Limita os resultados às cidades listadas |
| filter.lo.locationId | Não | matriz | Nenhum | Um caminho de local com um, dois ou três níveis: país, país e estado ou país, estado e cidade | Filtra objetos de aprendizado por local. Obtenha as IDs de GET /data/filters com o tipo StructuredLocations. Separe os níveis com o caractere de barra vertical. No URL, codifique a barra vertical como %7C |
| filter.announcegroups | Não | matriz | Nenhum | IDs do grupo de anúncios | Limita os resultados aos grupos listados |
| filter.price | Não | cadeia de caracteres | Nenhum | gratuito ou pago | Objetos de aprendizado gratuitos ou pagos |
| matchType | Não | cadeia de caracteres | frase | phrase_and_match, phrase, match, bool | Como as palavras da consulta correspondem. Quando o modo é advanceSearch, somente phrase_and_match é aceito |
| modo | Não | cadeia de caracteres | classicSearch | advanceSearch, classicSearch | Modo de pesquisa. advanceSearch precisa de matchType=phrase_and_match. Com o matchType padrão (frase), a solicitação retorna HTTP 400 e a mensagem “A pesquisa avançada não suporta o tipo de correspondência de frase”. Outro valor retorna HTTP 400 com o título `Field Type incorrect` |
| autoCompleteMode | Não | booleano | verdadeiro | verdadeiro ou falso | Alternância de modo de preenchimento automático. No modo de pesquisa avançada, o serviço sempre o define como verdadeiro |
| persistSearchHistory | Não | booleano | verdadeiro | verdadeiro ou falso | Salva a consulta para que ela possa alimentar sugestões de pesquisa |
| truncado | Não | booleano | falso | verdadeiro ou falso | Usa truncamento de palavras ao corresponder |
| highlightResults | Não | booleano | verdadeiro | verdadeiro ou falso | Destaca o texto correspondente nos snippets |
| sortLanguage | Não | matriz | Nenhum | Até 4 códigos de idioma | Ordem de idioma a ser usada com classificações de nome |
| filter.creationDate.range | Não | matriz | Nenhum | Um intervalo com início e fim no formato ISO 8601 | Intervalo de datas de criação |
| filter.excludeAdaptiveLps | Não | booleano | Nenhum | verdadeiro ou falso | Quando verdadeiro, exclui programas de aprendizado adaptáveis |
| filter.alternateCompleteLo.mode | Não | cadeia de caracteres | Nenhum | união, interseção | união inclui itens de conclusão alternativa com resultados normais. a interseção retorna apenas os itens de conclusão alternativa |
| filter.alternateCompleteLo.exclude | Não | cadeia de caracteres | Nenhum | concluído | Estado do aluno a ser excluído dos resultados de conclusão alternativa |

**Exemplo de solicitação.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/search?query=data%20privacy&filter.loTypes=course,learningProgram&filter.learnerState=notenrolled&sort=name&page[limit]=10 HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Resposta.**

```json
{
  "data": [
    {
      "id": "course:77341",
      "type": "searchResult",
      "attributes": {
        "modelType": "learningObject",
        "modelSubType": "course",
        "name": "Example course name",
        "description": "Example description",
        "state": "<state>",
        "snippets": []
      },
      "relationships": {
        "model": {
          "data": {"id": "course:77341", "type": "learningObject"}
        }
      }
    }
  ],
  "meta": {
    "formalCount": 1,
    "informalCount": 0
  },
  "links": {
    "self": "<current-request-link>",
    "next": "<next-link-with-page-cursor>"
  }
}
```

O metaobjeto inclui formalCount e informalCount quando o serviço os retorna. O objeto de links contém self e, quando outra página pode existir, next. Use o valor de [cursor] da página no próximo link para carregar a próxima página. Uma página inteira pode retornar um próximo link mesmo quando nenhum resultado permanecer; portanto, pare quando uma página retornar uma lista de dados vazia ou não tiver próximo link.

**Solucionar problemas desta operação.**

1. **Poucos ou nenhum resultado** (Proprietário: Autor): confirme se o conteúdo foi publicado e está visível para os alunos. (Proprietário: administrador): confirme as configurações de visibilidade do catálogo e do aluno. (Proprietário: Desenvolvedor): remova um filtro de cada vez para encontrar o filtro que estreita demais os resultados.
2. **Solicitação Incorreta 400 para um valor** (Proprietário: Desenvolvedor): use os valores permitidos exatamente como foram gravados, incluindo maiúsculas e minúsculas, como notenroll.
3. **A próxima página se repete ou para cedo** (Proprietário: Desenvolvedor): use o próximo link mais recente. Não reutilize um cursor antigo com uma consulta diferente.
4. **Incluir não adiciona nada** (Proprietário: Desenvolvedor, depois Administrador): comece sem incluir e adicione uma inclusão de cada vez. Peça ao administrador para confirmar se o recurso relacionado está visível para o aluno.
5. **400 com o caminho Modelo de título não existe** (Proprietário: Desenvolvedor): o caminho de inclusão deve começar com `model`. Use `include=model`, não um nome de tipo como `course`.
6. **400 quando o modo é advanceSearch** (Proprietário: Desenvolvedor): envie `matchType=phrase_and_match` com `mode=advanceSearch`. O tipo de correspondência padrão é rejeitado neste modo.
7. **Muitas Solicitações** do  (Proprietário: Desenvolvedor): aguarde o valor `Retry-After` antes de tentar novamente. A taxa mostrada na referência da API é de 10 solicitações por minuto, e o limite imposto pode ser diferente.

## Ponto de Extremidade 10

**POST /pesquisa/consulta**

**Finalidade.** Executa a mesma pesquisa que o [Ponto de extremidade 9](#endpoint-9), com o texto de pesquisa e os filtros no corpo JSON. Use-a quando tiver muitos valores de filtro ou desejar enviar listas de filtros estruturadas.

**Acesso.** Contexto do aluno: aluno:read. Contexto de administrador: sem suporte.

**Taxa.** 20 solicitações por minuto.

**Incluir.** Compatível. Definir inclusão no URL.

**Onde vai cada configuração.** Definir inclusão, página[cursor], página[limite] e classificar somente na URL. O serviço substitui quaisquer valores para essas quatro configurações no corpo pelos valores de URL (ou os padrões), portanto os valores do corpo para eles não têm efeito. Defina o texto e os filtros de pesquisa no corpo.

**Parâmetros de URL.**

| Nome | Obrigatório | Tipo | Padrão | Descrição |
| --- | --- | --- | --- | --- |
| incluir | Não | cadeia de caracteres | Nenhum | Modelos relacionados separados por vírgula |
| página[cursor] | Não | cadeia de caracteres | Nenhum | Cursor de um próximo link anterior |
| página[limite] | Não | número inteiro | 10 | Registros por página. Até 10 |
| classificar | Não | cadeia de caracteres | relevância | Os mesmos valores permitidos para a operação de pesquisa do GET |

**Corpo da solicitação (pronto para colar).** O corpo é opcional. É um objeto JSON plano. Substitua os valores de amostra antes de enviar a solicitação.

```json
{
  "query": "data privacy",
  "filter.loTypes": ["course", "learningProgram"],
  "filter.learnerState": ["notenrolled"],
  "filter.loFormat": ["Self Paced", "Virtual Classroom"],
  "language": ["en"],
  "matchType": "phrase_and_match",
  "highlightResults": true
}
```

**Campos de corpo.** O corpo contém o texto e os filtros de pesquisa. Coloque cada campo no nível superior do objeto JSON, como na amostra. Não envolva os campos em um objeto de dados ou atributos, mesmo que o modelo searchQuery na referência da API mostre essa estrutura. Os nomes de campo correspondem aos nomes de parâmetro no [Ponto de extremidade 9](#endpoint-9), exceto pelas quatro configurações somente de URL acima. A referência da API lista filtros de recomendação, disponibilidade e sessão no modelo de corpo sem descrições, portanto este guia não os documenta. Teste cada campo usado em sua conta de teste antes de contar com ele na produção.

- Texto de pesquisa: consulta
- Tipos e catálogos: filter.loTypes, filter.catalogIds
- Estados do aluno: filter.learnerState
- Campos de pesquisa: filter.snippetTypes
- Habilidades e tags: filter.skillName, filter.skill.level, filter.skill.type, filter.skill.external.all, filter.tagName
- Idiomas: idioma, sortLanguage
- Duração e preço: filter.duration.range, filter.priceRange, filter.price
- Entrega e inscrição: filter.loFormat, filter.ignoreHigherOrderLOEnrollment, filter.ignoreEnhancedLP, filter.excludeAdaptiveLps
- Localização e grupos: filter.cityName, filter.lo.locationId, filter.announcegroups
- Data de criação: filter.creationDate.range
- Conclusão alternativa: filter.alternateCompleteLo.mode, filter.alternateCompleteLo.exclude
- Correspondência e exibição: matchType, stemmed, highlightResults, persistSearchHistory

**Exemplo de solicitação (URL).**

```http
POST https://learningmanager.adobe.com/primeapi/v2/search/query?page[limit]=10&sort=name HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Em seguida, envie o corpo pronto para colar mostrado acima.

**Resposta.** A resposta corresponde ao [Ponto de extremidade 9](#endpoint-9): uma matriz de dados de resultados de pesquisa, com meta contagens e um próximo link quando houver mais resultados.

**Confirme o resultado.** Verifique se os resultados correspondem à consulta e aos filtros enviados. Em sua conta de teste, compare um resultado com a mesma pesquisa na experiência do aluno.

**Solucionar problemas desta operação.**

1. **Solicitação Incorreta 400 para um valor de corpo** (Proprietário: Desenvolvedor): verifique os valores permitidos para filter.loTypes, filter.learnerState, filter.loFormat e matchType. Corrija o valor antes de enviar a solicitação novamente.
2. **O tamanho ou a classificação da página no corpo não se aplica** (Proprietário: Desenvolvedor): mova a página[limite], página[cursor], inclua e classifique para a URL.
3. **Os resultados não refletem seus filtros** (Proprietário: Desenvolvedor): confirme se o corpo é JSON válido, se os nomes de campo correspondem à lista acima e se as matrizes usam sintaxe de matriz JSON.
4. **Resultados vazios** (Proprietário: Autor, depois Administrador): siga as mesmas verificações do [Ponto de extremidade 9](#endpoint-9).
5. **Muitas Solicitações** do  (Proprietário: Desenvolvedor): aguarde antes de tentar novamente. O limite é de 20 solicitações por minuto.

## Ponto de Extremidade 11

**GET/pesquisa/sugestões**

**Finalidade.** Retorna sugestões de pesquisa para uma caixa de pesquisa. Use learnerHistory para sugestões com base nas próprias pesquisas do aluno e accountHistory para pesquisas populares na conta.

**Acesso.** Contexto do aluno: aluno:read. Contexto de administrador: sem suporte.

**Taxa.** 20 solicitações por minuto.

**Incluir.** Não suportado.

**Parâmetros.**

| Nome | Obrigatório | Tipo | Padrão | Valores permitidos | Descrição |
| --- | --- | --- | --- | --- | --- |
| limite | Não | número inteiro | 10 | Até 10 para accountHistory. A referência da API lista até 200 para learnerHistory | Número de sugestões a serem retornadas |
| proposalType | Não | cadeia de caracteres | learnerHistory | learnerHistory, accountHistory | Fonte das sugestões |
| consulta | Não | cadeia de caracteres | Nenhum | Qualquer texto de pesquisa | Texto para correspondência. A referência da API informa que isso funciona apenas com accountHistory |
| idioma | Não | matriz | Nenhum | Códigos de idioma, como en, fr ou ja. Separe vários valores com vírgulas | Idiomas a serem considerados |

**Exemplo de solicitação.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/search/suggestions?suggestionType=accountHistory&query=data%20privacy&limit=10&language=en HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Resposta.** A matriz de dados contém recursos searchSuggestion. A referência de API não lista seus nomes de atributo, portanto, confirme os campos na resposta do teste.

**Solucionar problemas desta operação.**

1. **learnerHistory não retorna nenhuma sugestão** (Proprietário: Desenvolvedor): verifique se as chamadas de pesquisa salvam a consulta. Use persistSearchHistory=true, que é o padrão, no [Ponto de extremidade 9](#endpoint-9) ou no [Ponto de extremidade 10](#endpoint-10). Em seguida, teste com um aluno que tenha executado pesquisas.
2. **accountHistory não retorna sugestões** (Proprietário: Administrador): accountHistory usa pesquisas populares na conta. Confirme se a conta tem atividade de pesquisa e tente uma consulta mais curta.
3. **Solicitação Incorreta 400 para o limite** (Proprietário: Desenvolvedor): use 10 ou menos para accountHistory. Use 200 ou menos para learnerHistory.
4. **O texto da consulta não tem efeito** (Proprietário: Desenvolvedor): envie proposalType=accountHistory com consulta. A referência da API informa que a consulta funciona somente com accountHistory.
5. **401 Não Autorizado** (Proprietário: Desenvolvedor, depois Administrador de Integração): siga as etapas de token e permissão no [Ponto de extremidade 1](#endpoint-1).
6. **Muitas Solicitações** do  (Proprietário: Desenvolvedor): aguarde antes de tentar novamente. O limite é de 20 solicitações por minuto. Debite ao digitar para que cada tecla pressionada não envie uma solicitação.

## Ponto de Extremidade 12

**GET /social/search**

**Finalidade.** Pesquisa painéis e publicações de aprendizado social para o aluno conectado. Use-a para uma página de pesquisa da comunidade.

**Acesso.** Contexto do aluno: aluno:read. Contexto de administrador: sem suporte.

**Taxa.** 15 solicitações por minuto.

**Incluir.** Compatível. Separe vários valores com vírgulas.

**Parâmetros.**

| Nome | Obrigatório | Tipo | Padrão | Valores permitidos | Descrição |
| --- | --- | --- | --- | --- | --- |
| incluir | Não | cadeia de caracteres | Nenhum | Nomes de modelo separados por vírgula | Adiciona recursos relacionados ao array incluído |
| página[cursor] | Não | cadeia de caracteres | Nenhum | Cursor de um próximo link anterior | Obtém a próxima página de resultados |
| página[limite] | Não | número inteiro | 10 | Até 10 | Registros por página |
| consulta | Não | cadeia de caracteres | Nenhum | Qualquer texto de pesquisa | Pesquisar texto |
| filter.socialTypes | Não | matriz | quadro | quadro, publicação | Tipo de resultado social. Enviar um valor por solicitação |
| filter.snippetTypes | Não | matriz | Nenhum | A referência de API não lista valores permitidos para esta operação | Campos para pesquisar |
| classificar | Não | cadeia de caracteres | relevância | relevância | Somente a classificação de relevância está disponível |
| idioma | Não | matriz | Nenhum | Códigos de idioma, como en | Idiomas a serem considerados |
| restrictedScopeWrite | Não | booleano | falso | verdadeiro ou falso | Aplica a pesquisa aos painéis em que o aluno tem permissão de Gravar, conforme descrito na referência de API |
| boardId | Não | cadeia de caracteres | Nenhum | ID do painel | Limita a pesquisa a um painel. Funciona somente quando filter.socialTypes é post |

**Exemplo de solicitação.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/social/search?query=onboarding&filter.socialTypes=post&boardId=<board-id>&page[limit]=10 HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Resposta.** Os resultados usam o tipo searchResult, como no [Ponto de extremidade 9](#endpoint-9). A referência da API não indica quais atributos os resultados sociais incluem, portanto, verifique os campos na resposta do teste.

```json
{
  "data": [
    {
      "id": "<board-or-post-id>",
      "type": "searchResult",
      "attributes": {
        "modelType": "board",
        "name": "<board-name>"
      },
      "relationships": {
        "model": {
          "data": {"id": "<board-or-post-id>", "type": "board"}
        }
      }
    }
  ]
}
```

Os valores acima são exemplos.

**Solucionar problemas desta operação.**

1. **As postagens não aparecem** (Proprietário: Desenvolvedor): confirme se filter.socialTypes é uma postagem. Envie um valor filter.socialTypes por solicitação.
2. **boardId foi ignorado** (Proprietário: Developer): boardId funciona somente quando filter.socialTypes é post. Remova-o para pesquisas de placa.
3. **Um painel ou publicação está ausente** (Proprietário: administrador): verifique se o aluno tem acesso ao painel nas suas configurações de administrador. A referência de API não descreve as regras de acesso para painéis.
4. **Resultados inesperados com restrictedScopeWrite** (Proprietário: Admin): confirme para quais quadros o aluno tem permissão de Gravação. Em seguida, teste com e sem o parâmetro.
5. **Resultados vazios para uma consulta válida** (Proprietário: Desenvolvedor, depois Administrador): remova os filtros de idioma e trecho e adicione-os novamente, um de cada vez. Confirme se o conteúdo do painel ou da publicação está publicado e visível para o aluno.
6. **401 Não Autorizado** (Proprietário: Desenvolvedor, depois Administrador de Integração): siga as etapas de token e permissão no [Ponto de extremidade 1](#endpoint-1).
7. **Muitas Solicitações** do  (Proprietário: Desenvolvedor): aguarde antes de tentar novamente. O limite é de 15 solicitações por minuto.

## Ponto de Extremidade 13

**GET /uploadInfo**

**Finalidade.** Retorna informações de atualização de conteúdo. A referência de API não define os campos de resposta, portanto, confirme-os em sua conta de teste antes de criar neles.

**Acesso.** Contexto do aluno: aluno:read. Contexto de administrador: sem suporte.

**Taxa.** 15 solicitações por minuto.

**Incluir.** Não suportado.

**Parâmetros.** Nenhum parâmetro de consulta.

**Exemplo de solicitação.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/uploadInfo HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Resposta.** A resposta é um objeto vazio ou um conjunto de detalhes de upload. A referência de API não define os campos de detalhes de upload, portanto, não codifique-os.

**Solucionar problemas desta operação.**

1. **Objeto vazio retornado** (Proprietário: Desenvolvedor): um objeto vazio é uma resposta válida na referência da API. Não trate isso como um erro por si só. Confirme o comportamento esperado em sua conta de teste antes de confiar nele.
2. **401 Não Autorizado** (Proprietário: Desenvolvedor, depois Administrador de Integração): siga as etapas de token e permissão no [Ponto de extremidade 1](#endpoint-1).
3. **Muitas Solicitações** do  (Proprietário: Desenvolvedor): aguarde antes de tentar novamente. O limite é de 15 solicitações por minuto.

## Ponto de Extremidade 14

**GET /uploadSignature**

**Finalidade.** Retorna uma assinatura para o valor to_sign enviado. Use-o quando o fluxo de upload de conteúdo precisar de um valor assinado.

**Acesso.** Contexto do aluno: aluno:read. Contexto de administrador: sem suporte.

**Taxa.** 15 solicitações por minuto.

**Incluir.** Não suportado.

**Parâmetros.**

| Nome | Obrigatório | Tipo | Valores permitidos | Descrição |
| --- | --- | --- | --- | --- |
| to_sign | Sim | cadeia de caracteres | Qualquer string | O valor to_sign para assinar. A referência da API não descreve seu formato |
| datetime | Sim | cadeia de caracteres | Qualquer string | O valor de data e hora da solicitação. A referência da API não descreve seu formato |

**Exemplo de solicitação.** URL-codifica ambos os valores.

```http
GET https://learningmanager.adobe.com/primeapi/v2/uploadSignature?to_sign=<url-encoded-to-sign-value>&datetime=<url-encoded-datetime-value> HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Resposta.** O campo Assinatura está no nível superior da resposta. A resposta não é empacotada em um objeto de dados.

```json
{
  "Signature": "<signature-value>"
}
```

**Solucionar problemas desta operação.**

1. **400 Solicitação Incorreta** (Proprietário: Desenvolvedor): to_sign e datetime são necessários. Verifique os nomes dos parâmetros e codifique com URL os dois valores.
2. **Assinatura ausente da resposta** (Proprietário: Desenvolvedor): confirme se a resposta é o objeto Signature acima e se você está chamando o caminho uploadSignature em vez de uploadInfo.
3. **O carregamento foi rejeitado depois que você usou a assinatura** (Proprietário: Desenvolvedor): a referência da API não descreve por quanto tempo uma assinatura permanece válida ou como é verificada pelo destino do carregamento. Solicite uma nova assinatura para cada tentativa de upload em vez de reutilizar uma antiga.
4. **401 Não Autorizado** (Proprietário: Desenvolvedor, depois Administrador de Integração): siga as etapas de token e permissão no [Ponto de extremidade 1](#endpoint-1).
5. **Muitas Solicitações** do  (Proprietário: Desenvolvedor): aguarde antes de tentar novamente. O limite é de 15 solicitações por minuto.

## Ponto de Extremidade 15

**GET /elthor/check**

**Finalidade.** Verifica se uma versão do aplicativo de desktop (elthor) é compatível. A resposta retorna um valor ok de true ou false.

**Acesso.** Contexto do aluno: não suportado. Contexto de administrador: admin:read.

**Taxa.** A referência de API não lista um limite de taxa para esta operação.

**Incluir.** Não suportado.

**Parâmetros.**

| Nome | Obrigatório | Tipo | Valores permitidos | Descrição |
| --- | --- | --- | --- | --- |
| version | Sim | cadeia de caracteres | Quatro números inteiros separados por pontos, como 1.0.1.325 | A versão do aplicativo de desktop a ser verificada |

**Exemplo de solicitação.** Esta operação não tem corpo de solicitação.

```http
GET https://learningmanager.adobe.com/primeapi/v2/elthor/check?version=1.0.1.325 HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <admin-access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Resposta.** A resposta é um objeto simples. Ele não é empacotado em um objeto de dados.

```json
{
  "ok": true
}
```

**O que o resultado significa.** A referência de API não define a regra por trás do valor ok. Não use este resultado como sua única verificação de versão. Confirme o comportamento esperado com seu contato do ALM antes de confiar nele.

**Solucionar problemas desta operação.**

1. **400 Solicitação Incorreta** (Proprietário: Desenvolvedor): a versão deve ter exatamente quatro números inteiros separados por pontos, como 1.0.1.325. Remova letras, espaços e prefixos como v.
2. **ok é falso para uma versão que você espera passar** (Proprietário: Desenvolvedor): confirme se a cadeia de versão corresponde à versão relatada pelo aplicativo de desktop. Em seguida, confirme o comportamento esperado com seu contato do ALM, conforme descrito acima.
3. **401 Não Autorizado** (Proprietário: Desenvolvedor, depois Administrador de Integração): esta operação precisa de um token de contexto de administrador com administrador:read. Siga o token e as etapas de permissão no [Ponto de extremidade 1](#endpoint-1). Um autor não pode conceder este escopo.

## Ponto de Extremidade 16

**GET /bulkimport/cansync**

**Finalidade.** Verifica se a execução da importação em massa pode aceitar arquivos de conteúdo ou metadados agora. Chame esta operação antes de copiar arquivos para a pasta FTP. A referência da API informa que você deve copiar esses arquivos somente após o resultado de sucesso.

**Acesso.** Contexto do aluno: não suportado. Contexto de administrador: admin:write. Esta operação usa uma solicitação GET, mas requer o escopo admin:write.

**Taxa.** A referência de API não lista um limite de taxa para esta operação.

**Incluir.** Não suportado.

**Parâmetros.**

| Nome | Obrigatório | Tipo | Valores permitidos | Descrição |
| --- | --- | --- | --- | --- |
| migrationProjectId | Não | número inteiro | ID do projeto de migração | Necessário quando mais de um projeto de migração de API está ativado na conta ou quando você deseja direcionar um projeto específico |

**Exemplo de solicitação.** Esta operação não tem corpo de solicitação.

```http
GET https://learningmanager.adobe.com/primeapi/v2/bulkimport/cansync?migrationProjectId=<migration-project-id> HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <admin-access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Resposta.** O resultado carrega um código de resultado, e ambos os resultados usam o formato de erro descrito em [Solução de problemas de erros](#troubleshoot-errors).

- **Êxito:** HTTP 200 com o código BULKIMPORT_CAN_SYNC_NOW. Copie os arquivos somente depois de obter este resultado.
- **Não está pronto:** um erro com o código BULKIMPORT_ERROR_CANNOT_SYNC e uma mensagem detalhada que explica o motivo.

Leia o código, não apenas o status HTTP. A referência da API lista a resposta de sucesso como um objeto vazio, portanto, use o código para diferenciar os resultados.

**Solucionar problemas desta operação.**

1. **BULKIMPORT_ERROR_CANNOT_SYNC foi retornado** (Proprietário: Desenvolvedor): leia a mensagem de detalhes do motivo. Em seguida, peça a um administrador para confirmar se a configuração da importação em massa para a conta está correta (Proprietário: Administrador). Tente novamente depois que o administrador confirmar.
2. **Vários projetos de migração de API estão habilitados** (Proprietário: Desenvolvedor): adicione migrationProjectId à solicitação.
3. **Os arquivos foram copiados antes do resultado de sucesso** (Proprietário: Desenvolvedor): remova os arquivos copiados da pasta FTP, chame esta operação novamente e copie os arquivos somente após BULKIMPORT_CAN_SYNC_NOW.
4. **401 Não autorizado** (Proprietário: Desenvolvedor, depois Administrador de Integração): o token precisa do escopo :write do administrador. Um token de aluno não funciona para esta operação. Siga o token e as etapas de permissão no [Ponto de extremidade 1](#endpoint-1).

## Ponto de Extremidade 17

**GET /bulkimport/runStatus**

**Finalidade.** Retorna o status de uma execução de importação em massa. Quando um trabalho tem um arquivo de erro, a resposta inclui um link de download temporário para ele.

**Acesso.** Contexto do aluno: não suportado. Contexto de administrador: admin:write.

**Taxa.** A referência de API não lista um limite de taxa para esta operação.

**Incluir.** Não suportado.

**Parâmetros.**

| Nome | Obrigatório | Tipo | Valores permitidos | Descrição |
| --- | --- | --- | --- | --- |
| migrationProjectId | Sim | número inteiro | ID do projeto de migração | O projeto de migração da API que é proprietário da execução |
| sprintId | Sim | número inteiro | A ID do sprint do projeto de migração | O sprint que contém a execução |
| sprintRunId | Sim | número inteiro | A ID de execução do sprint para esse sprint | A execução para verificar |

**Exemplo de solicitação.** Esta operação não tem corpo de solicitação.

```http
GET https://learningmanager.adobe.com/primeapi/v2/bulkimport/runStatus?migrationProjectId=<migration-project-id>&sprintId=<sprint-id>&sprintRunId=<sprint-run-id> HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <admin-access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Resposta.** Uma resposta bem-sucedida tem o título MIGRATION_STATUS_RETRIEVED_SUCCESSFULLY e um objeto migrationStatusResponse. A referência de API não define os campos dentro de migrationStatusResponse.

```json
{
  "status": "<status-value>",
  "title": "MIGRATION_STATUS_RETRIEVED_SUCCESSFULLY",
  "migrationStatusResponse": {
    "jobList": [
      {
        "errorCsvLink": "<temporary-download-link>",
        "errorLogLink": "<temporary-download-link>"
      }
    ]
  }
}
```

**Baixar links.** Os valores errorCsvLink e errorLogLink são links temporários. Eles expiram sete dias após a geração da resposta. Se um campo de link estiver ausente ou vazio para um job, a resposta não terá link de download para esse job.

**Solucionar problemas desta operação.**

1. **400 Solicitação Incorreta** (Proprietário: Desenvolvedor): todas as três IDs são necessárias. Use as IDs de execução do projeto de migração, do sprint e do sprint que pertencem à mesma execução.
2. **Um link de download expirou ou o acesso foi negado** (Proprietário: Desenvolvedor): chame esta operação novamente para obter um novo link. Baixe o arquivo imediatamente, pois os links expiram após 7 dias.
3. **Nenhum link de download para um trabalho** (Proprietário: Desenvolvedor): verifique a entrada jobList do trabalho esperado. Um campo de link ausente ou vazio significa que a resposta não tem um link para esse trabalho.
4. **401 Não autorizado** (Proprietário: Desenvolvedor, depois Administrador de Integração): o token precisa do escopo :write do administrador. Siga o token e as etapas de permissão no [Ponto de extremidade 1](#endpoint-1).

## Ponto de Extremidade 18

**POST /bulkimport/startrun**

**Finalidade.** Inicia uma execução de importação em massa. Uma ordem típica é verificar os arquivos com o [Ponto de extremidade 16](#endpoint-16), copiar os arquivos para a pasta FTP, iniciar a execução aqui e verificar o progresso com o [Ponto de extremidade 17](#endpoint-17).

**Acesso.** Contexto do aluno: não suportado. Contexto de administrador: admin:write.

**Taxa.** A referência de API não lista um limite de taxa para esta operação.

**Incluir.** Não suportado.

**Parâmetros.** Todos os parâmetros são parâmetros de consulta. Esta operação não tem corpo de solicitação.

| Nome | Obrigatório | Tipo | Padrão | Valores permitidos | Descrição |
| --- | --- | --- | --- | --- | --- |
| lockaccount | Não | booleano | falso | verdadeiro ou falso | Defina como verdadeiro para bloquear a conta quando a execução for iniciada. O falso padrão não bloqueia a conta |
| catalogid | Não | número inteiro | -1 | Uma ID de catálogo | O catálogo de destino desta execução. O padrão -1 está listado na referência da API |
| migrationProjectId | Não | número inteiro | Nenhum | ID do projeto de migração | Necessário quando mais de um projeto de migração de API está ativado na conta ou quando você deseja iniciar um projeto específico |

**Exemplo de solicitação.** Esta operação não tem corpo de solicitação.

```http
POST https://learningmanager.adobe.com/primeapi/v2/bulkimport/startrun?lockaccount=false&migrationProjectId=<migration-project-id> HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <admin-access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Resposta.** Uma resposta bem-sucedida tem o título BULKIMPORT_RUN_INITIATED_SUCCESSFULLY e um objeto de origem. O objeto migrationInfo contém detalhes de execução. A referência de API não define seus campos.

```json
{
  "status": "<status-value>",
  "title": "BULKIMPORT_RUN_INITIATED_SUCCESSFULLY",
  "source": {
    "info": "Success",
    "migrationInfo": {}
  }
}
```

**Usar uma conta de teste.** Iniciar uma execução altera o conteúdo. A definição de lockaccount como true também bloqueia a conta quando a execução é iniciada. Primeiro, teste as duas configurações em uma conta de teste.

**Solucionar problemas desta operação.**

1. **A execução não é iniciada** (Proprietário: Desenvolvedor): leia a mensagem de detalhes no erro. Em seguida, ligue para o [Ponto de extremidade 16](#endpoint-16) para confirmar se os arquivos podem ser sincronizados e tente novamente.
2. **Vários projetos de migração de API estão habilitados** (Proprietário: Desenvolvedor): adicione migrationProjectId à solicitação.
3. **A conta está bloqueada após o início da execução** (Proprietário: Administrador): lockaccount=true bloqueia a conta quando a execução é iniciada. Use falso, a menos que precise da trava. Peça a um administrador para confirmar o status de bloqueio da conta na interface do administrador antes de alterá-la.
4. **Você não pode ver o progresso da execução** (Proprietário: Desenvolvedor): chame o [Ponto de extremidade 17](#endpoint-17) com as IDs de execução do sprint e da execução. A referência da API não indica onde encontrar essas IDs; portanto, confirme-as com seu administrador (Proprietário: administrador).
5. **401 Não autorizado** (Proprietário: Desenvolvedor, depois Administrador de Integração): o token precisa do escopo :write do administrador. Siga o token e as etapas de permissão no [Ponto de extremidade 1](#endpoint-1).

## Solução de problemas de erros

Cada resposta de erro inclui um código de status HTTP. O corpo também pode incluir um nome de erro, um título ou uma mensagem de detalhe. O formato do corpo pode variar de acordo com a operação, portanto, leia todo o corpo antes de alterar a solicitação.

Algumas respostas bem-sucedidas também retornam um código de resultado, como os resultados da importação em massa no [Ponto de extremidade 16](#endpoint-16), [Ponto de extremidade 17](#endpoint-17) e [Ponto de extremidade 18](#endpoint-18). Leia o código junto com o status.

### Códigos de status HTTP

| Status | O que significa | Por onde começar | Proprietário |
| --- | --- | --- | --- |
| 200 OK | A solicitação foi bem-sucedida. Algumas operações também retornam um título ou código de resultado no corpo. | Leia o corpo do título ou código. | Desenvolvedor |
| Solicitação Incorreta 400 | Um parâmetro, valor de caminho ou valor de corpo está ausente, é inválido ou não é permitido. Algumas operações também retornam um erro nomeado. | Siga as etapas para erros 400 na seção [Etapas para qualquer solicitação incorreta 400](#steps-for-any-400-bad-request). | Desenvolvedor, Autor ou Administrador quando o erro nomeia uma condição de dados |
| 401 Não autorizado | O token está ausente, expirou ou não corresponde à função ou ao escopo de que a operação precisa. | Siga as etapas para erros 401 na seção [Etapas para qualquer 401 não autorizado](#steps-for-any-401-unauthorized). | Desenvolvedor, depois Administrador de Integração ou Administrador |
| Número Excessivo de Solicitações 429 | As solicitações para a operação estão acima do limite na referência da API. | Aguarde e tente novamente em uma taxa mais lenta. | Desenvolvedor |
| 500 e superior | O ALM não pôde concluir a solicitação. | Tente novamente mais tarde. Se o erro persistir, entre em contato com o suporte do ALM informando a hora e o ponto de extremidade. | Desenvolvedor, depois suporte ao ALM |

### Erros nomeados

Procure o nome no corpo da resposta. Os proprietários de cada nome estão listados nas etapas de solução de problemas da operação.

| Nome | Status | Quando aparece |
| --- | --- | --- |
| INCORRECT_FILTER | 400 | [Ponto de extremidade 7](#endpoint-7) |
| OBJECT_DOESNT_EXIST | 400 | [Ponto de extremidade 6](#endpoint-6) |
| ERROR_NOT_ENROLLED | 400 | [Ponto de extremidade 4](#endpoint-4) |
| ERROR_NOT_COMPLETED | 400 | [Ponto de extremidade 4](#endpoint-4) |
| ERROR_NOT_ELIGIBLE_FOR_ROLLBACK | 400 | [Ponto de extremidade 4](#endpoint-4) |
| ERROR_NOT_FOUND | 400 | [Ponto de extremidade 4](#endpoint-4) |
| ERROR_BAD_REQUEST | 400 | [Ponto de extremidade 4](#endpoint-4) |
| BULKIMPORT_ERROR_CANNOT_SYNC | Resposta de erro | [Ponto de extremidade 16](#endpoint-16) |

Os resultados bem-sucedidos também usam códigos de resultado. Trate esses códigos como sucesso, não como erros.

| Código | Quando aparece | Significado |
| --- | --- | --- |
| BULKIMPORT_CAN_SYNC_NOW | [Ponto de extremidade 16](#endpoint-16) | A verificação foi aprovada e a sincronização pode começar agora. Retornado com HTTP 200. |
| MIGRATION_STATUS_RETRIEVED_SUCCESSFULLY | [Ponto de extremidade 17](#endpoint-17) | O status de execução foi retornado. |
| BULKIMPORT_RUN_INITIATED_SUCCESSFULLY | [Ponto de extremidade 18](#endpoint-18) | A execução foi iniciada. |

### Etapas para qualquer solicitação incorreta 400

1. Leia o nome do erro ou a mensagem detalhada no corpo da resposta. (Proprietário: desenvolvedor)
2. Compare a solicitação com a tabela Parâmetros para a operação. Verifique a ortografia de cada nome, os valores necessários, os valores permitidos e o tipo de cada valor. (Proprietário: desenvolvedor)
3. Verifique os valores e as IDs do caminho. Confirme se cada ID é o tipo correto, se o objeto existe e se ele pertence à conta na qual você está conectado. Confirme que você chamou o host regional da conta. (Proprietário: desenvolvedor)
4. Remova os parâmetros opcionais e chame a operação novamente. Em seguida, adicione-os novamente, um de cada vez, para encontrar o que causou o erro. (Proprietário: desenvolvedor)
5. Se o erro nomear uma condição de dados, como inscrição, conclusão ou uma configuração, verifique essa condição no Admin ou na interface do autor. Use o proprietário listado nas etapas da operação. Um erro de formato ou tipo não tem correção de interface, portanto corrija a solicitação. (Proprietário: administrador ou autor)
6. Se a solicitação for válida e o erro persistir, entre em contato com o suporte do ALM. Inclua a hora, o ponto de extremidade, os nomes de parâmetro e o nome do erro ou a mensagem de detalhe. Deixe tokens e dados pessoais de fora. (Proprietário: desenvolvedor)

### Etapas para qualquer 401 não autorizado

1. Confirme se a solicitação inclui um cabeçalho de Autorização com um token de transmissão e se o token não expirou. Nunca cole tokens em tíquetes, documentos ou registros. (Proprietário: desenvolvedor)
2. Confirme o host regional. Use o host regional da conta para Autorizar e para cada solicitação. (Proprietário: desenvolvedor)
3. Confirme o contexto da função. Use um token de aluno para operações do aluno e um token de administrador para operações de administrador, como mostra a linha de acesso em cada seção. (Proprietário: desenvolvedor)
4. Confirme os escopos. O token deve incluir o escopo necessário à operação: aluno:read, aluno:write, administrador:read ou administrador:write. Os escopos são concessões OAuth, não funções de conta, portanto, um autor não pode adicioná-las. Peça a um administrador de integração para confirmar a concessão. Consulte [Dependências de configuração de administrador, autor e integração](#admin-author-and-integration-setup-dependencies). (Proprietário: administrador de integração)
5. Confirme a função do usuário. As operações de administração precisam de um usuário com a função de administrador. Um autor não pode substituir permissões. Peça a um administrador para confirmar a função na interface do administrador. (Proprietário: Administrador)
6. Autorize novamente com a função e os escopos corretos, por meio de Selecionar função e Autorizar na referência da API do Swagger ou por meio de seu fluxo OAuth. Em seguida, chame a operação novamente. (Proprietário: desenvolvedor)
7. Se o erro persistir, entre em contato com o suporte do ALM para informar a hora, o ponto de extremidade e o corpo da resposta. Deixe os tokens de fora. (Proprietário: desenvolvedor, suporte a ALM)

## Observações importantes sobre o uso

- **Teste antes de alterar os dados.** Use uma conta de teste para operações que alteram dados ou registram atividades, como `refreshCompletion`, `jobAidDownloaded`, `startrun` e qualquer alteração de administrador.
- **Ler o código de resultado.** As operações de importação em massa podem retornar um êxito ou um erro no corpo. Leia o código junto com o status HTTP. Consulte [Solucionar erros](#troubleshoot-errors).
- **Verifique o escopo para operações GET.** Algumas operações GET precisam de escopos de gravação. `GET /bulkimport/cansync` e `GET /bulkimport/runStatus` usam admin:write. Verifique a linha Acesso em cada seção.
- **Enviar vários valores como uma lista separada por vírgulas.** Por exemplo: curso,programaDeAprendizagem. A referência de API não mostra um formato de parâmetro repetido, portanto, teste cada filtro de matriz em sua conta de teste.
- **Use o cursor do objeto de links.** Os cursores movem você por um conjunto de resultados. Não os armazene como pontos de verificação para sincronização. Consulte [Convenções, paginação, classificação e limites](#conventions-pagination-sorting-and-limits).
- **Espera-se que os links de download expirem.** Os links de download retornados por `GET /bulkimport/runStatus` expiram 7 dias após a geração da resposta.
- **Manter tokens privados.** Envie tokens somente no cabeçalho Autorização. Mantenha-os fora de URLs, registros, capturas de tela e tíquetes de suporte.
- **Respeite os valores da taxa.** Cada seção de operação lista seu valor de solicitações por minuto. A referência da API não descreve detalhadamente como a imposição funciona, portanto, adicione atrasos e tentativas ao seu aplicativo.
- **Esperar algumas formas de resposta diferentes.** A maioria das respostas usa o formato JSON:API. A verificação do aplicativo de desktop, a assinatura de carregamento e as operações de importação em massa retornam objetos mais simples e `GET /go` retorna um redirecionamento. Cada seção mostra os campos.
- **Use ISO 8601 para datas.** Os filtros de data e os campos de data usam o formato ISO 8601 mostrado em cada seção.
- **Dados do aluno do Protect.** Alguns resultados incluem dados pessoais, como endereços de email. Armazene apenas o que seu aplicativo precisa.

## Crie fluxos de trabalho comuns

Os fluxos de trabalho abaixo mostram como as operações se ajustam. Teste cada uma em uma conta de teste primeiro.

### Página de pesquisa do aluno

1. Chame `GET /search` com a consulta, os filtros, o limite de páginas e a ordem de classificação de que sua página precisa. Use `POST /search/query` se preferir enviar a mesma pesquisa que um corpo JSON.
2. Enquanto o aluno digita, ligue para `GET /search/suggestions` com o texto digitado. Use o parâmetro limit para controlar o número de sugestões.
3. Mostrar a primeira página. Para a próxima página, envie o valor de página[cursor] do objeto de links. Pare quando nenhum link for retornado ou a lista de dados estiver vazia.
4. Quando o aluno alterar a consulta ou um filtro, comece novamente sem o cursor.
5. Para restaurar a última pesquisa do aluno, armazene os valores de consulta e filtro em seu aplicativo. Não use um cursor como ponto de restauração.

### Banner do anúncio

1. Chame `GET /announcements` com [limite] de página em 10 ou menos e a classificação definida como `-liveDate` para mostrar primeiro os comunicados mais recentes.
2. Mostre a lista no seu banner ou painel. Para carregar mais, aumente o deslocamento de página[pelo limite de páginas toda vez.]
3. Quando o aluno selecionar um item, chame `GET /announcements/{id}` com a ID da resposta da lista.

### Atualização de conclusão

1. Inscreva o aluno na instância do curso ou do programa de aprendizado primeiro. Essa operação não inscreve o aluno.
2. Chame `POST /learningObjects/{loId}/instances/{loInstanceId}/refreshCompletion` com um token de aluno que tenha o escopo :write do aluno.
3. Uma resposta de êxito tem um corpo vazio. Se a resposta nomear um erro, siga as etapas no [Ponto de extremidade 4](#endpoint-4).
4. Verifique o status de conclusão do aluno na sua conta de teste.

### Downloads de ajuda de tarefa

1. Quando o aluno realmente baixar uma ajuda de tarefa, ligue para `POST /jobAid/{jobAidId}/jobAidDownloaded` uma vez para esse download. Não ligue para cliques que não iniciam um download.
2. Use a ID da ajuda de tarefa quando o ALM a retornar, incluindo o prefixo jobAid.
3. Teste a chamada em uma conta de teste antes de liberar a alteração.

### Sequência de importação em massa (administrador)

1. Chame `GET /bulkimport/cansync` com um usuário que tenha a função de administrador e um token com o escopo de administrador:write. Continue apenas quando o código de resultado for BULKIMPORT_CAN_SYNC_NOW.
2. Prepare e copie os arquivos de migração conforme o processo de importação descreve, antes de iniciar a execução.
3. Ligue para `POST /bulkimport/startrun`. O código de resultado BULKIMPORT_RUN_INITIATED_SUCCESSFULLY significa que a execução foi iniciada.
4. Ligue para `GET /bulkimport/runStatus` para verificar o progresso. Leia o status em cada resposta e verifique novamente após um atraso.
5. Se a resposta incluir links de arquivos com erro, baixe-os dentro de 7 dias.

### Verificação da versão do aplicativo de desktop

1. Ligue para `GET /elthor/check` com a versão relatada pelo aplicativo no formato descrito pelo [Ponto de Extremidade 15](#endpoint-15).
2. Leia o resultado ok. A referência de API não descreve a regra de decisão, portanto, confirme a regra com suporte ao ALM antes de usar o resultado para bloquear os alunos ou mostrar prompts.

## Resolver problemas e preparar para iniciar

Use esta lista de verificação antes de começar a usar o Windows Live. Cada item é vinculado à seção que o explica.

- [ ] Confirme se o aplicativo usa o host regional da conta para autorização e cada solicitação. Consulte [Autenticação, regiões e segurança de gravação](#authentication-regions-and-write-safety).
- [ ] Autorize cada função com os escopos de que suas operações precisam. Consulte [Dependências de configuração de administrador, autor e integração](#admin-author-and-integration-setup-dependencies).
- [ ] Teste cada operação usada em uma conta de teste, incluindo os casos 400 e 401 em [Solução de problemas de erros](#troubleshoot-errors).
- [ ] Testar filtros de pesquisa, opções de classificação e paginação com uma conta de aluno de teste. Confirme se o loop do cursor para quando nenhum link seguinte for retornado.
- [ ] Teste a lista de comunicados e as chamadas de detalhes. Confirme se o limite de páginas é 10 ou menos.
- [ ] Inscreva um aluno de teste, ligue para `refreshCompletion` e confirme o status de conclusão.
- [ ] Execute as verificações de importação em massa, `GET /bulkimport/cansync` e `GET /bulkimport/runStatus`, primeiro em uma conta de teste. Use lockaccount=true na produção somente com aprovação de um administrador.
- [ ] Armazene tokens com segurança e mantenha-os fora dos logs, URLs e tíquetes.
- [ ] Trata HTTP 429 com um atraso e uma nova tentativa. Mantenha cada chamada dentro do valor de solicitações por minuto na seção.
- [ ] Confirme se os links do Swagger que você usa apontam para a região que sua conta usa.

## Perguntas frequentes

**Por que o limite de página no corpo da solicitação não se aplica?**
Os valores de URL substituem os valores de [limite], página[cursor], inclusão e classificação de página no corpo. Se o URL não os incluir, os padrões serão aplicados: 10 para o limite de páginas e relevância para classificação. Envie os valores no URL.

**A refreshCompletion inscreve um aluno?**
Não. Inscreva o aluno primeiro. A operação retorna ERROR_NOT_ENROLLED quando o aluno não está inscrito.

**Por que a verificação cansync retorna HTTP 200 para êxito?**
Success usa HTTP 200 com o código BULKIMPORT_CAN_SYNC_NOW. Leia o código para informar o sucesso da falha.

**Por que a referência da API mostra um objeto vazio para o sucesso da importação em massa?**
A referência lista a resposta de sucesso como um objeto vazio. O código de resultado no corpo ainda mostra o resultado.

**Por que meus links de download runStatus param de funcionar?**
Os links de download expiram 7 dias após a geração da resposta. Ligue para `GET /bulkimport/runStatus` novamente para obter novos links.

**Um autor pode chamar as operações de administração?**
Não. As operações de administração precisam de um usuário com a função de administrador e um token com escopos de administrador. Um autor não pode substituir permissões.

**Por que minha pesquisa retorna um próximo link em uma página sem mais resultados?**
Uma página inteira pode incluir um próximo link, mesmo quando nenhum resultado permanecer. Pare quando a resposta não tiver próximo link ou a lista de dados estiver vazia.

**Por que o link /go solicita que o aluno faça logon?**
O aluno faz logon na conta ALM da região onde o link é aberto. Se o link abrir em um host regional diferente, use o host para a conta do aluno.

**Por que a verificação do aplicativo de desktop não corresponde às minhas expectativas?**
A referência de API não descreve a regra de decisão. Confirme a regra com suporte ao ALM antes de confiar nela.

## Recursos adicionais

- Referência da API Swagger, EUA: [learningmanager.adobe.com](https://learningmanager.adobe.com/docs/primeapi/v2/)
- Referência da API Swagger, UE: [learningmanagereu.adobe.com](https://learningmanagereu.adobe.com/docs/primeapi/v2/)
- Referência da API Swagger, APAC: [learningmanagerapac.adobe.com](https://learningmanagerapac.adobe.com/docs/primeapi/v2/)
- Referência da API Swagger, França: [learningmanagerfr.adobe.com](https://learningmanagerfr.adobe.com/docs/primeapi/v2/)
- [Manual do desenvolvedor do Learning Manager](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/integration/developer-manual)
- Guias relacionados: Guia do desenvolvedor de APIs de emblema do ALM, Guia do desenvolvedor de APIs do catálogo do ALM e Guia do desenvolvedor de APIs de usuário do ALM.
