---
description: Conecte seus próprios assistentes de IA e ferramentas de agente diretamente aos recursos do assistente do aluno do Adobe Learning Manager usando o protocolo aberto Agent2Agent (A2A).
jcr-language: en_us
title: Suporte A2A
exl-id: 888e7b3c-f22c-433a-abc7-8a51890b77bd
contentowner: mmanuel
internal-label: Learning Manager
source-git-commit: 06b32934ea1219574ed03ec605520f97f8f35d31
workflow-type: tm+mt
source-wordcount: '4195'
ht-degree: 1%
---

# Suporte a Agent2Agent (A2A) para Adobe Learning Manager

O Adobe Learning Manager expõe um agente assistente de aluno, `almLearnerAssistant`, pelo protocolo A2A aberto. Qualquer cliente compatível com o A2A (incluindo seus próprios agentes personalizados ou assistentes de IA de terceiros compatíveis) pode descobrir seus recursos e ligar diretamente para ele, usando as credenciais existentes do Adobe Learning Manager OAuth da sua organização.

O agente pode responder a perguntas de aprendizado com base no catálogo da sua organização, criar caminhos de aprendizado personalizados de vários cursos e orientar os alunos usando o Adobe Learning Manager, tudo isso por meio de uma interface padrão detectável.

## O que é A2A, e por que isso importa aqui?

Agent2Agent (A2A) é um protocolo aberto, neutro em termos de fornecedor, que permite que agentes de IA independentes descubram as capacidades um do outro e se comuniquem diretamente, sem trabalho personalizado de integração ponto a ponto. Em vez de criar um conector personalizado para cada assistente de IA que sua organização usa, você se integra uma vez com o protocolo A2A, e qualquer cliente compatível com A2A pode conversar com o assistente de aluno do Adobe Learning Manager.

Isso significa que as próprias iniciativas de IA da sua organização (assistentes internos, plataformas de orquestração de agentes ou ferramentas de terceiros compatíveis) podem oferecer ajuda relacionada ao aprendizado aos seus funcionários sem precisar sair das ferramentas que já usam.

## O que sua integração pode fazer

O cartão de agente público da Adobe Learning Manager anuncia três habilidades distintas. Cada um mapeia para uma capacidade especializada em segundo plano, mas é exposto a você como um único agente consistente.


### Perguntas e respostas sobre aprendizado

**answer_assistant**

Responde a perguntas de aprendizado fatuais, conceituais e específicas de conteúdo com base no catálogo do Adobe Learning Manager da sua empresa — cursos, certificações, planos de aprendizado e ajudas de tarefa. Pode resumir um item específico ou comparar dois lado a lado.

“Qual é a diferença entre o curso Agile Foundations e a certificação Scrum Master?”

### Caminhos de aprendizado personalizados

**assistente_caminho_de_aprendizado**

Executa uma conversa guiada para entender o objetivo, a função-alvo ou a lacuna de habilidades de um aluno e produz um caminho de aprendizado estruturado, com vários cursos e salvo, e não apenas uma resposta única.

“Prepare-me para uma função de gerente de produto”

### Orientação prática

**knowledge_assistant**

Orientação passo a passo para usar o próprio Adobe Learning Manager como aluno: inscrever-se em cursos, acompanhar o progresso, medalhas e certificados. Fornecido a partir da documentação oficial do Experience League.

“Como posso me inscrever em um curso no Adobe Learning Manager?”

## Introdução

1. Descubra o cartão do agente

   Busque o cartão de agente público e não autenticado no caminho de descoberta conhecido do domínio do Adobe Learning Manager. Ele informa ao cliente A2A o nome do agente, habilidades, versões de protocolo suportadas, endpoint e como autenticar.

   `<your-alm-domain>` é o host da Adobe Learning Manager no qual sua organização faz logon, por exemplo, `learningmanager.adobe.com` ou um host regional, como `learningmanagereu.adobe.com`. Use o mesmo host para a API de pesquisa e tire o ponto de extremidade A2A do cartão em vez de construí-lo você mesmo.

   ```
   GET https://<your-alm-domain>/.well-known/agent-card.json
   Accept: application/json
   ```

