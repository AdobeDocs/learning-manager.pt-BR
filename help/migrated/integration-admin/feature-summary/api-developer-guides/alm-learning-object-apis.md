---
title: APIs do objeto de aprendizado do Adobe Learning Manager - Guia do desenvolvedor
description: Conecte a descoberta do aprendizado, inscrições, feedback e aprendizado adaptável com seus aplicativos.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: learning object
document_version: v3
document_status: draft
endpoint_count: 31
http_methods:
  - GET
  - POST
  - PATCH
  - DELETE
source-git-commit: d532865971673541bf5dc2d36bc0307bd01e1f9b
workflow-type: tm+mt
source-wordcount: '33955'
ht-degree: 2%
---

# APIs do objeto de aprendizado do Adobe Learning Manager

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
| `MODEL_PATH_DOESNT_EXIST` | `Model path doesn't exist` |
| `TOO_LONG_MODEL_PATH` | `Model path too long` |

Traga ações de descoberta, inscrição e aluno de aprendizado em seus aplicativos. As APIs do Objeto de aprendizado do Adobe Learning Manager ajudam a apresentar cursos, caminhos de aprendizado, certificações e ajudas de tarefa, trabalhar com suas instâncias e conectar fluxos de trabalho de alunos e administradores compatíveis.

Este guia aborda 31 operações na família de APIs do objeto de aprendizado. Use as tabelas de funções para escolher a concessão OAuth necessária, a referência do identificador para obter IDs de conta reais e os exemplos de solicitação para desenvolver cada fluxo de trabalho.

**Antes de começar:** registre seu aplicativo e obtenha as permissões necessárias. Use uma conta de teste para alterações de inscrição, alternância de instância, envio de arquivo, feedback, classificações, marcadores e atualização de conclusão. Substitua todas as IDs e URLs de amostra antes de enviar uma solicitação.

[Abra a referência da API Swagger para a região da sua conta](#test-in-the-swagger-api-reference).

## Tabela de conteúdos

1. [Escopo e mapa de recursos](#scope-and-resource-map)
2. [Referência rápida e matriz de funções](#quick-reference-and-role-matrix)
3. [Configuração do autor administrador e da integração](#admin-author-and-integration-setup)
4. [Regiões de autenticação e segurança de gravação](#authentication-regions-and-write-safety)
5. [Solicita a paginação de respostas e inclui](#requests-responses-pagination-and-includes)
6. [Campos e relacionamentos do recurso identificadores](#identifiers-resource-fields-and-relationships)
7. [Ponto de extremidade 1: GET /learningObjects](#endpoint-1)
8. [Ponto de Extremidade 2: GET /learningObjects/{id}](#endpoint-2)
9. [Ponto de extremidade 3: POST /learningObjects/query](#endpoint-3)
10. [Ponto de extremidade 4: GET /learningObjects/isMemberOfVisibleCatalogs](#endpoint-4)
11. [Ponto de extremidade 5: GET /learningObjects/{id}/relatedLOs](#endpoint-5)
12. [Ponto de extremidade 6: GET /learningObjects/{loId}/appliedCertification](#endpoint-6)
13. [Ponto de extremidade 7: GET /learningObjects/{loId}/instance/{loInstanceId}](#endpoint-7)
14. [Ponto de extremidade 8: GET /learningObjects/{loId}/instance/{loInstanceId}/conflictSessions](#endpoint-8)
15. [Ponto de Extremidade 9: GET /learningObjects/{loId}/instance/{loInstanceId}/l1Feedback](#endpoint-9)
16. [Ponto de extremidade 10: POST /learningObjects/{loId}/instâncias/{loInstanceId}/refreshCompletion](#endpoint-10)
17. [Ponto de extremidade 11: GET /learningObjects/{loId}/instance/{loInstanceId}/summary](#endpoint-11)
18. [Ponto de extremidade 12: GET /preview/learningObjects](#endpoint-12)
19. [Ponto de extremidade 13: GET /preview/learningObjects/{id}](#endpoint-13)
20. [Ponto de extremidade 14: GET /recommendation](#endpoint-14)
21. [Ponto de extremidade 15: POST /learningObjects/{id}/bookmark](#endpoint-15)
22. [Ponto de extremidade 16: DELETE /learningObjects/{id}/bookmark](#endpoint-16)
23. [Ponto de extremidade 17: PATCH /learningObjects/{id}/loResources/{loResourceId}](#endpoint-17)
24. [Ponto de extremidade 18: GET /enrollments](#endpoint-18)
25. [Ponto de extremidade 19: POST /enrollments](#endpoint-19)
26. [Ponto de extremidade 20: PATCH /enrollments](#endpoint-20)
27. [Ponto de extremidade 21: GET /enrollments/{id}](#endpoint-21)
28. [Ponto de extremidade 22: PATCH /enrollments/{id}](#endpoint-22)
29. [Ponto de extremidade 23: DELETE /enrollments/{id}](#endpoint-23)
30. [Ponto de extremidade 24: POST /enrollments/{id}/l1Feedback](#endpoint-24)
31. [Ponto de extremidade 25: PATCH /enrollments/{id}/rate](#endpoint-25)
32. [Ponto de extremidade 26: GET /enrollments/{id}/waitlistPosition](#endpoint-26)
33. [Ponto de extremidade 27: GET /users/{id}/enrollments](#endpoint-27)
34. [Ponto de extremidade 28: POST /users/{id}/enrollments](#endpoint-28)
35. [Ponto de extremidade 29: GET /users/{id}/enrollments/{enrollmentId}](#endpoint-29)
36. [Ponto de extremidade 30: PATCH /users/{id}/enrollments/{enrollmentId}](#endpoint-30)
37. [Ponto de extremidade 31: DELETE /users/{id}/enrollments/{enrollmentId}](#endpoint-31)
38. [Várias inscrições](#multi-enrollment)
39. [Solução de problemas de erros](#troubleshoot-errors)
40. [Observações importantes sobre o uso](#important-usage-notes)
41. [Crie fluxos de trabalho comuns](#build-common-workflows)
42. [Preparar para inicialização](#prepare-for-launch)
43. [Perguntas frequentes](#faq)
44. [Recursos adicionais](#additional-resources)

## Escopo e mapa de recursos

Use essas APIs para descobrir aprendizado, inspecionar conteúdo e instâncias, trabalhar com inscrições e dar suporte às ações do aluno descritas na referência do ponto de extremidade. Essa família não fornece uma interface geral de criação ou exclusão de objetos de aprendizado.

| Área | O que as operações fazem | Manter separado |
| --- | --- | --- |
| Descoberta de aprendizado | Listar e consultar OAs, recuperar detalhes, resolver aprendizado relacionado e versões de certificação aplicáveis | A descoberta não é qualificação para inscrição ou acesso pago |
| Instâncias e sessões | Ler uma instância, conflitos, formulário de feedback e resumo | Uma instância não é uma inscrição |
| Personalização | Marcadores do Recommendations e do LO | Um marcador não é uma inscrição ou um marcador de tópico do reprodutor |
| Inscrições | Autoinscrição do aluno e atribuição/leitura/atualização/remoção do administrador com suporte | Os caminhos do aluno e do administrador são APIs diferentes |
| Envios do aluno | Vincular envios de atividades e comprovante de certificação externa | Um URL enviado não é carregado como bytes de arquivo ou aprovação |
| Feedback e classificação | Enviar feedback N1 configurado e uma classificação de 1 a 5 | A classificação é separada da pontuação do feedback N1 e da pontuação do quiz |
| Atualização de conclusão adaptativa | Atualizar cursos adaptativos concluídos qualificados ou programas de aprendizado | Isso altera a conclusão/o progresso; não é uma atualização de cache |

### Terminologia

- **Objeto de aprendizado (LO):** um curso, programa de aprendizado, certificação ou ajuda de tarefa. Os Caminhos de Aprendizado mantêm o nome da API `learningProgram`. O tipo de recurso JSON é `learningObject`; o tipo específico é `attributes.loType`.
- **Instância:** um agendamento específico ou configuração de um LO, representado por `learningObjectInstance`.
- **Inscrição:** a atribuição de um aluno a uma instância, representada por `learningObjectInstanceEnrollment`. Mantenha cada ID de inscrição retornada, inclusive após uma alteração de instância. Quando um curso permite várias inscrições, um aluno pode manter uma **inscrição primária** e **inscrições adicionais** em outras instâncias do mesmo curso; consulte [Várias inscrições](#multi-enrollment).
- O recurso **Módulo/OA:** `learningObjectResource` descreve um módulo de curso. Sua relação `resources` está vinculada a recursos de conteúdo ou entrega representados por `resource`. As IDs não são intercambiáveis.
- O **nível de recurso:** `learningObjectResourceGrade` descreve o progresso ou os resultados do aluno para um contexto de módulo/recurso. Não é a definição do módulo.
- **Medalha configurada/medalha obtida:** `badge` é uma definição; `userBadge` é um prêmio. Uma medalha de instância não prova que o aluno a ganhou.
- **Função/escopo:** Aluno e Administrador são contextos de API efetivos. `learner:read`, `learner:write`, `admin:read` e `admin:write` são concessões OAuth, não apenas as funções de interface do usuário.

### Escolha o fluxo de trabalho correto

1. Descubra o LO usando um token para a conta e a função desejadas.
2. Recupere suas instâncias e configurações relevantes antes de selecionar um agendamento.
3. Para ações do aluno, use o contexto autorizado desse aluno. Para ações de administrador compatíveis, use o caminho de administrador separado.
4. Após uma alteração, leia a inscrição específica ou o OA novamente e confirme o resultado desejado. Uma resposta bem-sucedida não é uma promessa de inscrição, conclusão, aprovação ou uma nova atribuição, a menos que o estado retornado a estabeleça.

## Referência rápida e matriz de funções

Todos os caminhos são relativos ao host regional da conta seguido por `/primeapi/v2`. Caminhos, nomes de parâmetro e chaves JSON diferenciam maiúsculas de minúsculas. Não suportado significa que a operação não está disponível na referência da API dessa função; um token de administrador não substitui um token de aluno.

| # | Operação | Concessão do aluno | Concessão do administrador | Finalidade |
| --- | --- | --- | --- | --- |
| 1 | [`GET /learningObjects`](#endpoint-1) | `learner:read` | `admin:read` | Listar objetos de aprendizado |
| 2 | [`GET /learningObjects/{id}`](#endpoint-2) | `learner:read` | `admin:read` | Recuperar um objeto de aprendizado |
| 3 | [`POST /learningObjects/query`](#endpoint-3) | `learner:read` | Sem suporte | Consultar objetos de aprendizado |
| 4 | [`GET /learningObjects/isMemberOfVisibleCatalogs`](#endpoint-4) | `learner:read` | Sem suporte | Verificar associação ao catálogo visível |
| 5 | [`GET /learningObjects/{id}/relatedLOs`](#endpoint-5) | `learner:read` | Sem suporte | Recuperar aprendizado relacionado |
| 6 | [`GET /learningObjects/{loId}/applicableCertification`](#endpoint-6) | `learner:read` | Sem suporte | Resolver uma certificação aplicável |
| 7 | [`GET /learningObjects/{loId}/instances/{loInstanceId}`](#endpoint-7) | `learner:read` | `admin:read` | Recuperar uma instância |
| 8 | [`GET /learningObjects/{loId}/instances/{loInstanceId}/conflictingSessions`](#endpoint-8) | `learner:read` | Sem suporte | Recuperar sessões conflitantes |
| 9 | [`GET /learningObjects/{loId}/instances/{loInstanceId}/l1Feedback`](#endpoint-9) | `learner:read` | Sem suporte | Recuperar o formulário de feedback L1 |
| 10 | [`POST /learningObjects/{loId}/instances/{loInstanceId}/refreshCompletion`](#endpoint-10) | `learner:write` | Sem suporte | Atualizar conclusão adaptável |
| 11 | [`GET /learningObjects/{loId}/instances/{loInstanceId}/summary`](#endpoint-11) | `learner:read` | `admin:read` | Recuperar um resumo de instância |
| 12 | [`GET /preview/learningObjects`](#endpoint-12) | `learner:read` | Sem suporte | Recuperar metadados de visualização em um lote |
| 13 | [`GET /preview/learningObjects/{id}`](#endpoint-13) | `learner:read` | `admin:read` | Recuperar metadados de visualização |
| 14 | [`GET /recommendations`](#endpoint-14) | `learner:read` | Sem suporte | Recuperar recomendações do aluno |
| 15 | [`POST /learningObjects/{id}/bookmark`](#endpoint-15) | `learner:read` | Sem suporte | Adicionar um marcador do OA |
| 16 | [`DELETE /learningObjects/{id}/bookmark`](#endpoint-16) | `learner:read` | Sem suporte | Remover um marcador do OA |
| 17 | [`PATCH /learningObjects/{id}/loResources/{loResourceId}`](#endpoint-17) | `learner:write` | Sem suporte | Vincular um URL de envio de atividade |
| 18 | [`GET /enrollments`](#endpoint-18) | `learner:read` | Sem suporte | Listar inscrições de alunos |
| 19 | [`POST /enrollments`](#endpoint-19) | `learner:write` | Sem suporte | Inscrever o aluno atual |
| 20 | [`PATCH /enrollments`](#endpoint-20) | `learner:write` | Sem suporte | Alternar uma instância do curso ou atualizar um programa de aprendizado flexível |
| 21 | [`GET /enrollments/{id}`](#endpoint-21) | `learner:read` | Sem suporte | Recuperar a inscrição de um aluno |
| 22 | [`PATCH /enrollments/{id}`](#endpoint-22) | `learner:write` | Sem suporte | Enviar comprovante de certificação externa |
| 23 | [`DELETE /enrollments/{id}`](#endpoint-23) | `learner:write` | Sem suporte | Cancelar inscrição do aluno atual |
| 24 | [`POST /enrollments/{id}/l1Feedback`](#endpoint-24) | `learner:write` | Sem suporte | Enviar feedback N1 |
| 25 | [`PATCH /enrollments/{id}/rate`](#endpoint-25) | `learner:write` | Sem suporte | Enviar uma classificação por estrelas |
| 26 | [`GET /enrollments/{id}/waitlistPosition`](#endpoint-26) | `learner:read` | Sem suporte | Recuperar uma posição da lista de espera |
| 27 | [`GET /users/{id}/enrollments`](#endpoint-27) | Sem suporte | `admin:read` | Listar inscrições para um aluno selecionado pelo administrador |
| 28 | [`POST /users/{id}/enrollments`](#endpoint-28) | Sem suporte | `admin:write` | Inscrever um aluno como administrador |
| 29 | [`GET /users/{id}/enrollments/{enrollmentId}`](#endpoint-29) | Sem suporte | `admin:read` | Recuperar uma inscrição selecionada pelo administrador |
| 30 | [`PATCH /users/{id}/enrollments/{enrollmentId}`](#endpoint-30) | Sem suporte | `admin:write` | Atualizar data de término do acesso ao conteúdo do curso |
| 31 | [`DELETE /users/{id}/enrollments/{enrollmentId}`](#endpoint-31) | Sem suporte | `admin:write` | Cancelar a inscrição de um aluno como administrador |

### Distinções importantes de permissão

- Ambas as operações de marcador alteram dados, mas publicam `learner:read`. Mantenha-as em ações deliberadas do usuário mesmo que a concessão contenha leitura.
- `POST /learningObjects/query` é uma consulta somente leitura em `learner:read`, não é criação do OA.
- As ações `/enrollments` do aluno funcionam no contexto do aluno conectado. As operações `/users/{id}/enrollments` do administrador são caminhos separados com permissões e comportamentos separados.
- Criar uma inscrição adicional em outra instância de um curso (`POST /enrollments` ou `POST /users/{id}/enrollments`) não é uma opção de instância (`PATCH /enrollments`). Consulte [Várias inscrições](#multi-enrollment).
- A atualização da conclusão é somente para o aluno, requer `learner:write` e altera a conclusão/progresso de uma inscrição adaptável qualificada.
- Os modelos do OA do administrador não expõem a relação pessoal `enrollment` do aluno. O acesso de leitura administrativo não adiciona campos ou ações somente do aluno.

As taxas são listadas por ponto final. **rpm** significa solicitações por minuto; **rph** significa solicitações por hora. Os valores listados são rótulos informativos da referência da API, não dos limites aplicados (consulte a nota sobre limites de solicitação na parte superior deste guia). Um número publicado ausente não é de uso ilimitado. Respostas de limitação de honra e `Retry-After` quando fornecidas.

## Configuração do autor administrador e da integração

### Administrador de integração

1. Abra **Aplicativos** no aplicativo Administrador de Integração e registre a integração.
2. Selecione o aluno ou administrador com menos privilégios que as concessões de leitura/gravação exigidas pelo ponto de extremidade. Mantenha as credenciais administrativas em um back-end confiável.
3. Confirme a região da conta e o contexto de usuário autorizado. Selecionar Admin na referência de API não altera as concessões de um token existente.
4. Mantenha credenciais de teste e informações pessoais longe de solicitações compartilhadas e capturas de tela.

### Dependências do autor e do administrador

| Proprietário | Área ou configuração da interface do usuário | Impacto da API |
| --- | --- | --- |
| Autor | Cursos e outros conteúdos de aprendizado; Salvar, Publish, Republicar | A descoberta do aluno não é uma visualização de conteúdo de rascunho. A publicação e o ciclo de vida afetam o acesso |
| Administrador | Catálogos: conteúdo, estado ativado, compartilhamento interno e grupos de usuários | Um OA ou ID de catálogo conhecido não concede acesso ao aluno |
| Administrador | Associação de usuários e grupos de usuários | Determina o aluno e o público-alvo; use o contexto do aluno pretendido |
| Autor/administrador | Instâncias do curso ou do programa de aprendizado | Verifique o estado da instância, a data de início, os prazos de inscrição/conclusão/cancelamento de inscrição, os limites de vagas e as sessões |
| Autor/administrador | Tipo de inscrição | Fluxos de trabalho de autoinscrição, aprovação e indicação produzem resultados diferentes |
| Autor | Configurações do curso: pré-requisitos, pedidos e módulos obrigatórios | A detecção não desiste dos requisitos de conclusão ou inicialização |
| Autor/administrador | Configurações de Alternância de Instância e Vários Registros | A alternância de uma instância é diferente da adição de outra inscrição. A configuração do curso (`multienrollmentEnabled` no OA do aluno é lida) e a configuração da conta decidem se uma inscrição adicional pode ser criada. Consulte [Várias inscrições](#multi-enrollment) |
| Administrador | Alunos do curso e lista de espera | Verificar atribuição, estado de aprovação/espera, instância selecionada e capacidade |
| Autor | Configuração do módulo de atividade e da sessão | O envio de arquivos requer o módulo/sessão inscrito pretendido e a permissão de envio |
| Administrador | Certificações: emissor externo e configuração da data de conclusão | O envio de prova é para certificações externas e não é aprovação |
| Administrador | Formulários de feedback e feedback do aluno do curso/instância ou Configurações > Feedback na interface de feedback existente | Use o formulário e as perguntas da instância real. Os padrões da conta não substituem todas as configurações de instância existentes |
| Administrador | Configuração de classificação por estrelas | A apresentação da classificação depende da configuração da conta. A classificação é diferente do feedback N1 |
| Autor/administrador | Conteúdo adaptável e público do aluno | Determina os módulos acessíveis e a qualificação para atualização de conclusão adaptável |
| Autor/administrador | Habilidades, etiquetas, etiquetas de catálogo, traduções e critérios de recomendação | Os filtros devem usar valores configurados reais; solicitar um local não cria traduções |

### Preparar um registro de teste

1. **Autor:** publique um curso de teste com um módulo conhecido e registre sua configuração de instância pretendida.
2. **Administrador:** coloque-o em um catálogo habilitado compartilhado com o grupo de alunos de teste; confirme a associação do aluno e a política de inscrição.
3. **Desenvolvedor:** descubra as IDs do curso e da instância usando os pontos de extremidade na Seção 6. Não copie IDs de outra conta.
4. **Administrador:** inspecione **Cursos > curso selecionado > Alunos** e a instância selecionada ao testar as alterações de inscrição.
5. Para comentários, o **Administrador** confirma o formulário atribuído a essa instância específica e seu estado habilitado. Para um envio, o **Autor** confirma o tipo de módulo e as configurações de início/envio da sessão.
6. Usar conteúdo adaptável aprovado separado para testes de conclusão-atualização. Não teste essa ação em um curso concluído comum ou em uma transcrição de produção.

### Limites da interface e da API

A interface pode oferecer recursos de criação, inscrição em massa, participação, avaliação, relatório, indicação, administração de feedback e visualização de conteúdo além dessas operações. Não transforme um recurso de interface em uma solicitação de API não documentada. Um recurso simples de visualização deste guia são os metadados, não o conteúdo de visualização do reprodutor.

## Regiões de autenticação e segurança de gravação

Use um token de portador OAuth válido emitido para a região da conta e a concessão do ponto de extremidade. A concessão OAuth de um aplicativo, a função de API efetiva do chamador e as funções de interface do usuário da pessoa são distintas. Conceda somente o acesso necessário ao fluxo de trabalho.

<a id="test-in-the-swagger-api-reference"></a>

### Teste na referência da API do Swagger

| Região Conta | Referência da API do Swagger | Host da API |
| --- | --- | --- |
| EUA | [Abrir a referência da API Swagger dos EUA](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| UE | [Abrir a referência de API EU Swagger](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [Abrir a referência de API do Swagger APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| França | [Abrir a referência da API France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

Use a referência e o host atribuídos à sua conta. Os links acima selecionam uma referência regional; eles não movem uma conta nem autorizam solicitações entre regiões.

1. Em **Selecionar função**, escolha **Aluno** ou **Administrador** para a operação. Selecione **Autorizar** e autorize a conta/usuário correspondente. O seletor altera os pontos finais exibidos, não os privilégios de um token existente.
2. Expanda o **objeto de aprendizado**, abra o método e o caminho e insira as IDs e os valores de consulta necessários. Obtenha IDs por meio dos pontos de extremidade de descoberta na Seção 6.
3. Para uma operação com um corpo JSON, cole apenas sua amostra JSON separada no campo do corpo após substituir os valores de amostra. Para uma solicitação somente de consulta ou sem corpo, deixe o corpo vazio.
4. Selecione **Experimente!**. Isso envia um pedido real. Use uma conta de teste e teste o aluno para as alterações.
5. O **URL de Solicitação** do Inspect, o valor de **Curl** gerado, o status de resposta e o corpo da resposta. Confirme o host regional e o método/caminho/consulta exato.
6. Redija tokens de acesso, URLs assinados, dados pessoais e informações confidenciais da conta antes de compartilhar Solicitar URL, Curl, capturas de tela ou respostas. Um valor de Curl é uma saída de diagnóstico, não um snippet exigido por este guia.

### Cabeçalhos

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

O exemplo acima é uma leitura. Para um POST ou PATCH de corpo JSON, defina também `Content-Type: application/vnd.api+json;charset=UTF-8` conforme mostrado no exemplo de ponto de extremidade. GET, DELETE, marcador, atualização de conclusão e criação de inscrição de administrador não precisam de um corpo JSON nesses fluxos de trabalho.

### Privacidade e menos privilégio

- Use as APIs do aluno para alunos registrados e conectados. Não compartilhe um token de aluno entre visitantes não relacionados ou trate um guia do desenvolvedor como acesso anônimo à API.
- Mantenha as credenciais de administrador fora dos pacotes de navegador, pacotes para dispositivos móveis, URLs, análises e registros visíveis ao cliente. Aplique a autorização antes de encaminhar qualquer usuário de destino arbitrário ou ID do objeto de aprendizado sob um token de administrador.
- A inscrição, o progresso, as notas, o feedback, os envios, as medalhas e os registros de usuário incluídos podem ser informações pessoais. Retorne apenas dados aprovados e minimize o armazenamento e o registro.
- Trate o conteúdo, o download, o envio, a prova e o lançamento de URLs como confidenciais. Não os publique nem os reutilize como links anônimos permanentes.
- `include` altera a expansão da resposta; ele não concede acesso ou consentimento para compartilhar dados relacionados ao usuário.

### Fazer alterações deliberadamente

1. Leia o OA, a instância e a inscrição existente antes de fazer uma alteração. Registre o destino e a ação desejados em seu aplicativo.
2. Use apenas os campos graváveis documentados para esse ponto de extremidade. Não enviar uma resposta GET inteira de volta como um PATCH.
3. Envie a alteração uma vez. Após um tempo limite, leia o destino antes de decidir se deseja repeti-lo; não tente fazer alterações cegamente na inscrição, no envio, no feedback, na classificação ou na conclusão.
4. Manipular corpos vazios com êxito sem tentar analisar JSON. Confirme o estado alterado por meio da leitura de acompanhamento com suporte descrita para o ponto de extremidade.
5. Depois de alternar uma instância do curso, retenha a ID de inscrição retornada e use-a para ações subsequentes. Manter a ID anterior somente como contexto histórico.
6. Reserve a atualização da conclusão adaptável para um fluxo de trabalho intencional do aluno. Ele pode remover o status concluído e atualizar o progresso; não é uma GET de relatório de progresso.

## Solicita a paginação de respostas e inclui

### Solicitar formas

| Fluxo de trabalho | Solicitar forma | Regra essencial |
| --- | --- | --- |
| Consulta do LO somente leitura | Chaves e matrizes de filtro JSON simples | Nenhum wrapper `data.attributes`; os controles de URL incluem, cursor, tamanho de página e classificação |
| Curso do aluno/certificação/inscrição em ajuda de tarefa | `loId` e `loInstanceId` na consulta; **sem corpo** | Um corpo JSON não nulo não é aplicável. Para um curso, `allowMultiEnrollment` é opcional e o padrão é `true` |
| Inscrição/atualização flexível do Programa de aprendizado | Mapa plano de `enroll` | As IDs do curso são mapeadas para as IDs de instância do curso selecionadas; use o fluxo de trabalho flexível do programa |
| Opção de instância de curso | Mapa plano de `enroll` em `PATCH /enrollments?enrollmentId=...` | Exatamente uma instância de destino diferente para o mesmo curso |
| Prova de certificação externa | JSON:API-style `data.id`, `type`, `attributes.url` | Use `learningObjectInstanceEnrollment`; este não é um PATCH de progresso do curso |
| Envio de atividade | JSON:API-style ID/tipo de módulo e `attributes.submissionUrl` | Usar `learningObjectResource`, não uma ID de conteúdo `resource` |
| Feedback L1 | JSON:API-style `feedback` com atributos `questions` e `score` | Usar o formulário da instância atual e uma inscrição qualificada concluída |
| Classificação por estrelas | Inteiro `rating` plano | De 1 a 5, não é uma inscrição completa nem uma carga de feedback N1 |
| Criação de inscrição de administrador | Parâmetros de consulta; **sem corpo** | Escolha `allowMultiEnrollment` explicitamente; padrão falso |
| PATCH de inscrição de administrador | Registro JSON:API-style com `attributes.lastAccessDate` | Somente a data de término do acesso ao conteúdo do curso |
| Marcar, cancelar inscrição, concluir atualização | **Nenhum corpo** | Usar o método/caminho exato e a leitura de acompanhamento |

### Formas de resposta

A maioria das leituras de recursos usa `data`, `attributes` e `relationships`. Uma lista tem `data[]`; um detalhe tem um recurso em `data`. Os recursos expandidos estão no `included[]` de nível superior, não objetos completos aninhados dentro da vinculação. Os exemplos são ilustrações abreviadas, não garantias completas de campo ou estatais.

| Operação | Interpretação da resposta |
| --- | --- |
| Verificação de OA/associação ao catálogo | Mapeamento de objeto direto de ID de curso público para booleano; sem wrapper `data` |
| Posição da lista de espera | Texto de número bruto; `-1` não é suficiente para estabelecer um resultado de lista de espera válido |
| Classificação | Objeto pequeno, opcionalmente com `awardedPoints`; não é uma inscrição |
| Marcadores | HTTP 201 com um corpo vazio |
| Envio de feedback L1 | HTTP 204 com corpo vazio |
| Envio de atividade e atualização de conclusão | HTTP 200 com um corpo vazio |
| Cancelamento da inscrição | Corpo vazio bem-sucedido; não requer um recurso JSON |

### Paginação e classificação

| Operação | Paginação | Continuar corretamente |
| --- | --- | --- |
| OBTER /learningObjects | Cursor | Omitir `page[cursor]` primeiro; reter função, filtros, classificação e inclusão ao continuar |
| POST /learningObjects/query | Cursor | Repita o POST com o mesmo corpo de filtro e controles, adicionando o cursor retornado; um próximo link sozinho não carrega o corpo |
| Listas de inscrição de aluno/administrador | Cursor | Usar a continuação retornada com o mesmo usuário de destino e `filter.loTypes` |
| GET /recommendation | Cursor | Manter `filter.recType`, tipos de objeto de aprendizado e `strip` inalterados |
| GETConflictingSessions | Deslocamento | Inicie em `page[offset]=0`, use `page[limit]=10` e siga um próximo link onde fornecido |
| OAs relacionados ao GET | Top-N `limit` | Padrão 5; recomendações/modos de programa relacionados resultados do limite em 10; não é a paginação do cursor |
| Operações de visualização, associação e detalhe | Nenhum | Não adicione um esquema de paginação de um ponto de extremidade diferente |

Iniciar uma nova verificação para uma nova execução de sincronização. **Um cursor não é um ponto de verificação de sincronização durável, um instantâneo estável, um feed de exatamente uma vez ou um fluxo de exclusão.** Não edite/decodifique cursores nem retome-os após alterar o contexto de solicitação. Verifique a continuação e o diagnóstico retornados, remova a duplicação por tipo e ID de recurso e interrompa os loops de cursor repetido.

`GET /learningObjects` assume `filter.loTypes=course` e `sort=name` como padrão. A classificação da data de vencimento do aluno ou da data de inscrição precisa de um subconjunto `filter.learnerState=enrolled,started,completed` explícito; o conjunto implícito também inclui `notenrolled`. O administrador `dueDate` não é uma ordem utilizável, embora apareça na lista de valores permitidos. Siga as regras de ponto de extremidade em vez de adicionar um sinal de menos a cada token de classificação.

### Limites

| Entrada | Regra |
| --- | --- |
| Tamanho normal da página inicial | 10 |
| Listas de OA/inscrição/recomendação anotadas sem inclusão | Até 100; use 10 para exemplos de portáteis |
| As mesmas listas com inclusão não vazia | Máximo 10 |
| conflictSessions | Tamanho máximo da página 10, com ou sem inclusão; o deslocamento não deve ser negativo |
| Lote de ID explícita padrão | Máximo de 10 valores enviados; duplicados não aumentam o limite |
| Visualizar lote | Máximo de 100 IDs de objeto de aprendizado enviados |
| Lote de associação ao catálogo visível | Máximo de 10 IDs de curso enviados |
| Cada caminho de inclusão pontilhado | No máximo 7 segmentos |
| sortLanguage na pesquisa do OA do aluno | No máximo 4 valores |
| Expressões avançadas de tag/rótulo | No máximo 10 linhas AND e 20 alternativas OR por linha |

Uma página não incluída maior não eleva um limite de `ids`. Adicionar a inclusão a uma solicitação de 100 registros pode tornar a solicitação inválida; primeiro, reduza a página para 10. Use tamanhos de página positivos. As leituras de ID explícita selecionam uma pesquisa direta em vez de uma interseção arbitrária com cada filtro de pesquisa.

<a id="use-include-to-retrieve-related-information"></a>

### Incluir suporte por operação e função

Use incluir somente onde for publicado. Uma resposta que contém relacionamentos não inclui suporte a uma gravação. Não publicado significa que não depende desse parâmetro; ele não garante que todos os parâmetros não suportados sejam rejeitados da mesma maneira.

| # | Operação | Aluno | Administrador | Expansão Primeira E Mais Profunda | Vínculo Com O Inspect |
| --- | --- | --- | --- | --- | --- |
| 1 | `GET /learningObjects` | Compatível | Compatível | `instances` depois `instances,skills.skillLevel.skill` | `data[].relationships.instances.data[]` |
| 2 | `GET /learningObjects/{id}` | Compatível | Compatível | `instances` depois `instances.loResources.resources,skills.skillLevel.skill` | `data.relationships.instances.data[]` |
| 3 | `POST /learningObjects/query` | Compatível | Função sem suporte | `instances` depois `instances,skills.skillLevel.skill` | `data[].relationships.skills.data[]` |
| 4 | `GET /learningObjects/isMemberOfVisibleCatalogs` | Não publicado | Função sem suporte | Não incluir nesta operação; usar sua leitura de acompanhamento documentada. | Leia a resposta primária ou o corpo vazio com êxito conforme especificado. |
| 5 | `GET /learningObjects/{id}/relatedLOs` | Compatível | Função sem suporte | `instances` depois `instances.badge` | `data[].relationships.instances.data[]` |
| 6 | `GET /learningObjects/{loId}/applicableCertification` | Compatível | Função sem suporte | `instances` depois `subLOs.instances` | `data.relationships.subLOs.data[]` |
| 7 | `GET /learningObjects/{loId}/instances/{loInstanceId}` | Compatível | Compatível | `loResources` depois `loResources.resources` | `data.relationships.loResources.data[]` |
| 8 | `GET /learningObjects/{loId}/instances/{loInstanceId}/conflictingSessions` | Compatível | Função sem suporte | `learningObjectResource` depois `learningObjectResource.resources` | `data[].relationships.learningObjectResource.data` |
| 9 | `GET /learningObjects/{loId}/instances/{loInstanceId}/l1Feedback` | Não publicado | Função sem suporte | Não incluir nesta operação; usar sua leitura de acompanhamento documentada. | Leia a resposta primária ou o corpo vazio com êxito conforme especificado. |
| 10 | `POST /learningObjects/{loId}/instances/{loInstanceId}/refreshCompletion` | Não publicado | Função sem suporte | Não incluir nesta operação; usar sua leitura de acompanhamento documentada. | Leia a resposta primária ou o corpo vazio com êxito conforme especificado. |
| 11 | `GET /learningObjects/{loId}/instances/{loInstanceId}/summary` | Não publicado | Não publicado | Não incluir nesta operação; usar sua leitura de acompanhamento documentada. | Leia a resposta primária ou o corpo vazio com êxito conforme especificado. |
| 12 | `GET /preview/learningObjects` | Não publicado | Função sem suporte | Não incluir nesta operação; usar sua leitura de acompanhamento documentada. | Leia a resposta primária ou o corpo vazio com êxito conforme especificado. |
| 13 | `GET /preview/learningObjects/{id}` | Não publicado | Não publicado | Não incluir nesta operação; usar sua leitura de acompanhamento documentada. | Leia a resposta primária ou o corpo vazio com êxito conforme especificado. |
| 14 | `GET /recommendations` | Compatível | Função sem suporte | `learningObject` depois `learningObject.instances` | `data[].relationships.learningObject.data` |
| 15 | `POST /learningObjects/{id}/bookmark` | Não publicado | Função sem suporte | Não incluir nesta operação; usar sua leitura de acompanhamento documentada. | Leia a resposta primária ou o corpo vazio com êxito conforme especificado. |
| 16 | `DELETE /learningObjects/{id}/bookmark` | Não publicado | Função sem suporte | Não incluir nesta operação; usar sua leitura de acompanhamento documentada. | Leia a resposta primária ou o corpo vazio com êxito conforme especificado. |
| 17 | `PATCH /learningObjects/{id}/loResources/{loResourceId}` | Não publicado | Função sem suporte | Não incluir nesta operação; usar sua leitura de acompanhamento documentada. | Leia a resposta primária ou o corpo vazio com êxito conforme especificado. |
| 18 | `GET /enrollments` | Compatível | Função sem suporte | `learningObject` depois `loInstance,loResourceGrades.loResource` | `data[].relationships.learningObject.data` |
| 19 | `POST /enrollments` | Não publicado | Função sem suporte | Não incluir nesta operação; usar sua leitura de acompanhamento documentada. | Leia a resposta primária ou o corpo vazio com êxito conforme especificado. |
| 20 | `PATCH /enrollments` | Não publicado | Função sem suporte | Não incluir nesta operação; usar sua leitura de acompanhamento documentada. | Leia a resposta primária ou o corpo vazio com êxito conforme especificado. |
| 21 | `GET /enrollments/{id}` | Compatível | Função sem suporte | `loInstance` depois `loResourceGrades.loResource.resources` | `data.relationships.loResourceGrades.data[]` |
| 22 | `PATCH /enrollments/{id}` | Não publicado | Função sem suporte | Não incluir nesta operação; usar sua leitura de acompanhamento documentada. | Leia a resposta primária ou o corpo vazio com êxito conforme especificado. |
| 23 | `DELETE /enrollments/{id}` | Não publicado | Função sem suporte | Não incluir nesta operação; usar sua leitura de acompanhamento documentada. | Leia a resposta primária ou o corpo vazio com êxito conforme especificado. |
| 24 | `POST /enrollments/{id}/l1Feedback` | Não publicado | Função sem suporte | Não incluir nesta operação; usar sua leitura de acompanhamento documentada. | Leia a resposta primária ou o corpo vazio com êxito conforme especificado. |
| 25 | `PATCH /enrollments/{id}/rate` | Não publicado | Função sem suporte | Não incluir nesta operação; usar sua leitura de acompanhamento documentada. | Leia a resposta primária ou o corpo vazio com êxito conforme especificado. |
| 26 | `GET /enrollments/{id}/waitlistPosition` | Não publicado | Função sem suporte | Não incluir nesta operação; usar sua leitura de acompanhamento documentada. | Leia a resposta primária ou o corpo vazio com êxito conforme especificado. |
| 27 | `GET /users/{id}/enrollments` | Função sem suporte | Compatível | `learningObject` depois `loInstance.badge` | `data[].relationships.loInstance.data` |
| 28 | `POST /users/{id}/enrollments` | Função sem suporte | Não publicado | Não incluir nesta operação; usar sua leitura de acompanhamento documentada. | Leia a resposta primária ou o corpo vazio com êxito conforme especificado. |
| 29 | `GET /users/{id}/enrollments/{enrollmentId}` | Função sem suporte | Compatível | `loInstance` depois `loInstance.badge` | `data.relationships.loInstance.data` |
| 30 | `PATCH /users/{id}/enrollments/{enrollmentId}` | Função sem suporte | Não publicado | Não incluir nesta operação; usar sua leitura de acompanhamento documentada. | Leia a resposta primária ou o corpo vazio com êxito conforme especificado. |
| 31 | `DELETE /users/{id}/enrollments/{enrollmentId}` | Função sem suporte | Não publicado | Não incluir nesta operação; usar sua leitura de acompanhamento documentada. | Leia a resposta primária ou o corpo vazio com êxito conforme especificado. |

Os caminhos do módulo de lista/consulta do OA que contêm `loResources` são restritos. Use o **detalhe** do OA ou os detalhes da instância para expansão de módulo/conteúdo, conforme mostrado abaixo. As respostas do OA/instância do administrador não obtêm a relação `enrollment` do aluno apenas solicitando-a.

### Ler vínculo JSON com precisão

| Pergunta | Localização do JSON |
| --- | --- |
| Tipo e ID primários | `data.type` e `data.id`; use cada `data[index]` para uma lista |
| Campos escalares/localizados | `data.attributes` ou o `attributes` do recurso incluído correspondente |
| Um relacionamento | `data.relationships.<name>.data` como um objeto `{type,id}` ou nulo |
| Relacionamento para muitos | `data.relationships.<name>.data[]`; não completou objetos relacionados |
| Objeto expandido | `included[]` de nível superior correspondido por **tipo e id** |
| Conteúdo do módulo | Instância `relationships.loResources.data[]`, depois módulo `relationships.resources.data[]` |
| Resultado do módulo do aluno | Inscrição `relationships.loResourceGrades.data[]`, depois grau `relationships.loResource.data` |
| Recurso de ganhos da medalha recebida | `userBadge.relationships.model.data` e `attributes.modelType` |

### Começar com uma chamada de detalhes limpa

Esta solicitação do aluno não tem inclusão e precisa de `learner:read`.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341",
    "type": "learningObject",
    "attributes": {
      "loType": "course",
      "localizedMetadata": [
        {
          "locale": "en-US",
          "name": "Cloud Security Fundamentals"
        }
      ]
    }
  }
}
```

Leia `data.id` e `data.attributes.localizedMetadata[].name`. O exemplo abreviado omite o vínculo. Essa omissão não é prova de que não existe instância ou habilidade. O Inspect usa o modelo de mesma função e solicita o relacionamento com suporte desejado.

### Adicionar uma relação

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341?include=instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341",
    "type": "learningObject",
    "attributes": {
      "loType": "course",
      "localizedMetadata": [
        {
          "locale": "en-US",
          "name": "Cloud Security Fundamentals"
        }
      ]
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:77341_88001",
            "type": "learningObjectInstance"
          }
        ]
      },
      "skills": {
        "data": [
          {
            "id": "course:77341_4101",
            "type": "learningObjectSkill"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "course:77341_88001",
      "type": "learningObjectInstance",
      "attributes": {
        "isDefault": true,
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Default Instance"
          }
        ]
      },
      "relationships": {
        "loResources": {
          "data": [
            {
              "id": "course:77341_88001_99001_0",
              "type": "learningObjectResource"
            }
          ]
        }
      }
    }
  ]
}
```

Leitura `data.relationships.instances.data[0]`: seu par é `(learningObjectInstance, course:77341_88001)`. Encontre esse par em qualquer lugar em `included`. Não confie em `included[0]` nem procure uma instância dentro de `data.attributes`. A vinculação de habilidade adicional neste exemplo reduzido não é um registro de habilidade incluído.

### Expandir o conteúdo e as habilidades dos módulos

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341?include=instances.loResources.resources,skills.skillLevel.skill
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341",
    "type": "learningObject",
    "attributes": {
      "loType": "course",
      "localizedMetadata": [
        {
          "locale": "en-US",
          "name": "Cloud Security Fundamentals"
        }
      ]
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:77341_88001",
            "type": "learningObjectInstance"
          }
        ]
      },
      "skills": {
        "data": [
          {
            "id": "course:77341_4101",
            "type": "learningObjectSkill"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "course:77341_88001",
      "type": "learningObjectInstance",
      "attributes": {
        "isDefault": true,
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Default Instance"
          }
        ]
      },
      "relationships": {
        "loResources": {
          "data": [
            {
              "id": "course:77341_88001_99001_0",
              "type": "learningObjectResource"
            }
          ]
        }
      }
    },
    {
      "id": "course:77341_88001_99001_0",
      "type": "learningObjectResource",
      "attributes": {
        "resourceType": "Activity",
        "loResourceType": "Content",
        "submissionEnabled": true
      },
      "relationships": {
        "resources": {
          "data": [
            {
              "id": "course:77341_88001_99001_0_resource",
              "type": "resource"
            }
          ]
        }
      }
    },
    {
      "id": "course:77341_88001_99001_0_resource",
      "type": "resource",
      "attributes": {
        "name": "Security Review Activity",
        "locale": "en-US"
      }
    },
    {
      "id": "course:77341_4101",
      "type": "learningObjectSkill",
      "relationships": {
        "skillLevel": {
          "data": {
            "id": "4101_2",
            "type": "skillLevel"
          }
        }
      }
    },
    {
      "id": "4101_2",
      "type": "skillLevel",
      "attributes": {
        "name": "Practitioner"
      },
      "relationships": {
        "skill": {
          "data": {
            "id": "4101",
            "type": "skill"
          }
        }
      }
    },
    {
      "id": "4101",
      "type": "skill",
      "attributes": {
        "name": "Cloud Security"
      }
    }
  ]
}
```

1. Corresponda o vínculo `instances` do OA com o `learningObjectInstance` incluído.
2. Dessa instância, resolva `relationships.loResources.data[]` para `learningObjectResource`. Esta é a ID do módulo a ser usada para envio de atividade.
3. No módulo, resolva `relationships.resources.data[]` para `resource`. Leia o nome, a localidade e os campos de conteúdo/entrega aplicáveis desse recurso.
4. Resolva separadamente o vínculo `skills` do OA com `learningObjectSkill`, depois `skillLevel` e depois `skill`. Leia o `attributes.name` da habilidade correspondente.
5. Mantenha os arrays principal e incluído separados. Mesmo uma resposta profunda tem uma coleção plana de nível superior incluída.

A chamada de detalhes do administrador pode usar esses caminhos de conteúdo/habilidade com `admin:read`. Seus campos publicados diferem do contexto do aluno; ele não fornece o relacionamento de inscrição somente do aluno ou cada campo de tentativa do aluno.

### Expandir progresso da inscrição

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213?include=loResourceGrades
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213?include=loResourceGrades.loResource.resources
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Comece com a chamada limpa, inspecione `data.relationships.loResourceGrades.data[]` e resolva cada nível por `(learningObjectResourceGrade,id)`. Leia seus campos `attributes.progressPercent`, `completed`, `hasPassed` e de pontuação quando presentes. Siga sua relação `loResource` para identificar o módulo. Nunca inferir a conclusão a partir da medalha configurada de uma instância, do nome de um módulo ou somente da associação.

### Manipular modelos de emblema polimórfico

Um registro pode ser vinculado a `learnerBadge`. Para inspecionar o recurso de ganho de um prêmio, primeiro solicite `include=learnerBadge`, depois `include=learnerBadge.model`.

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "learningObjectInstanceEnrollment",
    "relationships": {
      "learnerBadge": {
        "data": {
          "id": "example-earned-badge-id",
          "type": "userBadge"
        }
      }
    }
  },
  "included": [
    {
      "id": "example-earned-badge-id",
      "type": "userBadge",
      "attributes": {
        "modelType": "learningObject"
      },
      "relationships": {
        "model": {
          "data": {
            "id": "course:77341",
            "type": "learningObject"
          }
        }
      }
    },
    {
      "id": "course:77341",
      "type": "learningObject",
      "attributes": {
        "loType": "course",
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Cloud Security Fundamentals"
          }
        ]
      }
    }
  ]
}
```

Corresponda primeiro o vínculo da medalha e, em seguida, seu `relationships.model.data`. Um modelo `learningObject` pode seguir relações de OA como `instances` ou `skills`. Um modelo `skillLevel` segue `skill` ou `badge`. `modelType` é uma dica de atributo, não um segmento de inclusão e não um substituto para o tipo exato do vínculo. Não aplique uma ramificação de nível de habilidade a cada medalha obtida.

### Vínculo ausente e caminhos inválidos

- Nenhuma chave `included` em uma chamada limpa é normal. O vínculo ausente não é, por si só, prova de que o objeto relacionado não existe.
- Se houver vínculo, mas o objeto relacionado não estiver disponível, mantenha-o não resolvido, em vez de inventar atributos.
- Use nomes de relações, não contêineres JSON: `instances.loResources` é um caminho; `data.relationships.instances` e `included.instances` não são.
- `localizedMetadata`, `catalogs`, `questions` e campos escalares comuns são atributos, não relacionamentos a serem adicionados para inclusão.
- Um caminho válido não substitui permissões de conta, ciclo de vida, visibilidade de módulo adaptável ou configuração ausente. Uma coleção relacionada não é uma promessa de exportação completa ilimitada.
- Altere os caminhos de inclusão em uma nova solicitação de primeira página e, em seguida, mantenha-os inalterados para continuação. Mantenha o corpo correto ao enviar uma consulta POST.
- Use as etapas relevantes para `MODEL_PATH_DOESNT_EXIST`, `TOO_LONG_MODEL_PATH`, `BAD_REQUEST` e `PAGE_LIMIT_OVER_MAX` na Seção 39.

## Campos e relacionamentos do recurso identificadores

### Obter IDs antes de chamar outro ponto de extremidade

Todos os identificadores de amostra são fictícios. Use as IDs retornadas na conta cujo token está fazendo a solicitação. Trate-os como strings, preserve-os exatamente e codifique valores de caminho/consulta. Não divida, concatene ou altere um prefixo para fabricar a ID de outro recurso.

| Identificador Ou Entrada | Ponto de Extremidade de Descoberta | Como Usá-Lo |
| --- | --- | --- |
| ID do OA público | `GET /learningObjects?filter.loTypes=course,learningProgram,certification,jobAid` | Leia os dados[].id; selecione o attribute.loType pretendido. As IDs pai/filho também podem vir de sub-LOs ou vinculação de pré-requisito de LOs. |
| ID da certificação raiz | `Learner GET /learningObjects/{certificationId}` | Leia data.attributes.rootCertificationId e transmita a ID pública exata para applyCertification. Não inferir a raiz a partir do número de versão mais recente. |
| ID da instância | `GET /learningObjects/{id}?include=instances` | Resolva data.relationship.instance.data[] com base no tipo incluído learningObjectInstance. Verifique a programação e o estado pretendidos. |
| ID da inscrição | `Learner GET /enrollments; Admin GET /users/{id}/enrollments` | Ler dados[].id. Defina filter.loTypes deliberadamente; o padrão é course. Um relacionamento de inscrição principal do LO não é cada inscrição múltipla. Para as inscrições adicionais de um aluno, envie `includeMultiInstanceEnrollments=true` na lista de alunos ou mantenha a ID retornada quando a inscrição for criada. |
| ID do usuário de destino | `GET /user for self; authorized Admin GET /users for another learner` | Use as IDs de usuário retornadas, não emails ou nomes para exibição. Um caminho selecionado pelo administrador não altera o proprietário do token. |
| ID do módulo/recurso do LO | `LO detail with include=instances.loResources` | Siga o vínculo loResources da instância selecionada; use a ID learningObjectResource e não a ID de recurso. |
| ID do recurso de conteúdo | `LO detail with include=instances.loResources.resources` | Resolva a relação dos recursos do módulo com o recurso. Um recurso localizado ou de entrega é diferente de seu módulo. |
| ID de nível de recurso | `Learner GET /enrollments/{id}?include=loResourceGrades` | Leia a ligação learningObjectResourceGrade. Siga o loResource para identificar seu módulo em vez de dividir a ID de nível. |
| ID da medalha configurada | `LO detail with include=instances.badge; or skills.skillLevel.badge` | Resolver medalha de tipo. Esta é uma definição, não um prêmio ganho. |
| ID da medalha obtida | `Enrollment detail with include=learnerBadge; or the supported userBadges endpoints` | Resolva o tipo userBadge. Sua relação de modelo pode ter como destino learningObject ou skillLevel. |
| IDs de habilidade e nível de habilidade | `GET /skills; GET /skills/{id}?include=levels; or LO detail include=skills.skillLevel.skill` | Use IDs de habilidade para APIs de habilidade. Para filter.skillName, use o nome; para filter.skill.level, use o valor de nível configurado, não uma ID composta de nível de habilidade. |
| ID do catálogo | `GET /catalogs in the matching authorized role` | Use IDs de catálogo retornados em filter.catalogIds; a listagem de uma ID não adiciona compartilhamento de catálogo. |
| Identificador de autor interno/externo | `Learner LO detail authorDetails and the authors relationship` | Use authorId com seu authorType para um filtro de autor de consulta. Um identificador de autor externo não é automaticamente uma ID de usuário. |
| ID do grupo de anúncios | `Learner GET /users/{userId}/userGroups?filter.announcedGroupsOnly=true` | Use um grupo disponível para o aluno para filtragem de comunicado, não um grupo de administradores arbitrário. |
| Identificador de valor Catalog-label | `Learner GET /data/filters?type=catalogLabel` | Use os identificadores de valor de rótulo retornados nos filtros de rótulo avançados; o rótulo não é uma ID de catálogo. |
| Valor do filtro de localização estruturada | `Learner GET /data/filters?type=structuredLocations` | Use o valor da hierarquia de país, país\|estado ou país\|estado\|cidade retornado; ele não é um nome de sala de aula ou número inventado. |
| Valor do filtro de cidade, marca e nome de habilidade | `Learner GET /data with filter.cityName, filter.tagName or filter.skillName` | Usar strings configuradas exatas. Esses filtros usam nomes, não IDs de objetos. |
| Critérios de recomendação | `Learner GET /recommendationProducts and GET /recommendationRoles` | Use os nomes/níveis de critérios configurados para os objetos de consulta. |
| ID da pergunta de feedback | `GET /learningObjects/{loId}/instances/{loInstanceId}/l1Feedback` | Leia data.attributes.questions[].questionId e as configurações de tipo, intervalo/texto correspondentes. |
| ID da sala | `LO detail with include=instances.loResources.resources.room` | Leia o vínculo de sala de recursos onde retornado; não construa um ponto de extremidade de sala pluralizando o tipo de recurso. |

### Tipos de OA público

| attributes.loType | Termo do produto | Exemplo de ID do LO |
| --- | --- | --- |
| curso | Curso | `course:77341` |
| learningProgram | Programa de aprendizado/Caminho de aprendizado | `learningProgram:9102` |
| certificação | Certificação | `certification:2201` |
| jobAid | Ajuda de tarefa | `jobAid:8801` |

Cada linha acima usa o tipo de recurso JSON `learningObject`. Uma instância, inscrição, recurso de LO e recurso de conteúdo mantêm suas próprias IDs e tipos retornados. Os exemplos abaixo não estabelecem um formato de geração de ID.

### Ler campos no contexto

- Um atributo de resposta não é um campo de solicitação gravável. Use as regras de gravação e amostra de corpo separada do ponto final.
- `duration` e `creditDuration` são campos distintos; as unidades de duração de crédito seguem a terminologia configurada da conta. Não rotule novamente cada duração, pois o tempo da sessão ao vivo decorreu.
- `enrollment` em um OA é um contexto de aluno, não uma lista de administradores. Use os pontos de extremidade de inscrição para o aluno e a instância desejados.
- `products` e `roles` são atributos de recomendação mais antigos; use as relações `recommendationProducts` e `recommendationRoles` para novas expansões.
- Uma relação omitida, vazia ou nula precisa de manipulação diferente de uma ligação cujo objeto incluído não está disponível. Siga as instruções na Seção 5.
- URLs de inicialização/download/prova podem ter autorização ou expiração. Não as publique ou suponha que elas permaneçam válidas permanentemente.

### Referência do campo de resposta

### `learningObject`

Os campos abaixo descrevem os modelos de resposta, não a permissão para gravá-los. Um tipo de recurso, estado de inscrição, configuração de conta ou relacionamento disponível pode determinar quais valores são retornados. A presença de um modelo na referência não torna cada operação disponível para essa função.

**Lendo as marcas e prefixos na coluna Significado.** `[enforced]` marca um campo que a API deixa de fora da resposta, a menos que você o solicite com o parâmetro de consulta `enforcedFields`, por exemplo `enforcedFields[learningObject]=catalogLabels` (uma lista separada por vírgulas de nomes de campos para um tipo de recurso). Se um campo marcado for retornado sem ser solicitado, trate-o como opcional. `[DEPRECATED]` marca um campo mantido para compatibilidade; use a substituição nomeada nas observações. Um `name::` à esquerda nomeia o recurso ou o tipo de objeto de um valor relacionado ou aninhado; por exemplo, `user::` significa um recurso `user`.

| Atributo | Tipo de JSON | Contexto do Modelo Publicado | Significado |
| --- | --- | --- | --- |
| `adaptiveConfigs` | Matriz de objetos | Administrador | [enforced] adaptiveConfig:: lista simples de regras adaptativas por-(módulo, grupo de usuários) para o curso. Cada entrada vincula um loResource a um grupo de usuários com um sinalizador obrigatório. Somente administrador. |
| `analysisLaunchUrl` | cadeia de caracteres | Aluno | Somente ajuda de tarefa e somente quando loSubType é AI_COACH: o URL de reinicialização da LTI para exibir uma análise de orientação de IA gerada anteriormente ou uma sequência de caracteres vazia, se ainda não houver nenhuma |
| `authorDetails` | Matriz de objetos | Aluno | autor:: Detalhes dos autores do objeto de aprendizado |
| `authorNames` | Matriz de cadeia de caracteres | Aluno/Administrador | Nomes de autor do objeto de aprendizado. Inclui autores legados também |
| `bannerUrl` | cadeia de caracteres | Aluno/Administrador | URL do banner do objeto de aprendizado |
| `catalogLabels` | Matriz de objetos | Aluno/Administrador | [imposto] catalogLabel: rótulos de catálogo associados ao Objeto de aprendizado fornecido |
| `catalogs` | Matriz de cadeia de caracteres | Aluno/Administrador | Atributo de associação de catálogo. Não é uma relação chamada catalogs e não é um caminho de inclusão. |
| `completionDateSameAsApprovalDate` | booleano | Aluno/Administrador | Data de conclusão do objeto de aprendizado |
| `creditDuration` | BigDecimal | Aluno | Duração de crédito do objeto de aprendizado. Um valor numérico bruto cuja unidade é definida pela nomenclatura da conta. |
| `dateCreated` | cadeia de caracteres | Aluno/Administrador | Data de criação do objeto de aprendizado. A data está no formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `datePublished` | cadeia de caracteres | Aluno/Administrador | Data de publicação do objeto de aprendizado. A data está no formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `dateUpdated` | cadeia de caracteres | Aluno/Administrador | Data de modificação do objeto de aprendizado. A data está no formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `downloadable` | booleano | Aluno/Administrador | Se o objeto de aprendizado pode ser baixado. |
| `duration` | número inteiro | Aluno | Duração do objeto de aprendizado em segundos. Atualmente, esse campo representa a duração total de todos os módulos em ritmo individualizado no curso. |
| `effectiveModifiedDate` | cadeia de caracteres | Aluno/Administrador | Última data em que o objeto de aprendizado foi modificado. |
| `effectivenessData` | cadeia de caracteres | Aluno/Administrador | [Aplicar] dados de eficácia do objeto de aprendizado |
| `effectivenessIndex` | número inteiro | Aluno/Administrador | Índice de eficácia de um objeto de aprendizado |
| `enrollmentType` | cadeia de caracteres | Aluno/Administrador | Tipo de inscrição de um objeto de aprendizado. Inscrição Automática, Nomeado pelo Gerente, Aprovação do Gerente e Inscrição Automática |
| `extensionOverrides` | Matriz de objetos | Aluno/Administrador | [enforced] nativeExtension: substituições de extensão no LO |
| `externalSkillNames` | Matriz de cadeia de caracteres | Aluno/Administrador | Nomes de habilidades externas associados a um objeto de aprendizado |
| `gracePeriod` | número inteiro | Aluno/Administrador | Período de carência de uma certificação |
| `gradebookAllModules` | booleano | Aluno/Administrador | Se o catálogo de notas se aplica a todos os módulos do curso |
| `gradebookEnabled` | booleano | Aluno/Administrador | Se o catálogo de notas está ativado para o curso |
| `gradebookPassingScore` | número inteiro | Aluno/Administrador | Pontuação de aprovação configurada para o catálogo de notas do curso |
| `gradebookVisibleLearner` | booleano | Aluno/Administrador | Se o livro de notas está visível para os alunos do curso |
| `hasOptionalLoResources` | booleano | Aluno/Administrador | Se o loResource do LO fornecido tem módulos opcionais presentes |
| `hasPreview` | booleano | Aluno/Administrador | Se o objeto de aprendizado contém o módulo de visualização |
| `imageUrl` | cadeia de caracteres | Aluno/Administrador | URL de miniatura do objeto de aprendizado |
| `instanceSwitchEnabled` | booleano | Aluno (somente cursos) | Se o curso permite que o aluno alterne para outra instância. A referência da API lista o campo para ambas as funções, mas as respostas do administrador não o incluem |
| `isAdaptive` | booleano | Aluno/Administrador | Se o OA é adaptativo |
| `isAlternateComplete` | booleano | Aluno | Se o OA foi preenchido alternadamente por outro OA |
| `isBookmarked` | booleano | Aluno/Administrador | Se o objeto de aprendizado está marcado. |
| `isEnhancedLP` | booleano | Aluno/Administrador | Se o plano de aprendizado é um objeto de aprendizado aprimorado |
| `isExternal` | booleano | Aluno/Administrador | Se o objeto de aprendizado é interno ou externo |
| `isMqaEnabled` | booleano | Aluno/Administrador | Se várias tentativas de questionário estão habilitadas |
| `isPrerequisiteEnforced` | booleano | Aluno/Administrador | Se a ordem dos objetos de aprendizado de pré-requisito é imposta ou não em um objeto de aprendizado? |
| `isSubLoOrderEnforced` | booleano | Aluno/Administrador | A ordem dos objetos de aprendizado secundários é imposta ou não em um objeto de aprendizado? |
| `loFormat` | cadeia de caracteres | Aluno/Administrador | Tipo de entrega do OA, por exemplo, ONLINE/BLENDED/F2F/ACTIVITY/VC |
| `loResourceCompletionCount` | número inteiro | Aluno/Administrador | Número mínimo de loResources a ser consumido para concluir o curso |
| `loSubType` | cadeia de caracteres | Aluno/Administrador | Tipo do objeto de aprendizado, como ONLINE, F2F, MESCLADO, VC ou baseado em ATIVIDADE |
| `loType` | cadeia de caracteres | Aluno/Administrador | Tipo do objeto de aprendizado, como curso, programa de aprendizado, certificação, ajuda de tarefa |
| `localizedMetadata` | Matriz de objetos | Aluno/Administrador | Objetos de metadados localizados. Leia o código do idioma desejado e seu nome/descrição; não considere que o índice de matriz zero seja o idioma desejado. |
| `moduleResetEnabled` | booleano | Aluno/Administrador | Habilitar redefinição de progresso de módulo para esta conta |
| `modulesMandatory` | booleano | Aluno/Administrador | módulos obrigatórios para uma certificação |
| `multienrollmentEnabled` | booleano | Aluno (somente cursos) | Se o curso permite mais de uma instância de inscrição para o aluno. A referência da API lista o campo para ambas as funções, mas as respostas do administrador não o incluem |
| `prequisiteConstraints` | Matriz de objetos | Aluno/Administrador | Restrições de pré-requisitos. O prequisiteConstraints de ortografia é a chave JSON pública. |
| `price` | número | Aluno/Administrador | Preço dos objetos de aprendizado |
| `products` | Matriz de objetos | Aluno/Administrador | [OBSOLETO] [imposto] recommendationProduto: produtos de recomendação para o OA |
| `rating` | objeto | Aluno/Administrador | classificação: classificação de um objeto de aprendizado |
| `recurVersion` | número inteiro | Aluno/Administrador | Versão recorrente de uma certificação |
| `recurred` | booleano | Aluno/Administrador | Se uma certificação foi recorrente |
| `recurringMonths` | número inteiro | Aluno/Administrador | Meses recorrentes de uma certificação |
| `retireOn` | cadeia de caracteres | Aluno/Administrador | Data em que o objeto de aprendizado foi desativado. A data está no formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `roles` | Matriz de objetos | Aluno/Administrador | [DEPRECATED] [enforced] recommendationRole: funções de recomendação para o OA |
| `rootCertificationId` | cadeia de caracteres | Aluno/Administrador | ID de certificação raiz pública para uma cadeia de certificação; use o resultado dos detalhes do aluno para a applyCertification. |
| `sections` | Matriz de objetos | Aluno/Administrador | [seções ] aplicadas: seções na LP |
| `showAggregatedResources` | booleano | Aluno/Administrador | Mostrar recursos constituintes do curso agregados no nível do Caminho de Aprendizado |
| `state` | cadeia de caracteres | Aluno/Administrador | Estado atual do objeto de aprendizado. Os valores possíveis são Publicado e Expirado |
| `tags` | Matriz de cadeia de caracteres | Aluno/Administrador | Tags associadas a um objeto de aprendizado |
| `unenrollmentAllowed` | booleano | Aluno/Administrador | Se o aluno tem permissão para cancelar a inscrição |
| `uniqueId` | cadeia de caracteres | Aluno/Administrador | ID exclusiva atribuída a um learningObject por autor/administrador |
| `whoShouldTake` | Matriz de cadeia de caracteres | Aluno/Administrador | Descrição de quem o OA é aplicável. No momento, isso está limitado apenas ao curso |

| Relacionamento | Contexto do Modelo Publicado | Destino E Significado |
| --- | --- | --- |
| `alternateCompletions` | Aluno | learningObject: LOs pelos quais este LO foi concluído de forma alternativa. Retorna somente o último OA. |
| `authors` | Aluno/Administrador | usuário: autores do objeto de aprendizado |
| `enrollment` | Aluno | learningObjectInstanceEnrollment: ID de inscrição principal deste objeto de aprendizado para o usuário. |
| `instances` | Aluno/Administrador | [enforced] learningObjectInstance: instâncias associadas a um objeto de aprendizado |
| `prerequisiteLOs` | Aluno/Administrador | [learningObject] imposto: pré-requisitos de um objeto de aprendizado |
| `recommendationProducts` | Aluno/Administrador | recommendationProduct: produtos de recomendação para o LO |
| `recommendationRoles` | Aluno/Administrador | recommendationRole: produtos de recomendação para o LO |
| `skills` | Aluno/Administrador | learningObjectSkill: habilidades associadas a um objeto de aprendizado. Para o programa de aprendizado e certificação, ele fornecerá todas as habilidades subLo. |
| `subLOs` | Aluno/Administrador | [learningObject ] imposto: objetos de sub-aprendizado contidos neste objeto de aprendizado. |
| `supplementaryLOs` | Aluno/Administrador | [enforced] learningObject: conteúdo de ajuda de trabalho suplementar para de um objeto de aprendizado |
| `supplementaryResources` | Aluno/Administrador | Recurso [imposto]: conteúdo suplementar para de um objeto de aprendizado |

### `learningObjectInstance`

Os campos abaixo descrevem os modelos de resposta, não a permissão para gravá-los. Um tipo de recurso, estado de inscrição, configuração de conta ou relacionamento disponível pode determinar quais valores são retornados. A presença de um modelo na referência não torna cada operação disponível para essa função.

| Atributo | Tipo de JSON | Contexto do Modelo Publicado | Significado |
| --- | --- | --- | --- |
| `completionDeadline` | cadeia de caracteres | Aluno/Administrador | Data de conclusão da instância do objeto de aprendizado. A data está no formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ. Para instâncias de certificação, será o número de dias para concluir a partir da data de inscrição. |
| `dateCreated` | cadeia de caracteres | Aluno/Administrador | Data de criação da instância do objeto de aprendizado. A data está no formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `enabledL1FeedbackForEachCourse` | booleano | Aluno/Administrador | Se o L1Feedback está ativado para cada curso do programa de aprendizado sujeito às configurações aplicadas no nível do curso |
| `enrollmentDeadline` | cadeia de caracteres | Aluno/Administrador | Data do prazo de inscrição da instância do objeto de aprendizado. A data está no formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ. |
| `gamificationEnabled` | booleano | Aluno/Administrador | Se a gamificação está ativada na instância do objeto de aprendizado |
| `isAET` | booleano | Aluno | É instância AET |
| `isDefault` | booleano | Aluno/Administrador | É a instância do objeto de aprendizado padrão? |
| `isFlexible` | booleano | Aluno/Administrador | Indica se o aluno pode escolher entre as instâncias de sub-registro disponíveis |
| `locale` | cadeia de caracteres | Aluno/Administrador | Localidade associada à instância |
| `localizedMetadata` | Matriz de objetos | Aluno/Administrador | Objetos de metadados localizados. Leia o código do idioma desejado e seu nome/descrição; não considere que o índice de matriz zero seja o idioma desejado. |
| `seatLimit` | número inteiro | Aluno/Administrador | Licença máxima alocada para o learningObject especificado. |
| `startDate` | cadeia de caracteres | Aluno/Administrador | Data de início da instância do objeto de aprendizado. A data está no formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ. |
| `state` | cadeia de caracteres | Aluno/Administrador | Estado atual da instância do objeto de aprendizado. Os valores possíveis são Ativo e Retirado |
| `timeZoneCode` | cadeia de caracteres | Aluno | Código de fuso horário da instância do objeto de aprendizado |
| `type` | cadeia de caracteres | Aluno/Administrador | type |
| `unenrollmentDeadline` | cadeia de caracteres | Aluno/Administrador | Data do prazo de cancelamento da inscrição da instância do objeto de aprendizado. A data está no formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ. |
| `validity` | cadeia de caracteres | Aluno/Administrador | Período de validade do objeto de aprendizado. Se não estiver presente, a validade é permanente. Terá o formato: número seguido da duração. Por ex:- 8d (significa 8 dias) ou 12m (significa 12 meses) ou 1y (significa 1 ano) etc |

| Relacionamento | Contexto do Modelo Publicado | Destino E Significado |
| --- | --- | --- |
| `badge` | Aluno/Administrador | medalha: medalha associada à instância do objeto de aprendizado |
| `enrollment` | Aluno | [imposto] learningObjectInstanceEnrollment:: ID de inscrição desta instância de objeto de aprendizado para o usuário. Atualmente, esse campo só estará disponível para cursos. |
| `l1FeedbackInfo` | Aluno/Administrador | feedbackInfo: Informações do feedback L1 |
| `learningObject` | Aluno/Administrador | learningObject: objeto de aprendizado associado à instância do objeto de aprendizado |
| `loResources` | Aluno/Administrador | learningObjectResource: recursos do objeto de aprendizado associados à instância do objeto de aprendizado |
| `subLoInstances` | Aluno/Administrador | learningObjectInstance: instâncias de objeto de subaprendizado associadas a esta instância de objeto de aprendizado |

### `learningObjectInstanceEnrollment`

Os campos abaixo descrevem os modelos de resposta, não a permissão para gravá-los. Um tipo de recurso, estado de inscrição, configuração de conta ou relacionamento disponível pode determinar quais valores são retornados. A presença de um modelo na referência não torna cada operação disponível para essa função.

| Atributo | Tipo de JSON | Contexto do Modelo Publicado | Significado |
| --- | --- | --- | --- |
| `completionDeadline` | cadeia de caracteres | Aluno/Administrador | Data do prazo de conclusão da inscrição do objeto de aprendizado |
| `dateCompleted` | cadeia de caracteres | Aluno/Administrador | Data na qual a inscrição no objeto de aprendizado foi concluída. A data está no formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `dateEnrolled` | cadeia de caracteres | Aluno/Administrador | Data de inscrição do objeto de aprendizado. A data está no formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `dateStarted` | cadeia de caracteres | Aluno/Administrador | Data de início da inscrição no objeto de aprendizado. A data está no formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `enrollmentSource` | cadeia de caracteres | Aluno/Administrador | Origem da inscrição no objeto de aprendizado. Os valores possíveis são SELF_ENROLL, ADMIN_ENROLL, MGR_ENROLL, MGR_APPROVAL, AUTO_ENROLL e LMS_MIGRATION |
| `hasPassed` | booleano | Aluno/Administrador | [imposto] se a inscrição do objeto de aprendizado foi aprovada |
| `lastAccessDate` | cadeia de caracteres | Aluno/Administrador | Data de término do acesso ao conteúdo. Não é a hora em que o aluno visitou o conteúdo pela última vez; o PATCH do curso do administrador atualiza esse campo. |
| `previousExpiryDate` | cadeia de caracteres | Aluno/Administrador | [imposta] data de expiração anterior da certificação |
| `previousState` | cadeia de caracteres | Aluno/Administrador | [imposto] estado de certificação anterior |
| `progressPercent` | número inteiro | Aluno/Administrador | [imposto] Porcentagem de progresso da inscrição no objeto de aprendizado |
| `purchasedPrice` | número | Aluno/Administrador | Preço comprado do objeto de aprendizado |
| `rating` | número | Aluno/Administrador | [Imposta] Classificação de um objeto de aprendizado fornecida pelo aluno |
| `score` | Número | Aluno/Administrador | Pontuação [aplicada] obtida nesta inscrição de objeto de aprendizado |
| `state` | cadeia de caracteres | Aluno/Administrador | Estado atual da inscrição do objeto de aprendizado. Os valores possíveis são STARTED, ENROLLED, WAITING, PENDING_APPROVAL, PENDING_ACCEPTANCE, COMPLETED, EXPIRED, REJECTED, EXPIRING |
| `url` | cadeia de caracteres | Aluno/Administrador | URL de prova de certificação externa. O envio da prova do aluno usa essa chave pública. |

| Relacionamento | Contexto do Modelo Publicado | Destino E Significado |
| --- | --- | --- |
| `learner` | Aluno/Administrador | usuário: ID do aluno da inscrição no objeto de aprendizado |
| `learnerBadge` | Aluno/Administrador | userBadge: medalha associada à inscrição no objeto de aprendizado |
| `learningObject` | Aluno/Administrador | learningObject: ID do objeto de aprendizado da inscrição no objeto de aprendizado |
| `loInstance` | Aluno/Administrador | learningObjectInstance: instância do objeto de aprendizado para inscrição de objeto de aprendizado |
| `loResourceGrades` | Aluno/Administrador | [imposto] learningObjectResourceGrade: IDs de Grade de Recurso do Objeto de Aprendizado válidas para este objeto de aprendizado. Estará disponível apenas para cursos. |

### `learningObjectResource`

Os campos abaixo descrevem os modelos de resposta, não a permissão para gravá-los. Um tipo de recurso, estado de inscrição, configuração de conta ou relacionamento disponível pode determinar quais valores são retornados. A presença de um modelo na referência não torna cada operação disponível para essa função.

| Atributo | Tipo de JSON | Contexto do Modelo Publicado | Significado |
| --- | --- | --- | --- |
| `analysisLaunchUrl` | cadeia de caracteres | Aluno | Somente ajuda de tarefa e somente quando loSubType é AI_COACH: o URL de reinicialização da LTI para exibir uma análise de orientação de IA gerada anteriormente ou uma sequência de caracteres vazia, se ainda não houver nenhuma |
| `checklistComment` | cadeia de caracteres | Aluno | Comentário do revisor na avaliação da lista de verificação |
| `checklistEvaluationStatus` | cadeia de caracteres | Aluno/Administrador | Status da avaliação da lista de verificação, viz. PENDENTE, APROVADO, COM FALHA |
| `creditDuration` | BigDecimal | Aluno/Administrador | Duração de crédito do módulo ou da sessão. Um valor numérico bruto cuja unidade é definida pela nomenclatura da conta. |
| `externalReporting` | booleano | Aluno/Administrador | Se verdadeiro, o módulo não deve enviar informações de relatório quando reproduzido no Prime |
| `hasContentDrivenAttemptTracking` | booleano | Aluno/Administrador | Se o recurso tem o rastreamento de tentativas orientado por conteúdo habilitado |
| `isChecklistMandatory` | booleano | Aluno/Administrador | Se o tipo de recurso for ACTIVITY e o SubType de recurso for CHECKLIST, o tipo de lista de verificação poderá ser obrigatório ou não obrigatório |
| `isExpiredSubmission` | booleano | Aluno | Se o envio estiver vencido |
| `launchMode` | cadeia de caracteres | Aluno/Administrador | Modo de início do módulo: EMBED inicia dentro do reprodutor; POPUP inicia em uma nova janela |
| `learnerAttemptInfo` | objeto | Aluno | learnerAttemptInfo:: Tenta informações do aluno no loResource fornecido |
| `loResourceType` | cadeia de caracteres | Aluno/Administrador | Tipo de recurso do objeto de aprendizado. Os valores possíveis são Conteúdo, Pré-trabalho, Pré-teste, Teste externo |
| `localizedMetadata` | Matriz de objetos | Aluno/Administrador | Objetos de metadados localizados. Leia o código do idioma desejado e seu nome/descrição; não considere que o índice de matriz zero seja o idioma desejado. |
| `mandatory` | booleano | Aluno | Se LOResource é obrigatório ou não |
| `multipleAttempt` | objeto | Aluno/Administrador | multipleAttempt: informações de várias tentativas do módulo |
| `multipleAttemptEnabled` | booleano | Aluno/Administrador | Se várias tentativas estão habilitadas no nível do módulo. |
| `previewEnabled` | booleano | Aluno/Administrador | Se é um módulo de visualização |
| `resourceSessionState` | cadeia de caracteres | Aluno | Apresentar somente quando o aluno estiver em WAITLIST para a sessão de recurso |
| `resourceSubType` | cadeia de caracteres | Aluno/Administrador | Tipo de atividade. Os valores possíveis são Nenhum, Envio |
| `resourceType` | cadeia de caracteres | Aluno/Administrador | Tipo de recurso. Os valores possíveis são ELEARNING, ACTIVITY, F2F, VC |
| `sessionRecordingInfo` | Matriz de objetos | Aluno/Administrador | sessionRecordingInfo: detalhes da gravação da sessão. |
| `showChecklistComment` | booleano | Aluno | Se o comentário do revisor está visível para o aluno |
| `showReviewerNameToLearner` | booleano | Aluno | Se o nome do revisor está visível para o aluno |
| `submissionDate` | cadeia de caracteres | Aluno/Administrador | Data de apresentação |
| `submissionEnabled` | booleano | Aluno/Administrador | Se o envio de arquivos para a atividade está habilitado ou não |
| `submissionState` | cadeia de caracteres | Aluno/Administrador | Estado do envio, viz. PENDING_SUBMISSION, PENDING_APPROVAL, APPROVED |
| `submissionUrl` | cadeia de caracteres | Aluno/Administrador | URL de envio de arquivo para o loResource de Atividade de resourceSubType SUBMISSION |
| `timeSlot` | objeto | Aluno/Administrador | timeSlot:: slot de tempo conflitante |
| `vcHostingSystem` | cadeia de caracteres | Aluno/Administrador | Sistema de hospedagem VC - Adobe Connect, BJ, conector etc |
| `version` | número inteiro | Aluno/Administrador | Versão do recurso do objeto de aprendizado |
| `weight` | número | Aluno/Administrador | Peso do recurso de OA como uma porcentagem (0-100) |

| Relacionamento | Contexto do Modelo Publicado | Destino E Significado |
| --- | --- | --- |
| `checklistReviewedBy` | Aluno | usuário:: Usuário que avaliou a lista de verificação |
| `learningObject` | Aluno/Administrador | learningObject: ID do objeto de aprendizado (Course/JobAid) do recurso do objeto de aprendizado |
| `loInstance` | Aluno/Administrador | learningObjectInstance: instância do objeto de aprendizado do recurso do objeto de aprendizado |
| `resources` | Aluno/Administrador | recurso:: recursos baseados em localidade para este módulo |

### `resource`

Os campos abaixo descrevem os modelos de resposta, não a permissão para gravá-los. Um tipo de recurso, estado de inscrição, configuração de conta ou relacionamento disponível pode determinar quais valores são retornados. A presença de um modelo na referência não torna cada operação disponível para essa função.

| Atributo | Tipo de JSON | Contexto do Modelo Publicado | Significado |
| --- | --- | --- | --- |
| `CCCriteria` | cadeia de caracteres | Aluno/Administrador | URL do conteúdo do recurso. É necessário usar um reprodutor incorporável para reproduzir isso. Para o F2F, será o local da sala de aula |
| `authorDesiredDuration` | número inteiro | Aluno/Administrador | Duração do objeto de aprendizado conforme definido pelo autor |
| `avatarUrls` | Matriz de cadeia de caracteres | Administrador | URL de avatar de instrutores |
| `captionData` | Matriz de cadeia de caracteres | Aluno/Administrador | Dados de legenda para recursos de VÍDEO, incluindo idioma, URLs e metadados |
| `captionSourceUrl` | cadeia de caracteres | Aluno/Administrador | Url de Origem da Legenda |
| `clearStateOnCmiExitNormal` | booleano | Aluno/Administrador | [imposto] Dados de estado de limpeza em cmi.exit=normal |
| `completionDeadline` | cadeia de caracteres | Aluno/Administrador | Prazo de conclusão dos recursos do tipo VC, F2F |
| `contentStructureInfoUrl` | cadeia de caracteres | Aluno/Administrador | URL de informações da Estrutura de Conteúdo para recursos CAPI |
| `contentType` | cadeia de caracteres | Aluno/Administrador | Tipo de conteúdo associado ao recurso. Os valores possíveis são AICC, CP, DOC, OFFLINE, PDF, PPT, PR, SCORM12, SCORM2004, TINCAN, VÍDEO, Sala de aula virtual, Atividade, Sala de aula, Adobe Connect |
| `contentZipSize` | número inteiro | Aluno/Administrador | Tamanho zip do conteúdo do recurso, se disponível |
| `contentZipUrl` | cadeia de caracteres | Aluno/Administrador | URL zip do conteúdo do recurso, se disponível |
| `dateCreated` | cadeia de caracteres | Aluno/Administrador | Data de criação do recurso. A data está no formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `dateStart` | cadeia de caracteres | Aluno/Administrador | Hora de início dos recursos do tipo VC, F2F |
| `desiredDuration` | número inteiro | Aluno/Administrador | Duração desejada do recurso |
| `downloadUrl` | cadeia de caracteres | Aluno/Administrador | URL de download para o conteúdo do recurso, se disponível |
| `extraData` | cadeia de caracteres | Aluno/Administrador | Quaisquer outros dados extras para reproduzir o recurso. |
| `hasQuiz` | booleano | Aluno/Administrador | Se o recurso tem ou não conteúdo do questionário? |
| `hasToc` | booleano | Aluno/Administrador | Se o recurso tem sumário ou não? |
| `inferPassOnComplete` | booleano | Aluno/Administrador | [imposto] Assume aprovação para recursos de scorm que não são do quiz com base no status de conclusão |
| `instructorNames` | Matriz de cadeia de caracteres | Aluno/Administrador | Nomes de professores para recursos VC e F2F |
| `isDefault` | booleano | Aluno/Administrador | Se o recurso é o padrão |
| `isExternalUrl` | booleano | Aluno/Administrador | Se o anexo for um URL externo |
| `launchUrl` | cadeia de caracteres | Aluno/Administrador | Url de lançamento associado ao módulo do LO |
| `locale` | cadeia de caracteres | Aluno/Administrador | Localidade do recurso |
| `location` | cadeia de caracteres | Aluno/Administrador | URL do conteúdo do recurso. É necessário usar um reprodutor incorporável para reproduzir isso. Para o F2F, será o local da sala de aula |
| `name` | cadeia de caracteres | Aluno/Administrador | Nome do recurso |
| `onlyQuiz` | booleano | Aluno/Administrador | Se o recurso tem somente conteúdo de questionário ou não? |
| `reportingInfo` | cadeia de caracteres | Aluno/Administrador | Informações de relatório para este recurso |
| `reportingType` | cadeia de caracteres | Aluno/Administrador | Tipo de relatório. Os valores possíveis são NONE, AICC, CAPI, SCORM12, SCORM2004, TINCAN |
| `roomLocation` | cadeia de caracteres | Aluno/Administrador | Informações do local da sala de aula virtual |
| `seatLimit` | número inteiro | Aluno/Administrador | Para o F2f, será o número de assentos na sala de aula |
| `timeZoneCode` | cadeia de caracteres | Aluno/Administrador | Código de fuso horário da sessão para recursos do tipo VC, F2F |
| `type` | cadeia de caracteres | Aluno/Administrador | type |

| Relacionamento | Contexto do Modelo Publicado | Destino E Significado |
| --- | --- | --- |
| `room` | Aluno/Administrador | sala: sala associada ao recurso |

### `learningObjectResourceGrade`

Os campos abaixo descrevem os modelos de resposta, não a permissão para gravá-los. Um tipo de recurso, estado de inscrição, configuração de conta ou relacionamento disponível pode determinar quais valores são retornados. A presença de um modelo na referência não torna cada operação disponível para essa função.

| Atributo | Tipo de JSON | Contexto do Modelo Publicado | Significado |
| --- | --- | --- | --- |
| `completed` | booleano | Aluno/Administrador | Nível concluído para o loResource |
| `dateCompleted` | cadeia de caracteres | Aluno/Administrador | Data em que a inscrição no recurso do objeto de aprendizado foi concluída. A data está no formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `dateStarted` | cadeia de caracteres | Aluno/Administrador | Data de início da inscrição no recurso do objeto de aprendizado. A data está no formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `dateSuccess` | cadeia de caracteres | Aluno/Administrador | Data de êxito da inscrição no recurso do objeto de aprendizado. A data está no formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `duration` | número | Aluno/Administrador | Tempo em segundos gasto neste recurso do objeto de aprendizado |
| `hasPassed` | booleano | Aluno/Administrador | Se a inscrição de recurso do objeto de aprendizado foi aprovada |
| `highestScore` | número | Aluno/Administrador | Pontuação mais alta obtida nesta inscrição de recurso do objeto de aprendizado |
| `maxScore` | número | Aluno/Administrador | Pontuação Máxima que pode ser obtida nesta inscrição de recurso do objeto de aprendizado |
| `progressPercent` | número inteiro | Aluno/Administrador | Porcentagem de progresso da inscrição no recurso do objeto de aprendizado |
| `score` | número | Aluno/Administrador | Pontuação obtida nesta inscrição de recurso do objeto de aprendizado |

| Relacionamento | Contexto do Modelo Publicado | Destino E Significado |
| --- | --- | --- |
| `loResource` | Aluno/Administrador | learningObjectResource: ID do recurso do objeto de aprendizado da inscrição no recurso do objeto de aprendizado |

### `feedbackInfo`

Os campos abaixo descrevem os modelos de resposta, não a permissão para gravá-los. Um tipo de recurso, estado de inscrição, configuração de conta ou relacionamento disponível pode determinar quais valores são retornados. A presença de um modelo na referência não torna cada operação disponível para essa função.

| Atributo | Tipo de JSON | Contexto do Modelo Publicado | Significado |
| --- | --- | --- | --- |
| `questions` | Matriz de objetos | Aluno/Administrador | feedbackPergunta:: Perguntas de feedback |
| `score` | número inteiro | Aluno/Administrador | Pontuação de feedback |
| `showAutomatically` | booleano | Aluno/Administrador | Mostrar comentários automaticamente após a conclusão |

Nenhuma expansão de relação está definida neste modelo de resposta.

### `feedbackQuestion`

Os campos abaixo descrevem os modelos de resposta, não a permissão para gravá-los. Um tipo de recurso, estado de inscrição, configuração de conta ou relacionamento disponível pode determinar quais valores são retornados. A presença de um modelo na referência não torna cada operação disponível para essa função.

| Atributo | Tipo de JSON | Contexto do Modelo Publicado | Significado |
| --- | --- | --- | --- |
| `answer` | cadeia de caracteres | Aluno/Administrador | Resposta para a pergunta de feedback |
| `localizedMetadata` | Matriz de objetos | Aluno/Administrador | Objetos de metadados localizados. Leia o código do idioma desejado e seu nome/descrição; não considere que o índice de matriz zero seja o idioma desejado. |
| `mandatory` | booleano | Aluno/Administrador | Esta pergunta é obrigatória? |
| `order` | número inteiro | Aluno/Administrador | A ordem da pergunta na lista inteira de perguntas de feedback |
| `questionId` | cadeia de caracteres | Aluno/Administrador | ID da pergunta de feedback |
| `questionType` | cadeia de caracteres | Aluno/Administrador | Tipo de pergunta da pergunta de feedback. Os valores possíveis são l1Qualitative, likeability, scaleTen |
| `rangeEnd` | número inteiro | Aluno/Administrador | Fim do intervalo para perguntas do tipo NPS (aplicável somente em novos fluxos de trabalho de formulário de feedback) |
| `rangeStart` | número inteiro | Aluno/Administrador | Início do intervalo para pergunta do tipo NPS (aplicável somente em novos fluxos de trabalho de formulário de feedback) |
| `textMaxLength` | número inteiro | Aluno/Administrador | Tamanho máximo de resposta permitido para perguntas qualitativas/de tipo de texto (aplicável somente em novos fluxos de trabalho de formulário de feedback) |

Nenhuma expansão de relação está definida neste modelo de resposta.

### `sessionConflict`

Os campos abaixo descrevem os modelos de resposta, não a permissão para gravá-los. Um tipo de recurso, estado de inscrição, configuração de conta ou relacionamento disponível pode determinar quais valores são retornados. A presença de um modelo na referência não torna cada operação disponível para essa função.

Este modelo não tem atributos comerciais em sua forma publicada; use seus relacionamentos.

| Relacionamento | Contexto do Modelo Publicado | Destino E Significado |
| --- | --- | --- |
| `course` | Aluno/Administrador | learningObject: curso da sessão conflitante |
| `courseInstance` | Aluno/Administrador | learningObjectInstance: instância de curso da sessão conflitante |
| `learningObjectResource` | Aluno/Administrador | learningObjectResource: recurso do LO da sessão conflitante |
| `rootLearningObject` | Aluno/Administrador | learningObject: objeto de aprendizado raiz de curso conflitante |
| `rootLearningObjectInstance` | Aluno/Administrador | learningObjectInstance: instância do objeto de aprendizado do recurso do objeto de aprendizado |

### `recommendation`

Os campos abaixo descrevem os modelos de resposta, não a permissão para gravá-los. Um tipo de recurso, estado de inscrição, configuração de conta ou relacionamento disponível pode determinar quais valores são retornados. A presença de um modelo na referência não torna cada operação disponível para essa função.

| Atributo | Tipo de JSON | Contexto do Modelo Publicado | Significado |
| --- | --- | --- | --- |
| `externalSkills` | objeto | Aluno/Administrador | Detalhes da habilidade externa pela qual o Objeto de aprendizado foi recomendado |
| `internalSkills` | objeto | Aluno/Administrador | Detalhes da habilidade interna devido à qual o Objeto de Aprendizado foi recomendado |
| `reason` | Matriz de cadeia de caracteres | Aluno/Administrador | Motivo da recomendação |
| `reasonModel` | Matriz de objetos | Aluno/Administrador | recommendationReasonModel:: motivo da recomendação |

| Relacionamento | Contexto do Modelo Publicado | Destino E Significado |
| --- | --- | --- |
| `learningObject` | Aluno/Administrador | learningObject: ID de objeto de aprendizado recomendado |

### `learningObjectPreview`

Os campos abaixo descrevem os modelos de resposta, não a permissão para gravá-los. Um tipo de recurso, estado de inscrição, configuração de conta ou relacionamento disponível pode determinar quais valores são retornados. A presença de um modelo na referência não torna cada operação disponível para essa função.

| Atributo | Tipo de JSON | Contexto do Modelo Publicado | Significado |
| --- | --- | --- | --- |
| `catalogLabels` | Matriz de objetos | Aluno/Administrador | [imposto] catalogLabel: rótulos de catálogo associados ao Objeto de aprendizado fornecido |
| `imageUrl` | cadeia de caracteres | Aluno/Administrador | URL de miniatura do objeto de aprendizado |
| `localizedMetadata` | Matriz de objetos | Aluno/Administrador | Objetos de metadados localizados. Leia o código do idioma desejado e seu nome/descrição; não considere que o índice de matriz zero seja o idioma desejado. |

Nenhuma expansão de relação está definida neste modelo de resposta.

### `loInstanceSummary`

Os campos abaixo descrevem os modelos de resposta, não a permissão para gravá-los. Um tipo de recurso, estado de inscrição, configuração de conta ou relacionamento disponível pode determinar quais valores são retornados. A presença de um modelo na referência não torna cada operação disponível para essa função.

| Atributo | Tipo de JSON | Contexto do Modelo Publicado | Significado |
| --- | --- | --- | --- |
| `asOf` | cadeia de caracteres | Aluno/Administrador | Carimbo de data/hora da resposta mais recente |
| `completionCount` | número inteiro | Aluno/Administrador | Contagem de alunos que já concluíram a instância learningObject fornecida |
| `enrollmentCount` | número inteiro | Aluno/Administrador | Contagem de inscrições na instância learningObject fornecida |
| `seatLimit` | número inteiro | Aluno/Administrador | Número máximo de licenças permitidas na instância learningObject fornecida |
| `waitlistCount` | número inteiro | Aluno/Administrador | Contagem de alunos na fila de espera de inscrição |
| `waitlistLimit` | número inteiro | Aluno/Administrador | Número máximo de listas de espera configuradas em uma instância do objeto de aprendizado |

Nenhuma expansão de relação está definida neste modelo de resposta.

## Ponto de Extremidade 1

**GET /learningObjects**

**Finalidade:** liste objetos de aprendizado.

### Disponibilidade e taxa

| Contexto | Disponibilidade e concessão OAuth | Taxa Publicada |
| --- | --- | --- |
| Aluno | `learner:read` | 70 rpm |
| Administrador | `admin:read` | 500 rph |

**Corpo da solicitação:** nenhum. Esta operação não tem corpo de solicitação JSON.

### Parâmetros

| Parâmetro | Localização | Tipo | Aluno | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `include` | Consulta | cadeia de caracteres | Opcional | Opcional | Caminhos de recursos relacionados. Use os caminhos específicos de função neste ponto de extremidade e na Seção 5. |
| `page[cursor]` | Consulta | cadeia de caracteres | Opcional | Opcional | Continuação retornada pelo pedido anterior. Omitir na primeira solicitação; manter função, filtros, classificação e inclusões inalteradas. |
| `page[limit]` | Consulta | número inteiro | Opcional; padrão `10` | Opcional; padrão `10` | Tamanho da página: padrão 10; máximo 10 com uma inclusão não vazia e 100 sem inclusão. Use 10 em exemplos. |
| `filter.loTypes` | Consulta | Cadeias de caracteres separadas por vírgula | Opcional; padrão `"course"`; permitido: `course`, `learningProgram`, `jobAid`, `certification` | Opcional; padrão `"course"`; permitido: `course`, `learningProgram`, `jobAid`, `certification` | Escolha o filtro com base no tipo de objeto de aprendizado. |
| `filter.catalogIds` | Consulta | Cadeias de caracteres separadas por vírgula | Opcional | Opcional | Mencione as IDs do catálogo para filtrar o resultado de |
| `filter.learnerState` | Consulta | Cadeias de caracteres separadas por vírgula | Opcional; permitido: `enrolled`, `completed`, `started`, `notenrolled` | Não publicado | Escolha o filtro com base no estado do aluno nas opções disponíveis. |
| `filter.bookmarks` | Consulta | booleano | Opcional | Opcional | Escolha se deseja filtrar com base em marcadores. Nenhum outro filtro ou campo será aplicável se você escolher essa opção, exceto page_limit, page_offset e includes. |
| `sort` | Consulta | cadeia de caracteres | Opcional; padrão `"name"`; permitido: `name`, `date`, `dateCreated`, `dateEnrolled`, `-name`, `-date`, `dueDate`, `-dateCreated`, `-dateEnrolled`, `effectiveness`, `rating`, `-rating`, `-recommendationScore` | Opcional; padrão `"name"`; permitido: `name`, `date`, `-name`, `-date`, `dueDate`, `effectiveness`, `rating`, `-rating` | Escolha o tipo de classificação a ser aplicado aos resultados. A classificação com base na pontuação de recomendação será aplicável somente a LOs habilitados para PRL |
| `filter.cityName` | Consulta | Cadeias de caracteres separadas por vírgula | Opcional | Não publicado | Mencione o nome exato da cidade para filtrar os resultados. |
| `filter.lo.locationId` | Consulta | Cadeias de caracteres separadas por vírgula | Opcional | Não publicado | Filtrar OAs por ID de local (localidade padrão da conta). Aceita um ou mais valores de caminho hierárquico: somente país, país\|estado ou país\|estado\|cidade. As IDs são retornadas por /data/filters?type=structureLocations. |
| `filter.announcedGroups` | Consulta | Cadeias de caracteres separadas por vírgula | Opcional | Não publicado | Mencione as IDs do grupo de anúncios para filtrar os resultados. |
| `filter.skillName` | Consulta | Cadeias de caracteres separadas por vírgula | Opcional | Não publicado | Mencione o nome exato da habilidade para filtrar os resultados. |
| `filter.skill.level` | Consulta | Cadeias de caracteres separadas por vírgula | Opcional | Não publicado | Mencione os níveis de habilidade exatos para filtrar os resultados. |
| `filter.tagName` | Consulta | Cadeias de caracteres separadas por vírgula | Opcional | Não publicado | Mencione o nome exato da tag para filtrar os resultados. |
| `language` | Consulta | Cadeias de caracteres separadas por vírgula | Opcional | Não publicado | Idiomas a serem considerados. Ex:- en, fr, ja etc |
| `ids` | Consulta | Cadeias de caracteres separadas por vírgula | Opcional | Opcional | No máximo 10 IDs públicas para este recurso. Pesquisa direta; não a combine com um exemplo de pesquisa filtrada ou dependa da paginação comum. |
| `filter.duration.range` | Consulta | Cadeias de caracteres separadas por vírgula | Opcional | Não publicado | Mencione intervalos de duração separados por vírgula. Por exemplo, “filter.duration.range=0-200,300-1200”. |
| `filter.priceRange` | Consulta | Cadeias de caracteres separadas por vírgula | Opcional | Não publicado | Mencione faixas de preços separadas por vírgula; por exemplo, “filter.priceRange=0-200,300-1200”. |
| `filter.price` | Consulta | cadeia de caracteres | Opcional; permitido: `free`, `paid` | Não publicado | Defina filter.price=paid para obter apenas objetos de aprendizado pagos. filter.price=gratuito para obter objetos de aprendizado gratuitos |
| `filter.loFormat` | Consulta | Cadeias de caracteres separadas por vírgula | Opcional; permitido: `Activity`, `Blended`, `Classroom`, `Self Paced`, `Virtual Classroom` | Não publicado | Mencione um ou mais tipos de entrega para aplicar como filtro |
| `filter.jobAidType` | Consulta | cadeia de caracteres | Opcional; permitido: `AI_COACH` | Não publicado | Filtrar objetos de aprendizado por tipo de ajuda de tarefa (aplicável somente ao filtrar ajudas de tarefa) |
| `filter.ignoreHigherOrderLOEnrollment` | Consulta | booleano | Opcional | Não publicado | Defina filter.ignoreHigherOrderLOEnrollment=true para listar cursos que fazem parte do OA de ordem superior e que o aluno está inscrito. O valor padrão é false, que indica que os cursos fazem parte do OA de ordem superior e em que o aluno não está inscrito, não serão listados |
| `filter.ignoreEnhancedLP` | Consulta | booleano | Opcional; padrão `true` | Opcional; padrão `true` | Defina filter.ignoreEnhancedLP=false para listar programas de aprendizado aprimorados. O valor padrão é true. |
| `sortLanguage` | Consulta | Cadeias de caracteres separadas por vírgula | Opcional | Opcional | A ordem na qual os resultados da pesquisa devem ser classificados por idioma. Usado com parâmetros de classificação como nome. Podem ser passados no máximo 4 valores |
| `filter.creationDate.range` | Consulta | Cadeias de caracteres separadas por vírgula | Opcional | Opcional | Filtro de intervalo de tempo CreationDate. Apenas um intervalo de tempo pode ser passado, Array [startTime, endTime], as horas de início e de término devem estar no formato ISO 8601 |
| `filter.excludeAdaptiveLps` | Consulta | booleano | Opcional | Opcional | Excluir LPs adaptáveis dos resultados da pesquisa |
| `filter.alternateCompleteLo.mode` | Consulta | cadeia de caracteres | Opcional; permitido: `union`, `intersection` | Opcional; permitido: `union`, `intersection` | Filtre objetos de aprendizado com base no status de conclusão alternativo. Valores permitidos: união (inclui OAs completos alternativos ao lado dos resultados normais), interseção (retorna apenas OAs completos alternativos) |
| `filter.alternateCompleteLo.exclude` | Consulta | cadeia de caracteres | Opcional; permitido: `completed` | Opcional; permitido: `completed` | Exclua os estados do aluno dos resultados de conclusão alternativos. Aplicável somente quando filter.alternateCompleteLo.mode está definido. Valores permitidos: concluído |

### Começar com uma lista limpa

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course&page[limit]=10&sort=name
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": [
    {
      "id": "course:77341",
      "type": "learningObject",
      "attributes": {
        "loType": "course",
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Cloud Security Fundamentals"
          }
        ]
      }
    }
  ]
}
```

Cada registro de `data[]` é um `learningObject`. Leia `attributes.localizedMetadata[].name` em vez de `attributes.name`. Uma página vazia bem-sucedida pode significar que não há conteúdo acessível correspondente. Inspecione a continuação antes de declarar a conclusão de uma digitalização.

### Filtros e classificação do aluno

- O tipo de objeto de aprendizado padrão é `course`, não todos os quatro tipos. Para incluir os Caminhos de Aprendizado, use o `learningProgram`; os programas aprimorados também precisam do `filter.ignoreEnhancedLP=false`.
- Obtenha IDs de catálogo de `GET /catalogs`; nomes de habilidade/tag/cidade do aluno `GET /data`; local estruturado e valores de rótulo do aluno `GET /data/filters`. A referência do identificador na Seção 6 distingue nomes, valores de hierarquia e IDs.
- `filter.bookmarks=true` seleciona os indicadores pessoais do chamador. Mantenha apenas a paginação e inclua controles; não combine-a com outros filtros.
- `ids` é uma pesquisa direta de no máximo 10 identificações de objeto de aprendizado conhecidas, não uma interseção com cada filtro de pesquisa. Preservar IDs devolvidas e não assumir a ordem de entrada.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course&filter.learnerState=enrolled,started,completed&sort=dueDate&page[limit]=10
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=learningProgram&filter.ignoreEnhancedLP=false&page[limit]=10&sort=name
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

`dueDate`, `dateEnrolled` e `-dateEnrolled` exigem um subconjunto explícito de estado do aluno de `enrolled`, `started` e `completed`. `dateCreated` e `-dateCreated` são rejeitados quando `jobAid` é solicitado. Use apenas tokens de classificação na tabela de parâmetros da função; `-dueDate` não está listado.

### Solicitações do administrador

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course,learningProgram,certification,jobAid&filter.ignoreEnhancedLP=false&page[limit]=10&sort=-date
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Use somente filtros de administrador efetivos para uma lista de administradores. Não confie nas opções `sortLanguage`, `filter.creationDate.range`, `filter.excludeAdaptiveLps` ou `filter.alternateCompleteLo` para restringir os resultados do administrador, mesmo que eles apareçam na referência. `dueDate` não fornece uma ordenação de data de vencimento de administrador e pode retornar um aviso de metadados com HTTP 200. Preferir `name`, `-name`, `date`, `-date` ou outra ordem com suporte aplicável.

Uma lista de administradores não é a exibição do aluno selecionado. Isso não adiciona o relacionamento de inscrição somente do aluno. Use o token do aluno correspondente para a descoberta do aluno ou os caminhos de inscrição do administrador para as atribuições de um aluno específico.

### Adicionar uma expansão com suporte

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course&page[limit]=10&sort=name&include=instances,skills.skillLevel.skill
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Resolva o vínculo `instances` e `skills` usando a Seção 5. Use os detalhes do OA, não esta lista, para expandir os módulos por meio de `instances.loResources.resources`.

### Erros e advertências

| Condição | HTTP E Diagnóstico | Solução de problemas ordenada |
| --- | --- | --- |
| Filtros de marcador incompatíveis | 400; INCORRECT_FIELD_VALUE | &#x200B;1. Desenvolvedor: remova catálogo, estado do aluno, habilidade, tag, idioma, IDs, preço, duração, entrega e outros filtros da chamada do marcador. 2. Desenvolvedor: inicie uma solicitação de marcador limpa somente com controles de paginação/inclusão. 3. Administrador/Autor: nenhuma alteração da interface corrige combinações de parâmetros incompatíveis. |
| Classificação por data de vencimento/inscrição sem os estados de aluno necessários | 400; INCORRECT_FIELD_VALUE | &#x200B;1. Desenvolvedor: adicione filter.learnerState=inscrito, iniciado, concluído ou escolha outra classificação permitida. 2. Desenvolvedor: reinicie a paginação depois de alterar a consulta. 3. Administrador/Autor: nenhuma alteração de interface é necessária para esta regra de formato. |
| Cidade desconhecida ou grupo de anúncios indisponível | 400; BAD_REQUEST | &#x200B;1. Desenvolvedor: obtenha valores de cidade por meio de /data e grupos de comunicado por meio da solicitação userGroups do aluno. 2. Administrador: verifique o grupo do aluno e o público do comunicado quando um grupo estiver ausente. 3. Autor: verifique o conteúdo pretendido somente depois que o valor do filtro e o público estiverem corretos. |
| Página ou lote de ID muito grande; inclusão inválida | 400; PAGE_LIMIT_OVER_MAX, BAD_REQUEST ou diagnóstico de caminho de modelo | &#x200B;1. Desenvolvedor: use o tamanho de página 10, no máximo 10 IDs e uma inclusão compatível. 2. Desenvolvedor: mova a expansão do módulo para os detalhes do OA. 3. Administrador de integração: marque concessões somente se a resposta indicar separadamente falha na autorização. |

Uma associação positiva, recomendação ou resultado de visibilidade não é prova de autoinscrição, um direito pago, vagas disponíveis, pré-requisitos atendidos ou permissão de inicialização. As configurações de publicação, compartilhamento e instância ainda são aplicáveis.

### Classificação e inclusão de paginação

- **Paginação:** cursor; omitir página[cursor] na primeira solicitação. Com ids, não depende da paginação de lista comum. Use as regras da Seção 5 separadas para o caminho do marcador.
- **Classificação:** valores e padrões específicos da função estão na tabela de parâmetros. Restrições de data/estado de inscrição acima se aplicam.
- **Incluir:** relacionamentos de OAs de suporte de Alunos e Administradores. Comece com instâncias, em seguida, skill.skillLevel.skill. Os caminhos de módulo que contêm loResources pertencem a solicitações de detalhes.

### Verificações de solicitação comuns

Para erros de autenticação ou permissão, use o [Access And Tokens](#error-access). Para IDs, parâmetros ou JSON malformados, use o [Formato de Solicitação](#error-format). Para um erro de inclusão ou paginação, use [Incluir e paginar](#error-include). Estas seções de solução de problemas identificam o desenvolvedor e as verificações aplicáveis de Administrador de integração, Administrador ou Autor. Não repita uma solicitação incorreta inalterada.

## Ponto de Extremidade 2

**GET /learningObjects/{id}**

**Finalidade:** recuperar um objeto de aprendizado.

### Disponibilidade e taxa

| Contexto | Disponibilidade e concessão OAuth | Taxa Publicada |
| --- | --- | --- |
| Aluno | `learner:read` | 15 rpm |
| Administrador | `admin:read` | 500 rph |

**Corpo da solicitação:** nenhum. Esta operação não tem corpo de solicitação JSON.

### Parâmetros

| Parâmetro | Localização | Tipo | Aluno | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `include` | Consulta | cadeia de caracteres | Opcional | Opcional | Caminhos de recursos relacionados. Use os caminhos específicos de função neste ponto de extremidade e na Seção 5. |
| `id` | Caminho | cadeia de caracteres | Obrigatório | Obrigatório | Mencione a ID do objeto de aprendizado para o qual os dados estão sendo solicitados, que está sujeita às permissões necessárias |

### Limpar chamadas do aluno e do administrador

Obtenha a ID do OA do resultado `GET /learningObjects` da função correspondente.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341",
    "type": "learningObject",
    "attributes": {
      "loType": "course",
      "localizedMetadata": [
        {
          "locale": "en-US",
          "name": "Cloud Security Fundamentals"
        }
      ]
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:77341_88001",
            "type": "learningObjectInstance"
          }
        ]
      },
      "skills": {
        "data": [
          {
            "id": "course:77341_4101",
            "type": "learningObjectSkill"
          }
        ]
      }
    }
  }
}
```

Essa resposta reduzida mostra vinculações, instâncias ou habilidades não totalmente expandidas. Uma solicitação do aluno está sujeita à visibilidade do aluno. O contexto administrativo não é a exibição pessoal de outro aluno.

### Expandir uma página detalhada

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341?include=instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341?include=instances.loResources.resources,skills.skillLevel.skill,enrollment
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341?include=instances.loResources.resources,skills.skillLevel.skill
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Use a travessia de ligação exata na Seção 5. O relacionamento `enrollment` somente do aluno é uma inscrição principal, não o histórico completo de inscrições em várias instâncias. A chamada do administrador o omite intencionalmente.

Para nomes e descrições, selecione a entrada desejada em `attributes.localizedMetadata`. Uma localidade ou um caminho de inclusão válido não cria traduções ausentes ou renuncia a permissões. `instances.badge` e `skills.skillLevel.badge` configurados são definições de emblema, não prova de prêmio.

### Erros e advertências

| Condição | HTTP E Diagnóstico | Solução de problemas ordenada |
| --- | --- | --- |
| Identificador LO nu, malformado ou do tipo errado | 400; BAD_REQUEST | &#x200B;1. Desenvolvedor: use a ID pública exata de GET /learningObjects, incluindo seu prefixo de tipo. 2. Desenvolvedor: codifique a ID como um valor de caminho e preserve a capitalização. 3. Administrador/autor: nenhuma configuração de interface corrige um identificador malformado. |
| OA desconhecido ou invisível no contexto do aluno | 400; OBJECT_DOESNT_EXIST | &#x200B;1. Desenvolvedor: redescubra o item usando o token do aluno pretendido e o host regional. 2. Administrador: verifique o conteúdo do catálogo, o estado ativado, o compartilhamento e a associação ao grupo de alunos. 3. Autor: confirme a publicação/ciclo de vida e as instâncias pretendidas. |
| Nome de inclusão incorreto ou profundidade excessiva | 400; MODEL_PATH_DOESNT_EXIST ou TOO_LONG_MODEL_PATH | &#x200B;1. Desenvolvedor: comece com include=instâncias, depois estenda uma relação de cada vez. 2. Desenvolvedor: remova atributos/nomes de contêiner e mantenha cada caminho pontilhado em sete segmentos. 3. Administrador/Autor: verifique a configuração do conteúdo somente quando um relacionamento válido não tiver dados relevantes. |

Não adicione `userId` para transformar essa solicitação em uma exibição de outro aluno. Trate qualquer URL de inicialização/download retornado como sigiloso e use-o somente em seu contexto autorizado.

### Classificação e inclusão de paginação

- **Paginação:** nenhuma; esta é uma leitura de recurso único.
- **Classificação:** nenhum parâmetro de classificação foi publicado; não adicione um.
- **Incluir:** ambas as funções oferecem suporte ao gráfico do OA publicado; a inscrição do aluno e outros campos com função limitada permanecem específicos da função. Limpar chamada, instâncias e, em seguida, instance.loResources.resources são mostrados acima.

### Verificações de solicitação comuns

Para erros de autenticação ou permissão, use o [Access And Tokens](#error-access). Para IDs, parâmetros ou JSON malformados, use o [Formato de Solicitação](#error-format). Para um erro de inclusão ou paginação, use [Incluir e paginar](#error-include). Estas seções de solução de problemas identificam o desenvolvedor e as verificações aplicáveis de Administrador de integração, Administrador ou Autor. Não repita uma solicitação incorreta inalterada.

## Ponto de Extremidade 3

**POST /learningObjects/query**

**Finalidade:** consulte os objetos de aprendizado.

### Disponibilidade e taxa

| Contexto | Disponibilidade e concessão OAuth | Taxa Publicada |
| --- | --- | --- |
| Aluno | `learner:read` | 70 rpm |
| Administrador | Não há suporte para esta operação | Não se aplica |

**Corpo da solicitação:** filtro simples opcional JSON. Amostras separadas acima mostram a forma compatível. O corpo não é uma inscrição ou um recurso de OA.

### Parâmetros

| Parâmetro | Localização | Tipo | Aluno | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `include` | Consulta | cadeia de caracteres | Opcional | Não publicado | Caminhos de recursos relacionados. Use os caminhos específicos de função neste ponto de extremidade e na Seção 5. |
| `page[cursor]` | Consulta | cadeia de caracteres | Opcional | Não publicado | Continuação retornada pelo pedido anterior. Omitir na primeira solicitação; manter função, filtros, classificação e inclusões inalteradas. |
| `page[limit]` | Consulta | número inteiro | Opcional; padrão `10` | Não publicado | Tamanho da página: padrão 10; máximo 10 com uma inclusão não vazia e 100 sem inclusão. Use 10 em exemplos. |
| `sort` | Consulta | cadeia de caracteres | Opcional; padrão `"name"`; permitido: `name`, `date`, `dateCreated`, `dateEnrolled`, `-name`, `-date`, `dueDate`, `-dateCreated`, `-dateEnrolled`, `effectiveness`, `rating`, `-rating`, `-recommendationScore` | Não publicado | Escolha o tipo de classificação a ser aplicado aos resultados. A classificação com base na pontuação de recomendação será aplicável somente a LOs habilitados para PRL |
| `body` | Corpo | objeto JSON | Opcional | Não publicado | Corpo JSON descrito separadamente abaixo. Uma lista de campos de resposta não é uma lista de permissões de gravação. |

### Campos de corpo

Esse POST lê os dados; ele não cria um LO. O corpo é um **objeto JSON simples** com teclas pontilhadas literais. Coloque `include`, `page[cursor]`, `page[limit]` e `sort` na URL. Não use um wrapper JSON:API ou um campo de corpo `pageLimit` para controlar a solicitação.

| Chave de Corpo | Tipo de JSON | Significado E Origem De Entrada |
| --- | --- | --- |
| `filter.loTypes` | Matriz de cadeias de caracteres | curso, learningProgram, certificação, jobAid; curso padrão. |
| `filter.catalogIds` | Matriz de cadeias de caracteres | IDs de catálogo de GET /catalogs no contexto do aluno. |
| `filter.learnerState` | Matriz de cadeias de caracteres | inscrito, iniciado, concluído, não inscrito. |
| `filter.bookmarks` | Booleano | verdadeiro seleciona marcadores pessoais; não combinar com outros filtros. |
| `filter.cityName` | Matriz de cadeias de caracteres | Valores de cidade exatos dos dados/GET do aluno. |
| `filter.lo.locationId` | Matriz de cadeias de caracteres | Valores de hierarquia de /data/filters?type=StructuredLocations. |
| `filter.announcedGroups` | Matriz de cadeias de caracteres | IDs do grupo de comunicados do aluno disponíveis. |
| `filter.skillName` | Matriz de cadeias de caracteres | Nomes de habilidades configurados, não IDs de habilidades. |
| `filter.skill.level` | Matriz de cadeias de caracteres | Valores de nível configurados, como 2, não IDs de nível de habilidade compostas. |
| `filter.tagName` | Matriz de cadeias de caracteres | Nomes de tag configurados exatos. |
| `language` | Matriz de cadeias de caracteres | Pesquisar idiomas como en e fr; não traduz conteúdo. |
| `ids` | Matriz de cadeias de caracteres | No máximo 10 IDs de LO públicos; pesquisa direta em vez de uma interseção de pesquisa. |
| `filter.duration.range` | Matriz de cadeias de caracteres | Intervalos numéricos, como 0-200 e 300-1200. |
| `filter.priceRange` | Matriz de cadeias de caracteres | Faixas de preços numéricas. Mantenha esta ortografia de chave exata. |
| `filter.price` | String | pago ou a título gratuito. |
| `filter.loFormat` | Matriz de cadeias de caracteres | Atividade, Mesclado, Sala de aula, Ritmo individualizado, Sala de aula virtual. |
| `filter.jobAidType` | String | AI_COACH, para consultas de ajuda de tarefa. |
| `filter.ignoreHigherOrderLOEnrollment` | Booleano | Controla a inclusão de cursos constituintes na pesquisa do aluno; não uma concessão de acesso. |
| `filter.ignoreEnhancedLP` | Booleano | O padrão é true; false para incluir programas de aprendizado aprimorados. |
| `filter.excludeAdaptiveLps` | Booleano | Exclua programas de aprendizado adaptáveis da pesquisa do aluno. |
| `filter.excludeIgnoredRecommendations` | Booleano | Exclua os LOs recomendados ignorados pelo aluno. |
| `filter.creationDate.range` | Matriz de duas cadeias de caracteres de carimbo de data/hora | Um intervalo inicial/final ISO-8601 para o tempo de criação. |
| `sortLanguage` | Matriz de cadeias de caracteres | No máximo quatro valores de ordenação de idioma. |
| `filter.alternateCompleteLo.mode` | String | união ou interseção. |
| `filter.alternateCompleteLo.exclude` | String | concluído; requer modo. |
| `filter.authors` | Matriz de objetos | authorId e authorType; Interno ou Externo, não misturado em uma solicitação. |
| `filter.recommendationProducts` | Matriz de objetos | Nome e níveis de produto configurados. |
| `filter.recommendationRoles` | Matriz de objetos | Nome e níveis de função configurados. |
| `filter.advanced.catalogLabel` | Matriz de matrizes | Identificadores de valor de rótulo; OU dentro de cada linha e E entre linhas. |
| `filter.advanced.tagName` | Matriz de matrizes | Cadeias de caracteres de tag exatas; OU dentro de cada linha e E entre linhas. |
| `filter.availability` | Matriz de cadeias de caracteres | seatAvailable e/ou waitlistAvailable; no máximo dois valores. |
| `filter.session.range` | Matriz de cadeias de caracteres | Intervalos de carimbo de data/hora no formulário startTime_endTime; fim após o início, início não no passado, extensão máxima de 365 dias. |

As restrições de classificação/filtro da lista de GET do aluno são aplicadas. Expressões avançadas de tag/label permitem no máximo 10 linhas AND externas e 20 alternativas OR por linha. Por exemplo, duas linhas significam que ambas as condições devem corresponder; os valores dentro de uma linha são alternativas. Use strings de tag reais ou IDs de valor de rótulo de catálogo da conta de destino.

### Preparar uma consulta somente leitura

**Permissão:** `learner:read`. **Pré-requisitos:** um aluno registrado, acesso apropriado ao catálogo e conteúdo publicado. O primeiro corpo abaixo não precisa de uma ID de conta de exemplo; quaisquer dados retornados ainda dependem do acesso desse aluno.

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/query?page[limit]=10&sort=name
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Amostra do corpo da solicitação (JSON)**

```json
{
  "filter.loTypes": [
    "course"
  ]
}
```

**Resposta ilustrativa**

```json
{
  "data": [
    {
      "id": "course:77341",
      "type": "learningObject",
      "attributes": {
        "loType": "course",
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Cloud Security Fundamentals"
          }
        ]
      }
    }
  ]
}
```

**Confirme:** leia os tipos e IDs de objeto de aprendizado retornados, inspecione a continuação e abra um registro selecionado usando `GET /learningObjects/{id}`. Um resultado vazio é um resultado válido para nenhum conteúdo acessível correspondente.

### Adicionar um filtro de catálogo e inclui

Substitua `123` por uma ID de catálogo retornada pelo aluno `GET /catalogs`. Mantenha o mesmo contexto de aluno.

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/query?page[limit]=10&sort=name&include=instances,skills.skillLevel.skill
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Amostra do corpo da solicitação (JSON)**

```json
{
  "filter.loTypes": [
    "course",
    "learningProgram"
  ],
  "filter.catalogIds": [
    "123"
  ],
  "filter.ignoreEnhancedLP": false
}
```

Resolva `data[].relationships.instances` e `skills` usando a Seção 5. Não adicione `ids` a um exemplo destinado a demonstrar filtros de pesquisa combinados, pois as IDs selecionam um caminho de pesquisa diferente. Para obter detalhes sobre módulo/conteúdo, siga um LO ID retornado com `GET /learningObjects/{id}`.

### Notas de entrada

- Os controles de URL têm precedência sobre os controles de corpo; use o URL consistentemente mesmo ao continuar uma consulta POST.
- Os filtros de autor aceitam objetos, não uma lista de strings. Obtenha IDs/tipos de autor dos metadados do autor do OA do aluno. Não combine tipos de autor internos e externos em um filtro.
- Os valores de cidade/local/rótulo são configurados da Seção 6. `filter.cityName=["true"]` não é um exemplo de cidade significativo.
- A disponibilidade descreve os resultados disponíveis; ela não reserva uma vaga. Os filtros de sessão não substituem a visibilidade ou a política de registro.
- Este não é um ponto de extremidade de pesquisa de texto livre. Não invente um `q` ou objeto de consulta aninhado.

### Erros e advertências

| Condição | HTTP E Diagnóstico | Solução de problemas ordenada |
| --- | --- | --- |
| Invólucro de corpo ou tipo de campo incorreto | 400 ou um filtro não aplicado; não depende da rejeição | &#x200B;1. Desenvolvedor: envie um objeto plano com teclas pontilhadas literais e matrizes/booleanos JSON reais. 2. Desenvolvedor: coloque controles de paginação/inclusão/classificação no URL e confirme os tipos de LO retornados e o contexto do catálogo. 3. Administrador/Autor: nenhuma alteração da interface do usuário repara um corpo com formato incorreto. |
| Tipos mistos de autor | 400; INCORRECT_FILTER | &#x200B;1. Desenvolvedor: envie somente objetos de autor internos ou externos em uma consulta. 2. Desenvolvedor: use identificadores e tipos retornados para os metadados do autor do OA. 3. Autor/administrador: confirme o conteúdo de autoria pretendido se um filtro de autor válido não tiver correspondências. |
| Expressão avançada de rótulo/tag inválida | 400; diagnóstico de entrada/filtro | &#x200B;1. Desenvolvedor: mantenha no máximo 10 linhas AND e 20 valores OR por linha e use sequências/IDs válidas. 2. Administrador: verifique as etiquetas de catálogo configuradas e seu uso. 3. Autor: confirme as tags/rótulos aplicados ao conteúdo publicado. |
| Cidade, disponibilidade ou intervalo inválido | 400; BAD_REQUEST ou INCORRECT_FIELD_VALUE | &#x200B;1. Desenvolvedor: obtenha valores configurados de cidade/local; use apenas os valores de disponibilidade permitidos e limites de faixa válidos. 2. Administrador/Autor: confirme a configuração da instância/sessão e do local relevantes. 3. Desenvolvedor: inicie uma nova consulta após corrigir o filtro. |

### Classificação e inclusão de paginação

- **Paginação:** cursor. Omita-o primeiro; repita o POST com o mesmo corpo e outros controles ao continuar. Um próximo URL não é uma substituição para o corpo do POST.
- **Classificação:** valores de classificação do OA do aluno do Ponto de Extremidade 1; passe a classificação na URL. Para classificações por data de vencimento/inscrição, defina o subconjunto do estado do aluno necessário no corpo.
- **Incluir:** somente aluno. Inicie sem incluir, adicione instâncias e, em seguida, skill.skillLevel.skill. Não use caminhos loResources nesta consulta.

### Verificações de solicitação comuns

Para erros de autenticação ou permissão, use o [Access And Tokens](#error-access). Para IDs, parâmetros ou JSON malformados, use o [Formato de Solicitação](#error-format). Para um erro de inclusão ou paginação, use [Incluir e paginar](#error-include). Estas seções de solução de problemas identificam o desenvolvedor e as verificações aplicáveis de Administrador de integração, Administrador ou Autor. Não repita uma solicitação incorreta inalterada.

## Ponto de Extremidade 4

**GET /learningObjects/isMemberOfVisibleCatalogs**

**Finalidade:** verifique a associação ao catálogo visível.

### Disponibilidade e taxa

| Contexto | Disponibilidade e concessão OAuth | Taxa Publicada |
| --- | --- | --- |
| Aluno | `learner:read` | 15 rpm |
| Administrador | Não há suporte para esta operação | Não se aplica |

**Corpo da solicitação:** nenhum. Esta operação não tem corpo de solicitação JSON.

### Parâmetros

| Parâmetro | Localização | Tipo | Aluno | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `ids` | Consulta | Cadeias de caracteres separadas por vírgula | Obrigatório | Não publicado | IDs de curso separadas por vírgula não vazias necessárias; máximo de 10 valores enviados, incluindo duplicatas. |

### Solicitação

Obter IDs de curso de `GET /learningObjects?filter.loTypes=course`. Envie uma lista separada por vírgulas, não uma matriz JSON no URL.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/isMemberOfVisibleCatalogs?ids=course:77341,course:77342
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Resposta

```json
{
  "course:77341": true,
  "course:77342": false
}
```

Cada ID exclusivo de curso bem formado solicitado é uma chave. `true` indica a associação em um catálogo visível para o aluno, incluindo a rota do catálogo padrão da conta. `false` abrange a não associação, um curso ausente ou um curso fora da conta; não é prova de que um curso não existe globalmente. Duplica o recolhimento na saída, mas o limite de ID enviado ainda conta os valores enviados.

Esta não é uma verificação completa de permissão de OA ou de qualificação da inscrição. Um resultado positivo não estabelece publicação, vagas disponíveis, prazo em aberto, pré-requisitos, autoinscrição ou um direito pago.

### Erros e verificações

| Condição | HTTP E Diagnóstico | Solução de problemas ordenada |
| --- | --- | --- |
| IDs ausentes/vazias ou sintaxe de consulta incorreta | 400; Falta Parâmetro ou BAD_REQUEST | &#x200B;1. Desenvolvedor: forneça IDs não vazias como IDs públicas separadas por vírgula, sem colchetes, aspas ou vírgulas duplicadas. 2. Desenvolvedor: use as IDs retornadas pela lista de cursos do aluno. 3. Administrador/Autor: nenhuma alteração da interface corrige falhas de entrada ou falhas de entrada. |
| Tipo de objeto de aprendizado não relacionado a curso | 400; BAD_REQUEST | &#x200B;1. Desenvolvedor: remova IDs de programa de aprendizado, certificação e ajuda de tarefa desta chamada somente do curso. 2. Desenvolvedor: use os fluxos de trabalho de detalhes do OA compatíveis. 3. Administrador: verifique o compartilhamento do catálogo apenas para uma identidade válida do curso. |
| Mais de 10 IDs enviadas | 400; BAD_REQUEST | &#x200B;1. Desenvolvedor: divida as solicitações em lotes de no máximo 10 valores enviados, incluindo duplicatas. 2. Desenvolvedor: preserve cada solicitação falha como um erro; não crie um mapa falso bem-sucedido. 3. Administrador de integração: nenhuma concessão adicional aumenta este limite de lote. |

Para obter um resultado falso válido que você precisa investigar, o **Administrador** verifica os Catálogos > Conteúdo, estado habilitado, compartilhamento e o grupo do aluno de teste. O **Autor** verifica a publicação e as instâncias separadamente; a associação por si só não responde a essas perguntas.

### Classificação e inclusão de paginação

- **Paginação:** nenhuma; limite de lote 10.
- **Classificação:** nenhum parâmetro de classificação foi publicado; não adicione um.
- **Incluir:** não publicado para nenhuma das funções; a resposta é um mapa booleano direto. A função de administrador não é compatível.

### Verificações de solicitação comuns

Para erros de autenticação ou permissão, use o [Access And Tokens](#error-access). Para IDs, parâmetros ou JSON malformados, use o [Formato de Solicitação](#error-format). Para um erro de inclusão ou paginação, use [Incluir e paginar](#error-include). Estas seções de solução de problemas identificam o desenvolvedor e as verificações aplicáveis de Administrador de integração, Administrador ou Autor. Não repita uma solicitação incorreta inalterada.

## Ponto de Extremidade 5

**GET /learningObjects/{id}/relatedLOs**

**Finalidade:** recuperar aprendizado relacionado.

### Disponibilidade e taxa

| Contexto | Disponibilidade e concessão OAuth | Taxa Publicada |
| --- | --- | --- |
| Aluno | `learner:read` | 15 rpm |
| Administrador | Não há suporte para esta operação | Não se aplica |

**Corpo da solicitação:** nenhum. Esta operação não tem corpo de solicitação JSON.

### Parâmetros

| Parâmetro | Localização | Tipo | Aluno | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `include` | Consulta | cadeia de caracteres | Opcional | Não publicado | Caminhos de recursos relacionados. Use os caminhos específicos de função neste ponto de extremidade e na Seção 5. |
| `limit` | Consulta | número inteiro | Opcional; padrão `5` | Não publicado | Este é o limite máximo do número de RelatedLOs que serão retornados |
| `id` | Caminho | cadeia de caracteres | Obrigatório | Não publicado | Mencione a ID do objeto de aprendizado para o qual os dados estão sendo solicitados, que está sujeita às permissões necessárias |
| `type` | Consulta | cadeia de caracteres | Opcional; padrão `"recommendations"`; permitido: `recommendations`, `learningPrograms`, `sourceAlternateLOs` | Não publicado | O tipo de OAs relacionados a serem buscados. A recomendação retornará os OAs recomendados, enquanto os Programas de aprendizado retornarão os Programas de aprendizado relacionados |

### Recuperar aprendizado relacionado

Use uma ID do OA na lista/detalhe do OA do aluno. Para `sourceAlternateLOs`, o destino deve ser um curso ou um Programa de Aprendizado.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/relatedLOs?type=recommendations&limit=5
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": [
    {
      "id": "course:77342",
      "type": "learningObject",
      "attributes": {
        "loType": "course",
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Secure Cloud Operations"
          }
        ]
      }
    }
  ],
  "meta": {
    "count": 1
  }
}
```

### Modos de relacionamento

| type | Significado | Distinção importante |
| --- | --- | --- |
| recomendações | Aprendizado relacionado recomendado; padrão | Os dados de recomendação e a visibilidade do aluno determinam os candidatos |
| learningPrograms | Programas de aprendizado relacionados | Não é sinônimo de classificação de recomendação |
| sourceAlternateLOs | Alternativas visíveis que podem completar o objeto de aprendizado | Somente alvos do curso/programa de aprendizado; configuração, não o histórico concluído do aluno |

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/relatedLOs?type=learningPrograms&limit=5
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/relatedLOs?type=sourceAlternateLOs&limit=5
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/relatedLOs?type=recommendations&limit=5&include=instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Adicione `instances.badge` para definições de medalha configuradas quando necessário. Siga o OA e as IDs de instância retornados; um item relacionado não se torna uma inscrição. `meta.count` pode exceder o número retornado após a aplicação do limite, e zero candidatos visíveis podem retornar uma lista vazia bem-sucedida.

### Erros e verificações

| Condição | HTTP E Diagnóstico | Solução de problemas ordenada |
| --- | --- | --- |
| ID de origem inválida ou valor de tipo sem suporte | 400; BAD_REQUEST ou FIELD_TYPE_INCORRECT | &#x200B;1. Desenvolvedor: redescubra o objeto de aprendizado de origem e escolha um dos valores de tipo publicados. 2. Administrador: confirme o acesso ao catálogo do aluno/público-alvo. 3. Autor: confirme a publicação e a configuração de pai/filho ou aprendizado alternativo pretendida. |
| Destino de certificação ou ajuda de tarefa para alternativas de origem | 400; BAD_REQUEST | &#x200B;1. Desenvolvedor: use um curso ou destino do Programa de aprendizado para sourceAlternateLOs. 2. Autor/administrador: confirme se um relacionamento de conclusão alternativa foi configurado para esse destino. 3. Desenvolvedor: não inferir a conclusão alternativa de uma lista de recomendações vazia ou não relacionada. |
| Não há resultados | 200; lista de dados vazia | &#x200B;1. Desenvolvedor: confirme o aluno e o modo solicitado e diferencie uma lista vazia de um erro. 2. Administrador: confirme as recomendações relevantes e o compartilhamento de catálogo. 3. Autor: confirme o conteúdo relacionado ou alternativo publicado. Não amplie o acesso para preencher uma lista opcional. |

Usar um `limit` positivo. Resultados do limite dos modos Recommendations e programa relacionado em 10. As alternativas de origem consideram no máximo 50 candidatos visíveis; nenhum dos modos fornece uma exportação de cursor.

### Classificação e inclusão de paginação

- **Paginação:** Limite superior a N, padrão 5. Nenhuma continuação de cursor/deslocamento é publicada; meta.count não é prova de uma sequência de páginas.
- **Classificação:** nenhum parâmetro de classificação; use a ordem retornada específica do modo.
- **Incluir:** somente aluno. Comece com instâncias, em seguida, instance.badge; use os detalhes do LO para necessidades de conteúdo mais detalhadas.

### Verificações de solicitação comuns

Para erros de autenticação ou permissão, use o [Access And Tokens](#error-access). Para IDs, parâmetros ou JSON malformados, use o [Formato de Solicitação](#error-format). Para um erro de inclusão ou paginação, use [Incluir e paginar](#error-include). Estas seções de solução de problemas identificam o desenvolvedor e as verificações aplicáveis de Administrador de integração, Administrador ou Autor. Não repita uma solicitação incorreta inalterada.

## Ponto de Extremidade 6

**GET /learningObjects/{loId}/appliedCertification**

**Finalidade:** resolva uma certificação aplicável.

### Disponibilidade e taxa

| Contexto | Disponibilidade e concessão OAuth | Taxa Publicada |
| --- | --- | --- |
| Aluno | `learner:read` | 70 rpm |
| Administrador | Não há suporte para esta operação | Não se aplica |

**Corpo da solicitação:** nenhum. Esta operação não tem corpo de solicitação JSON.

### Parâmetros

| Parâmetro | Localização | Tipo | Aluno | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `include` | Consulta | cadeia de caracteres | Opcional | Não publicado | Caminhos de recursos relacionados. Use os caminhos específicos de função neste ponto de extremidade e na Seção 5. |
| `loId` | Caminho | cadeia de caracteres | Obrigatório | Não publicado | ID de OA pública de GET /learningObjects. Consulte os tipos e pré-requisitos do LO suportados abaixo. |

### Escolher a ID raiz

1. Recupere a certificação usando o ponto de extremidade de detalhes do OA do aluno.
2. Ler `data.attributes.rootCertificationId`. Use a ID de certificação pública que retornou inalterada.
3. Chame o ponto de extremidade de resolução com o mesmo contexto do aluno. Não substitua uma ID de instância/inscrição ou considere que a versão mais recente seja a raiz.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/certification:2201/applicableCertification
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "certification:2202",
    "type": "learningObject",
    "attributes": {
      "loType": "certification",
      "rootCertificationId": "certification:2201",
      "recurVersion": 2,
      "localizedMetadata": [
        {
          "locale": "en-US",
          "name": "Cloud Security Certification"
        }
      ]
    }
  }
}
```

O exemplo mostra a raiz de entrada e uma versão resolvida diferente. A inscrição não recorrente do aluno na cadeia é considerada primeiro, na ordem da versão de recorrência. Caso contrário, a versão de certificação não-recorrente e não-excluída mais recente será selecionada. O OA selecionado ainda deve passar a visibilidade do aluno; esta não é uma promessa incondicional de retornar a versão publicada mais recente ou uma versão visível mais antiga.

### Expandir a certificação resolvida

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/certification:2201/applicableCertification?include=instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/certification:2201/applicableCertification?include=subLOs.instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

A resposta primária `data.id` é a ID de certificação resolvida. Use seu vínculo `instances` para uma operação de instância subsequente e `subLOs` para identificar cursos constituintes. Não continue usando a ID raiz como se ela identificasse a instância da versão retornada.

### Erros e verificações

| Condição | HTTP E Diagnóstico | Solução de problemas ordenada |
| --- | --- | --- |
| ID malformada, tipo incorreto ou certificação não raiz | 400; BAD_REQUEST ou diagnóstico de entrada | &#x200B;1. Desenvolvedor: obtenha o rootCertificationId dos detalhes de certificação do aluno e preserve o prefixo de certificação. 2. Desenvolvedor: não aprove em um curso, instância ou ID de inscrição. 3. Administrador: confirme a cadeia de certificação pretendida se a raiz/versão retornada não for a esperada. |
| Nenhuma certificação aplicável ou visível | 400; OBJECT_DOESNT_EXIST | &#x200B;1. Desenvolvedor: verifique o aluno e a conta conectados e redescubra a certificação usando esse aluno. 2. Administrador: confirme o compartilhamento do catálogo e a configuração da certificação/versão. 3. Autor/administrador: confirme o ciclo de vida e o conteúdo disponível; não use a identidade do administrador como uma substituição do aluno. |

### Classificação e inclusão de paginação

- **Paginação:** nenhuma; um objeto de aprendizado aplicável foi resolvido.
- **Classificação:** nenhum parâmetro de classificação foi publicado; não adicione um.
- **Incluir:** somente aluno. Comece com instâncias; subLOs.instâncias podem identificar o aprendizado constituinte. Leia data.id como a versão resolvida, não a raiz de entrada.

### Verificações de solicitação comuns

Para erros de autenticação ou permissão, use o [Access And Tokens](#error-access). Para IDs, parâmetros ou JSON malformados, use o [Formato de Solicitação](#error-format). Para um erro de inclusão ou paginação, use [Incluir e paginar](#error-include). Estas seções de solução de problemas identificam o desenvolvedor e as verificações aplicáveis de Administrador de integração, Administrador ou Autor. Não repita uma solicitação incorreta inalterada.

## Ponto de Extremidade 7

**GET /learningObjects/{loId}/instâncias/{loInstanceId}**

**Finalidade:** recuperar uma instância.

### Disponibilidade e taxa

| Contexto | Disponibilidade e concessão OAuth | Taxa Publicada |
| --- | --- | --- |
| Aluno | `learner:read` | 15 rpm |
| Administrador | `admin:read` | Nenhuma taxa por operação publicada |

**Corpo da solicitação:** nenhum. Esta operação não tem corpo de solicitação JSON.

### Parâmetros

| Parâmetro | Localização | Tipo | Aluno | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `include` | Consulta | cadeia de caracteres | Opcional | Opcional | Caminhos de recursos relacionados. Use os caminhos específicos de função neste ponto de extremidade e na Seção 5. |
| `loId` | Caminho | cadeia de caracteres | Obrigatório | Obrigatório | ID de OA pública de GET /learningObjects. Consulte os tipos e pré-requisitos do LO suportados abaixo. |
| `loInstanceId` | Caminho | cadeia de caracteres | Obrigatório | Obrigatório | ID da instância do detalhe do OA com include=instâncias. Selecione uma instância do mesmo OA. |

### Selecionar uma instância do OA

Obtenha `loId` e `loInstanceId` por meio de `GET /learningObjects/{id}?include=instances`. Use a ID de instância retornada completa em vez de uma ID de inscrição ou um número de agendamento adivinhado.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341_88001",
    "type": "learningObjectInstance",
    "attributes": {
      "isDefault": true,
      "localizedMetadata": [
        {
          "locale": "en-US",
          "name": "Default Instance"
        }
      ]
    },
    "relationships": {
      "loResources": {
        "data": [
          {
            "id": "course:77341_88001_99001_0",
            "type": "learningObjectResource"
          }
        ]
      }
    }
  }
}
```

Essa resposta de instância reduzida vincula aos seus módulos, mas não os expande. A Inspect criou datas/prazos, configurações de estações e relacionamentos disponíveis antes de oferecer uma opção de inscrição. Uma definição de instância não é uma inscrição de aluno ou uma reserva de licença em tempo real.

### Expandir módulos

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001?include=loResources
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001?include=loResources.resources
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Resolva `data.relationships.loResources.data[]` para `learningObjectResource`, depois a relação `resources` de cada módulo com `resource`. Para buscar uma medalha configurada, use `include=badge`. Para a inscrição do aluno onde disponível, use a relação `enrollment` do modelo do aluno; não é uma relação de administrador. O modelo de instância descreve o vínculo de inscrição dos cursos; não assuma que cada tipo de OA tenha o mesmo vínculo.

### Erros e verificações

| Condição | HTTP E Diagnóstico | Solução de problemas ordenada |
| --- | --- | --- |
| Par de OA/instância malformado ou incompatível | 400; BAD_REQUEST | &#x200B;1. Desenvolvedor: pegue ambas as IDs da mesma resposta de detalhe do LO e codifique-as inalteradas. 2. Desenvolvedor: não substitua uma ID de inscrição de usuário como loInstanceId. 3. Administrador/Autor: confirme a instância selecionada no LO pretendido quando uma ID antiga foi mantida. |
| O aluno não pode ver o OA | 400; OBJECT_DOESNT_EXIST | &#x200B;1. Desenvolvedor: teste a descoberta usando o aluno e a conta desejados. 2. Administrador: confirme o conteúdo/compartilhamento do catálogo e a associação ao grupo. 3. Autor: confirme o estado publicado/do ciclo de vida e as instâncias pretendidas. |
| Dados de detalhes vazios ou parciais | A resposta bem-sucedida pode não ter um recurso de instância utilizável | &#x200B;1. Desenvolvedor: inspecione dados e diagnóstico e redescubra as instâncias atuais. 2. Administrador/Autor: verifique se a instância foi desativada, substituída ou removida e selecione a instância disponível pretendida. 3. Desenvolvedor: não trate apenas o HTTP 200 como evidência de que uma instância pode ser inscrita ou iniciada. |

### Classificação e inclusão de paginação

- **Paginação:** nenhuma; instância única.
- **Classificação:** nenhum parâmetro de classificação foi publicado; não adicione um.
- **Incluir:** ambas as funções dão suporte a relações de instância aplicáveis. Limpar chamada, loResources e loResources.resources são exibidos. A inscrição do aluno permanece como somente do aluno.

### Verificações de solicitação comuns

Para erros de autenticação ou permissão, use o [Access And Tokens](#error-access). Para IDs, parâmetros ou JSON malformados, use o [Formato de Solicitação](#error-format). Para um erro de inclusão ou paginação, use [Incluir e paginar](#error-include). Estas seções de solução de problemas identificam o desenvolvedor e as verificações aplicáveis de Administrador de integração, Administrador ou Autor. Não repita uma solicitação incorreta inalterada.

## Ponto de Extremidade 8

**GET /learningObjects/{loId}/instâncias/{loInstanceId}/conflictSessions**

**Finalidade:** recuperar sessões conflitantes.

### Disponibilidade e taxa

| Contexto | Disponibilidade e concessão OAuth | Taxa Publicada |
| --- | --- | --- |
| Aluno | `learner:read` | 15 rpm |
| Administrador | Não há suporte para esta operação | Não se aplica |

**Corpo da solicitação:** nenhum. Esta operação não tem corpo de solicitação JSON.

### Parâmetros

| Parâmetro | Localização | Tipo | Aluno | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `include` | Consulta | cadeia de caracteres | Opcional | Não publicado | Caminhos de recursos relacionados. Use os caminhos específicos de função neste ponto de extremidade e na Seção 5. |
| `page[offset]` | Consulta | número inteiro | Opcional; padrão `0` | Não publicado | Posição inicial não negativa; padrão 0. Esta operação usa a paginação de deslocamento, não um cursor. |
| `page[limit]` | Consulta | número inteiro | Opcional; padrão `10` | Não publicado | Tamanho da página: usar 1 a 10, inclusive quando a inclusão estiver ausente. |
| `loId` | Caminho | cadeia de caracteres | Obrigatório | Não publicado | ID de OA pública de GET /learningObjects. Consulte os tipos e pré-requisitos do LO suportados abaixo. |
| `loInstanceId` | Caminho | cadeia de caracteres | Obrigatório | Não publicado | ID da instância do detalhe do OA com include=instâncias. Selecione uma instância do mesmo OA. |

### Localizar sessões sobrepostas

Use o LO e os IDs de instância selecionados no detalhe do LO. Esta é uma verificação de contexto do aluno; ela não reserva um lugar nem inscreve o aluno.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/conflictingSessions?page[offset]=0&page[limit]=10
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": [
    {
      "id": "example-conflict-id",
      "type": "sessionConflict",
      "relationships": {
        "course": {
          "data": {
            "id": "course:77342",
            "type": "learningObject"
          }
        },
        "courseInstance": {
          "data": {
            "id": "course:77342_88003",
            "type": "learningObjectInstance"
          }
        },
        "learningObjectResource": {
          "data": {
            "id": "course:77342_88003_99002_0",
            "type": "learningObjectResource"
          }
        },
        "rootLearningObject": {
          "data": {
            "id": "learningProgram:9102",
            "type": "learningObject"
          }
        },
        "rootLearningObjectInstance": {
          "data": {
            "id": "learningProgram:9102_91021",
            "type": "learningObjectInstance"
          }
        }
      }
    }
  ]
}
```

Leia os relacionamentos do conflito em vez de esperar o título do curso ou o tempo da sessão como atributos raiz. `course` identifica o curso conflitante; `rootLearningObject` pode identificar o Programa de Aprendizado que o contém ou outro OA raiz. Mantenha a vinculação específica da instância e do módulo ao exibir o conflito.

### Expandir detalhes do conflito

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/conflictingSessions?page[offset]=0&page[limit]=10&include=learningObjectResource
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/conflictingSessions?page[offset]=0&page[limit]=10&include=learningObjectResource.resources,course,courseInstance
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Resolva os recursos de conteúdo/entrega do módulo para informações de sessão aplicáveis. Uma lista vazia bem-sucedida significa que nenhum conflito retornado para esse contexto de solicitação; não é prova de vagas disponíveis, um direito pago ou qualificação de inscrição. Os dados de conflito podem ser alterados à medida que os agendamentos e as inscrições mudam.

### Erros e verificações

| Condição | HTTP E Diagnóstico | Solução de problemas ordenada |
| --- | --- | --- |
| OA/par de instâncias inválido ou destino de ajuda de tarefa | 400; BAD_REQUEST | &#x200B;1. Desenvolvedor: use uma instância do mesmo OA e não envie um destino de ajuda de tarefa. 2. Administrador/Autor: inspecione a instância do curso/programa pretendido e o mapeamento da sessão. 3. Desenvolvedor: repita a leitura com as IDs retornadas corrigidas. |
| Deslocamento negativo, limite ou inclusão inválido | 400; BAD_REQUEST, PAGE_LIMIT_OVER_MAX ou diagnóstico de caminho de modelo | &#x200B;1. Desenvolvedor: inicie o deslocamento em 0, mantenha o limite de páginas de 1 a 10 e use as relações publicadas. 2. Desenvolvedor: use os mesmos controles de função/instância e paginação normal em solicitações subsequentes. 3. Administrador/Autor: nenhuma alteração da interface corrige paginação negativa ou um nome de relação inválido. |
| Falha na recuperação de conflitos | Diagnóstico de entrada/serviço; não é uma lista de conflitos vazia | &#x200B;1. Desenvolvedor: mantenha os detalhes do status e da resposta limpa; não substitua o erro sem conflitos. 2. Administrador/Autor: verifique as sessões de instância relevantes se a falha for específica de uma instância configurada. 3. Desenvolvedor: forneça IDs higienizadas e a resposta de suporte se uma leitura válida continuar a falhar. |

### Classificação e inclusão de paginação

- **Paginação:** deslocamento, padrão 0; tamanho de página padrão/máximo 10. Siga em seguida quando fornecido, caso contrário, avance pelo tamanho de página solicitado e pare em uma página de terminal vazia.
- **Classificação:** nenhuma classificação configurável foi publicada; não depende de uma classificação personalizada.
- **Incluir:** somente aluno. Comece com learningObjectResource e learningObjectResource.resources. course e courseInstance podem fornecer o contexto correspondente.

### Verificações de solicitação comuns

Para erros de autenticação ou permissão, use o [Access And Tokens](#error-access). Para IDs, parâmetros ou JSON malformados, use o [Formato de Solicitação](#error-format). Para um erro de inclusão ou paginação, use [Incluir e paginar](#error-include). Estas seções de solução de problemas identificam o desenvolvedor e as verificações aplicáveis de Administrador de integração, Administrador ou Autor. Não repita uma solicitação incorreta inalterada.

## Ponto de Extremidade 9

**GET /learningObjects/{loId}/instâncias/{loInstanceId}/l1Feedback**

**Finalidade:** recupere o formulário de feedback L1.

### Disponibilidade e taxa

| Contexto | Disponibilidade e concessão OAuth | Taxa Publicada |
| --- | --- | --- |
| Aluno | `learner:read` | 15 rpm |
| Administrador | Não há suporte para esta operação | Não se aplica |

**Corpo da solicitação:** nenhum. Esta operação não tem corpo de solicitação JSON.

### Parâmetros

| Parâmetro | Localização | Tipo | Aluno | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `loId` | Caminho | cadeia de caracteres | Obrigatório | Não publicado | ID de OA pública de GET /learningObjects. Consulte os tipos e pré-requisitos do LO suportados abaixo. |
| `loInstanceId` | Caminho | cadeia de caracteres | Obrigatório | Não publicado | ID da instância do detalhe do OA com include=instâncias. Selecione uma instância do mesmo OA. |

### Recuperar o formulário antes de enviar respostas

Use o curso ou programa de aprendizado e suas IDs de instância selecionadas nos detalhes do OA. A instância deve ter comentários ativados. Um formulário disponível não é, por si só, permissão para enviar antes de concluir o aprendizado necessário.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/l1Feedback
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "example-feedback-form-id",
    "type": "feedbackInfo",
    "attributes": {
      "score": 0,
      "showAutomatically": true,
      "questions": [
        {
          "questionId": "1",
          "questionType": "scaleTen",
          "mandatory": true,
          "order": 1,
          "rangeStart": 1,
          "rangeEnd": 10
        }
      ]
    }
  }
}
```

Leia `data.attributes.questions[]` diretamente. Estes são objetos de pergunta inseridos, não uma relação chamada `questions`. Preservar cada `questionId` e `questionType` retornados. Respeite `mandatory`, `rangeStart`, `rangeEnd` e `textMaxLength` quando esses campos forem retornados. O exemplo é um formulário com uma pergunta de escala; não reutilize essa pergunta para uma instância com uma forma diferente.

`showAutomatically` descreve a configuração da apresentação de comentários. A ID do formulário não substitui a ID de inscrição do aluno usada por `POST /enrollments/{id}/l1Feedback`. Obtenha essa ID de inscrição na lista/detalhe de inscrição do aluno.

### Configurar feedback na interface

1. **Administrador:** inspecione o formulário atribuído à instância específica do curso/programa de aprendizado.
2. Em contas que usam formulários reutilizáveis, verifique os **Formulários de feedback** e as configurações dos **Comentários do aluno** do curso. As instâncias existentes podem manter o formulário atribuído.
3. Na interface de feedback existente, verifique **Configurações > Feedback** e a configuração de feedback N1 da instância.
4. Para um curso dentro de um Programa de aprendizado, verifique a configuração de feedback por curso e a configuração de feedback por instância do curso; uma opção não substitui a outra.
5. **Desenvolvedor:** recupere o formulário novamente após as alterações de configuração antes de construir respostas.

### Erros e verificações

| Condição | HTTP E Diagnóstico | Solução de problemas ordenada |
| --- | --- | --- |
| O feedback está desativado ou nenhum formulário utilizável está disponível | 400; OBJECT_DOESNT_EXIST; O feedback não está ativado para o learningObject solicitado | &#x200B;1. Desenvolvedor: confirme as IDs exatas do curso/programa e da instância. 2. Administrador: ative/verifique o feedback nessa instância e verifique o formulário atribuído na interface do usuário de feedback aplicável. 3. Desenvolvedor: repita essa GET antes de enviar; não invente perguntas ausentes. |
| Tipo de objeto de aprendizado não suportado ou par inválido | 400; INCORRECT_FIELD_VALUE ou BAD_REQUEST | &#x200B;1. Desenvolvedor: use um curso ou programa de aprendizado e uma instância pertencente a ele. 2. Administrador: verifique o treinamento pretendido e a seleção de instância. 3. Desenvolvedor: não inferir o suporte à API de certificação de um recurso de feedback oferecido em outro lugar na interface. |
| O aluno não pode recuperar o OA | 400; OBJECT_DOESNT_EXIST | &#x200B;1. Desenvolvedor: use o aluno pretendido e corrija a região/conta. 2. Administrador: verifique o compartilhamento/público do catálogo. 3. Autor: confirme a publicação e as instâncias pretendidas. |

### Classificação e inclusão de paginação

- **Paginação:** nenhuma; um formulário.
- **Classificação:** nenhum parâmetro de classificação foi publicado; não adicione um.
- **Incluir:** não publicado para nenhuma das funções. Leia perguntas como atributos e use o ponto de extremidade de envio de feedback separado para respostas.

### Verificações de solicitação comuns

Para erros de autenticação ou permissão, use o [Access And Tokens](#error-access). Para IDs, parâmetros ou JSON malformados, use o [Formato de Solicitação](#error-format). Para um erro de inclusão ou paginação, use [Incluir e paginar](#error-include). Estas seções de solução de problemas identificam o desenvolvedor e as verificações aplicáveis de Administrador de integração, Administrador ou Autor. Não repita uma solicitação incorreta inalterada.

## Ponto de Extremidade 10

**POST /learningObjects/{loId}/instâncias/{loInstanceId}/refreshCompletion**

**Finalidade:** atualizar conclusão adaptável.

### Disponibilidade e taxa

| Contexto | Disponibilidade e concessão OAuth | Taxa Publicada |
| --- | --- | --- |
| Aluno | `learner:write` | 10 rpm |
| Administrador | Não há suporte para esta operação | Não se aplica |

**Corpo da solicitação:** nenhum. Esta operação não tem corpo de solicitação JSON.

### Parâmetros

| Parâmetro | Localização | Tipo | Aluno | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `loId` | Caminho | cadeia de caracteres | Obrigatório | Não publicado | ID de OA pública de GET /learningObjects. Consulte os tipos e pré-requisitos do LO suportados abaixo. |
| `loInstanceId` | Caminho | cadeia de caracteres | Obrigatório | Não publicado | ID da instância do detalhe do OA com include=instâncias. Selecione uma instância do mesmo OA. |

### Use apenas para aprendizado adaptável qualificado

Esta ação reverte a conclusão do aluno conectado em um **curso adaptável ou programa de aprendizado adaptável**. Ele limpa o resultado de conclusão e aprovação dessa instância. Para um curso, ele também retorna as inscrições do módulo inativo do aluno a um estado ativo ou em espera, envia uma notificação de progresso e aciona a reversão de qualquer conclusão alternativa que dependa dele. Não se trata de um comando read, mark-complete genérico, reset de módulo ou atualização de cache.

**Permissão:** `learner:write`. **Corpo:** nenhum. **Tipos de objeto de aprendizado com suporte:** `course` e `learningProgram` com o pré-requisito de conteúdo adaptável.

### Pré-requisitos

1. **Administrador/Autor:** confirme que o destino é o aprendizado adaptável configurado para o aluno de teste; não altere a configuração de curso não relacionado apenas para disponibilizar esta chamada.
2. **Desenvolvedor:** obtenha as IDs de OA/instância do detalhe do OA do aluno e confirme a inscrição atual do aluno por meio de `GET /enrollments` ou seus detalhes.
3. O aluno deve estar inscrito e concluído na instância relevante. Para um curso, os módulos obrigatórios aplicáveis devem existir para esse aluno.
4. A qualificação para atualização da conclusão é verificada antes da alteração. Um registro concluído não qualifica automaticamente cada solicitação de atualização.
5. Use uma conta de teste e uma confirmação de aluno deliberada porque a ação altera o progresso do aprendizado.

### Solicitação e resposta

Substitua ambas as IDs pelo curso adaptativo pretendido e sua instância. Deixe o corpo vazio.

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/refreshCompletion
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
HTTP/1.1 200 OK
```

Para um programa de aprendizado, use seu próprio LO e IDs de instância:

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/learningProgram:9102/instances/learningProgram:9102_91021/refreshCompletion
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Confirmar o resultado

1. Leia a mesma inscrição do aluno novamente usando a ID de inscrição obtida antes da alteração, a menos que a resposta/descoberta identifique uma inscrição atual diferente.
2. Inspect `state`, `dateCompleted`, `progressPercent` e graus de módulo aplicáveis, não apenas status HTTP.
3. Leia o OA/detalhe da instância novamente para o conteúdo aplicável do aluno. Atualize qualquer exibição de aplicativo que mostre um aprendizado concluído.
4. Não prometa que as medalhas ou todos os relatórios downstream permanecem inalterados. A ação envia uma notificação de andamento e reverte qualquer conclusão alternativa que depende dessa conclusão. Revise o fluxo de trabalho do aluno pretendido com o administrador antes de usar.

### Erros e verificações

| Condição | HTTP E Diagnóstico | Solução de problemas ordenada |
| --- | --- | --- |
| Não inscrito | 400; errorId ERROR_NOT_ENROLLED quando retornado | &#x200B;1. Desenvolvedor: recupere a inscrição do aluno atual e verifique o OA e as IDs de instância. 2. Administrador: inspecione o aluno no curso/programa de destino e na instância selecionada. 3. Desenvolvedor: use o contexto de inscrição real; não adicione outro ID de usuário a esta operação somente para si mesmo. |
| Não concluído | 400; errorId ERROR_NOT_COMPLETED quando retornado | &#x200B;1. Desenvolvedor: leia o estado de inscrição/dateCompleted antes de chamar a atualização. 2. Administrador: inspecione o registro de conclusão do aluno e a instância selecionada. 3. Desenvolvedor: não use refreshCompletion para marcar o aprendizado incompleto como concluído. |
| Não qualificado para atualização de conclusão | 400; errorId ERROR_NOT_ELIGIBLE_FOR_ROLLBACK quando retornado | &#x200B;1. Desenvolvedor: interrompa as tentativas automáticas e leia novamente a inscrição/conteúdo do aluno. 2. Administrador/Autor: inspecione a configuração adaptável e os requisitos de conclusão aplicáveis. 3. Desenvolvedor: solicite a atualização apenas por meio do fluxo de trabalho qualificado pretendido; ele não substitui as regras de aprendizado. |
| Destino não adaptável ou inválido | 400; um curso ou Programa de Aprendizado que não é adaptativo retorna o título `An internal error occurred` | &#x200B;1. Desenvolvedor: confirme o tipo de ID público e se a instância pertence a ele. 2. Administrador/Autor: verifique se o conteúdo pretendido é adaptativo. 3. Desenvolvedor: não substitua um curso comum, certificação ou ajuda de tarefa. |

O status é 400 para essas categorias de falha pública, mas um nome upstream pode aparecer em `errorId` em vez de `code`. Uma solicitação rejeitada também pode ter o título `An internal error occurred`, portanto, corresponda ao status HTTP, `title` e `source.info`, não ao nome em maiúsculas. Use a resposta completa, conforme explicado na Seção 39.

### Classificação e inclusão de paginação

- **Paginação:** nenhuma.
- **Classificação:** nenhum parâmetro de classificação foi publicado; não adicione um.
- **Incluir:** não publicado. A resposta bem-sucedida está vazia. Use GETs de inscrição/detalhes posteriormente.

### Verificações de solicitação comuns

Para erros de autenticação ou permissão, use o [Access And Tokens](#error-access). Para IDs, parâmetros ou JSON malformados, use o [Formato de Solicitação](#error-format). Para um erro de inclusão ou paginação, use [Incluir e paginar](#error-include). Estas seções de solução de problemas identificam o desenvolvedor e as verificações aplicáveis de Administrador de integração, Administrador ou Autor. Não repita uma solicitação incorreta inalterada.

## Ponto de Extremidade 11

**GET /learningObjects/{loId}/instâncias/{loInstanceId}/resumo**

**Finalidade:** recuperar um resumo de instância.

### Disponibilidade e taxa

| Contexto | Disponibilidade e concessão OAuth | Taxa Publicada |
| --- | --- | --- |
| Aluno | `learner:read` | 80 rpm |
| Administrador | `admin:read` | Nenhuma taxa por operação publicada |

**Corpo da solicitação:** nenhum. Esta operação não tem corpo de solicitação JSON.

### Parâmetros

| Parâmetro | Localização | Tipo | Aluno | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `loId` | Caminho | cadeia de caracteres | Obrigatório | Obrigatório | ID de OA pública de GET /learningObjects. Consulte os tipos e pré-requisitos do LO suportados abaixo. |
| `loInstanceId` | Caminho | cadeia de caracteres | Obrigatório | Obrigatório | ID da instância do detalhe do OA com include=instâncias. Selecione uma instância do mesmo OA. |
| `excludeCompletionCount` | Consulta | booleano | Opcional | Não publicado | Se a contagem de conclusão deve ser excluída como parte do Resumo de LOInstance, a exclusão da contagem pode melhorar o desempenho |

### Recuperar contagens para uma instância

Use uma ID de instância retornada pelo detalhe do OA, não uma ID de inscrição.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/summary
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/summary
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "example-summary-id",
    "type": "loInstanceSummary",
    "attributes": {
      "seatLimit": 30,
      "enrollmentCount": 18,
      "waitlistCount": 2,
      "completionCount": 8,
      "waitlistLimit": 10
    }
  }
}
```

O resumo relata informações em nível de instância. A aplicabilidade em campo varia com o tipo de objeto de aprendizado e a configuração disponível. Um limite/contagem de vagas não é uma reserva ou uma garantia de êxito em uma inscrição posterior. Mantenha a ID da instância real do detalhe do OA para outras operações de instância; uma ID de registro de resumo não é uma inscrição ou um identificador de instância para construir a si mesmo.

### Opção de contagem de conclusão do aluno

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/summary?excludeCompletionCount=true
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

`excludeCompletionCount` é um parâmetro do aluno. A omissão da contagem de conclusão não é a mesma que zero conclusões. Não está publicado como um controle de consulta de administrador.

### Erros e verificações

| Condição | HTTP E Diagnóstico | Solução de problemas ordenada |
| --- | --- | --- |
| Identificadores de OA/instância incorretos | 400 ou resultado de detalhe inutilizável | &#x200B;1. Desenvolvedor: redescubra a instância no LO pretendido; preserve ambas as IDs completas. 2. Administrador/Autor: inspecione a instância selecionada e o ciclo de vida se um identificador mais antigo não for mais resolvido. 3. Desenvolvedor: inspecione dados e diagnósticos em vez de substituir contagens zero por um erro. |
| Acesso do aluno ou conteúdo indisponível | Diagnóstico ausente/de acesso ou nenhum resumo utilizável | &#x200B;1. Desenvolvedor: verifique o contexto do aluno e o host regional. 2. Administrador: verifique o catálogo/público e a instância selecionada. 3. Autor: confirme o ciclo de vida do conteúdo quando relevante; não trate um resumo indisponível como capacidade em tempo real. |

### Classificação e inclusão de paginação

- **Paginação:** nenhuma; um resumo.
- **Classificação:** nenhum parâmetro de classificação foi publicado; não adicione um.
- **Incluir:** não publicado. Contagens são atributos, não relacionamentos para expandir. Use os detalhes do OA/instância para recursos vinculados.

### Verificações de solicitação comuns

Para erros de autenticação ou permissão, use o [Access And Tokens](#error-access). Para IDs, parâmetros ou JSON malformados, use o [Formato de Solicitação](#error-format). Para um erro de inclusão ou paginação, use [Incluir e paginar](#error-include). Estas seções de solução de problemas identificam o desenvolvedor e as verificações aplicáveis de Administrador de integração, Administrador ou Autor. Não repita uma solicitação incorreta inalterada.

## Ponto de Extremidade 12

**GET /preview/learningObjects**

**Finalidade:** recupere metadados de visualização em um lote.

### Disponibilidade e taxa

| Contexto | Disponibilidade e concessão OAuth | Taxa Publicada |
| --- | --- | --- |
| Aluno | `learner:read` | 15 rpm |
| Administrador | Não há suporte para esta operação | Não se aplica |

**Corpo da solicitação:** nenhum. Esta operação não tem corpo de solicitação JSON.

### Parâmetros

| Parâmetro | Localização | Tipo | Aluno | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `ids` | Consulta | Cadeias de caracteres separadas por vírgula | Obrigatório | Não publicado | IDs de LO públicos separados por vírgula obrigatórios; máximo de 100 IDs enviados. Sem paginação ou inclusão. |

### Recuperar metadados leves para OAs conhecidos

Obtenha IDs de OA públicas por meio do aluno `GET /learningObjects`. Essa operação não é uma visualização do reprodutor de conteúdo, uma visualização de criação ou uma exportação de rascunho irrestrita.

```http
GET https://learningmanager.adobe.com/primeapi/v2/preview/learningObjects?ids=course:77341,learningProgram:9102
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": [
    {
      "id": "example-course-preview-id",
      "type": "learningObjectPreview",
      "attributes": {
        "imageUrl": "https://example.com/images/cloud-security.png",
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Cloud Security Fundamentals"
          }
        ]
      }
    },
    {
      "id": "example-program-preview-id",
      "type": "learningObjectPreview",
      "attributes": {
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Cloud Security Learning Path"
          }
        ]
      }
    }
  ]
}
```

O modelo de visualização contém atributos `imageUrl`, `catalogLabels` e `localizedMetadata` leves. Preserve o ID do OA de entrada para operações de detalhe, instância ou inscrição do OA; não substitua um ID de recurso de visualização.

O lote aceita no máximo **100 IDs de OA enviadas**. A descrição de IDs genéricas da referência de API declara 10; essa operação de visualização tem seu próprio limite de 100 ID. O exemplo mantém o lote pequeno. Os registros invisíveis ou indisponíveis podem ser omitidos de um resultado de lote; portanto, compare os registros retornados com o conjunto solicitado em vez de usar a posição da matriz.

### Erros e verificações

| Condição | HTTP E Diagnóstico | Solução de problemas ordenada |
| --- | --- | --- |
| IDs ausentes, IDs malformadas ou lote excessivo | 400; diagnóstico required-parameter ou BAD_REQUEST | &#x200B;1. Desenvolvedor: forneça identificações de objeto de aprendizado público válidas, separadas por vírgula, máximo de 100 valores enviados. 2. Desenvolvedor: remova colchetes JSON, aspas, tokens vazios e identificadores de outra família de recursos. 3. Administrador/Autor: nenhuma configuração de interface do usuário corrige um lote malformado ou superdimensionado. |
| Menos registros de visualização do que o solicitado | 200; lista de dados reduzida | &#x200B;1. Desenvolvedor: mantenha as IDs de OA originais e verifique o acesso por meio da descoberta/detalhe do aluno. 2. Administrador: verifique o compartilhamento do catálogo e o público do aluno. 3. Autor: verifique a publicação/ciclo de vida onde apropriado; não assuma que uma visualização ausente prova a exclusão global. |

### Classificação e inclusão de paginação

- **Paginação:** nenhuma; somente lote de IDs, máximo de 100. Não adicione controles de cursor/deslocamento/página.
- **Classificação:** nenhum parâmetro de classificação foi publicado; não adicione um.
- **Incluir:** não publicado. Os metadados de visualização não têm expansão de relação nesse fluxo de trabalho.

### Verificações de solicitação comuns

Para erros de autenticação ou permissão, use o [Access And Tokens](#error-access). Para IDs, parâmetros ou JSON malformados, use o [Formato de Solicitação](#error-format). Para um erro de inclusão ou paginação, use [Incluir e paginar](#error-include). Estas seções de solução de problemas identificam o desenvolvedor e as verificações aplicáveis de Administrador de integração, Administrador ou Autor. Não repita uma solicitação incorreta inalterada.

## Ponto de Extremidade 13

**GET /preview/learningObjects/{id}**

**Finalidade:** recuperar metadados de visualização.

### Disponibilidade e taxa

| Contexto | Disponibilidade e concessão OAuth | Taxa Publicada |
| --- | --- | --- |
| Aluno | `learner:read` | 15 rpm |
| Administrador | `admin:read` | Nenhuma taxa por operação publicada |

**Corpo da solicitação:** nenhum. Esta operação não tem corpo de solicitação JSON.

### Parâmetros

| Parâmetro | Localização | Tipo | Aluno | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `id` | Caminho | cadeia de caracteres | Obrigatório | Obrigatório | Mencione a ID do objeto de aprendizado para o qual os dados estão sendo solicitados, que está sujeita às permissões necessárias |

### Solicitação

Usar um ID de OA da descoberta de OA autorizada. O caminho aceita o ID do OA, não um identificador de recursos de visualização.

```http
GET https://learningmanager.adobe.com/primeapi/v2/preview/learningObjects/course:77341
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/preview/learningObjects/course:77341
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "example-course-preview-id",
    "type": "learningObjectPreview",
    "attributes": {
      "imageUrl": "https://example.com/images/cloud-security.png",
      "localizedMetadata": [
        {
          "locale": "en-US",
          "name": "Cloud Security Fundamentals"
        }
      ]
    }
  }
}
```

Leia metadados de apresentação leves. Para configurações de inscrição, instâncias, módulos, relacionamentos de habilidades ou progresso do aluno, use as operações correspondentes de OA, instância e inscrição. A disponibilidade de visualização não é a prova de que um aluno pode inscrever ou iniciar o item.

### Erros e verificações

| Condição | HTTP E Diagnóstico | Solução de problemas ordenada |
| --- | --- | --- |
| ID do objeto de aprendizado malformado | 400; BAD_REQUEST | &#x200B;1. Desenvolvedor: use um ID de OA público retornado pela lista de OAs autorizados correspondente. 2. Desenvolvedor: não use uma ID de instância, inscrição ou recurso de visualização. 3. Administrador/Autor: nenhuma alteração da interface repara o formato de entrada. |
| Destino do aluno desconhecido ou invisível | 400; OBJECT_DOESNT_EXIST, ou dados de resposta indisponíveis | &#x200B;1. Desenvolvedor: redescubra o OA com o token de aluno pretendido e inspecione os dados da resposta. 2. Administrador: verifique o público/compartilhamento do catálogo. 3. Autor: verifique a publicação/ciclo de vida; o ponto de extremidade dos metadados não é uma solução alternativa para a visualização de rascunho. |

### Classificação e inclusão de paginação

- **Paginação:** nenhuma; um registro de metadados de visualização.
- **Classificação:** nenhum parâmetro de classificação foi publicado; não adicione um.
- **Incluir:** não publicado. Use o detalhe do OA para recuperar relacionamentos suportados.

### Verificações de solicitação comuns

Para erros de autenticação ou permissão, use o [Access And Tokens](#error-access). Para IDs, parâmetros ou JSON malformados, use o [Formato de Solicitação](#error-format). Para um erro de inclusão ou paginação, use [Incluir e paginar](#error-include). Estas seções de solução de problemas identificam o desenvolvedor e as verificações aplicáveis de Administrador de integração, Administrador ou Autor. Não repita uma solicitação incorreta inalterada.

## Ponto de Extremidade 14

**GET/recomendações**

**Finalidade:** recuperar recomendações do aluno.

### Disponibilidade e taxa

| Contexto | Disponibilidade e concessão OAuth | Taxa Publicada |
| --- | --- | --- |
| Aluno | `learner:read` | 25 rpm |
| Administrador | Não há suporte para esta operação | Não se aplica |

**Corpo da solicitação:** nenhum. Esta operação não tem corpo de solicitação JSON.

### Parâmetros

| Parâmetro | Localização | Tipo | Aluno | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `include` | Consulta | cadeia de caracteres | Opcional | Não publicado | Caminhos de recursos relacionados. Use os caminhos específicos de função neste ponto de extremidade e na Seção 5. |
| `page[cursor]` | Consulta | cadeia de caracteres | Opcional | Não publicado | Continuação retornada pelo pedido anterior. Omitir na primeira solicitação; manter função, filtros, classificação e inclusões inalteradas. |
| `page[limit]` | Consulta | número inteiro | Opcional; padrão `10` | Não publicado | Tamanho da página: padrão 10; máximo 10 com uma inclusão não vazia e 100 sem inclusão. Use 10 em exemplos. |
| `filter.recType` | Consulta | cadeia de caracteres | Opcional; padrão `"standard"`; permitido: `standard`, `announcement`, `skill_interest`, `peer_group`, `multi_skill_interest` | Não publicado | Filtro que permite diferentes tipos de recomendações |
| `filter.loTypes` | Consulta | Cadeias de caracteres separadas por vírgula | Opcional; padrão `"course"`; permitido: `course`, `learningProgram`, `certification`, `jobAid` | Não publicado | Escolha o filtro com base no tipo de objeto de aprendizado. |
| `strip` | Consulta | número inteiro | Opcional; padrão `1` | Não publicado | Mencione o valor da faixa entre 1 e 5 para obter a recomendação da faixa correspondente |

### Recuperar recomendações do aluno

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendations?filter.recType=standard&filter.loTypes=course&page[limit]=10
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": [
    {
      "id": "example-recommendation-id",
      "type": "recommendation",
      "attributes": {
        "reason": [
          "Recommended learning for you"
        ]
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
  ]
}
```

Leia `data[].attributes.reason` para o texto de motivo fornecido e `relationships.learningObject.data` para a ID de OA recomendada. Uma ID de recomendação não é uma ID de OA ou inscrição. A lista retornada é o contexto do aluno, não um inventário administrativo.

### Modos de recomendação

| filter.recType | Uso |
| --- | --- |
| padrão | Recomendações padrão; padrão |
| anúncio | Recomendações relacionadas ao lançamento |
| skill_interest | Recomendações baseadas em interesse de habilidade |
| peer_group | Recomendações com base em grupo de pares |
| multi_skill_interest | Recomendações de interesse de habilidade por faixa; escolha as faixas de 1 a 5 |

O tipo de OA padrão é `course`. Use os tipos permitidos na tabela de parâmetros. O padrão de `strip` é 1; mantenha-o inalterado para continuação em uma faixa. Interesses relevantes, comunicados, dados de recomendação e visibilidade do aluno determinam os resultados disponíveis. Uma lista vazia bem-sucedida não é uma instrução para expor conteúdo de outro aluno.

### Expandir o LO recomendado

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendations?filter.recType=standard&filter.loTypes=course&page[limit]=10&include=learningObject
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendations?filter.recType=standard&filter.loTypes=course&page[limit]=10&include=learningObject.instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Corresponda cada vínculo de objeto de aprendizado por `(learningObject,id)` no incluído e inspecione suas instâncias. A recomendação não estabelece a autoinscrição, uma vaga disponível, pré-requisitos concluídos ou acesso pago.

### Erros e verificações

| Condição | HTTP E Diagnóstico | Solução de problemas ordenada |
| --- | --- | --- |
| Tipo de recomendação/OA desconhecido ou faixa inválida | 400; FIELD_TYPE_INCORRECT ou BAD_REQUEST | &#x200B;1. Desenvolvedor: use apenas o modo publicado e os valores de LO; para multi_skill_interest, escolha Faixa de 1 a 5. 2. Desenvolvedor: reinicie a solicitação ao alterar o modo ou a faixa em vez de reutilizar um cursor antigo. 3. Administrador: inspecione as configurações relevantes de recomendação/interesse somente depois que os valores de solicitação estiverem corretos. |
| Página muito grande ou expansão inválida | 400; PAGE_LIMIT_OVER_MAX ou diagnóstico de caminho de modelo | &#x200B;1. Desenvolvedor: reduza o tamanho da página para 10 ao usar include. 2. Desenvolvedor: comece com learningObject e, em seguida, learningObject.instance. 3. Autor/administrador: verifique o conteúdo publicado configurado se um OA vinculado válido não estiver disponível. |
| Esvaziar lista de recomendações | 200; lista de dados vazia | &#x200B;1. Desenvolvedor: confirme o aluno conectado, o modo, os tipos de objeto de aprendizado e a continuação. 2. Administrador: verifique a configuração relevante do comunicado/interesse/recomendação. 3. Autor: confirme o conteúdo publicado e os metadados aplicáveis; uma lista de recomendações opcionais vazia não é um motivo para ignorar a visibilidade. |

### Classificação e inclusão de paginação

- **Paginação:** cursor. Omita o cursor primeiro; mantenha os tipos recType, LO, strip, include e o tamanho da página inalterados. Os cursores não são pontos de verificação de sincronização.
- **Classificação:** nenhum parâmetro de classificação foi publicado; use a ordem de recomendação.
- **Incluir:** somente aluno. Comece com learningObject e, em seguida, learningObject.instance; analise IDs raiz de recomendação separadamente de IDs de LO.

### Verificações de solicitação comuns

Para erros de autenticação ou permissão, use o [Access And Tokens](#error-access). Para IDs, parâmetros ou JSON malformados, use o [Formato de Solicitação](#error-format). Para um erro de inclusão ou paginação, use [Incluir e paginar](#error-include). Estas seções de solução de problemas identificam o desenvolvedor e as verificações aplicáveis de Administrador de integração, Administrador ou Autor. Não repita uma solicitação incorreta inalterada.

## Ponto de Extremidade 15

**POST /learningObjects/{id}/bookmark**

**Finalidade:** adicione um marcador do OA.

### Disponibilidade e taxa

| Contexto | Disponibilidade e concessão OAuth | Taxa Publicada |
| --- | --- | --- |
| Aluno | `learner:read` | 15 rpm |
| Administrador | Não há suporte para esta operação | Não se aplica |

**Corpo da solicitação:** nenhum. Esta operação não tem corpo de solicitação JSON.

### Parâmetros

| Parâmetro | Localização | Tipo | Aluno | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `id` | Caminho | cadeia de caracteres | Obrigatório | Não publicado | Mencione a ID do objeto de aprendizado para o qual os dados estão sendo solicitados, que está sujeita às permissões necessárias |

### Adicionar um marcador de OA pessoal

**Permissão:** `learner:read`, apesar de ser um POST de alteração de dados. **Corpo:** nenhum. Obtenha a ID do OA da descoberta/detalhe do OA do aluno. Esse marcador é para o OA, não um marcador de tópico dentro do reprodutor de conteúdo.

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/bookmark
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
HTTP/1.1 201 Created
```

### Confirmar o marcador

1. Recupere o mesmo objeto de aprendizado usando o mesmo token de aluno e inspecione `attributes.isBookmarked` quando retornado.
2. Como alternativa, liste os marcadores do chamador e localize o ID do OA exato:

   ```http
   GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.bookmarks=true&page[limit]=10
   Authorization: Bearer <learner-token>
   Accept: application/vnd.api+json;charset=UTF-8
   ```

3. Siga a continuação conforme necessário. Não combine o filtro de marcador com filtros de catálogo, estado do aluno, habilidade, tag, preço, idioma, IDs ou outros filtros de pesquisa.
4. Se a leitura omitir um atributo de marcador, não interprete a omissão como falsa; use a lista de marcadores suportados.

### Erros e verificações

| Condição | HTTP E Diagnóstico | Solução de problemas ordenada |
| --- | --- | --- |
| Identidade incorreta ou concessão ausente | 401 para diagnóstico de autorização | &#x200B;1. Desenvolvedor: use o token do aluno pretendido, não um token de administrador ou token de usuário compartilhado. 2. Administrador de integração: marque a concessão de leitura do aluno em Aplicações e na região da conta. 3. Administrador/Autor: o catálogo ou as configurações do curso não corrigem um token inválido. |
| Identificador de objeto de aprendizado malformado ou inutilizável | 400; diagnóstico de entrada/serviço | &#x200B;1. Desenvolvedor: selecione uma ID de objeto de aprendizado pública retornada pela descoberta do aluno e preserve seu prefixo. 2. Administrador: verifique o compartilhamento/público-alvo se o aluno não conseguir descobrir o item. 3. Autor: verifique a publicação/ciclo de vida quando relevante; não crie uma ID. |

A listagem de sucesso gerada da referência de API mostra 200, mas essa operação retorna 201 sem corpo de recurso. Não exija JSON ou um resultado de inscrição. Após um tempo limite, leia o estado do marcador antes de decidir se a ação deve ser repetida.

### Classificação e inclusão de paginação

- **Paginação:** nenhuma no POST; a lista de marcadores separada usa a continuação de cursor.
- **Classificação:** nenhum parâmetro de classificação foi publicado; não adicione um.
- **Incluir:** não publicado na gravação. Use os detalhes do OA ou a lista de marcadores suportados posteriormente.

### Verificações de solicitação comuns

Para erros de autenticação ou permissão, use o [Access And Tokens](#error-access). Para IDs, parâmetros ou JSON malformados, use o [Formato de Solicitação](#error-format). Para um erro de inclusão ou paginação, use [Incluir e paginar](#error-include). Estas seções de solução de problemas identificam o desenvolvedor e as verificações aplicáveis de Administrador de integração, Administrador ou Autor. Não repita uma solicitação incorreta inalterada.

## Ponto de Extremidade 16

**DELETE /learningObjects/{id}/bookmark**

**Finalidade:** remova um marcador do LO.

### Disponibilidade e taxa

| Contexto | Disponibilidade e concessão OAuth | Taxa Publicada |
| --- | --- | --- |
| Aluno | `learner:read` | 15 rpm |
| Administrador | Não há suporte para esta operação | Não se aplica |

**Corpo da solicitação:** nenhum. Esta operação não tem corpo de solicitação JSON.

### Parâmetros

| Parâmetro | Localização | Tipo | Aluno | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `id` | Caminho | cadeia de caracteres | Obrigatório | Não publicado | Mencione a ID do objeto de aprendizado para o qual os dados estão sendo solicitados, que está sujeita às permissões necessárias |

### Remover um marcador de OA pessoal

**Permissão:** `learner:read`. **Corpo:** nenhum. Use uma ID de OA descoberta para o mesmo aluno, por exemplo, na lista de marcadores do chamador.

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/bookmark
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
HTTP/1.1 201 Created
```

O status de sucesso é 201, mesmo para a remoção de marcadores; isso não significa que um LO foi criado. Nenhum corpo de recurso JSON é necessário. A listagem 200 gerada pela referência de API não descreve essa resposta 201 vazia.

### Confirmar remoção

1. Leia o OA no mesmo contexto de aluno e inspecione `isBookmarked`, se houver.
2. Leia `GET /learningObjects?filter.bookmarks=true&page[limit]=10` e siga a continuação para confirmar se a ID pretendida não está mais listada.
3. Não trate uma solicitação de lista de marcadores com falha como uma lista vazia bem-sucedida. Mantenha o erro distinto.
4. Remover um marcador não cancela a inscrição do aluno, exclui o OA ou redefine o progresso.

### Erros e verificações

| Condição | HTTP E Diagnóstico | Solução de problemas ordenada |
| --- | --- | --- |
| Contexto incorreto ou identificador inválido | Autorização ou diagnóstico de entrada 400 | &#x200B;1. Desenvolvedor: mantenha o contexto do aluno e o ID do OA exato, não um identificador de inscrição ou de tópico do reprodutor. 2. Administrador de integração: marque a concessão de leitura do aluno apenas para uma falha de autorização. 3. Administrador/Autor: verifique o público/publicação se o LO não puder ser descoberto; nenhuma alteração da interface corrige entrada malformada. |
| Tempo limite ou resultado de gravação ambíguo | Nenhuma resposta final confiável | &#x200B;1. Desenvolvedor: leia o estado atual do indicador antes de repetir o DELETE. 2. Desenvolvedor: verifique o mesmo aluno e a ID do OA exata na lista de marcadores. 3. Administrador: não cancele ou exclua o conteúdo como substituto da remoção do marcador. |

### Classificação e inclusão de paginação

- **Paginação:** nenhuma no DELETE.
- **Classificação:** nenhum parâmetro de classificação foi publicado; não adicione um.
- **Incluir:** não publicado. Use as leituras do OA do aluno compatível para confirmar o estado do marcador.

### Verificações de solicitação comuns

Para erros de autenticação ou permissão, use o [Access And Tokens](#error-access). Para IDs, parâmetros ou JSON malformados, use o [Formato de Solicitação](#error-format). Para um erro de inclusão ou paginação, use [Incluir e paginar](#error-include). Estas seções de solução de problemas identificam o desenvolvedor e as verificações aplicáveis de Administrador de integração, Administrador ou Autor. Não repita uma solicitação incorreta inalterada.

## Ponto de Extremidade 17

**PATCH /learningObjects/{id}/loResources/{loResourceId}**

**Finalidade:** vincule uma URL de envio de atividade.

### Disponibilidade e taxa

| Contexto | Disponibilidade e concessão OAuth | Taxa Publicada |
| --- | --- | --- |
| Aluno | `learner:write` | 15 rpm |
| Administrador | Não há suporte para esta operação | Não se aplica |

**Corpo da solicitação:** objeto de módulo JSON:API-style necessário com data.id correspondente, type=learningObjectResource e attributes.submissionUrl.

### Parâmetros

| Parâmetro | Localização | Tipo | Aluno | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `id` | Caminho | cadeia de caracteres | Obrigatório | Não publicado | Mencione a ID de learningObject para a qual o envio de arquivos é necessário |
| `loResourceId` | Caminho | cadeia de caracteres | Obrigatório | Não publicado | ID do módulo/recurso do LO com include=instance.loResources. Esta não é uma ID de recurso de conteúdo. |
| `body` | Corpo | objeto JSON | Obrigatório | Não publicado | Corpo JSON descrito separadamente abaixo. Uma lista de campos de resposta não é uma lista de permissões de gravação. |

### Preparar o envio da atividade

**Permissão:** `learner:write`. Esse PATCH vincula um URL de envio a um módulo de atividade de curso. Ele não carrega bytes e não aprova o envio.

1. **Desenvolvedor:** obtenha a ID do curso da descoberta do OA do aluno e a ID exata do módulo do detalhe do OA com `include=instances.loResources`. Selecione o módulo na instância do curso inscrito do aluno.
2. **Autor:** confirme que o módulo de atividade/sessão permite o envio de arquivos. A sessão deve ter sido iniciada quando uma hora de início se aplica.
3. **Desenvolvedor:** conclua o fluxo de trabalho de upload de arquivos com suporte e mantenha a URL resultante. Os endpoints de upload, como `/uploadInfo` e `/uploadSignature`, são documentados separadamente na [referência de API regional](#test-in-the-swagger-api-reference).
4. Substitua `course:77341`, a ID de recurso do LO completa e a URL de exemplo abaixo. O host de exemplo é um espaço reservado, não uma promessa de que um URL externo arbitrário será aceito.

### Solicitação

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/loResources/course:77341_88001_99001_0
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Amostra do corpo da solicitação (JSON)**

```json
{
  "data": {
    "id": "course:77341_88001_99001_0",
    "type": "learningObjectResource",
    "attributes": {
      "submissionUrl": "https://example.com/submissions/security-review.pdf"
    }
  }
}
```

`data.id` deve ser igual ao caminho `loResourceId`. Use `type=learningObjectResource` e somente `attributes.submissionUrl` para esta ação. Não copie as bandeiras, a conclusão, a aprovação, as informações de tentativa ou toda a resposta do módulo no corpo.

### Resposta e confirmação

```http
HTTP/1.1 200 OK
```

O corpo de sucesso está vazio, embora a referência liste um modelo de resposta learning-object-resource.

1. Leia o OA/detalhe da instância do aluno novamente com a expansão de módulo selecionada, por exemplo `include=instances.loResources`.
2. Resolva a mesma ID de módulo e inspecione os campos URL/estado/data de envio retornados, onde houver.
3. Não iguale o envio à aprovação, ao status de aprovação ou à conclusão do curso. Revise o módulo do aluno/progresso da inscrição separadamente.
4. Após um tempo limite, inspecione o estado de envio antes de repetir a gravação.

### Erros e verificações

| Condição | HTTP E Diagnóstico | Solução de problemas ordenada |
| --- | --- | --- |
| Identidade de caminho/corpo/módulo incompatível | 400; BAD_REQUEST; loResourceIds incompatível ou loResource não pertence ao lo | &#x200B;1. Desenvolvedor: use a ID learningObjectResource da instância selecionada e faça com que data.id seja igual ao valor do caminho. 2. Desenvolvedor: não substitua um recurso de conteúdo ou ID de nível. 3. Autor/administrador: confirme se o módulo ainda pertence ao curso/instância pretendido se o conteúdo foi substituído. |
| Não inscrito no curso/instância | 400; BAD_REQUEST; Inscrição não encontrada | &#x200B;1. Desenvolvedor: recupere a inscrição do aluno atual e verifique a instância do módulo. 2. Administrador: inspecione Cursos > curso selecionado > Alunos e a instância selecionada. 3. Desenvolvedor: use o contexto do módulo inscrito; somente visibilidade não é inscrição. |
| Envio não permitido ou sessão não iniciada | 400; BAD_REQUEST | &#x200B;1. Desenvolvedor: inspecione configurações de envio e tempo de módulo/sessão retornados. 2. Autor: verifique o tipo de módulo de atividade e a configuração de envio. 3. Administrador/Autor: confirme a hora de início da instância/sessão selecionada; não ignore a regra de tempo. |

### Classificação e inclusão de paginação

- **Paginação:** nenhuma.
- **Classificação:** nenhum parâmetro de classificação foi publicado; não adicione um.
- **Incluir:** não publicado neste PATCH. Recupere o estado do módulo por meio do LO/detalhe de instância suportado posteriormente.

### Verificações de solicitação comuns

Para erros de autenticação ou permissão, use o [Access And Tokens](#error-access). Para IDs, parâmetros ou JSON malformados, use o [Formato de Solicitação](#error-format). Para um erro de inclusão ou paginação, use [Incluir e paginar](#error-include). Estas seções de solução de problemas identificam o desenvolvedor e as verificações aplicáveis de Administrador de integração, Administrador ou Autor. Não repita uma solicitação incorreta inalterada.

## Ponto de Extremidade 18

**GET/inscrições**

**Finalidade:** liste as inscrições de alunos.

### Disponibilidade e taxa

| Contexto | Disponibilidade e concessão OAuth | Taxa Publicada |
| --- | --- | --- |
| Aluno | `learner:read` | 38 rpm |
| Administrador | Não há suporte para esta operação | Não se aplica |

**Corpo da solicitação:** nenhum. Esta operação não tem corpo de solicitação JSON.

### Parâmetros

| Parâmetro | Localização | Tipo | Aluno | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `include` | Consulta | cadeia de caracteres | Opcional | Não publicado | Caminhos de recursos relacionados. Use os caminhos específicos de função neste ponto de extremidade e na Seção 5. |
| `page[cursor]` | Consulta | cadeia de caracteres | Opcional | Não publicado | Continuação retornada pelo pedido anterior. Omitir na primeira solicitação; manter função, filtros, classificação e inclusões inalteradas. |
| `page[limit]` | Consulta | número inteiro | Opcional; padrão `10` | Não publicado | Tamanho da página: padrão 10; máximo 10 com uma inclusão não vazia e 100 sem inclusão. Use 10 em exemplos. |
| `filter.loTypes` | Consulta | Cadeias de caracteres separadas por vírgula | Opcional; padrão `"course"`; permitido: `course`, `learningProgram`, `jobAid`, `certification` | Não publicado | Escolha o filtro com base no tipo de objeto de aprendizado. |
| `filter.states` | Consulta | cadeia de caracteres | Opcional; permitido: `active` | Não publicado | Selecione Ativo para obter apenas inscrições ativas |
| `filter.hasDeadline` | Consulta | booleano | Opcional | Não publicado | Selecione apenas as inscrições com prazos finais. Não aplicável a ajudas de tarefa |
| `filter.completed` | Consulta | booleano | Opcional | Não publicado | Filtrar inscrições com base no estado de conclusão. Não aplicável a ajudas de tarefa |
| `includeHierarchicalEnrollments` | Consulta | booleano | Opcional; padrão `false` | Não publicado | Inclui inscrições de subLOs em resposta somente se os subLOs forem inscritos primeiro. |
| `includeMultiInstanceEnrollments` | Consulta | booleano | Opcional; padrão `false` | Não publicado | Quando `true`, a lista também retorna as inscrições adicionais do aluno em outras instâncias de um curso (inscrição em várias instâncias). Aplica-se às inscrições no curso, portanto `filter.loTypes` deve incluir `course`. Não tem efeito quando `ids` é fornecido. |
| `ids` | Consulta | Cadeias de caracteres separadas por vírgula | Opcional | Não publicado | No máximo 10 IDs públicas para este recurso. Pesquisa direta; não a combine com um exemplo de pesquisa filtrada ou dependa da paginação comum. |
| `sort` | Consulta | cadeia de caracteres | Opcional; padrão `"dateEnrolled"`; permitido: `dateEnrolled`, `-dateEnrolled`, `dueDate` | Não publicado | Escolha o tipo de classificação a ser aplicado aos resultados. A classificação com base na pontuação de recomendação será aplicável somente a LOs habilitados para PRL |

### Listar as inscrições do aluno conectado

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments?filter.loTypes=course&page[limit]=10&sort=dateEnrolled
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": [
    {
      "id": "course:77341_88001_48213",
      "type": "learningObjectInstanceEnrollment",
      "attributes": {
        "state": "ENROLLED",
        "dateEnrolled": "2026-10-15T10:00:00.000Z",
        "progressPercent": 0
      },
      "relationships": {
        "learner": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "learningObject": {
          "data": {
            "id": "course:77341",
            "type": "learningObject"
          }
        },
        "loInstance": {
          "data": {
            "id": "course:77341_88001",
            "type": "learningObjectInstance"
          }
        }
      }
    }
  ]
}
```

O ponto de extremidade resolve o aluno atual; ele não aceita um usuário de destino. `filter.loTypes` assume `course` como padrão, portanto, defina os tipos de objeto de aprendizado desejados, em vez de assumir uma transcrição completa entre tipos.

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments?filter.loTypes=course,learningProgram,certification,jobAid&page[limit]=10&sort=-dateEnrolled
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Filtros e IDs

- `filter.states=active` seleciona inscrições de curso ativas; não as trate como um filtro de nome de estado genérico para cada tipo de OA.
- `filter.hasDeadline` e `filter.completed` se aplicam às inscrições relevantes, não ao histórico de ajuda de tarefa.
- O padrão de `includeHierarchicalEnrollments` é false. A lista padrão omite os cursos vinculados ao Programa de aprendizado do aluno ou às inscrições de certificação. Defini-lo como verdadeiro mostra apenas as inscrições do curso que existem por outro motivo, como uma inscrição independente; ainda exclui as inscrições que foram criadas apenas por meio do programa pai ou certificação. Ele não cria inscrições nem retorna uma subárvore completa do OA.
- O padrão de `includeMultiInstanceEnrollments` é false. Sem ela, uma lista de cursos retorna apenas a inscrição principal de cada curso. Envie `includeMultiInstanceEnrollments=true` com `filter.loTypes` que inclua `course` para também receber inscrições em instâncias adicionais do aluno. Esse parâmetro está disponível somente na lista de alunos.
- `ids` aceita no máximo 10 IDs de inscrição e usa pesquisa direta. Use as IDs reais retornadas para o chamador; ele não autoriza os registros de outro aluno.

### Adicionar relacionamentos

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments?filter.loTypes=course&page[limit]=10&sort=dateEnrolled&include=learningObject
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments?filter.loTypes=course&page[limit]=10&sort=dateEnrolled&include=loInstance,loResourceGrades.loResource
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Ler `data[].id` como a ID de inscrição. Resolva `learningObject` para o OA, `loInstance` para a instância real e `loResourceGrades` para os resultados do aluno. A lista padrão de cursos retorna apenas inscrições principais. Para incluir inscrições em instâncias adicionais na lista de alunos, envie `includeMultiInstanceEnrollments=true` com `filter.loTypes` que inclua `course`. Você também pode manter as IDs de inscrição retornadas por ações de inscrição individuais e recuperar esses registros por ID.

### Erros e verificações

| Condição | HTTP E Diagnóstico | Solução de problemas ordenada |
| --- | --- | --- |
| Formato de ID de inscrição inválido ou IDs em excesso | 400; BAD_REQUEST | &#x200B;1. Desenvolvedor: use no máximo 10 IDs de inscrição exatas obtidas desta lista de alunos. 2. Desenvolvedor: não passe LO nem IDs de instância para IDs. 3. Administrador: nenhum público ou mudança de curso repara uma forma de identificador inválida. |
| Filtro, página ou inclusão inválidos | 400; FIELD_TYPE_INCORRECT, BAD_REQUEST, PAGE_LIMIT_OVER_MAX ou diagnóstico de caminho de modelo | &#x200B;1. Desenvolvedor: use apenas os valores de filtro publicados e o tamanho de página 10 ao expandir relacionamentos. 2. Desenvolvedor: comece sem incluir e, em seguida, adicione learningObject ou loInstance. 3. Administrador de integração: marque concessões somente se a resposta indicar separadamente falha na autorização. |
| A inscrição esperada está ausente | 200; nenhum registro retornado correspondente ou uma lista vazia | &#x200B;1. Desenvolvedor: confirme o token do aluno, os tipos de objeto de aprendizado solicitados e a continuação. 2. Administrador: inspecione o aluno no curso/programa/certificação e instância reais. 3. Autor/Administrador: revise a baixa/ciclo de vida e o contexto de inscrição hierárquica; não infere deleção global ou conclusão da omissão. |

### Classificação e inclusão de paginação

- **Paginação:** cursor, primeira solicitação sem cursor; preserve tipos de objeto de aprendizado, filtros, classificação e inclusão. A pesquisa de ID não usa paginação normal.
- **Classificação:** dateEnroll por padrão; -dateEnroll e dueDate são as alternativas publicadas.
- **Incluir:** somente aluno. Comece com learningObject ou loInstance; use loResourceGrades.loResource para os resultados do módulo e learnerBadge.model para um emblema de ganho aplicável.

### Verificações de solicitação comuns

Para erros de autenticação ou permissão, use o [Access And Tokens](#error-access). Para IDs, parâmetros ou JSON malformados, use o [Formato de Solicitação](#error-format). Para um erro de inclusão ou paginação, use [Incluir e paginar](#error-include). Estas seções de solução de problemas identificam o desenvolvedor e as verificações aplicáveis de Administrador de integração, Administrador ou Autor. Não repita uma solicitação incorreta inalterada.

## Ponto de Extremidade 19

**POST /inscrições**

**Finalidade:** inscrever o aluno atual.

### Disponibilidade e taxa

| Contexto | Disponibilidade e concessão OAuth | Taxa Publicada |
| --- | --- | --- |
| Aluno | `learner:write` | 15 rpm |
| Administrador | Não há suporte para esta operação | Não se aplica |

**Corpo da solicitação:** nenhum corpo para inscrição em curso/certificação/jobAid ou inscrição em programa comum não flexível. Um mapa de inscrição simples opcional é compatível com um programa de aprendizado flexível.

### Parâmetros

| Parâmetro | Localização | Tipo | Aluno | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `loId` | Consulta | cadeia de caracteres | Obrigatório | Não publicado | ID de OA pública de GET /learningObjects. Consulte os tipos e pré-requisitos do LO suportados abaixo. |
| `loInstanceId` | Consulta | cadeia de caracteres | Obrigatório | Não publicado | ID da instância do detalhe do OA com include=instâncias. Selecione uma instância do mesmo OA. |
| `allowMultiEnrollment` | Consulta | booleano | Opcional; padrão `true` | Não publicado | Somente cursos. Controla se a solicitação pode criar uma inscrição adicional quando o aluno já tem uma inscrição principal em outra instância do curso. O padrão `true` permite quando o curso permite várias inscrições; envie `false` para que essa solicitação seja rejeitada. Ignorado para programas de aprendizado, certificações e ajudas de tarefa. Esse parâmetro não está listado na referência da API Swagger para a função de aluno. Consulte [Várias inscrições](#multi-enrollment). |
| `body` | Corpo | objeto JSON | Opcional | Não publicado | Corpo JSON descrito separadamente abaixo. Uma lista de campos de resposta não é uma lista de permissões de gravação. |

### Certificação do curso ou inscrição de ajuda de tarefa: sem corpo

**Permissão:** `learner:write`. **Destino:** o aluno conectado. Obtenha `loId` e `loInstanceId` do detalhe do OA do aluno e suas instâncias antes de fazer a solicitação.

1. **Autor/Administrador:** confirme a publicação de conteúdo, o estado da instância, o tipo de inscrição, os prazos, a capacidade e os pré-requisitos aplicáveis.
2. **Desenvolvedor:** confirme o aluno pretendido e a inscrição existente para evitar atribuir a instância errada ou repetir uma ação concluída.
3. Para aprendizado pago, use o fluxo de compra/inscrição compatível; visibilidade não é permissão de pagamento. Para o conteúdo adaptável, o acesso do público-alvo do aluno também é importante.
4. Substitua as IDs de exemplo e deixe o corpo vazio para um curso, certificação ou ajuda de tarefa.

```http
POST https://learningmanager.adobe.com/primeapi/v2/enrollments?loId=course:77341&loInstanceId=course:77341_88001
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Resposta ilustrativa**

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "state": "ENROLLED",
      "dateEnrolled": "2026-10-15T10:00:00.000Z",
      "progressPercent": 0
    },
    "relationships": {
      "learner": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "learningObject": {
        "data": {
          "id": "course:77341",
          "type": "learningObject"
        }
      },
      "loInstance": {
        "data": {
          "id": "course:77341_88001",
          "type": "learningObjectInstance"
        }
      }
    }
  }
}
```

Este exemplo é um resultado registrado. Aprovação, espera e outros estados qualificados devem ser lidos da resposta real; sucesso nem sempre significa imediatamente inscrito ou recém-atribuído. Uma inscrição válida de um curso existente pode ser retornada. Mantenha a ID de inscrição retornada para leituras/ações de acompanhamento.

### Inscrever-se em outra instância de um curso

Use a mesma solicitação com uma `loInstanceId` diferente quando o aluno já tiver uma inscrição primária em outra instância do curso e o curso permitir várias inscrições. A solicitação cria uma inscrição adicional. Isso não alterna a instância do aluno.

**Pré-requisitos:** o aluno mantém uma inscrição primária ativa em outra instância, o valor `multienrollmentEnabled` do curso é `true` e o aluno ainda não tem inscrição na instância solicitada. `allowMultiEnrollment=true` é o padrão para esta operação do aluno, portanto, o parâmetro é opcional. Envie `allowMultiEnrollment=false` quando seu aplicativo nunca precisar criar uma inscrição adicional.

```http
POST https://learningmanager.adobe.com/primeapi/v2/enrollments?loId=course:77341&loInstanceId=course:77341_88002&allowMultiEnrollment=true
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

A resposta é um recurso de inscrição para a instância solicitada, por exemplo `course:77341_88002_48213`. Uma solicitação para uma instância na qual o aluno já tem uma inscrição retorna essa inscrição existente em vez de um erro. Consulte [Várias inscrições](#multi-enrollment) para obter as regras completas, o resultado de cada situação e a tabela de erros.

### Programa de aprendizado flexível: corpo de seleção opcional

Use este corpo apenas para um programa de aprendizado flexível. **Administrador/Autor** confirma que a instância do programa é flexível e que as instâncias selecionadas do curso pertencem ao seu currículo. Obtenha as IDs de programa/instância e IDs/instâncias do curso por meio dos detalhes do OA/instância, incluindo `subLOs` e os mapeamentos de instância aplicáveis.

Substitua `learningProgram:9102` e sua instância, além de cada par de curso/instância no mapa.

```http
POST https://learningmanager.adobe.com/primeapi/v2/enrollments?loId=learningProgram:9102&loInstanceId=learningProgram:9102_91021
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Amostra do corpo da solicitação (JSON)**

```json
{
  "enroll": {
    "course:77341": "course:77341_88001"
  }
}
```

`enroll` é um mapa plano de IDs de cursos públicos para IDs de instâncias de cursos públicos selecionados. Não empacotar no `data` nem enviá-lo para inscrição em curso/certificação/ajuda de tarefa comum. Programas não flexíveis não aceitam este corpo de seleção.

### Confirmar o resultado

1. Recupere a inscrição retornada usando `GET /enrollments/{id}` e inspecione `state`, `learningObject` e a ligação `loInstance`.
2. Para um programa flexível, leia o programa selecionado e as inscrições no curso; inspecione quaisquer informações de resultado/erro por curso antes de tentar novamente.
3. **Administrador:** confirme o aluno e a instância selecionada na página Alunos do treinamento quando uma decisão de aprovação ou capacidade precisar de investigação.
4. Para um curso, `allowMultiEnrollment` assume `true` como padrão nesta operação do aluno. A operação do administrador assume `false` como padrão. As configurações de várias inscrições no curso e na conta ainda decidem se uma inscrição adicional pode ser criada.
5. **Várias instâncias de um curso.** Quando o aluno já tem uma inscrição principal em uma instância de um curso e o curso permite várias inscrições, um `POST` para uma instância diferente cria uma inscrição adicional nessa instância. Ele não alterna a instância do aluno; use `PATCH /enrollments` para alternar (consulte [Ponto de extremidade 20](#endpoint-20)). A inscrição adicional não é mostrada na lista de inscrição padrão. Recupere-o por sua ID de inscrição ou envie `includeMultiInstanceEnrollments=true` para a lista de inscrições do aluno. Se o curso não permitir várias inscrições ou se você enviar `allowMultiEnrollment=false`, a solicitação será rejeitada com um erro de inscrição; inspecione o status da resposta, `title`, `errorId` e `source.info`. Uma solicitação para uma instância na qual o aluno já tem uma inscrição retorna essa inscrição existente em vez de criar outra. Consulte [Várias inscrições](#multi-enrollment) para obter as regras completas e a tabela de erros.

### Erros e verificações

| Condição | HTTP E Diagnóstico | Solução de problemas ordenada |
| --- | --- | --- |
| JSON fornecido onde não é aplicável | 400; CARGA_NÃO_APLICÁVEL | &#x200B;1. Desenvolvedor: remova o corpo para curso, certificação, ajuda de tarefa ou um programa não flexível. 2. Desenvolvedor: mantenha loId e loInstanceId na consulta de URL. 3. Administrador/Autor: confirme a flexibilidade somente quando uma seleção de programa flexível for realmente planejada. |
| Seleção flexível inválida | 400; INVALID_PAYLOAD ou diagnóstico de entrada | &#x200B;1. Desenvolvedor: forneça pares curso-para-instância não vazios usando IDs descobertas. 2. Administrador/Autor: confirme se cada instância selecionada é mapeada para o curso no programa flexível e não é desativada. 3. Desenvolvedor: corrija os pares e leia o estado de inscrição existente antes de outro POST. |
| Falha de inscrição dependente de programa flexível | 424; CREATION_FAILED com informações de erro por curso | &#x200B;1. Desenvolvedor: inspecione cada resultado retornado do curso e leia o programa/inscrições no curso. 2. Administrador: investigue a instância, o aluno, os prazos ou a capacidade afetados; o autor verifica o mapeamento do currículo/instância. 3. Desenvolvedor: reconcilie resultados antes de tentar novamente; não assuma uma transação tudo-ou-nada. |
| A política de registro ou o conteúdo impede o registro | 400; registro/diagnóstico de entrada | &#x200B;1. Desenvolvedor: verifique o aluno, o OA e a instância exatos e mantenha a resposta específica. 2. Administrador: verifique o tipo de inscrição, a aprovação, as vagas, os prazos e o público. 3. Autor: verifique a publicação, os pré-requisitos e a configuração do módulo adaptável conforme aplicável. |
| A inscrição adicional não foi criada | 400; CREATION_FAILED com `errorId` ERROR_CRS_DOESNT_SUPPORT_ME, ERROR_LEARNER_ALREADY_ENROLLED ou ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE | &#x200B;1. Desenvolvedor: leia `errorId` e `source.info`, depois liste as inscrições do aluno com `includeMultiInstanceEnrollments=true`. 2. Desenvolvedor: envie `allowMultiEnrollment=false` somente quando uma inscrição adicional precisar ser recusada. 3. Administrador/Autor: verifique as configurações de várias inscrições no curso e na conta e o estado da inscrição principal. Consulte [Erros de várias inscrições](#multi-enrollment-errors). |

### Classificação e inclusão de paginação

- **Paginação:** nenhuma no POST. Confirme uma atribuição adicional usando a ID de inscrição retornada ou leia a lista de inscrições do aluno com `includeMultiInstanceEnrollments=true`.
- **Classificação:** nenhum parâmetro de classificação foi publicado; não adicione um.
- **Incluir:** não publicado nesta gravação. Recupere a inscrição retornada com as opções de inclusão compatíveis posteriormente.

### Verificações de solicitação comuns

Para erros de autenticação ou permissão, use o [Access And Tokens](#error-access). Para IDs, parâmetros ou JSON malformados, use o [Formato de Solicitação](#error-format). Para um erro de inclusão ou paginação, use [Incluir e paginar](#error-include). Estas seções de solução de problemas identificam o desenvolvedor e as verificações aplicáveis de Administrador de integração, Administrador ou Autor. Não repita uma solicitação incorreta inalterada.

## Ponto de Extremidade 20

**PATCH /inscrições**

**Finalidade:** alterne uma instância do curso ou atualize um Programa de Aprendizado flexível.

### Disponibilidade e taxa

| Contexto | Disponibilidade e concessão OAuth | Taxa Publicada |
| --- | --- | --- |
| Aluno | `learner:write` | 15 rpm |
| Administrador | Não há suporte para esta operação | Não se aplica |

**Corpo da solicitação:** mapa de inscrição simples obrigatório. A consulta enrollmentId identifica a inscrição de origem; não é um PATCH de inscrição JSON:API.

### Parâmetros

| Parâmetro | Localização | Tipo | Aluno | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `enrollmentId` | Consulta | cadeia de caracteres | Obrigatório | Não publicado | ID de inscrição retornada. Para caminhos do administrador, ele deve identificar o aluno de destino no URL. |
| `body` | Corpo | objeto JSON | Obrigatório | Não publicado | Corpo JSON descrito separadamente abaixo. Uma lista de campos de resposta não é uma lista de permissões de gravação. |

### Opção de instância de curso

**Permissão:** `learner:write`. Esta operação usa a ID de inscrição em um **parâmetro de consulta**, não `/enrollments/{id}`. O último PATCH é o envio de prova de certificação externa.

1. Obtenha a ID de inscrição do curso atual de `GET /enrollments` ou seus detalhes.
2. Obtenha instâncias candidatas de `GET /learningObjects/{id}?include=instances` e selecione uma instância diferente não desativada do mesmo curso.
3. **Autor/Administrador:** confirme que a configuração de alternância de instância do curso permite o fluxo de trabalho pretendido do aluno. A alternância não é uma maneira de ignorar a política de registro.
4. Substitua a ID de inscrição de origem e a ID da instância do curso de destino. O mapa de cursos deve conter exatamente uma entrada para uma opção de curso.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/enrollments?enrollmentId=course:77341_88001_48213
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Amostra do corpo da solicitação (JSON)**

```json
{
  "enroll": {
    "course:77341": "course:77341_88002"
  }
}
```

**Resposta ilustrativa**

```json
{
  "data": {
    "id": "course:77341_88002_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "state": "STARTED",
      "progressPercent": 40
    },
    "relationships": {
      "learner": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "learningObject": {
        "data": {
          "id": "course:77341",
          "type": "learningObject"
        }
      },
      "loInstance": {
        "data": {
          "id": "course:77341_88002",
          "type": "learningObjectInstance"
        }
      }
    }
  }
}
```

A ID de inscrição de destino pode ser diferente da origem. Manter a ID devolvida. A alternância de instância do curso mantém o progresso por meio de seu fluxo de trabalho suportado; não o implemente como uma exclusão seguida de uma nova inscrição.

**Alunos com inscrições adicionais.** A opção move a inscrição **principal** do aluno no curso. A instância em `enrollmentId` é usada para rejeitar um destino que é a mesma instância, mas ela não escolhe qual inscrição é movida: enviar uma ID de inscrição adicional alterna a inscrição principal. Use a ID de inscrição primária como a origem e mantenha todas as IDs armazenadas atualizadas com base na ID de destino retornada. Consulte [Várias inscrições](#multi-enrollment).

### Atualização flexível do programa de aprendizado

A descrição de referência da API enfatiza os programas flexíveis; essa operação também é compatível com a opção de curso acima. Para atualizar um programa flexível, use a ID de inscrição desse programa e um mapa plano de suas seleções de curso.

**Pré-requisitos:** o **Administrador/Autor** confirma uma instância flexível e mapeamentos válidos de instância de curso. **Desenvolvedor** obtém a inscrição no programa de `GET /enrollments?filter.loTypes=learningProgram` e cada curso/instância nos detalhes do programa/OA. Revise os efeitos no aprendizado relacionado antes de alterar as seleções.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/enrollments?enrollmentId=learningProgram:9102_91021_48213
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Amostra do corpo da solicitação (JSON)**

```json
{
  "enroll": {
    "course:77341": "course:77341_88001"
  }
}
```

### Confirmar o resultado

1. Para uma opção de curso, o **ID de inscrição de destino retornado** e confirme seu vínculo de OA/instância e o progresso.
2. Para obter uma atualização de programa flexível, leia o programa e as inscrições no curso afetadas e inspecione quaisquer resultados de erro por curso.
3. **Administrador:** inspecione o aluno no treinamento e na instância pretendidos quando o suporte for necessário. O **Autor** verifica o currículo flexível e os mapeamentos de instância.
4. Após um tempo limite ou uma falha parcial, reconcilie a inscrição atual antes de repetir o PATCH.

### Erros e verificações

| Condição | HTTP E Diagnóstico | Solução de problemas ordenada |
| --- | --- | --- |
| A inscrição pertence a um aluno diferente | 401; UNAUTHORIZED_ACCESS | &#x200B;1. Desenvolvedor: obtenha a inscrição por meio do token do aluno atual e compare a identidade pretendida. 2. Administrador de integração: confirme o contexto de aluno autorizado se um token foi emitido para um usuário diferente. 3. Administrador/Autor: não altere o compartilhamento para ignorar a propriedade da inscrição. |
| Corpo vazio, de alternância de curso múltiplo ou incompatível | 400; INVALID_PAYLOAD ou UNEXPECTED_PARAM | &#x200B;1. Desenvolvedor: use uma inscrição de origem válida e exatamente uma entrada para esse curso. 2. Desenvolvedor: selecione uma instância de destino diferente; mantenha a ID do curso e a instância de destino mapeadas corretamente. 3. Administrador/Autor: confirme se a instância de destino está ativa/não desativada e pertence ao curso. |
| Atualização de certificação/ajuda de tarefa sem suporte | 400; UNSUPPORTED_PUT_CERTIFICATE ou UNSUPPORTED_PUT_JOBAID | &#x200B;1. Desenvolvedor: use esta ação somente para a alternância de curso suportada ou uma atualização de programa flexível. 2. Desenvolvedor: use PATCH /enrollments/{id} somente para prova de certificação externa, não para comutação. 3. Administrador: selecione o workflow de gerenciamento de inscrição suportado apropriado. |
| Falha dependente de programa flexível | 424; CREATION_FAILED com resultados de curso | &#x200B;1. Desenvolvedor: leia os resultados relatados e as inscrições afetadas no programa/curso. 2. Administrador/Autor: inspecione o mapeamento de instância afetado e os pré-requisitos de inscrição. 3. Desenvolvedor: reconcilie antes de tentar novamente, em vez de repetir toda a seleção cegamente. |

### Classificação e inclusão de paginação

- **Paginação:** nenhuma.
- **Classificação:** nenhum parâmetro de classificação foi publicado; não adicione um.
- **Incluir:** não publicado no PATCH. Use as leituras de detalhes/lista de inscrição do aluno compatível após a atualização.

### Verificações de solicitação comuns

Para erros de autenticação ou permissão, use o [Access And Tokens](#error-access). Para IDs, parâmetros ou JSON malformados, use o [Formato de Solicitação](#error-format). Para um erro de inclusão ou paginação, use [Incluir e paginar](#error-include). Estas seções de solução de problemas identificam o desenvolvedor e as verificações aplicáveis de Administrador de integração, Administrador ou Autor. Não repita uma solicitação incorreta inalterada.

## Ponto de Extremidade 21

**GET /enrollments/{id}**

**Finalidade:** recuperar uma inscrição de aluno.

### Disponibilidade e taxa

| Contexto | Disponibilidade e concessão OAuth | Taxa Publicada |
| --- | --- | --- |
| Aluno | `learner:read` | 10 rpm |
| Administrador | Não há suporte para esta operação | Não se aplica |

**Corpo da solicitação:** nenhum. Esta operação não tem corpo de solicitação JSON.

### Parâmetros

| Parâmetro | Localização | Tipo | Aluno | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `include` | Consulta | cadeia de caracteres | Opcional | Não publicado | Caminhos de recursos relacionados. Use os caminhos específicos de função neste ponto de extremidade e na Seção 5. |
| `id` | Caminho | cadeia de caracteres | Obrigatório | Não publicado | ID de inscrição retornada por GET /enrollments para o aluno atual. |

### Recuperar uma inscrição específica

Use uma ID de inscrição retornada para o aluno conectado por `GET /enrollments`. Uma ID do curso ou ID da instância não é uma ID de inscrição.

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "state": "ENROLLED",
      "dateEnrolled": "2026-10-15T10:00:00.000Z",
      "progressPercent": 0
    },
    "relationships": {
      "learner": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "learningObject": {
        "data": {
          "id": "course:77341",
          "type": "learningObject"
        }
      },
      "loInstance": {
        "data": {
          "id": "course:77341_88001",
          "type": "learningObjectInstance"
        }
      }
    }
  }
}
```

O aluno deve corresponder ao proprietário da inscrição e a visibilidade do OA do aluno ainda se aplica. Ler `state`, datas e campos de progresso/pontuação aplicáveis da resposta real. Não trate 100% em um LO configurado, um marcador ou um emblema de instância como a conclusão desta inscrição.

Para ler uma inscrição adicional, envie sua própria ID de inscrição. A lista de inscrição padrão omite inscrições adicionais; recupere-as com `includeMultiInstanceEnrollments=true` em `GET /enrollments` ou mantenha a ID retornada quando a inscrição for criada. Consulte [Várias inscrições](#multi-enrollment).

### Expandir os resultados da instância e do módulo

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213?include=loInstance
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213?include=loInstance.badge,loResourceGrades.loResource.resources
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Use `loInstance` para a instância atribuída, não a instância padrão do OA. `loResourceGrades` aplica-se aos resultados do curso; cada nota vincula-se a `loResource` ao seu módulo. Interprete `completed`, `hasPassed` e a pontuação separadamente e mantenha o contexto do módulo/versão retornado pelo serviço.

Para obter um emblema obtido, comece com `learnerBadge` e depois `learnerBadge.model`. Seu modelo de ganhos pode ser `learningObject` ou `skillLevel`; escolha caminhos mais profundos pelo tipo retornado conforme descrito na Seção 5.

### Erros e verificações

| Condição | HTTP E Diagnóstico | Solução de problemas ordenada |
| --- | --- | --- |
| A inscrição destina-se a outro aluno | 400; USER_MISMATCH | &#x200B;1. Desenvolvedor: obtenha a ID usando o token do aluno atual, não usando outra conta de aluno ou uma resposta do administrador copiada para uma autochamada. 2. Administrador de integração: verifique o contexto de usuário autorizado se o token de aluno errado foi emitido. 3. Administrador/Autor: não altere o compartilhamento para ignorar a propriedade. |
| OA desconhecido ou invisível | 400; OBJECT_DOESNT_EXIST | &#x200B;1. Desenvolvedor: verifique se o OA/inscrição foi descoberto na mesma região/conta/contexto do aluno. 2. Administrador: inspecione a atribuição do aluno e o público do catálogo. 3. Autor: verifique a publicação/ciclo de vida e o conteúdo pretendido. |
| ID malformada, inclusão inválida ou nenhuma inscrição utilizável | 400 diagnóstico de entrada/caminho de modelo ou dados de recurso vazios/parciais | &#x200B;1. Desenvolvedor: use uma ID de inscrição retornada exata e comece sem inclusão. 2. Desenvolvedor: inspecione dados de resposta e diagnósticos; não exija um 404 universal ou substitua um grau vazio. 3. Administrador: confirme a atribuição de aluno/instância selecionada se o registro não estiver mais disponível. |

### Classificação e inclusão de paginação

- **Paginação:** nenhuma; inscrição única.
- **Classificação:** nenhum parâmetro de classificação foi publicado; não adicione um.
- **Incluir:** somente aluno. Comece com loInstance ou learningObject; em seguida, loResourceGrades.loResource.resources para os resultados do módulo do curso ou a ramificação learnerBadge.model aplicável.

### Verificações de solicitação comuns

Para erros de autenticação ou permissão, use o [Access And Tokens](#error-access). Para IDs, parâmetros ou JSON malformados, use o [Formato de Solicitação](#error-format). Para um erro de inclusão ou paginação, use [Incluir e paginar](#error-include). Estas seções de solução de problemas identificam o desenvolvedor e as verificações aplicáveis de Administrador de integração, Administrador ou Autor. Não repita uma solicitação incorreta inalterada.

## Ponto de Extremidade 22

**PATCH /enrollments/{id}**

**Finalidade:** enviar prova de certificação externa.

### Disponibilidade e taxa

| Contexto | Disponibilidade e concessão OAuth | Taxa Publicada |
| --- | --- | --- |
| Aluno | `learner:write` | 15 rpm |
| Administrador | Não há suporte para esta operação | Não se aplica |

**Corpo da solicitação:** Corpo de inscrição JSON:API-style necessário com data.id correspondente, type=learningObjectInstanceEnrollment e attributes.url pretendido.

### Parâmetros

| Parâmetro | Localização | Tipo | Aluno | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `id` | Caminho | cadeia de caracteres | Obrigatório | Não publicado | ID de inscrição retornada por GET /enrollments para o aluno atual. |
| `body` | Corpo | objeto JSON | Obrigatório | Não publicado | Corpo JSON descrito separadamente abaixo. Uma lista de campos de resposta não é uma lista de permissões de gravação. |

### Preparar prova de certificação externa

**Permissão:** `learner:write`. Este PATCH vincula a prova à inscrição **certificação externa** do aluno. Ele não pode alterar o progresso, a pontuação ou a instância de inscrição de um curso.

1. Obtenha o ID do OA de certificação externa da descoberta/detalhe do OA do aluno. Para uma cadeia de certificação, resolva a versão aplicável primeiro quando necessário.
2. Obtenha a ID de inscrição real de `GET /enrollments?filter.loTypes=certification`. Use a ID retornada, não apenas a ID de certificação.
3. **Administrador:** confirme que o emissor da certificação é externo e inspecione o estado de envio/aprovação do aluno. Uma prova enviada anteriormente pode ser substituída por meio desse fluxo de trabalho quando foi rejeitada, não apenas porque o aluno fornece outro URL.
4. **Desenvolvedor:** conclua o fluxo de trabalho de carregamento com suporte e mantenha a URL de referência de arquivo. Substitua o exemplo de ID de registro e URL abaixo. O URL de exemplo é um espaço reservado, não uma promessa de que um host externo arbitrário será aceito.

### Solicitação

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/enrollments/certification:2202_33002_48213
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Amostra do corpo da solicitação (JSON)**

```json
{
  "data": {
    "id": "certification:2202_33002_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "url": "https://example.com/certificates/cloud-security-proof.pdf"
    }
  }
}
```

Use `attributes.url` para prova de certificação; `submissionUrl` pertence ao ponto de extremidade da atividade. `data.id` deve ser igual à ID de inscrição do caminho e `type` é `learningObjectInstanceEnrollment`.

### Campos de prova aceitos

| Campo | Tipo de JSON | Usar |
| --- | --- | --- |
| data.id | String | A mesma ID de inscrição de certificação externa retornada que o caminho |
| data.type | String | learningObjectInstanceEnrollment |
| data.attributes.url | String | URL de referência de arquivo do fluxo de trabalho de upload compatível |
| data.atributos.dataConcluído | Cadeia de carimbo de data/hora, opcional | Siga a política de data de conclusão permitida da certificação; use ISO-8601 se uma data de conclusão do aluno for fornecida |

As extensões de nome de arquivo com suporte para este fluxo de trabalho de prova são `pdf`, `doc`, `docx`, `png`, `jpeg`, `jpg`, `gif`, `mp4` e `mov`. Mantenha a extensão em minúsculas compatível e a referência esperada do fluxo de trabalho de upload. Não anexe texto de rastreamento nem edite informações de assinatura. A URL não são os bytes do arquivo.

### Resposta e confirmação

```json
{
  "data": {
    "id": "certification:2202_33002_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "url": "https://example.com/certificates/cloud-security-proof.pdf"
    }
  }
}
```

A resposta reduzida mostra o campo de URL de prova, não a aprovação da prova. Um URL retornado pode ser seguro ou ter uma apresentação diferente da referência enviada.

1. GET o mesmo registro novamente e inspecione seu URL de prova e o estado retornado.
2. **Administrador:** inspecione o registro de aluno/envio da certificação e o fluxo de trabalho de aprovação aplicável.
3. Não reporte a certificação como aprovada ou concluída apenas porque o PATCH retornou 200 ou ecoou um URL.
4. Omitir ou deixar `url` vazio pode deixar a prova inalterada. Sempre envie a referência pretendida não vazia e verifique-a por meio de uma nova leitura.

### Erros e verificações

| Condição | HTTP E Diagnóstico | Solução de problemas ordenada |
| --- | --- | --- |
| Incompatibilidade de caminho/corpo ou aluno | 400; BAD_REQUEST ou USER_MISMATCH | &#x200B;1. Desenvolvedor: use a inscrição do aluno atual e faça com que data.id seja igual à ID do caminho. 2. Desenvolvedor: não use uma certificação raiz, OA ou ID de instância como inscrição. 3. Administrador de integração: verifique o contexto de usuário do token se o aluno pretendido for diferente. |
| Certificação não externa ou inscrição ausente | 400; BAD_REQUEST | &#x200B;1. Desenvolvedor: use uma inscrição de certificação existente na lista de alunos. 2. Administrador: confirme a atribuição externa de emissor e aluno em Certificações. 3. Desenvolvedor: não envie um curso, programa ou alvo de ajuda de tarefa para este endpoint de prova. |
| Prova já enviada | 400; BAD_REQUEST; A prova de certificação já foi enviada | &#x200B;1. Desenvolvedor: GET a inscrição e inspecione sua prova/estado existente antes de repetir a gravação. 2. Administrador: inspecione o resultado real da revisão; use o fluxo de trabalho de envio rejeitado quando aplicável. 3. Desenvolvedor: não substitua nem duplique uma prova pendente/aprovada com tentativas cegas. |
| Referência de arquivo sem suporte ou data de conclusão inválida | 400; BAD_REQUEST ou INCORRECT_FIELD_VALUE | &#x200B;1. Desenvolvedor: use uma referência de arquivo carregado com suporte e uma data ISO-8601 válida quando fornecida. 2. Administrador: confirme a política de data de conclusão da certificação se uma data fornecida pelo aluno for planejada. 3. Desenvolvedor: nenhuma alteração de autor/interface corrige erros de entrada de URL/data; corrija-os antes de tentar novamente. |

### Classificação e inclusão de paginação

- **Paginação:** nenhuma.
- **Classificação:** nenhum parâmetro de classificação foi publicado; não adicione um.
- **Incluir:** não publicado no PATCH. Use os detalhes da inscrição do aluno e os relacionamentos suportados após a alteração.

### Verificações de solicitação comuns

Para erros de autenticação ou permissão, use o [Access And Tokens](#error-access). Para IDs, parâmetros ou JSON malformados, use o [Formato de Solicitação](#error-format). Para um erro de inclusão ou paginação, use [Incluir e paginar](#error-include). Estas seções de solução de problemas identificam o desenvolvedor e as verificações aplicáveis de Administrador de integração, Administrador ou Autor. Não repita uma solicitação incorreta inalterada.

## Ponto de Extremidade 23

**DELETE /enrollments/{id}**

**Finalidade:** cancelar inscrição do aluno atual.

### Disponibilidade e taxa

| Contexto | Disponibilidade e concessão OAuth | Taxa Publicada |
| --- | --- | --- |
| Aluno | `learner:write` | 10 rpm |
| Administrador | Não há suporte para esta operação | Não se aplica |

**Corpo da solicitação:** nenhum. Esta operação não tem corpo de solicitação JSON.

### Parâmetros

| Parâmetro | Localização | Tipo | Aluno | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `id` | Caminho | cadeia de caracteres | Obrigatório | Não publicado | ID de inscrição retornada por GET /enrollments para o aluno atual. |

### Cancelar inscrição do aluno conectado

**Permissão:** `learner:write`. **Corpo:** nenhum. Obtenha a ID de inscrição exata da lista/detalhe de inscrição do aluno atual e confirme a instância pretendida antes da remoção.

1. **Desenvolvedor:** leia a inscrição atual e seu vínculo de OA/instância.
2. **Administrador/Autor:** verifique a configuração de cancelamento de inscrição do aluno do treinamento e qualquer prazo de cancelamento de inscrição de instância. Um curso visível não é removível automaticamente.
3. Revise o estado atual. As inscrições de treinamento concluídas, expiradas, rejeitadas e prestes a expirar não são candidatos comuns de cancelamento de inscrição do aluno neste fluxo de trabalho.
4. Peça ao aluno para confirmar a remoção pretendida e envie o DELETE uma vez.

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
HTTP/1.1 200 OK
```

Um corpo vazio bem sucedido é normal. Não exija 204 ou tente analisar JSON quando o corpo estiver vazio. Essa ação não exclui o objeto de aprendizado ou a conta do usuário.

**Mais de uma inscrição no curso.** A instância na ID de inscrição seleciona o que foi removido. A remoção de uma inscrição adicional deixa a inscrição principal e as outras inscrições adicionais em vigor. Remover a inscrição principal enquanto houver inscrições adicionais promoverá uma delas para a primária. Liste as inscrições do aluno novamente com `includeMultiInstanceEnrollments=true` e substitua as IDs que você armazena. Consulte [Várias inscrições](#multi-enrollment).

### Confirmar o resultado

1. Leia a lista de inscrição do aluno para o tipo de OA relevante e inspecione o registro/estado e o diagnóstico de destino.
2. Se uma leitura de detalhes não retornar mais um registro utilizável, não exija um status de registro ausente universal; use a lista e a exibição do aluno da instância selecionada do administrador quando necessário.
3. Não presuma que o curso, o programa, a certificação e o histórico de ajuda de tarefa tenham semânticas de remoção idênticas. Em particular, a remoção da ajuda de tarefa do aluno não é o fluxo de trabalho de exclusão da ajuda de tarefa do administrador.
4. Após um tempo limite, confirme o estado atual antes de repetir o DELETE.

### Erros e verificações

| Condição | HTTP E Diagnóstico | Solução de problemas ordenada |
| --- | --- | --- |
| Proprietário incorreto ou ID de inscrição malformada | 400; USER_MISMATCH ou diagnóstico de entrada | &#x200B;1. Desenvolvedor: use uma ID de inscrição completa retornada para o aluno conectado. 2. Administrador de integração: verifique o contexto do token se o aluno errado foi autorizado. 3. Administrador/Autor: não altere o compartilhamento de público para ignorar a propriedade. |
| O cancelamento de inscrição do aluno não é permitido ou o estado impede | 400; BAD_REQUEST; Não é permitido cancelar inscrição no LO fornecido | &#x200B;1. Desenvolvedor: leia o estado de inscrição real antes de tentar a remoção. 2. Administrador/Autor: inspecione a configuração de cancelamento de inscrição no treinamento e a política relevante. 3. Administrador: use um fluxo de trabalho administrativo autorizado apropriado quando a remoção do aluno não for permitida; não ignore a regra da API do aluno. |
| Prazo de cancelamento da inscrição ultrapassado | 400; BAD_REQUEST; Prazo ultrapassado para cancelamento da inscrição | &#x200B;1. Desenvolvedor: confirme a instância selecionada e o contexto de inscrição atual. 2. Administrador/Autor: inspecione o prazo de cancelamento de inscrição dessa instância e a política de treinamento aprovada. 3. Desenvolvedor: não alterne as datas ou repita a mesma solicitação negada automaticamente. |
| OA, instância ou inscrição não está disponível | 400; OBJECT_DOESNT_EXIST, BAD_REQUEST ou DELETION_FAILED | &#x200B;1. Desenvolvedor: redescubra o registro atual do aluno e inspecione a resposta específica. 2. Administrador: confirme a atribuição do aluno e a instância selecionada. 3. Autor/administrador: verifique o ciclo de vida ou a substituição da instância/treinamento. |

### Classificação e inclusão de paginação

- **Paginação:** nenhuma no DELETE.
- **Classificação:** nenhum parâmetro de classificação foi publicado; não adicione um.
- **Incluir:** não publicado. Use as leituras de inscrição do aluno compatível/LO para confirmação; nenhum gráfico incluído é necessário para o sucesso.

### Verificações de solicitação comuns

Para erros de autenticação ou permissão, use o [Access And Tokens](#error-access). Para IDs, parâmetros ou JSON malformados, use o [Formato de Solicitação](#error-format). Para um erro de inclusão ou paginação, use [Incluir e paginar](#error-include). Estas seções de solução de problemas identificam o desenvolvedor e as verificações aplicáveis de Administrador de integração, Administrador ou Autor. Não repita uma solicitação incorreta inalterada.

## Ponto de Extremidade 24

**POST /enrollments/{id}/l1Feedback**

**Finalidade:** envie feedback L1.

### Disponibilidade e taxa

| Contexto | Disponibilidade e concessão OAuth | Taxa Publicada |
| --- | --- | --- |
| Aluno | `learner:write` | 15 rpm |
| Administrador | Não há suporte para esta operação | Não se aplica |

**Corpo da solicitação:** Objeto de feedback JSON:API-style necessário com as perguntas e a pontuação do formulário atual. Não envie uma classificação simples ou um objeto de progresso de inscrição.

### Parâmetros

| Parâmetro | Localização | Tipo | Aluno | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `id` | Caminho | cadeia de caracteres | Obrigatório | Não publicado | ID de inscrição retornada por GET /enrollments para o aluno atual. |
| `body` | Corpo | objeto JSON | Obrigatório | Não publicado | Corpo JSON descrito separadamente abaixo. Uma lista de campos de resposta não é uma lista de permissões de gravação. |

### Preparar as respostas da instância atual

**Permissão:** `learner:write`. **Tipos de OA suportados:** curso e Programa de Aprendizado. **Destino:** a inscrição qualificada concluída do aluno atual.

1. Obtenha a ID de inscrição e o vínculo entre o LO e a instância de `GET /enrollments` ou os detalhes da inscrição.
2. Recupere `GET /learningObjects/{loId}/instances/{loInstanceId}/l1Feedback` para essa instância exata.
3. **Administrador:** confirme se o feedback está habilitado e se o formulário pretendido está atribuído. Para um curso em um Programa de aprendizado, verifique as configurações aplicáveis de feedback do programa e da instância do curso.
4. O aluno deve atender às verificações de conclusão/aprovação da inscrição. Não envie um formulário apenas porque um aluno pode ver o curso.
5. Substitua o exemplo de ID de inscrição, ID/tipo de pergunta, resposta e pontuação pelos valores compatíveis do formulário atual. O exemplo de uma pergunta abaixo aplica-se apenas a um formulário de escala correspondente; não é um questionário universal ou fórmula de pontuação.

### Solicitação

```http
POST https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213/l1Feedback
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Amostra do corpo da solicitação (JSON)**

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "feedback",
    "attributes": {
      "questions": [
        {
          "answer": "8",
          "questionId": "1",
          "mandatory": true,
          "questionType": "scaleTen"
        }
      ],
      "score": 80
    }
  }
}
```

Mantenha `data.id` alinhado com o registro de caminho. Use `type=feedback` e os `attributes.questions` e `attributes.score` necessários. As respostas são strings nesta forma. Use o tipo retornado de cada pergunta e as configurações obrigatórias e de intervalo/texto; não invente IDs de pergunta ou assuma que cada formulário usa uma pergunta de dez pontos.

`score` são informações de feedback, não uma pontuação do quiz, classificação por estrelas ou uma instrução para marcar o curso como concluído. Não coloque um corpo de avaliação de estrelas aqui.

### Resposta e confirmação

```http
HTTP/1.1 204 No Content
```

A operação retorna 204 sem corpo, apesar da listagem gerada de 200 na referência. Não exija um recurso de feedback ou uma resposta JSON de inscrição.

1. Tratar 204 como uma resposta de envio aceita, não como permissão para enviar as mesmas respostas repetidamente.
2. **Administrador:** use a exibição/relatório de feedback N1 do treinamento e selecione a instância desejada para confirmar a resposta armazenada onde necessário.
3. O formulário GET as informações do formulário; não é um recebimento de envio separado nem uma promessa de devolver as respostas salvas do aluno.
4. Após um tempo limite ambíguo, confirme o resultado armazenado por meio do fluxo de trabalho aprovado do aluno/administrador antes de repetir o POST.

### Erros e verificações

| Condição | HTTP E Diagnóstico | Solução de problemas ordenada |
| --- | --- | --- |
| A inscrição pertence a outro aluno | 401; UNAUTHORIZED_ACCESS | &#x200B;1. Desenvolvedor: use a inscrição descoberta no token do aluno atual. 2. Administrador de integração: confirme o contexto de usuário do token se o aluno pretendido for diferente. 3. Administrador/Autor: nenhuma configuração do catálogo substitui a propriedade de um envio de feedback. |
| Não inscrito, não concluído ou feedback não aplicável | 400; BAD_REQUEST | &#x200B;1. Desenvolvedor: leia o estado de inscrição, a conclusão/aprovação e a ligação da instância. 2. Administrador: inspecione o aluno nesse curso/programa e na instância selecionada. 3. Administrador: verifique as regras de feedback do programa/curso onde o curso pertence a um programa de aprendizado. |
| Feedback desativado ou formulário não disponível | 400; BAD_REQUEST ou OBJECT_DOESNT_EXIST | &#x200B;1. Desenvolvedor: GET o formulário atual novamente para a mesma instância. 2. Administrador: ative/verifique o formulário de feedback da instância atribuída na interface do usuário de feedback aplicável. 3. Desenvolvedor: reconstrua o corpo da resposta a partir desse formulário; não fabrique perguntas. |
| Respostas inválidas ou comentários já fornecidos | 400; diagnóstico de entrada/feedback | &#x200B;1. Desenvolvedor: mantenha a resposta exata e compare IDs/tipos de perguntas, respostas necessárias e a pontuação fornecida com o formulário atual. 2. Administrador: inspecione a resposta/formulário armazenado para a instância antes de uma nova tentativa. 3. Desenvolvedor: não altere um sinalizador obrigatório no corpo para fugir do questionário configurado. |

### Classificação e inclusão de paginação

- **Paginação:** nenhuma.
- **Classificação:** nenhum parâmetro de classificação foi publicado; não adicione um.
- **Incluir:** não publicado no envio. O formulário atual é recuperado separadamente; o corpo do POST bem-sucedido está vazio.

### Verificações de solicitação comuns

Para erros de autenticação ou permissão, use o [Access And Tokens](#error-access). Para IDs, parâmetros ou JSON malformados, use o [Formato de Solicitação](#error-format). Para um erro de inclusão ou paginação, use [Incluir e paginar](#error-include). Estas seções de solução de problemas identificam o desenvolvedor e as verificações aplicáveis de Administrador de integração, Administrador ou Autor. Não repita uma solicitação incorreta inalterada.

## Ponto de Extremidade 25

**PATCH /enrollments/{id}/rate**

**Finalidade:** envie uma classificação por estrelas.

### Disponibilidade e taxa

| Contexto | Disponibilidade e concessão OAuth | Taxa Publicada |
| --- | --- | --- |
| Aluno | `learner:write` | 10 rpm |
| Administrador | Não há suporte para esta operação | Não se aplica |

**Corpo da solicitação:** objeto JSON simples obrigatório com classificação de inteiro de 1 a 5.

### Parâmetros

| Parâmetro | Localização | Tipo | Aluno | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `id` | Caminho | cadeia de caracteres | Obrigatório | Não publicado | ID de inscrição retornada por GET /enrollments para o aluno atual. |
| `body` | Corpo | objeto JSON | Obrigatório | Não publicado | Corpo JSON descrito separadamente abaixo. Uma lista de campos de resposta não é uma lista de permissões de gravação. |

### Avaliar um curso ou programa de aprendizado

**Permissão:** `learner:write`. O aluno deve ter uma inscrição válida em um curso ou programa de aprendizado. A conclusão não é necessária apenas para enviar uma classificação por estrelas. O **administrador** confirma que a configuração de classificação relevante está habilitada para a experiência do aluno.

Obtenha a ID de inscrição na lista/detalhe de inscrição do aluno. Substitua-o abaixo e escolha um número inteiro de 1 a 5.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213/rate
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Amostra do corpo da solicitação (JSON)**

```json
{
  "rating": 4
}
```

Use um objeto simples: sem wrapper `data`, `attributes` ou `type`. Um valor fracional, cadeia de caracteres ou valor fora de 1 a 5 não é uma classificação suportada. Esta operação não oferece suporte para certificação e classificação de ajuda de tarefa.

### Resposta e confirmação

```json
{}
```

Um objeto vazio pode ser um resultado bem-sucedido. Se `awardedPoints` for retornado, ele descreverá pontos dessa ação; não assuma cada classificação, conceda pontos ou retorne um recurso de inscrição.

1. Recupere a inscrição do aluno e inspecione `attributes.rating` quando retornado na configuração de classificação.
2. Leia a classificação agregada retornada do OA separadamente se o aplicativo exibir médias/contagens; uma classificação de aluno e uma média do OA são valores diferentes.
3. O aluno pode enviar uma classificação atualizada por meio do fluxo de trabalho compatível. Não publique várias alterações como uma estratégia de tempo limite esgotado sem ler o resultado atual.
4. **Administrador:** inspecione a configuração de classificação da conta se a interface do aluno não mostrar classificações. Não altere as configurações de feedback L1 para reparar uma solicitação de classificação por estrelas.

### Erros e verificações

| Condição | HTTP E Diagnóstico | Solução de problemas ordenada |
| --- | --- | --- |
| Tipo de OA incorreto, proprietário ou inscrição inválida | 400; INCORRECT_FIELD_VALUE ou USER_MISMATCH | &#x200B;1. Desenvolvedor: use a ID de inscrição do curso/programa do aluno atual, não uma ID do OA ou outro registro do aluno. 2. Administrador: inspecione a atribuição pretendida de aluno/instância se a inscrição estiver ausente. 3. Administrador de integração: verifique o contexto de usuário do token quando o aluno errado estiver autorizado. |
| Classificação ausente, não inteira ou fora do intervalo | 400; INCORRECT_FIELD_VALUE ou diagnóstico de entrada | &#x200B;1. Desenvolvedor: envie um objeto JSON simples contendo uma classificação de inteiros de 1 a 5. 2. Desenvolvedor: não envie nulo, um número entre aspas, uma fração ou um corpo de pontuação L1. 3. Administrador/Autor: nenhuma alteração da interface corrige a forma JSON ou o intervalo numérico. |
| Classificação não exibida após uma solicitação bem-sucedida | Problema no campo de apresentação ou resposta, não falha automática de solicitação | &#x200B;1. Desenvolvedor: leia a inscrição e diferencie a classificação individual dos valores agregados do OA. 2. Administrador: verifique a configuração de classificação por estrelas da conta. 3. Desenvolvedor: não reivindique pontos concedidos ou exiba um agregado fabricado. |

### Classificação e inclusão de paginação

- **Paginação:** nenhuma.
- **Classificação:** nenhum parâmetro de classificação foi publicado; não adicione um.
- **Incluir:** não publicado. Use o registro e os GETs do LO para inspecionar dados de classificação individuais e agregados.

### Verificações de solicitação comuns

Para erros de autenticação ou permissão, use o [Access And Tokens](#error-access). Para IDs, parâmetros ou JSON malformados, use o [Formato de Solicitação](#error-format). Para um erro de inclusão ou paginação, use [Incluir e paginar](#error-include). Estas seções de solução de problemas identificam o desenvolvedor e as verificações aplicáveis de Administrador de integração, Administrador ou Autor. Não repita uma solicitação incorreta inalterada.

## Ponto de Extremidade 26

**GET /enrollments/{id}/waitlistPosition**

**Finalidade:** recupera uma posição de lista de espera.

### Disponibilidade e taxa

| Contexto | Disponibilidade e concessão OAuth | Taxa Publicada |
| --- | --- | --- |
| Aluno | `learner:read` | 15 rpm |
| Administrador | Não há suporte para esta operação | Não se aplica |

**Corpo da solicitação:** nenhum. Esta operação não tem corpo de solicitação JSON.

### Parâmetros

| Parâmetro | Localização | Tipo | Aluno | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `id` | Caminho | cadeia de caracteres | Obrigatório | Não publicado | ID de inscrição retornada por GET /enrollments para o aluno atual. |

### Solicitar a posição de inscrição no curso

Obtenha a ID de inscrição do curso do aluno atual de `GET /enrollments` ou detalhe. Inspect seu estado ao exibir uma lista de espera do curso; não substitua o curso ou a ID da instância.

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213/waitlistPosition
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
HTTP/1.1 200 OK

2
```

O corpo é um texto numérico bruto, não `data`, uma inscrição ou um objeto JSON:API. O valor de exemplo é ilustrativo; não derive o movimento da fila ou um tempo de inscrição garantido de uma posição.

### Tratar -1 como uma pesquisa inconclusiva

Falhas de validação, propriedade e pesquisa dentro deste fluxo de trabalho podem retornar `-1` com HTTP 200. Não rotular cada `-1` como não em lista de espera, zero usuários em espera ou uma inscrição válida confirmada. Mantenha-a como uma posição indisponível/inconclusiva até que o contexto de inscrição correto seja confirmado.

1. **Desenvolvedor:** recupere a inscrição do aluno novamente, confirme o chamador e compare o vínculo de OA/instância.
2. **Administrador:** inspecione **Cursos > curso selecionado > Lista de espera** e a instância selecionada/aluno quando um resultado de lista de espera precisar de investigação.
3. **Administrador:** verifique o status de inscrição/espera atual e a configuração de estação de instância/lista de espera.
4. **Desenvolvedor:** preserve uma posição inconclusiva como distinta de uma posição de fila numérica confirmada. Nunca substitua zero ou um registro bem-sucedido fabricado.

### Erros e verificações

| Condição | HTTP E Diagnóstico | Solução de problemas ordenada |
| --- | --- | --- |
| Raw -1 ou um corpo vazio/não numérico inesperado | 200 ainda pode ser inconclusivo; a pesquisa/validação pode falhar | &#x200B;1. Desenvolvedor: use a ID de inscrição do aluno atual exata e analise o corpo como o resultado numérico documentado. 2. Administrador: inspecione o aluno e a instância do curso selecionada na Lista de espera/Alunos. 3. Desenvolvedor: mostrar uma posição indisponível quando não puder ser confirmada; não inferir nenhuma lista de espera. |
| Falha na autenticação | 401 para diagnóstico de autorização | &#x200B;1. Desenvolvedor: confirme o token e o host regional. 2. Administrador de integração: verifique a concessão de leitura do aluno e o usuário autorizado. 3. Administrador/Autor: nenhuma configuração de treinamento corrige um token inválido ou expirado. |

### Classificação e inclusão de paginação

- **Paginação:** nenhuma; uma pesquisa de posição.
- **Classificação:** nenhum parâmetro de classificação foi publicado; não adicione um.
- **Incluir:** não publicado. Use os detalhes da inscrição do aluno separadamente para o estado da inscrição e os relacionamentos.

### Verificações de solicitação comuns

Para erros de autenticação ou permissão, use o [Access And Tokens](#error-access). Para IDs, parâmetros ou JSON malformados, use o [Formato de Solicitação](#error-format). Para um erro de inclusão ou paginação, use [Incluir e paginar](#error-include). Estas seções de solução de problemas identificam o desenvolvedor e as verificações aplicáveis de Administrador de integração, Administrador ou Autor. Não repita uma solicitação incorreta inalterada.

## Ponto de Extremidade 27

**GET /users/{id}/enrollments**

**Finalidade:** liste as inscrições para um aluno selecionado pelo administrador.

### Disponibilidade e taxa

| Contexto | Disponibilidade e concessão OAuth | Taxa Publicada |
| --- | --- | --- |
| Aluno | Não há suporte para esta operação | Não se aplica |
| Administrador | `admin:read` | 500 rph |

**Corpo da solicitação:** nenhum. Esta operação não tem corpo de solicitação JSON.

### Parâmetros

| Parâmetro | Localização | Tipo | Aluno | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `include` | Consulta | cadeia de caracteres | Não publicado | Opcional | Caminhos de recursos relacionados. Use os caminhos específicos de função neste ponto de extremidade e na Seção 5. |
| `id` | Caminho | cadeia de caracteres | Não publicado | Obrigatório | Identificação de usuário do aluno de destino a partir de um resultado autorizado de GET /users; não uma identificação de inscrição. |
| `page[cursor]` | Consulta | cadeia de caracteres | Não publicado | Opcional | Continuação retornada pelo pedido anterior. Omitir na primeira solicitação; manter função, filtros, classificação e inclusões inalteradas. |
| `page[limit]` | Consulta | número inteiro | Não publicado | Opcional; padrão `10` | Tamanho da página: padrão 10; máximo 10 com uma inclusão não vazia e 100 sem inclusão. Use 10 em exemplos. |
| `filter.loTypes` | Consulta | Cadeias de caracteres separadas por vírgula | Não publicado | Opcional; padrão `"course"`; permitido: `course`, `learningProgram`, `jobAid`, `certification` | Escolha o filtro com base no tipo de objeto de aprendizado. |
| `filter.states` | Consulta | cadeia de caracteres | Não publicado | Opcional; permitido: `active` | Selecione Ativo para obter apenas inscrições ativas |
| `sort` | Consulta | cadeia de caracteres | Não publicado | Opcional; padrão `"dateEnrolled"`; permitido: `dateEnrolled`, `-dateEnrolled` | Escolha o tipo de classificação a ser aplicado aos resultados. A classificação com base na pontuação de recomendação será aplicável somente a LOs habilitados para PRL |

### Selecionar o aluno de destino

Use `admin:read` e uma ID de usuário retornada por uma solicitação `GET /users` autorizada. A ID do usuário de destino não é um curso, endereço de email ou ID de inscrição. Os tokens do aluno não obtêm acesso a esse caminho substituindo sua própria ID de usuário.

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course&page[limit]=10&sort=dateEnrolled
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": [
    {
      "id": "course:77341_88001_48213",
      "type": "learningObjectInstanceEnrollment",
      "attributes": {
        "state": "ENROLLED",
        "dateEnrolled": "2026-10-15T10:00:00.000Z",
        "progressPercent": 0
      },
      "relationships": {
        "learner": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "learningObject": {
          "data": {
            "id": "course:77341",
            "type": "learningObject"
          }
        },
        "loInstance": {
          "data": {
            "id": "course:77341_88001",
            "type": "learningObjectInstance"
          }
        }
      }
    }
  ]
}
```

O tipo de OA padrão é `course`. Para solicitar outros tipos compatíveis, defina o filtro deliberadamente:

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course,learningProgram,certification,jobAid&page[limit]=10&sort=-dateEnrolled
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

A lista de administradores publica menos filtros de consulta do que a lista de alunos. Não copie os controles de prazo/conclusão/hierarquia do aluno nele. `filter.states=active` diz respeito a inscrições no curso ativo; não o trate como um filtro de estado genérico de forma livre para todos os tipos de OA.

Para cursos com várias inscrições, a lista de administradores comuns retorna inscrições principais. Não é uma exportação de várias inscrições completa. Reter IDs de inscrição de ações de atribuição e usar o ponto de extremidade de detalhes de inscrição do administrador para inspecionar uma inscrição adicional específica.

### Expandir aprendizado relacionado

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course&page[limit]=10&sort=dateEnrolled&include=learningObject
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course&page[limit]=10&sort=dateEnrolled&include=learningObject,loInstance.badge
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Resolva a ligação entre `learningObject` e `loInstance` da inscrição de destino por tipo e ID. Uma medalha de instância configurada não prova que o aluno de destino a ganhou; inspecione um registro real de `learnerBadge` quando um prêmio for necessário.

### Erros e verificações

| Condição | HTTP E Diagnóstico | Solução de problemas ordenada |
| --- | --- | --- |
| Falha de autenticação ou função | 401 para diagnóstico de autorização | &#x200B;1. Desenvolvedor: use um token de contexto de administrador para este caminho. 2. Administrador de integração: verifique a concessão de leitura do administrador e a região da conta nos Aplicativos. 3. Administrador: confirme se a integração está autorizada para a conta de destino; o autor não pode alterar concessões OAuth. |
| Filtro, tamanho de página, cursor ou inclusão inválidos | 400; entrada, PAGE_LIMIT_OVER_MAX ou diagnóstico de caminho de modelo | &#x200B;1. Desenvolvedor: use apenas o conjunto de parâmetros do administrador e o tamanho de página 10 para inclusões. 2. Desenvolvedor: inicie uma nova primeira página após alterar o aluno de destino, os filtros ou a inclusão. 3. Administrador/Autor: nenhuma configuração de treinamento corrige uma consulta ou nome de relacionamento inválido. |
| Nenhuma inscrição esperada no resultado | 200; nenhuma inscrição retornada correspondente | &#x200B;1. Desenvolvedor: verifique o usuário, a conta e os tipos de objeto de aprendizado exatos e a continuação retornada. 2. Administrador: inspecione o aluno de destino e o treinamento/instância selecionado em Alunos. 3. Autor/administrador: verifique o ciclo de vida e o contexto da atribuição real; não conclua que o aluno não tem histórico de aprendizado em uma primeira página somente do curso. |

### Classificação e inclusão de paginação

- **Paginação:** cursor. Omita o [cursor] da página primeiro e mantenha o mesmo aluno de destino, tipos de objeto de aprendizado, filtros, classificação e inclusão ao continuar.
- **Classificação:** dateEnroll por padrão ou -dateEnroll. A dueDate do aluno não é uma classificação publicada aqui.
- **Incluir:** somente administrador. Comece com learningObject, depois loInstance.badge. Use o vínculo de inscrição exato em vez de uma instância padrão do LO.

### Verificações de solicitação comuns

Para erros de autenticação ou permissão, use o [Access And Tokens](#error-access). Para IDs, parâmetros ou JSON malformados, use o [Formato de Solicitação](#error-format). Para um erro de inclusão ou paginação, use [Incluir e paginar](#error-include). Estas seções de solução de problemas identificam o desenvolvedor e as verificações aplicáveis de Administrador de integração, Administrador ou Autor. Não repita uma solicitação incorreta inalterada.

## Ponto de Extremidade 28

**POST /users/{id}/enrollments**

**Finalidade:** inscrever um aluno como administrador.

### Disponibilidade e taxa

| Contexto | Disponibilidade e concessão OAuth | Taxa Publicada |
| --- | --- | --- |
| Aluno | Não há suporte para esta operação | Não se aplica |
| Administrador | `admin:write` | Nenhuma taxa por operação publicada |

**Corpo da solicitação:** **Nenhum corpo.** Forneça o usuário de destino no caminho e loId, loInstanceId e a opção deliberada de várias inscrições no curso nos parâmetros de consulta.

### Parâmetros

| Parâmetro | Localização | Tipo | Aluno | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `id` | Caminho | cadeia de caracteres | Não publicado | Obrigatório | Identificação de usuário do aluno de destino a partir de um resultado autorizado de GET /users; não uma identificação de inscrição. |
| `loId` | Consulta | cadeia de caracteres | Não publicado | Obrigatório | ID de OA pública de GET /learningObjects. Consulte os tipos e pré-requisitos do LO suportados abaixo. |
| `loInstanceId` | Consulta | cadeia de caracteres | Não publicado | Obrigatório | ID da instância do detalhe do OA com include=instâncias. Selecione uma instância do mesmo OA. |
| `allowMultiEnrollment` | Consulta | booleano | Não publicado | Opcional; padrão `false` | Opção de várias inscrições no curso; o padrão é false quando omitido. Incluí-lo explicitamente. Isso não substitui o curso ou a política da conta. |

### Preparar uma atribuição de administrador

**Permissão:** `admin:write`. **Corpo:** nenhum. Isso é somente consulta, inclusive quando um Programa de Aprendizado é flexível. Não envie o mapa de seleção `enroll` do aluno aqui.

1. Obtenha a ID de usuário de destino da descoberta de usuário administrador autorizado.
2. Obtenha o ID do LO e suas IDs de instância usando solicitações de LO/detalhe do administrador. Selecione o treinamento e a instância desejados, não uma ID de inscrição ou um padrão adivinhado.
3. **Administrador:** verifique o aluno, a política de atribuição, a instância pretendida, os prazos e a capacidade. O **Autor** confirma o conteúdo publicado e a configuração relevante de pré-requisitos/módulo.
4. Verifique se há uma inscrição existente antes de uma nova atribuição.
5. Escolha `allowMultiEnrollment` explicitamente para um curso. Seu padrão é false quando omitido, embora a referência marque o campo obrigatório. Ele não substitui a política da conta/curso e não é uma regra geral para todos os tipos de OA. Para adicionar uma inscrição em uma segunda instância de um aluno que já tenha uma inscrição primária em outra instância, envie `allowMultiEnrollment=true`; com a `false` padrão, essa solicitação é rejeitada. Consulte [Várias inscrições](#multi-enrollment).

### Solicitação: nenhum corpo

Substitua todas as três IDs. Mantenha o corpo vazio.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?loId=course:77341&loInstanceId=course:77341_88001&allowMultiEnrollment=false
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Resposta ilustrativa

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "state": "ENROLLED",
      "dateEnrolled": "2026-10-15T10:00:00.000Z",
      "progressPercent": 0
    },
    "relationships": {
      "learner": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "learningObject": {
        "data": {
          "id": "course:77341",
          "type": "learningObject"
        }
      },
      "loInstance": {
        "data": {
          "id": "course:77341_88001",
          "type": "learningObjectInstance"
        }
      }
    }
  }
}
```

Uma inscrição válida de um curso existente pode ser retornada. O HTTP 200 sozinho não prova que uma nova atribuição foi criada, que uma nova inscrição múltipla ocorreu ou que o progresso do aluno foi redefinido. Preservar a ID de inscrição retornada real.

### Confirmar o resultado

1. Leu `GET /users/{id}/enrollments/{enrollmentId}` usando o usuário de destino e retornou a ID de inscrição.
2. Inspect `state`, `learningObject` e `loInstance`. A lista de administradores comuns retorna as inscrições no curso principal; compare as atribuições adicionais usando os IDs de inscrição retidos e o ponto de extremidade detalhado.
3. **Administrador:** verifique o aluno e a instância selecionada na página Alunos do treinamento.
4. Após um tempo limite, leia antes de repetir o POST. Mantenha o diário de ação separado da suposição de que 200 significa recém-criado.

### Erros e verificações

| Condição | HTTP E Diagnóstico | Solução de problemas ordenada |
| --- | --- | --- |
| Usuário de destino, OA ou valores de instância incorretos | 400; diagnóstico de entrada/registro | &#x200B;1. Desenvolvedor: redescubra todas as IDs na conta do administrador e use uma instância do mesmo LO. 2. Administrador: inspecione o aluno e a atribuição de instância/treinamento pretendidos. 3. Autor: confirme o conteúdo/ciclo de vida quando o treinamento selecionado não estiver disponível. |
| Diretiva de registro, estado de instância ou atribuição de blocos de capacidade | 400; diagnóstico de inscrição específico | &#x200B;1. Desenvolvedor: mantenha e leia a resposta limpa completa. 2. Administrador: inspecione a instância, o aluno, as configurações de vaga/prazo e a política de atribuição. 3. Autor/administrador: confirme o conteúdo publicado e os pré-requisitos aplicáveis antes de uma solicitação corrigida. |
| A inscrição adicional não foi criada | 400; CREATION_FAILED com `errorId` ERROR_LEARNER_ALREADY_ENROLLED, ERROR_CRS_DOESNT_SUPPORT_ME ou ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE | &#x200B;1. Desenvolvedor: leia `errorId` e `source.info`, depois liste as inscrições do usuário de destino. 2. Desenvolvedor: envie `allowMultiEnrollment=true` somente quando uma inscrição adicional for planejada; o padrão é `false`. 3. Administrador/Autor: verifique as configurações de várias inscrições no curso e na conta e o estado da inscrição principal. Consulte [Erros de várias inscrições](#multi-enrollment-errors). |
| Resultado ambíguo ou atribuição repetida | A inscrição retornada pode já existir | &#x200B;1. Desenvolvedor: GET/list as inscrições do usuário alvo antes de outro POST. 2. Administrador: confirme a instância pretendida e se a inscrição múltipla está configurada para o curso. 3. Desenvolvedor: não inferir uma nova atribuição ou redefinição de andamento apenas a partir de um status bem-sucedido. |

### Classificação e inclusão de paginação

- **Paginação:** nenhuma no POST. Confirme uma atribuição adicional usando sua ID de inscrição retornada; a lista de administradores comuns não é um inventário completo de várias inscrições.
- **Classificação:** nenhum parâmetro de classificação foi publicado; não adicione um.
- **Incluir:** não publicado na criação. Leia a inscrição retornada pelo ponto de extremidade de detalhes do administrador depois.

### Verificações de solicitação comuns

Para erros de autenticação ou permissão, use o [Access And Tokens](#error-access). Para IDs, parâmetros ou JSON malformados, use o [Formato de Solicitação](#error-format). Para um erro de inclusão ou paginação, use [Incluir e paginar](#error-include). Estas seções de solução de problemas identificam o desenvolvedor e as verificações aplicáveis de Administrador de integração, Administrador ou Autor. Não repita uma solicitação incorreta inalterada.

## Ponto de Extremidade 29

**GET /users/{id}/enrollments/{enrollmentId}**

**Finalidade:** recupere uma inscrição selecionada pelo administrador.

### Disponibilidade e taxa

| Contexto | Disponibilidade e concessão OAuth | Taxa Publicada |
| --- | --- | --- |
| Aluno | Não há suporte para esta operação | Não se aplica |
| Administrador | `admin:read` | 500 rph |

**Corpo da solicitação:** nenhum. Esta operação não tem corpo de solicitação JSON.

### Parâmetros

| Parâmetro | Localização | Tipo | Aluno | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `include` | Consulta | cadeia de caracteres | Não publicado | Opcional | Caminhos de recursos relacionados. Use os caminhos específicos de função neste ponto de extremidade e na Seção 5. |
| `id` | Caminho | cadeia de caracteres | Não publicado | Obrigatório | Identificação de usuário do aluno de destino a partir de um resultado autorizado de GET /users; não uma identificação de inscrição. |
| `enrollmentId` | Caminho | cadeia de caracteres | Não publicado | Obrigatório | ID de inscrição retornada. Para caminhos do administrador, ele deve identificar o aluno de destino no URL. |

### Recuperar a inscrição do aluno de destino

Use a ID de usuário da descoberta de usuário de administrador autorizado e uma ID de inscrição retornada pela lista de inscrição desse usuário. Mantenha o usuário e o proprietário da inscrição consistentes. Uma ID de recurso não é permissão para ler entre contas.

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_88001_48213
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "state": "ENROLLED",
      "dateEnrolled": "2026-10-15T10:00:00.000Z",
      "progressPercent": 0
    },
    "relationships": {
      "learner": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "learningObject": {
        "data": {
          "id": "course:77341",
          "type": "learningObject"
        }
      },
      "loInstance": {
        "data": {
          "id": "course:77341_88001",
          "type": "learningObjectInstance"
        }
      }
    }
  }
}
```

A resposta é `learningObjectInstanceEnrollment`, não é um LO ou uma definição de instância. Leia o vínculo `learningObject` e `loInstance` da atribuição real, o estado, as datas e os campos aplicáveis. Não substitua a inscrição do proprietário do token de administrador ou a instância padrão do OA.

### Expandir a instância atribuída

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_88001_48213?include=loInstance
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_88001_48213?include=learningObject,loInstance.badge
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Resolver `data.relationships.loInstance.data` para o registro `learningObjectInstance` incluído. Siga `badge` para configuração, não uma credencial adquirida. Os campos relacionados publicados do modelo descrevem as formas de recursos disponíveis; a disponibilidade dos dados ainda segue as permissões específicas de inscrição e conta.

### Erros e verificações

| Condição | HTTP E Diagnóstico | Solução de problemas ordenada |
| --- | --- | --- |
| Diagnóstico USER_MISMATCH | 400; USER_MISMATCH quando retornado | &#x200B;1. Desenvolvedor: use a ID de usuário cuja lista de inscrição retornou a ID de inscrição. 2. Administrador: inspecione esse aluno e a instância/treinamento selecionado em vez do proprietário do token. 3. Desenvolvedor: mantenha o caminho e o proprietário consistentes; não use uma incompatibilidade como um mecanismo de descoberta. |
| Identificadores incorretos, dados ausentes ou inutilizáveis | 400 diagnóstico de entrada, ou nenhum dado de recurso utilizável | &#x200B;1. Desenvolvedor: inicie na lista de inscrição do usuário de destino e preserve a ID retornada. 2. Administrador: confirme a atribuição atual e a instância/ciclo de vida. 3. Desenvolvedor: inspecione o status, os dados e o diagnóstico em vez de exigir um 404 universal ou fabricar uma inscrição vazia. |
| Inclusão inválida ou profundidade de inclusão excessiva | 400; diagnóstico de caminho de modelo | &#x200B;1. Desenvolvedor: comece com loInstance, depois estenda para loInstance.badge conforme necessário. 2. Desenvolvedor: use nomes de relacionamento e no máximo sete segmentos por caminho. 3. Administrador/Autor: verifique a configuração relevante da medalha/instância somente depois que o caminho for válido. |

### Classificação e inclusão de paginação

- **Paginação:** nenhuma; inscrição única.
- **Classificação:** nenhum parâmetro de classificação foi publicado; não adicione um.
- **Incluir:** somente administrador. As opções Clean read, loInstance e loInstance.badge são exibidas. Use os relacionamentos de inscrição de destino, não uma inscrição principal de aluno genérico.

### Verificações de solicitação comuns

Para erros de autenticação ou permissão, use o [Access And Tokens](#error-access). Para IDs, parâmetros ou JSON malformados, use o [Formato de Solicitação](#error-format). Para um erro de inclusão ou paginação, use [Incluir e paginar](#error-include). Estas seções de solução de problemas identificam o desenvolvedor e as verificações aplicáveis de Administrador de integração, Administrador ou Autor. Não repita uma solicitação incorreta inalterada.

## Ponto de Extremidade 30

**PATCH /users/{id}/enrollments/{enrollmentId}**

**Finalidade:** atualize a data de término do acesso ao conteúdo do curso.

### Disponibilidade e taxa

| Contexto | Disponibilidade e concessão OAuth | Taxa Publicada |
| --- | --- | --- |
| Aluno | Não há suporte para esta operação | Não se aplica |
| Administrador | `admin:write` | Nenhuma taxa por operação publicada |

**Corpo da solicitação:** JSON obrigatório:API-style objeto de inscrição do curso com data.id e attributes.lastAccessDate correspondentes.

### Parâmetros

| Parâmetro | Localização | Tipo | Aluno | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `id` | Caminho | cadeia de caracteres | Não publicado | Obrigatório | Identificação de usuário do aluno de destino a partir de um resultado autorizado de GET /users; não uma identificação de inscrição. |
| `enrollmentId` | Caminho | cadeia de caracteres | Não publicado | Obrigatório | ID de inscrição retornada. Para caminhos do administrador, ele deve identificar o aluno de destino no URL. |
| `body` | Corpo | objeto JSON | Não publicado | Obrigatório | Corpo JSON descrito separadamente abaixo. Uma lista de campos de resposta não é uma lista de permissões de gravação. |

### Atualizar somente a data de término do acesso ao conteúdo do curso

**Permissão:** `admin:write`. **Tipo de OA suportado:** curso. O campo público `lastAccessDate` é a **data de término do acesso ao conteúdo**, não o horário da última atividade do aluno. Esta ação não é um PATCH de progresso geral, pontuação, estado, prazo ou switch de instância.

1. Obtenha a ID de usuário de destino da descoberta de usuário administrador e a ID de inscrição do curso da lista de inscrição/detalhe desse usuário.
2. Leia a inscrição atual e verifique seu curso e instância.
3. **Administrador:** confirme o período de acesso ao conteúdo aprovado para essa instância de aluno/curso. **O autor** não altera as concessões de aplicativo nem usa esta API para ignorar a política.
4. Substitua as IDs de usuário/inscrição e o carimbo de data/hora de exemplo. Manter `data.id` exatamente igual à ID de inscrição de caminho.
5. Use um carimbo de data/hora ISO-8601 válido até `2038-01-19T03:14:07.000Z`. Valide a data localmente antes de enviar.

### Solicitação

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_88001_48213
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Amostra do corpo da solicitação (JSON)**

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "lastAccessDate": "2027-01-31T23:59:59.000Z"
    }
  }
}
```

Não adicione `progressPercent`, `score`, `hasPassed`, `state`, `completionDeadline` ou outros campos que esperam uma atualização de progresso. Outros campos analisados não se tornam graváveis apenas porque aparecem em GET ou em uma ampla amostra de modelo.

### Resposta e confirmação

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "state": "ENROLLED",
      "lastAccessDate": "2027-01-31T23:59:59.000Z"
    },
    "relationships": {
      "learner": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "learningObject": {
        "data": {
          "id": "course:77341",
          "type": "learningObject"
        }
      },
      "loInstance": {
        "data": {
          "id": "course:77341_88001",
          "type": "learningObjectInstance"
        }
      }
    }
  }
}
```

1. GET o mesmo registro selecionado pelo administrador depois do PATCH.
2. Compare o `attributes.lastAccessDate` retornado com a data de término de acesso pretendida.
3. Confirme se o vínculo usuário/curso/instância de destino ainda é a atribuição pretendida. Não interprete a gravação como conclusão, correção ou uma opção de ocorrência.
4. **Administrador:** inspecione a política de atribuição/acesso de conteúdo do aluno se o comportamento de acesso resultante precisar de investigação.

### Erros e verificações

| Condição | HTTP E Diagnóstico | Solução de problemas ordenada |
| --- | --- | --- |
| Corpo/ID/data ausente ou malformado | 400; diagnóstico de campo/entrada; lastAccessDate não pode ser deixado em branco quando aplicável | &#x200B;1. Desenvolvedor: envie data.id, o tipo de inscrição correto e um ISO-8601 lastAccessDate não vazio. 2. Desenvolvedor: iguale as IDs de corpo e caminho e preserve o usuário de destino. 3. Administrador/Autor: nenhuma alteração da interface altera o JSON malformado ou uma data ausente. |
| A data de acesso está além do limite suportado | 400; BAD_REQUEST; Verificar data_de_acesso. | &#x200B;1. Desenvolvedor: use um carimbo de data/hora válido em ou antes de 2038-01-19T03:14:07.000Z. 2. Administrador: concorde com o período de acesso permitido pretendido em vez de substituir um valor arbitrário para o futuro distante. 3. Desenvolvedor: leia novamente o campo após uma solicitação corrigida. |
| Inscrição fora do curso | 400; BAD_REQUEST; atualizações de learningProgram, certificação e inscrição no jobAid não são permitidas aqui | &#x200B;1. Desenvolvedor: confirme o tipo de OA da inscrição de destino. 2. Administrador: use o fluxo de trabalho de produto suportado apropriado para esse tipo de treinamento. 3. Desenvolvedor: não altere o prefixo ou reutilize um exemplo de curso para outro tipo de OA. |
| O usuário de destino não corresponde ao proprietário da inscrição | 400; USER_MISMATCH | &#x200B;1. Desenvolvedor: recupere a inscrição por meio da lista/detalhe de usuário pretendido. 2. Administrador: confirme a atribuição do aluno. 3. Desenvolvedor: mantenha o usuário do URL, a ID de inscrição e a ID de corpo alinhados antes de tentar novamente. |

### Classificação e inclusão de paginação

- **Paginação:** nenhuma.
- **Classificação:** nenhum parâmetro de classificação foi publicado; não adicione um.
- **Incluir:** não publicado no PATCH. Use a GET de inscrição do administrador para verificar a data de término do acesso.

### Verificações de solicitação comuns

Para erros de autenticação ou permissão, use o [Access And Tokens](#error-access). Para IDs, parâmetros ou JSON malformados, use o [Formato de Solicitação](#error-format). Para um erro de inclusão ou paginação, use [Incluir e paginar](#error-include). Estas seções de solução de problemas identificam o desenvolvedor e as verificações aplicáveis de Administrador de integração, Administrador ou Autor. Não repita uma solicitação incorreta inalterada.

## Ponto de Extremidade 31

**DELETE /users/{id}/enrollments/{enrollmentId}**

**Finalidade:** cancelar a inscrição de um aluno como administrador.

### Disponibilidade e taxa

| Contexto | Disponibilidade e concessão OAuth | Taxa Publicada |
| --- | --- | --- |
| Aluno | Não há suporte para esta operação | Não se aplica |
| Administrador | `admin:write` | Nenhuma taxa por operação publicada |

**Corpo da solicitação:** nenhum. Esta operação não tem corpo de solicitação JSON.

### Parâmetros

| Parâmetro | Localização | Tipo | Aluno | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `id` | Caminho | cadeia de caracteres | Não publicado | Obrigatório | Identificação de usuário do aluno de destino a partir de um resultado autorizado de GET /users; não uma identificação de inscrição. |
| `enrollmentId` | Caminho | cadeia de caracteres | Não publicado | Obrigatório | ID de inscrição retornada. Para caminhos do administrador, ele deve identificar o aluno de destino no URL. |

### Remover uma inscrição selecionada pelo administrador

**Permissão:** `admin:write`. **Corpo:** nenhum. Obtenha as IDs de usuário e inscrição da descoberta de administrador autorizado; confirme seu relacionamento antes da remoção.

1. Leia a inscrição de destino e seu curso/programa/certificação, a instância selecionada e o estado atual.
2. **Administrador:** confirme a solicitação de remoção aprovada e o aluno pretendido na página Alunos do treinamento.
3. Envie este DELETE somente para uma inscrição de treinamento com suporte. O cancelamento de inscrição de ajuda de tarefa do administrador foi rejeitado por esta operação.
4. Mantenha um registro do usuário/inscrição pretendido e leia o resultado antes de decidir se deseja repetir uma solicitação expirada.

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_88001_48213
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
HTTP/1.1 200 OK
```

Nenhum corpo JSON é necessário mediante solicitação ou resposta bem-sucedida. Não assuma 204 apenas porque outro DELETE ALM o usa. Esta ação não exclui a conta do aluno ou a definição de treinamento.

### Confirmar o resultado

1. Leia/liste as inscrições do usuário para o tipo de objeto de aprendizado relevante e inspecione o estado/dados e o diagnóstico retornados.
2. **Administrador:** inspecione a página Alunos do treinamento selecionado e a instância pretendida.
3. Tratar os detalhes ausentes, os dados históricos e uma leitura com falha de maneira diferente; não exigir um status universal de registro ausente para cada tipo de treinamento.
4. Uma ação de remoção de ajuda de tarefa do aluno em outro lugar não é evidência de que um token de administrador possa remover uma ajuda de tarefa aqui.

### Erros e verificações

| Condição | HTTP E Diagnóstico | Solução de problemas ordenada |
| --- | --- | --- |
| Incompatibilidade de usuário/inscrição de destino | 400; USER_MISMATCH | &#x200B;1. Desenvolvedor: obtenha a inscrição por meio dessa lista de usuários de destino e mantenha o usuário do caminho consistente. 2. Administrador: inspecione a atribuição de aluno pretendida, não o proprietário do token de integração. 3. Desenvolvedor: corrija os identificadores antes de outra DELETE. |
| Objetivo da ajuda de tarefa | 400; BAD_REQUEST; cancelamento de inscrição de ajuda de tarefa de administrador foi rejeitado | &#x200B;1. Desenvolvedor: não envie uma inscrição de ajuda de tarefa para esta operação do administrador. 2. Administrador: use o fluxo de trabalho de produto de ajuda de tarefa compatível relevante; não exclua o conteúdo para simular o cancelamento da inscrição. 3. Desenvolvedor: não copie a semântica da ajuda de tarefa do aluno para o administrador. |
| O registro ou a política impede a remoção | 400; diagnóstico específico de cancelamento de registro/entrada | &#x200B;1. Desenvolvedor: mantenha a resposta limpa completa e leia a atribuição de destino atual. 2. Administrador: inspecione o aluno, a instância de treinamento e a política de remoção aprovada. 3. Autor/Administrador: confirme o ciclo de vida quando o treinamento/instância tiver sido substituído ou desativado; não tente novamente. |

### Classificação e inclusão de paginação

- **Paginação:** nenhuma no DELETE.
- **Classificação:** nenhum parâmetro de classificação foi publicado; não adicione um.
- **Incluir:** não publicado. Use leituras de inscrição de administrador com suporte para confirmação; nenhum gráfico de resposta incluído é necessário.

### Verificações de solicitação comuns

Para erros de autenticação ou permissão, use o [Access And Tokens](#error-access). Para IDs, parâmetros ou JSON malformados, use o [Formato de Solicitação](#error-format). Para um erro de inclusão ou paginação, use [Incluir e paginar](#error-include). Estas seções de solução de problemas identificam o desenvolvedor e as verificações aplicáveis de Administrador de integração, Administrador ou Autor. Não repita uma solicitação incorreta inalterada.

## Várias inscrições

Um curso pode permitir que um aluno mantenha inscrições em mais de uma de suas instâncias ao mesmo tempo. Esta seção descreve como essas inscrições se comportam nas operações deste guia. Aplica-se apenas a cursos. Programas de aprendizado, certificações e ajudas de tarefa não criam inscrições adicionais.

### Termos e configurações

| Prazo | Significado |
| --- | --- |
| Inscrição principal | A primeira inscrição do aluno em um curso. Um aluno tem no máximo uma inscrição principal por curso. As listas padrão de inscrição do aluno e do administrador as retornam e a relação somente do aluno `enrollment` em um objeto de aprendizado aponta para ela. |
| Inscrição adicional | Uma inscrição em uma instância diferente do mesmo curso, criada enquanto a inscrição principal existe. Ele tem sua própria ID de registro. |
| `multienrollmentEnabled` | Booleano em um curso nas leituras do objeto de aprendizado do aluno (somente cursos). Mostra se o curso permite mais de uma inscrição para um aluno. O recurso de conta tem um campo com o mesmo nome para a configuração no nível de conta. |
| `allowMultiEnrollment` | Parâmetro de consulta em `POST /enrollments` (aluno) e `POST /users/{id}/enrollments` (administrador). Ele solicita que o serviço crie uma inscrição adicional quando o aluno já tem uma inscrição principal em outra instância. |
| `includeMultiInstanceEnrollments` | Parâmetro de consulta na lista `GET /enrollments` do aluno. Isso adiciona inscrições adicionais do aluno à resposta. |

Cada inscrição tem sua própria ID. Para um aluno e um curso, a inscrição principal pode ser `course:77341_88001_48213` e uma inscrição adicional `course:77341_88002_48213`. Tratar as IDs de inscrição como opacas: armazene a ID que a API retorna junto com sua instância e não crie uma ID a partir de um curso, uma instância e um usuário.

A inscrição múltipla tem uma configuração no nível da conta e uma configuração de **Inscrição múltipla** por curso que um autor ou administrador define. Criar uma inscrição adicional verifica a configuração do curso. A leitura e o cancelamento de inscrições adicionais também dependem da configuração da conta. Portanto, mantenha as duas configurações ativadas enquanto os alunos mantêm inscrições adicionais.

### Criar uma inscrição adicional

Uma inscrição adicional é criada somente quando todas estas são verdadeiras:

1. O aluno já tem uma inscrição principal e está em uma instância diferente da solicitada.
2. A inscrição principal está ativa. Se ele estiver aguardando aprovação ou uma licença, ou se não estiver ativo de outra forma, a solicitação falhará com `ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE`.
3. O curso permite várias inscrições (`multienrollmentEnabled` é `true`).
4. O pedido pede por isso. A operação do aluno faz isso por padrão, porque `allowMultiEnrollment` usa `true` como padrão. A operação do administrador não funciona, pois seu `allowMultiEnrollment` é `false` como padrão.
5. O aluno ainda não tem inscrição na instância solicitada.
6. A nova inscrição estará ativa imediatamente. Uma solicitação que colocaria o aluno em uma lista de espera ou em um estado de aprovação é rejeitada em vez de criar uma inscrição adicional. As regras de instância, como prazos, janela de inscrição e capacidade, também podem rejeitar a solicitação.

`allowMultiEnrollment` aplica-se apenas a cursos e é ignorado para outros tipos de OA. O parâmetro do aluno não está listado na referência da API Swagger para a função do aluno, mas `POST /enrollments` o aceita. Envie `allowMultiEnrollment=false` para a operação do aluno quando seu aplicativo nunca precisar criar uma inscrição adicional: a solicitação é rejeitada para um aluno que já tem uma inscrição principal em outra instância.

### Resultado por situação

Esta tabela descreve uma solicitação de inscrição de curso para uma instância (`loInstanceId`). As operações do aluno e do administrador seguem as mesmas regras; elas diferem somente no valor padrão de `allowMultiEnrollment`.

| As inscrições do aluno no curso | `allowMultiEnrollment` | Resultado |
| --- | --- | --- |
| Nenhum | Qualquer | A inscrição é criada como a inscrição principal, sujeita às regras comuns de instância. |
| Uma inscrição (principal ou adicional, em qualquer estado) na instância solicitada | Qualquer | Uma resposta de sucesso com essa inscrição existente. Nada é criado, alternado ou redefinido. Leia `state` e `loInstance`. |
| Inscrição principal ativa em outra instância e o curso permite várias inscrições | `true` | Uma inscrição adicional é criada na instância solicitada, se ela estiver ativa imediatamente. |
| A inscrição principal em outra instância e o curso permite várias inscrições | `false` | HTTP 400, `Creation failed. Check inputs.`, `errorId` `ERROR_LEARNER_ALREADY_ENROLLED`. |
| Inscrição principal em outra instância e o curso não permite várias inscrições | Qualquer | HTTP 400, `Creation failed. Check inputs.`, `errorId` `ERROR_CRS_DOESNT_SUPPORT_ME`. |
| A inscrição principal em outra instância que não está ativa e o curso permite várias inscrições | `true` | HTTP 400, `Creation failed. Check inputs.`, `errorId` `ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE`. |

**Exemplo de aluno.** O aluno já possui a inscrição primária `course:77341_88001_48213`. Substitua ambas as IDs pelos valores da sua conta.

```http
POST https://learningmanager.adobe.com/primeapi/v2/enrollments?loId=course:77341&loInstanceId=course:77341_88002&allowMultiEnrollment=true
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341_88002_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "state": "ENROLLED",
      "dateEnrolled": "2026-10-15T10:30:00.000Z",
      "progressPercent": 0
    },
    "relationships": {
      "learner": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "learningObject": {
        "data": {
          "id": "course:77341",
          "type": "learningObject"
        }
      },
      "loInstance": {
        "data": {
          "id": "course:77341_88002",
          "type": "learningObjectInstance"
        }
      }
    }
  }
}
```

A resposta tem a mesma forma de qualquer inscrição. Uma nova ID para uma instância diferente confirma que uma inscrição adicional foi criada. Uma ID que você já mantém significa que a solicitação retornou a inscrição existente para essa instância.

**Exemplo de administrador.** A resposta tem a mesma forma. A operação do administrador precisa de `allowMultiEnrollment=true` para criar a inscrição adicional.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?loId=course:77341&loInstanceId=course:77341_88002&allowMultiEnrollment=true
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Erros de várias inscrições

Essas falhas de criação usam HTTP 400 e o título `Creation failed. Check inputs.`. Corresponder em `errorId` e `source.info`, pois o título é o mesmo para cada falha de criação.

| Condição | `errorId` | `source.info` | Causa e o que fazer |
| --- | --- | --- | --- |
| O curso não permite várias inscrições | `ERROR_CRS_DOESNT_SUPPORT_ME` | `Course doesn't support Multi enrollments` | O aluno tem uma inscrição principal em outra instância e o curso permite apenas uma inscrição. Esta verificação é executada antes da leitura de `allowMultiEnrollment`, portanto, `true` não ajuda. Use `PATCH /enrollments` para alternar a instância ou pergunte ao autor ou administrador se o curso deve permitir várias inscrições. |
| A solicitação optou por não receber uma inscrição adicional | `ERROR_LEARNER_ALREADY_ENROLLED` | `Learner is already enrolled into this instance` | O curso permite várias inscrições, mas `allowMultiEnrollment` era `false`. A operação do administrador usa `false` quando o parâmetro é omitido. Envie `allowMultiEnrollment=true` se desejar uma inscrição adicional. Use `errorId` para reconhecer este caso: o texto da mensagem nomeia “esta instância” embora a inscrição existente esteja em outra instância. |
| A inscrição principal não está ativa | `ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE` | `Learner is already enrolled into another instance` | O curso permite várias inscrições e a solicitação é solicitada, mas a inscrição principal está aguardando, com aprovação pendente ou não está ativa. Um administrador verifica o estado da inscrição principal. |
| A inscrição adicional não estaria ativa imediatamente ou outra regra de inscrição falhou | Não retornado | `Given (Course, Learning Path OR Certification) is not available for enrollment.` | Por exemplo, a instância solicitada precisa de aprovação ou de um local de lista de espera. Um administrador ou autor verifica o tipo de inscrição, a capacidade e os prazos da instância. |

Outras regras de inscrição, como janela de inscrição fechada ou prazo ultrapassado, usam o mesmo título com seus próprios `errorId` e `source.info`.

```json
{
  "title": "Creation failed. Check inputs.",
  "errorId": "ERROR_CRS_DOESNT_SUPPORT_ME",
  "source": {
    "info": "Course doesn't support Multi enrollments"
  }
}
```

### Ler inscrições adicionais

| Operação | Inscrição principal | Inscrição adicional |
| --- | --- | --- |
| Aluno `GET /enrollments` | Retornado | Retornado somente quando `includeMultiInstanceEnrollments=true` e `filter.loTypes` incluem `course`. O parâmetro não tem efeito quando `ids` é fornecido. |
| Aluno `GET /enrollments/{id}` | Retornado por sua ID | Retornado por sua própria ID |
| Relacionamento de `enrollment` em um objeto de aprendizado (aluno) | Aponta para ele | Não incluído |
| Administrador `GET /users/{id}/enrollments` | Retornado | Não retornado |
| Administrador `GET /users/{id}/enrollments/{enrollmentId}` | Retornado por sua ID | Retornado por sua própria ID |

### Alternar, cancelar inscrição e outras operações

**Alternar a instância (`PATCH /enrollments`).** Uma opção move a inscrição **principal** do aluno. A API usa a instância em `enrollmentId` apenas para rejeitar uma solicitação cujo destino é a mesma instância e solicita que o Learning Manager alterne a inscrição principal do aluno nesse curso. A instância em `enrollmentId` não escolhe qual inscrição será movida, portanto, enviar uma ID de inscrição adicional alterna a inscrição principal, não a adicional. Use a ID de inscrição principal como origem. A referência de API não tem nenhuma operação que mova uma inscrição adicional para outra instância.

**Cancelar inscrição (`DELETE /enrollments/{id}` e `DELETE /users/{id}/enrollments/{enrollmentId}`).** A instância na ID de inscrição seleciona a inscrição a ser removida.

- A remoção de uma inscrição adicional remove apenas essa inscrição. A inscrição principal e outras inscrições adicionais permanecerão.
- Remover a inscrição principal enquanto o aluno realiza inscrições adicionais não sai do curso sem uma inscrição principal: uma inscrição adicional ocupa seu lugar. Depois de remover uma inscrição principal, liste as inscrições do aluno com `includeMultiInstanceEnrollments=true` e substitua as IDs principal e adicional armazenadas.
- As regras normais de cancelamento de inscrição aplicam-se à inscrição que você remove, como a configuração de cancelamento de inscrição do aluno do treinamento e o prazo de cancelamento de inscrição da instância.

**xAPI.** Quando um aluno tiver mais de uma inscrição em um curso, envie a extensão `courseInstanceId` com cada instrução xAPI para que o Learning Manager possa aplicar o resultado do módulo à instância desejada. O guia do desenvolvedor da xAPI descreve como a instância é escolhida.

### Método recomendado

1. Leia o curso com `GET /learningObjects/{id}?include=instances`. Confirme se `multienrollmentEnabled` é `true` e escolha uma instância na qual o aluno não tenha inscrição.
2. Liste as inscrições do aluno com `filter.loTypes=course&includeMultiInstanceEnrollments=true`. Confirme se a inscrição primária está ativa e se nenhum `loInstance` retornado é a instância escolhida.
3. Envie a solicitação de inscrição. Não confie em um padrão: defina `allowMultiEnrollment` explicitamente em ambas as operações.
4. Armazene a ID de inscrição retornada com sua instância. Compare-o com as IDs que você já possui antes de tratá-lo como novo.
5. Leia cada inscrição por sua própria ID e confirme `state` e `loInstance`.
6. Depois de uma opção ou um cancelamento da inscrição principal, liste as inscrições novamente e atualize cada ID armazenada.

## Solução de problemas de erros

Use o status HTTP junto com os campos de resposta reais. Não assuma um envelope de erro nem trate cada HTTP 200 como um recurso completo bem-sucedido. Os nomes de diagnóstico neste guia identificam categorias de erro; eles não são uma promessa de que cada nome aparece em uma propriedade `code`.

### Ler a resposta

Os erros podem conter `title` e `source.info` de nível superior com `code`, `errorId` ou `errors` opcionais. Algumas respostas de recursos contêm avisos/erros de metadados. As respostas de gateway ou transporte podem estar vazias ou não ser JSON. Mantenha o status e uma resposta higienizada para o diagnóstico, sem presumir que campos ausentes significam nenhum erro.

**Exemplo de objeto ausente encurtado; status HTTP 400:**

```json
{
  "code": "OBJECT_DOESNT_EXIST",
  "title": "Object doesn't exist",
  "source": {
    "info": "course:77341"
  }
}
```

**Exemplo de limite de página reduzido; status HTTP 400:**

```json
{
  "title": "Page limit exceeded",
  "source": {
    "info": "10"
  }
}
```

Esses exemplos intencionalmente omitem diagnósticos específicos de solicitação. Nunca compartilhe tokens de acesso, URLs assinados, registros pessoais ou detalhes de diagnóstico internos de um erro.

<a id="error-access"></a>

### Acesso e tokens

**Aplica-se a:** HTTP 401, `UNAUTHORIZED_ACCESS` e falhas de permissão; para um 403 retornado, siga a mesma investigação de permissão.

1. **Desenvolvedor:** confirme o host regional e um cabeçalho `Authorization: Bearer <access-token>` corretamente formado. Use um token válido para o aplicativo/conta/usuário pretendido. Nunca cole o token em uma mensagem de suporte.
2. **Desenvolvedor:** compare o método/caminho exato com sua tabela de aluno/administrador. Um token de administrador não é aceito por cada ponto de extremidade do aluno e o seletor de função não altera as permissões do token.
3. **Administrador de Integração:** abra **Aplicativos**, inspecione as concessões de leitura/gravação do aluno/administrador e o contexto da conta autorizada do aplicativo registrado e use o fluxo de autorização com suporte para obter o acesso necessário.
4. **Administrador:** confirme a conta/usuário de destino pretendido quando o token for válido, mas o aplicativo estiver sendo usado no contexto errado.
5. **Autor:** nenhuma edição de conteúdo pode reparar um token expirado, cabeçalho do portador ausente, concessão incorreta ou identidade de token incorreta. Corrija a autorização primeiro; investigue o acesso ao conteúdo somente depois que a autenticação tiver êxito.

<a id="error-format"></a>

### Formato de solicitação

**Aplica-se a:** erros de entrada HTTP 400; `BAD_REQUEST`, `MISSING_PARAM`, `UNEXPECTED_PARAM`, `PARAM_NOT_AS_EXPECTED`, `INCORRECT_FIELD_KEY`, `INCORRECT_FIELD_VALUE`, `FIELD_TYPE_INCORRECT`, `DATA_OBJECT_MISSING`, diagnósticos de campo ausente/inesperados ou um título de corpo inválido.

1. **Desenvolvedor:** compare método/caminho, valores necessários e a forma do corpo com a amostra de ponto de extremidade. Os valores de matriz de consulta são separados por vírgula; matrizes de corpo JSON são matrizes reais. Mantenha as teclas de corpo de consulta pontilhadas literais achatadas.
2. **Desenvolvedor:** obtenha IDs da Seção 6, preserve o tipo/prefixo/caso e codifique cada valor de caminho/consulta. Não intercambie um OA, instância, inscrição, módulo, recurso de conteúdo ou ID de nível.
3. **Desenvolvedor:** para corpos JSON:API-style, mantenha `data.type` correto e faça com que a ID do corpo seja igual à ID do caminho. Para classificação simples ou mapas `enroll`, não adicione um wrapper JSON:API.
4. **Desenvolvedor:** use os valores permitidos listados e os tipos JSON adequados. Evite valores nulos ou omitidos onde a ação precisa de um valor explícito, como uma URL de envio ou classificação.
5. **Administrador/Autor:** nenhuma configuração de interface do usuário corrige JSON malformado, sintaxe de consulta sem suporte ou intervalo numérico incorreto. Peça a eles para verificar os valores configurados somente quando a solicitação usar um valor formado corretamente que deve existir na conta, como um catálogo, cidade, tag ou autor.
6. Corrija a entrada antes de tentar novamente. Não envie repetidamente a mesma solicitação 400.

<a id="error-include"></a>

### Incluir e paginar

**Aplica-se a:** `MODEL_PATH_DOESNT_EXIST` (O caminho do modelo não existe), `TOO_LONG_MODEL_PATH` (O caminho do modelo é muito longo), `PAGE_LIMIT_OVER_MAX` (Limite de páginas excedido), caminho inacessível `BAD_REQUEST`, diagnóstico de classificação/paginação inválido.

1. **Desenvolvedor:** confirme a operação e a publicação de função include. Comece com uma chamada limpa e, em seguida, um relacionamento de primeiro nível de seu modelo.
2. **Desenvolvedor:** usa somente nomes de relação. Remova `data`, `included`, `attributes` e nomes de atributos dos caminhos de inclusão; mantenha cada caminho pontilhado dentro de sete segmentos.
3. **Desenvolvedor:** use o tamanho de página 10 para listas expandidas e paginação de sessão de conflito. Uma lista sem inclusão de 100 registros não permite 100 com inclusão ou 100 IDs explícitas.
4. **Desenvolvedor:** solicite caminhos de módulo/conteúdo do LO ou detalhes da instância em vez de lista/consulta do LO. Mantenha o corpo da solicitação, os filtros, a classificação e a inclusão inalterados ao continuar uma sequência de cursores.
5. **Desenvolvedor:** usa somente os tokens de classificação publicados da função. Para a classificação de OA do aluno com data de vencimento/inscrição, forneça o subconjunto do estado do aluno necessário. Não use o administrador `dueDate` como uma ordem real.
6. **Administrador/Autor:** verifique a configuração de instância/módulo/medalha/habilidade somente quando um caminho válido não tiver dados relacionados. As edições da interface não corrigem um caminho com ortografia incorreta, excesso de profundidade ou tamanho de página excessivo.

### Visibilidade ausente do recurso ou incompatibilidade de usuário

**Aplica-se a:** `OBJECT_DOESNT_EXIST`, `USER_MISMATCH`, um recurso ausente/inutilizável ou uma lista bem-sucedida que omite um registro esperado.

1. **Desenvolvedor:** redescobre o item na mesma conta/região/função. Para operações pessoais, use as IDs retornadas pelo aluno conectado. Para caminhos do administrador, obtenha a inscrição na lista do usuário de destino selecionado e mantenha o proprietário do caminho consistente.
2. **Desenvolvedor:** inspecione a continuação e os filtros. Uma primeira página somente do curso não é um histórico completo do aluno e a pesquisa de ID direta não é uma pesquisa irrestrita entre contas.
3. **Administrador:** verifique a conta/grupo do aluno, o catálogo habilitado, o conteúdo/compartilhamento do catálogo e a atribuição da instância selecionada.
4. **Autor/Administrador:** verifique a publicação/ciclo de vida, instâncias retiradas/substituídas e a relação pai/filho pretendida.
5. Não inferir a exclusão global da invisibilidade ou omissão do aluno. Objetos ausentes/invisíveis geralmente usam HTTP 400; alguns fluxos de trabalho retornam dados vazios ou parciais. Manter um resultado não resolvido diferente de uma relação vazia confirmada.

### Criação ou atualização de inscrição

**Aplica-se a:** `PAYLOAD_NOT_APPLICABLE`, `INVALID_PAYLOAD`, `CREATION_FAILED`, diagnósticos de atualização sem suporte, erros de dependência por curso ou uma falha específica da política de registro.

1. **Desenvolvedor:** escolha o caminho e a família de corpo corretos: inscrição somente consulta do aluno, mapa `enroll` de programa flexível, opção de curso, envio de prova ou PATCH de data de acesso do administrador.
2. **Desenvolvedor:** inspecione a inscrição atual e qualquer `errors` retornado por curso antes de outra gravação. Uma inscrição de curso existente retornada não é prova de uma nova atribuição.
3. **Administrador:** inspecione o tipo de inscrição, o estado de aprovação/espera, o público do aluno, as vagas, os prazos e a instância selecionada.
4. **Autor/Administrador:** verifique a publicação, os pré-requisitos, o currículo/os mapeamentos de programas flexíveis, as configurações de alternância de instância do curso e a configuração adaptável, conforme aplicável.
5. Para uma falha relatada do programa flexível HTTP 424, reconcilie cada curso afetado e a inscrição no programa. Não assuma o comportamento de tudo ou nada ou repita cada tarefa cegamente.
6. **Desenvolvedor:** após a correção, leia a ID de inscrição resultante, o estado e a vinculação de OA/instância. Não use uma resposta inteira como uma carga gravável.

### Várias inscrições

**Aplica-se a:** `CREATION_FAILED` com `errorId` `ERROR_CRS_DOESNT_SUPPORT_ME`, `ERROR_LEARNER_ALREADY_ENROLLED` ou `ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE`; uma solicitação de inscrição que retorna uma inscrição que você não esperava; uma inscrição adicional que está ausente da lista padrão.

1. **Desenvolvedor:** leia `errorId` e `source.info` primeiro. O título é o mesmo para cada falha de criação. Os casos estão listados em [Erros de várias inscrições](#multi-enrollment-errors).
2. **Desenvolvedor:** liste as inscrições do aluno para o curso com `includeMultiInstanceEnrollments=true` e compare cada `loInstance` retornado com a instância solicitada. Uma ID retornada que você já mantém significa que o aluno já estava inscrito nessa instância e nenhuma nova inscrição foi criada.
3. **Administrador/Autor:** verifique a configuração **Inscrição múltipla** do curso e a configuração da conta, além do estado da inscrição principal do aluno. Uma inscrição principal que está aguardando ou com aprovação pendente bloqueia uma inscrição adicional.
4. **Desenvolvedor:** não tente novamente com um valor `allowMultiEnrollment` diferente, a menos que uma inscrição adicional seja o resultado comercial pretendido. Use `PATCH /enrollments` somente para mover a inscrição principal.
5. Se uma inscrição adicional estiver ausente em `GET /enrollments`, adicione `includeMultiInstanceEnrollments=true` (com `filter.loTypes` incluindo `course`) ou leia-a por sua própria ID de inscrição. A lista de administradores não retorna inscrições adicionais.

### Cancelamento da inscrição

**Aplica-se a:** `DELETION_FAILED`, erros unenrollment-policy/deadline, proprietário incorreto ou a restrição de ajuda de tarefa de administrador.

1. **Desenvolvedor:** confirme o aluno/inscrição de destino e leia seu estado real e a instância selecionada antes do DELETE.
2. **Administrador/Autor:** inspecione a permissão de cancelamento de inscrição do aluno e o prazo da instância. Os estados de treinamento concluído/expirado/rejeitado/prestes a expirar do aluno não são candidatos comuns de cancelamento de inscrição.
3. **Administrador:** use apenas um fluxo de trabalho de remoção de administrador suportado e aprovado quando a remoção do aluno for negada. O cancelamento de inscrição de ajuda de tarefa do administrador foi rejeitado por esta família.
4. **Desenvolvedor:** após um tempo limite, leia/liste o destino antes de repetir o DELETE. Corpos vazios bem-sucedidos são normais; não transforme um corpo vazio em um erro JSON com falha.

### Feedback e classificação

1. **Desenvolvedor:** distingue o feedback L1 de uma classificação por estrelas. O feedback usa as perguntas e a pontuação do formulário atual; a classificação usa um inteiro simples `rating` de 1 a 5.
2. **Desenvolvedor:** confirme se o aluno é proprietário da inscrição. O envio L1 requer o estado concluído/aprovado aplicável. A classificação não está restrita ao aprendizado concluído apenas por essa API.
3. **Administrador:** para erros L1, inspecione o formulário atribuído à instância exata, o estado habilitado e as configurações aplicáveis do programa/curso em **Formulários de feedback/Feedback do aluno** ou a interface do usuário **Configurações > Feedback** existente.
4. **Administrador:** para apresentação de classificação, inspecione a configuração de classificação por estrelas, não a configuração de feedback L1.
5. **Desenvolvedor:** recupere o formulário atual e use IDs/tipos de pergunta reais. Não edite um sinalizador obrigatório para evitar o formulário configurado. Se o feedback já puder ser armazenado, confirme o registro antes de repeti-lo.
6. Corrija JSON/tipos malformados localmente. Nenhuma edição da interface do autor corrige uma classificação fracional, um invólucro de corpo incorreto ou um token de portador inválido.

### Prova de atividade ou certificação

1. **Desenvolvedor:** confirme a ação: a atividade usa o módulo `submissionUrl`; a certificação externa usa a inscrição `url`. Ambos vinculam uma referência de arquivo em vez de bytes de upload.
2. **Desenvolvedor:** obtenha a ID do módulo/inscrição por meio da cadeia de descoberta com suporte e use a URL do fluxo de trabalho de carregamento com suporte. Corresponder IDs de corpo e caminho.
3. **Autor:** para uma atividade, verifique a configuração de módulo/sessão habilitada para envio e a hora de início. O **administrador** verifica a inscrição da instância selecionada do aluno.
4. **Administrador:** para prova, verifique o emissor de certificação externo, a inscrição do aluno, o estado atual da prova/revisão e a política de data de conclusão. Não substitua uma prova enviada simplesmente enviando outro URL.
5. **Desenvolvedor:** use uma extensão de prova com suporte e uma data válida quando fornecida. Um URL de prova ausente pode deixar os dados inalterados e um URL repetido não é prova de aprovação. Leia o registro novamente.

### Atualização de conclusão adaptativa

1. **Desenvolvedor:** verifique o curso ou o tipo de Programa de Aprendizado, o par de OA/instância retornado e a inscrição do aluno atual. Use esta mutação apenas intencionalmente.
2. **Administrador/Autor:** confirme o conteúdo adaptável e a configuração de aprendizado obrigatório aplicável; o conteúdo comum não substitui.
3. Para `ERROR_NOT_ENROLLED`, confirme a atribuição real. Para `ERROR_NOT_COMPLETED`, inspecione o estado concluído atual. Para `ERROR_NOT_ELIGIBLE_FOR_ROLLBACK`, pare as tentativas e inspecione os requisitos de conclusão aplicáveis com o Administrador/Autor.
4. **Desenvolvedor:** leia `errorId`, o título e as informações da resposta pública em vez de esperar o nome upstream em `code`. Essas categorias de falha pública usam HTTP 400.
5. Após o sucesso, leia novamente a inscrição/progresso e atualize a exibição do aluno. Não trate 200 vazios como um novo prêmio concluído ou uma leitura inofensiva.

### Lista de espera ou resultado de capacidade

1. **Desenvolvedor:** distingue uma posição de lista de espera numérica de uma contagem ou reserva de resumo. `-1` pode ser uma pesquisa inconclusiva/com falha, mesmo com HTTP 200.
2. **Desenvolvedor:** confirme a inscrição atual exata do aluno e a instância selecionada.
3. **Administrador:** inspecione as exibições de **Lista de espera** e **Alunos** do curso, estado de espera do aluno e configurações de vaga/lista de espera da instância.
4. Mantenha os dados de posição/capacidade indisponíveis separados de zero ou nenhum conflito. Releia antes de uma decisão de inscrição; a leitura não reserva um lugar.

### Limitação e falhas temporárias

1. **Desenvolvedor:** leu o status HTTP e `Retry-After` quando fornecido. Pace pelas unidades publicadas do ponto final; 500 rph é por hora, não por minuto.
2. Reduza a simultaneidade, as tentativas de leitura associadas e use atrasos crescentes com tremulação. Não transforme uma leitura falha em uma lista vazia bem-sucedida.
3. Antes de repetir uma alteração após um tempo limite ou uma falha temporária, inspecione se a alteração já ocorreu.
4. **Administrador de Integração:** confirme os requisitos de acesso operacional e de aplicativo. O **Administrador** confirma o contexto da conta se o problema for específico da conta; uma edição de conteúdo do Autor não é uma solução para limitação.
5. Entre em contato com o suporte de Adobe com método/caminho, status, IDs relevantes e informações de erro corrigidos quando uma solicitação corretamente formada continuar a falhar. Não inclua tokens, URLs assinados ou registros de respostas pessoais.

## Observações importantes sobre o uso

### Opções de integração recomendadas

- **Comece com o tamanho de página 10.** Gerar apenas uma lista sem inclusão compatível quando necessário; manter os limites de ID-lote e a exceção separada da visualização distinta.
- **Descubra uma vez, expanda deliberadamente.** Use dados de lista para exibições de lista e um detalhe de OA selecionado para relacionamentos de módulos, conteúdo e habilidades. Evite uma solicitação de detalhe por cartão de lista quando uma lista/inclusão apropriada fornecer os dados necessários.
- **Manter um registro de identificador digitado.** Conta/região de armazenamento, tipo de recurso e ID devolvida juntos. Uma instância de inscrição não deve ser substituída por uma instância padrão do LO, e uma ID de recurso de conteúdo não é uma ID de módulo.
- **Mantenha os fluxos de trabalho do aluno e do administrador separados.** Não encaminhe IDs de usuário arbitrárias em um token de administrador ou trate o administrador como um teste de visibilidade do aluno.
- **Usar corpos de gravação mínimos.** Copie a amostra de solicitação do ponto de extremidade, não o modelo de recurso completo. Os campos graváveis diferem por ação mesmo quando o modelo de resposta é o mesmo.
- **Preservar IDs de inscrição atualizadas.** Uma troca de curso pode retornar uma nova ID de inscrição de destino. Use-o para solicitações posteriores de classificação, feedback e detalhes.
- **Separar as inscrições principais e adicionais.** Armazene cada ID de inscrição com sua instância. Um comutador move a inscrição principal, e cancelar a inscrição principal pode promover uma inscrição adicional. Liste as inscrições novamente após qualquer ação. Consulte [Várias inscrições](#multi-enrollment).
- **Ler alterações.** Respostas 200/201/204 vazias são formulários de sucesso válidos; verifique o estado por meio do acompanhamento com suporte em vez de analisar um corpo inexistente ou assumir uma nova atribuição.
- **Manter os erros e resultados vazios distintos.** Um valor de associação falso, uma lista de recomendações vazia, um registro de visualização omitido, uma inclusão não resolvida e uma solicitação com falha têm significados diferentes.
- **Respeitar a configuração real.** Visibilidade, qualificação da inscrição, pré-requisitos, vagas, acesso pago, horário da sessão, permissão de envio e conclusão são decisões separadas.
- **Tratar a atualização da conclusão adaptável como uma mutação.** Ele pode alterar a conclusão/andamento. Nunca o execute em um agendamento de polling apenas para atualizar uma tela.
- **Usar verificações novas para sincronização.** Os cursores retornados não são pontos de verificação duráveis. Elimine a duplicação por tipo/ID, retenha o contexto de solicitação em uma verificação e inicie uma nova sequência para a próxima execução.
- **Minimizar URLs e dados pessoais.** Os registros relacionados do aluno/medalha/envio podem ser confidenciais e os URLs de inicialização/download podem ter autorização. Mantenha os tokens e o acesso administrativo no lado confiável apropriado do aplicativo.

### Interpretar os campos comuns cuidadosamente

| Campo ou relacionamento | Interpretação correta |
| --- | --- |
| localizedMetadata[].name | Nome do OA localizado; não é um atributo de nome de raiz nem uma correspondência garantida de primeiro idioma |
| inscrição | Inscrição primária do aluno em um OA; não em todas as inscrições múltiplas ou listas de administradores |
| instâncias | IDs de instância relacionadas disponíveis; não confirmação da inscrição do aluno atual |
| isBookmark | Estado do marcador do LO pessoal quando retornado; não há inscrição ou um marcador de tópico do reprodutor |
| lastAccessDate | Data de término do acesso ao conteúdo do curso no PATCH do administrador; não é a última atividade |
| hasPassed e completed/dateCompleted | Campos distintos de aprovação/conclusão; inspecione o recurso real e os critérios configurados |
| classificação | Classificação de inscrição individual ou uma estrutura de classificação de LO dependendo do modelo; não pontuação L1 |
| url | Referência de prova de certificação externa em uma inscrição; não é um campo de lançamento de curso geral |
| submissionUrl | Referência de envio do módulo de atividade; sem aprovação ou bytes carregados |
| medalha versus medalha do aluno | Definição configurada versus um registro userBadge ganho |
| catálogos | atributo LO; não é um relacionamento chamado catálogos a serem incluídos |
| prequisiteConstraints | Ortografia pública exata; não renomeie silenciosamente a chave de API |

### Manter confirmação separada da alteração

Armazene a ação e o destino pretendidos antes de enviá-los. Depois, use uma GET/lista autorizada para ler o estado real do recurso. Isso é especialmente importante quando a gravação retorna uma inscrição existente, um corpo vazio, um valor de envio ecoado ou resultados por curso. Não faça uma nova tentativa de gravação às cegas no mecanismo de confirmação.

## Crie fluxos de trabalho comuns

### Página Descoberta do aluno e Detalhes

1. Obtenha IDs de catálogo visíveis para o aluno por meio de `GET /catalogs` se a experiência tiver escopo de catálogo.
2. Use `GET /learningObjects` ou a consulta POST somente leitura com tipos, filtros, tamanho de página e classificação de objeto de aprendizado deliberados.
3. Ler campos de exibição de `data[].attributes.localizedMetadata`. Mantenha cada ID de OA pública e sua `loType`.
4. Abra um LO selecionado usando `GET /learningObjects/{id}` sem incluir primeiro e depois adicione `instances`, `skills.skillLevel.skill` e outras relações necessárias.
5. Para módulos/conteúdo, use o detalhe do OA `instances.loResources.resources` ou o detalhe da instância `loResources.resources`. Resolva cada vínculo por tipo e ID.
6. Mostrar inscrição/capacidade/acesso pago como decisões separadas, não consequências da detecção.

### Programa de aprendizado e instâncias constituintes

1. Descubra o programa com `filter.loTypes=learningProgram`; inclua programas aprimorados deliberadamente quando necessário.
2. Leia os `subLOs` e as relações de instância do programa. Use as IDs reais retornadas do curso e os mapeamentos aplicáveis do `subLoInstances` em vez da instância padrão assumida de cada curso.
3. Leia um curso/instância selecionado antes de oferecer uma opção de sessão.
4. Para uma seleção de programa flexível, use o fluxo de inscrição/atualização do aluno com um mapa `enroll` simples e as IDs reais selecionadas da instância do curso.
5. Após a gravação, inspecione o programa e as inscrições no curso afetadas e quaisquer resultados por curso. Confirme o currículo/mapeamentos com o administrador/autor quando uma seleção falhar.

### Autoinscrição e andamento

1. Descubra o OA e as instâncias do aluno atual; leia as inscrições existentes com o tipo de OA correto.
2. Verifique o tipo de inscrição configurado, o tempo/capacidade da instância, os pré-requisitos e o acesso pago/adaptável aplicável.
3. Inscrição de aluno POST com `loId` e `loInstanceId`; nenhum corpo para inscrição normal de curso/certificação/ajuda de tarefa.
4. Armazene a ID de inscrição retornada e inspecione seu estado. A espera ou a aprovação não é uma inscrição ativa imediata.
5. Recupere o registro com `include=loInstance,loResourceGrades.loResource` quando os resultados do módulo forem necessários.
6. Corresponder o progresso ao seu contexto de módulo/recurso retornado; não o derivar de uma medalha ou marcador configurado.

### Alternar uma instância de curso

1. Leia a inscrição atual do curso do aluno e as instâncias disponíveis do curso.
2. Confirme a configuração de alternância de instância com Autor/Administrador e escolha uma instância diferente, não desativada, do mesmo curso.
3. PATCH `/enrollments?enrollmentId=...` usando exatamente um mapeamento curso-para-instância-destino.
4. Salve a ID de inscrição de destino retornada e leia-a novamente para confirmar o vínculo de instância e o progresso.
5. Não simule a alternância excluindo e recriando a inscrição.

### Inscrever um aluno em uma segunda instância de um curso

1. Leia o curso com `GET /learningObjects/{id}?include=instances`. Confirme se `multienrollmentEnabled` é `true` e escolha uma instância na qual o aluno não tenha inscrição.
2. Liste as inscrições do aluno com `filter.loTypes=course&includeMultiInstanceEnrollments=true`. Confirme se a inscrição primária está ativa e se nenhum `loInstance` retornado é a instância escolhida.
3. Envie a solicitação de inscrição com o conjunto `allowMultiEnrollment` explicitamente: aluno `POST /enrollments` ou administrador `POST /users/{id}/enrollments` com `allowMultiEnrollment=true`.
4. Armazene a ID de inscrição retornada com sua instância. Uma ID retornada que você já mantém significa que o aluno já estava inscrito nessa instância.
5. Leia o registro principal e o adicional por suas próprias IDs e confirme cada `loInstance`.
6. Use `PATCH /enrollments` somente para mover a inscrição principal. Após uma alteração ou um cancelamento da inscrição principal, liste as inscrições novamente e atualize as IDs armazenadas.

### Enviar uma atividade ou prova externa

1. Decida se a ação será direcionada a um módulo ou a uma inscrição de certificação externa.
2. Obtenha IDs de módulo do detalhe do OA/instância ou IDs de inscrição de certificação externa da descoberta de inscrição do aluno.
3. Conclua o fluxo de trabalho de upload compatível e use a referência de arquivo retornada por ele.
4. PATCH a atividade com `submissionUrl` ou a inscrição de prova com `url`, mantendo o tipo de recurso correto e a ID de corpo/caminho correspondente.
5. Leia o destino novamente. O envio não é aprovação, status de aprovação ou conclusão da certificação.
6. O autor verifica a configuração de atividade/sessão; o administrador verifica a atribuição do aluno ou a política de revisão de certificação/prova. Nenhuma alteração de interface reparos malformado JSON ou um erro de token.

### Colete feedback e avaliação A

1. Leia a inscrição do aluno atual e identifique a instância correta do curso/programa.
2. Recupere o formulário L1 da instância depois de confirmar a conclusão/aprovação aplicável e a disponibilidade de feedback.
3. Crie respostas a partir dos IDs/tipos de pergunta retornados e das configurações suportadas; envie o JSON de feedback para o endpoint de feedback de inscrição.
4. Manipular 204 vazio sem exigir um recurso. Use o modo de exibição/relatório de feedback do administrador para confirmar as respostas armazenadas quando necessário.
5. Trate a classificação por estrelas separadamente: uma inscrição válida no curso/programa pode enviar uma classificação inteira uniforme de 1 a 5. Leia as informações de classificação individual e agregadas do LO separadamente.

### Gerenciamento de inscrição de administrador

1. Descubra o usuário-alvo autorizado, o LO e a instância pretendida por meio de leituras do administrador.
2. Liste as inscrições do usuário com tipos de OA deliberados e continuação antes de atribuir outra.
3. POST a atribuição somente consulta com uma opção explícita de várias inscrições no curso e nenhum corpo JSON.
4. Leia a inscrição retornada com o mesmo usuário de destino e confirme o estado e a instância.
5. Quando aprovado, PATCH apenas o `lastAccessDate` do curso para sua data de término de acesso; não inclua campos arbitrários de progresso ou estado.
6. Para remoção aprovada, faça o DELETE da inscrição no curso/programa/certificação compatível e inspecione o resultado por meio da exibição Leituras/Alunos administradores. Não enviar um destino de ajuda de tarefa de administrador.

### Atualizar conclusão adaptável qualificada

1. Use o OA/instância do aluno e as leituras de inscrição para identificar o conteúdo adaptativo pretendido e a inscrição concluída.
2. Confirme a configuração aplicável com o administrador/autor. A elegibilidade é verificada pela ação; a conclusão por si só não é uma garantia de sucesso.
3. Peça ao aluno para confirmar a ação de alteração de progresso e, em seguida, solicite o POST `refreshCompletion` sem corpo.
4. Manipular 200 inscrições/progressos vazios e reler, incluindo o aprendizado relacionado afetado conforme necessário.
5. Não execute esta operação como uma atualização de leitura, um comando de conclusão genérico ou um loop de repetição automática após uma negação de qualificação.

### Estoque periódico autorizado

1. Inicie uma nova sequência de LO-list para cada execução com a função pretendida e os tipos de LO explícitos.
2. Mantenha os filtros, a classificação, o tamanho da página e inclua-os inalterados nessa sequência. Para uma consulta POST, mantenha o corpo em cada página.
3. Seguir continuação, rejeitar loops de cursor repetido e reconciliar registros por conta/tipo/ID.
4. Manter as páginas com falha, esvaziar as páginas bem-sucedidas e recursos omitidos/invisíveis distintos. Não converta erros em exclusões silenciosamente.
5. Não armazene um cursor final como um ponto de verificação durável de próxima execução nem afirme que os filtros de data de criação fornecem um feed de alteração/exclusão completo.

## Preparar para inicialização

Use essas verificações com sua própria conta de teste e configuração antes de conectar dados de aprendizado de produção. Teste os contextos do aluno e do administrador separadamente.

| Verificar | Proprietário | Preparação ou confirmação esperada |
| --- | --- | --- |
| Região e privilégio mínimo | Administrador/Desenvolvedor de Integração | Aplicativo registrado, concessões OAuth corretas e host regional atribuído; nenhum segredo nos registros visíveis ao cliente |
| Público-alvo e conteúdo | Administrador/Autor | Conteúdo publicado, catálogo ativado/compartilhado, grupo de alunos correto e instância pretendida |
| Manuseio de identificador | Desenvolvedor | As IDs vêm da tabela de descoberta; as IDs de corpo/caminho correspondem; as IDs de instância/inscrição de origem e destino permanecem distintas |
| Filtros padrão | Desenvolvedor | Teste explicitamente o padrão somente do curso e os tipos de LO pretendidos/opção de programa aprimorado |
| Paginação | Desenvolvedor | Complete várias páginas com contexto de solicitação inalterado; mantenha corpos de POST; pare cursores repetidos; inicie cada nova digitalização posterior |
| Limites e inclusões | Desenvolvedor | Página inicial10; testar uma inclusão primeiro/mais profunda válida; manipular lotes/caminhos excessivos sem fallback silencioso |
| Diferenças entre aluno/administrador | Desenvolvedor/Administrador de integração | Caminhos de função sem suporte não são usados; a resposta do administrador não implica acesso do aluno ou inscrição pessoal |
| Resultados da inscrição | Administrador/Desenvolvedor | Os resultados existentes, inscritos, em espera/aprovação e de instância selecionada são tratados pelo estado retornado real |
| Opção de instância | Autor/Administrador/Desenvolvedor | Configuração de curso com suporte, destino válido diferente, ID de inscrição de destino retornado retida, progresso verificado |
| Várias inscrições | Autor/Administrador/Desenvolvedor | Configurações de várias inscrições no curso e na conta, IDs armazenadas separadas para as inscrições principal e adicional e criação testada, alternância e cancelamento de inscrição para um aluno que possui duas inscrições |
| Envio de atividade | Autor/Administrador/Desenvolvedor | Módulo/sessão corretos, inscrição própria, permissão de envio, referência de arquivo carregado com suporte e leitura de acompanhamento |
| Prova externa | Administrador/Desenvolvedor | Emissor externo, inscrição correta do aluno, política de estado/data de revisão permitida, URL de prova lida sem assumir aprovação |
| Feedback e classificação | Administrador/Desenvolvedor | Formulário de instância atual, conclusão/aprovação para feedback, forma de resposta correta e solicitação de classificação de estrelas simples separada |
| Êxito vazio | Desenvolvedor | Bookmark201, feedback204, activity/refresh200 e corpos vazios de cancelamento de inscrição não acionam falhas do analisador JSON |
| Atualização de conclusão adaptativa | Administrador/Autor/Desenvolvedor | Conteúdo adaptável e fluxo de trabalho de qualificação pretendida; confirmação deliberada; progresso alterado; leitura de volta |
| Diagnósticos e tentativas | Desenvolvedor | Status HTTP mais campos de erro reais, avisos de metadados, atrasos de limitação e nenhuma repetição de gravação às cegas |
| Privacidade | Administrador/administrador/desenvolvedor de integração | Coleta/compartilhamento de dados aprovados e tokens higienizados, URLs assinados, registros de usuário, envios e feedback |

### Antes de uma alteração de produção

1. Identifique o aluno, o treinamento, a instância e a ação exatos, incluindo qualquer data de acesso ao conteúdo ou instância de destino selecionada.
2. Confirmar a aprovação comercial e o registro atual por meio da GET/lista de funções apropriada.
3. Envie apenas os campos de corpo/consulta suportados do ponto de extremidade uma vez.
4. Leia o resultado e registre o estado/ID real resultante.
5. Interrompa e investigue uma solicitação incorreta, negação de qualificação ou resultado parcial dependente; não amplie permissões ou altere a configuração do conteúdo simplesmente para fazer uma solicitação com falha ter êxito.

## Perguntas frequentes

**Um token de administrador pode chamar cada operação do aluno?**
Não. O acesso de administrador não é um superconjunto. Use a tabela de disponibilidade para obter o método/caminho exato e a concessão OAuth correta. O seletor de função de referência da API não modifica um token.

**Esta família cria ou edita definições de curso?**
Ele não fornece uma interface CRUD geral de autoria do LO. `POST /learningObjects/query` é uma leitura, e a inscrição/envio/gravação de feedback tem seus próprios objetivos específicos. Use fluxos de trabalho de criação/produto compatíveis para a configuração de conteúdo.

**Por que os Caminhos de Aprendizado estão ausentes da minha primeira lista?**
A lista de OA e a consulta padrão são `course`. Solicite `learningProgram` explicitamente e defina `filter.ignoreEnhancedLP=false` quando precisar de programas aprimorados. As regras de audiência/publicação ainda se aplicam.

**Onde está o nome do OA?**
Leia `attributes.localizedMetadata[].name` para o local desejado. Não é um campo plano de OA `attributes.name`, e a ordenação de localidade não é uma garantia de que a primeira entrada corresponda ao idioma do aluno.

**Como obter um módulo de instância de curso ou ID de inscrição?**
Use a tabela identificador na Seção 6. O detalhe do OA com `include=instances` fornece instâncias; adicione `instances.loResources` para módulos. As listas de inscrição do aluno ou administrador fornecem IDs de inscrição. Não divida ou construa IDs.

**Por que a inclusão não está retornando um objeto completo?**
Verifique se a operação/função oferece suporte para incluir, se o caminho usa relacionamentos e se cada vínculo é correspondido por tipo e ID. O vínculo ausente ou os dados incluídos não resolvidos não são a prova automática de que nenhum objeto existe. A visibilidade e a configuração da conta ainda se aplicam.

**Posso usar a lista de OAs para expandir cada módulo?**
Usar solicitações de detalhe/instância para `loResources` caminhos. Inicie no LO escolhido e expanda `instances.loResources.resources` em vez de depender de caminhos de módulo restritos na lista/consulta.

**Uma associação ou um resultado de recomendação verdadeiro garante a inscrição?**
Não. Associação de catálogo, visibilidade, qualificação, capacidade, pré-requisitos, acesso pago e inscrição real são separados. Uma leitura não reserva uma vaga ou conclui o aprendizado.

**Quais instâncias de PATCH?**
Use o `PATCH /enrollments?enrollmentId=...` com um mapa `enroll` simples para o fluxo de trabalho do curso/programa flexível com suporte. `PATCH /enrollments/{id}` é uma prova de certificação externa. O PATCH de inscrição do administrador altera apenas a data de término do acesso ao conteúdo do curso.

**Como inscrever um aluno em uma segunda instância do mesmo curso?**
Envie a mesma solicitação de inscrição com a ID da outra instância. O curso e a conta devem permitir várias inscrições e a inscrição principal do aluno deve estar ativa. A operação do aluno cria a inscrição adicional por padrão; a operação do administrador precisa de `allowMultiEnrollment=true`. Consulte [Várias inscrições](#multi-enrollment).

**Por que a solicitação de inscrição retornou uma inscrição, mas nenhuma novidade apareceu?**
Se o aluno já tiver uma inscrição na instância solicitada (principal ou adicional, em qualquer estado), a API retornará essa inscrição em vez de um erro. Compare a ID retornada e `state` com as inscrições que você já possui.

**Qual inscrição uma opção é movida quando o aluno tem mais de uma?**
A inscrição principal. A instância em `enrollmentId` não escolhe a inscrição a ser movida, e nenhuma operação neste guia move uma inscrição adicional. Consulte [Várias inscrições](#multi-enrollment).

**O que significa lastAccessDate no PATCH do administrador?**
É a data de término do acesso ao conteúdo, não a última atividade do aluno. Use o limite de carimbo de data/hora compatível e leia o campo novamente. Ele não atualiza o andamento, o nível ou o estado de conclusão.

**Os comentários e as avaliações são os mesmos?**
Não. O feedback N1 usa as perguntas/pontuação do formulário atual e as verificações de conclusão/aprovação aplicáveis, retornando 204 vazios. A classificação usa um número inteiro simples de 1 a 5 para uma inscrição válida no curso/programa e pode retornar um objeto vazio ou pontos concedidos.

**A vinculação de uma URL de arquivo aprova um envio ou certificação?**
Não. Referências de arquivo compatíveis com links de atividade/prova. A revisão/aprovação e a conclusão são separadas. Leia o destino e use o fluxo de trabalho de administrador/autor aplicável. Um URL ecoado ou o status 200 não é prova de aprovação.

**Por que não há JSON após uma alteração bem-sucedida?**
Várias operações retornam intencionalmente corpos de sucesso vazios. Os marcadores usam 201, o feedback usa 204 e o envio/atualização de atividades usa 200. Siga a leitura de confirmação do ponto de extremidade em vez de exigir um recurso JSON.

**O que significa a posição -1 da lista de espera?**
Trate-o como inconclusivo/indisponível até que a inscrição do aluno e a lista de espera sejam confirmadas. As falhas de validação e pesquisa também podem produzir -1 com HTTP 200. Não é um resultado confiável universal sem lista de espera.

**Posso atualizar qualquer curso concluído para recalcular o progresso?**
Não. A atualização da conclusão é uma mutação do aluno para cursos/programas de aprendizado adaptáveis qualificados. Ele verifica a inscrição, a conclusão e a elegibilidade, e pode reverter o status concluído. Não é uma leitura inofensiva em cache.

**Um cursor pode ser meu ponto de verificação de sincronização incremental?**
Não. Use-a apenas para continuar a mesma sequência de solicitações. Inicie uma nova verificação para uma execução posterior; não a trate como um instantâneo estável, ponto de verificação durável ou feed de exclusão.

**Posso reutilizar as IDs de exemplo e URLs?**
Não. Eles são fictícios. Descubra IDs de contas reais por meio dos endpoints listados, conclua o fluxo de trabalho de upload compatível, quando relevante, e teste as alterações com seus próprios registros aprovados.

## Recursos adicionais

### Referências de API

- [Referência da API do Swagger dos EUA](https://learningmanager.adobe.com/docs/primeapi/v2/)
- [Referência da API EU Swagger](https://learningmanagereu.adobe.com/docs/primeapi/v2/)
- [Referência da API do Swagger APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/)
- [Referência da API France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/)
- [Manual do desenvolvedor de aplicativos](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/integration/developer-manual)

Use o host regional atribuído à conta para solicitações de autorização e API. Selecione a função necessária na referência e consulte a operação exata, o modelo e os valores permitidos antes de adicionar um novo fluxo de trabalho.

### Configuração do produto e experiência do aluno

- [Criar, modificar e publicar cursos](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/authors/courses)
- [Criar instâncias do curso, inscrever alunos e configurar feedback](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/admin/courses)
- [Criar e gerenciar certificações](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/admin/certifications)
- [Gerenciar catálogos e compartilhamento](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/admin/catalogs)
- [Cursos do aluno, alternância de instância e classificações](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/learner/courses)
- [Configurar formulários de feedback L1 reutilizáveis](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/admin/l1-feedback-form)

Essas páginas de produto descrevem a configuração da interface do usuário e as experiências de suporte. Eles não adicionam métodos, concessões, campos graváveis ou parâmetros de solicitação a uma operação de API. Use o ponto de extremidade deste guia e as regras de solicitação específicas de função ao conectar essas experiências ao aplicativo.
