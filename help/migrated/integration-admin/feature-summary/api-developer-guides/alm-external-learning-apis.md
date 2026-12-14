---
title: APIs de aprendizado externas do Adobe Learning Manager - Guia do desenvolvedor
description: Capturar o aprendizado concluído fora do Adobe Learning Manager e ajudar os alunos a gerenciar seus envios.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: external learning
endpoint_count: 5
http_methods:
  - GET
  - POST
  - PUT
source-git-commit: d01a03e81ca961e40458be16fa0fcc6425e382dc
workflow-type: tm+mt
source-wordcount: '10794'
ht-degree: 1%
---

# APIs externas de aprendizado do Adobe Learning Manager

**URLs de solicitação regionais:** os exemplos de solicitação neste guia usam a região dos EUA. Confirme a região da sua conta e use os URLs de solicitação regionais correspondentes. Os exemplos foram testados em uma conta de região dos EUA e não foram testados separadamente nas outras regiões.

**Respostas e limites que se aplicam a cada operação deste guia**

- **Formato do erro.** Uma resposta de erro de API contém o status HTTP, um `title` em inglês e uma mensagem `source.info` com os detalhes. Um campo `code` é retornado apenas para erros “o objeto não existe”. Corresponder no status e `title`.
- **Falhas inesperadas.** Uma falha inesperada no lado do servidor retorna HTTP 400 com o título `Generic Error. Check your input.`
- **Token de acesso rejeitado.** Uma solicitação com um token de acesso inválido, expirado ou de escopo insuficiente é rejeitada pelo serviço de autorização com HTTP 401 e o título `Execution Error` antes de atingir a API.
- **Muitas solicitações.** As taxas de solicitação mostradas na referência da API são rótulos informativos. A taxa aplicada é configurada pela Adobe Learning Manager e pode variar por conta, aplicativo ou usuário. Operações que não têm uma taxa própria podem compartilhar um orçamento de solicitação para cada usuário e método HTTP. Uma solicitação acima do limite foi rejeitada com HTTP 429 e o corpo `{"message":"429 Too many requests"}`, que não segue o formato de erro acima. A resposta inclui `Retry-After` (o número de segundos de espera), `x-rate-limit` (a taxa configurada) e `x-burst` (o burst configurado). Aguarde `Retry-After` e tente novamente mais lentamente e com menor concorrência.

Traga o aprendizado concluído fora do Adobe Learning Manager para o histórico de envio de aprendizado externo de um aluno. Use essas APIs para ler os campos de envio da conta, capturar uma experiência de aprendizado externa e mostrar ao aluno o status de envio e revisão.

Este guia aborda cinco operações externas de API de aprendizado. Todos os cinco usam o acesso do aluno e operam na conta do aluno conectado. As responsabilidades de configuração e revisão administrativas não criam essas APIs de administrador de pontos de extremidade.

**Antes de começar:** registre seu aplicativo e obtenha as permissões de aluno necessárias. Use uma conta de teste para criar ou atualizar envios. Exemplos de IDs, UUIDs, nomes, carimbos de data e hora e URLs são ilustrativos; substitua-os pelos valores da conta. Os exemplos não garantem o sucesso com valores de amostra ou uma configuração de campo diferente.