2. Autentique com seu token OAuth do Adobe Learning Manager

   Cada chamada após a descoberta requer um token de acesso Adobe Learning Manager válido no cabeçalho `Authorization`. O token deve ser emitido *para o aluno* em nome do qual o agente agirá. Se sua organização ainda não tiver uma integração de emissão de token, consulte [Obtendo um token de acesso do aluno](#obtain-token).

   ```
   Authorization: oauth <your-access-token>
   ```

3. Enviar uma mensagem

   POST uma solicitação JSON-RPC para a URL na placa do agente `supportedInterfaces`. O exemplo abaixo usa A2A 1.0 (`SendMessage`). Use `SendStreamingMessage` com `Accept: text/event-stream` para receber a resposta incrementalmente. Os clientes A2A 0.3 herdados podem continuar usando `message/send` / `message/stream`.

   ```
   POST <endpoint from supportedInterfaces>
   Content-Type: application/json
   Accept: application/json
   A2A-Version: 1.0
   Authorization: oauth <your-access-token>
   
   {
     "jsonrpc": "2.0",
     "id": "<unique-request-id>",
     "method": "SendMessage",
     "params": {
       "message": {
         "messageId": "<unique-message-id>",
         "role": "ROLE_USER",
         "parts": [{ "text": "What courses are available on leadership?" }]
       }
     }
   }
   ```

4. Leia a resposta e continue a conversa

   Ingresse no texto do agente na ordem, mostre citações e envie acompanhamentos com o `contextId` retornado (e `taskId` quando o agente está aguardando entrada).

## Cartão do agente, cartão de habilidade e cartão estendido

O cartão do agente em `/.well-known/agent-card.json` é público e não requer um token. Armazene-o em cache, mas atualize-o periodicamente ou sempre que um ponto de extremidade anunciado parar de funcionar. Portanto, as alterações de ponto de extremidade e recursos não exigem uma autorização do cliente. Ignorar campos não reconhecidos.

| Campo | O que ele contém |
| --- | --- |
| `name` | `almLearnerAssistant` |
| `supportedInterfaces[]` | Uma entrada por versão de protocolo, cada uma com `url`, `protocolBinding` (`JSONRPC`) e `protocolVersion` (`1.0` e `0.3`). Ambas as entradas apontam atualmente para o mesmo URL; escolha a que corresponde à versão do cliente. |
| `capabilities` | `streaming: true`, `extendedAgentCard: true`. As notificações por push não são anunciadas. |
| `defaultInputModes` | `text/plain`, `application/json` (JSON é usado para [referências de objetos de aprendizado](#entities)) |
| `defaultOutputModes` | `text/plain` (dados estruturados, como citações, são entregues como partes de dados JSON) |
| `securitySchemes` / `securityRequirements` | Autenticação HTTP `bearer` com o token de acesso do Adobe Learning Manager — consulte [Autenticação](#auth). O esquema atualmente também carrega `bearerFormat: "JWT"`; os tokens de acesso do Adobe Learning Manager são **cadeias de caracteres opacas, não JWTs**, portanto, não os decodifique nem valide como JWTs. |
| `skills[]` | As três habilidades abaixo, cada uma com `id`, `name`, `description`, `tags` e `examples`. O cartão estendido lista as habilidades ativadas para a conta do aluno conectado. |

| ID da habilidade | Nome | Use-o para |
| --- | --- | --- |
| `answer_assistant` | Assistente de resposta | Perguntas de aprendizado baseadas no seu catálogo; localização de conteúdo por tópico, habilidade ou função; resumo de um objeto de aprendizado ou comparação de dois ou mais. |
| `learning_path_assistant` | Assistente de Caminho de Aprendizado | Conversa em vários turnos que cria um caminho de aprendizado personalizado de vários cursos em direção a um objetivo ou função. |
| `knowledge_assistant` | Assistente de conhecimento | Como usar o Adobe Learning Manager *como aluno* (inscrição, progresso, medalhas, certificados, navegação), originado do Experience League. Não destinado a tarefas de administrador, autor ou gerente. |

**Você não escolhe a habilidade.** Cada solicitação vai para o mesmo ponto de extremidade. O agente lê a mensagem mais recente do aluno e o histórico da conversa e a encaminha para o recurso certo. Encaminhar as palavras do aluno exatamente como inseridas — não adicione instruções de roteamento como “enviar para o assistente de caminho de aprendizado”.

### Cartão público vs. cartão estendido (autenticado)

Como `capabilities.extendedAgentCard` é `true`, um cliente autenticado pode chamar `GetExtendedAgentCard` (A2A 1.0) no ponto de extremidade do agente com o token do aluno:

```
{ "jsonrpc": "2.0", "id": "<unique-request-id>", "method": "GetExtendedAgentCard", "params": {} }
```

|  | Cartão público | Cartão estendido |
| --- | --- | --- |
| Como obter | `GET /.well-known/agent-card.json`, sem token | `GetExtendedAgentCard` com o token de acesso do aluno |
| Habilidades listadas | Uma descrição genérica do que o assistente do aluno pode fazer | Somente os recursos ativados para a conta do aluno |
| Use-o para | Descobrir antes de entrar | Decidir quais recursos oferecer depois que o aluno fizer logon |

A habilidade `id`, `name`, `description`, `tags` e `examples` no cartão estendido pode ser diferente do cartão público e podem diferir entre contas. Isso é esperado. Após a autenticação, use o cartão estendido e não codifique as IDs de habilidade do cartão público. As habilidades são informativas de qualquer maneira: as solicitações sempre vão para o mesmo ponto final e o agente faz o roteamento.

## Autenticação {#auth}

| Propriedade | Valor |
| --- | --- |
| Cabeçalho | `Authorization: oauth <access-token>` (recomendado). `Authorization: Bearer <access-token>` também é aceito, correspondendo ao esquema do portador HTTP anunciado no cartão do agente. |
| Tipo de token | Um token de acesso (contexto de usuário) do **aluno** para a pessoa que está usando o assistente. O agente responde como esse aluno, usando a visibilidade do catálogo, as inscrições e os caminhos de aprendizado salvos. |
| Formato do token | Cadeia de caracteres opaca. Trate-o como um segredo e não tente analisá-lo (a dica `bearerFormat: "JWT"` do cartão do agente não se aplica). |
| Origem do token | Um aplicativo OAuth do Adobe Learning Manager em sua conta — consulte [Obtendo um token de acesso de aluno](#obtain-token) |
| Quem é o chamador? | A conta e o aluno são retirados **somente** do token de acesso. Nenhum identificador de conta ou usuário é necessário nos cabeçalhos ou no corpo da solicitação, e os que forem enviados serão ignorados. |
| Descoberta | `/.well-known/agent-card.json` não precisa de token. |

**Manipulando tokens expirados.** As falhas de autenticação retornam **HTTP 401**, não um erro JSON-RPC. O corpo da resposta depende do motivo pelo qual o token foi rejeitado:

| Situação | corpo 401 |
| --- | --- |
| Nenhum cabeçalho `Authorization` ou um valor que não seja um token bem formado | Página de erro do HTML (`Content-Type: text/html`) |
| Token bem formado que expirou, revogou ou é desconhecido | JSON (`Content-Type: application/json`), por exemplo `{"status":"UNAUTHORIZED","title":"Execution Error","source":{"info":"Invalid token", ...}}` |

O mesmo se aplica a solicitações de streaming: o 401 é retornado como uma resposta HTTP normal, não como um evento de stream. Baseie sua lógica somente no código de status: em qualquer 401, atualize ou obtenha o token novamente e repita a solicitação uma vez. Se a repetição também retornar 401, pare e peça para o aluno fazer logon novamente. Uma 401 causada por um cabeçalho ausente ou malformado não será corrigida com a atualização; portanto, verifique como o cabeçalho é criado. Não analise o corpo nem dependa de seus campos e não confie na presença de um cabeçalho `WWW-Authenticate`.

Não copie cookies do navegador, credenciais de sessão do navegador ou outros cabeçalhos gerados pelo navegador em uma integração A2A, nunca tokens de código rígido e nunca grave tokens em logs ou coloque-os em URLs. Quando um aluno faz logoff ou alterna a conta, remova todos os cartões estendidos em cache e o estado da conversa para ele.

### Obter um token de acesso do aluno {#obtain-token}

O ponto de extremidade A2A usa o fluxo de código de autorização padrão Adobe Learning Manager OAuth 2.0. Todas as URLs OAuth usam o mesmo `<your-alm-domain>` que o cartão do agente. Detalhes completos estão no [Manual do Desenvolvedor](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/integration/developer-manual).

1. **Registrar um aplicativo.** Um Administrador de Integração cria um aplicativo no Adobe Learning Manager (*Administrador de Integração → Aplicativos → Registrar*) com sua URL de redirecionamento e os escopos `learner:read` e `learner:write`. `learner:write` é necessário para ações que alteram os dados do aluno, como salvar um caminho de aprendizado personalizado. Anote o `client_id` e o `client_secret`.
2. **Envie o aluno para entrar.**

   ```
   GET https://<your-alm-domain>/oauth/o/authorize?client_id=<client_id>&redirect_uri=<redirect_uri>&state=<random>&scope=learner:read,learner:write&response_type=CODE
   ```

   Após o logon, o aluno é redirecionado para `redirect_uri` com um `code`. Verifique se `state` corresponde.
3. **Trocar o código por tokens** (lado do servidor):

   ```
   curl -X POST 'https://<your-alm-domain>/oauth/token' \
     --data-urlencode 'client_id=<client_id>' \
     --data-urlencode 'client_secret=<client_secret>' \
     --data-urlencode 'code=<code>'
   ```

   A resposta contém `access_token`, `refresh_token` e `expires_in` (segundos). Armazene o token de atualização com segurança para esse aluno.
4. **Atualize antes ou na expiração** (e em qualquer HTTP 401 do agente):

   ```
   curl -X POST 'https://<your-alm-domain>/oauth/token/refresh' \
     --data-urlencode 'client_id=<client_id>' \
     --data-urlencode 'client_secret=<client_secret>' \
     --data-urlencode 'refresh_token=<refresh_token>'
   ```

   Use `expires_in` da resposta para agendar a próxima atualização em vez de assumir um tempo de vida fixo. Se a atualização falhar, envie o aluno por meio do logon novamente.

Mantenha o `client_secret` e atualize os tokens no servidor. Somente para testes rápidos, um administrador de integração pode gerar um token de aluno de curta duração a partir de *Recursos do desenvolvedor → Tokens de acesso para teste e desenvolvimento*; não use esses tokens em produção.

## Versões de protocolo (1.0 e 0.3)

O mesmo ponto de extremidade atende às duas versões. A versão é escolhida pelo cabeçalho de solicitação `A2A-Version`: send `A2A-Version: 1.0` para A2A 1.0; solicitações sem o cabeçalho, ou com `A2A-Version: 0.3`, são tratadas como A2A 0.3. Use uma versão de maneira consistente em uma conversa. As novas integrações devem usar a versão 1.0; o suporte para a versão 0.3 é fornecido para fins de compatibilidade e pode ser retirado em uma versão futura.

| Conceito | A2A 1.0 recomendado | A2A 0.3 (antigo) |
| --- | --- | --- |
| Cabeçalho da versão | `A2A-Version: 1.0` | omitir |
| Enviar (bloqueando) | `SendMessage` | `message/send` |
| Enviar (transmissão) | `SendStreamingMessage` | `message/stream` |
| Obter/cancelar uma tarefa | `GetTask`, `CancelTask` | `tasks/get`, `tasks/cancel` |
| Função de usuário | `"role": "ROLE_USER"` | `"role": "user"` |
| Parte do texto | `{"text": "..."}` | `{"kind": "text", "text": "..."}` |
| Parte de dados JSON | `{"data": {...}, "mediaType": "application/json"}` | `{"kind": "data", "data": {...}}` |
| Invólucro de eventos de fluxo | `result.task`, `result.statusUpdate`, `result.artifactUpdate` | `result.kind` = `task`, `status-update`, `artifact-update` |
| Estados da tarefa | `TASK_STATE_WORKING`, `TASK_STATE_INPUT_REQUIRED`, `TASK_STATE_COMPLETED`, ... | `working`, `input-required`, `completed`, ... |
| Resposta não streaming | Tarefa em `result.task` | Tarefa diretamente em `result`, com `"kind": "task"`; as mensagens carregam `"kind": "message"` |
| Cartão de agente estendido | `GetExtendedAgentCard` | `agent/getAuthenticatedExtendedCard` |
| Fim de turno | Uma atualização de status cujo estado é `TASK_STATE_COMPLETED`, `TASK_STATE_INPUT_REQUIRED`, `TASK_STATE_FAILED`, `TASK_STATE_CANCELED` ou `TASK_STATE_REJECTED`; em seguida, o fluxo é fechado | A atualização de status com `"final": true` |

O resto desta página mostra exemplos de A2A 1.0; aplique o mapeamento acima para 0.3.

## Enviando solicitações

### Transmitindo solicitação

```
curl --no-buffer '<endpoint from supportedInterfaces>' \
  --request POST \
  --header 'Authorization: oauth <access-token>' \
  --header 'Content-Type: application/json' \
  --header 'Accept: text/event-stream' \
  --header 'A2A-Version: 1.0' \
  --data-raw '{
    "jsonrpc": "2.0",
    "id": "<unique-request-id>",
    "method": "SendStreamingMessage",
    "params": {
      "message": {
        "messageId": "<unique-message-id>",
        "contextId": "<contextId from a previous turn, or omit>",
        "role": "ROLE_USER",
        "parts": [{ "text": "<learner message>" }]
      }
    }
  }'
```

### Solicitação de não transmissão

Use `"method": "SendMessage"` e `Accept: application/json`. A chamada retorna assim que a ativação é concluída. As respostas geralmente levam de 5 a 30 segundos, portanto defina um tempo limite do cliente de pelo menos 120 segundos.

### Campos de solicitação

| Campo | Obrigatório | Notas |
| --- | --- | --- |
| `id` | Sim | ID da solicitação JSON-RPC. Novo valor para cada solicitação. |
| `message.messageId` | Sim | Valor novo e único para cada turno. |
| `message.role` | Sim | `ROLE_USER` |
| `message.parts` | Sim | Uma parte de texto com a mensagem do aluno, mais uma parte de dados JSON opcional para referências do objeto de aprendizado. Outros tipos de peça (arquivos, imagens, bytes brutos) são rejeitados. |
| `message.contextId` | Não | Omitir no primeiro turno — o agente cria um e o retorna. Enviar em cada acompanhamento. |
| `message.taskId` | Não | Envie-a para responder a uma tarefa que está aguardando entrada (`INPUT_REQUIRED`). Nunca enviar a ID de uma tarefa concluída. |
| `configuration` | Não | Configuração de solicitação A2A 1.0 opcional. `historyLength` limita o `history` retornado (`0` não retorna nenhum). `returnImmediately: true` faz `SendMessage` retornar imediatamente com uma tarefa `TASK_STATE_WORKING`, que você então sonda com `GetTask`. `acceptedOutputModes` é ignorado (a saída é sempre texto mais partes de dados JSON). O campo 0.3 `blocking` não tem efeito sobre solicitações 1.0. |

## Conversas, tarefas e estados de tarefa

O trabalho é processado como **tarefas** (`taskId`) dentro de uma **conversa** (`contextId`). Uma conversa pode conter muitas tarefas, e uma tarefa pode se estender por várias rodadas enquanto espera pela entrada. Ambas as IDs são retornadas no primeiro evento de uma resposta de streaming e em `result.task` para uma resposta de não streaming.

| Estado | Significado | O que o cliente deve fazer |
| --- | --- | --- |
| `TASK_STATE_WORKING` | A resposta está sendo gerada. | Continue lendo o fluxo. |
| `TASK_STATE_COMPLETED` | A mudança está feita. | Mostre a resposta. Para um acompanhamento, envie uma nova mensagem com os mesmos `contextId` e **não** `taskId`. |
| `TASK_STATE_INPUT_REQUIRED` | O agente perguntou algo ao aluno e está aguardando (típico em conversas no caminho de aprendizado). | Mostre a pergunta. Envie a resposta do aluno com os mesmos `contextId` **e** `taskId`. |
| `TASK_STATE_FAILED` / `TASK_STATE_REJECTED` / `TASK_STATE_CANCELED` | A vez terminou sem resposta. | Mostre um erro e deixe o aluno tentar novamente. |
| Outros estados (por exemplo: `TASK_STATE_AUTH_REQUIRED`, `TASK_STATE_UNSPECIFIED`) | Não usado por este agente no momento. | Se recebido, trate-o como o fim do turno e mostre um erro. |

Os acompanhamentos que incluem somente o `contextId` ainda mantêm o histórico da conversa, mas iniciam uma nova tarefa. `TASK_STATE_COMPLETED` é o fim de um turno, não necessariamente o fim de uma conversa de vários turnos.

Você pode buscar uma tarefa mais tarde com `GetTask` (`{"id": "<taskId>"}`), que retorna a tarefa com seus `history` e `artifacts` completos. Adicione `"historyLength": 0` se você precisar apenas do estado atual: `history` está vazio ou ausente. Cancele uma tarefa em execução com `CancelTask` (`{"id": "<taskId>"}`); ela retorna a tarefa com `TASK_STATE_CANCELED`.

**A forma da resposta difere por método.** `GetTask` e `CancelTask` retornam a tarefa *diretamente* em `result`. `SendMessage` o quebra em `result.task`:

```
// GetTask / CancelTask
{ "jsonrpc": "2.0", "id": "1",
  "result": { "id": "<taskId>", "contextId": "<contextId>", "status": { "state": "TASK_STATE_COMPLETED" }, "history": [ … ], "artifacts": [ … ] } }

// SendMessage
{ "jsonrpc": "2.0", "id": "1", "result": { "task": { "id": "<taskId>", … } } }
```

Para compilar a resposta a partir de um resultado `GetTask` (por exemplo, após `returnImmediately: true`), consulte Leitura de respostas não de streaming.

## Leitura de respostas de streaming

A resposta é Eventos Enviados pelo Servidor. Cada evento é uma linha que começa com `data:` contendo uma resposta JSON-RPC; os eventos são separados por uma linha em branco. Os eventos podem usar `\r\n` terminações de linha — identifique `\n\n` e `\r\n\r\n` como separadores. As leituras de rede podem dividir ou combinar eventos, portanto, armazene o buffer até que um evento completo tenha chegado e, em seguida, analise seu JSON.

No exemplo abreviado abaixo, os eventos longos são empacotados e `…` marca o conteúdo omitido para facilitar a leitura. Na conexão, cada evento é uma única linha `data:` contendo JSON completo.

```
data: {"jsonrpc":"2.0","id":"1","result":{"task":{"id":"<taskId>","contextId":"<contextId>","status":{"state":"TASK_STATE_WORKING"}}}}

data: {"jsonrpc":"2.0","id":"1","result":{"statusUpdate":{"taskId":"<taskId>","contextId":"<contextId>",
       "status":{"state":"TASK_STATE_WORKING","message":{"messageId":"…","role":"ROLE_AGENT",
       "parts":[{"text":"The following"}],
       "metadata":{"isFullResponse":false,"respondingEntity":["…"]}}}}}}

data: {"jsonrpc":"2.0","id":"1","result":{"statusUpdate":{… "parts":[{"text":" courses are available"}] …}}}

data: {"jsonrpc":"2.0","id":"1","result":{"artifactUpdate":{"taskId":"<taskId>","artifact":{"artifactId":"…","name":"citations",
       "parts":[{"data":{"metadata":{"1":[{"lo_id":"1234567","lo_type":"course","lo_name":"…"}]}}}],
       "metadata":{"isFullResponse":false}}}}}

data: {"jsonrpc":"2.0","id":"1","result":{"statusUpdate":{"taskId":"<taskId>","contextId":"<contextId>",
       "status":{"state":"TASK_STATE_COMPLETED","timestamp":"…"}}}}
```

### Criar o texto da resposta

1. Cada mensagem do `statusUpdate` contém uma pequena **parte** da resposta (algumas palavras). Acrescentar as `text` partes na ordem de chegada.
2. **Ignorar texto e quadros estruturados em mensagens cujo `metadata.isFullResponse` é `true`.** Ao final de um turno, o agente reenvia uma cópia consolidada da resposta; acrescentando-a, a resposta é mostrada duas vezes. (A cópia também pode estar vazia.)
3. **Sempre mescle `citations` artefatos, incluindo aqueles com `isFullResponse: true`,** chaveados pelo número do marcador. A cópia consolidada repete citações que você já pode ter e a mesclagem por chave remove as duplicatas. Algumas respostas fornecem citações *somente* na cópia consolidada, portanto, ignorá-las as perderia. Veja [Citações](#structured).
4. Algumas atualizações de status têm um `message` vazio — ignore-as.
5. As partes de dados com `"type": "reasoning"` são notas de progresso sobre o que o agente está fazendo. Exiba `text` como indicador de progresso ou ignore-os; eles não fazem parte da resposta. Exemplo: `{"type": "reasoning", "reasoningType": "thinking", "text": "Searching for the right courses…"}`. `reasoningType` é informativo e novos valores podem aparecer.
6. O turno termina com uma atualização de status em um dos estados de fim de turno listados nas versões do protocolo; o fluxo é fechado.

## Leitura de respostas não streaming

`SendMessage` retorna `result.task` quando a curva é concluída (abreviado; campos como `messageId` e `artifactId` são omitidos e `…` marcas de conteúdo omitido):

```
{
  "jsonrpc": "2.0",
  "id": "1",
  "result": {
    "task": {
      "id": "<taskId>",
      "contextId": "<contextId>",
      "status": { "state": "TASK_STATE_COMPLETED", "timestamp": "…" },
      "history":   [ { "role": "ROLE_AGENT", "parts": [{ "text": "The following" }], "metadata": { "isFullResponse": false } },
                     { "role": "ROLE_AGENT", "parts": [{ "text": " courses are" }],  "metadata": { "isFullResponse": false } },
                     {},
                     … ],
      "artifacts": [ { "name": "citations", "parts": [ { "data": { "metadata": { "1": [ … ] } }, "mediaType": "application/json" } ],
                       "metadata": { "isFullResponse": true } } ]
    }
  }
}
```

A resposta é **não** em `status.message`. Crie da mesma forma que para streaming: una as partes `text` das entradas `ROLE_AGENT` em `history` na ordem, ignorando as entradas com `metadata.isFullResponse: true` e as entradas vazias (`history` pode conter objetos `{}` puros sem `role` ou `parts`). Ler citações do artefato **a cada** `citations`, mesclando por número de citação. Em respostas não de streaming, os artefatos de citação geralmente carregam `isFullResponse: true`, portanto, **não os ignore** ou a resposta não terá fontes.

**Tarefas de várias rodadas.** Quando você responde a uma tarefa que está aguardando entrada (o mesmo `taskId`), o `history` retornado ainda contém as mensagens do agente de execuções anteriores dessa tarefa. As próprias mensagens do aluno não são incluídas. Para mostrar apenas a nova resposta, lembre-se de quantas entradas `history` teve a resposta anterior dessa tarefa e processe apenas as entradas após essa posição.

## Citações e dados estruturados

### Citações

O texto da resposta contém marcadores como `[^1]` ou `[^8][^9]`. Cada marcador é resolvido por meio de um artefato chamado `citations`. Sua parte de dados mapeia o número do marcador para uma **matriz** de fontes (um marcador pode referenciar várias fontes). Ao transmitir, uma citação geralmente chega duas vezes: uma vez que a resposta é transmitida e novamente na cópia consolidada (`isFullResponse: true`). Em respostas que não são de streaming, ele pode aparecer *somente* na cópia consolidada. Sempre processar cada artefato `citations` independentemente de `isFullResponse`, chaveado pelo número do marcador, portanto as duplicatas serão recolhidas e nada será perdido.

Os campos de origem dependem da base da resposta:

| Tipo de resposta | Campos de origem | Como exibir |
| --- | --- | --- |
| Conteúdo do catálogo (cursos, programas de aprendizado, certificações, ajudas de tarefa) | `lo_id`, `lo_type`, `lo_name` | Mostrar `lo_name`. Para obter mais detalhes, ligue para `GET /primeapi/v2/learningObjects/{lo_type}:{lo_id}` (por exemplo, `course:1234567`). Observe que `lo_id` é uma cadeia de caracteres numérica (por exemplo, `"1234567"`), enquanto as referências de entidade usam o formato prefixado. |
| Instruções (Experience League) | `document_name`, `document_url`, `url`, `document_id` | Mostrar `document_name`; link para `document_url` (fallback `url`). Pode ser `null` — mostre o nome sem um link. |

```
{ "artifactUpdate": { "taskId": "<taskId>", "contextId": "<contextId>",
  "artifact": { "artifactId": "…", "name": "citations",
    "parts": [ { "data": { "metadata": {
      "1": [ { "lo_id": "1234567", "lo_type": "course", "lo_name": "Introduction to Data Analytics" } ]
    } } } ] } } }
```

As partes de dados de citação podem ou não transportar `"mediaType": "application/json"`; identifique-as pelo nome do artefato `citations`, não por `mediaType`. Tratar qualquer outro campo em uma citação como interno e não exibi-los.

### Quadros estruturados

Além de texto e citações, o agente pode enviar quadros estruturados como partes de dados JSON dentro de uma mensagem de status ou como artefatos nomeados. Despache no artefato `name` ou em `data.type` e mantenha o texto e os quadros na ordem de chegada. Ignorar tipos que você não reconhece. Quadros também são repetidos na cópia `isFullResponse: true` consolidada ao final de um turno. Ignorar essa cópia, como no texto, evita mostrá-los duas vezes. (As citações são a exceção — veja acima.)

| Tipo | Onde | Finalidade |
| --- | --- | --- |
| `citations` | nome do artefato | Fontes para marcadores de resposta (acima) |
| `reasoning` | parte de dados na mensagem de status | Anotações de progresso (opcional para exibição): `{"type": "reasoning", "reasoningType": "…", "text": "…"}` |
| `TOPIC_TREE_CARD` | parte de dados na mensagem de status | Tópicos propostos para um caminho de aprendizado para que o aluno confirme ou altere |
| `LEARNING_PATH` | parte de dados na mensagem de status | O caminho de aprendizado gerado |
| `PERSONALIZED_PATH_SAVED` | parte de dados na mensagem de status | Confirmação de que um caminho foi salvo |

## Perguntar sobre um objeto de aprendizado específico

Para resumir, perguntar ou comparar objetos de aprendizado específicos, primeiro identifique-os com a API de pesquisa do Adobe Learning Manager e, em seguida, faça referência a eles na mensagem com os espaços reservados `{1}`, `{2}`, ... e uma parte de dados JSON que define cada espaço reservado.

### &#x200B;1. Localizar o objeto de aprendizado

```
curl --get 'https://<your-alm-domain>/primeapi/v2/search' \
  --header 'Authorization: oauth <access-token>' \
  --data-urlencode 'query=<search text>' \
  --data-urlencode 'page[limit]=5' \
  --data-urlencode 'autoCompleteMode=true' \
  --data-urlencode 'sort=relevance' \
  --data-urlencode 'matchType=phrase' \
  --data-urlencode 'filter.loTypes=course,learningProgram,certification,jobAid' \
  --data-urlencode 'filter.ignoreEnhancedLP=false' \
  --data-urlencode 'filter.snippetTypes=courseName,lpName,certificationName,jobAidName' \
  --data-urlencode 'include=model.instances' \
  --data-urlencode 'persistSearchHistory=false' \
  --data-urlencode 'highlightResults=false'
```

Somente `query` é necessário, e `include=model.instances` é necessário para obter `instanceId`. Os outros parâmetros são configurações sugeridas para um seletor voltado para o aluno: `filter.loTypes`/`filter.snippetTypes` restringir resultados aos tipos de objetos de aprendizado suportados e seus nomes, `autoCompleteMode` e `matchType=phrase` ajustar a correspondência para o tipo antecipado e `persistSearchHistory=false` mantém essas pesquisas fora do histórico de pesquisa do aluno.

| Campo Entidade | Extrair da resposta da pesquisa | Exemplo |
| --- | --- | --- |
| `loId` | `data[].relationships.model.data.id` (fallback `data[].id`) | `course:1234567` |
| `loType` | `data[].attributes.modelSubType` | `course` |
| `name` | `data[].attributes.name` | Introdução à Análise de Dados |
| `instanceId` | Localize a entrada `included[]` com `type: "learningObject"` e o mesmo `id` que `loId`. Seus valores `relationships.instances.data[].id` identificam suas instâncias. Procure essas IDs entre as entradas `included[]` com `type: "learningObjectInstance"` e prefira a com `isDefault: true` e `state: "Active"`. Recomendado, mas opcional: se não houver uma instância ativa padrão, use qualquer instância ativa ou omita `instanceId`; o agente ainda responde do objeto de aprendizado. | `course:1234567_7654321` |

### &#x200B;2. Fazer referência a ele na mensagem

```
"message": {
  "messageId": "<unique-message-id>",
  "contextId": "<contextId, or omit>",
  "role": "ROLE_USER",
  "parts": [
    { "text": "Summarize {1}." },
    { "mediaType": "application/json",
      "data": { "entities": {
        "1": { "type": "LO", "loId": "course:1234567", "loType": "course",
               "instanceId": "course:1234567_7654321",
               "name": "Introduction to Data Analytics" } } } }
  ]
}
```

Cada espaço reservado no texto deve ter uma chave correspondente em `entities`. Outros exemplos: “Quais são os pré-requisitos para {1}?”, “O que aprenderei após concluir {1}?”, “Explicar o tópico em {1}.”, “Criar um plano de revisão com base em {1}.”

### &#x200B;3. Comparar dois objetos de aprendizado

Use uma tecla por objeto de aprendizado na mesma parte de dados:

```
"parts": [
  { "text": "Which of {1} and {2} is more suitable if I want to learn advanced computer architecture?" },
  { "mediaType": "application/json",
    "data": { "entities": {
      "1": { "type": "LO", "loId": "<first loId>",  "loType": "<loType>", "instanceId": "<instanceId>", "name": "<name>" },
      "2": { "type": "LO", "loId": "<second loId>", "loType": "<loType>", "instanceId": "<instanceId>", "name": "<name>" } } } }
]
```

## Conversas personalizadas do caminho de aprendizado

Comece com uma mensagem normal, como “Criar um caminho de aprendizado personalizado para me ajudar a me tornar um engenheiro de dados”. Nenhum parâmetro especial é necessário. A conversa então se desenrola em várias rodadas:

1. **Descoberta de meta** — o agente pergunta sobre a função, a meta, o período, o tempo semanal e a experiência anterior do aluno. A vez termina em `INPUT_REQUIRED`.
2. **Confirmação de tópico** — o agente envia um `TOPIC_TREE_CARD`; o aluno o confirma ou solicita alterações.
3. **Verificação de proficiência** — o aluno pode fazer um pequeno questionário, descrever uma experiência anterior ou ignorar.
4. **Revisão de caminho** — o agente envia um `LEARNING_PATH`, geralmente entre um texto introdutório e um prompt de salvar/ajustar. O aluno pode fazer perguntas, adicionar/remover/substituir/reordenar cursos ou alterar a meta.
5. **Salvar** — “Salvar este caminho de aprendizado.” retorna `PERSONALIZED_PATH_SAVED`. Se houver falha ao salvar (nenhum conteúdo utilizável, limite de caminhos salvos atingido, serviço indisponível), o agente explica o motivo no texto — exibi-lo.

Para cada resposta do aluno: envie-a para o mesmo ponto de extremidade, reutilize a `contextId` (e a `taskId` enquanto o estado for `INPUT_REQUIRED`), use novos valores `id`/`messageId` e encaminhe as palavras do aluno sem reescrevê-las.

Um aluno comum responde durante a conversa: “Atualmente, sou engenheiro de software e posso gastar cinco horas por semana.”, “Já conheço Python e SQL básicos.”, “Estes tópicos têm uma boa aparência. Continue.”, “Substitua o segundo curso por algo focado no Apache Spark.”, “Salve este caminho de aprendizado.”

```
{ "type": "TOPIC_TREE_CARD",
  "title": "Cloud Data Engineering Foundations",
  "topics": [ { "title": "ETL/ELT Architecture and Ingestion Patterns",
                "description": "…", "target_level": "Intermediate",
                "subtopics": [ { "title": "ETL vs ELT" }, { "title": "CDC patterns" } ] } ] }

{ "type": "LEARNING_PATH",
  "pathName": "…", "pathDescription": "…", "totalDurationSecs": 14400, "timeframe": "…",
  "courses": [ { "courseID": "…", "courseName": "…", "courseDescription": "…", "loDuration": 3600,
                 "thumbnailUrl": "…", "courseType": "…",
                 "modules": [ { "moduleId": "…", "moduleName": "…", "contentType": "…",
                               "loResourceType": "…", "resourceType": "…", "duration": 1200 } ] } ] }

{ "type": "PERSONALIZED_PATH_SAVED", "title": "…", "pathId": "…" }
```

Os cursos fora do catálogo podem ter um `null` `courseID` e incluir `externalUrl`, `externalProvider` e `channel`.

## Diagnóstico: `respondingEntity`

As mensagens e os artefatos do agente carregam `metadata.respondingEntity`, uma matriz que nomeia o recurso interno que produziu a resposta. É útil em testes de integração e telemetria para confirmar se uma pergunta foi roteada conforme esperado.

| Valor que você pode ver | Solicitação típica |
| --- | --- |
| `yukonGenAiAgent` (artefatos de citação podem mostrar `yukon_genai_agent`) | Perguntas sobre conteúdo de aprendizado; localização de cursos, certificações, planos de aprendizado ou ajudas de tarefa por tópico, habilidade ou função; resumo ou comparação de objetos de aprendizado; perguntas enviadas com `entities` |
| `knowledgeAgent` | Perguntas “como” sobre como usar o Adobe Learning Manager |
| `plpAgent` | Conversas do Caminho de Aprendizado |
| `orchestratoragent` | Saudações e perguntas gerais sobre “o que você pode fazer” respondidas diretamente |

Trate-o apenas como diagnóstico: os valores podem ser alterados e sua ortografia pode variar entre eventos na mesma resposta (por exemplo, `yukonGenAiAgent` em mensagens, mas `yukon_genai_agent` em artefatos de citação ou `knowledgeAgent` e `knowledgeagent`). Portanto, normalize antes de comparar (letras minúsculas e remova `_`). Ele pode estar ausente (não rejeite uma resposta válida por causa disso) e nunca deve ser usado para autorização ou para rotear solicitações no lado do cliente.

## Erros {#errors}

Erros de protocolo são retornados como um objeto `error` JSON-RPC com **HTTP 200**. Quando `error.data` contém uma entrada `google.rpc.ErrorInfo`, seu `reason` é um código estável legível por computador — prefira-o ao texto da mensagem.

Isso também se aplica a `SendStreamingMessage`: se a solicitação for rejeitada (por exemplo, parâmetros inválidos ou uma mensagem enviada a uma tarefa concluída), a resposta será um único erro JSON-RPC com `Content-Type: application/json`, não um fluxo de eventos. Verifique a resposta `Content-Type` antes de analisá-la como Eventos de Servidor Enviado.

```
{ "jsonrpc": "2.0", "id": "1",
  "error": { "code": -32001, "message": "Task not found",
    "data": [ { "@type": "type.googleapis.com/google.rpc.ErrorInfo",
                "reason": "TASK_NOT_FOUND", "domain": "a2a-protocol.org", "metadata": {} } ] } }
```

| Código | Motivo | Quando |
| --- | --- | --- |
| HTTP 401 | — | Token ausente, malformado, expirado ou desconhecido. O corpo é HTML para um token ausente ou malformado e JSON para um token expirado ou desconhecido (consulte [Autenticação](#auth)). Usar somente o código de status: verifique se o cabeçalho está presente e bem formado, atualize o token e tente novamente uma vez; se falhar novamente, peça para o aluno fazer logon. |
| HTTP 429 | — | Muitas solicitações. Se um cabeçalho `Retry-After` estiver presente, aguarde esse tempo; caso contrário, volte exponencialmente. Não tente novamente em um loop fechado. |
| `-32601` | — | Nome de método desconhecido (verifique os nomes de método da sua versão de protocolo). |
| `-32602` | `INVALID_PARAMS` | Solicitação inválida, por exemplo, faltando `message`. Detalhes do campo em `error.data`. |
| `-32001` | `TASK_NOT_FOUND` | `GetTask`/`CancelTask` para uma tarefa desconhecida. |
| `-32002` | `TASK_NOT_CANCELABLE` | Cancelando uma tarefa que já foi concluída. |
| `-32004` | `UNSUPPORTED_OPERATION` | Enviando uma mensagem para uma tarefa concluída (por exemplo, reutilizando o `taskId` de uma volta concluída). Enviar o acompanhamento apenas com o `contextId`. |
| `-32005` | `CONTENT_TYPE_NOT_SUPPORTED` | Tipo de parte não compatível, por exemplo, um arquivo ou uma parte de imagem. |
| `-32009` | `VERSION_NOT_SUPPORTED` | Cabeçalho `A2A-Version` definido para uma versão diferente de `1.0` ou `0.3`, ou um método somente 1.0 (como `GetExtendedAgentCard`) chamado 0.3. |

Os códigos anteriores aplicam-se aos pedidos A2A 1.0. As solicitações A2A 0.3 podem receber um `-32603` genérico para alguns desses casos (por exemplo, cancelar uma tarefa concluída).

Se o próprio agente não puder concluir uma resposta (por exemplo, um serviço dependente está temporariamente indisponível), ele normalmente responde com uma mensagem de texto explicativa em vez de um erro — exibe-a ao aluno.

## Limites e recursos sem suporte

| Tópico | Detalhes |
| --- | --- |
| Limitação de taxa | As solicitações são limitadas por taxa por aluno. Os limites exatos não são publicados e podem ser alterados; o design de um único aluno interativo (uma solicitação por vez, aguardando cada resposta) e trata o HTTP 429 conforme descrito em [Erros](#errors). |
| Tempo de resposta | Normalmente, de 5 a 30 segundos; as etapas do caminho de aprendizado podem demorar mais. Use um tempo limite de cliente de pelo menos 120 segundos. |
| Entrada | Texto, mais partes de dados JSON para referências do objeto de aprendizado. Não há suporte para partes de arquivo, imagem e byte bruto. |
| Transporte | JSON-RPC somente sobre HTTPS. Associações REST e gRPC não são oferecidas. |
| Notificações por push | Não suportado. Use streaming ou `GetTask` para verificar uma tarefa mais tarde. |
| Escopo | Somente casos de uso do aluno. As orientações de instruções abrangem o uso do Adobe Learning Manager como aluno, não tarefas de administrador, autor ou gerente. |

## Protocolo e referência técnica

| Recurso | Detalhes |
| --- | --- |
| Agente público | `almLearnerAssistant` |
| Versões de protocolo | A2A 1.0 (atual, `A2A-Version: 1.0`). Chamadas de estilo 0.3 também são aceitas para compatibilidade com clientes A2A mais antigos. |
| Transporte | JSON-RPC 2.0 sobre HTTPS |
| Métodos (1.0) | `SendMessage`, `SendStreamingMessage`, `GetTask`, `CancelTask`, `GetExtendedAgentCard` |
| Transmissão | Com suporte via `SendStreamingMessage` (1.0) ou `message/stream` (0.3) — as respostas são entregues de forma incremental conforme são geradas |
| Formato de entrada | `text/plain`, `application/json` |
| Formato de saída | `text/plain`, com dados estruturados em artefatos e partes de dados JSON |
| Autenticação | Token de acesso OAuth do Adobe Learning Manager (`Authorization: oauth <token>`) |
| Provedor | Adobe |

## Lista de verificação de implementação do cliente

1. Busque `/.well-known/agent-card.json` e use o ponto de extremidade em `supportedInterfaces` para a versão do protocolo; não codifique-o. Após o logon, ligue para `GetExtendedAgentCard` para ver os recursos habilitados para a conta do aluno.
2. Envie `Authorization: oauth <token>`; em HTTP 401, atualize o token e tente novamente uma vez e peça para o aluno entrar. Nunca codifique ou registre tokens, coloque-os em URLs ou copie cookies do navegador.
3. Envie `A2A-Version: 1.0` e use nomes de método e formato de mensagem 1.0 (ou 0.3 consistentemente).
4. Gere um novo `id` e `messageId` para cada solicitação.
5. Omitir `contextId` no primeiro turno; reutilizar o retornado para acompanhamento. Adicione `taskId` somente ao responder a `INPUT_REQUIRED`.
6. Analise cada evento SSE `data:` independentemente; aceite `\r\n` finais de linha.
7. Acrescentar partes do texto de resposta na ordem e ignorar texto e quadros com `isFullResponse: true`.
8. Resolver `[^n]` marcadores por meio de **todo** artefato `citations` (incluindo `isFullResponse: true`), chaveados por número de marcador; oferece suporte a citações de documento e de objeto de aprendizado.
9. Use um token de acesso do aluno do seu aplicativo OAuth, atualize-o com o token de atualização e trate-o como opaco (não um JWT).
10. Ler a tarefa de `result.task` para `SendMessage`, mas diretamente de `result` para `GetTask`/`CancelTask`.
11. Despache quadros estruturados por nome de artefato ou `data.type`; mantenha a ordem deles; ignore tipos desconhecidos.
12. Trate `TASK_STATE_COMPLETED`, `TASK_STATE_INPUT_REQUIRED`, `TASK_STATE_FAILED`, `TASK_STATE_CANCELED` e `TASK_STATE_REJECTED` como o final de uma curva (0.3: `"final": true`).
13. Manipular erros pelo ErrorInfo `reason` quando presente; caso contrário, por `error.code`; retornar em HTTP 429; usar um tempo limite de pelo menos 120 segundos.
14. Encaminhe as palavras do aluno sem alterações; não adicione instruções de roteamento ou roteamento do lado do cliente.
15. Usar `respondingEntity` somente para diagnóstico.

## Clientes baseados em navegador

O ponto de extremidade A2A não oferece suporte a solicitações entre origens (CORS) de páginas da Web. Chame-o de seu servidor ou de outro componente de back-end e mantenha os tokens de acesso no lado do servidor em vez de no código do navegador.

Em caso de dúvidas sobre sua integração, entre em contato com a equipe de conta da Adobe Learning Manager.
