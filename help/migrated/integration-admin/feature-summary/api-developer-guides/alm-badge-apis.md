---
title: APIs de emblema do Adobe Learning Manager - Guia do desenvolvedor
description: Exiba as conquistas do aluno e conecte medalhas obtidas às suas experiências de aprendizado.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: badge
endpoint_count: 5
http_methods:
  - GET
source-git-commit: fd7dd17f95d1d3f3483c6d25455e1a6f60909474
workflow-type: tm+mt
source-wordcount: '11148'
ht-degree: 1%
---

# APIs de emblema do Adobe Learning Manager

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

Traga as conquistas do aluno para as experiências que você criar. As APIs de medalha do Adobe Learning Manager ajudam a exibir coleções de medalhas, mostrar credenciais obtidas e conectar informações de conquistas com seu portal de aprendizado, plataforma de talentos ou ferramentas de relatório.

Use este guia para entender a configuração da medalha, escolher a API correta do aluno ou administrador, ler informações relacionadas com o `include` e resolver problemas comuns. Os cinco endpoints deste guia recuperam as informações da medalha. A criação e a configuração da medalha são gerenciadas no Adobe Learning Manager.

**Antes de começar:** registre seu aplicativo, obtenha um token de acesso com as permissões necessárias e use o host da API para a região da sua conta.