[Escolha sua referência de API regional do Swagger](#test-in-the-swagger-api-reference).

## Tabela de conteúdos

1. [Escopo e mapa de recursos](#scope-and-resource-map)
2. [Referência rápida e matriz de funções](#quick-reference-and-role-matrix)
3. [Dependências de configuração de administrador e integração](#admin-and-integration-setup-dependencies)
4. [Autenticação, regiões, privacidade e segurança para gravação](#authentication-regions-privacy-and-write-safety)
5. [Convenções, paginação e suporte incluído](#conventions-pagination-and-include-support)
6. [Campos de recursos e valores permitidos](#resource-fields-and-allowed-values)
7. [Ponto de extremidade 1: GET /externalLearningSettings](#endpoint-1)
8. [Ponto de extremidade 2: GET /externalLearnings](#endpoint-2)
9. [Ponto de extremidade 3: POST /externalLearnings](#endpoint-3)
10. [Ponto de extremidade 4: GET /externalLearnings/{id}](#endpoint-4)
11. [Ponto de extremidade 5: PUT /externalLearnings/{id}](#endpoint-5)
12. [Solução de problemas de erros](#troubleshoot-errors)
13. [Observações importantes sobre o uso](#important-usage-notes)
14. [Crie fluxos de trabalho comuns](#build-common-workflows)
15. [Preparar para inicialização](#prepare-for-launch)
16. [Perguntas frequentes](#faq)
17. [Recursos adicionais](#17-additional-resources)

## Escopo e mapa de recursos

A família de API **aprendizado externo** oferece suporte aos próprios envios do aluno. É separado do registro de usuários externos e das operações de inscrição ou de progresso para treinamento entregue por meio do Adobe Learning Manager.

| Recurso ou tarefa | O que ela representa | Compatível aqui |
| --- | --- | --- |
| Configurações de aprendizado externo | O estado habilitado da conta e as definições para os campos principais e de envio personalizado | Ler |
| Envio de aprendizado externo | Campos enviados de um aluno, URL de anexo opcional e informações de revisão | Listar, criar, ler, atualizar enquanto estiver pendente |
| Definição de campo | A ID, o rótulo, o tipo, o estado ativado, o estado obrigatório e qualquer opção suspensa de um campo | Ler nas configurações |
| Resposta de campo | Uma resposta com ID, tipo opcional e valor | Enviar dentro de um envio |
| Revisor | O usuário que revisou um envio, quando o vínculo estiver disponível | Ler vínculo; pesquisa de usuário autorizado separadamente |
| Aprovação, rejeição ou alterações de configurações | Administração de contas e tarefas de revisão | Nenhuma operação de gravação nesta família de APIs públicas |

### Terminologia importante

- **Aprendizado externo** significa uma experiência de aprendizado enviada por meio desta família. Isso não significa um usuário externo ou perfil de registro externo.
- **Envio** é o recurso principal, com o tipo JSON `externalLearning`. Uma submissão recém-criada está com revisão pendente, não aprovada automaticamente.
- **As configurações** usam o tipo JSON `externalLearningSettings`. A ID do recurso de configurações identifica a conta; não é uma ID de envio.
- **Campo principal** é um campo de envio definido pela plataforma. **O campo personalizado** é um campo definido pela conta. Use as definições retornadas para a conta, em vez de presumir que cada campo está habilitado.
- **O tipo de campo** descreve o valor de uma resposta, como `TEXT` ou `DROPDOWN`. Não é um tipo de recurso relacionado a JSON:API.
- **Contexto do aluno** significa um aluno autenticado e registrado usando seu próprio acesso. Uma pessoa que também tenha uma função de administrador ou gerente ainda precisa de um token de contexto do aluno para essas chamadas.

### Onde obter identificadores

| Identificador usado ou exibido | Obtê-lo de | Onde ler | Como usá-lo |
| --- | --- | --- | --- |
| ID de Envio | `POST /externalLearnings` ou `GET /externalLearnings` | Criação `data.id` ou lista `data[].id` | Usar inalterado em `GET` ou `PUT /externalLearnings/{id}` |
| Configurações/ID da conta | `GET /externalLearningSettings` | `data.id` | Identifique as configurações retornadas; não há nenhum parâmetro de ID de conta nessas cinco operações |
| ID do campo principal ou personalizado | `GET /externalLearningSettings` | `data.attributes.coreFields[].id` ou `data.attributes.customFields[].id` | Enviar como resposta `id`; não gerar um novo UUID |
| ID da opção de menu suspenso | `GET /externalLearningSettings` | A definição selecionada é `options[].option_id` | Enviar como a resposta suspensa é `value`, não seu rótulo |
| ID de usuário do aluno atual | `GET /user`, com `learner:read` | `data.id` | Confirme o contexto do aluno do token; não é um parâmetro de direcionamento para esses envios |
| ID de usuário do revisor | `GET /externalLearnings/{id}` | `data.relationships.reviewerUserId.data.id` quando retornado | Usar em um `GET /users/{id}` autorizado separadamente; a visibilidade do usuário ainda se aplica |

Trate todas as IDs como strings e preserve-as exatamente. Os UUIDs e as IDs numéricas nos exemplos são valores fictícios, não IDs para usar em uma solicitação de produção.

## Referência rápida e matriz de funções

Todos os caminhos são relativos ao host regional da conta seguido por **/primeapi/v2**. Os nomes de caminho e campo diferenciam maiúsculas de minúsculas.

| # | Operação | Finalidade | Permissão do aluno | Contexto do administrador | Resposta bem-sucedida |
| --- | --- | --- | --- | --- | --- |
| 1 | `GET /externalLearningSettings` | Ler a configuração de envio da conta | `learner:read` | Sem suporte | 200, um recurso de configurações |
| 2 | `GET /externalLearnings` | Listar os envios do aluno conectado | `learner:read` | Sem suporte | 200, matriz de recursos |
| 3 | `POST /externalLearnings` | Criar um envio para o aluno conectado | `learner:write` | Sem suporte | **201 Criado**, um envio |
| 4 | `GET /externalLearnings/{id}` | Ler o próprio envio do aluno | `learner:read` | Sem suporte | 200, um envio |
| 5 | `PUT /externalLearnings/{id}` | Atualizar o próprio envio pendente do aluno | `learner:write` | Sem suporte | 200, um envio |

A referência de API lista **15 solicitações por minuto** para cada operação com suporte. Esse valor é um rótulo informativo, não o limite imposto (consulte a nota sobre limites de solicitação na parte superior deste guia). Mantenha o tráfego de leitura e gravação bem dentro dele, honre o HTTP 429 e o `Retry-After` e trate a resposta real retornada pelo serviço.

**O administrador não é um superconjunto do acesso do aluno.** Selecionar Admin na referência de API ou usar um token de contexto de administrador não autoriza esta família. Não há aprovação pública, rejeição, exclusão, lista administrativa ou operação de atualização de configurações com esta tag.

## Dependências de configuração de administrador e integração

### Preparar o aplicativo e a conta

1. **Administrador de Integração:** abra **Aplicativos**, registre o aplicativo e selecione as permissões do aluno necessárias ao fluxo de trabalho. A leitura de configurações e a verificação de envios exigem `learner:read`; a criação ou atualização exige `learner:write`. Um fluxo de trabalho que faz ambos precisa de concessões.
2. **Administrador:** confirme se o aprendizado externo está disponível para a conta e revise as configurações de aprendizado externo da conta. Decida quais campos serão ativados e obrigatórios, incluindo o campo de anexo e as opções suspensas.
3. **Desenvolvedor:** leu `GET /externalLearningSettings` com o token do aluno. Crie o formulário de envio de `coreFields` e `customFields`, incluindo o campo retornado e as IDs de opção.
4. **Aluno:** envie sua própria experiência de aprendizado no contexto de aluno registrado. Não use um token de aluno compartilhado para várias pessoas.
5. **Gerente ou revisor designado:** revise os envios por meio do fluxo de trabalho de revisão da conta. Essas cinco operações públicas não realizam essa revisão.
6. **Desenvolvedor:** leia o envio depois para exibir seu status atual e as informações de revisão disponíveis.

### Mapa de dependências de configuração para API

| Proprietário ou configuração | Impacto da API | O que verificar |
| --- | --- | --- |
| Administrador de integração: concessões de aplicativo e autorização do aluno | Acesso às leituras e gravações suportadas | Permissões de leitura/gravação do aluno do aplicativo e o contexto de aluno efetivo do token |
| Administrador: estado habilitado para aprendizado externo | Novos envios exigem que o recurso esteja ativado | `GET /externalLearningSettings` e as configurações de aprendizado externo da conta |
| Administrador: campos ativados e obrigatórios | IDs de campo aceitos, respostas necessárias e integridade de atualização de matriz | Definições `coreFields` e `customFields` atuais |
| Administrador: opções suspensas | Valores de resposta do menu suspenso aceitos | Atual `options[].option_id`; rótulos são texto de exibição |
| Administrador: campo de anexos | Se um novo URL é aceito e se a criação requer um | Os valores `enabled` e `mandatory` da definição `attachments` |
| Aluno e revisor: status do envio | Os envios pendentes podem ser editados; envios aprovados e rejeitados não podem | O envio é `attributes.status` |
| Autor | Nenhum pré-requisito de criação do curso ou substituição de permissão para esta família | Não altere a publicação do curso, os módulos ou as notas para corrigir uma solicitação de aprendizado externa |

### Responsabilidades de UI e API

A administração da conta determina a configuração do campo, enquanto as APIs do aluno leem essa configuração e gerenciam os envios do aluno. Defina as configurações por meio do fluxo de trabalho de administração com suporte, não uma chamada `PUT /externalLearningSettings` inventada.

Um token de API não concede autoridade de revisão apenas porque seu proprietário é um gerente na interface do usuário. Da mesma forma, um autor não pode substituir a propriedade de envio ou as restrições do estado de revisão. Verifique o contexto real do aluno e o envio atual antes de uma gravação.

## Autenticação, regiões, privacidade e segurança para gravação

Os escopos OAuth são concessões a um aplicativo; não são simplesmente as funções listadas no perfil de uma pessoa. Use o host regional atribuído à conta para solicitações de autorização e API. As credenciais administrativas não devem ser expostas em um aplicativo voltado para o aluno.

### Teste na referência da API do Swagger

| Região Conta | Referência da API do Swagger | Host da API |
| --- | --- | --- |
| EUA | [Abrir a referência da API Swagger dos EUA](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| UE | [Abrir a referência de API EU Swagger](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [Abrir a referência de API do Swagger APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| França | [Abrir a referência da API France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

1. Abra a referência para a região da conta. Em **Selecionar função**, selecione **Aluno** para esta família. O seletor de funções altera a referência exibida; ele não concede permissões ou altera um token existente.
2. Selecione **Autorizar** e autorize o acesso para a conta correspondente e o contexto do aluno. Peça ao administrador de integração para confirmar as concessões do aplicativo quando a autorização for insuficiente.
3. Expanda o **aprendizado externo** e abra uma operação. Leia seus requisitos de permissão e parâmetro. Comece com as configurações lidas antes de criar um envio.
4. Insira os valores reais de caminho/consulta. Para POST ou PUT, cole um corpo de solicitação JSON completo após substituir os IDs e valores de campo de amostra e atender aos pré-requisitos da conta.
5. Selecione **Experimente!**. Isso envia um pedido real. A **URL de Solicitação** do Inspect, o valor de **Curl** gerado e o status e o corpo da resposta. Confirme se o URL da solicitação usa o host atribuído da conta.
6. Remova tokens de acesso, informações de assinatura, dados pessoais e URLs de anexos confidenciais de Solicitar URL, Curl e respostas antes de compartilhá-los.

Use uma conta de teste para gravações. Não envie uma alteração de produção simplesmente para verificar se um exemplo analisa.

O Administrador de Integração pode usar **Recursos do Desenvolvedor > Tokens de Acesso para Teste e Desenvolvimento** para acesso de desenvolvimento. Mantenha os tokens de teste privados e use o fluxo OAuth compatível para o fluxo de trabalho implantado do aplicativo.

### Cabeçalhos da solicitação

```http
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Para corpos POST e PUT JSON, envie também:

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

As solicitações GET não têm **corpo**. Ambas as mutações nesta família usam corpos JSON; não há nenhuma mutação apenas para consulta para substituí-los.

### Privacidade e alterações seguras

- Use essas APIs somente para fluxos de trabalho de alunos autenticados e registrados. Não exponha um token de aluno como um feed de envio anônimo ou compartilhado.
- Os envios, anexos, comentários de revisão e links de revisor podem conter informações pessoais. Limite o acesso, o registro e a retenção ao fluxo de trabalho pretendido.
- Uma ID de revisor não é permissão para exibir cada campo do perfil de usuário dessa pessoa. Aplique as regras de visibilidade da API do usuário autorizado separadamente.
- Registre o envio e os campos pretendidos antes de uma gravação. Essas operações não fornecem uma chave de prevenção de duplicação documentada ou um parâmetro de atualização condicional.
- Após um tempo limite ou um erro incerto, inspecione os envios do aluno antes de repetir o POST. Pode ocorrer um erro ao retornar um recurso após uma alteração já ter sido feita.
- O PUT pode avançar `modifiedAt` mesmo quando nenhum valor substantivo é alterado. Evite gravações periódicas sem alteração.

## Convenções, paginação e suporte incluído

### Navegação de recursos JSON

| Informações | Recurso único | Lista |
| --- | --- | --- |
| Recurso principal | `data` | Cada membro de `data[]` |
| Tipo e ID do recurso | `data.type`, `data.id` | `data[index].type`, `data[index].id` |
| Valores comuns | `data.attributes` | `data[index].attributes` |
| Respostas de campo | `data.attributes.fields[]` | Cada recurso é `attributes.fields[]` |
| Vínculo do revisor | `data.relationships.reviewerUserId.data` quando presente | Cada relacionamento correspondente do recurso quando presente |
| Recursos relacionados expandidos por inclusão | Não suportado por esta família | Não suportado por esta família |
| Paginação | Não aplicável a detalhes/configurações | `links.self` e `links.next` de nível superior na lista de envio |

Uma resposta de campo tem `id`, `type` opcional e `value`. Corresponda sua ID com a definição do campo de conta correspondente. Não trate essas entradas de resposta como recursos em uma matriz `included`.

Atributos nulos ou vínculo de revisor podem ser omitidos. Um revisor ausente não estabelece, por si só, que nenhuma revisão ocorreu: por exemplo, uma alteração no ciclo de vida do usuário pode remover a identificação das informações do revisor. Use o status disponível e o carimbo de data/hora de revisão.

### Paginação, classificação e limites

Somente `GET /externalLearnings` está paginado.

| Parâmetro ou controle | Comportamento |
| --- | --- |
| `page[offset]` | Padrão 0; número inteiro não negativo abaixo de 5000 |
| `page[limit]` | Padrão 10; máximo 100 sem inclusão; usar um valor positivo |
| Limite maior | Rejeitado com um erro de limite de página, não reduzido silenciosamente |
| Limite 0 | Aceito como um valor numérico, mas pode produzir um próximo link não avançado; não o use para digitalizações |
| Pedidos fixos | Modificado mais recentemente primeiro; não depende de uma ordenação secundária para carimbos de data e hora iguais |
| `sort`, `filter`, `ids`, `page[cursor]` | Sem suporte nesta lista |
| Limite de lote de IDs | Não aplicável: não há consulta em lote de IDs com suporte |
| Incluir profundidade | Não aplicável: include não é suportado |

1. Comece com `page[offset]=0&page[limit]=10` e nenhum parâmetro de consulta sem suporte.
2. Ler todas as entradas em `data`, não apenas a primeira. Mantenha o tamanho positivo da página solicitado inalterado.
3. Siga `links.next` quando disponível, após verificar se ele avança e permanece na origem regional aprovada e abaixo do teto de compensação.
4. Pare com um resultado vazio ou quando a continuação estiver ausente. Uma última página completa ainda pode fornecer um próximo link que retorna um resultado vazio.
5. Pare antes de solicitar o deslocamento 5000 ou superior, mesmo se um próximo link apontar para ele. Não substitua o deslocamento por um cursor inventado ou por um lote de IDs.
6. Para uma verificação posterior, inicie uma nova sequência e compare os registros por tipo de recurso e ID. Os envios podem ser movidos na lista quando modificados ou revisados, portanto, a paginação de deslocamento não é um instantâneo estável ou um ponto de verificação de sincronização durável.

Não presuma que todo o histórico do usuário possa ser recuperado além do teto de deslocamento usando esses parâmetros. Evite chaves de consulta sem suporte: inclua a validação do limite de páginas para alterações e uma consulta de ids poderá suprimir a geração do próximo link sem se tornar um filtro com suporte.

### Selecionar campos de resposta

A seleção comum de campos de resposta pode reduzir os atributos retornados. Isso não altera as permissões, seleciona um aluno diferente ou altera os campos de gravação aceitos.

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalLearnings?page[offset]=0&page[limit]=10&fields[externalLearning]=title,status,modifiedAt
Authorization: Bearer <access-token>
```

Use `fields[externalLearningSettings]` para o recurso de configurações e `fields[externalLearning]` para respostas de envio. Separe os nomes com vírgulas e use os nomes exatos dos recursos e dos campos. Inclua `reviewerUserId` nos nomes selecionados quando seu vínculo disponível for necessário. Chaves de recurso ou nomes de campo inválidos podem retornar um erro de seleção de campo 400.

### Incluir suporte por operação e função

| Operação | Inclusão do aluno | Inclusão do administrador | Alternativa de chamada limpa e compatível |
| --- | --- | --- | --- |
| `GET /externalLearningSettings` | Sem suporte | Operação sem suporte | Ler as configurações sem incluir; definições são atributos |
| `GET /externalLearnings` | Sem suporte | Operação sem suporte | Ler a lista paginada sem incluir; inspecionar cada recurso |
| `POST /externalLearnings` | Sem suporte | Operação sem suporte | Criar com JSON; usar a ID de envio retornada na leitura de detalhes |
| `GET /externalLearnings/{id}` | Sem suporte | Operação sem suporte | Leia os detalhes; use uma pesquisa de usuário autorizado para obter informações do revisor |
| `PUT /externalLearnings/{id}` | Sem suporte | Operação sem suporte | Atualizar com JSON; inspecionar o recurso retornado e ler quando necessário |

Não há caminhos de inclusão de primeiro nível ou aninhados compatíveis para essas operações. Uma relação de revisor no modelo de recurso não adiciona um parâmetro de inclusão. Adicionar `include=reviewerUserId` não expande o revisor. Na lista, uma consulta de inclusão não vazia também reduz o limite de página máximo para 10; omita-o.

### Comece a limpar, depois recupere as informações adicionais necessárias

Obtenha a ID de envio a partir da criação ou da lista de alunos antes da solicitação de detalhes a seguir. As IDs numéricas abaixo são valores fictícios.

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalLearnings/86002
Authorization: Bearer <access-token>
```

Um exemplo abreviado de envio revisado:

```json
{
  "data": {
    "id": "86002",
    "type": "externalLearning",
    "attributes": {
      "title": "Data visualization clinic",
      "status": "APPROVED",
      "reviewedAt": "2026-05-18T12:00:00.000Z",
      "reviewerComment": "Completion evidence accepted."
    },
    "relationships": {
      "reviewerUserId": {
        "data": {
          "id": "48201",
          "type": "user"
        }
      }
    }
  }
}
```

1. Leia o envio de `data`. Confirme `type=externalLearning` e a ID de envio retornada.
2. Ler os valores exibidos em `data.attributes`. Não procure uma relação genérica `model`.
3. Se houver um vínculo de revisor, leia `data.relationships.reviewerUserId.data`. Seus `type=user` e `id=48201` identificam um usuário, não outro envio.
4. Para recuperar detalhes de usuários permitidos, envie abaixo a chamada autorizada separadamente. As leituras de usuário do contexto do aluno exigem `learner:read`; uma pesquisa administrativa aprovada requer `admin:read`. Nenhuma concessão disponibiliza leituras administrativas de aprendizado externo.

   ```http
   GET https://learningmanager.adobe.com/primeapi/v2/users/48201
   Authorization: Bearer <access-token-with-required-user-read-permission>
   ```

5. Corresponda a resposta do usuário por **tipo e id** e leia seus atributos retornados. Não assuma que o e-mail ou outros campos privados estejam visíveis para um aluno.
6. Se o vínculo estiver ausente ou a pesquisa do usuário não estiver disponível, retenha o status disponível do envio e comente sem inventar os detalhes do revisor. Não há um caminho de inclusão de aprendizagem externa mais profunda para usar.

O `value` em uma resposta de campo também é variável na forma: pode ser um valor de texto, número, booleano, ID de opção suspensa ou objeto estruturado. Selecione sua interpretação na definição do campo e, para os campos do sistema abaixo, na ID do campo. Esta é a navegação de valor, não a expansão de recursos relacionados.

## Campos de recursos e valores permitidos

### Envio de aprendizado externo

| Localização do JSON | Valor | Comportamento de leitura/gravação |
| --- | --- | --- |
| `data.id` | Sequência de caracteres da ID de envio | Retornado na criação/lista/detalhe; PUT tem como destino a ID do caminho, não uma ID de corpo |
| `data.type` | `externalLearning` | Usar este tipo exato em corpos de solicitação |
| `attributes.title` | Título do envio | Projeção somente leitura da resposta com ID `title`; escreva a resposta em `fields` |
| `attributes.submissionUrl` | URL do anexo quando disponível | A gravação condicional; as regras para criar/atualizar URL são diferentes |
| `attributes.fields` | Matriz de objetos de resposta | Necessário na criação; opcional na atualização; um array fornecido substitui as respostas armazenadas |
| `attributes.creationSource` | Origem da criação | Conjuntos de criação `LEARNER`; não podem ser gravados aqui |
| `attributes.status` | `PENDING`, `APPROVED` ou `REJECTED` | Conjuntos de criação pendentes; o status da revisão não é gravável aqui |
| `attributes.createdAt` | Carimbo de data/hora de criação | Atribuído ao servidor, somente leitura |
| `attributes.modifiedAt` | Carimbo de data/hora de modificação | Mantido pelo servidor, somente leitura |
| `attributes.reviewedAt` | Revisar carimbo de data/hora quando disponível | Somente leitura; pode ser omitido |
| `attributes.reviewerComment` | Comentário do revisor quando disponível | Somente leitura; pode ser omitido |
| `relationships.reviewerUserId.data` | Tipo de usuário/ligação de ID quando disponível | Somente leitura; expansão sem inclusão |

### Configurações e definições de campo

| Atributo de configurações | Significado |
| --- | --- |
| `enabled` | Se os novos envios de aprendizado externo estão ativados para a conta |
| `coreFields` | Principais definições de campo com configuração de conta |
| `customFields` | Definições de campo definidas pela conta |
| `updatedAt` | Carimbo de data/hora da atualização de configurações quando disponível |

| Chave de definição de campo | Significado da integração |
| --- | --- |
| `id` | ID de campo estável a ser usada em uma resposta de envio |
| `label`, `description` | Para um campo principal, uma cadeia de caracteres de chave de localização como `text.externallearning.title` e `text.externallearning.title.desc`; não é um mapa de localidade. Para um campo personalizado, mapas de localidade para texto para apresentar o campo |
| `type` | Tipo de valor; use-o para escolher a entrada apropriada e o valor JSON |
| `enabled` | Somente definições habilitadas aceitam respostas enviadas |
| `mandatory` | Um campo obrigatório habilitado deve estar presente quando uma matriz de campos é fornecida; os anexos são tratados separadamente |
| `editable` | Se a definição pode ser configurada por meio da administração; não a permissão para um aluno alterar as configurações |
| `default` | Indica uma definição principal/padrão em vez de um campo criado por conta |
| `order` | Ordem de apresentação de campo |
| `options` | Entradas suspensas que contêm `option_id` e informações de rótulo |

As matrizes contêm objetos, não sequências simples. Se a referência de API apresentar esses arrays como listas de strings, use as formas de objeto e as chaves exatas mostradas aqui.

### Valores de campo permitidos

| Tipo | Valor para enviar | Regra importante |
| --- | --- | --- |
| `TEXT` | Cadeia de caracteres não vazia | Em POST e PUT, uma resposta `TEXT` (incluindo os campos `title` e `description_notes` principais) é rejeitada com HTTP 400 e “Campo”<fieldId>&#39; tem um valor inválido” se contiver qualquer uma destas sequências, comparado sem levar em conta maiúsculas e minúsculas: `<script`, `javascript:`, `--`, `/*`, `*/`, `; drop ` ou uma aspa simples ou dupla seguida de um espaço, `or` e um espaço. Esta é uma lista fixa de sequências rejeitadas, não um desinfetante geral. Enviar informações de aprendizado simples e precisas |
| `NUMBER` | Valor compatível com inteiro | Manter no intervalo de inteiros; este tipo escalar é diferente do campo de pontuação estruturada |
| `CHECKBOX` | JSON `true` ou `false` | Cadeias de caracteres verdadeiro/falso normalizadas também são aceitas; sim/não e 1/0 não são equivalentes |
| `DROPDOWN` | Cadeia de caracteres `option_id` selecionada | Use a ID de opção retornada pelas configurações, não o rótulo |
| `TIMESTAMP` | Carimbo de data e hora ISO 8601 para uma definição escalar | Use um valor UTC com Z; o campo de data do sistema usa um objeto |
| `FILE_UPLOAD` | URL do Anexo em `attributes.submissionUrl` | Não colocar uma resposta de carregamento de arquivo em `fields` |
| `JSON_OBJECT` | Valor estruturado do sistema | Usado para pontuação, data e duração; não é uma resposta arbitrária de objeto personalizado |

A resposta `type` pode ser omitida. Quando fornecido para um campo comum, deve corresponder à definição. Os campos de sistema estruturados `score`, `date` e `duration` também aceitam seus rótulos de tipo válidos mais antigos, mas seus valores ainda usam as estruturas de objeto abaixo. Preferir o tipo atual retornado pelas configurações.

### Campos estruturados do sistema

Estes são **entradas de resposta individual**, POST ou PUT incompletos. Obtenha cada ID de campo de `GET /externalLearningSettings`, confirme se está habilitada e inclua outras respostas obrigatórias em um envio completo.

A **Duração** usa `timeSpan` e `period`:

```json
{
  "id": "duration",
  "type": "JSON_OBJECT",
  "value": {
    "timeSpan": 6,
    "period": "HOURS"
  }
}
```

`timeSpan` deve ser um inteiro positivo. Os valores de período permitidos são **MINUTOS, HORAS, DIAS, SEMANAS, MESES, ANOS**, exatamente em maiúsculas.

**Data** usa `start_date` e `end_date`:

```json
{
  "id": "date",
  "type": "JSON_OBJECT",
  "value": {
    "start_date": "2026-05-15T09:00:00Z",
    "end_date": "2026-05-15T15:00:00Z"
  }
}
```

Forneça pelo menos um carimbo de data/hora quando a resposta de data for necessária ou preenchida. Uma data de início não deve ser anterior a **1900-01-01T00:00:00Z**. Se ambas as datas forem fornecidas, o início deverá ser anterior ou igual ao fim. As datas iniciais futuras não são rejeitadas por essa regra de data, portanto, aplique as verificações de precisão do fluxo de trabalho de aprendizado. Valores de data interna nulos são removidos em vez de preservados como carimbos de data/hora.

A **Pontuação** usa `max_score` e `achieved_score`:

```json
{
  "id": "score",
  "type": "JSON_OBJECT",
  "value": {
    "max_score": 100,
    "achieved_score": 88
  }
}
```

Ambos os valores de pontuação devem ser inteiros quando preenchidos. A pontuação máxima não pode ser negativa e a pontuação obtida não pode excedê-la. Defina a pontuação obtida como um valor não negativo em sua integração; uma pontuação obtida negativa não é rejeitada explicitamente pela mesma verificação de negativo-máximo.

Nenhuma pontuação padrão, data de aprendizado ou duração é preenchida em uma resposta omitida. Uma resposta estruturada opcional pode estar vazia, mas prefira omitir uma resposta opcional quando não houver nenhum valor a ser gravado. Definições e regras de valor necessárias ainda se aplicam.

### Os campos de solicitação são mais estreitos que os campos de resposta

Somente `submissionUrl` e `fields` são aceitos como atributos de gravação de envio. Não copie uma resposta GET diretamente em uma gravação. Em particular, não envie `attributes.title`, status, origem da criação, carimbos de data/hora, comentários de revisão ou relações de revisor como alterações.

Valores não graváveis conhecidos podem retornar **Campo Inesperado**, enquanto atributos desconhecidos podem ser ignorados. Os atributos ignorados não são prova de uma atualização com suporte. Omitir `data.id` em ambos os exemplos de gravação: a criação atribui uma ID e o PUT usa a ID do caminho.

Em PUT, nulo ou omitido `fields` deixa as respostas existentes inalteradas. Um array fornecido os substitui. Um `submissionUrl` nulo, omitido ou vazio não exclui o anexo existente. Não há operação de exclusão de anexo público nesta família.

## Ponto de Extremidade 1

**GET /externalLearningSettings**

### Finalidade e acesso

Leia a configuração de aprendizado externo da conta antes de apresentar um formulário ou preparar uma gravação. A resposta fornece os IDs de campo reais, valores ativados/obrigatórios, tipos de valor e IDs de opção suspensa necessários para as outras operações.

| Aluno | Administrador | Permissão | Taxa | Êxito |
| --- | --- | --- | --- | --- |
| Compatível com a conta do aluno | Sem suporte | `learner:read` | 15 solicitações/minuto | 200; `externalLearningSettings` recurso |

A capacidade de um administrador de configurar a conta não autoriza essa GET com um token de contexto de administrador.

### Parâmetros e solicitação

| Parâmetro | Localização | Obrigatório | Padrão ou significado |
| --- | --- | --- | --- |
| Nenhum para seleção de conta | Caminho/consulta | Não se aplica | A conta vem do contexto de aluno autenticado |
| `fields[externalLearningSettings]` | Consulta | Não | Seleção opcional de campos retornados; caso contrário, campos não nulos disponíveis |

**Nenhum corpo.** A solicitação de limpeza é:

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalLearningSettings
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Resposta e descoberta de campo

A conta tem seis campos principais padrão: `title`, `description_notes`, `date`, `score`, `duration` e `attachments`. Somente `title` é obrigatório por padrão e `title` não pode ser editado. Um administrador pode alterar as configurações ativadas e obrigatórias dos outros campos principais, portanto, leia as definições atuais antes de criar um envio. A **configuração de conta de exemplo** abreviada a seguir mostra `title` conforme necessário, os outros campos principais listados como opcionais e uma lista suspensa personalizada opcional. Ele omite o campo principal `description_notes`. Esses sinalizadores de exemplo e UUIDs não são padrões universais.

```json
{
  "data": {
    "id": "51001",
    "type": "externalLearningSettings",
    "attributes": {
      "enabled": true,
      "updatedAt": "2026-05-01T09:00:00.000Z",
      "coreFields": [
        {
          "id": "title",
          "label": "text.externallearning.title",
          "description": "text.externallearning.title.desc",
          "type": "TEXT",
          "enabled": true,
          "mandatory": true,
          "editable": false,
          "default": true,
          "order": 0
        },
        {
          "id": "duration",
          "label": "text.externallearning.duration",
          "description": "text.externallearning.duration.desc",
          "type": "JSON_OBJECT",
          "enabled": true,
          "mandatory": false,
          "editable": true,
          "default": true,
          "order": 1
        },
        {
          "id": "date",
          "label": "text.externallearning.date",
          "description": "text.externallearning.date.desc",
          "type": "JSON_OBJECT",
          "enabled": true,
          "mandatory": false,
          "editable": true,
          "default": true,
          "order": 2
        },
        {
          "id": "score",
          "label": "text.externallearning.score",
          "description": "text.externallearning.score.desc",
          "type": "JSON_OBJECT",
          "enabled": true,
          "mandatory": false,
          "editable": true,
          "default": true,
          "order": 3
        },
        {
          "id": "attachments",
          "label": "text.externallearning.attachments",
          "description": "text.externallearning.attachments.desc",
          "type": "FILE_UPLOAD",
          "enabled": true,
          "mandatory": false,
          "editable": true,
          "default": true,
          "order": 4
        }
      ],
      "customFields": [
        {
          "id": "11111111-2222-4333-8444-555555555555",
          "label": {
            "en_US": "Learning category"
          },
          "type": "DROPDOWN",
          "enabled": true,
          "mandatory": false,
          "editable": true,
          "default": false,
          "order": 0,
          "options": [
            {
              "option_id": "aaaaaaaa-bbbb-4ccc-8ddd-eeeeeeeeeeee"
            },
            {
              "option_id": "bbbbbbbb-cccc-4ddd-8eee-ffffffffffff"
            }
          ]
        }
      ]
    }
  }
}
```

Ler `data.id` como identificador de configurações/conta. Para cada campo enviado, copie seu `id` de `coreFields` ou `customFields`. Para o menu suspenso de exemplo, copie um `options[].option_id` retornado para o `value` da resposta. Para um campo personalizado ou uma opção suspensa, resolva o rótulo do mapa de localidade para exibição. Para um campo principal, `label` e `description` são chaves de localização, como `text.externallearning.title`, não exibem texto e não mapas de localidade; não os analise como mapas e mostre seu próprio texto para campos principais. Nunca substitua um rótulo pelo `id` do campo.

Quando nenhum registro de configurações de conta está configurado, um recurso de configurações ainda pode ser retornado com `enabled=false`, definições de núcleo padrão e `customFields=[]`. `updatedAt` pode estar ausente. Um esquema padrão não é evidência de que a criação está habilitada.

### Paginação, classificação e inclusão

Há um recurso de configurações, sem controles de paginação ou classificação. A inclusão não é compatível com chamadas de alunos; chamadas de administrador não são totalmente compatíveis. Definições principais e personalizadas são atributos, não recursos incluídos.

### Erros e verificações

| Condição | Resposta para inspecionar | Próxima verificação |
| --- | --- | --- |
| Função efetiva incorreta | 401; `Unauthorized Access` | O administrador de integração verifica as concessões do aplicativo; o desenvolvedor usa o contexto do aluno |
| Chave ou valor de campo esparso inválido | 400; `Incorrect field key` ou `Incorrect field value` | O desenvolvedor corrige a consulta; esta não é uma alteração de configuração do campo de conta |
| Falha de solicitação interna | Título/detalhes do erro, que pode incluir um título de erro interno 400 | Siga as [etapas de falha interna](#troubleshoot-errors) |

Uma resposta `enabled=false` são dados de configuração, não uma GET com falha. Peça ao administrador para revisar as configurações de disponibilidade e campo antes de um novo envio.

## Ponto de Extremidade 2

**GET /externalLearnings**

### Finalidade e acesso

Exiba o histórico de envio do aluno conectado e os status de revisão atuais. A lista não pode ser direcionada a outro usuário nem transformada em uma exportação de conta administrativa.

| Aluno | Administrador | Permissão | Taxa | Êxito |
| --- | --- | --- | --- | --- |
| Envios próprios na conta do token | Sem suporte | `learner:read` | 15 solicitações/minuto | 200; matriz `data` |

### Parâmetros

| Parâmetro | Localização | Obrigatório | Padrão | Uso permitido |
| --- | --- | --- | --- | --- |
| `page[offset]` | Consulta | Não | 0 | Número inteiro não negativo abaixo de 5000 |
| `page[limit]` | Consulta | Não | 10 | Máximo 100 sem inclusão; usar um limite positivo |
| `fields[externalLearning]` | Consulta | Não | Campos não nulos disponíveis | Nomes de campos de resposta separados por vírgula |

Não há suporte para ID de usuário, filtro de status, IDs de lote, classificação ou parâmetros de cursor. Não adicionar inclusão: não expande os resultados e reduz a validação do limite de páginas para 10.

### Exemplo de solicitação de limpeza e paginação

**Nenhum corpo.** Iniciar sem adições de consulta:

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalLearnings
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Para demonstrar uma página pequena:

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalLearnings?page[offset]=0&page[limit]=2
Authorization: Bearer <access-token>
```

Uma página de dois registros abreviada, usando o host dos EUA apenas como exemplo:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/externalLearnings?page[offset]=0&page[limit]=2",
    "next": "https://learningmanager.adobe.com/primeapi/v2/externalLearnings?page[offset]=2&page[limit]=2"
  },
  "data": [
    {
      "id": "86001",
      "type": "externalLearning",
      "attributes": {
        "title": "Project facilitation workshop",
        "creationSource": "LEARNER",
        "status": "PENDING",
        "createdAt": "2026-05-18T14:20:00.000Z",
        "modifiedAt": "2026-05-18T14:20:00.000Z",
        "fields": [
          {
            "id": "title",
            "type": "TEXT",
            "value": "Project facilitation workshop"
          }
        ]
      }
    },
    {
      "id": "86002",
      "type": "externalLearning",
      "attributes": {
        "title": "Data visualization clinic",
        "creationSource": "LEARNER",
        "status": "APPROVED",
        "createdAt": "2026-05-18T10:00:00.000Z",
        "modifiedAt": "2026-05-18T12:00:00.000Z",
        "reviewedAt": "2026-05-18T12:00:00.000Z",
        "reviewerComment": "Completion evidence accepted.",
        "fields": [
          {
            "id": "title",
            "type": "TEXT",
            "value": "Data visualization clinic"
          },
          {
            "id": "duration",
            "type": "JSON_OBJECT",
            "value": {
              "timeSpan": 2,
              "period": "HOURS"
            }
          }
        ]
      },
      "relationships": {
        "reviewerUserId": {
          "data": {
            "id": "48201",
            "type": "user"
          }
        }
      }
    }
  ]
}
```

Os registros são ordenados por hora da modificação, não por título ou data de criação. Leia cada membro da matriz e preserve cada `data[].id` para chamadas de atualização ou detalhes. Use o host regional da conta ao seguir a continuação.

Um resultado vazio é uma resposta bem-sucedida, por exemplo:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/externalLearnings?page[offset]=2&page[limit]=2"
  },
  "data": []
}
```

### Paginação, classificação e inclusão

Siga as [proteções de paginação](#conventions-pagination-and-include-support), incluindo limites positivos, verificações de link repetido e o teto de deslocamento. Um próximo link não garante outro registro. As verificações de deslocamento não são pontos de verificação incrementais duráveis.

A classificação é corrigida para a primeira modificação mais recente. A inclusão não é suportada pelos alunos; as operações administrativas não são suportadas. A presença do link de revisor não expande um perfil de usuário.

### Erros e verificações

| Condição | HTTP/title | Próxima verificação |
| --- | --- | --- |
| Deslocamento ou limite negativo | 400; título de solicitação incorreta | Desenvolvedor corrige a consulta numérica |
| Limite acima do máximo | 400; `Page limit exceeded` | O desenvolvedor usa 100 ou menos sem inclusão; remover inclusão sem suporte |
| Deslocamento 5000 ou maior | 400; `Page limit exceeded` | O desenvolvedor pára no teto suportado; não há substituto para o cursor |
| Valor de consulta não inteiro | 400; título do erro de entrada | Desenvolvedor fornece números inteiros |
| Acesso a função ou token incorreto | 401; erro de autorização | O administrador de integração verifica as concessões; o desenvolvedor usa o contexto do aluno |
| Falha de solicitação interna | Título/detalhes do erro | Seguir [solução de problemas](#troubleshoot-errors) |

Nenhuma correspondência retornou `data=[]`, não é um erro não encontrado. Um administrador não pode tornar visíveis os envios de outro aluno adicionando uma consulta de ID de usuário a este ponto de extremidade.

## Ponto de Extremidade 3

**POST /externalLearnings**

### Finalidade e acesso

Crie um novo envio para o aluno autenticado. Cada POST bem-sucedido cria um novo registro. O novo registro começa no status `PENDING` com `creationSource=LEARNER`.

| Aluno | Administrador | Permissão | Taxa | Êxito |
| --- | --- | --- | --- | --- |
| Criar envio próprio | Sem suporte | `learner:write` | 15 solicitações/minuto | **201 Criado**; um recurso `externalLearning` |

Use `learner:read` também quando o fluxo de trabalho ler configurações, preparar informações de carregamento ou confirmar o resultado. Não há parâmetro de caminho/consulta de ID de usuário nem criação administrativa em nome desta família.

### Parâmetros e carga

| Parâmetro ou chave JSON | Localização | Obrigatório | Significado |
| --- | --- | --- | --- |
| `data.type` | corpo JSON | Sim | Valor exato `externalLearning` |
| `data.attributes.fields` | corpo JSON | Sim | Matriz de respostas; incluir todos os campos obrigatórios não anexados habilitados |
| `data.attributes.submissionUrl` | corpo JSON | Condicional | URL de upload S3 compatível; obrigatório na criação quando os anexos estão ativados e são obrigatórios |
| `fields[externalLearning]` | Consulta | Não | Seleção opcional dos campos de resposta; não altera a validação da carga útil |

Não envie `data.id`, um relacionamento do aluno, status, carimbos de data/hora, uma alteração de título de nível superior ou informações do revisor. Coloque a resposta de título em `fields`.

### Pré-requisitos e valores para substituir

1. **Administrador de integração:** confirme `learner:write` e o contexto do aluno; conceda `learner:read` para o fluxo de trabalho de leitura/confirmação.
2. **Administrador e desenvolvedor:** leia as configurações atuais e confirme `enabled=true`. Confirme os campos ativados/obrigatórios e a definição de anexos.
3. **Desenvolvedor:** obtenha todas as IDs de campo e IDs de opção de lista suspensa de `GET /externalLearningSettings`. Substitua os UUIDs fictícios e os valores de aprendizado no exemplo escolhido.
4. **Aluno:** confirme se a experiência enviada, as datas, a duração, a pontuação e a evidência descrevem seu próprio aprendizado.
5. **Desenvolvedor:** ao incluir um anexo, conclua o carregamento com suporte e substitua a URL S3 fictícia pela URL real do arquivo carregado antes de enviar o POST.

Escolha um dos exemplos a seguir; eles são alternativas, não uma sequência de duas solicitações. O envio de ambos cria dois envios.

### Exemplo A: envio somente de título, sem anexo

**Método/caminho:** `POST https://learningmanager.adobe.com/primeapi/v2/externalLearnings`.

**Permissão necessária:** `learner:write`.

**Pré-requisito de conta:** a definição `title` está habilitada e é o único campo obrigatório sem anexo; os anexos são opcionais ou desabilitados. Isso corresponde aos pressupostos dos campos obrigatórios nas configurações de exemplo. Se a conta tiver campos obrigatórios adicionais ou anexos obrigatórios, este corpo não será suficiente.

**Substituir:** O título de aprendizado. Confirme a ID do campo `title` em relação às configurações retornadas.

```http
POST https://learningmanager.adobe.com/primeapi/v2/externalLearnings
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Corpo JSON pronto para colar:

```json
{
  "data": {
    "type": "externalLearning",
    "attributes": {
      "fields": [
        {
          "id": "title",
          "type": "TEXT",
          "value": "Project facilitation workshop"
        }
      ]
    }
  }
}
```

### Exemplo B: campos e evidência de preenchimento

**Método/caminho:** `POST https://learningmanager.adobe.com/primeapi/v2/externalLearnings`.

**Permissão necessária:** `learner:write`; as informações de carregamento e as configurações exibem adicionalmente `learner:read`.

**Pré-requisitos da conta:** título, duração, data, pontuação, o menu suspenso personalizado selecionado e anexos estão habilitados. Inclua todos os outros campos obrigatórios configurados pela conta. Os sinalizadores opcionais/obrigatórios do exemplo não são padrões universais.

**Substituir:** a URL S3, o UUID de campo personalizado, o UUID de opção, o título, as datas, a duração e a pontuação. Os UUIDs de campo/opção vêm de `GET /externalLearningSettings`; a URL do anexo vem do carregamento com suporte concluído, não de um caminho CDN construído.

```http
POST https://learningmanager.adobe.com/primeapi/v2/externalLearnings
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Corpo JSON pronto para colar:

```json
{
  "data": {
    "type": "externalLearning",
    "attributes": {
      "submissionUrl": "https://example-upload-bucket.s3.us-east-1.amazonaws.com/external-learning/33333333-4444-4555-8666-777777777777/workshop.pdf",
      "fields": [
        {
          "id": "title",
          "type": "TEXT",
          "value": "Project facilitation workshop"
        },
        {
          "id": "duration",
          "type": "JSON_OBJECT",
          "value": {
            "timeSpan": 6,
            "period": "HOURS"
          }
        },
        {
          "id": "date",
          "type": "JSON_OBJECT",
          "value": {
            "start_date": "2026-05-15T09:00:00Z",
            "end_date": "2026-05-15T15:00:00Z"
          }
        },
        {
          "id": "score",
          "type": "JSON_OBJECT",
          "value": {
            "max_score": 100,
            "achieved_score": 88
          }
        },
        {
          "id": "11111111-2222-4333-8444-555555555555",
          "type": "DROPDOWN",
          "value": "aaaaaaaa-bbbb-4ccc-8ddd-eeeeeeeeeeee"
        }
      ]
    }
  }
}
```

Este URL é um exemplo de armazenamento fictício e não identifica um arquivo carregado. O campo `attachments` é representado por `submissionUrl`; não coloque também uma resposta `FILE_UPLOAD` em `fields`.

### Suporte a upload de APIs

Eles oferecem suporte a operações **diversas**, não a operações adicionais sob a marca de aprendizado externa.

| Suporte à leitura | Permissão do aluno | Parâmetros | Informações retornadas |
| --- | --- | --- | --- |
| `GET /uploadInfo` | `learner:read` | Nenhum; sem corpo | Informações de carregamento de objeto simples com chaves `awsKey`, `bucket`, `key`, `region` |
| `GET /uploadSignature` | `learner:read` | Consulta obrigatória `to_sign` e `datetime`; sem corpo | Valor de objeto simples `Signature` |

Use o carregador compatível da conta com suas informações de upload e requisitos de assinatura. Não publique credenciais de upload, entradas de assinatura, assinaturas ou URLs de arquivos confidenciais. O POST de aprendizado externo envia o URL do arquivo carregado e os campos de envio, não o conteúdo do arquivo binário.

Uma URL de criação fornecida deve ser uma URL HTTPS S3 com suporte. Um site arbitrário, um caminho de arquivo local ou um URL CDN retornado não substitui essa entrada de criação. O serviço transfere evidências aceitas para seu local de entrega de conteúdo, portanto, o `submissionUrl` retornado pode ser diferente do URL S3 enviado.

### Resposta e confirmação

Por exemplo, um sucesso ilustrativo é **201 Criado**:

```json
{
  "data": {
    "id": "86001",
    "type": "externalLearning",
    "attributes": {
      "title": "Project facilitation workshop",
      "creationSource": "LEARNER",
      "status": "PENDING",
      "createdAt": "2026-05-18T14:20:00.000Z",
      "modifiedAt": "2026-05-18T14:20:00.000Z",
      "fields": [
        {
          "id": "title",
          "type": "TEXT",
          "value": "Project facilitation workshop"
        }
      ]
    }
  }
}
```

1. Leia os `data.id` e `data.type` retornados. Mantenha a ID de envio atribuída pela resposta; não use a ID de amostra como uma entrada sem descobrir um registro real.
2. Confirme a matriz de título e resposta. Para um envio de anexo, inspecione o `submissionUrl` retornado em vez de assumir que ele é igual à entrada S3.
3. Confirme `status=PENDING`. Uma criação bem-sucedida não significa que a evidência foi aprovada ou que outras realizações de aprendizado foram concedidas.
4. Leia `GET /externalLearnings/{id}` com o mesmo contexto de aluno e a mesma ID retornada real quando a confirmação for necessária. A lista também fornece IDs de envio.
5. Se uma solicitação atingir o tempo limite ou retornar um erro incerto, inspecione a lista antes de enviar o POST novamente. Retornar o resultado pode falhar após uma alteração, e outro POST pode criar um envio duplicado.

O painel de resposta da referência de API pode listar 200 para criação; trate a resposta de recurso **201 Criado** para esta operação. Não exija um relacionamento de revisor ou comentário de revisão em um registro pendente. A entrega da notificação não é um critério de êxito para criação.

### Paginação, classificação, inclusão e erros

A resposta da criação é um recurso, não uma lista paginada. Não há controles de classificação ou inclusão. A criação de administradores e a inclusão de administradores não são compatíveis.

| Condição | Resposta pública | Recuperação |
| --- | --- | --- |
| Matriz de dados ou campos obrigatórios ausentes | 400; dados/campo sem título | Corrigir o corpo completo do JSON |
| Recurso desativado | 403; `ERROR_NO_PERMISSION` | O administrador verifica o estado habilitado para aprendizado externo |
| Campo ou resposta ausente/desabilitado/inválido | 400; `ERROR_BAD_REQUEST` com detalhes de campo | Atualize as configurações e corrija IDs, respostas necessárias e valores |
| URL de anexo não permitida ou inválida | 400; `ERROR_BAD_REQUEST` com detalhes de URL | Verificar as configurações de anexos e a URL de upload S3 real |
| Valores de carga somente leitura | 400; `Field Unexpected` | Remover alterações somente de resposta |
| Função/acesso de token incorreto | 401; erro de autorização | Verificar o contexto do aluno e as concessões |
| Falha de transferência, interna ou de readback | Detalhes do erro; uma falha interna pode ser 400 | Verificar o estado existente antes de repetir a criação |

Use as etapas ordenadas e específicas do proprietário em [Solucionar erros](#troubleshoot-errors).

## Ponto de Extremidade 4

**GET /externalLearnings/{id}**

### Finalidade e acesso

Leia o próprio envio do aluno autenticado, incluindo os campos disponíveis e as informações de revisão. Use-o para confirmar uma gravação ou exibir o status de uma submissão.

| Aluno | Administrador | Permissão | Taxa | Êxito |
| --- | --- | --- | --- | --- |
| Envio próprio na conta do token | Sem suporte | `learner:read` | 15 solicitações/minuto | 200; um recurso `externalLearning` |

### Parâmetros e solicitação

| Parâmetro | Localização | Obrigatório | Significado |
| --- | --- | --- | --- |
| `id` | Caminho | Sim | ID de envio retornada pelo POST ou pela lista de alunos |
| `fields[externalLearning]` | Consulta | Não | Seleção opcional de campo de resposta |

**Nenhum corpo.** Substitua a ID fictícia por uma ID real obtida de `POST /externalLearnings` ou `GET /externalLearnings` no mesmo contexto de aluno.

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalLearnings/86002
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Um exemplo de envio aprovado abreviado:

```json
{
  "data": {
    "id": "86002",
    "type": "externalLearning",
    "attributes": {
      "title": "Data visualization clinic",
      "creationSource": "LEARNER",
      "status": "APPROVED",
      "createdAt": "2026-05-18T10:00:00.000Z",
      "modifiedAt": "2026-05-18T12:00:00.000Z",
      "reviewedAt": "2026-05-18T12:00:00.000Z",
      "reviewerComment": "Completion evidence accepted.",
      "fields": [
        {
          "id": "title",
          "type": "TEXT",
          "value": "Data visualization clinic"
        },
        {
          "id": "duration",
          "type": "JSON_OBJECT",
          "value": {
            "timeSpan": 2,
            "period": "HOURS"
          }
        }
      ]
    },
    "relationships": {
      "reviewerUserId": {
        "data": {
          "id": "48201",
          "type": "user"
        }
      }
    }
  }
}
```

### Ler a resposta

- `data.id` e `data.type` identificam o envio.
- `data.attributes.fields` contém entradas de resposta. Corresponda cada entrada às configurações por ID de campo e, em seguida, interprete sua `value` usando as regras de campo de definição/sistema.
- `reviewedAt`, `reviewerComment` e `relationships.reviewerUserId` podem ser omitidos. A sua ausência não é uma garantia universal sem revisão.
- Quando existe um vínculo de revisor, seu `type=user` e ID podem ser usados em um `GET /users/{id}` autorizado. Veja o [passo-a-passo de chamada limpa](#conventions-pagination-and-include-support); nenhum perfil de usuário incluído é retornado por este ponto de extremidade.

### Paginação, classificação, inclusão e erros

Esta é uma leitura de recurso único, sem paginação ou classificação. Os caminhos de inclusão e aninhados não são compatíveis com os alunos; as operações de administrador não são compatíveis.

Uma ID de envio ausente, estrangeira ou não numérica retorna **400**, com `code=OBJECT_DOESNT_EXIST` e título **O objeto não existe**. Não é uma resposta de detalhe vazia bem-sucedida. A lista de alunos, por outro lado, pode retornar com êxito uma matriz vazia.

| Condição | Resposta para inspecionar | Próxima verificação |
| --- | --- | --- |
| Envio indisponível para o aluno | 400; `OBJECT_DOESNT_EXIST` | Redescubra uma ID de envio própria da lista; preserve o contexto de token/conta |
| Função/acesso incorreto | 401; erro de autorização | O administrador de integração verifica as concessões; o desenvolvedor usa o contexto do aluno |
| Campos selecionados inválidos | 400; campo-título da seleção | Corrigir a consulta do campo de resposta |
| Falha interna | Título/detalhes do erro | Seguir [Solução de problemas](#troubleshoot-errors) |

Um administrador não pode autorizar essa leitura fornecendo uma ID copiada da conta ou envio de outro aluno.

## Ponto de Extremidade 5

**PUT /externalLearnings/{id}**

### Finalidade e acesso

Atualizar o próprio envio pendente do aluno. Esta operação usa PUT, mas os atributos de gravação omitidos permanecem inalterados. Uma matriz `fields` fornecida substitui todas as respostas armazenadas; não é uma mesclagem apenas das entradas editadas.

| Aluno | Administrador | Permissão | Taxa | Êxito |
| --- | --- | --- | --- | --- |
| Próprio envio pendente | Sem suporte | `learner:write` | 15 solicitações/minuto | 200; recurso `externalLearning` atualizado |

Os envios aprovados e rejeitados não podem ser editados com esta operação. Os envios pendentes existentes podem permanecer editáveis quando a conta desativar novos envios para aprendizado externo. A propriedade e as verificações de campo/valor ainda são aplicáveis.

### Parâmetros e carga

| Parâmetro ou chave JSON | Localização | Obrigatório | Significado |
| --- | --- | --- | --- |
| `id` | Caminho | Sim | ID de envio próprio obtida do POST ou da lista/detalhes do aluno |
| `data.type` | corpo JSON | Sim | `externalLearning` |
| `data.attributes.fields` | corpo JSON | Não | Se fornecido, matriz completa de respostas de substituição com campos obrigatórios ativados |
| `data.attributes.submissionUrl` | corpo JSON | Não | Novo URL S3 compatível para substituição de anexo; o URL CDN retornado real não é substituição |
| `fields[externalLearning]` | Consulta | Não | Seleção opcional de campo de resposta |

A solicitação é um **PUT de corpo JSON**, não uma chamada somente de consulta ou um PATCH. Não inclua `data.id`: o caminho identifica o destino, e uma ID de corpo não é usada como uma verificação de igualdade ou simultaneidade.

### Pré-requisitos e valores para substituir

1. **Administrador de Integração:** confirme `learner:write` e o contexto do aluno, além de `learner:read` para preparação e confirmação.
2. **Desenvolvedor:** obtenha a ID de envio real do POST ou `GET /externalLearnings` e leia seus detalhes com o mesmo contexto de aluno.
3. **Aluno e desenvolvedor:** confirme `status=PENDING`. A amostra aprovada com ID 86002 é para um exemplo somente leitura; os exemplos de atualização têm como alvo o manequim com ID pendente 86001.
4. **Administrador e desenvolvedor:** revise as definições de campo atuais. Inclua todos os campos obrigatórios ativados ao substituir respostas e retenha todas as respostas opcionais que devem permanecer armazenadas.
5. **Desenvolvedor:** substitua todas as IDs/UUIDs e valores de amostra. Para um novo anexo, use o upload S3 concluído real e confirme se os anexos aceitam o novo URL.

### Exemplo A: substitua a matriz de respostas, mantenha o anexo

**Método/caminho:** `PUT https://learningmanager.adobe.com/primeapi/v2/externalLearnings/86001`.

**Permissão necessária:** `learner:write`.

**Pré-requisitos:** o destino real pertence ao aluno e está pendente. Todas as cinco definições de resposta listadas são habilitadas; o corpo inclui todos os campos obrigatórios habilitados. O campo suspenso fictício e as IDs de opção devem ser substituídos por valores de `GET /externalLearningSettings`.

**Substituir:** ID de envio do caminho da criação/lista, UUIDs suspensos das configurações e os valores de aprendizado. A omissão de `submissionUrl` deixa qualquer anexo armazenado inalterado.

```http
PUT https://learningmanager.adobe.com/primeapi/v2/externalLearnings/86001
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Corpo JSON pronto para colar:

```json
{
  "data": {
    "type": "externalLearning",
    "attributes": {
      "fields": [
        {
          "id": "title",
          "type": "TEXT",
          "value": "Project facilitation workshop - completed"
        },
        {
          "id": "duration",
          "type": "JSON_OBJECT",
          "value": {
            "timeSpan": 6,
            "period": "HOURS"
          }
        },
        {
          "id": "date",
          "type": "JSON_OBJECT",
          "value": {
            "start_date": "2026-05-15T09:00:00Z",
            "end_date": "2026-05-15T15:00:00Z"
          }
        },
        {
          "id": "score",
          "type": "JSON_OBJECT",
          "value": {
            "max_score": 100,
            "achieved_score": 92
          }
        },
        {
          "id": "11111111-2222-4333-8444-555555555555",
          "type": "DROPDOWN",
          "value": "aaaaaaaa-bbbb-4ccc-8ddd-eeeeeeeeeeee"
        }
      ]
    }
  }
}
```

Não reduza este corpo apenas à entrada da pontuação se o título ou outros campos forem obrigatórios. Uma resposta opcional omitida de um array de substituição fornecido não é preservada automaticamente.

### Exemplo B: substituir somente o anexo

**Método/caminho:** `PUT https://learningmanager.adobe.com/primeapi/v2/externalLearnings/86001`.

**Permissão necessária:** `learner:write`; configurações/leituras de carregamento requerem `learner:read`.

**Pré-requisitos:** possui destino pendente e um carregamento S3 concluído com suporte; os anexos aceitam uma nova URL. Nenhuma matriz de respostas foi fornecida, portanto as respostas existentes permanecem inalteradas.

**Substituir:** a ID do caminho da criação/lista e a URL fictícia pela URL S3 real carregada.

```http
PUT https://learningmanager.adobe.com/primeapi/v2/externalLearnings/86001
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Corpo JSON pronto para colar:

```json
{
  "data": {
    "type": "externalLearning",
    "attributes": {
      "submissionUrl": "https://example-upload-bucket.s3.us-east-1.amazonaws.com/external-learning/88888888-9999-4aaa-8bbb-cccccccccccc/workshop-updated.pdf"
    }
  }
}
```

O URL de exemplo não é um upload real. Não altere um anexo editando uma URL de CDN ou reenviando uma URL de CDN diferente retornada: uma entrada de CDN reconhecida é ignorada para substituição. Uma URL nula, ausente ou vazia também não limpa o anexo.

### Resposta e confirmação

Por exemplo, um recurso **200 OK** ilustrativo é:

```json
{
  "data": {
    "id": "86001",
    "type": "externalLearning",
    "attributes": {
      "title": "Project facilitation workshop - completed",
      "creationSource": "LEARNER",
      "status": "PENDING",
      "createdAt": "2026-05-18T14:20:00.000Z",
      "modifiedAt": "2026-05-18T14:30:00.000Z",
      "fields": [
        {
          "id": "title",
          "type": "TEXT",
          "value": "Project facilitation workshop - completed"
        },
        {
          "id": "duration",
          "type": "JSON_OBJECT",
          "value": {
            "timeSpan": 6,
            "period": "HOURS"
          }
        },
        {
          "id": "date",
          "type": "JSON_OBJECT",
          "value": {
            "start_date": "2026-05-15T09:00:00Z",
            "end_date": "2026-05-15T15:00:00Z"
          }
        },
        {
          "id": "score",
          "type": "JSON_OBJECT",
          "value": {
            "max_score": 100,
            "achieved_score": 92
          }
        },
        {
          "id": "11111111-2222-4333-8444-555555555555",
          "type": "DROPDOWN",
          "value": "aaaaaaaa-bbbb-4ccc-8ddd-eeeeeeeeeeee"
        }
      ]
    }
  }
}
```

1. Confirme se `data.id` é o destino do caminho pretendido e `data.type=externalLearning`.
2. Compare o storage de respostas retornado com a substituição completa que você deseja. Verifique o título por meio de sua resposta `title` e sua projeção de título somente leitura.
3. Para substituição de anexos, inspecione o `submissionUrl` retornado e o fluxo de trabalho de exibição/download de evidência permitido. Pode ser um URL de entrega de conteúdo em vez do URL S3 enviado.
4. Leia `GET /externalLearnings/{id}` com o mesmo contexto de aluno quando a confirmação for necessária. Não trate apenas uma atualização vazia ou um `modifiedAt` alterado como prova de que um atributo ignorado foi alterado.
5. Antes de tentar novamente uma gravação incerta, inspecione o registro. Não use solicitações PUT repetidas como um mecanismo de atualização de status; use GET.

### Paginação, classificação, inclusão e erros

A resposta é um recurso, sem paginação, classificação ou inclusão. A atualização do administrador e o inclusão do administrador não são compatíveis.

| Condição | HTTP/detalhe público | Recuperação |
| --- | --- | --- |
| Destino numérico ausente enquanto o recurso está habilitado | 404; `ERROR_NOT_FOUND` | Redescobrir uma ID de destino e um contexto de conta próprios |
| Proprietário diferente | 403; `ERROR_NO_PERMISSION` | Use o contexto correto do aluno; não adicione uma consulta de ID de usuário |
| Já aprovado/rejeitado | 409; `ERROR_UPDATE_CONFLICT` | Leia o status e use o fluxo de trabalho de revisão/novo envio, e não outra tentativa de edição |
| Recurso desativado sem um destino pendente qualificado | 403; `ERROR_NO_PERMISSION` | O administrador verifica o estado ativado; o desenvolvedor confirma o destino real |
| Matriz de resposta incompleta/inválida | 400; `ERROR_BAD_REQUEST` | Atualizar configurações e enviar a substituição completa pretendida |
| Nova URL não permitida/inválida | 400; `ERROR_BAD_REQUEST` | Verificar anexos e carregamento S3 concluído |
| Valores somente leitura ou corpo malformado | 400; título/detalhes da carga | Corrija o JSON; não copie o recurso GET completo |
| Função/acesso incorreto | 401; erro de autorização | Verificar o contexto do aluno e as concessões |
| Falha interna/de readback | Detalhes do erro | Estado do Inspect antes de repetir a alteração |

A validação pode relatar primeiro um pré-requisito com falha anterior; uma solicitação de conta desabilitada com um destino indisponível não tem garantia de atingir a mesma verificação não encontrada que uma solicitação de conta habilitada. Use as etapas ordenadas em [Solucionar erros](#troubleshoot-errors).

## Solução de problemas de erros

Leia o **status HTTP** primeiro, depois os `code`, `errorId`, `title` e `source.info` disponíveis. Não assuma uma estrutura `meta.error` única para esta família. Nem todos os erros contêm código e errorId.

Uma resposta de conflito abreviada pode se parecer com isto:

```json
{
  "errorId": "ERROR_UPDATE_CONFLICT",
  "title": "An internal error occurred",
  "source": {
    "info": "Submission cannot be updated as it is already APPROVED"
  }
}
```

A errorId e as informações específicas podem ser mais úteis do que o título geral. As tabelas abaixo fornecem etapas de solução de problemas **em ordem**. Substitua os espaços reservados para mensagens, como `<fieldId>`, `<type>` e `<submissionId>`, pelos valores relatados na resposta real.

**Propriedade da interface do usuário:** o Administrador de Integração possui permissões de aplicativo e configuração de autorização em **Aplicativos**. O administrador possui a configuração do campo de aprendizado externo da conta. O gerente/revisor designado é o proprietário das decisões de revisão. Os autores não corrigem formatos de token, JSON de resposta de campo, propriedade ou bloqueios de revisão alterando as configurações do curso. Quando nenhuma alteração de interface é aplicada, o desenvolvedor corrige a solicitação e não inventa uma solução alternativa para a configuração.

### Erros de autenticação e função

| Resposta ou condição | Etapas ordenadas de solução de problemas |
| --- | --- |
| 401; `Unauthorized Access`, falha de acesso a token ou função efetiva incorreta | &#x200B;1. **Desenvolvedor:** verifique o host regional e a autorização do portador; use o token do aluno conectado em vez do contexto de administrador.<br>2. **Administrador de Integração:** revise as concessões de leitura/gravação do aluno do aplicativo nos Aplicativos e o contexto de conta/usuário autorizado. Um token malformado ou expirado deve ser corrigido por meio do OAuth, não de uma configuração de recurso de Autor/Administrador.<br>3. **Desenvolvedor:** repita a leitura ou gravação necessária com a autorização do aluno corrigida. Não altere o seletor de referência de API como uma correção de autorização. |

Para um token inválido, use o fluxo de trabalho de renovação/reautorização do OAuth suportado. Nunca envie segredos de cliente ou tokens de atualização para uma interface pública de aluno ou inclua-os em um exemplo de suporte.

### Corpos de solicitação, parâmetros e campos de resposta

| Título ou condição pública | Etapas ordenadas de solução de problemas |
| --- | --- |
| 400; `Data object missing` | &#x200B;1. **Desenvolvedor:** adicione o objeto `data` de nível superior e exate `type=externalLearning` ao corpo JSON.<br>2. **Desenvolvedor:** Compare com o exemplo de POST/PUT completo. Nenhuma configuração de interface do administrador ou autor corrige o envelope.<br>3. **Desenvolvedor:** reenvia o corpo corrigido em uma conta de teste e inspeciona o recurso retornado. |
| 400; `Field Missing`, com `source.info=fields` na criação | &#x200B;1. **Desenvolvedor:** forneça uma matriz `data.attributes.fields` não nula.<br>2. **Administrador e desenvolvedor:** revise as definições de campo obrigatórias habilitadas; a matriz também deve atender a esses requisitos de conta. Não remova configurações obrigatórias para compensar um membro JSON ausente.<br>3. **Desenvolvedor:** envie o corpo de criação completo e confirme as respostas na resposta 201. |
| 400; `Field Unexpected` | &#x200B;1. **Desenvolvedor:** remova alterações conhecidas somente de resposta, como status, carimbos de data/hora, `attributes.title` ou relações de revisor; somente campos e submissionUrl são atributos de gravação.<br>2. **Desenvolvedor:** use o exemplo de gravação, não um recurso de GET copiado. Nenhuma permissão de IU de Administrador/Autor torna esses membros graváveis aqui.<br>3. **Desenvolvedor:** tente novamente e confirme as alterações com suporte pretendidas. |
| 400; `Field Type incorrect` | &#x200B;1. **Desenvolvedor:** verifique o tipo JSON do atributo nomeado; os campos são uma matriz e submissionUrl é uma cadeia de caracteres.<br>2. **Administrador e desenvolvedor:** para valores de resposta, compare com a definição de campo da conta; nenhuma alteração na interface do usuário corrige uma incompatibilidade de envelope matriz/cadeia de caracteres.<br>3. **Desenvolvedor:** envie valores digitados corretamente e inspecione a matriz de campos resultante. |
| 400; `Allowed fields` ou um título de formato de corpo/atributo inválido | &#x200B;1. **Desenvolvedor:** restaure a forma completa de dados/tipo/atributos e use apenas os atributos de gravação permitidos.<br>2. **Desenvolvedor:** verifique o JSON válido e o corpo real, não apenas o modelo de resposta da referência. Nenhuma alteração na interface do administrador/autor se aplica ao JSON malformado.<br>3. **Desenvolvedor:** reenvie o exemplo de POST ou PUT apropriado com valores de conta reais. |
| 400; `Incorrect field key` | &#x200B;1. **Desenvolvedor:** use `fields[externalLearning]` ou `fields[externalLearningSettings]` para o tipo de resposta real.<br>2. **Desenvolvedor:** corrija a chave de consulta; esta não é uma solicitação para alterar a definição de campo de uma conta na interface do administrador.<br>3. **Desenvolvedor:** primeiro, tente novamente sem selecionar o campo e depois adicione a seleção corrigida. |
| 400; `Incorrect field value` para seleção de resposta | &#x200B;1. **Desenvolvedor:** use o nome exato do atributo/relação do recurso, como título, status ou reviewerUserId.<br>2. **Desenvolvedor:** seleção de resposta separada de IDs de resposta personalizadas; a configuração do campo Administrador/Autor não é uma correção para uma consulta de campo de resposta com ortografia incorreta.<br>3. **Desenvolvedor:** repita uma chamada limpa e a consulta corrigida. |
| 400; erro de paginação negativo/não-inteiro ou erro de entrada numérica genérica | &#x200B;1. **Desenvolvedor:** usa números inteiros; o deslocamento deve ser não negativo e o limite deve ser positivo.<br>2. **Desenvolvedor:** remova chaves de consulta sem suporte. Nenhuma alteração na interface do usuário do Administrador/Autor corrige a sintaxe de consulta numérica.<br>3. **Desenvolvedor:** repita o deslocamento 0/limite 10 e avance normalmente. |
| 400; `Page limit exceeded` porque o limite é muito grande | &#x200B;1. **Desenvolvedor:** use 100 ou menos sem inclusão; remover inclusão sem suporte. Uma consulta include não vazia está limitada a 10.<br>2. **Desenvolvedor:** corrija o tamanho da página em vez de alterar as configurações da conta ou do Autor.<br>3. **Desenvolvedor:** inicie a sequência de páginas novamente com um limite positivo válido. |
| 400; `Page limit exceeded` no deslocamento 5000 ou superior | &#x200B;1. **Desenvolvedor:** pare antes do teto; não siga um próximo link além dele.<br>2. **Desenvolvedor:** não introduza um lote ou cursor de IDs para ignorar o limite. Nenhuma substituição de IU de Administrador/Autor faz parte deste ponto de extremidade.<br>3. **Desenvolvedor:** reinicie digitalizações posteriores a partir da primeira página com proteções de vínculo duplicado/repetido. |
| 400; `Unsupported Media Types` | &#x200B;1. **Desenvolvedor:** envie o cabeçalho JSON API Accept e, para POST/PUT, o JSON Content-Type mostrado neste guia.<br>2. **Desenvolvedor:** verifique os cabeçalhos e o corpo da solicitação real. Nenhuma configuração de interface do usuário do Administrador/Autor altera uma solicitação de mídia malformada.<br>3. **Desenvolvedor:** repita o método/caminho com suporte com cabeçalhos corrigidos. |
| 400; `Method Not Supported` | &#x200B;1. **Desenvolvedor:** use o método na matriz de ponto de extremidade; a atualização de envio é PUT, não PATCH.<br>2. **Desenvolvedor:** não adicione métodos de revisão, exclusão ou gravação de configurações nesses caminhos. Nenhuma alteração de função na interface cria uma operação pública ausente.<br>3. **Desenvolvedor:** repita a solicitação com suporte. |

Atributos desconhecidos também podem ser ignorados em vez de rejeitados. Uma resposta bem-sucedida não é evidência de que um campo não documentado foi alterado; leia os campos de resultados com suporte.

### Destino, propriedade, estado de revisão e disponibilidade

| Resposta e mensagem | Etapas ordenadas de solução de problemas |
| --- | --- |
| GET: 400; `code=OBJECT_DOESNT_EXIST`, título `Object doesn't exist` | &#x200B;1. **Desenvolvedor:** receba uma ID de envio própria do POST ou da lista de alunos; não adivinhe IDs nem use a ID de outro aluno.<br>2. **Administrador/aluno:** confirme a conta e o contexto de aluno pretendidos. O acesso à interface do administrador não substitui a visibilidade desta API somente para alunos.<br>3. **Desenvolvedor:** repita os detalhes com o mesmo aluno autorizado; trate o registro indisponível sem fabricar dados. |
| PUT: 404; `ERROR_NOT_FOUND`; Envio de aprendizado externo com a id &#39;<submissionId>&#39; não encontrado | &#x200B;1. **Desenvolvedor:** redescubra uma ID de envio numérica da lista de alunos e verifique o contexto regional/de conta.<br>2. **Administrador/aluno:** confirme o aluno e o registro pretendidos; não trate um token de administrador como um leitor de destino alternativo.<br>3. **Desenvolvedor:** atualize apenas um registro existente pendente. Uma verificação de disponibilidade anterior pode produzir uma falha diferente quando o recurso está desabilitado. |
| PUT: 403; `ERROR_NO_PERMISSION`; O envio não pertence ao usuário especificado | &#x200B;1. **Desenvolvedor:** interrompa a solicitação entre proprietários e confirme qual token de aluno está em uso.<br>2. **Administrador/Administrador de integração:** revise a autorização pretendida de usuário/conta; nem as configurações de Autor nem a API de contexto de administrador concedem autorização para a edição de envio de outro aluno aqui.<br>3. **Desenvolvedor:** use um fluxo de trabalho de registro próprio autorizado, não uma consulta de ID de usuário adicionada. |
| PUT: 409; `ERROR_UPDATE_CONFLICT`; O envio não pode ser atualizado porque já é APPROVED ou REJECTED | &#x200B;1. **Desenvolvedor:** leia o status atual e pare as repetições da mesma edição.<br>2. **Gerente/revisor designado:** verifique a decisão de revisão gravada. Nenhum alternador de permissão de Administrador/Autor torna um registro fechado editável por meio deste PUT.<br>3. **Aluno:** use um fluxo de trabalho de novo envio apropriado se um novo registro de aprendizado for necessário e a criação da conta estiver habilitada; não substitua o estado da revisão. |
| Criar ou atualizar não qualificada: 403; `ERROR_NO_PERMISSION`; o recurso Aprendizado Externo não está habilitado para esta conta | &#x200B;1. **Desenvolvedor:** leia as configurações e, para atualizar, leia/identifique o próprio registro pretendido.<br>2. **Administrador:** revise o estado habilitado para aprendizado externo e a conta pretendida. As concessões de integração ou as configurações do curso do autor não habilitam um recurso desabilitado.<br>3. **Desenvolvedor:** crie somente quando habilitado; um registro existente pendente pode ser qualificado para atualização, mas isso não é um desvio geral de propriedade, estado de revisão ou verificações de campo. |

### Definições de campo e valores comuns

Essas falhas de campo de negócios usam **400**, `errorId=ERROR_BAD_REQUEST` e a mensagem detalhada em `source.info`.

| Mensagem | Etapas ordenadas de solução de problemas |
| --- | --- |
| Campos obrigatórios ausentes: <fieldIds> | &#x200B;1. **Desenvolvedor:** leia as configurações e inclua cada campo não anexo obrigatório habilitado e relatado.<br>2. **Administrador:** revise a configuração de campo obrigatório/habilitado. No PUT, confirme se a substituição pretendida contém respostas necessárias, não apenas entradas alteradas.<br>3. **Desenvolvedor:** reenvie a matriz completa de campos pretendidos e inspecione as respostas retornadas. |
| Campo com id &#39;<fieldId>&#39; não está definido nas configurações da conta | &#x200B;1. **Desenvolvedor:** substitua a ID adivinhada/obsoleta por uma retornada em coreFields/customFields.<br>2. **Administrador:** revise as definições de campo configuradas da conta; não crie uma UUID na solicitação.<br>3. **Desenvolvedor:** tente novamente com a ID atual exata e a forma de valor correta. |
| Campo &#39;<fieldId>&#39; não está habilitado | &#x200B;1. **Desenvolvedor:** remova a resposta desabilitada da solicitação, a menos que a configuração da conta pretendida seja alterada.<br>2. **Administrador:** revise o estado habilitado desse campo; a habilitação deve ser uma decisão de política deliberada, não uma solução alternativa de formatação.<br>3. **Desenvolvedor:** atualize as configurações e reenvie a matriz completa apropriada. |
| Campo &#39;<fieldId>Tipo &#39; incompatível: esperado &#39;<type>&#39; | &#x200B;1. **Desenvolvedor:** use o tipo de definição retornado ou omita o tipo de resposta; mantenha o valor digitado corretamente.<br>2. **Administrador:** revise o tipo de campo configurado e o controle de formulário pretendido. Os autores não alteram isso publicando o conteúdo do curso.<br>3. **Desenvolvedor:** tente novamente com a definição/valor correto; a pontuação/data/duração do sistema ainda requer as formas do objeto. |
| Campo &#39;<fieldId>&#39; tem um valor inválido | &#x200B;1. **Desenvolvedor/aluno:** forneça um valor válido; respostas obrigatórias não podem ser nulas e `TEXT` respostas não devem conter as sequências rejeitadas listadas em [Valores de campo permitidos](#allowed-field-values).<br>2. **Administrador:** revise o tipo, o estado habilitado e o estado obrigatório da definição. Não substitua uma verificação de permissão ou conteúdo por meio de configurações de interface não relacionadas.<br>3. **Desenvolvedor:** envia o valor corrigido e confirma na resposta. |
| Campo &#39;<fieldId>O valor &#39; deve ser um número dentro do intervalo de inteiros | &#x200B;1. **Desenvolvedor:** envie um escalar compatível com inteiros dentro do intervalo de inteiros, não um objeto ou um valor fracional/de forma de cadeia de caracteres que não possa ser analisado.<br>2. **Administrador:** confirme se a definição pretendida é um NUMBER escalar, não o campo de pontuação estruturada.<br>3. **Desenvolvedor:** tente novamente com a resposta numérica corrigida. |
| Campo &#39;<fieldId>O valor &#39; deve ser booleano (verdadeiro/falso) | &#x200B;1. **Desenvolvedor:** envie JSON verdadeiro ou falso; não use sim/não ou 1/0.<br>2. **Administrador:** confirme se o campo é CHECKBOX e se a integração usa o controle correto.<br>3. **Desenvolvedor:** tente novamente e inspecione o valor booleano. |
| Campo &#39;<fieldId>O valor &#39; não é uma opção válida | &#x200B;1. **Desenvolvedor:** envie o option_id atual das opções desse campo, não um rótulo de exibição.<br>2. **Administrador:** revise o menu suspenso configurado e suas IDs de opção; o desenvolvedor atualiza as configurações após as alterações de opção.<br>3. **Desenvolvedor:** tente novamente usando a ID de opção do próprio campo selecionado. |
| Campo &#39;<fieldId>O valor &#39; deve ser um carimbo de data/hora UTC ISO 8601 válido | &#x200B;1. **Desenvolvedor:** envie um carimbo de data/hora UTC ISO 8601 válido com Z; a mensagem detalhada inclui um carimbo de data/hora de exemplo.<br>2. **Administrador:** confirme a definição escalar de TIMESTAMP pretendida. Para o campo data do sistema, o desenvolvedor usa o objeto data. Nenhuma alteração de interface do usuário repara uma cadeia de carimbo de data/hora inválida.<br>3. **Desenvolvedor:** tente novamente o valor com forma correta e leia-o. |
| Campo &#39;<fieldId>&#39; tem um tipo não suportado | &#x200B;1. **Desenvolvedor:** use uma combinação de definição/valor com suporte; JSON_OBJECT é para os campos de sistema estruturados, não um objeto personalizado arbitrário.<br>2. **Administrador:** revise o tipo configurado do campo; não reinterprete uma definição desabilitada ou incompatível no cliente.<br>3. **Desenvolvedor:** atualize as configurações e envie a forma de resposta com suporte. |

### Falhas de pontuação, data e duração

Essas falhas também usam **400 ERROR_BAD_REQUEST**. Respostas estruturadas opcionais vazias não criam valores de aprendizado padrão.

| Mensagem ou condição | Etapas ordenadas de solução de problemas |
| --- | --- |
| o campo de pontuação deve conter os valores numéricos max_score e achid_score | &#x200B;1. **Desenvolvedor:** envie um objeto de pontuação com as duas chaves populadas; se a resposta for opcional e desconhecida, omita-a.<br>2. **Administrador:** verifique se a pontuação está habilitada e é obrigatória. Nenhuma configuração de correção de autor preenche uma pontuação de aprendizado externo.<br>3. **Desenvolvedor:** repita a pontuação completa e confirme seus valores armazenados. |
| o campo de pontuação max_score e a reach_score devem ser inteiros | &#x200B;1. **Desenvolvedor:** use valores inteiros, não frações ou cadeias não numéricas.<br>2. **Administrador:** confirme a definição de pontuação estruturada; nenhuma configuração de interface do usuário corrige JSON numérico.<br>3. **Desenvolvedor:** tente novamente com inteiros válidos. |
| max_score não pode ser negativo | &#x200B;1. **Desenvolvedor/aluno:** corrija a pontuação máxima para um inteiro não negativo e garanta que os dados de aprendizado sejam precisos.<br>2. **Administrador:** revise os requisitos do campo de pontuação e não as notas não relacionadas do curso.<br>3. **Desenvolvedor:** envie a pontuação corrigida; mantenha a pontuação alcançada como não negativa na integração também. |
| got_score não pode exceder max_score | &#x200B;1. **Desenvolvedor/aluno:** corrija a pontuação atingida ou a pontuação máxima de acordo com o resultado real.<br>2. **Administrador:** revise a definição de pontuação; uma alteração de permissão não é uma correção numérica.<br>3. **Desenvolvedor:** tente novamente e inspecione ambos os valores de pontuação. |
| o valor do campo de data deve ser um objeto JSON com pelo menos uma das opções start_date ou end_date fornecidas | &#x200B;1. **Desenvolvedor:** use o objeto de data mostrado neste guia e inclua uma start_date ou end_date válida quando necessário/preenchido; o texto completo do erro também inclui o exemplo do objeto.<br>2. **Administrador:** Data de revisão habilitada/configuração obrigatória. Nenhuma configuração do módulo Autor fornece este valor.<br>3. **Desenvolvedor:** repita a entrada de data com formato correto. |
| O valor do campo &#39;start_date&#39; ou &#39;end_date&#39; deve ser um carimbo de data/hora UTC ISO 8601 válido | &#x200B;1. **Desenvolvedor:** corrija a cadeia de carimbo de data/hora nomeada dentro do objeto de data.<br>2. **Administrador:** confirme os requisitos do campo de data; nenhuma alteração da interface torna válida uma cadeia de carimbo de data/hora inválida.<br>3. **Desenvolvedor:** repita valores UTC válidos e confirme a navegação de data nos campos[].value. |
| start_date deve ser anterior ou igual a end_date | &#x200B;1. **Desenvolvedor/aluno:** corrija a ordem cronológica para refletir a experiência de aprendizado real.<br>2. **Administrador:** revise a definição de data; não há substituição de Autor/permissão para datas revertidas.<br>3. **Desenvolvedor:** tente novamente e inspecione as duas datas retornadas. |
| start_date não deve ser anterior a 1900-01-01T00:00:00Z | &#x200B;1. **Desenvolvedor/aluno:** corrija um valor histórico inválido para uma data de início precisa com suporte.<br>2. **Administrador:** revise o requisito de data; não crie uma data apenas para ignorar a validação.<br>3. **Desenvolvedor:** envia o valor suportado corrigido. |
| o valor do campo duration deve ser um objeto JSON com timeSpan e period fornecidos | &#x200B;1. **Desenvolvedor:** forneça o objeto de duração completa; a mensagem completa inclui um exemplo de timeSpan/period.<br>2. **Administrador:** duração da revisão habilitada/configuração obrigatória. Nenhuma configuração de duração do curso do Autor preenche esta resposta externa.<br>3. **Desenvolvedor:** tente novamente com ambos os valores e inspecione o resultado. |
| duration timeSpan deve ser um inteiro positivo | &#x200B;1. **Desenvolvedor/aluno:** forneça uma duração inteira positiva precisa; não use valores zero, negativos ou fracionários.<br>2. **Administrador:** confirme a definição de duração pretendida; nenhuma configuração de interface do usuário repara um número inválido.<br>3. **Desenvolvedor:** tente novamente e leia o valor de duração. |
| o período de duração deve ser um destes: MINUTOS, HORAS, DIAS, SEMANAS, MESES, ANOS (diferencia maiúsculas de minúsculas) | &#x200B;1. **Desenvolvedor:** use um desses valores de maiúsculas exatos.<br>2. **Desenvolvedor:** corrija a formatação da solicitação; nenhuma alteração de interface de administrador/autor é necessária para uso de maiúsculas e minúsculas.<br>3. **Desenvolvedor:** repita o objeto de duração completo. |

### Falhas de anexo

Essas falhas usam **400 ERROR_BAD_REQUEST**, a menos que outro pré-requisito falhe anteriormente.

| Mensagem ou condição | Etapas ordenadas de solução de problemas |
| --- | --- |
| submissionUrl é obrigatório | &#x200B;1. **Desenvolvedor:** conclua o carregamento com suporte e inclua a URL S3 real na criação.<br>2. **Administrador:** revise os anexos habilitado/configuração obrigatória. Altere a política apenas se desejar, não para ignorar a evidência necessária.<br>3. **Desenvolvedor:** repita a criação completa do corpo e inspecione a URL do anexo retornada. |
| submissionUrl não é aceita quando o campo de anexos está desativado | &#x200B;1. **Desenvolvedor:** remova a nova URL da solicitação quando anexos não forem permitidos.<br>2. **Administrador:** revise o estado habilitado dos anexos pretendidos. Uma configuração de concessão ou autor não a ignora.<br>3. **Desenvolvedor:** atualize as configurações e reenvie a solicitação apropriada. |
| submissionUrl deve ser um URL S3 válido | &#x200B;1. **Desenvolvedor:** use a URL de carregamento de HTTPS S3 com suporte concluída, não uma URL de exemplo de caminho local, site arbitrário ou CDN.<br>2. **Administrador/desenvolvedor de integração:** verifique a permissão de leitura do aluno para as chamadas de informações/assinatura de upload de suporte; o administrador verifica se os anexos são aceitos. Nenhuma configuração de interface do usuário corrige uma URL malformada.<br>3. **Desenvolvedor:** tente novamente com a URL real do arquivo carregado e confirme o resultado. |
| Campo &#39;<fieldId>&#39; do tipo FILE_UPLOAD deve ser fornecido como submissionUrl, não em campos | &#x200B;1. **Desenvolvedor:** mova a manipulação de anexo para attributes.submissionUrl e remova a resposta FILE_UPLOAD.<br>2. **Administrador:** revise a configuração do anexo; não altere o tipo de valor para fingir que o conteúdo do arquivo é texto.<br>3. **Desenvolvedor:** envia o corpo com a forma correta. |
| Falha ao baixar envio de S3 ou ao carregar envio para CDN | &#x200B;1. **Desenvolvedor:** verifique se o carregamento com suporte real existe e se a URL está intacta; remova segredos de exemplos de diagnóstico.<br>2. **Administrador/desenvolvedor de integração:** verifique a autorização do fluxo de trabalho de carregamento; o administrador confirma a configuração dos anexos. As falhas de transferência/serviço não são corrigidas nas configurações do curso do autor.<br>3. **Desenvolvedor:** envios existentes do Inspect antes de tentar criar novamente; encaminhe uma falha de transferência persistente com detalhes de solicitação redigidos. |

Um URL CDN existente reconhecido no PUT pode ser ignorado sem um erro. Confirme a substituição do anexo do URL armazenado retornado, não apenas do status de sucesso.

### Falhas internas e resultados incertos

1. **Desenvolvedor:** status do Inspect, errorId/code, título e source.info redigido. Algumas falhas internas ou de retorno de recurso usam 400 com **Erro interno**; não considere que cada 400 seja um erro de formato JSON.
2. **Desenvolvedor:** leia a lista/os detalhes do aluno para determinar se a alteração pretendida ocorreu antes de repetir uma mutação. Mantenha a ID de destino e os valores pretendidos disponíveis.
3. **Administrador de Integração:** confirme se a autorização do aplicativo ainda é válida. **Administrador:** confirme a conta e a configuração pretendidas. Nem a função nem o Autor devem alterar configurações não relacionadas para ocultar uma falha de serviço.
4. **Desenvolvedor/suporte:** repita as leituras apropriadas com atrasos limitados quando a falha for transitória. Transfira erros persistentes com método/caminho, status HTTP, campos de erro relevantes e configurações/IDs censuradas. Não inclua tokens, segredos, valores de assinatura, URLs de evidências confidenciais ou diagnósticos internos.

## Observações importantes sobre o uso

- **Pendente não foi aprovado.** O POST cria um registro pendente. Nem uma criação bem-sucedida nem um certificado carregado significam que a revisão foi concluída.
- **Somente os registros do próprio aluno são expostos aqui.** Não há filtro de ID de usuário com suporte ou lista administrativa/criação/atualização de rota nesta família.
- **O PUT não é uma substituição completa de recursos.** Os atributos de gravação omitidos permanecem inalterados, enquanto uma matriz de campos fornecida substitui a matriz de resposta armazenada. As respostas opcionais omitidas nesse array não são mescladas automaticamente.
- **Não há operação de exclusão/limpeza aqui.** SubmitUrl nulo, ausente ou vazio não remove um anexo; uma URL CDN retornada não é uma nova entrada de anexo.
- **Os campos somente leitura permanecem como somente leitura.** Enviar o título como uma resposta de campo, não como attributes.title. As informações de status, origem da criação, data e hora e revisor não podem ser editadas por meio dessas gravações.
- **A ID do caminho controla o PUT.** Uma ID de corpo não é uma verificação de igualdade de identidade, prevenção de duplicação ou simultaneidade. Omita.
- **A desabilitação de recurso não fecha os registros pendentes existentes.** Os envios pendentes de propriedade podem permanecer qualificados para atualização. Quando desativada, a validação de campo principal para essas edições segue as definições principais padrão em vez de assumir que as substituições de núcleo armazenadas permanecem ativas; revise as respostas principais necessárias com o administrador se a validação de campo for diferente da configuração armazenada exibida.
- **Nenhum valor inventado foi preenchido.** A pontuação omitida, a duração ou as datas de aprendizado não se tornam uma data padrão de conquista ou conclusão. Os carimbos de data e hora criados/modificados no servidor são separados das datas de aprendizado enviadas.
- **A ausência não é prova de inexistência.** Os atributos anuláveis e o vínculo com o revisor podem ser omitidos; as alterações no ciclo de vida do usuário podem remover a identificação das informações de revisão sem apagar o status da revisão.
- **A paginação não é um feed de alterações.** Os registros modificados podem se mover entre páginas de deslocamento; não há cursor compatível, consulta modificada desde, ponto de verificação durável ou fluxo de exclusão aqui.
- **Um próximo link não é uma garantia.** Pode levar a uma página vazia ou além do teto de deslocamento. Limites positivos, verificações de origem e proteções de link repetido são necessários para uma passagem de página confiável.
- **Não depende da entrada ignorada.** Atributos desconhecidos e chaves de consulta sem suporte não são uma maneira de adicionar funcionalidade. A inclusão não suportada afeta os limites da lista, e as ids podem afetar a próxima geração de links sem selecionar um lote suportado.
- **Esses envios são registros de aprendizado separados.** Não assuma que essa família inscreva o aluno no treinamento, atualize o progresso do curso ou emita um prêmio ALM como efeito colateral.

## Crie fluxos de trabalho comuns

### Criar um formulário de envio orientado por configuração

1. Obtenha a autorização de leitura/gravação do aluno para o fluxo de trabalho pretendido.
2. Leia GET /externalLearningSettings. Verificar o estado habilitado antes de oferecer a criação; os registros próprios existentes ainda podem ser exibidos quando novos envios estiverem desabilitados.
3. Apresentar campos principais/personalizados ativados usando rótulos retornados, tipos de valor, ordem e valores obrigatórios. Use uma caixa de seleção para valores booleanos e as IDs reais de opção para valores suspensos.
4. Manter a entrada do anexo separada das respostas comuns. Determine se o campo de anexos aceita ou requer um upload.
5. Manter IDs de campo e IDs de opção da resposta com o formulário. Atualize as definições antes de enviar um formulário obsoleto após as alterações de configuração.
6. Envie somente atributos permitidos e mostre o ID/status do envio retornado. Não faça com que um formulário envie campos de revisão somente leitura ou de carimbo de data/hora.

### Enviar aprendizado com evidência

1. Confirme se o aprendizado e a evidência pertencem ao aluno autenticado.
2. Leia os requisitos atuais de campo/anexo com acesso de leitura do aluno.
3. Conclua o upload compatível usando suas informações de upload e requisitos de assinatura. Mantenha privadas as credenciais de upload e URLs confidenciais.
4. Envie POST /externalLearnings com o URL S3 real e a matriz de resposta completa necessária.
5. Manipular 201 Criado e manter data.id. Exibe o status pendente retornado e as informações de anexo armazenadas disponíveis.
6. Leia o registro mais tarde para ver o status da revisão. Não inferir aprovação apenas de um email, upload de arquivo ou sucesso HTTP.

### Revise um envio pendente

1. Descubra a própria ID de envio a partir da criação ou da lista do aluno.
2. Leia os detalhes atuais e confirme o status pendente antes de editar. O revisor pode alterar o status enquanto o formulário do aluno está aberto.
3. Atualizar configurações. Crie a matriz completa de respostas planejadas, mantendo respostas opcionais que devem permanecer armazenadas.
4. Envie PUT com esse array, um novo URL S3 suportado se estiver substituindo evidência, ou ambos. Omita um atributo que deve permanecer inalterado.
5. Compare o registro retornado com os valores pretendidos. Manipular 409 lendo o estado de revisão atual em vez de tentar novamente a mesma edição.
6. Para um registro aprovado/rejeitado, use o novo fluxo de trabalho de envio/revisão apropriado; essas APIs não o reabrem.

### Atualizar o histórico de envio de um aluno

1. Inicie GET /externalLearnings no deslocamento 0 com um limite positivo e o mesmo contexto de aluno/conta durante toda a verificação.
2. Processar cada membro de dados e comparar registros usando tipo e ID. Tratar modifiedAt como informações retornadas, não é um filtro modificado-desde suportado.
3. Siga avançando próximos links apenas na origem regional aprovada e abaixo offset 5000. Pare em resultados vazios ou sem continuação.
4. Proteja-se contra registros duplicados, registros movidos e links repetidos enquanto o histórico do aluno é alterado.
5. Iniciar depois atualiza a partir da primeira página. Não salve um deslocamento ou um cursor inventado como uma posição de sincronização durável.

## Preparar para inicialização

| Verificar | Proprietário | Confirmação |
| --- | --- | --- |
| Conta regional e contexto do aluno | Administrador/desenvolvedor de integração | A autorização e as solicitações usam o host atribuído e o aluno pretendido |
| Concessões OAuth necessárias | Administrador de integração | Leituras usam aluno:read; gravações usam aluno:write; um fluxo de trabalho combinado tem ambos |
| Configuração de conta e campo | Administrador/desenvolvedor | A leitura de configurações fornece campos ativados/obrigatórios atuais e IDs de campos/opções reais |
| Escrever a forma do corpo | Desenvolvedor | envelope de dados/tipo/atributos; somente campos/submissionUrl; nenhum valor somente leitura copiado ou ID de corpo |
| Precisão do valor de aprendizado | Aluno/desenvolvedor | Datas/duração/pontuação válidas e informações de aprendizado verdadeiras; sem padrões fabricados |
| Fluxo de evidências | Desenvolvedor/Administrador | URL de upload com suporte real concluído e configuração de anexo apropriada |
| Criar/atualizar resultados | Desenvolvedor | Manipular 201 para POST, 200 para PUT e confirmar IDs/campos/status reais |
| Bloqueios de propriedade e revisão | Desenvolvedor/revisor | As edições entre proprietários e aprovadas/rejeitadas são tratadas sem soluções alternativas de permissão |
| Paginação e inclusão | Desenvolvedor | Limites positivos, teto deslocado, manipulação de link vazio/repetido; sem inclusão/filtro/IDs/teclas de cursor não suportadas |
| Privacidade e recuperação | Desenvolvedor/Administrador de integração | Não há segredos ou URLs de evidências confidenciais em logs/exemplos; gravações incertas verificadas antes de tentar novamente |

Use uma conta de teste para criações representativas, atualizações pendentes, validação de campo, manipulação de anexos e comportamento do estado de revisão. Prepare um registro de suporte redigido contendo o método/caminho, status HTTP, campos de erro público relevantes e a ação pretendida. Mantenha a prova da ação do aplicativo separada dos tokens do portador e das provas pessoais.

## Perguntas frequentes

**Um token de administrador pode ler todos os envios de aprendizado externo?**
Não. Todas as cinco operações nesta família são somente do aluno e dizem respeito à conta/aos envios do aluno autenticado. As responsabilidades administrativas de configuração e revisão são separadas desses endpoints públicos.

**O aprendizado externo é o mesmo que um perfil de registro externo?**
Não. Esta família registra envios de aprendizado externos. Ele não cria um perfil de registro de usuário externo nem executa um fluxo de trabalho de inscrição.

**Por que create retorna 201 quando o painel de referência lista 200?**
Identificador **201 Criado** com o recurso externalLearning retornado para POST /externalLearnings. Preserve data.id e confirme o status/respostas desse recurso.

**Há uma operação PATCH?**
Não. A atualização usa PUT /externalLearnings/{id}. Os atributos omitidos são mantidos; uma matriz de campos fornecida substitui as respostas armazenadas.

**Posso enviar apenas a pontuação alterada em uma matriz de campos?**
Somente se essa matriz também for o conjunto completo de respostas armazenadas pretendidas e atender aos campos obrigatórios ativados. Uma matriz de substituição não mescla respostas inalteradas do registro anterior.

**Posso alterar attributes.title, status ou reviewerComment?**
Não. Altere a resposta do título dentro dos campos. Status de revisão/comentários, origem da criação e carimbos de data e hora são somente leitura nessas mutações.

**Posso editar um envio rejeitado ou reabrir um aprovado?**
Não com este PUT. Os envios aprovados e rejeitados são bloqueados para edições do aluno. Use um novo fluxo de trabalho de envio/revisão apropriado quando um novo registro for necessário.

**Por que uma atualização pendente ainda pode funcionar quando habilitada é falso?**
Os próprios registros pendentes existentes têm uma exceção de qualificação de atualização. A nova criação permanece bloqueada e restrições de propriedade, validação de campo e estado de revisão ainda são aplicáveis.

**Devo enviar uma URL CDN ou S3?**
Para criação com evidência, use o URL real de upload de S3 compatível. Para substituição de anexos no PUT, use um URL S3 novo e compatível. Um URL CDN retornado reconhecido no PUT não substitui o anexo armazenado; ele é ignorado para essa finalidade.

**Como removo um anexo?**
Não há operação de exclusão de anexo com suporte aqui. SubmitUrl ausente, nulo ou vazio não o limpa.

**Onde posso obter IDs de opção de campo personalizado e suspenso?**
Leia GET /externalLearningSettings. As IDs de campo estão em coreFields/customFields; as IDs de opção de um menu suspenso estão em suas opções[].option_id. Rótulos e UUIDs gerados pelo cliente não são substitutos.

**Posso usar include=reviewerUserId ou um caminho de revisor mais profundo?**
Não. Não há caminhos de inclusão compatíveis nessas cinco operações. Leia o vínculo de revisor disponível e use um GET /users/{id} autorizado separadamente; corresponda o tipo e a ID e respeite a visibilidade do usuário.

**Um revisor ausente significa que o registro nunca foi revisado?**
Não necessariamente. A vinculação e outros valores anuláveis podem ser omitidos, inclusive após uma alteração no ciclo de vida do usuário. Use o status disponível e revise o carimbo de data/hora em vez de inventar uma identidade.

**Posso salvar um cursor ou deslocamento para minha próxima sincronização?**
Não há cursor compatível aqui, e as páginas de deslocamento não são pontos de verificação duráveis. Inicie uma nova verificação e use limites positivos, o teto deslocado e proteções de link duplicado/repetido.

**Cada 400 significa que meu JSON está malformado?**
Não. Inspect o título real, o código/errorId e source.info. Algumas falhas internas ou de retorno de resultado usam 400, e uma mutação pode ter sido concluída antes que seu recurso pudesse ser retornado. Verifique o estado antes de tentar o POST novamente.

## &#x200B;17. Recursos adicionais

- [Escolha a referência da API Swagger dos EUA, da União Europeia ou da APAC](#test-in-the-swagger-api-reference).
- [Manual do Desenvolvedor do Adobe Learning Manager](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/integration/developer-manual).
- [Guia do Usuário do Adobe Learning Manager](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/user-guide).

Use a referência regional para o host atribuído da conta. Selecionar Função altera a exibição da API, não as permissões do aplicativo. Mantenha os tokens e dados pessoais fora do URL de solicitação, Curl e exemplos de resposta compartilhados.