[Abra a referência da API Swagger para a região da sua conta](#test-in-the-swagger-api-reference).

## Tabela de conteúdos

1. [O que é o recurso de medalhas e quem o configura](#what-is-the-badges-feature-and-who-sets-it-up)
2. [Onde os alunos veem medalhas na interface](#where-do-the-learners-see-badges-on-the-ui)
3. [A família de APIs de medalhas: visão geral](#the-badge-api-family-overview)
4. [Convenções comuns usadas por cada endpoint](#common-conventions-used-by-every-endpoint)
5. [Referência: tabelas de campos de objeto](#reference-object-field-tables)
6. [Ponto de extremidade 1: GET /badges](#endpoint-1-get-badges)
7. [Ponto de extremidade 2: GET /badges/{id}](#get-badges)
8. [Ponto de extremidade 3: GET /users/{userId}/userBadges](#get-user-badges)
9. [Ponto de extremidade 4: GET /users/{userId}/userBadges/{id}](#get-users-userbadges)
10. [Ponto de extremidade 5: GET /users/{userId}/learningObjects/{loId}/userBadges](#get-users-learning-objects)
11. [Por que não há POST/PATCH para medalhas](#why-there-is-no-postpatch-for-badges)
12. [Escopo do administrador vs. escopo do aluno: o que é realmente diferente](#admin-scope-vs-learner-scope-whats-actually-different)
13. [Observações importantes sobre o uso](#important-usage-notes)
14. [Compare os resultados da interface do usuário e da API](#compare-the-ui-and-api-results)
15. [Criar experiências com medalhas](#build-badge-experiences)
16. [Conectar medalhas com dados de aprendizado](#connect-badges-with-learning-data)
17. [Resolver problemas comuns](#resolve-common-issues)
18. [Perguntas frequentes](#faq)

Para obter as chaves JSON exatas e as etapas de expansão de chamada limpa, consulte [Usar include para recuperar informações relacionadas](#use-include-to-retrieve-related-information).

## Referência rápida

| # | Método | Caminho | Recurso | Finalidade | Token do aluno | Token do administrador | `include` | `ids` | Paginação |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | GET | `https://learningmanager.adobe.com/primeapi/v2/badges` | `badge` | Listar o catálogo de medalhas | ✅ | ✅ | ❌ | ✅ (máx. 10) | offset |
| 2 | GET | `https://learningmanager.adobe.com/primeapi/v2/badges/{id}` | `badge` | Obter uma definição de medalha | ✅ | ✅ | ❌ | — | — |
| 3 | GET | `https://learningmanager.adobe.com/primeapi/v2/users/{userId}/userBadges` | `userBadge` | Registros de emblema de lista para um usuário (obtidos quando `dateAchieved` está presente) | ✅ somente para si mesmo | ✅ qualquer usuário | ✅ | ✅ (máx. 10) | Aluno: deslocamento; Administrador: cursor |
| 4 | GET | `https://learningmanager.adobe.com/primeapi/v2/users/{userId}/userBadges/{id}` | `userBadge` | Obter um registro de medalha (obtido quando `dateAchieved` está presente) | ✅ somente para si mesmo | ✅ qualquer usuário | ✅ | — | — |
| 5 | GET | `https://learningmanager.adobe.com/primeapi/v2/users/{userId}/learningObjects/{loId}/userBadges` | `userBadge` | Registros de medalha para um usuário e um objeto de aprendizado (obtidos quando `dateAchieved` está presente) | ❌ | ✅ qualquer usuário | ✅ | ❌ | Admin: cursor |

**Limites de chave:** tamanho de página padrão **10** (algumas listas aceitam até 100 quando `include` não é usado; qualquer solicitação com `include` está limitada a 10) · `ids` max **10** · cada `include` caminho max **7** segmentos separados por pontos · a validação e alguns erros de registro ausente retornam **HTTP 400**; as falhas de função de API retornam **HTTP 401** e outros status pode ocorrer; inspecione os campos status e erro disponíveis juntos.

## O que é o recurso de medalhas e quem o configura?

Uma **Medalha** no Adobe Learning Manager (ALM) é uma credencial digital pequena e compartilhável — um ícone mais um nome — concedida a um aluno como reconhecimento por uma conquista. Os emblemas são uma das **Conquistas** do ALM, juntamente com os Certificados.

As definições de medalha são configuradas por um **Administrador** — nunca pelos alunos nem por meio desta API pública.

### Fluxo de trabalho do administrador

1. **Criar a medalha.**
Na interface do administrador, abra **Medalhas** no painel esquerdo e crie uma medalha nomeando-a e fazendo upload de uma imagem. Nesse ponto, a medalha existe como um objeto independente no catálogo de medalhas da conta; ela ainda não está anexada a nada. Consulte a ajuda do Adobe Learning Manager para obter os formatos e tamanhos de imagem compatíveis.

2. **Anexe a medalha a algo que um aluno possa alcançar.** Um emblema só se torna significativo uma vez vinculado a um de:

   | Anexar destino | Onde está configurado |
   | --- | --- |
   | **Curso** | A configuração **Medalha** na instância do curso (por exemplo, a Instância Padrão) |
   | **Programa de aprendizado** | A configuração da medalha ao editar a instância do programa de aprendizado |
   | **Certificação** | As configurações de conquista da certificação, juntamente com as configurações de certificado |
   | **Nível de habilidade** | Por nível em uma habilidade (veja abaixo) |

   **Níveis de habilidade:** o recurso Habilidades do ALM permite que um administrador defina vários níveis de proficiência em uma habilidade (por exemplo, Nível 1, Nível 2 e Nível 3, ou seus próprios nomes de nível). Uma medalha diferente pode ser anexada a cada nível, para que os alunos progridam visivelmente através de uma “escada de medalhas” à medida que avançam em uma habilidade.

3. **Desative (ou restabeleça) uma medalha.**
O status do ciclo de vida de uma medalha é **Ativo**, **Retirado** ou **Excluído**. Desativação de uma medalha:
   - **não** o exclui;
   - destina-se a impedir que seja aplicado a novos cursos, programas, certificações ou níveis de competências;
   - ainda o retorna aos alunos por meio da API (as chamadas da API do aluno retornam medalhas Ativas e Retiradas).

   Confirme em sua própria conta como a aposentadoria afeta as medalhas que os alunos já mantêm antes de confiar nela em um fluxo de trabalho.

### Como as medalhas são concedidas

As medalhas são concedidas **automaticamente**. Quando um aluno satisfaz a realização subjacente (conclui o curso, o programa ou a certificação ou atinge o nível de habilidade), o ALM cria um registro de **emblema do usuário** para esse aluno. As notificações do aluno dependem das configurações de notificação da sua conta. Este guia não descreve uma ação da API para emitir uma medalha manualmente.

### Crachás externos

O modelo de medalha transporta dois campos, `externalBadgeId` e `externalBadgeProvider`, que vinculam uma medalha ALM a um modelo de medalha em um serviço de emissão de medalha externa. Elas são definidas quando a medalha é conectada a esse serviço. Na implementação atual, esse link é feito por meio do conector Credly. O compartilhamento das medalhas ganhas pelo aluno em uma mochila do Badgr é um recurso separado e não define esses campos.

- **Compartilhamento do Badgr (um recurso separado; não refletido nestes campos).** O Badgr é uma plataforma de Medalhas Abertas de terceiros, parte da Infraestrutura. Um administrador habilita a integração em **Configurações > Geral > Integração do Badgr**. Os alunos usam **Configurar Badgr** para vincular o perfil ALM a uma conta pessoal do Badgr. A integração do Badgr não está disponível em contas do FedRAMP.
- Os emblemas obtidos do ALM podem ser compartilhados com essa “mochila” externa do Badgr para que possam ser exibidos e verificados fora do ALM.
- Esta é uma camada opcional sobre o recurso principal. Isso **não** altera como uma medalha é ganha no ALM, apenas onde pode ser exibida.
- Este guia não aborda uma API para a própria conexão do Badgr; ele é configurado e usado nas interfaces do usuário do ALM e do Badgr.
- `externalBadgeId` e `externalBadgeProvider` podem estar vazios nas respostas da API, inclusive quando o compartilhamento Badgr está habilitado, pois o compartilhamento Badgr não os define. Trate-os como opcionais.

### A gamificação é independente

Os pontos de gamificação e os quadros de classificação são um recurso relacionado, mas independente. O sinalizador `gamificationEnabled` de um usuário controla se pontos/quadros de classificação são mostrados a ele. Não tem **efeito** nas medalhas. As medalhas ainda são exibidas para usuários com gamificação (pontos) desativada.

## Onde os alunos veem medalhas na interface?

### Exibições da medalha do aluno

Os alunos veem suas medalhas na área **Minhas Conquistas** do portal do aluno. O layout exato (quais medalhas são exibidas e como elas são agrupadas) pode variar por conta e versão do Adobe Learning Manager, portanto, compare com o seu próprio portal em vez de depender de um layout fixo.

- As medalhas que o aluno ainda não ganhou ainda aparecem esmaecidas para que os alunos possam ver o que está disponível para trabalhar.
- Os alunos podem baixar medalhas obtidas: individualmente, todas de uma vez como um arquivo zip (**Baixar todas as medalhas**) ou como um PDF de registros de medalhas (**Baixar todos os registros de medalhas**).
- Os downloads de imagem de medalha transportam metadados de medalha que seguem o padrão Abrir medalhas. A ajuda do Adobe Learning Manager declara que não oferece suporte a Medalhas abertas como um recurso, portanto, trate a imagem baixada como uma imagem compartilhável com metadados em vez de uma credencial de Medalhas abertas verificada.

### Outras superfícies

- **Banner de perfil/página inicial:** ícones de emblema menores podem aparecer ao lado do total de pontos do aluno e indicadores de nível de habilidade. Elas continuam aparecendo mesmo quando a parte de pontos/quadro de classificação da gamificação está desativada.
- **Notificações:** os alunos podem ser notificados quando uma medalha é emitida ou atualizada, dependendo das configurações de notificação da conta.

## A família de APIs de medalhas: visão geral

Cinco pontos de extremidade **somente leitura** em dois tipos de recursos:

| # | &amp; Caminho do método | Recurso | Finalidade | Quem pode chamá-lo |
| --- | --- | --- | --- | --- |
| 1 | `GET /badges` | `badge` | Listar cada medalha definida no catálogo de medalhas da conta | Administrador e aluno |
| 2 | `GET /badges/{id}` | `badge` | Obter os detalhes completos de uma definição de medalha específica | Administrador e aluno |
| 3 | `GET /users/{userId}/userBadges` | `userBadge` | Listar todas as medalhas que um usuário específico ganhou | Administrador (qualquer usuário) e Aluno (somente ele) |
| 4 | `GET /users/{userId}/userBadges/{id}` | `userBadge` | Obter os detalhes de um registro de medalha adquirida específico | Administrador (qualquer usuário) e Aluno (somente ele) |
| 5 | `GET /users/{userId}/learningObjects/{loId}/userBadges` | `userBadge` | Liste as medalhas que um usuário específico ganhou para um curso / programa de aprendizado / certificação específico | Somente administrador |

### `badge` vs. `userBadge`

| | `badge` | `userBadge` |
| --- | --- | --- |
| **Representantes** | A *definição* — nome, arte, estado do ciclo de vida — independente de qualquer pessoa | O *fato* de que um aluno específico obteve uma medalha, em uma data específica, em um curso/programa/certificação/nível de habilidade específico |
| **Forma** | Objeto plano (`id`, `name`, imagem, `state`, campos de provedor externo) | Objeto com relações |
| **Relações** | Nenhum | `badge` (a definição), `learner` (o usuário), `model` (o curso/programa/certificação ou nível de habilidade pelo qual foi obtido) |

### Teste na referência da API do Swagger

Abra a referência da região que hospeda sua conta da Adobe Learning Manager. Use o mesmo host regional para solicitações de autorização e API. Se não souber qual região usar, peça ao administrador para confirmar a região de logon da conta.

| Região Conta | Referência da API do Swagger | Host da API |
| --- | --- | --- |
| EUA | [Abrir a referência da API Swagger dos EUA](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| UE | [Abrir a referência de API EU Swagger](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [Abrir a referência de API do Swagger APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| França | [Abrir a referência da API France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

1. Em **Selecionar função**, escolha **Aluno** ou **Administrador** conforme especificado para o ponto de extremidade. Selecione **Autorizar** e entre na conta correspondente. Selecionar uma função na referência de API altera os pontos de extremidade mostrados; isso não concede ao seu aplicativo permissões adicionais.
2. Expanda **medalha** e abra o ponto de extremidade que deseja testar. Insira o caminho e os valores de consulta necessários.
3. Selecione **Experimente!** para enviar a solicitação. Você pode tentar os endpoints disponíveis para sua função e conta. Verifique a **URL da Solicitação**, o valor de **Curl** gerado e o status e o corpo da resposta na mesma página. Confirme se o URL de solicitação usa o host regional da sua conta.
4. Remova todos os tokens de acesso e dados pessoais do URL de solicitação, valor de ondulação ou resposta antes de compartilhá-los.

Todos os cinco endpoints de medalha neste guia são solicitações `GET`. Insira apenas o caminho e os valores de consulta; não envie um corpo de solicitação.

## Convenções comuns usadas por cada endpoint

### Tipo de mídia

Todas as solicitações e respostas usam o tipo de conteúdo JSON:API-style:

```text
application/vnd.api+json;charset=UTF-8
```

- As respostas “Obter uma lista” retornam vários registros; as respostas “Obter uma” retornam um único registro.
- Com `include`, a resposta também transporta os registros relacionados que você solicitou.

### Autenticação e escopos

- Cada chamada requer um **token de portador OAuth** válido.
- As permissões do aplicativo e o usuário conectado do token determinam quais operações estão disponíveis. Use as permissões de aluno ou administrador exigidas pelo ponto de extremidade.
- Os pontos de extremidade 1 a 4 exigem `learner:read` no contexto do aluno ou `admin:read` no contexto do administrador. **O ponto de extremidade 5 requer `admin:read` e não está disponível para os alunos.**

### Limites de taxa

Os valores abaixo são as taxas mostradas na referência da API. Eles são rótulos informativos, não os limites impostos; consulte a nota sobre limites de solicitação na parte superior deste guia.

| Operação | Taxa do aluno mostrada na referência da API | Taxa administrativa mostrada na referência da API |
| --- | --- | --- |
| `GET /badges` | 15 solicitações por minuto | Não publicado na referência da API |
| `GET /badges/{id}` | 20 solicitações por minuto | Não publicado na referência da API |
| `GET /users/{userId}/userBadges` | 21 solicitações por minuto | Não publicado na referência da API |
| `GET /users/{userId}/userBadges/{id}` | 15 solicitações por minuto | Não publicado na referência da API |
| `GET /users/{userId}/learningObjects/{loId}/userBadges` | Não disponível | Não publicado na referência da API |

Solicitações de ritmo abaixo desses valores e lidam com HTTP 429 conforme descrito na parte superior deste guia.

### Paginação

| Parâmetro | Padrão | Notas |
| --- | --- | --- |
| `page[offset]` | `0` | Listas de catálogos de medalhas e listas de medalhas do usuário do aluno. As listas userBadges do administrador o ignoram e usam `page[cursor]` |
| `page[limit]` | `10` | Use 10 para o comportamento portátil. Algumas listas aceitam até 100 quando `include` não é usado; com `include`, o máximo é 10. Teste páginas maiores em sua conta antes de confiar nelas |
| `page[cursor]` | — | Pontos finais da lista de userBadges do administrador (3 e 5). O ponto de extremidade 3 do aluno usa deslocamento. Continue com o cursor retornado e o mesmo usuário, filtros e classificação. Um cursor que não seja um número é tratado como o início da lista |

Use um `page[cursor]` retornado apenas para continuar a sequência de solicitações atual com o mesmo contexto de solicitação. Não é um instantâneo estável garantido, posição salva para uma sincronização posterior ou feed de alterações. Os registros podem mudar durante a página, portanto, elimine a duplicação e verifique novamente os resultados; consulte [Advertência 9](#important-usage-notes). A última página pode ficar vazia mesmo depois de uma página inteira.

### Classificação

| Recurso | Campo Classificar | Valores permitidos | Padrão |
| --- | --- | --- | --- |
| `badge` listas | `name` | `name`, `-name` | `name` (crescente) |
| `userBadge` listas | `dateAchieved` | `dateAchieved`, `-dateAchieved` | `dateAchieved` (crescente — **mais antigo primeiro**) |

> A maioria das interfaces de “conquistas recentes” quer `sort=-dateAchieved`.

### Filtrando por id (`ids`)

- Suportado em `GET /badges` e `GET /users/{userId}/userBadges`.
- Busca um lote conhecido de registros em uma chamada.
- **Máximo de 10 ids** por chamada, contados como valores separados por vírgula (uma id repetida conta novamente). Esse é um limite de lote separado: uma página maior sem inclusão não autoriza mais IDs em um lote.
- Quando `ids` é fornecido, os parâmetros de paginação não são aplicados.
- Em `GET /users/{userId}/userBadges`, use as IDs de prêmio retornadas para o usuário na URL. As solicitações do aluno e as solicitações em lote normais do administrador rejeitam IDs que pertencem a outro usuário com `INCORRECT_FIELD_VALUE`; o acesso do administrador não é permissão para misturar prêmios de diferentes usuários de destino.

### `include`: drill em relações

- **Somente** com suporte nos pontos de extremidade `userBadge` (o recurso `badge` simples não tem nada para incluir).
- Vários caminhos podem ser passados, separados por vírgula: `include=badge,learner,model`
- **Cada caminho pontilhado individual** (por exemplo, `model.skill.levels`) pode ter até **7 segmentos separados por pontos**. O limite se aplica por caminho, não ao valor `include` combinado.
- Escolha caminhos no gráfico de relacionamento real. Cadeias úteis podem exceder três segmentos, por exemplo `model.skill.levels.badge` ou `model.skills.skillLevel.skill`; o limite de sete segmentos não é uma promessa de que todas as cadeias possíveis têm suporte. Consulte [Usar include para recuperar informações relacionadas](#use-include-to-retrieve-related-information).
- Qualquer caminho que não corresponda a uma relação real será **rejeitado imediatamente** — verifique a ortografia e o uso de maiúsculas e minúsculas.

### Usar include para recuperar informações relacionadas

>[!NOTE]
>
>Os exemplos usam IDs de amostra e respostas encurtadas. Substitua IDs pelos valores da sua conta. Os campos disponíveis e informações relacionadas dependem das permissões do chamador e das configurações da conta.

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

**o modelo não é uma chave JSON universal.** Nos pontos de extremidade de Medalha, é uma relação somente em `userBadge`.

Os dados de uma relação podem ser um objeto **{type,id}**, uma matriz desses objetos ou nulo/vazio. Um objeto de vinculação tipo/id não é o objeto relacionado completo. Seus atributos completos, quando retornados, são encontrados pela correspondência de **tipo e id** em incluído, não usando incluído\[0].

#### Comece com uma chamada limpa e expanda deliberadamente

1. Chame o ponto de extremidade com suporte **sem inclusão** e confirme a função/conta, o tipo de dados principal, os atributos necessários e qualquer vínculo de relação realmente retornado.
2. Se o relacionamento desejado estiver ausente, não conclua imediatamente que não existe nenhum registro relacionado. Algumas respostas padrão/parciais omitem o vínculo. Inspect o modelo de recurso na referência sob a **mesma função** e confirme se as publicações de ponto de extremidade incluem.
3. Solicite um nome de relacionamento válido, por exemplo include=model em um userBadge. Mantenha os filtros, a classificação, o tamanho da página e a função existentes inalterados. Use **?include=...** quando não houver parâmetros de consulta; use **\&amp;include=...** quando uma cadeia de caracteres de consulta já existir.
4. Leia o `relationships.<name>.data` do recurso primário. Resolva cada vínculo com a matriz simples incluída pelo par **(type,id)** e, em seguida, leia os atributos do recurso correspondente.
5. Inspect os relacionamentos próprios do recurso correspondente ou sua lista de campos. Estenda o caminho de inclusão original com um ponto e o **próximo nome de relação**, não seu tipo, ID ou nome de atributo.
6. Repita esse procedimento apenas para as informações de que realmente precisa. A profundidade do caminho de inclusão está limitada a sete segmentos; um caminho sintaticamente válido ainda não substitui permissões, dados indisponíveis, restrições de ponto de extremidade ou configuração de recurso.

Os exemplos listam explicitamente os caminhos pai ao lado de caminhos mais profundos para facilitar a leitura. Não confie em uma suposta ordem em incluído. Uma resposta composta mais profunda permanece **plana no nível superior incluída**; o ALM não precisa aninhar o objeto de habilidade completo dentro do objeto skillLevel completo.

#### Gramática de caminho: somente nomes de relacionamento

| Incluir valor | Interpretação |
| --- | --- |
| **medalha,modelo** | Dois relacionamentos irmãos do userBadge principal |
| **model.skill** | Seguir modelo, depois o relacionamento de habilidades do skillLevel incluído |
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
- Uma falha ao carregar um recurso incluído nem sempre produz uma resposta de erro; `included` pode ser parcial. Compare cada vínculo em `data` com `included` antes de confiar no resultado.
- Um modelo com relações não prova, por si só, que **este ponto de extremidade/função** dá suporte à inclusão. Primeiro verifique a tabela de parâmetros de ponto final.
- Não construa pontos finais de acompanhamento pluralizando tipo ou dividindo IDs. Use apenas APIs detalhadas documentadas separadamente para a família de recursos retornada e a função permitida ou um link relacionado compatível. Antes de enviar um token de portador para um URL retornado, imponha sua origem aprovada e a política de autorização.
- Nomes de relação inválidos podem produzir MODEL\_PATH\_DOESNT\_EXIST; caminhos muito profundos podem produzir TOO\_LONG\_MODEL\_PATH. Outras restrições de ponto de extremidade podem falhar como BAD\_REQUEST. Campos de erro reais do Inspect em vez de assumir que cada resposta tem uma propriedade de erro simples.
- Uma inclusão reduz uma página maior permitida para o limite normal de 10 registros. Comece com page\[limit]=10 e mantenha a paginação normal; incluir uma coleção relacionada não é prova de que cada registro relacionado é retornado sem seus próprios limites.
- Trata-se de guias em forma de leitura, não de comprovante de aprendizado concluído, de uma credencial obtida, da qualificação atual ou da permissão para expor os dados publicamente.

#### Mapa de suporte a inclusão do ponto de extremidade da medalha

| Operação | Incluir publicado para | Primeira expansão/caminho mais profundo | Ler a partir do resultado |
| --- | --- | --- | --- |
| GET /badges | Nenhuma função | Nenhuma: as definições de medalha não têm relações | data\[].attributes.name/imageUrl/state |
| GET /badges/{id} | Nenhuma função | Nenhum | data.attributes.name/imageUrl/state |
| GET /users/{userId}/userBadges | Autoadministrador do aluno; Administrador | emblema,modelo; em seguida, um caminho apropriado para o tipo de modelo abaixo | Cada dado\[].relationship.model.data; resolver incluído |
| GET /users/{userId}/userBadges/{id} | Autoadministrador do aluno; Administrador | emblema,modelo; em seguida, um caminho apropriado para o tipo de modelo abaixo | data.relationship.model.data; resolver em incluído |
| GET /users/{userId}/learningObjects/{loId}/userBadges | Somente administrador | medalha,modelo; caminhos de modelo de objeto de aprendizado | Link do modelo de cada prêmio; não somente o emblema configurado |

Uma chamada clean /badges ou /badges/{id} não pode ser expandida para mostrar quem ganhou uma medalha: não há relação inversa ou parâmetro de inclusão nessas operações. Use uma operação userBadge permitida por usuário para dados do prêmio. Não construa include=users ou include=userBadges em uma chamada de definição de medalha.

#### Exemplo de medalha A: chamada de detalhe limpa, não incluir

Use a ID do usuário e a ID do prêmio retornadas para a conta autorizada. O exemplo a seguir mostra uma medalha obtida ao atingir um nível de habilidade. Algumas respostas omitem detalhes da relação até que você as solicite.

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges/48213_1065991_COMPETENCY_279445_1
```

```json
{
  "data": {
    "id": "48213_1065991_COMPETENCY_279445_1",
    "type": "userBadge",
    "attributes": {
      "dateAchieved": "2026-06-02T10:15:00.000Z",
      "modelType": "skillLevel"
    }
  }
}
```

Ler **data.type = userBadge** e **data.attributes.modelType = skillLevel**. Informa a família de modelos de ganhos esperada, mas a resposta acima não contém **nenhum identificador de modelo**. Não extraia uma da ID do prêmio. A lista de campos userBadge diz que o modelo é um relacionamento, portanto, a próxima etapa compatível é include=model.

#### Exemplo de medalha B: pedir o modelo

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges/48213_1065991_COMPETENCY_279445_1?include=model
```

```json
{
  "data": {
    "id": "48213_1065991_COMPETENCY_279445_1",
    "type": "userBadge",
    "attributes": {
      "dateAchieved": "2026-06-02T10:15:00.000Z",
      "modelType": "skillLevel"
    },
    "relationships": {
      "model": {
        "data": {
          "id": "279445_1",
          "type": "skillLevel"
        }
      }
    }
  },
  "included": [
    {
      "id": "279445_1",
      "type": "skillLevel",
      "attributes": {
        "name": "Beginner",
        "level": "1"
      }
    }
  ]
}
```

1. Ler **data.relationship.model.data**: {type: skillLevel, id: 279445_1}.
2. Localize a entrada em **included\[]** cujo tipo é skillLevel e id é 279445_1.
3. Leia o **attributes.name** (Iniciante) e o **attributes.level** (”1”) dessa entrada.
4. Um modelo skillLevel tem uma relação de **habilidade**. Se essa vinculação estiver ausente nesta resposta reduzida, confirme-a na referência skillLevel; não conclua que a habilidade não tem pai apenas de vinculação omitida.

**Não** leia data.attributes.model.name, included.model ou data.relationship.model.attributes.name. A ligação e o recurso relacionado completo são estruturas JSON separadas.

#### Exemplo de medalha C: analisar a habilidade principal e seus níveis

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges/48213_1065991_COMPETENCY_279445_1?include=badge,model,model.skill,model.skill.levels
```

```json
{
  "data": {
    "id": "48213_1065991_COMPETENCY_279445_1",
    "type": "userBadge",
    "attributes": {
      "dateAchieved": "2026-06-02T10:15:00.000Z",
      "modelType": "skillLevel"
    },
    "relationships": {
      "badge": {
        "data": {
          "id": "1065991",
          "type": "badge"
        }
      },
      "model": {
        "data": {
          "id": "279445_1",
          "type": "skillLevel"
        }
      }
    }
  },
  "included": [
    {
      "id": "1065991",
      "type": "badge",
      "attributes": {
        "name": "Cloud Security Fundamentals"
      }
    },
    {
      "id": "279445_1",
      "type": "skillLevel",
      "attributes": {
        "name": "Beginner",
        "level": "1"
      },
      "relationships": {
        "skill": {
          "data": {
            "id": "279445",
            "type": "skill"
          }
        }
      }
    },
    {
      "id": "279445",
      "type": "skill",
      "attributes": {
        "name": "Cloud Security"
      },
      "relationships": {
        "levels": {
          "data": [
            {
              "id": "279445_1",
              "type": "skillLevel"
            },
            {
              "id": "279445_2",
              "type": "skillLevel"
            }
          ]
        }
      }
    },
    {
      "id": "279445_2",
      "type": "skillLevel",
      "attributes": {
        "name": "Advanced",
        "level": "2"
      }
    }
  ]
}
```

Todos os objetos completos são irmãos em **incluídos[]**. Percorra-os da seguinte maneira:

| Etapa | Chave de ligação para ler | Correspondência de dados/incluídos | Valor que você pode ler |
| --- | --- | --- | --- |
| Prêmio para medalha configurada | data.relationship.badge.data | medalha, 1065991 | attributes.name |
| Prêmio até o nível alcançado | dados.relacionamentos.modelo.dados | skillLevel, 279445_1 | attributes.name / nível |
| Nível atingido para habilidade do pai | skillLevel.relationship.skill.data correspondente | skill, 279445 | attributes.name |
| Habilidade principal em seus níveis | skill.relationship.levels.data[] correspondente | cada skillLevel por tipo/id | attributes.name / level de cada nível |

O mesmo skillLevel 279445_1 é o modelo principal e um dos níveis de habilidade. Ele aparece uma vez em incluído neste exemplo; nunca presuma um objeto incluído por ocorrência de relacionamento ou uma ordenação de array específica.

Outro caminho de relação com suporte é **model.skill.levels.badge** (quatro segmentos) para solicitar medalhas configuradas nos níveis de habilidade. Alguns níveis não têm emblema configurado; isso não cria um ou prova que foi ganho. Mantenha os caminhos pai conforme necessário para uma resposta composta clara.

#### Exemplo de medalha D: quando o modelo é um objeto de aprendizado,

Se **attributes.modelType = learningObject** e o tipo de vinculação de modelo retornado for learningObject, resolva esse objeto primeiro e inspecione **attributes.loType**. Cursos, programas de aprendizado e certificações compartilham o tipo de recurso learningObject. Eles não têm uma relação de habilidade singular de skillLevel.

| Modelo pretendido | Próximos caminhos válidos | Não é a mesma coisa |
| --- | --- | --- |
| skillLevel | model.skill; model.skill.levels; model.skill.levels.badge | modelType não é um segmento de relação |
| learningObject | model.skills; model.skills.skillLevel; model.skills.skillLevel.skill | model.skill não é a coleção de tags de habilidade do OA |

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges/48213_1067320_COURSE_3750881_4186917?include=badge,model
```

Use a primeira solicitação para identificar o registro vinculado do prêmio. Para uma medalha obtida por meio de um curso, programa de aprendizado ou certificação, use a ID retornada desse prêmio antes de solicitar os relacionamentos do objeto de aprendizado abaixo.

```text
include=badge,model,model.skills,model.skills.skillLevel,model.skills.skillLevel.skill
```

Para um objeto de aprendizado incluído, o nome para exibição fica em **attributes.localizedMetadata\[].name**, não em um attribute.name simples. Para uma lista de prêmios mista, ramifique em cada tipo/vínculo de modelo real; não assuma que um caminho mais profundo seja significativo para cada prêmio. Uma validade mais profunda do gráfico do caminho não garante um valor preenchido para cada registro, recurso ou função.

### Relações/atributos “impostos”

- Um campo marcado como **\[imposto]** ainda pode ter um valor vazio ou apontar para informações que não estejam disponíveis para o chamador. Verifique a relação retornada e o registro `included` correspondente antes de ler os atributos relacionados.
- **Nem `badge` nem `userBadge` tem campos obrigatórios.**
- Se um `model` de `userBadge` for resolvido como um objeto de aprendizado completo (curso/programa/certificação), vários dos campos de *desse* objeto serão aplicados — consulte a [tabela Objeto de aprendizado](#learning-object-key-fields).

### Respostas de erro

Verifique o status da resposta e as informações de erro retornadas com a solicitação. Os detalhes do erro podem aparecer em `code`, `title`, `source.info` ou `meta`; nem todas as respostas contêm os mesmos campos. Corresponda a mensagem às etapas abaixo.

Erros de solicitação de validação normalmente usam HTTP 400, e verificações de função de API usam HTTP 401. As falhas de serviço podem retornar outros status, incluindo HTTP 503; não classifique cada 5xx como uma resposta somente de gateway. Inspect o status HTTP real e os campos de erro disponíveis.

>[!IMPORTANT]
>
>Corrija falhas de validação identificáveis antes de tentar novamente. Um HTTP 400 genérico por si só não identifica a causa; inspecione a mensagem e a configuração de destino em vez de assumir que cada falha é permanente.

#### Referência de código de erro

Use os nomes de erro abaixo quando estiverem presentes na resposta. As etapas também se aplicam quando o mesmo problema é descrito como uma mensagem.

#### Problema de logon ou token de acesso (`UNAUTHORIZED_ACCESS`, HTTP 401)

1. Verifique se a solicitação inclui `Authorization: Bearer <access-token>` e se o token pertence à conta regional correta. Atualize um token expirado por meio do fluxo OAuth suportado.
2. Um token cujas permissões concedidas não correspondem à função exigida pelo ponto de extremidade também foi rejeitado com HTTP 401. Peça ao **Administrador de Integração** para abrir **Aplicativos**, selecionar o aplicativo e verificar suas permissões de aluno ou administrador. Peça ao **Administrador** para confirmar que a pessoa que autoriza o aplicativo tem a função necessária e uma conta ativa.
3. Ligue para `GET /user` com o token para confirmar o usuário conectado antes de repetir a solicitação original. Um autor não precisa alterar o conteúdo do curso para resolver um problema de token.

#### O registro está indisponível (`OBJECT_DOESNT_EXIST`, HTTP 400)

1. Verifique o host e a conta regionais e copie a ID de uma resposta de lista autorizada. Use a ID completa e o tipo de recurso correto. Um registro ausente ou oculto retorna HTTP 400 em vez de 404.
2. Peça ao **administrador** para confirmar se o usuário ou a medalha existe na conta e se o aluno tem o acesso pretendido.
3. Peça ao **Autor** para confirmar se o conteúdo vinculado à medalha foi publicado e se a instância pretendida está disponível. Se o registro for intencionalmente excluído ou desativado, use o registro disponível apropriado em vez de tentar novamente a mesma ID.

#### O usuário e o registro não correspondem (`USER_MISMATCH`, `INCORRECT_FIELD_VALUE` ou uma mensagem de propriedade)

1. Use `GET /user` para identificar o chamador atual. Para autoacesso somente do aluno, use essa ID de usuário. Para uma solicitação do administrador, confirme se o registro da medalha pertence ao usuário no URL.
2. Peça ao **Administrador** para confirmar o aluno pretendido em **Usuários** e a conquista desse aluno. Copie as IDs de registro da API de leitura específica do usuário apropriada em vez de criá-las.
3. Corrija o par usuário/registro e tente novamente. Uma alteração de função de autor ou interface não pode remover a restrição somente automática para tokens do aluno.

#### Um valor ou tipo de dados não é aceito (`FIELD_TYPE_INCORRECT`, `INCORRECT_FIELD_VALUE` ou HTTP 400)

1. Verifique o nome do parâmetro, a capitalização, os valores permitidos e o formato na tabela de pontos finais. Enviar um número como número e IDs como cadeias de caracteres.
2. Se o valor vier da configuração da conta, peça ao **Administrador** para confirmar as opções permitidas. Se se referir a um curso, módulo, habilidade ou instância, peça ao **Autor** para verificar se o item está configurado como esperado.
3. Recupere novas IDs por meio da API de leitura apropriada e tente novamente depois que a solicitação for corrigida. Não altere as configurações da conta não relacionada para fazer um passe de valor inválido.

#### Um caminho de informações relacionadas não está disponível (`MODEL_PATH_DOESNT_EXIST`)

1. Remova `include` e confirme se a chamada básica foi bem-sucedida. Verifique se o ponto de extremidade e a função oferecem suporte a `include`.
2. Use os relacionamentos de resposta e o modelo na referência da API Swagger para adicionar um relacionamento de cada vez. Use apenas nomes de relação, não `data`, `included`, nomes de atributo ou IDs.
3. Se o caminho for válido, mas um valor relacionado estiver vazio, peça ao **Autor** para verificar a habilidade, medalha, instância ou associação de conteúdo aplicável. Peça ao **Administrador** para verificar o acesso. Uma alteração de configuração não pode tornar válido um nome de relação sem suporte.

#### Um caminho de inclusão é muito longo (`TOO_LONG_MODEL_PATH`)

1. Conte os nomes das relações separadas por ponto em cada caminho de inclusão separado por vírgula. Mantenha cada caminho dentro de sete segmentos.
2. Divida uma solicitação longa em uma inclusão menor e uma chamada de detalhes suportada separadamente. Mantenha a mesma conta e permissões de usuário.
3. Nenhuma alteração na interface do administrador ou autor é necessária para o comprimento do caminho. Confirme o acesso separadamente se a solicitação mais curta ainda não puder recuperar o item relacionado.

#### Foram fornecidas muitas IDs (`BAD_REQUEST`; mensagem: o número máximo de IDs que podem ser transmitidas por vez é 10)

1. Contar as IDs enviadas, incluindo as duplicatas. Mantenha cada solicitação em no máximo 10 IDs e use o formato exato separado por vírgulas exigido pelo endpoint.
2. Remova entradas vazias, colchetes ou aspas de listas de consultas separadas por vírgula.
3. Divida pesquisas maiores em lotes. Nenhuma configuração de administrador ou autor aumenta esse limite de solicitações.

#### O tamanho de página solicitado é muito grande (`PAGE_LIMIT_OVER_MAX`)

1. Defina `page[limit]=10` e tente novamente. Qualquer solicitação com `include` está limitada a 10 registros por página.
2. Mantenha a mesma função, os mesmos filtros e os valores de continuação compatíveis ao ler as páginas subsequentes. Verifique a referência da API do Swagger antes de usar uma página maior sem `include`.
3. Nenhuma configuração de conteúdo precisa ser alterada por um administrador ou autor. Para limitação persistente ou limites, peça ao **Administrador de Integração** para verificar o tráfego do aplicativo e entrar em contato com o suporte da Adobe Learning Manager quando necessário.

#### O método ou cabeçalhos não são aceitos (HTTP 400; outros status HTTP também podem ocorrer)

HTTP 400 pode usar os títulos exatos `Method Not Supported` ou `Unsupported Media Types`. Um status diferente não identifica por si só qual serviço o retornou.

1. Verifique se cada solicitação de Medalha usa `GET` e se o cabeçalho `Accept` permite `application/vnd.api+json`. Não envie um corpo de solicitação.
2. Verifique o URL em relação à tabela de pontos de extremidade, incluindo as IDs de usuário e de registro.
3. Não é necessário alterar o conteúdo do autor ou administrador. Peça ao **Administrador de Integração** para verificar um proxy ou middleware somente se ele estiver regravando o método ou cabeçalhos.

#### As solicitações estão sendo limitadas (HTTP 429)

1. Pausar solicitações e seguir `Retry-After` quando for retornado. Consulte [Limites de taxa](#rate-limits) para conhecer os limites do aluno que se aplicam a cada ponto de extremidade.
2. Peça ao **Administrador de Integração** para verificar trabalhos paralelos, sondagem repetida e outros aplicativos usando a mesma conta. Reduza solicitações paralelas e use paginação ou lotes dentro dos limites aceitos.
3. Tente novamente com um atraso limitado. Um autor não precisa alterar o conteúdo de aprendizado.

#### Não foi possível concluir a solicitação (`ERROR_OTHER`, `ERROR_INTERNAL` ou HTTP 5xx)

1. Registre o status da resposta, a mensagem de erro e qualquer ID de solicitação. Remova tokens, segredos, URLs assinados e dados pessoais antes de compartilhar diagnósticos.
2. Para uma resposta HTTP 5xx, tente novamente após uma breve espera limitada. Para um HTTP 400 com um título de erro genérico, inspecione o destino e as informações disponíveis. Corrija os erros de solicitação identificados; investigue uma falha inexplicada antes de repeti-la.
3. Peça ao **Administrador** para verificar o registro de destino e ao **Autor** para verificar o conteúdo relacionado quando a mensagem identificar um problema de conteúdo. Se o problema continuar, entre em contato com o suporte da Adobe Learning Manager com a solicitação e a resposta ocultas.

#### O aprendizado foi concluído, mas falta um emblema obtido

1. Confirme as IDs do aluno e do objeto de aprendizado e verifique o `userBadges` do aluno em vez da lista de crachás da conta. No ponto de extremidade por objeto de aprendizado (Ponto de extremidade 5), a ID do objeto de aprendizado deve incluir seu prefixo de tipo e um aluno sem prêmio para esse objeto de aprendizado receberá um erro HTTP 400, não uma lista vazia. Nos outros pontos finais, uma lista vazia de êxitos significa que nenhum prêmio correspondente foi retornado.
2. Peça ao **administrador** para abrir **Medalhas** e confirmar a medalha e, em seguida, verifique o aluno e o curso pretendido ou a instância do Programa de Aprendizado. Confirme se a medalha foi configurada para a instância correta e quando foi anexada.
3. Peça ao **Autor** para verificar os requisitos de conclusão do curso ou o nível de habilidade associado à conquista. Confirme a conclusão real do aluno. A medalha anexada após a conclusão de um aluno do curso é atribuída a esse aluno dependendo do comportamento da sua conta; confirme com um aluno em teste. Não crie um prêmio alterando a solicitação de leitura.

#### Um URL de asserção retorna JSON em vez de uma imagem ou PDF de medalha

1. Use `assertionUrl` para obter informações sobre o prêmio. Use a `imageUrl` da medalha incluída somente para sua arte configurada; não é necessariamente uma medalha para download específica do aluno.
2. Peça ao **administrador** para verificar a medalha obtida do aluno na experiência do aluno e usar o fluxo de trabalho de download ou exportação de medalha suportado. Se um provedor externo for usado, confirme se a opção de conexão e compartilhamento está disponível.
3. Não altere a extensão do URL. Nenhuma alteração de conteúdo do Autor é necessária para corrigir uma suposição de download de JSON versus arquivo.

### Exemplos de resposta

Use o status HTTP e todos os detalhes da resposta para escolher as etapas apropriadas de solução de problemas. O exemplo abaixo mostra uma resposta de erro. Uma resposta vazia bem-sucedida não precisa ser analisada como JSON.

```json
{
  "status": "BAD_REQUEST",
  "code": "OBJECT_DOESNT_EXIST",
  "title": "Object doesn't exist",
  "source": {"info": "6210"}
}
```

## Referência: tabelas de campos de objeto

Glossário compartilhado para cada campo e relacionamento entre os cinco endpoints. As seções de ponto de extremidade se referem aqui.

### Medalha: campos

| Campo | Exemplo de valor | Significado |
| --- | --- | --- |
| `id` | `6210` | Identificador exclusivo desta definição de medalha |
| `type` | `badge` | Sempre `badge` |
| `name` | `Cloud Security Fundamentals` | Nome de exibição, exibido para administradores e alunos |
| `imageUrl` | `https://cdn.example.adobelearningmanager.com/badges/6210.png` | URL hospedado da arte da medalha |
| `state` | `Active` | Status do ciclo de vida — `Active` (ainda anexável/acessível), `Retired` (não mais anexável recentemente) ou `Deleted`. As chamadas do aluno retornam apenas `Active` e `Retired` medalhas. Chamadas de administrador podem retornar todos os status |
| `externalBadgeId` | *(vazio, a menos que vinculado)* | A ID do modelo de medalha no serviço de medalha externa conectada; presente apenas se a medalha estiver vinculada a esse serviço |
| `externalBadgeProvider` | *(vazio, a menos que vinculado)* | Nome do serviço de medalha externa ao qual a medalha está vinculada (por exemplo, Credly); vazio se não estiver vinculado externamente. O compartilhamento do Badgr não define este campo |

Relações: **nenhuma**. Campos aplicados: **nenhum**.

### UserBadge: campos

| Campo | Exemplo de valor | Significado |
| --- | --- | --- |
| `id` | `48213_1067320_COURSE_3750881_4186917` | Identificador exclusivo deste registro de medalha obtida. **Uma cadeia de caracteres composta, não um número sequencial** — veja a observação abaixo |
| `type` | `userBadge` | Sempre `userBadge` |
| `assertionUrl` | `https://cdn.example.adobelearningmanager.com/assertions/48213_1067320_COURSE_3750881_4186917.json` | URL da afirmação Open Badges JSON que descreve o prêmio; não é uma imagem de medalha feita bake ou URL de download de PDF. O acesso e a verificação independente dependem do emitente/prestador |
| `dateAchieved` | `2026-06-02T10:15:00.000Z` | Quando o aluno ganhou a medalha (ISO 8601, UTC). Um registro sem esse valor representa uma medalha que o aluno ainda não ganhou |
| `expiryDate` | *(omitido quando nenhum valor é retornado)* | Data de expiração do prêmio quando fornecida; não inferir uma política de expiração de um valor ausente |
| `modelType` | `learningObject` | Como a medalha foi obtida: `learningObject` (curso, programa de aprendizado ou certificação) ou `skillLevel` (atingindo um nível em uma Habilidade) |

Campos aplicados: **nenhum**.

#### Sobre o formato de ID `userBadge`

A ID é composta por vários segmentos unidos em sublinhado. Dois exemplos ilustrativos:

| Exemplo de id | Ganho até |
| --- | --- |
| `48213_1067320_COURSE_3750881_4186917` | Um curso |
| `48213_1065991_COMPETENCY_279445_1` | Um nível de habilidade |

- O **primeiro segmento** é a ID de usuário do aluno.
- Partway through é um **marcador de tipo** — `COURSE`, `LP` (Programa de Aprendizado), `CERTIFICATION` ou `COMPETENCY` (Nível de Habilidade) — mais granular que `modelType`.
- Os segmentos restantes são números de referência cuja contagem e significado diferem por tipo.

**Tratar toda a identificação como uma cadeia de caracteres.**

- Use a ID completa exatamente como é retornada. Suas partes individuais não são compatíveis como uma maneira de criar IDs para outras solicitações.
- Não há garantia de que os números de referência inseridos correspondam às IDs públicas usadas em outros locais (por exemplo, na relação `model`).
- O formato poderia mudar sem aviso prévio.

Use-o apenas para identificar e solicitar novamente o mesmo registro (por exemplo, em `GET /users/{userId}/userBadges/{id}`). Não divida para extrair uma ID do curso, ID da habilidade ou ID da medalha para outras chamadas de API.

### UserBadge: relacionamentos

| Relacionamento | Resolve para | Significado |
| --- | --- | --- |
| `badge` | `badge` | A qual definição de medalha (nome/arte) este prêmio se refere |
| `learner` | `user` | Qual aluno ganhou |
| `model` | `learningObject` **ou** `skillLevel` | O curso/programa/certificação, ou nível de habilidade, pelo qual a medalha foi obtida. Verifique o campo irmão `modelType` para saber qual forma esperar |

### Aluno (usuário): campos de chave retornados com `include=learner`

| Campo | Exemplo de valor | Significado |
| --- | --- | --- |
| `id` | `48213` | Identificador exclusivo do usuário |
| `type` | `user` | Sempre `user` |
| `name` | `Jordan Lee` | Nome para exibição |
| `email` | `jordan.lee@example.com` | Endereço de e-mail |
| `avatarUrl` | `https://.../avatar.png` | URL da imagem do perfil |
| `roles` | `["Learner"]` | Funções mantidas - Administrador, Autor, Gerente, Aluno, Administrador de integração (podem ser mais de um) |
| `state` | `ACTIVE` | Valor do ciclo de vida do usuário retornado; preservar sua caixa em vez de copiar rótulos de estado de definição de medalha |
| `userType` | `Internal` | `Internal` ou `External` |
| `userUniqueId` | `E1234567` | A ID exclusiva da organização para essa pessoa (por exemplo, ID do funcionário) |
| `pointsEarned` / `pointsRedeemed` | `1200` / `300` | Totais de gamificação retornados; uma configuração de exibição desabilitada sozinha não estabelece que os campos estão ausentes |
| `gamificationEnabled` | `true` | Se os pontos/quadro de classificação estão ativados para este usuário |
| `profile` | `Sales` | Perfil/segmento organizacional |
| `bio` | *(texto livre)* | Biografia autoescrita, se definida |
| `uiLocale` / `contentLocale` | `en_US` | Idioma preferencial para a interface/conteúdo do ALM |
| `timeZoneCode` | *(código retornado)* | Código de fuso horário ALM registrado de uma resposta de usuário autorizado; não inferir seu valor de um nome para exibição |
| `lastLoginDate` | `2026-07-18T09:00:00.000Z` | Hora do último logon |
| `preferredResolution` | `1080px` | Resolução preferida de reprodução de vídeo |
| `fields` / `metadata` | *(objeto)* | Campos/atributos de usuário personalizados definidos pela conta |
| `manager` | *(relação)* → `user` | O gerente desta pessoa, se atribuído |
| `account` | *(relação)* → `account` | A conta do ALM à qual este usuário pertence |

Campos aplicados: **nenhum**.

### Habilidade: campos

Relevante quando a `model` de uma medalha é resolvida por meio de um Nível de Habilidade.

| Campo | Exemplo de valor | Significado |
| --- | --- | --- |
| `id` | `410` | Identificador exclusivo da habilidade |
| `type` | `skill` | Sempre `skill` |
| `name` | `Spreadsheet Analysis` | Nome para exibição |
| `description` | *(texto livre)* | Descrição de autoria do administrador |
| `state` | `Active` | `Active` ou `Retired` |
| `levels` | *(relacionamento)* → lista de `skillLevel` | Cada nível de proficiência definido nessa habilidade |

### Nível de habilidade: campos

| Campo | Exemplo de valor | Significado |
| --- | --- | --- |
| `id` | `410_2` | Identificador de recursos de habilidade e nível; use o valor retornado pela API de habilidade |
| `type` | `skillLevel` | Sempre `skillLevel` |
| `name` | `Advanced` | Nome para exibição |
| `level` | `"2"` | Identificador de nível com valor de sequência de caracteres em sua habilidade |
| `maxCredits` | `30.0` | Máximo de créditos concedidos para atingir este nível |
| `skill` | *(relação)* → `skill` | Habilidade principal |
| `badge` | *(relação)* → `badge` | A medalha (se houver) anexada a este nível |

### Habilidade do objeto de aprendizado: campos

O link entre um curso/programa/certificação e uma tag de habilidade nele.

| Campo | Exemplo de valor | Significado |
| --- | --- | --- |
| `id` | `course:77341_410` | Identificador de habilidade do objeto de aprendizado retornado pelo relacionamento de habilidade do objeto de aprendizado |
| `type` | `learningObjectSkill` | Sempre `learningObjectSkill` |
| `credits` | `10.0` | Créditos que este objeto de aprendizado contribui para a habilidade |
| `learningObjectId` | *(cadeia de caracteres quando fornecida)* | Identificador de objeto de aprendizado associado; usar valores retornados em vez de inventar um formato |
| `skillLevel` | *(relação)* → `skillLevel` | Para qual nível de habilidade a conclusão deste objeto de aprendizado conta |

### Objeto de aprendizado: campos de chave

Curso/programa de aprendizado/certificação, relevante quando a `model` de uma medalha é resolvida como uma. A lista de campos completa pertence à documentação separada da API do objeto de aprendizado do ALM; os campos mais relevantes são:

| Campo / relacionamento | Exemplo de valor | Significado | Aplicado? |
| --- | --- | --- | --- |
| `id` | `course:77341` | Identificador de objeto de aprendizado público com seu prefixo de tipo | — |
| `type` | `learningObject` | Sempre `learningObject` (tipo específico em `loType`) | — |
| `loType` | `course` | `course`, `learningProgram`, `certification` ou `jobAid` | — |
| `imageUrl` | *(URL)* | Imagem de miniatura | — |
| `state` | `Published` | `Published` ou `Expired` | — |
| `dateCreated` / `datePublished` | *(data)* | Quando criado/publicado | — |
| `duration` | `3600` | Duração total em segundos (atualmente a duração combinada de módulos de ritmo individualizado) | — |
| `authorNames` | `["Jane Author"]` | Nomes dos autores | — |
| `uniqueId` | *(texto)* | O próprio código de referência da organização para este item | — |
| `localizedMetadata` | *(matriz, uma entrada por idioma)* | Onde o nome de exibição, a descrição e a visão geral realmente ficam. **Não há nenhum campo `name` simples** — leia a entrada correspondente à localidade desejada (ou ao padrão da conta) | — |
| `catalogs` | `["Onboarding"]` | Catálogos aos quais este item pertence | **Sim** |
| `catalogLabels` | *(matriz)* | Etiquetas/etiquetas de catálogo personalizado | **Sim** |
| `sections` | *(matriz, somente programas de aprendizado)* | Seções ordenadas que compõem um programa de aprendizado | **Sim** |
| `authors` | *(relacionamento)* → lista de `user` | Os autores | Não |
| `skills` | *(relacionamento)* → lista de `learningObjectSkill` | Habilidades marcadas neste item. Para um Programa de Aprendizado ou Certificação, este **já agrega** as habilidades de cada subitem, sem a necessidade de guiar cada subLO | Não |
| `instances` | *(relacionamento)* → lista de `learningObjectInstance` | Instância(s) deste item (por exemplo, programações diferentes do mesmo curso) | **Sim** |
| `subLOs` | *(relacionamento)* → lista de `learningObject` | Itens filho (por exemplo, cursos dentro de um programa de aprendizado) | **Sim** |

>[!NOTE]
>
>loType` can be `jobAid` elsewhere in the ALM API, but this guide covers badges earned through `course`, `learningProgram`, or `certification` only. The per-learning-object badge endpoint (Endpoint 5) rejects `jobAid&grave; IDs.

## Ponto de extremidade 1: GET /badges

| | |
| --- | --- |
| **Finalidade** | Liste cada medalha no catálogo de medalhas da conta (nome, arte, estado do ciclo de vida, não quem a ganhou) |
| **URL** | `GET https://learningmanager.adobe.com/primeapi/v2/badges` |
| **Quem pode chamá-lo** | Tokens de aluno e administrador |
| **Retorna** | Lista de registros de [Medalha](#badge-fields) |
| **`include`** | ❌ Sem suporte (emblema sem relações) |

### Parâmetros de consulta

| Parâmetro | Tipo | Obrigatório | Padrão | Notas |
| --- | --- | --- | --- | --- |
| `page[offset]` | número inteiro | Não | `0` | Índice inicial da página |
| `page[limit]` | número inteiro | Não | `10` | Padrão 10. Páginas maiores (até 100) podem ser aceitas nesta lista; este guia usa 10 para comportamento portátil |
| `sort` | cadeia de caracteres | Não | `name` | `name`, `-name` |
| `ids` | matriz | Não | — | IDs de emblema separados por vírgula; **max 10**. Os parâmetros de paginação não são aplicados quando `ids` é fornecido |

### Solicitação de exemplo

```http
GET https://learningmanager.adobe.com/primeapi/v2/badges?page[limit]=10&sort=-name
Authorization: Bearer <token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Resposta

Uma lista de registros de Medalha com os campos: `id`, `type`, `name`, `imageUrl`, `state`, `externalBadgeId`, `externalBadgeProvider`.

### Administrador vs. Aluno

- Os atributos retornados são **idênticos** para ambas as funções.
- As chamadas de **contexto-aluno** retornam apenas medalhas cujo `state` seja `Active` ou `Retired`.
- As chamadas de **contexto de administrador** **não são filtradas por estado** e também podem retornar `Deleted` medalhas. Manipular cada valor `state` em sua integração (consulte [Advertência 4](#important-usage-notes)).

### Resolver um erro de solicitação

1. Verifique os detalhes do erro e siga as etapas correspondentes em [Respostas de erro](#error-responses). Confirme o token, a região, o usuário e a ID de registro.
2. Peça ao administrador para abrir Medalhas e confirmar as definições da medalha e seu status atual.
3. Nenhuma alteração do autor é necessária para erros de paginação, classificação ou formato de ID do catálogo.

### Possíveis erros

`UNAUTHORIZED_ACCESS` (token incorreto/ausente); `BAD_REQUEST` (mensagem: O número máximo de ids que podem ser aprovadas por vez é 10) (mais de 10 valores em `ids`). Consulte [Referência de código de erro](#error-code-reference).

## Ponto de extremidade 2: obter uma medalha por ID {#get-badges}

**`GET /badges/{id}`**

| | |
| --- | --- |
| **Finalidade** | Detalhes completos de um único emblema: nome, URL da imagem, estado atual |
| **URL** | `GET https://learningmanager.adobe.com/primeapi/v2/badges/{id}` |
| **Quem pode chamá-lo** | Tokens de aluno e administrador |
| **Retorna** | Um único registro de [Medalha](#badge-fields) |
| **`include`** | ❌ Sem suporte |

### Parâmetros de caminho

| Parâmetro | Tipo | Obrigatório | Notas |
| --- | --- | --- | --- |
| `id` | cadeia de caracteres | Sim | A ID da medalha |

### Solicitação de exemplo

```http
GET https://learningmanager.adobe.com/primeapi/v2/badges/6210
Authorization: Bearer <token>
```

### Filtragem de estado

A pesquisa de registro único segue a mesma regra de estado do ponto de extremidade da lista (consulte [Advertência 4](#important-usage-notes)):

- **Token do aluno:** uma definição excluída não está disponível. Ao contrário do ponto de extremidade da lista, esta pesquisa de ID única retorna HTTP 400 `OBJECT_DOESNT_EXIST` com título `Object doesn't exist` quando a definição solicitada está ausente ou filtrada.
- **Token do administrador:** a medalha é retornada em qualquer `state`.

### Resolver um erro de solicitação

1. Verifique os detalhes do erro e siga as etapas correspondentes em [Respostas de erro](#error-responses). Confirme o token, a região, o usuário e a ID de registro.
2. Peça ao administrador para abrir as medalhas e confirmar se a ID da medalha pertence a esta conta.
3. Use uma ID de medalha da lista de contas; uma ID de prêmio userBadge é um identificador diferente.

### Possíveis erros

| Cenário | Código de erro | Status do HTTP |
| --- | --- | --- |
| A ID no caminho não existe | `OBJECT_DOESNT_EXIST` | **400** (não 404) |
| Token ausente/inválido | `UNAUTHORIZED_ACCESS` | 401 |

## Ponto de extremidade 3: listar registros de crachás de um usuário {#get-user-badges}

| | |
| --- | --- |
| **Finalidade** | Liste os registros de medalha de um usuário em toda a conta (cursos, programas de aprendizado, certificações e níveis de habilidade combinados em uma lista). Os emblemas obtidos têm um valor `dateAchieved`. A lista também pode conter medalhas que o usuário ainda não ganhou; consulte [Registros ganhos e ainda não ganhos](#earned-and-not-yet-earned-records) |
| **URL** | `GET https://learningmanager.adobe.com/primeapi/v2/users/{userId}/userBadges` |
| **Quem pode chamá-lo** | Administrador (qualquer `userId`); Aluno (**próprio `userId` somente** — rigidamente aplicado) |
| **Retorna** | Lista de registros de [UserBadge](#userbadge-fields) |
| **`include`** | ✅ `badge`, `learner`, `model` (e caminhos mais profundos) |

### Parâmetros de caminho

| Parâmetro | Tipo | Obrigatório | Notas |
| --- | --- | --- | --- |
| `userId` | cadeia de caracteres | Sim | O usuário cujos registros de medalha você deseja |

### Registros ganhos e ainda não ganhos

Tratar um registro `userBadge` como **obtido somente quando `dateAchieved` tem um valor**. Os endpoints do `userBadges` também retornam registros de medalhas que o usuário ainda não ganhou. Eles retornam como registros comuns sem um valor `dateAchieved`:

- uma inscrição que ainda está em andamento, em um curso ou instância do programa de aprendizado que tem uma medalha anexada;
- um nível de habilidade com uma medalha anexada.

Filtre por `dateAchieved` em seu aplicativo quando precisar apenas de medalhas obtidas. A mesma regra se aplica a `GET /users/{userId}/userBadges/{id}` e à lista de objetos de aprendizado no Ponto de Extremidade 5.

### Parâmetros de consulta

| Parâmetro | Tipo | Obrigatório | Padrão | Notas |
| --- | --- | --- | --- | --- |
| `include` | cadeia de caracteres | Não | — | Consulte o detalhamento de relacionamento abaixo |
| `page[offset]` | número inteiro | Não | `0` | Somente função do aluno: iniciando índice. A função de administrador a ignora |
| `page[limit]` | número inteiro | Não | `10` | Use 10 com `include` (o máximo quando `include` é usado). Páginas maiores podem ser aceitas sem `include` |
| `page[cursor]` | cadeia de caracteres | Não | — | Somente função de administrador: cursor de continuação, não é uma posição salva para uma sincronização posterior |
| `sort` | cadeia de caracteres | Não | `dateAchieved` | `dateAchieved`, `-dateAchieved` |
| `ids` | matriz | Não | — | IDs de userBadge específicas; **max 10**. Os parâmetros de paginação não são aplicados quando `ids` é fornecido |

### Perfuração a três níveis de profundidade

`model` está **vinculado**, portanto o caminho de inclusão útil depende de `modelType`.

**A. Obtido por um nível de habilidade (`modelType = "skillLevel"`)**

```text
include=badge,learner,model,model.skill,model.skill.levels
```

Resolve: medalha → aluno → o nível de habilidade alcançado → a habilidade pai daquele nível → cada nível sob aquela habilidade (permite “você está no Nível 2 de 4, aqui está o que vem a seguir”).

**B. Obtido por meio de um curso/programa de aprendizado/certificação (`modelType = "learningObject"`)**

```text
include=badge,learner,model,model.skills,model.skills.skillLevel
```

Resolve: medalha → aluno → o objeto de aprendizado concluído → as habilidades marcadas nele → o nível de habilidade creditado por cada tag de habilidade.

### Solicitação de exemplo

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges?include=badge,learner,model&sort=-dateAchieved&page[limit]=10
Authorization: Bearer <token>
```

### Resposta

Uma lista de registros de UserBadge. Com `include=badge,learner,model`, a resposta também transporta todos os registros de Medalha, Aluno (usuário) e Modelo (cada um `learningObject` ou `skillLevel`, por `modelType`), usando a seção [Referência: tabelas de campos de objeto](#reference-object-field-tables).

### Administrador vs. Aluno

- Forma de atributo idêntica.
- **Token do aluno:** somente sua própria ID de usuário no caminho. Qualquer outro erro de id →, mesmo com um token válido.
- **Token de administrador:** solicite um usuário existente na conta. Uma lista de prêmios vazia não estabelece que o usuário existe; confirme o usuário por meio de `GET /users/{id}` antes de interpretar o resultado.
- Lotes de alunos e administradores normais exigem que cada ID de prêmio fornecida pertença ao usuário na URL; um lote incompatível retorna `INCORRECT_FIELD_VALUE`.

### Resolver um erro de solicitação

1. Verifique os detalhes do erro e siga as etapas correspondentes em [Respostas de erro](#error-responses). Confirme o token, a região, o usuário e a ID de registro.
2. Peça ao administrador para confirmar o aluno e a medalha.
3. Peça ao autor para verificar a instância do curso pretendido ou a realização do nível de habilidade e a conclusão real quando um prêmio estiver ausente.

### Possíveis erros

`USER_MISMATCH` · `BAD_REQUEST` (mensagem: O número máximo de ids que podem ser aprovadas por vez é 10) · `MODEL_PATH_DOESNT_EXIST` / `TOO_LONG_MODEL_PATH` (incorreto `include`) · `UNAUTHORIZED_ACCESS`. Consulte [Referência de código de erro](#error-code-reference).

## Ponto de extremidade 4: obtenha um registro de medalha para um usuário {#get-users-userbadges}

| | |
| --- | --- |
| **Finalidade** | Um registro específico de medalha auferida em detalhes completos |
| **URL** | `GET https://learningmanager.adobe.com/primeapi/v2/users/{userId}/userBadges/{id}` |
| **Quem pode chamá-lo** | Administrador (qualquer usuário); Aluno (somente ele, como Ponto de extremidade 3) |
| **Retorna** | Um único registro de [UserBadge](#userbadge-fields) |
| **`include`** | ✅ `badge`, `learner`, `model`, mais caminhos mais profundos de `model` (por exemplo, `model.skill`) |
| **Paginação/classificação** | Nenhum (registro único) |

### Parâmetros de caminho

| Parâmetro | Tipo | Obrigatório | Notas |
| --- | --- | --- | --- |
| `userId` | cadeia de caracteres | Sim | O usuário proprietário deste registro de medalha |
| `id` | cadeia de caracteres | Sim | A ID do próprio registro userBadge |

### Parâmetros de consulta

| Parâmetro | Tipo | Obrigatório | Notas |
| --- | --- | --- | --- |
| `include` | cadeia de caracteres | Não | Três relações iguais às do Ponto de Extremidade 3, mais caminhos mais profundos de `model` |

### Solicitação de exemplo

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges/48213_1065991_COMPETENCY_279445_1?include=badge,model,model.skill,model.skill.levels
Authorization: Bearer <token>
```

### Resposta

Um único registro de UserBadge, além (com a inclusão acima) do Badge relacionado, do Nível de habilidade pelo qual foi obtido, da habilidade pai desse nível e de todos os níveis sob essa habilidade.

### Resolver um erro de solicitação

1. Verifique os detalhes do erro e siga as etapas correspondentes em [Respostas de erro](#error-responses). Confirme o token, a região, o usuário e a ID de registro.
2. Peça ao administrador para confirmar se o prêmio pertence ao aluno-alvo.
3. Pergunte ao autor sobre a conclusão do aprendizado apenas se o prêmio esperado não tiver sido recebido.

### Possíveis erros

| Cenário | Código de erro | Status do HTTP |
| --- | --- | --- |
| A combinação `userId`/`id` não existe | `OBJECT_DOESNT_EXIST` | 400 |
| O `id` existe, mas não pertence ao `userId` no caminho | `INCORRECT_FIELD_VALUE` ou `USER_MISMATCH` | 400 |
| Token do aluno usado com `userId` de outra pessoa | `USER_MISMATCH` | 400 |
| Token ausente/inválido | `UNAUTHORIZED_ACCESS` | 401 |

## Ponto de extremidade 5: obter registros da medalha de um objeto de aprendizado {#get-users-learning-objects}

| | |
| --- | --- |
| **Finalidade** | Para um usuário e um objeto de aprendizado (curso, programa de aprendizado ou certificação), o(s) registro(s) da medalha desse objeto de aprendizado. Um registro é obtido quando `dateAchieved` está presente |
| **URL** | `GET https://learningmanager.adobe.com/primeapi/v2/users/{userId}/learningObjects/{loId}/userBadges` |
| **Quem pode chamá-lo** | **Somente administrador** — nenhum escopo de aluno; um token de aluno é rejeitado independentemente de `userId` (incluindo o seu próprio) |
| **Uso pretendido** | Relatórios do administrador/gerente (”esta pessoa ganhou a medalha deste curso?”), não o autoatendimento do aluno |
| **Retorna** | Lista de registros de [UserBadge](#userbadge-fields) quando os resultados correspondentes estiverem disponíveis; nenhum registro correspondente é um erro |
| **`include`** | ✅ Mesmas relações que os Pontos de Extremidade 3 e 4 |
| **`ids`** | ❌ sem suporte — esta é uma lista com escopo por usuário + objeto de aprendizado, não um ponto de extremidade de pesquisa por ID |

### Parâmetros de caminho

| Parâmetro | Tipo | Obrigatório | Notas |
| --- | --- | --- | --- |
| `userId` | cadeia de caracteres | Sim | O usuário cujos emblemas você deseja |
| `loId` | cadeia de caracteres | Sim | A ID do objeto de aprendizado **com seu prefixo de tipo**: `course:77341`, `learningProgram:<id>` ou `certification:<id>`. Uma ID sem o prefixo ou uma ID `jobAid:` foi rejeitada com HTTP 400 |

### Parâmetros de consulta

| Parâmetro | Tipo | Obrigatório | Padrão | Notas |
| --- | --- | --- | --- | --- |
| `include` | cadeia de caracteres | Não | — | Mesmos relacionamentos que os endpoints 3 e 4 |
| `page[limit]` | número inteiro | Não | `10` | Use 10 com `include` (o máximo quando `include` é usado). Páginas maiores podem ser aceitas sem `include` |
| `page[cursor]` | cadeia de caracteres | Não | — | Cursor de continuação da resposta anterior |
| `sort` | cadeia de caracteres | Não | `dateAchieved` | `dateAchieved`, `-dateAchieved` |

### Solicitação de exemplo

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/learningObjects/course:77341/userBadges?include=badge
Authorization: Bearer <admin-token>
```

### Resposta

Registros de UserBadge que correspondem ao usuário especificado e ao objeto de aprendizado. Não assuma um resultado de registro zero bem-sucedido ou um limite universal de um prêmio.

**Nenhum registro correspondente → HTTP 400, não é uma lista vazia.** Quando o usuário existe e a ID do objeto de aprendizado é válida, mas não há registro correspondente, a API retorna HTTP 400 com a mensagem “Não existe emblema do usuário para a combinação de usuário e objeto de aprendizado fornecida”. Isso acontece quando o usuário não está inscrito no objeto de aprendizado, quando a instância na qual o usuário está inscrito não tem nenhuma medalha anexada ou quando o usuário concluiu o objeto de aprendizado sem receber a medalha. Uma ID de objeto de aprendizado digitada incorretamente tem a mesma aparência, portanto, verifique o formato da ID primeiro.

**Uma inscrição não concluída retorna HTTP 200.** Quando o usuário está inscrito em uma instância que tem uma medalha, mas não a concluiu, a API retorna um registro sem um valor `dateAchieved`. Tratar um registro como obtido somente quando `dateAchieved` estiver presente.

### Resolver um erro de solicitação

1. Verifique os detalhes do erro e siga as etapas correspondentes em [Respostas de erro](#error-responses). Confirme o token, a região, o usuário e a ID de registro e confirme se `loId` carrega seu prefixo de tipo (por exemplo, `course:77341`).
2. Peça ao administrador de integração para confirmar o acesso de leitura do administrador e ao administrador para confirmar o aluno e o objeto de aprendizado.
3. Peça ao autor para verificar a medalha anexada à instância pretendida e os requisitos de conclusão quando nenhum prêmio for devolvido.

### Possíveis erros

| Cenário | Resultado |
| --- | --- |
| Token do aluno ou um token de administrador inválido/expirado | A solicitação foi rejeitada; consulte [Problema de logon ou de token de acesso](#access-token-or-sign-in-problem-unauthorized_access-http-401) |
| `loId` sem um prefixo de tipo ou uma id `jobAid:` | HTTP 400 “Não existe emblema de usuário para a determinada combinação de usuário e objeto de aprendizado” |
| Objeto de aprendizado válido, mas o usuário não tem uma inscrição correspondente com uma medalha (não inscrito, nenhuma medalha na instância ou concluído sem um prêmio) | HTTP 400 com a mesma mensagem |
| Objeto de aprendizado válido, usuário inscrito em uma instância com uma medalha, mas não concluído | HTTP 200 com um registro que não tem `dateAchieved` |
| `userId` desconhecido | HTTP 400 “userId inválida” |
| `userId` não corresponde ao usuário que possui o registro do prêmio | `INCORRECT_FIELD_VALUE` ou `USER_MISMATCH`, HTTP 400 |

## Por que não há POST/PATCH para medalhas

Todos os cinco pontos de extremidade são **somente leitura (GET)**. Não há nenhuma maneira documentada publicamente, por meio dessa API, de:

- criar uma medalha;
- atualizar o nome, a arte ou o estado de uma medalha;
- anexar uma medalha a um curso/programa/certificação/nível de habilidade;
- emitir manualmente uma medalha a um aluno.

Gerencie as definições de medalha em **Medalhas** (painel esquerdo da interface do administrador) e anexe a medalha nas configurações apropriadas do curso, programa de aprendizado, certificação ou nível de habilidade. Use as cinco APIs de leitura para recuperar definições de medalha e prêmios obtidos.

Consequentemente, não há nenhuma carga útil de solicitação, nenhum JSON de carga de amostra e nenhum campo de carga útil obrigatório para o documento. Se a integração precisar de uma medalha para existir, ser anexada e receber prêmio, configure isso na interface do administrador do ALM primeiro. O trabalho da API é estritamente **ler** o catálogo de medalhas e as medalhas obtidas de cada aluno para sistemas externos (integrações LMS, sistemas de RH, portais personalizados, relatórios etc.).

## Escopo do administrador vs. escopo do aluno: o que é realmente diferente

A família de API de Medalha **não** remodela atributos por função — os tokens do aluno e do administrador veem os mesmos campos em `badge` e `userBadge`. As diferenças são **cujos dados** você pode solicitar e **quais estados de medalha** são retornados.

| Proporção | Token do aluno | Token do administrador |
| --- | --- | --- |
| `GET /badges`, `GET /badges/{id}` | Somente `Active` e `Retired` medalhas | Cada medalha, incluindo `Deleted` |
| `GET /users/{userId}/userBadges(/{id})` | Somente onde `userId` = ID do próprio chamador | Qualquer `userId` na conta |
| `GET /users/{userId}/learningObjects/{loId}/userBadges` | Nada acessível | Acesso total, qualquer usuário |
| Estados do ciclo de vida do emblema visíveis em `/badges` | Restrito a `Active` / `Retired` | Não filtrado por estado |

**Na prática:**

- **Recursos voltados para o aluno** (página pessoal “Minhas Medalhas”, fluxo “compartilhar minha credencial”): pontos de extremidade 1-4 com um token de aluno, `userId` = si mesmo.
- **Recursos voltados para o administrador/gerente** (auditorias de medalhas em toda a organização, conclusão por curso + relatórios de medalhas, exportação em massa para uma migração LMS): todos os cinco pontos de extremidade com um token de administrador.

## Observações importantes sobre o uso

1. **”Não encontrado” retorna como HTTP 400, não 404.**
Registros de medalha/usuário/userBadge ausentes geralmente retornam `400 Bad Request`, com `code: "OBJECT_DOESNT_EXIST"` quando fornecidos pela API. Inspect o status real e os diagnósticos `code`, `title`, `source.info` ou de metadados disponíveis em vez de assumir um campo `error` simples. Um `400` também pode significar uma entrada malformada ou uma incompatibilidade de acesso aluno/usuário. `401` indica uma falha de autenticação ou autorização, incluindo um token sem as permissões necessárias; outros status também podem ocorrer, incluindo respostas de falha de serviço; não inferam sua origem somente do status. Consulte [Respostas de erro](#error-responses).

2. **Retirar uma medalha não a oculta da API.**
Um emblema Retirado ainda aparece nos `GET /badges` (tokens de administrador e aluno) com `state: "Retired"`. Para mostrar apenas as medalhas que podem ser concedidas no momento, filtre você mesmo `state == "Active"`.

3. **A medalha já obtida de um aluno não é afetada por uma aposentadoria posterior.**
Se a medalha X for retirada depois que um aluno a obteve, o registro `userBadge` continua sendo resolvido normalmente - mesma URL de afirmação, mesma imagem. Desativar é apenas voltado para o futuro; não remove os prêmios ganhos da API.

4. **Estados de medalhas e quem as vê.**
Uma medalha é `Active`, `Retired` ou `Deleted`. Para os tokens do **aluno**, o `GET /badges`, o filtro `ids` e o `GET /badges/{id}` retornam apenas as medalhas `Active` e `Retired`; uma medalha `Deleted` é omitida dos resultados bem-sucedidos de lista/lote, enquanto a pesquisa de ID única retorna HTTP 400 quando sua definição solicitada está indisponível. Os tokens de **Administrador** não estão filtrados, portanto, identifique `Deleted` em integrações de administrador e não trate “não `Retired`” como “seguro para tratar como ativo”.

5. **`modelType`tem apenas dois valores: `learningObject` ou `skillLevel`.**
Nunca `course`, `certification` ou `learningProgram` diretamente — todos os três entram em colapso em `learningObject`. Para saber qual, `include=model` e leia o `loType` do objeto resolvido.

6. **Os tokens do aluno são bloqueados rigidamente em seu próprio `userId`.**
Qualquer outra ID de usuário, mesmo válida, é rejeitada, geralmente com `USER_MISMATCH`. Essa é uma verificação rigorosa por solicitação que impede um aluno de ler o histórico de medalhas de outro aluno.

7. **`/badges`e `/badges/{id}` não têm nenhum parâmetro `include`.**
Somente os três pontos de extremidade `userBadge` oferecem suporte a `include`. Para obter o nome/imagem da medalha junto com um `userBadge`, use `include=badge` na chamada `userBadge`.

8. **Cada caminho `include` está limitado a 7 segmentos separados por pontos.**
O limite se aplica por caminho separado por vírgula (por exemplo, `model.skill.levels` = 3 segmentos), não a todo o valor `include`. O percurso inclui cadeias úteis de quatro segmentos. Valide cada segmento em relação ao modelo real e às restrições de ponto de extremidade; não inferir caminhos válidos somente a partir da profundidade máxima. Um problema ao carregar um recurso incluído pode deixar `included` incompleto sem um erro, portanto, compare as ligações com `included`.

9. **Comece com `page[limit]=10`.**
Algumas solicitações de lista de emblemas de usuário podem aceitar páginas maiores quando `include` é omitido; adicionar `include` limita a página a 10. Verifique o ponto final na referência da API do Swagger antes de aumentar o tamanho da página. Manter lotes de ID em 10. Use a paginação de deslocamento para listas de medalhas do aluno e cursores retornados para listas de medalhas do administrador; as listas do administrador ignoram `page[offset]` e tratam um cursor que não é um número como o início da lista. Uma página inteira pode ser seguida por uma página final vazia. Para sincronização agendada, inicie uma nova verificação e atualize os registros por `userBadge` ID. Um cursor salvo não é um ponto de partida garantido para uma sincronização posterior.

10. **`ids`permanece como um limite de lote separado de 10.**
Falha ao transmitir 25 ids em uma chamada; lote em grupos de 10.

11. **`expiryDate`e `assertionUrl` são opcionais.**
Tratar `expiryDate` como opcional e não inferir uma política de expiração de um valor ausente. Verifique se `assertionUrl` está presente antes de usá-lo.

12. **Os limites da taxa de alunos são publicados por operação.**
A referência de API lista 15, 20, 21 e 15 solicitações por minuto para as quatro operações acessíveis ao aluno (consulte [Limites de taxa](#rate-limits)); ela não publica um limite para a função de administrador. Para trabalhos de sincronização em loop sobre muitos usuários, adicione um ritmo deliberado e trate as respostas de limitação como um sinal para desacelerar, e não repita imediatamente. Confirme os limites da sua conta com suporte do ALM - os limites podem mudar.

13. **Os nomes de medalhas não estão localizados.**
Um único `name` foi retornado — nenhuma matriz por local, diferentemente de cursos/programas/certificações (que expõem `localizedMetadata`). Em organizações multilíngue, o nome da medalha volta em um idioma (geralmente o padrão da conta), não por localidade do aluno.

14. **Cada região do ALM é um sistema totalmente separado.**
Os hosts comerciais/dos EUA, da UE e da APAC não compartilham dados — um token, uma ID de usuário ou uma ID de medalha de uma região não significa nada em outra. Sempre ligue para o host regional em que sua conta reside.

15. O **Ponto de extremidade 5 relata “nenhum registro correspondente” como um erro.**
Diferentemente dos Pontos de Extremidade 3 e 4, um usuário sem registro de medalha correspondente para o objeto de aprendizado solicitado recebe HTTP 400, não uma lista vazia. Um usuário com uma inscrição não concluída em uma instância que tem uma medalha obtém HTTP 200 e um registro sem `dateAchieved` (consulte o [Ponto de extremidade 5](#get-users-learning-objects)).

## Compare os resultados da interface do usuário e da API

| Comportamento da interface | Comportamento da API | Implicação |
| --- | --- | --- |
| A configuração **Medalha** em um curso ou instância de programa de aprendizado | Nenhum booleano equivalente. Uma medalha configurada aparece somente como a presença (ou ausência) da relação `badge` na instância do objeto de aprendizado | Para marcar “esta instância tem uma medalha”, verifique se o relacionamento é resolvido? Não para um sinalizador |
| As exibições do aluno mostram **medalhas não auferidas esmaecidas** (download desabilitado) | `userBadges` pode retornar registros de medalhas que o aluno **ainda não ganhou** (uma inscrição em andamento em uma instância que tenha uma medalha ou um nível de habilidade que tenha uma medalha). Estes registros não têm valor `dateAchieved` | Tratar um registro com `dateAchieved` como ganho. Para criar uma grade bloqueada, determine quais medalhas existem e estão anexadas ao conteúdo no qual o aluno está inscrito ou qualificado e compare-as com o cliente `userBadges` |
| Os alunos podem **baixar em massa** medalhas obtidas | Esses cinco endpoints não documentam uma operação de download de imagens feitas bake em massa ou de PDF. `assertionUrl` identifica a asserção JSON; a `imageUrl` do emblema incluído é uma arte de definição, não necessariamente uma imagem feita bake específica do aluno | Enumerar `userBadges` para coletar metadados/asserções de prêmio. Use o fluxo de trabalho de download de interface compatível ou um recurso de exportação documentado separadamente para imagens/PDF feitos bake; a busca da afirmação JSON não reproduz esses downloads |
| Imagem do selo carregada na interface do administrador | Apenas um `imageUrl` resolvido foi retornado | Não é possível inferir o tipo de arquivo carregado originalmente |
| Medalha de nível de habilidade configurada **por nível** por administrador | `skillLevel` não diz explicitamente “sem medalha” — a relação `badge` simplesmente não será resolvida | Não suponha que cada nível de habilidade tenha uma medalha apenas porque Habilidades está ativado |

## Criar experiências com medalhas

1. **Sincronização noturna HRIS/LMS da carteira de medalha completa de um aluno**
   - Ponto de extremidade: `GET /users/{userId}/userBadges?include=badge&sort=-dateAchieved`
   - Inicie uma nova sequência de solicitações em cada execução programada. O ponto de extremidade 3 do aluno usa a paginação de deslocamento publicada; o ponto de extremidade 3 do administrador usa cursores retornados apenas nessa execução, mantendo o mesmo usuário, filtros e classificação.
   - Adicione ou atualize registros e remova duplicatas pela id `userBadge` e verifique se o resultado contém os registros necessários à integração. O cursor de uma execução anterior não é um ponto de verificação incremental garantido ou um feed de alterações; não prometa que ele buscará apenas prêmios novos ou atualizados.
   - Escreva o nome da medalha + imagem + data alcançada no sistema de talentos externos/RH sem uma segunda pesquisa para obter detalhes da medalha.

2. **Página de “mural de conquistas” em toda a organização para um portal da intranet**
   - Ponto de extremidade: `GET /badges?sort=name&page[limit]=10`, repetido em todas as páginas.
   - Cria um catálogo estático e navegável de cada medalha oferecida, útil para uma página de integração “aqui está o que você pode ganhar”, atualizada conforme agendamento.

3. **Auditoria de integridade do catálogo de medalhas**
   - Ponto de extremidade: `GET /badges` (administrador), lista completa retirada periodicamente.
   - Sinalize as medalhas no estado `Retired` ou `Deleted` para que o L&amp;D tenha uma lista corrida para verificar a reintegração ou a limpeza, com uma verificação cruzada para a qual ainda há alunos ativos inscritos no curso/programa vinculado.

4. **Conclusão por curso + relatório do gerente de medalhas**
   - Ponto de extremidade: `GET /users/{userId}/learningObjects/{loId}/userBadges` (administrador), por relatório direto para uma determinada ID de curso com seu prefixo de tipo (por exemplo, `course:77341`).
   - Cria uma tabela “concluído o curso” vs. “concluído e ganhou a medalha”. Trate a resposta HTTP 400 “sem medalha” como “sem registro de medalha correspondente” e um registro sem `dateAchieved` como “em andamento, não ganho”. A medalha adicionada após a conclusão de alguns alunos depende do comportamento da sua conta. Confirme com um aluno em teste.

5. **Página “verificar esta credencial” baseada em consentimento**
   - Pesquisa autorizada no lado do servidor: `GET /users/{userId}/userBadges/{id}?include=badge,learner`. `include=learner` recupera o usuário relacionado quando um nome de aluno autorizado é necessário; `include=badge` sozinho não o fornece.
   - Cada chamada ALM ainda requer um token OAuth válido: um token de aluno é restrito ao próprio `userId` desse aluno; qualquer pesquisa administrativa permitida usa um token com escopo adequado armazenado apenas em um back-end confiável. Mantenha os tokens do portador e os segredos do cliente longe de páginas públicas, código do navegador, URLs e logs.
   - Autentique a pessoa que iniciou o compartilhamento e verifique sua autoridade para compartilhar esse prêmio específico. Vincule cada compartilhamento a um aluno/prêmio autorizado usando uma referência de compartilhamento irrevogável; não exponha um proxy irrestrito que aceite pares arbitrários de `userId`/ID de medalha em um token de administrador.
   - Obtenha o consentimento explícito do aluno para as informações exatas divulgadas. Retorne apenas uma carga útil de exibição aprovada, como nome autorizado, arte da medalha e data de conquista; nunca encaminhe o objeto de aluno incluído completo ou publique e-mail, campos personalizados, identificadores internos ou um URL de afirmação potencialmente identificador por padrão. Dar suporte à expiração/revogação de compartilhamento e evitar a retenção de dados públicos/em cache após o compartilhamento ser retirado.
   - Trate uma página de verificação pública como um fluxo de trabalho de aplicativo autorizado separadamente, não um ponto de extremidade anônimo do ALM. As APIs do aluno não devem ser reutilizadas como um feed de usuário anônimo/compartilhado; confirme se o uso da verificação externa pretendida atende aos requisitos de uso e privacidade suportados pelo ALM. Valide o emissor e a validade da credencial atual por meio do processo de verificação suportado pelo emissor/provedor. A exibição do trabalho artístico ou de um URL de afirmação não é uma verificação independente.

## Conectar medalhas com dados de aprendizado

1. **Página completa de domínio de habilidades**
   - Combinar `GET /users/{userId}/userBadges?include=model,model.skill,model.skill.levels` (medalha no nível de habilidade atual, sua habilidade, todos os níveis dessa habilidade) com `GET /users/{userId}/userSkills` (progresso/créditos atuais).
   - Possibilita uma página: “seu nível atual, a medalha que você segura para ele, e como se parece o próximo nível.”

2. **Visualização da medalha do curso antes da inscrição e confirmação após**
   - **Antes da inscrição:** use a própria relação `badge` da instância do curso (por meio de pontos de extremidade de detalhes do curso/programa, fora do escopo deste guia) para mostrar “Conclua para ganhar: [nome/imagem da medalha].”
   - **Após a conclusão:** use `GET /users/{userId}/learningObjects/{loId}/userBadges` (administrador, painel do gerente; `loId` com seu prefixo de tipo) ou `GET /users/{userId}/userBadges` (página do próprio aluno) para confirmar o prêmio.
   - Este padrão de dois estágios (pré-conclusão da relação aprendizado-objeto, `userBadges` pós-conclusão) é o fluxo padrão “você vai ganhar isso” → “você ganhou isso”.

3. **Quadro de classificação de melhores alunos de medalhas de toda a organização**
   - Como administrador, execute o loop `GET /users/{userId}/userBadges` em um grupo de usuários e colete todas as IDs de medalha distintas.
   - Resolva nomes/imagens por meio de `GET /badges?ids=<up to 10 ids>` em lotes em vez de uma pesquisa por medalha, reduzindo um problema de N-chamadas a poucas chamadas.

4. **Exportação combinada de credenciais de certificado e emblema**
   - Para objetos de aprendizado do tipo certificação, emparelhe a medalha obtida (`userBadges`, `modelType = learningObject`, `model` resolvendo para a certificação) com os próprios dados de conclusão/inscrição da certificação (fora do escopo deste guia).
   - Produz um PDF ou página da Web mostrando o certificado de conclusão e a medalha — útil para pacotes de conformidade/auditoria.

5. **Entrega de verificação externa**
   - Extrair `GET /users/{userId}/userBadges?include=badge`.
   - Para qualquer medalha incluída com uma `externalBadgeProvider` não nula, ofereça ao aluno um link para a credencial hospedada externamente, usando o formato de URL documentado por esse provedor, junto com a `assertionUrl` de `userBadge`. Não compile uma URL de provedor de `externalBadgeId`, a menos que o provedor documente esse padrão.
   - Este caminho se aplica a medalhas vinculadas a um serviço de medalha externo. Uma medalha que um aluno compartilha com uma mochila do Badgr não tem valor `externalBadgeProvider`, portanto, não espere uma para ela.
   - Fornece aos alunos um caminho para a credencial hospedada externamente e verificável de forma independente (por exemplo, para o LinkedIn).

## Resolver problemas comuns

| Sintoma | Causa provável/ação |
| --- | --- |
| Obtendo **400** onde você esperava **404** | Comum para esta família de API ([Caveat 1](#important-usage-notes)). Inspect o status real mais os `code`, `title`, `source.info` ou diagnósticos de metadados disponíveis; não assuma que cada resposta tenha campos `error`/`detail` simples |
| Token do aluno rejeitado para um `userId` que você tem certeza que está correto | Você provavelmente está passando uma ID de usuário diferente — os tokens do aluno são restritos à sua própria ID em cada ponto de extremidade `userBadges` |
| Falha do token do aluno em `/users/{userId}/learningObjects/{loId}/userBadges` mesmo com sua própria ID | Esperado — este ponto de extremidade não tem escopo do aluno; use um token de administrador |
| O ponto de extremidade 5 retorna 400 “Não existe emblema de usuário...” | Verifique se `loId` tem seu prefixo de tipo (`course:`, `learningProgram:`, `certification:`). Se o formato estiver correto, o usuário não tem registro correspondente: ele não está inscrito nesse objeto de aprendizado, a instância inscrita não tem medalha ou o concluiu sem receber a medalha |
| Falha na solicitação de `ids` | Você está passando mais de 10 ids |
| Falha de `include` com erro de caminho | Verificar a ortografia/capitalização da relação; confirmar se nenhum caminho pontilhado excede 7 segmentos |
| Um emblema retirado ainda aparece em todos os lugares | Esperado — retirar não o remove de `/badges` ou de alunos que o obtiveram; filtrar por `state` cliente |
| Uma medalha excluída está ausente em um token de aluno | Esperado — as chamadas do aluno retornam apenas `Active` e `Retired` medalhas |
| Uma medalha que o aluno não ganhou aparece em `userBadges` | Esperada para uma inscrição em andamento em uma instância que tenha uma medalha e para um nível de habilidade que tenha uma medalha. O registro não tem valor `dateAchieved`. Filtrar em `dateAchieved` para listar somente medalhas obtidas |
| O curso/programa/certificação concluído não está produzindo um `userBadge` | Confirme na interface do administrador que uma medalha está anexada a essa instância específica e se foi anexada antes ou após a conclusão do aluno. A concessão a integradores anteriores depende do comportamento da sua conta; confirme com um aluno em teste |
| Taxa de transferência/limitação lenta em pesquisas de crachás em loop | A referência da API mostra de 15 a 21 solicitações por minuto para operações do aluno e o limite imposto pode ser diferente (consulte a nota sobre os limites de solicitação na parte superior deste guia). Cumpra `Retry-After` no HTTP 429, adicione retirada e ritmo e confirme os limites para sua conta com suporte ao ALM |
| Nome da medalha no idioma errado (várias localidades) | Esperado — o nome do emblema é uma única cadeia de caracteres não localizada |
| A solicitação retorna “não encontrado” ou vazio inesperadamente | Confirme se o host (Seção 3) e o token correspondem à região da sua conta |

## Perguntas frequentes

**P: Posso criar ou atualizar uma medalha por meio da API?**
Não. A criação, edição, retirada e anexação a um curso/programa/certificação/nível de habilidade são somente para a interface do administrador. A API é somente leitura; não há formato de carga útil.

**P: um aluno pode ver as medalhas de outro aluno por meio desta API?**
Não com um token de escopo do aluno — ele é restrito à sua própria ID de usuário em cada ponto de extremidade por usuário. As medalhas de outro usuário exigem um token com escopo de administrador.

**P: por que o `GET /badges/{id}` não oferece suporte ao `include`?**
O recurso de medalha não tem relações - é um objeto de definição plana. Somente `userBadge` tem relações (`badge`, `learner`, `model`).

**P: `userBadges` retorna apenas as medalhas que um aluno obteve?**
Não. Também pode retornar registros de medalhas que o aluno ainda não ganhou: uma inscrição em andamento em uma instância que tem uma medalha ou um nível de habilidade que tem uma medalha. Esses registros não têm valor `dateAchieved`. Tratar um registro como obtido somente quando `dateAchieved` estiver presente.

**P: como saber se um `userBadge` foi obtido por meio de um curso vs. um nível de habilidade?**
Marque `modelType`: `"learningObject"` abrange cursos, programas de aprendizado e certificações (use `include=model` e leia `loType` para saber quais); `"skillLevel"` significa que foi obtida ao atingir um nível de proficiência em uma Habilidade.

**P: retirar uma medalha de pessoas que já a receberam?**
Não. Desativar afeta apenas se pode ser anexado recentemente. Os detentores existentes mantêm inalterado.

**P: o que significa “medalha externa” e preciso de algo especial para lê-la por meio da API?**
Refere-se a uma medalha vinculada a um serviço externo de emissão de medalha (o conector Credly na implementação atual). Nenhuma chamada especial é necessária: se uma medalha for vinculada externamente, `externalBadgeId` / `externalBadgeProvider` serão populados no mesmo objeto de medalha. Compartilhar um emblema ganho com uma mochila do Badgr é um recurso separado e não os preenche.

**P: qual é o número máximo de medalhas/userBadges que posso obter em uma chamada?**
Use um tamanho de página de 10 portáveis e no máximo 10 valores em um lote `ids`. Algumas solicitações de lista aceitam até 100 registros sem `include`; qualquer solicitação com `include` está limitada a 10. Verifique qualquer otimização de página maior no ponto de extremidade de destino, em vez de supor que ela se aplique a toda a família.

**P: Eu tenho um 401 — o que isso significa aqui, versus um 400?**
401 indica uma falha de autenticação ou autorização (tokens ausentes, inválidos ou com escopo insuficiente). Registros ausentes e entrada inválida usam 400; as inconsistências de aluno/usuário também usam 400, e as falhas de gateway podem usar outros status. Inspect o status e os campos realmente retornados, em vez de assumir uma estrutura de resposta plana `{error, detail}` ou um código para cada erro; consulte [Respostas de erro](#error-responses).

**P: posso obter uma lista “bloqueada” de medalhas que um aluno ainda não ganhou, diretamente da API?**
Não diretamente. `userBadges` retorna apenas medalhas ganhas. Identifique quais medalhas existem e estão anexadas ao conteúdo com o qual o aluno está envolvido e compare-as com a lista real `userBadges`.

**P: Posso experimentar esses pontos de extremidade sem antes gravar o código?**
Sim — cada ponto de extremidade está sob a marca `badge` nas páginas de referência interativas da API do ALM (Seção 3), uma por região. Autentique lá e acione solicitações ao vivo de seu navegador.

**P: Minha conta está na instância da UE ou da APAC. Alguma coisa mudou?**
Não. Pontos finais, parâmetros, campos e comportamento são idênticos em todas as regiões. Somente o host e a página de referência regional são alterados. As regiões são cópias totalmente independentes do mesmo sistema, portanto, tokens e IDs de uma não funcionarão em outra.
