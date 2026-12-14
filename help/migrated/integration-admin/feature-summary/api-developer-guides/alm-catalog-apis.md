---
title: APIs do catálogo do Adobe Learning Manager - Guia do desenvolvedor
description: Ajude os alunos a descobrir aprendizado relevante e conectar seus aplicativos com catálogos e conteúdo do ALM.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: catalog
endpoint_count: 7
http_methods:
  - GET
  - POST
source-git-commit: 1d7ceca0f955199c48a1511f3cf96b0f8c34d916
workflow-type: tm+mt
source-wordcount: '17049'
ht-degree: 1%
---

# APIs do catálogo do Adobe Learning Manager

**URLs de solicitação regionais:** os exemplos de solicitação neste guia usam a região dos EUA. Confirme a região da sua conta e use os URLs de solicitação regionais correspondentes. Os exemplos foram testados em uma conta de região dos EUA e não foram testados separadamente nas outras regiões.

**Respostas e limites que se aplicam a cada operação deste guia**

* **Formato do erro.** Uma resposta de erro de API contém o status HTTP, um `title` em inglês e uma mensagem `source.info` com os detalhes. Um campo `code` é retornado apenas para erros “o objeto não existe”. Corresponder no status e `title`.
* **Falhas inesperadas.** Uma falha inesperada no lado do servidor retorna HTTP 400 com o título `Generic Error. Check your input.`
* **Token de acesso rejeitado.** Uma solicitação com um token de acesso inválido, expirado ou de escopo insuficiente é rejeitada pelo serviço de autorização com HTTP 401 e o título `Execution Error` antes de atingir a API.
* **Muitas solicitações.** As taxas de solicitação mostradas na referência da API são rótulos informativos. A taxa aplicada é configurada pela Adobe Learning Manager e pode variar por conta, aplicativo ou usuário. Operações que não têm uma taxa própria podem compartilhar um orçamento de solicitação para cada usuário e método HTTP. Uma solicitação acima do limite foi rejeitada com HTTP 429 e o corpo `{"message":"429 Too many requests"}`, que não segue o formato de erro acima. A resposta inclui `Retry-After` (o número de segundos de espera), `x-rate-limit` (a taxa configurada) e `x-burst` (o burst configurado). Aguarde `Retry-After` e tente novamente mais lentamente e com menor concorrência.

**Nomes de erros usados neste guia.** Quando este guia usar um nome de erro em maiúsculas, procure o `title` correspondente na resposta. Alguns erros não têm texto em inglês e retornam o nome em maiúsculas como o título (por exemplo, `FORBIDDEN`).

| Nome usado neste guia | `title` na resposta |
| --- | --- |
| `UNAUTHORIZED_ACCESS` | `Unauthorized Access` (HTTP 401) |
| `OBJECT_DOESNT_EXIST` | `Object doesn't exist` (também retornado como `code`) |
| `PAGE_LIMIT_OVER_MAX` | `Page limit exceeded` |
| `INCORRECT_FIELD_VALUE` | `Incorrect field value` |
| `FIELD_TYPE_INCORRECT` | `Field Type incorrect` |
| `BAD_REQUEST` | `Bad request. Check url, params and headers` |
| `ERROR_INTERNAL`, `ERROR_OTHER` | `An internal error occurred` |
| `MODEL_PATH_DOESNT_EXIST` | `Model path doesn't exist` |
| `TOO_LONG_MODEL_PATH` | `Model path too long` |

Ajude os alunos a encontrar o aprendizado certo nos aplicativos que usam diariamente. As APIs do catálogo do Adobe Learning Manager permitem exibir catálogos, explorar cursos disponíveis e programas de aprendizado e conectar o conteúdo de aprendizado ao seu portal ou aplicativos de negócios.

Use este guia para preparar catálogos e conteúdo, escolher acesso de aluno ou administrador, recuperar informações relacionadas com `include` e solucionar problemas de solicitações. Ele abrange sete operações de catálogo e objetos de aprendizado, incluindo a consulta de objetos de aprendizado somente leitura.

**Antes de começar:** confirme se o conteúdo foi publicado, se o catálogo está habilitado e compartilhado com o público-alvo desejado e se o aplicativo tem as permissões exigidas pelo ponto de extremidade.

[Abra a referência da API Swagger para a região da sua conta](#test-in-the-swagger-api-reference).

## Tabela de conteúdos

1. [Referência rápida e matriz de funções](#quick-reference-and-role-matrix)
2. [O que os catálogos e objetos de aprendizado representam](#what-catalogs-and-learning-objects-represent)
3. [Dependências de configuração do administrador e do autor](#admin-and-author-setup-dependencies)
4. [Limites de autenticação, regiões e uso público](#authentication-regions-and-public-use-boundaries)
5. [Solicitações, respostas, IDs, paginação e limites](#requests-responses-ids-pagination-and-limits)
6. [Campos e relacionamentos de recursos](#resource-fields-and-relationships)
7. [Ponto de extremidade 1: GET /catalogs](#endpoint-1-get-catalogs)
8. [Ponto de extremidade 2: GET /catalogs/{id}](#endpoint-2-get-catalogsid)
9. [Ponto de extremidade 3: GET /learningObjects](#endpoint-3-get-learningobjects)
10. [Ponto de extremidade 4: GET /learningObjects/{id}](#endpoint-4-get-learningobjectsid)
11. [Ponto de extremidade 5: GET /learningObjects/{id}/relatedLOs](#endpoint-5-get-learningobjectsidrelatedlos)
12. [Ponto de extremidade 6: GET /learningObjects/isMemberOfVisibleCatalogs](#endpoint-6-get-learningobjectsismemberofvisiblecatalogs)
13. [Ponto de extremidade 7: POST /learningObjects/query](#endpoint-7-post-learningobjectsquery)
14. [Solução de problemas de erros](#troubleshoot-errors)
15. [Observações importantes sobre o uso](#15-important-usage-notes)
16. [Crie fluxos de trabalho comuns](#build-common-workflows)
17. [Resolver problemas e preparar para iniciar](#resolve-issues-and-prepare-for-launch)
18. [Perguntas frequentes](#faq)
19. [Recursos adicionais](#additional-resources)

Para obter as chaves JSON exatas e as etapas de expansão de chamada limpa, consulte [Usar include para recuperar informações relacionadas](#use-include-to-retrieve-related-information).

## Referência rápida e matriz de funções

Todos os caminhos abaixo são relativos ao host regional seguido por **/primeapi/v2**. Os caminhos e os nomes de parâmetro diferenciam maiúsculas de minúsculas. Use **/catalogs**, não /Catalogs, e **/learningObjects/{id}**, incluindo a barra antes da ID.

| # | Método e caminho | Escopo do aluno | Escopo do administrador | Finalidade | Paginação |
| --- | --- | --- | --- | --- | --- |
| 1 | GET /catalogs | aluno:read | administrador:read | Definições de catálogo disponíveis no contexto do chamador | Deslocamento |
| 2 | GET /catalogs/{id} | aluno:read | administrador:read | Uma definição de catálogo, sujeita à visibilidade | Nenhum |
| 3 | OBTER /learningObjects | aluno:read | administrador:read | Procurar/consultar LOs; filtros e dados diferem por função | Cursor |
| 4 | GET /learningObjects/{id} | aluno:read | administrador:read | Um objeto de aprendizado; inclui campos permitidos específicos da função | Nenhum |
| 5 | GET /learningObjects/{id}/relatedLOs | aluno:read | Não compatível | Recommendations, programas de aprendizado relacionados ou alternativas de origem para o aluno atual | Limite superior N, não paginação do cursor |
| 6 | GET /learningObjects/isMemberOfVisibleCatalogs | aluno:read | Não compatível | Verificação de associação do catálogo em lotes somente do curso | Nenhum; até 10 IDs solicitadas |
| 7 | POST /learningObjects/query | aluno:read | Não compatível | Consulta de aluno somente leitura com filtros no corpo de um JSON | Cursor |

### O que difere entre administrador e aluno

| Preocupação | Contexto do aluno | Contexto do administrador |
| --- | --- | --- |
| De quem é a Perspectiva? | O aluno autenticado; esses caminhos não aceitam uma userId de destino | Estoque da conta administrativa, não uma Perspectiva arbitrária do aluno |
| Visibilidade do catálogo | As regras de compartilhamento de catálogo e visibilidade do aluno se aplicam | O acesso administrativo difere; não suponha que o resultado reproduz a lista de catálogos de um aluno |
| Lista de OAs | Conteúdo visível para o aluno, contexto de inscrição pessoal/marcador e um conjunto mais amplo de filtros | Listagem administrativa; conjunto de filtros publicado mais estreito |
| Relacionamento de inscrição pessoal | Presente no modelo do aluno onde aplicável | Não está no modelo de OA do administrador |
| duração / creditDuration | Publicado no modelo do aluno | Não publicado no modelo de OA do administrador |
| authorDetails / analysisLaunchUrl / isAlternateComplete | Campos de modelo somente do aluno na referência da API Swagger | Não publicado no modelo de administrador |
| adaptiveConfigs | Não publicado no modelo do aluno | Campo de modelo somente de administrador |
| LOs relacionados, associação de catálogo visível, consulta POST | Compatível | Não suportado; use o fluxo de trabalho do aluno autorizado corretamente, não uma substituição de administrador assumida |

>[!IMPORTANT]
>
>As funções de interface do usuário de um usuário, os escopos concedidos de um aplicativo OAuth e a função efetiva usada para uma solicitação de API estão relacionados, mas distintos. Um administrador que usa um token de contexto do aluno ainda obtém a semântica do aluno. Não inferir o contexto de API efetivo apenas de quem possui a conta.

## O que os catálogos e objetos de aprendizado representam

Um **catálogo** é uma coleção de conteúdo de aprendizado gerenciada administrativamente, compartilhada com uma audiência. Não é uma inscrição do aluno e não é um curso em si. Um objeto de aprendizado pode pertencer a mais de um catálogo.

Um **learningObject** é a representação de recurso público compartilhado para:

| loType público | Termo típico da interface do usuário | Exemplo de ID público |
| --- | --- | --- |
| curso | Curso | curso:77341 |
| learningProgram | Programa de aprendizado (Caminho de aprendizado) | learningProgram:9102 |
| certificação | Certificação | certificação:2201 |
| jobAid | Ajuda de tarefa | jobAid:8801 |

A API usa o nome **learningProgram** para programas de aprendizado (também chamado de caminhos de aprendizado em alguns textos de produto). Não o substitua por learningPath em IDs ou filtros. Este guia usa “Programa de aprendizado” para a mesma coisa.

### Quatro perguntas que não devem ser confundidas

1. **Associação ao catálogo:** é um curso em um catálogo visível para este aluno?
2. **Visibilidade do OA:** este chamador pode recuperar este objeto de aprendizado?
3. **Qualificação para inscrição:** este aluno pode se inscrever em uma instância específica agora?
4. **Consumo/conclusão:** o aluno pode iniciar módulos e os concluiu?

Uma resposta positiva à primeira questão não permite estabelecer as outras três. A política de publicação/aposentadoria, pré-requisitos, tipo de inscrição, prazos, vagas, aprovação, acesso pago e configuração de instância ainda podem importar.

### Essas sete operações não configuram catálogos

Use o aplicativo do administrador ou autor ou uma API compatível separadamente para criar e configurar catálogos e conteúdo de aprendizado. As sete operações aqui leem informações de catálogo/conteúdo; `POST /learningObjects/query` executa uma consulta e não cria um objeto de aprendizado.

## Dependências de configuração do administrador e do autor

### Configuração mínima para um catálogo de aluno autenticado

1. **Crie o conteúdo de aprendizado.** No aplicativo Autor, crie o curso ou outro OA; adicione módulos, nomes/descrições localizados, habilidades, tags e configurações relevantes.
2. **Publish.** Salvar um rascunho não é publicar. Uma API do aluno não é uma visualização de criação nem uma exportação de conteúdo de rascunho.
3. **Configurar instâncias utilizáveis.** Verifique o estado da instância, datas, prazos, limites de vagas, detalhes da sessão e política de inscrição. Um curso publicado e uma instância aberta não são conceitos intercambiáveis.
4. **Crie ou selecione um catálogo.** No aplicativo de administração, abra **Catálogos** e selecione/crie o catálogo apropriado.
5. **Adicione o conteúdo.** Na área **Conteúdo** do catálogo, adicione os cursos, programas de aprendizado, certificações ou ajudas de tarefa relevantes e salve.
6. **Habilitar o catálogo.** Criar e adicionar conteúdo não é, por si só, uma opção para os alunos.
7. **Compartilhe-o com o público pretendido.** Usar o **Compartilhar Internamente** e os grupos de usuários apropriados. Confirme a associação de grupo real do aluno de teste, incluindo quaisquer regras de população de usuários externos.
8. **Verifique o catálogo padrão.** O catálogo padrão criado por conta compartilha conteúdo com os alunos por padrão. Se o acesso deve ser seletivo, verifique essa rota também; restringir apenas um catálogo personalizado não é prova suficiente de que todo o acesso alternativo foi removido.
9. **Teste com o contexto autorizado do aluno pretendido.** Comparar uma exibição da interface do administrador com uma resposta da API do aluno não é um teste de permissão válido.

### Mapa de dependências de Configurações para API

| Proprietário da configuração/área | O que verificar | Efeito da API/consequência da integração |
| --- | --- | --- |
| Administrador: Catálogos | Associação de conteúdo, estado Ativado/Desativado, compartilhamento | Altera o catálogo/conjunto de conteúdo detectável; a existência do catálogo sozinho não é visibilidade |
| Administrador: grupos de usuários e campos ativos | Associação de público-alvo atual do aluno | Uma ID de catálogo correta não concede acesso a um aluno fora do público compartilhado |
| Administrador: catálogo padrão | Sua política de visibilidade e o caminho de acesso alternativo que ela oferece | Explica por que um curso pode permanecer acessível fora do catálogo personalizado alterado |
| Administrador: apresentação do catálogo | isListable, isInternallySearchable, imagens, metadados localizados | Os sinalizadores de apresentação/listagem/pesquisa não são sinônimos da decisão de autorização completa |
| Autor: publication/lifecycle | Rascunho versus publicado; retirada e republicação | Determina a disponibilidade do aluno e a atualidade/estado dos metadados retornados |
| Administrador: **Desativar** configuração | Se os alunos inscritos mantêm acesso ao conteúdo retirado | Não codifique que cada OA desativado seja visível para todos ou invisível para todos |
| Autor/Administrador: tipo de inscrição | Autoinscrição, aprovação do gerente, indicação do gerente, inscrição automática | A visibilidade não autoriza a autoinscrição direta |
| Autor/administrador: configuração de instância | Prazos finais de inscrição/conclusão, licenças, horários de sessão, estado da instância | Um LO visível pode não ter uma instância inscrita no momento |
| Autor: pré-requisitos e pedidos | LOs de pré-requisito necessários; pedido de sub-LO/módulo | Usar LOs de pré-requisito e os campos de imposição; a renderização do conteúdo não desiste dos requisitos |
| Autor: metadados localizados | Traduções reais criadas | language e sortLanguage não traduzem conteúdo ausente |
| Autor: tags, habilidades, créditos | Nomes exatos de tag/habilidade e atribuições de nível | Conduz filtros correspondentes e relações de habilidades; uma tag ausente não pode ser inferida do título do curso |
| Administrador: etiquetas do catálogo | Se as etiquetas de catálogo são exibidas (**Configurações > Geral > Mostrar Etiquetas de Catálogo**) e as etiquetas definidas em **Configurações > Etiquetas de Catálogo** | Os filtros de rótulo podem falhar quando o rótulo não existe ou os rótulos não estão em uso |
| Administrador/Autor: critérios de recomendação | Produtos/funções/níveis de recomendação configurados e conteúdo de aprendizado adequado | Os filtros de recomendação e a classificação da pontuação de recomendação exigem os recursos/dados relevantes |
| Administrador: commerce setup; Autor: price | Conector/configuração do Commerce e conteúdo pago/gratuito | Os filtros de preço são úteis somente quando o conteúdo comercial está configurado; não inferir a permissão de pagamento da visibilidade |
| Administrador/Autor: locais de sala de aula | Hierarquia de local de conta e atribuições de sessão válidas | Usar valores válidos de filtro de cidade/localização; as IDs de localização são valores hierárquicos, não texto arbitrário |
| Autor/Administrador: Programas de aprendizado | Configuração avançada/adaptável e OAs componentes | Os programas aprimorados são omitidos pela configuração ignoreEnhancedLP padrão; o conteúdo filho pode precisar do programa de aprendizado principal ou da manipulação de certificação |
| Administrador: compartilhamento de catálogo externo | Compartilhamento aceito, expiração, limite de inscrição, configuração de conta de recebimento | Um catálogo da conta de origem não pode ser usado automaticamente por um aluno da conta de recebimento |
| Autor/administrador: medalhas | Medalha anexada à instância ou nível de habilidade do objeto de aprendizado apropriado | instance.badge é configuração; medalhas obtidas são uma preocupação userBadges separada |

### O compartilhamento externo não é um acesso anônimo

A documentação pública do produto descreve o compartilhamento do catálogo entre contas ALM: o administrador de recebimento aceita o compartilhamento. Um catálogo é compartilhado interna ou externamente, não ambos, e o catálogo padrão não pode ser compartilhado externamente. O compartilhamento pode ter limites de inscrição e uma data de expiração. A propriedade, as restrições de edição e a propagação da atualização são diferentes para o conteúdo adquirido. A expiração/cancelamento do compartilhamento pode desativar os OAs adquiridos e bloquear novas inscrições sem implicar comportamento idêntico para os alunos existentes.

Use as IDs retornadas na conta cujo token está fazendo a solicitação. Para catálogos adquiridos, peça ao administrador da conta de recebimento para confirmar o compartilhamento, a aceitação e a disponibilidade de conteúdo. Repita a leitura relevante após uma alteração de configuração. As contas conectadas podem não ser atualizadas exatamente ao mesmo tempo.

### O que a interface do aluno incorporada faz que esses pontos de extremidade não

A interface do usuário do ALM combina catálogos com configuração de home page, dados de inscrição, recomendações, disponibilidade de instância/sessão, comércio, identidade visual e outros serviços. Uma lista de APIs não é uma cópia serializada da página de interface de usuário completa. Trate as inconsistências de UI/API como uma investigação de configuração/contexto primeiro, não automaticamente um bug de registro ausente.

## Limites de autenticação, regiões e uso público

Todas as sete operações exigem um token de portador OAuth válido. Use o escopo suportado menos privilegiado: **aluno:read** para experiências do aluno e **administrador:read** para leituras administrativas com suporte. O token deve ser emitido para a conta correta, a permissão do aplicativo e a implantação regional.

### Teste na referência da API do Swagger

Abra a referência da região que hospeda sua conta da Adobe Learning Manager. Use o mesmo host regional para solicitações de autorização e API. Se não souber qual região usar, peça ao administrador para confirmar a região de logon da conta.

| Região Conta | Referência da API do Swagger | Host da API |
| --- | --- | --- |
| EUA | [Abrir a referência da API Swagger dos EUA](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| UE | [Abrir a referência de API EU Swagger](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [Abrir a referência de API do Swagger APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| França | [Abrir a referência da API France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

1. Em **Selecionar função**, escolha **Aluno** ou **Administrador** conforme especificado para o ponto de extremidade. Selecione **Autorizar** e entre na conta correspondente. Selecionar uma função na referência de API altera os pontos de extremidade mostrados; isso não concede ao seu aplicativo permissões adicionais.
2. Expanda o **catálogo** e abra o ponto de extremidade que deseja testar. Insira o caminho e os valores de consulta necessários. Para pontos finais que aceitam um corpo JSON, cole o corpo de exemplo no campo do corpo da solicitação depois de substituir os valores de amostra pelos detalhes da conta de teste.
3. Selecione **Experimente!** para enviar a solicitação. Você pode tentar os endpoints disponíveis para sua função e conta. Verifique a **URL da Solicitação**, o valor de **Curl** gerado e o status e o corpo da resposta na mesma página. Confirme se o URL de solicitação usa o host regional da sua conta.
4. Remova todos os tokens de acesso e dados pessoais do URL de solicitação, valor de ondulação ou resposta antes de compartilhá-los.

`POST /learningObjects/query` recupera dados sem alterá-los. Cole o filtro JSON no campo de corpo e insira `include`, classificação e valores de paginação nos campos de consulta.

### Alunos autenticados, não um feed de catálogo anônimo público

A referência limita explicitamente as APIs do aluno aos fluxos de trabalho que envolvem um aluno totalmente licenciado/registrado com um token de usuário válido. Eles não devem ser reutilizados como estão para visitantes anônimos, usuários não conectados ou acesso de usuário compartilhado. Um guia do desenvolvedor legível publicamente **não** torna a API legível publicamente sem autenticação.

Mantenha os tokens de administrador e os segredos do cliente OAuth fora do código do navegador, pacotes de aplicativos para dispositivos móveis, URLs, análises, capturas de tela e exemplos. Um proxy de back-end não autoriza, por si só, a republicação de conteúdo restrito ou o uso do token de um aluno para visitantes não relacionados. Confirme o recurso apropriado de produto não conectado com Adobe para esse caso de uso.

### Cabeçalhos

```http
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Para a consulta POST, envie também:

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

As solicitações GET não têm corpo de solicitação. Use a configuração OAuth apropriada ao seu aplicativo; selecionar Admin no seletor de função da documentação altera a referência de API exibida, não os privilégios de um token existente.

## Solicitações, respostas, IDs, paginação e limites

### Identificadores públicos

- As IDs de catálogo são cadeias de caracteres, geralmente de aparência numérica, como **123**. Use as IDs retornadas pela API em vez de sintetizar aliases.
- As IDs de OA incluem seu prefixo de tipo público, como **course:77341** ou **learningProgram:9102**. Um número de banco de dados vazio não é um ID de OA público.
- O tipo de recurso permanece **learningObject** em respostas JSON. Não é um curso; o tipo específico está em **attributes.loType**.
- Instância do OA, inscrição, nível de habilidade e IDs de recurso são identificadores separados. Não derive uma de outra ou passe uma ID de instância para um ponto de extremidade do LO.
- Trate cada ID como uma cadeia de caracteres e use um construtor de URL para codificar valores de caminho/consulta. Preservar a ID exata retornada pelo serviço.

### Estrutura de recurso JSON:API-style

As respostas de catálogo e consulta do LO colocam os registros em **dados**. Os campos de negócios escalares estão sob **atributos**, e a vinculação de recursos relacionados está sob **relações**. Os recursos incluídos normalmente são colocados em uma coleção **incluída** de nível superior.

```json
{
  "data": {
    "id": "course:77341",
    "type": "learningObject",
    "attributes": {
      "loType": "course",
      "state": "Published",
      "localizedMetadata": [
        {
          "locale": "en_US",
          "name": "Cloud Security Fundamentals",
          "description": "Core security practices"
        }
      ]
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:77341_81401",
            "type": "learningObjectInstance"
          }
        ]
      }
    }
  }
}
```

Esta é uma resposta deliberadamente reduzida de detalhes ilustrativos, não uma garantia de campo exaustiva. As listas retornam uma matriz nos dados. As leituras de registro único retornam um recurso quando bem-sucedidas. Atributos/relações opcionais ausentes e valores nulos devem ser manipulados.

**Exceção:** isMemberOfVisibleCatalogs retorna um **objeto JSON direto de ID para booleano**, não dados/recursos. Não o alimente em um decodificador de lista JSON:API genérico.

Resolver registros incluídos por **(tipo, id)**, não pela posição da matriz ou somente pela id. Uma inclusão solicita recursos relacionados, não colunas escalares extras; localizedMetadata é um atributo, não uma inclusão de relação.

### Paginação por ponto de extremidade

| Ponto de extremidade | Solicitação inicial | Continuar | Não assumir |
| --- | --- | --- | --- |
| /catalogs | page\[offset]=0 e page\[limit]=10 | Siga o próximo link fornecido, se houver; caso contrário, avance com o deslocamento de acordo com o tamanho de página solicitado até uma página de terminal vazia | Suporte ao cursor; uma página é todo o inventário do catálogo |
| OBTER /learningObjects | Omitir página\[cursor] na primeira solicitação | Usar o próximo cursor/link retornado com a mesma função, filtros, inclusões e classificação | suporte a page\[offset], um cursor numérico, instantâneo estável ou posição salva para uma sincronização posterior |
| POST /learningObjects/query | Primeiro POST sem cursor | Repita o POST com o mesmo corpo e as mesmas opções de consulta, adicionando a página\[cursor] retornada | Um link retornado pode ser seguido com segurança como GET; os corpos de POST não são codificados nos próximos links |
| /relatedLOs | limit=5 por padrão | Nenhuma continuação de cursor/deslocamento publicada | Que meta.count implica que todos os resultados podem ser paginados |
| Operações com registro único e associação | Sem paginação | Não se aplica | A adição de parâmetros de página expande seu escopo |

Uma página curta não significa necessariamente que a verificação foi concluída: a visibilidade ou o carregamento de recursos podem reduzir os registros retornados. Preferir o próximo cursor/link real. Proteja-se contra cursores repetidos, IDs duplicadas e loops infinitos. Os cursores são específicos do contexto da solicitação; não os divida, modifique ou reutilize entre funções ou filtros alterados.

Para um inventário completo programado, inicie uma nova sequência de solicitação em cada execução e adicione ou atualize por (tipo, id). Essas sete operações não estabelecem um fluxo salvo de alterações ou feed de exclusão. Não salve um cursor de fim de execução e descreva a próxima execução como uma sincronização incremental garantida.

### Tamanhos de página e limites de solicitação

| Limite | Referência publicada/configuração de integração conservadora | Notas de uso |
| --- | --- | --- |
| Tamanho padrão da página | 10 | Aplica-se quando page\[limit] é omitido |
| Tamanho da página com inclusão não vazia | Usar no máximo 10 | Um valor maior é rejeitado com PAGE\_LIMIT\_OVER\_MAX |
| Tamanho da página sem inclusão | O texto de referência da API descreve um máximo de 10 | As operações de lista e consulta também aceitam até 100 quando include está ausente ou vazio. Trate isso como uma observação de uso, não como um limite portátil incondicional |
| Lote de IDs de catálogo/OA | No máximo 10 | As leituras de ID explícita usam um caminho de pesquisa de ID; a paginação de lista não é uma maneira de aumentar esse limite |
| Lote de IDs de associação | Obrigatório; no máximo 10 IDs enviadas | As chaves de saída são desduplicadas; as contagens de limites são IDs separadas por vírgula, portanto as duplicatas não justificam o envio de uma solicitação maior |
| Cada caminho de inclusão pontilhado | No máximo 7 segmentos | O arremate é por caminho separado por vírgula |
| sortLanguage | No máximo 4 valores | Valores em excesso são rejeitados |
| Expressões avançadas de tag/rótulo | Consulte consulta POST | No máximo 10 linhas AND e no máximo 20 alternativas OR por linha |
| Recomendações relacionadas/programas de aprendizado | o padrão do limite é 5 | A API limita esses dois modos de resultado em 10 |

Para exemplos portáteis, este guia usa **página\[limite]=10**. Quando uma operação permite um tamanho de página de 100, esse tamanho se aplica somente quando a solicitação não tem inclusão. Com inclusão, o máximo é 10, e um valor maior retorna PAGE\_LIMIT\_OVER\_MAX (título `Page limit exceeded`). Essa regra é incorporada à API e não varia de acordo com a conta ou a região. Portanto, adicionar include a uma solicitação de página maior que estava trabalhando anteriormente a torna inválida. Não infere que uma página de 100 registros permite 100 IDs.

### Taxas de solicitação anunciadas

As taxas abaixo são os valores mostrados na referência da API para cada operação e função. São rótulos informativos, não os limites impostos, que a Adobe Learning Manager configura e que podem diferir por conta, aplicativo ou usuário (consulte a nota sobre limites de solicitação na parte superior deste guia). **rpm** significa solicitações por minuto; **rph** significa solicitações por hora. Faça sua integração de forma conservadora e honre o HTTP 429.

| Operação | Referência do aluno | Referência do administrador |
| --- | --- | --- |
| GET /catalogs | 10 rpm | Nenhuma taxa por operação publicada nesta exibição |
| GET /catalogs/{id} | 15 rpm | Nenhuma taxa por operação publicada nesta exibição |
| OBTER /learningObjects | 70 rpm | 500 rph |
| GET /learningObjects/{id} | 15 rpm | 500 rph |
| GET /learningObjects/{id}/relatedLOs | 15 rpm | Sem suporte |
| GET /learningObjects/isMemberOfVisibleCatalogs | 15 rpm | Sem suporte |
| POST /learningObjects/query | 70 rpm | Sem suporte |

A ausência de um número publicado não é acesso ilimitado. As operações que não têm limite próprio compartilham um orçamento de solicitação para cada usuário e método HTTP, portanto, as chamadas para pontos de extremidade diferentes que usam o mesmo método contam para o mesmo limite. Honrar Retry-After quando fornecido e usar recuo limitado com tremulação para limitação. Evite uma chamada de detalhes por registro separada para cada cartão quando os resultados da lista e as inclusões direcionadas forem suficientes.

### Incluir caminhos e campos

Os endpoints do OA aceitam inclusões de relação, como **instâncias**, **habilidades.nívelhabilidade.habilidade**, **autores** e **OAs de pré-requisito**. Uma solicitação de detalhes do aluno também pode usar a **inscrição**. Valide caminhos mais profundos em relação ao modelo de recurso relacionado e à função atual.

Exemplos:

```text
include=instances,skills.skillLevel.skill
include=instances.badge
include=prerequisiteLOs,subLOs
include=enrollment
```

O caminho **loResources** está marcado como preterido/inacessível para operações de consulta de lista e POST do objeto de aprendizado **; usá-lo, inclusive como um caminho aninhado, como instance.loResources, pode ser rejeitado.** Em vez disso, busque os detalhes/recursos de instância apropriados e verifique se o ponto de extremidade inclui a referência da API. Não prometa que a listagem de todos os módulos do curso é suportada apenas porque existe uma relação de módulo em outra parte do gráfico.

As solicitações de lista de catálogos/detalhes publicam **nenhum parâmetro de inclusão**, mesmo que a lista de campos de catálogo exponha uma relação de páginas. Não suponha que uma inclusão seja aceita simplesmente porque ela aparece no modelo de recurso.

Use `fields[learningObject]=loType,localizedMetadata` quando precisar de campos selecionados. Verifique os nomes dos campos na referência da API do Swagger e trate com segurança os valores adicionais ou não disponíveis. Selecionar os campos não altera as permissões de acesso do chamador.

### Usar include para recuperar informações relacionadas

> **Observação:** os exemplos usam IDs de amostra e respostas encurtadas. Substitua IDs pelos valores da sua conta. Os campos disponíveis e informações relacionadas dependem das permissões do chamador e das configurações da conta.

#### Chaves JSON a serem lidas antes de adicionar uma inclusão

| Pergunta | Resposta de recurso único | Listar resposta |
| --- | --- | --- |
| Onde está o recurso principal? | **dados** | Cada entrada em **data\[]**; data\[0] é apenas um exemplo, não o resultado inteiro |
| Que tipo de recurso é este? | **data.type** | **dados\[índice].tipo** |
| Onde está a ID? | **data.id** | **dados\[índice].id** |
| Onde estão os valores de campo comuns? | **data.attributes** | **dados\[índice].atributos** |
| Onde está o vínculo de um relacionamento? | `data.relationships.<relationship>.data` | `data[index].relationships.<relationship>.data` |
| Onde estão incluídos os recursos relacionados? | **Incluído\[]** de nível superior | O mesmo **incluído\[]** de nível superior, compartilhado por todos os registros primários |
| Onde está o nome de exibição de um OA? | **data.attributes.localizedMetadata\[].name** | **dados\[índice].atributos.localizedMetadata\[].nome** |

Os dados de uma relação podem ser um objeto **{type,id}**, uma matriz desses objetos ou nulo/vazio. Um objeto de vinculação tipo/id não é o objeto relacionado completo. Seus atributos completos, quando retornados, são encontrados pela correspondência de **tipo e id** em incluído, não usando incluído\[0]. Um learningObject usa relacionamentos como habilidades, instâncias, autores e subLOs; localizedMetadata é um atributo, portanto não pode ser expandido com `include`.

#### Comece com uma chamada limpa e expanda deliberadamente

1. Chame o ponto de extremidade com suporte **sem inclusão** e confirme a função/conta, o tipo de dados principal, os atributos necessários e qualquer vínculo de relação realmente retornado.
2. Se o relacionamento desejado estiver ausente, não conclua imediatamente que não existe nenhum registro relacionado. Algumas respostas padrão/parciais omitem o vínculo. Inspect o modelo de recurso na referência sob a **mesma função** e confirme se as publicações de ponto de extremidade incluem.
3. Solicite um nome de relacionamento válido, por exemplo include=instâncias em um learningObject. Mantenha os filtros, a classificação, o tamanho da página e a função existentes inalterados. Use **?include=...** quando não houver parâmetros de consulta; use **\&amp;include=...** quando uma cadeia de caracteres de consulta já existir.
4. Leia o `relationships.<name>.data` do recurso primário. Resolva cada vínculo com a matriz simples incluída pelo par **(type,id)** e, em seguida, leia os atributos do recurso correspondente.
5. Inspect os relacionamentos próprios do recurso correspondente ou sua lista de campos. Estenda o caminho de inclusão original com um ponto e o **próximo nome de relação**, não seu tipo, ID ou nome de atributo.
6. Repita esse procedimento apenas para as informações de que realmente precisa. A profundidade do caminho de inclusão está limitada a sete segmentos; um caminho sintaticamente válido ainda não substitui permissões, dados indisponíveis, restrições de ponto de extremidade ou configuração de recurso.

Os exemplos listam explicitamente os caminhos pai ao lado de caminhos mais profundos para facilitar a leitura. Não confie em uma suposta ordem em incluído. Uma resposta composta mais profunda permanece **plana no nível superior incluída**; o ALM não precisa aninhar o objeto de habilidade completo dentro do objeto skillLevel completo.

#### Gramática de caminho: somente nomes de relacionamento

| Incluir valor | Interpretação |
| --- | --- |
| **instâncias,autores** | Duas relações de irmãos do learningObject principal |
| **habilidades.nívelhabilidade.habilidade** | Siga as habilidades do OA, depois learningObjectSkill.skillLevel, depois skillLevel.skill |
| **instãncias.emblema** | Siga as instâncias do OA, depois o relacionamento da medalha de cada instância |
| **dados.relações.instâncias** | Errado: as chaves do contêiner de resposta JSON não são segmentos de caminho de inclusão |
| **instâncias.atributos.estado** | Errado: state é um atributo a ser lido após resolver o objeto relacionado |
| **incluídas.instâncias** | Errado: incluído é um contêiner de resposta, não um relacionamento |

Vírgula significa “incluir também este caminho separado”. Ponto significa “continuar ao longo desta cadeia de relacionamento”.

#### Adicionar inclusões sem alterar a solicitação

Mantenha os filtros, a classificação e o tamanho da página originais ao adicionar `include`. Comece na primeira página ao alterar os caminhos de inclusão e mantenha os mesmos caminhos ao ler as páginas restantes.

Para `POST /learningObjects/query`, adicione `include` à URL. Mantenha o método POST e o corpo do filtro JSON inalterados.

#### Dados ausentes e inclusões sem suporte

- Nenhuma chave incluída em uma resposta limpa é normal. Nenhuma ligação de relacionamento em uma resposta limpa não é uma garantia universal de “nenhum relacionamento”.
- Se uma relação for explicitamente nula/vazia, talvez não haja nenhum registro associado nesse contexto. Se um link válido estiver presente, mas seu objeto completo estiver ausente, trate-o como não resolvido, em vez de fingir que seus atributos existem.
- Um modelo com relações não prova, por si só, que **este ponto de extremidade/função** dá suporte à inclusão. Primeiro verifique a tabela de parâmetros de ponto final.
- Não construa pontos finais de acompanhamento pluralizando tipo ou dividindo IDs. Use apenas APIs detalhadas documentadas separadamente para a família de recursos retornada e a função permitida ou um link relacionado compatível. Antes de enviar um token de portador para um URL retornado, imponha sua origem aprovada e a política de autorização.
- Nomes de relação inválidos podem produzir MODEL\_PATH\_DOESNT\_EXIST; caminhos muito profundos podem produzir TOO\_LONG\_MODEL\_PATH. Outras restrições de ponto de extremidade podem falhar como BAD\_REQUEST. Campos de erro reais do Inspect em vez de assumir que cada resposta tem uma propriedade de erro simples.
- Uma inclusão pode reduzir uma página maior permitida para o limite normal de 10 registros. Comece com page\[limit]=10 e mantenha a paginação normal; incluir uma coleção relacionada não é prova de que cada registro relacionado é retornado sem seus próprios limites.
- Trata-se de guias em forma de leitura, não de comprovante de aprendizado concluído, de uma credencial obtida, da qualificação atual ou da permissão para expor os dados publicamente.

#### Mapa de inclusão-suporte da API de catálogo

| Operação | Incluir publicado para | Chamada limpa/primeira expansão | Caminho mais profundo ou alternativo útil |
| --- | --- | --- | --- |
| GET /catalogs | Nenhuma função | GET /catalogs?page\[limit]=10 | Ler atributos do catálogo; consultar learningObjects com filter.catalogIds para conteúdo |
| GET /catalogs/{id} | Nenhuma função | GET /catalogs/123 | O relacionamento de páginas em sua lista de campos não cria um parâmetro de inclusão |
| OBTER /learningObjects | Aluno e Administrador | Adicionar include=skills a uma lista de permissões | skill.skillLevel.skill; instâncias.badge; observar restrições da lista |
| GET /learningObjects/{id} | Aluno e Administrador | Adicionar instâncias include=ao detalhe do OA | instance.badge; skills.skillLevel.skill |
| GET /learningObjects/{id}/relatedLOs | Somente aluno | Adicionar include=skills à lista relacionada | skill.skillLevel.skill, sujeito a visibilidade |
| GET /learningObjects/isMemberOfVisibleCatalogs | Nenhuma função | Consulta de IDs de curso; mapa booleano direto | Não é uma lista de recursos JSON:API e nenhum parâmetro include |
| POST /learningObjects/query | Somente aluno | Adicionar inclusão ao URL, não ao corpo do filtro | skill.skillLevel.skill; manter método e filtrar corpo na continuação |

Os **catálogos** e **metadadosLocalizados** de um objeto de aprendizado são atributos, não relações a serem incluídas. Não envie include=catalogs ou include=localizedMetadata para solicitar definições/traduções de catálogo. Leia attributes.localizedMetadata e use a leitura de catálogo documentada separadamente quando as definições de catálogo forem necessárias. O ponto de extremidade deve oferecer suporte a include mesmo se seu modelo contiver algumas relações.

#### Exemplo de catálogo A: limpar lista de objetos de aprendizado

Este exemplo é uma página de cursos visíveis para a função autorizada. Todos os valores são ilustrativos; a saída padrão pode ser diferente. O tipo de recurso principal é learningObject, enquanto attributes.loType diz curso.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course&page[limit]=10&sort=name
```

```json
{
  "data": [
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
      }
    }
  ]
}
```

Leia **data\[index].attributes.localizedMetadata\[]** e selecione a localidade desejada para obter um nome para exibição. Nenhuma inclusão é necessária para ler um atributo que já está presente. A resposta abreviada intencionalmente não tem vínculo de habilidades. Verifique o modelo learningObject: sua relação **habilidades** se destina a learningObjectSkill, não a habilidade diretamente.

#### Exemplo de catálogo B: incluir os registros da etiqueta de habilidade

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course&page[limit]=10&sort=name&include=skills
```

```json
{
  "data": [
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
    }
  ],
  "included": [
    {
      "id": "course:77341_410",
      "type": "learningObjectSkill",
      "attributes": {
        "credits": 10
      }
    }
  ]
}
```

O caminho **dados\[0].relacionamentos.habilidades.dados\[0]** identifica um registro learningObjectSkill. Tipo de correspondência=learningObjectSkill e id=course:77341_410 incluídos. Seus **attributes.credits** descrevem a contribuição do OA; não é o nome da habilidade. Para localizar o nível e a definição de habilidade, siga a relação **skillLevel** desse recurso e a relação **skill** do skillLevel.

#### Exemplo de catálogo C: expanda o nível e a definição de habilidade

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course&page[limit]=10&sort=name&include=skills,skills.skillLevel,skills.skillLevel.skill
```

```json
{
  "data": [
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
    }
  ],
  "included": [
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

| De | Vínculo de relacionamento | Corresponder objeto inteiro | Ler valor |
| --- | --- | --- | --- |
| Cada OA principal | relationship.skills.data\[] | learningObjectSkill, id correspondente | attributes.credits |
| Cada tag de habilidade correspondente | relationship.skillLevel.data | skillLevel, id correspondente | attributes.name / nível |
| Cada nível correspondido | relationship.skill.data | habilidade, id correspondente | attributes.name |

Não há nenhum objeto de habilidade completo aninhado em data\[0].relationship.skills.data\[0].skillLevel.skill. Esses itens de dados são **identificadores**, e os objetos completos permanecem sem graça incluídos.

Repita essas etapas para cada objeto de aprendizado e cada tag de habilidade vinculada. Se um item não estiver em `included`, mostrar seus detalhes como indisponíveis. Não trate um valor ausente como zero créditos ou uma habilidade ausente.

#### Outra ramificação: emblemas configurados em instâncias de LO

| Iniciar | Primeira expansão | Expansão mais profunda | Significado |
| --- | --- | --- | --- |
| Detalhe do OA | include=instâncias | include=instâncias,ocorrências.emblema | Configuração da instância e sua definição de medalha configurada |
| Detalhes do OA do aluno | include=inscrição | O Inspect usa o modelo de inscrição somente do aluno antes de estender | Inscrição pessoal, não uma lista para toda a conta |
| Lista/consulta do OA | include=habilidades | include=habilidades,skills.skillLevel,skills.skillLevel.skill | Etiqueta de habilidade para nível para habilidade; restrições de lista ainda se aplicam |

As medalhas de instância configuradas não são prova de que o aluno as ganhou. Use o userBadge apropriado lido para prêmios ganhos. O modelo do OA do administrador não publica o relacionamento de inscrição somente do aluno; não copie o caminho do aluno em um administrador para incluir apenas porque o URL parece o mesmo.

**Importante:** não use `loResources` ou `instances.loResources` na lista de objetos de aprendizado ou na consulta POST. Use um detalhe suportado ou uma solicitação de instância quando as informações do módulo forem necessárias e verifique seus relacionamentos permitidos na referência da API Swagger.

#### Expandir uma consulta POST sem alterar a forma do corpo

A consulta somente leitura limpa tem filtros em um objeto JSON simples, e a consulta expandida adiciona include no URL. Este é o formulário expandido. Para limpá-lo, remova apenas o parâmetro de consulta include e deixe o método/corpo inalterado.

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/query?page[limit]=10&sort=name&include=skills,skills.skillLevel,skills.skillLevel.skill
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Amostra do corpo da solicitação (JSON)**

```json
{
  "filter.loTypes": [
    "course"
  ],
  "filter.catalogIds": [
    "123"
  ]
}
```

Não coloque include dentro de data.attributes ou transforme o corpo do filtro em uma estrutura de resposta de recurso JSON:API. Mantenha o mesmo corpo/método, função, classificação e inclusão ao seguir um cursor de consulta POST retornado.

## Campos e relacionamentos de recursos

As tabelas de campos abaixo são um instantâneo dos dois modelos de função publicados. **Ambos** significa que o campo está publicado em ambos os modelos, não que cada LO tenha um valor não nulo. Os valores dependentes de recurso, específicos do tipo de objeto de aprendizado, ausentes e vazios são normais.

### Catálogo

O recurso tem id (string) de nível superior, tipo (catálogo), atributos e qualquer vínculo de relação retornado. O vocabulário de estado do catálogo está **Habilitado/Desabilitado**, diferentemente do vocabulário **Publicado/Expirado** de um OA.

| Atributo | Tipo | Significado |
| --- | --- | --- |
| `contentImageUrl` | cadeia de caracteres | Url da Imagem de Conteúdo para o Catálogo |
| `dateCreated` | cadeia de caracteres | Data em que o catálogo foi criado. A data está no formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `dateUpdated` | cadeia de caracteres | Data de modificação do catálogo. A data está no formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `description` | cadeia de caracteres | Descrição do catálogo |
| `imageUrl` | cadeia de caracteres | Url de Miniatura do Catálogo |
| `isDefault` | booleano | É o catálogo padrão? |
| `isInternallySearchable` | booleano | O catálogo é pesquisável internamente? |
| `isListable` | booleano | É listável para fins de exibição |
| `name` | cadeia de caracteres | Nome do catálogo |
| `state` | cadeia de caracteres | Estado atual do catálogo. Os valores possíveis são Ativado e Desativado |
| `localizedMetadata` | matriz | Matriz de objetos localizationMetadata: metadados localizados para o catálogo |

O modelo de catálogo também expõe uma relação de **páginas**. Nenhuma publicação de operação de catálogo inclui. Um recurso de catálogo são metadados, não uma lista incorporada de todos os cursos que ele contém. Para obter conteúdo, consulte **/learningObjects?filter.catalogIds=...** e solicite explicitamente os tipos de objeto de aprendizado desejados.

Não trate isListable, isInternallySearchable, isDefault e state como intercambiáveis. Nenhum sozinho estabelece a qualificação da inscrição. Preferir localizedMetadata que corresponda à sua localidade de exibição e a um fallback de aplicativo documentado; o nome e a descrição do catálogo também estão presentes como atributos simples no modelo publicado.

### Campos do objeto de aprendizado

A ID de nível superior é a ID do objeto de aprendizado com prefixo público; o tipo é learningObject. A tabela abrange a união dos atributos de aluno e administrador na referência da API Swagger. Objetos aninhados têm sua própria lista de campos; os campos não são achatados na página principal.

| Atributo | Tipo | Função | Descrição |
| --- | --- | --- | --- |
| `adaptiveConfigs` | matriz | Administrador | \[imposta] Matriz de objetos adaptiveConfig: lista simples de regras adaptativas por-(módulo, grupo de usuários) para o curso. Cada entrada vincula um loResource a um grupo de usuários com um sinalizador obrigatório. Somente administrador. |
| `analysisLaunchUrl` | cadeia de caracteres | Aluno | Somente ajuda de tarefa e somente quando loSubType é AI\_COACH: o URL de reinicialização da LTI para exibir uma análise de orientação de IA gerada anteriormente ou uma sequência de caracteres vazia, se ainda não houver nenhuma |
| `authorDetails` | matriz | Aluno | Matriz de objetos de autor: detalhes dos autores do objeto de aprendizado |
| `authorNames` | matriz | Ambas | Nomes de autor do objeto de aprendizado. Inclui autores legados também |
| `bannerUrl` | cadeia de caracteres | Ambas | URL do banner do objeto de aprendizado |
| `catalogLabels` | matriz | Ambas | \[imposta] Matriz de objetos catalogLabel: rótulos de catálogo associados ao objeto de aprendizado fornecido |
| `catalogs` | matriz | Ambas | \[obrigatório] Os catálogos aos quais o objeto de aprendizado pertence |
| `completionDateSameAsApprovalDate` | booleano | Ambas | Se a data de conclusão é igual à data de aprovação |
| `creditDuration` | número | Aluno | Duração de crédito do objeto de aprendizado. Um valor numérico bruto cuja unidade é definida pela nomenclatura da conta. |
| `dateCreated` | cadeia de caracteres | Ambas | Data de criação do objeto de aprendizado. A data está no formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `datePublished` | cadeia de caracteres | Ambas | Data de publicação do objeto de aprendizado. A data está no formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `dateUpdated` | cadeia de caracteres | Ambas | Data de modificação do objeto de aprendizado. A data está no formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `downloadable` | booleano | Ambas | Se o objeto de aprendizado pode ser baixado. |
| `duration` | número inteiro | Aluno | Duração do objeto de aprendizado em segundos. Atualmente, esse campo representa a duração total de todos os módulos em ritmo individualizado no curso. |
| `effectiveModifiedDate` | cadeia de caracteres | Ambas | Última data em que o objeto de aprendizado foi modificado. |
| `effectivenessData` | cadeia de caracteres | Ambas | \[imposto] Dados de eficácia do objeto de aprendizado |
| `effectivenessIndex` | número inteiro | Ambas | Índice de eficácia de um objeto de aprendizado |
| `enrollmentType` | cadeia de caracteres | Ambas | Tipo de inscrição de um objeto de aprendizado. Inscrição Automática, Nomeado pelo Gerente, Aprovação do Gerente e Inscrição Automática |
| `extensionOverrides` | matriz | Ambas | \[enforced] Matriz de objetos nativeExtension: a extensão substitui no LO |
| `externalSkillNames` | matriz | Ambas | Nomes de habilidades externas associados a um objeto de aprendizado |
| `gracePeriod` | número inteiro | Ambas | Período de carência de uma certificação |
| `gradebookAllModules` | booleano | Ambas | Se o catálogo de notas se aplica a todos os módulos do curso |
| `gradebookEnabled` | booleano | Ambas | Se o catálogo de notas está ativado para o curso |
| `gradebookPassingScore` | número inteiro | Ambas | Pontuação de aprovação configurada para o catálogo de notas do curso |
| `gradebookVisibleLearner` | booleano | Ambas | Se o livro de notas está visível para os alunos do curso |
| `hasOptionalLoResources` | booleano | Ambas | Se o loResource do LO fornecido tem módulos opcionais presentes |
| `hasPreview` | booleano | Ambas | Se o objeto de aprendizado contém o módulo de visualização |
| `imageUrl` | cadeia de caracteres | Ambas | URL de miniatura do objeto de aprendizado |
| `instanceSwitchEnabled` | booleano | Ambas | Se a opção de instância estiver habilitada para a conta |
| `isAdaptive` | booleano | Ambas | Se o OA é adaptativo |
| `isAlternateComplete` | booleano | Aluno | Se o OA foi preenchido alternadamente por outro OA |
| `isBookmarked` | booleano | Ambas | Se o objeto de aprendizado está marcado. |
| `isEnhancedLP` | booleano | Ambas | Se o Programa de aprendizado é um programa de aprendizado aprimorado |
| `isExternal` | booleano | Ambas | Se o objeto de aprendizado é interno ou externo |
| `isMqaEnabled` | booleano | Ambas | Se várias tentativas de questionário estão habilitadas |
| `isPrerequisiteEnforced` | booleano | Ambas | Se a ordem dos objetos de aprendizado de pré-requisito é imposta em um objeto de aprendizado |
| `isSubLoOrderEnforced` | booleano | Ambas | Se a ordem dos subobjetos de aprendizado é imposta em um objeto de aprendizado |
| `localizedMetadata` | matriz | Ambas | Matriz de objetos localizationMetadata: todas as strings localizadas, como nome, descrição e visão geral |
| `loFormat` | cadeia de caracteres | Ambas | Tipo de entrega do OA, por exemplo, ONLINE/BLENDED/F2F/ACTIVITY/VC |
| `loResourceCompletionCount` | número inteiro | Ambas | Número mínimo de loResources a ser consumido para concluir o curso |
| `loSubType` | cadeia de caracteres | Ambas | Tipo do objeto de aprendizado, como ONLINE, F2F, MESCLADO, VC ou baseado em ATIVIDADE |
| `loType` | cadeia de caracteres | Ambas | Tipo do objeto de aprendizado, como curso, programa de aprendizado, certificação, ajuda de tarefa |
| `moduleResetEnabled` | booleano | Ambas | Habilitar redefinição de progresso de módulo para esta conta |
| `modulesMandatory` | booleano | Ambas | módulos obrigatórios para uma certificação |
| `multienrollmentEnabled` | booleano | Ambas | Se várias inscrições estiverem habilitadas para a conta |
| `prequisiteConstraints` | matriz | Ambas | \[imposta] Matriz de objetos prerequisiteConstraints: se os pré-requisitos são opcionais ou obrigatórios. O nome do campo da API é grafado como prequisiteConstraints |
| `price` | número | Ambas | Preço dos objetos de aprendizado |
| `products` | matriz | Ambas | \[PRETERIDO] \[imposto] Matriz de recomendaçãoObjetos de produto: produtos de recomendação para o OA |
| `rating` | objeto | Ambas | objeto de classificação: classificação de um objeto de aprendizado |
| `recurred` | booleano | Ambas | Se uma certificação foi recorrente |
| `recurringMonths` | número inteiro | Ambas | Meses recorrentes de uma certificação |
| `recurVersion` | número inteiro | Ambas | Versão recorrente de uma certificação |
| `retireOn` | cadeia de caracteres | Ambas | Data em que o objeto de aprendizado foi desativado. A data está no formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `roles` | matriz | Ambas | \[DEPRECATED] \[enforced] Matriz de objetos recommendationRole: funções de recomendação para o OA |
| `rootCertificationId` | cadeia de caracteres | Ambas | Esta é a ID da certificação raiz da cadeia. Este atributo só se aplica ao loType de Certificação |
| `sections` | matriz | Ambas | \[obrigatório] Matriz de objetos de seções: seções em um Programa de aprendizado |
| `showAggregatedResources` | booleano | Ambas | Mostrar recursos constituintes do curso agregados no nível do Programa de aprendizado |
| `state` | cadeia de caracteres | Ambas | Estado atual do objeto de aprendizado. Os valores possíveis são Publicado e Expirado |
| `tags` | matriz | Ambas | Tags associadas a um objeto de aprendizado |
| `unenrollmentAllowed` | booleano | Ambas | Se o aluno tem permissão para cancelar a inscrição |
| `uniqueId` | cadeia de caracteres | Ambas | ID exclusiva atribuída a um learningObject por autor/administrador |
| `whoShouldTake` | matriz | Ambas | Descrição de quem o OA é aplicável. No momento, isso está limitado apenas ao curso |

### Relações do objeto de aprendizado

| Relacionamento | Função | Destino / significado publicado |
| --- | --- | --- |
| `alternateCompletions` | Aluno | learningObject: LOs pelos quais este LO foi concluído de forma alternativa. Retorna somente o último OA. |
| `authors` | Ambas | usuário: autores do objeto de aprendizado |
| `enrollment` | Aluno | learningObjectInstanceEnrollment: ID de inscrição principal desse objeto de aprendizado para o usuário. |
| `instances` | Ambas | \[imposto] learningObjectInstance: instâncias associadas a um objeto de aprendizado |
| `prerequisiteLOs` | Ambas | \[imposto] learningObject: pré-requisitos de um objeto de aprendizado |
| `recommendationProducts` | Ambas | recommendationProduto: produtos de recomendação para o LO |
| `recommendationRoles` | Ambas | recommendationRole: funções de recomendação para o OA |
| `skills` | Ambas | learningObjectSkill: habilidades associadas a um objeto de aprendizado. Para um programa de aprendizado ou certificação, ele oferece todas as habilidades sub-LO. |
| `subLOs` | Ambas | \[imposto] learningObject: objetos de aprendizado secundários contidos neste objeto de aprendizado. |
| `supplementaryLOs` | Ambas | \[imposto] learningObject: conteúdo de ajuda de tarefa suplementar para um objeto de aprendizado |
| `supplementaryResources` | Ambas | recurso \[imposto]: conteúdo suplementar para um objeto de aprendizado |

**Observações de interpretação importantes:**

- Não há **nenhum atributo de nome simples em learningObject**. Leia localizedMetadata\[].name. Selecione o local desejado e, em seguida, o fallback de um aplicativo/conta; não considere que a posição zero da matriz sempre corresponda ao idioma do aluno.
- `catalogLabels` descreve rótulos, enquanto `catalogs` descreve informações de associação de catálogo. Nenhum dos motivos é para adicionar `include=catalogs`. Recupere definições de catálogo por meio do ponto de extremidade do catálogo compatível quando precisar de seus detalhes.
- a duração é em segundos e está descrita atualmente como a duração combinada do módulo em ritmo individualizado. Não há garantia de duração do relógio de parede para aprendizado em sala de aula/combinado. creditDuration tem uma unidade de nomenclatura definida pela conta; não a rotule como segundos sem verificar essa configuração.
- a inscrição é o relacionamento de inscrição principal do aluno, não uma lista de toda a organização e não um histórico completo de inscrições em várias instâncias. Para workflows de várias inscrições, consulte as APIs de instância/inscrição separadas.
- isExternal em um LO preocupa-se com a natureza externa do LO; não é a classificação de usuário interna/externa do aluno.
- A ortografia da API **prequisiteConstraints** é o nome do campo publicado. Mantenha-o exatamente como publicado e não renomeie-o como prerequisiteConstraints no seu próprio código.
- A referência marca vários atributos/relações **\[impostos]**. Um campo imposto é deixado de fora da resposta, a menos que você o solicite com o parâmetro de consulta `enforcedFields`, por exemplo `enforcedFields[learningObject]=catalogLabels` (uma lista separada por vírgulas de nomes de campos para um tipo de recurso). Alguns campos marcados ainda são retornados sem serem solicitados, portanto, trate-os como opcionais. Não inferir que cada relação referenciada sempre tem um objeto completo incluído ou que cada matriz está preenchida. Analisar defensivamente.
- produtos e funções são marcados como obsoletos na referência. Prefira os relacionamentos recommendationProducts e recommendationRoles para novas integrações.
- Os campos do Gradebook descrevem a configuração do curso. Um campo visível gradebookEnabled não é um relatório de nível do aluno; a exibição do aluno também depende das configurações de visibilidade do curso e da conta.
- extensionOverrides e URLs relacionados à inicialização são dependentes de recursos. Não execute texto/HTML arbitrário retornado como código ou trate um URL de inicialização armazenado como um URL público perpétuo.

### Recursos de suporte usados pelos exemplos

| Recurso | Principais atributos/relacionamentos | Por que isso importa |
| --- | --- | --- |
| learningObjectInstance | startDate, enrollmentDeadline, completedDeadline, unenrollmentDeadline, seatLimit, state, timeZoneCode, locale, localizedMetadata; badge, learningObject, loResources, subLoInstances | Uma definição de curso não contém todos os detalhes acionáveis de sessão/instância |
| learningObjectSkill | créditos, learningObjectId, tipo; skillLevel | Vínculo entre um OA e seu nível de habilidade creditado |
| skillLevel | nome, nível, maxCredits; habilidade, medalha | Permite que você resolva nomes/níveis de habilidade e medalhas de habilidade configuradas |
| habilidade | Definição de habilidade alcançada através de skills.skillLevel.skill | A filtragem de habilidade usa valores configurados, não palavras-chave de título de curso inferidas |
| usuário | O usuário do autor acessou através dos autores | Os nomes de autores e registros de usuários não precisam ser idênticos a todas as representações de autores legadas/externas |
| learningObjectInstanceEnrollment | Inscrição do aluno/representação de progresso | Separe o recurso do OA; publicado somente no contexto de relação do OA do aluno aqui |
| medalha | Definição de medalha configurada alcançada por meio de uma instância ou nível de habilidade | A configuração não é prova de que o aluno atual a ganhou |
| catalogLabel | nome, descrição, obrigatório, valores, catalogLabelValueIds | As definições/valores de rótulos são diferentes da associação ao catálogo |

## Ponto de extremidade 1: GET /catalogs

**Finalidade:** liste definições de catálogo. **Funções:** aluno:read e administrador:read. **Retorna:** matriz de dados de recursos de catálogo. **incluir:** não publicado. **Corpo da solicitação:** nenhum.

### Parâmetros

| Parâmetro | Tipo | Obrigatório/padrão | Função | Significado/valores permitidos |
| --- | --- | --- | --- | --- |
| `page[offset]` | número inteiro | Opcional; `0` | Ambas | Índice inicial dos registros a serem exibidos na página |
| `page[limit]` | número inteiro | Opcional; `10` | Ambas | Número máximo de registros a serem exibidos por página. A referência de API indica um máximo de 10; páginas maiores (até 100) podem ser aceitas quando `include` não for usado |
| `sort` | cadeia de caracteres | Opcional; `"name"` | Ambas | Tipo de classificação a ser aplicada aos resultados. Permitido: `name`, `-name`, `dateCreated`, `-dateCreated`, `dateUpdated`, `-dateUpdated` |
| `ids` | matriz | Opcional | Ambas | IDs de catálogos para os quais os dados estão sendo solicitados. Máximo de 10 IDs |

A descrição de classificação genérica menciona pontuações de recomendação, mas a classificação do catálogo está restrita aos valores reais permitidos no catálogo acima. Não envie -recommendationScore aqui.

### Aluno versus administrador

As solicitações do aluno são cruzadas com catálogos visíveis para esse aluno; as IDs não ignoram essa verificação. As solicitações administrativas usam o contexto administrativo e podem ser diferentes dos resultados do aluno. Não descreva este ponto de extremidade como uma lista de catálogos irrestrita em toda a conta para cada token. O estado Desativado de um catálogo ou os sinalizadores de apresentação não devem ser confundidos com o resultado de permissão de um aluno.

### Resolver um erro de solicitação

1. Verifique o status/mensagem da resposta e siga as etapas correspondentes em [Solucionar erros](#troubleshoot-errors). Confirme as permissões de ponto de extremidade e o exemplo de solicitação antes de tentar novamente.
2. Peça ao administrador para confirmar o status do catálogo, o conteúdo e o compartilhamento interno do grupo do aluno.
3. Peça ao autor para verificar a publicação somente quando o problema disser respeito ao conteúdo dentro do catálogo.

### Exemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/catalogs?page[offset]=0&page[limit]=10&sort=name
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/catalogs?ids=123,124&sort=-dateUpdated
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Resposta ilustrativa

```json
{
  "data": [
    {
      "id": "123",
      "type": "catalog",
      "attributes": {
        "name": "Engineering Learning",
        "description": "Engineering courses and paths",
        "state": "Enabled",
        "isDefault": false,
        "isListable": true,
        "isInternallySearchable": true,
        "dateCreated": "2026-10-01T10:00:00.000Z",
        "dateUpdated": "2026-11-10T09:00:00.000Z"
      }
    }
  ]
}
```

Essa resposta abreviada omite campos opcionais e metadados de paginação. Um aluno sem catálogos visíveis correspondentes pode receber uma lista vazia bem-sucedida. Os filtros de lote podem retornar menos registros do que o solicitado; compare as IDs retornadas com as IDs solicitadas, em vez de assumir correspondência posicional.

### Solicitações e advertências inválidas

Use uma classificação compatível, valores de página não negativos e não mais do que 10 IDs. Um valor `sort` fora da lista de permissões retorna `FIELD_TYPE_INCORRECT`. Comece com `page[limit]=10`, especialmente ao adicionar `include`. Siga as instruções de paginação do ponto final para recuperar resultados adicionais.

## Ponto de extremidade 2: recupera metadados de um catálogo.

**GET /catalogs/{id}**

**Finalidade:** recuperar metadados para um catálogo. **Funções:** aluno:read e administrador:read. **Retorna:** um recurso de catálogo em dados. **include/pagination/sort/body:** não publicado para esta operação.

| Parâmetro | Localização | Tipo | Obrigatório | Significado |
| --- | --- | --- | --- | --- |
| id de catálogo padrão | Caminho | String | Sim | ID do catálogo obtida da API |

Os tokens do aluno e do administrador podem recuperar detalhes do catálogo. O acesso do aluno segue as regras de compartilhamento do catálogo. Saber uma ID de catálogo não concede acesso a esse catálogo.

```http
GET https://learningmanager.adobe.com/primeapi/v2/catalogs/123
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

A solicitação admin usa o mesmo caminho e um token admin:read. Sucesso retorna o mesmo modelo de catálogo, mas o contexto de acesso pode diferir.

**Advertência de erro:** não promete um 404 uniforme para um catálogo desconhecido ou inacessível. Para um aluno, um catálogo invisível ou desconhecido retorna HTTP 400 com um erro genérico, como `ERROR_INTERNAL` ou `ERROR_OTHER`. A condição não é temporária, portanto corrija a ID ou o compartilhamento do catálogo em vez de tentar novamente a mesma solicitação. Uma solicitação normal de detalhes do administrador para um catálogo ausente retorna HTTP 400 `OBJECT_DOESNT_EXIST` com título `Object doesn't exist`. Uma falha de visibilidade do aluno usa HTTP 400 `ERROR_INTERNAL` com o título `An internal error occurred`; essas são condições diferentes. Lidar com falhas não autorizadas (401), mal formadas, inacessíveis/ausentes e genéricas de forma distinta quando a resposta fornecer informações suficientes. Preferir a descoberta por meio da lista /catalogs do aluno em vez de IDs de sondagem.

Para listar o conteúdo pertencente a esse catálogo, use /learningObjects com filter.catalogIds; essa chamada detalhada não incorpora todos os OAs.

### Resolver um erro de solicitação

1. Verifique o status/mensagem da resposta e siga as etapas correspondentes em [Solucionar erros](#troubleshoot-errors). Confirme as permissões de ponto de extremidade e o exemplo de solicitação antes de tentar novamente.
2. Peça ao administrador para confirmar o catálogo e seu público-alvo.
3. Use uma ID retornada pela lista de catálogos dessa função; não amplie o compartilhamento para corrigir uma ID adivinhada.

## Ponto de extremidade 3: GET /learningObjects

**Finalidade:** objetos de aprendizado de lista/consulta. **Funções:** aluno:read e administrador:read, com filtros e resultados materialmente diferentes. **Retorna:** matriz de dados de recursos learningObject, recursos incluídos opcionais e paginação/meta onde fornecidos. **Tipo de objeto de aprendizado padrão:** somente curso. **Corpo:** nenhum.

### Matriz de parâmetro de consulta publicada completa

| Parâmetro | Tipo | Obrigatório/padrão | Função | Significado/valores permitidos |
| --- | --- | --- | --- | --- |
| `include` | cadeia de caracteres | Opcional | Ambas | Recursos adicionais relacionados a serem retornados com cada objeto de aprendizado (consulte [Usar include para recuperar informações relacionadas](#use-include-to-retrieve-related-information)) |
| `page[cursor]` | cadeia de caracteres | Opcional | Ambas | Cursor retornado pela página anterior, usado para continuar a mesma solicitação |
| `page[limit]` | número inteiro | Opcional; `10` | Ambas | Número máximo de registros a serem exibidos por página. A referência de API indica um máximo de 10; páginas maiores (até 100) podem ser aceitas quando `include` não for usado |
| `filter.loTypes` | matriz | Opcional; `"course"` | Ambas | Filtre com base no tipo de objeto de aprendizado. Permitido: `course`, `learningProgram`, `jobAid`, `certification` |
| `filter.catalogIds` | matriz | Opcional | Ambas | IDs de catálogo para filtrar o resultado |
| `filter.learnerState` | matriz | Opcional | Aluno | Filtrar com base no estado do aluno. Permitido: `enrolled`, `completed`, `started`, `notenrolled` |
| `filter.bookmarks` | booleano | Opcional | Ambas | Se deve ser filtrado com base em marcadores. Nenhum outro filtro ou campo é aplicável quando você escolhe isso, exceto `page[limit]`, `page[cursor]` e `include` |
| `sort` | cadeia de caracteres | Opcional; `"name"` | Ambas | Tipo de classificação a ser aplicada aos resultados. Aluno: `name`, `date`, `dateCreated`, `dateEnrolled`, `-name`, `-date`, `dueDate`, `-dateCreated`, `-dateEnrolled`, `effectiveness`, `rating`, `-rating`, `-recommendationScore`; Administrador: `name`, `date`, `-name`, `-date`, `dueDate`, `effectiveness`, `rating`, `-rating` |
| `filter.cityName` | matriz | Opcional | Aluno | Nome exato da cidade para filtrar os resultados |
| `filter.lo.locationId` | matriz | Opcional | Aluno | Filtrar OAs por ID de local (localidade padrão da conta). Aceita um ou mais valores de caminho hierárquico: somente país, país\|estado ou país\|estado\|cidade. As IDs são retornadas por /data/filters?type=structureLocations. |
| `filter.announcedGroups` | matriz | Opcional | Aluno | IDs do grupo de anúncios para filtrar resultados |
| `filter.skillName` | matriz | Opcional | Aluno | Nome exato da habilidade para filtrar resultados |
| `filter.skill.level` | matriz | Opcional | Aluno | Níveis de habilidade exatos para filtrar os resultados |
| `filter.tagName` | matriz | Opcional | Aluno | Nome exato da tag para filtrar resultados |
| `language` | matriz | Opcional | Aluno | Idiomas a serem considerados, por exemplo, en, fr, ja |
| `ids` | matriz | Opcional | Ambas | IDs de objetos de aprendizado para os quais os dados estão sendo solicitados. `page[limit]` e `page[offset]` não são respeitados quando este campo é fornecido. Máximo de 10 IDs |
| `filter.duration.range` | matriz | Opcional | Aluno | Intervalos de duração separados por vírgula, por exemplo `filter.duration.range=0-200,300-1200` |
| `filter.priceRange` | matriz | Opcional | Aluno | Intervalos de preços separados por vírgula, por exemplo `filter.priceRange=0-200,300-1200` |
| `filter.price` | cadeia de caracteres | Opcional | Aluno | Defina `filter.price=paid` para obter apenas objetos de aprendizado pagos ou `filter.price=free` para obter objetos de aprendizado gratuitos. Permitido: `free`, `paid` |
| `filter.loFormat` | matriz | Opcional | Aluno | Um ou mais tipos de entrega a serem aplicados como filtro. Permitido: `Activity`, `Blended`, `Classroom`, `Self Paced`, `Virtual Classroom` |
| `filter.jobAidType` | cadeia de caracteres | Opcional | Aluno | Filtrar objetos de aprendizado por tipo de ajuda de tarefa (aplicável somente ao filtrar ajudas de tarefa). Permitido: `AI_COACH` |
| `filter.ignoreHigherOrderLOEnrollment` | booleano | Opcional | Aluno | Defina `filter.ignoreHigherOrderLOEnrollment=true` para listar cursos que fazem parte de um OA de ordem superior no qual o aluno está inscrito. O padrão é falso: os cursos que fazem parte de um OA de ordem superior no qual o aluno não está inscrito não são listados |
| `filter.ignoreEnhancedLP` | booleano | Opcional; `true` | Ambas | Defina `filter.ignoreEnhancedLP=false` para listar programas de aprendizado aprimorados; o padrão é true |
| `sortLanguage` | matriz | Opcional | Ambas | A ordem na qual os resultados da pesquisa devem ser classificados por idioma. Usado com parâmetros de classificação como nome. Podem ser passados no máximo 4 valores |
| `filter.creationDate.range` | matriz | Opcional | Ambas | Filtro de intervalo de tempo CreationDate. Somente um intervalo de tempo pode ser passado, como uma matriz [startTime, endTime]; as horas de início e de término devem estar no formato ISO 8601 |
| `filter.excludeAdaptiveLps` | booleano | Opcional | Ambas | Excluir programas de aprendizado adaptáveis dos resultados de pesquisa |
| `filter.alternateCompleteLo.mode` | cadeia de caracteres | Opcional | Ambas | Filtre objetos de aprendizado com base no status de conclusão alternativo. Permitido: `union` (incluir LOs completos alternativos ao lado dos resultados normais), `intersection` (retornar apenas LOs completos alternativos) |
| `filter.alternateCompleteLo.exclude` | cadeia de caracteres | Opcional | Ambas | Exclua os estados do aluno dos resultados de conclusão alternativos. Aplicável somente quando `filter.alternateCompleteLo.mode` está definido. Permitido: `completed` |

Os valores de consulta de matriz normalmente são separados por vírgula. Use um codificador de URL; não envie um literal de matriz JSON em ids. A consulta POST usa matrizes JSON reais.

### Escolher uma ordem de classificação

| Ordenar | Aluno | Administrador |
| --- | --- | --- |
| name / -name | Com suporte; o comportamento de nome localizado pode usar sortLanguage | Publicado/suportado; não assuma o comportamento da classificação de idioma do aluno |
| data / -data | Aliases de classificação por data de publicação | Classifica pela data da última atualização; não substitua o token de classificação dateUpdated literal, que não está nos valores permitidos da lista de OA |
| dateCreated / -dateCreated | Publicado; rejeitado quando jobAid está incluído em loTypes | Não está nos valores permitidos para classificação administrativa |
| dueDate | Requer um subconjunto explícito learnerState de inscrito/iniciado/concluído | Aparece na referência da API, mas não é compatível com administradores; a resposta relata SORT\_FIELD\_NOT\_SUPPORTED em seus metadados, portanto não é uma ordem de data de vencimento de administrador utilizável |
| dateEnroll / -dateEnroll | Requer um subconjunto explícito learnerState de inscrito/iniciado/concluído | Não está nos valores permitidos para classificação administrativa |
| eficácia | Publicado | Publicado |
| classificação / -classificação | Publicado | Publicado |
| -recommendationScore | Somente aluno; recursos/dados de recomendação relevantes necessários | Não publicado |

Não adicione um sinal de menos a cada classificação por convenção: **-dueDate** e **-effectiveness** não estão listados. Para classificações de dueDate ou enrollment-date, a omissão de learnerState não é suficiente; o conjunto de estados implícitos inclui não inscrito e pode acionar INCORRECT\_FIELD\_VALUE. Use filter.learnerState=inscrito,iniciado,concluído. Um valor de classificação fora da lista permitida retorna FIELD\_TYPE\_INCORRECT.

### Advertências de filtragem específicas da função

- A pesquisa do aluno respeita a visibilidade do aluno. Ele não expõe todo o conteúdo da conta apenas porque filter.catalogIds ou ids é fornecido.
- Os filtros orientados ao aluno são **ignorados, não rejeitados**, em solicitações de lista de objetos de aprendizado do administrador. Para um token de administrador, `filter.tagName`, `filter.skillName`, `filter.learnerState`, `filter.cityName`, `filter.priceRange`, `filter.duration.range`, `filter.loFormat` e `language` não restringem o resultado, portanto, uma exportação que depende deles volta sem filtro com HTTP 200. Somente os parâmetros do administrador na tabela de funções, como `filter.loTypes`, `filter.catalogIds`, `ids`, `sort` e paginação, têm efeito. Aplique os outros filtros aos registros retornados em seu aplicativo. Alguns valores inválidos ainda são rejeitados com HTTP 400, mesmo que o filtro não tenha efeito: um `filter.learnerState`, `filter.loFormat` ou `filter.price` inválidos (título `Field Type incorrect`) e um `filter.duration.range` malformado (mensagem “Intervalo inválido”). Um valor `filter.tagName`, `filter.skillName`, `filter.cityName`, `filter.priceRange` ou `language` malformado é aceito e ignorado.
- **Importante:** não confie em `sortLanguage`, `filter.creationDate.range`, `filter.excludeAdaptiveLps` ou `filter.alternateCompleteLo.mode` / `filter.alternateCompleteLo.exclude` para restringir os resultados da lista de objetos de aprendizado do administrador. Use os filtros de administrador compatíveis ou filtre os resultados autorizados em seu aplicativo. Remova essas opções das solicitações do administrador quando não forem necessárias, pois valores inválidos (por exemplo, um `filter.creationDate.range` malformado ou mais de quatro valores `sortLanguage`) ainda são rejeitados com HTTP 400, mesmo que a opção não tenha efeito.
- O default filter.ignoreEnhancedLP é true e se aplica a ambas as funções. Para solicitar programas de aprendizado aprimorados, envie filter.loTypes=learningProgram e filter.ignoreEnhancedLP=false. Isso ainda não substitui as permissões da conta ou a disponibilidade do recurso.
- filter.ignoreHigherOrderLOEnrollment é um controle de pesquisa do aluno para cursos constituintes. Se os cursos incorporados em um programa de aprendizado pai ou OA de certificação estiverem ausentes, inspecione a situação de inscrição pai e essa configuração; não a trate como uma permissão de acesso.
- filter.bookmarks=true seleciona um caminho de indicador pessoal separado e não está limitado a uma função. Não o combine com outros filtros. A API rejeita combinações com catálogo, learnerState, habilidades, marcas, idioma, IDs, duração, preço, tipo de entrega, Programa de aprendizado pai ou inscrição de certificação e filtros de exclusão adaptável (`INCORRECT_FIELD_VALUE`). Outros parâmetros, como `filter.loTypes`, `sort` e `filter.ignoreEnhancedLP`, são silenciosamente ignorados em vez de rejeitados. O cursor neste caminho é um número e uma página pode ser curta ou vazia, portanto, continue até que nenhum cursor seja retornado. O texto page\_offset da descrição pública é genérico; essa operação publica page\[cursor].
- ids seleciona um caminho de pesquisa direta. Não é uma maneira de solicitar uma interseção de pesquisa filtrada; vários filtros de pesquisa/caminhos de classificação são ignorados. Obtenha no máximo 10 IDs conhecidas e verifique os IDs e erros retornados. Não assuma que a ordem de resposta seja igual à ordem de entrada. Para um aluno, as IDs desconhecidas ou malformadas são silenciosamente deixadas de fora do resultado em vez de relatadas. Para um administrador, as IDs não são verificadas em relação à visibilidade do aluno e nenhum cursor é retornado.
- Não há nenhum parâmetro q/query de texto livre nesta operação. Use a API de pesquisa documentada separadamente quando precisar de pesquisa de texto completo; os filtros POST /learningObjects/query pelos campos documentados não são uma pesquisa de texto livre.

### Sintaxe e dependências do filtro

| Filtrar família | Interpretação correta | Erro comum |
| --- | --- | --- |
| filter.loTypes | curso, learningProgram, certificação, jobAid; curso padrão | Supondo que todos os quatro sejam retornados por padrão ou usando learningPath |
| filter.learnerState | inscrito, iniciado, concluído, não inscrito | Usar texto de interface, como Em andamento ou Não inscrito |
| filter.duration.range | Matriz/lista de intervalos numéricos; por exemplo, 0-200,300-1200; a duração do objeto de aprendizado é descrita em segundos. Um limite negativo se torna 0 e os limites revertidos são trocados; um valor não numérico retorna BAD\_REQUEST “Intervalo inválido” | Passar carimbos de data/hora ou tratar o comprimento do relógio de parede da sessão ao vivo como idêntico à duração em ritmo individualizado |
| filter.priceRange | Ortografia de parâmetro exata; intervalos numéricos | Usando o formulário com ortografia incorreta filter.price.range |
| filter.price | gratuito ou pago | Tratar um item pago visível como adquirido ou automaticamente inscrevível |
| filter.loFormat | Atividade, Mesclado, Sala de aula, Ritmo individualizado, Sala de aula virtual | Presumindo que os valores de loFormat de saída sejam os valores de entrada permitidos publicados |
| filter.skillName / filter.tagName | Nomes configurados exatos | IDs de habilidade de aprovação onde os nomes são solicitados |
| filter.skill.level | Valores de nível configurados | Assumir que um número de nível, por si só, identifica um nível de habilidade global |
| filter.cityName | Valores válidos de cidade da conta | Inventando uma cidade; valores desconhecidos são rejeitados |
| filter.lo.locationId | Valores de hierarquia de localidade padrão da conta: país, país, estado, país, estado e cidade | Transmitindo um nome de sala de aula ou inventando uma ID de local numérico; descubra valores por meio de /data/filters?type=StructuredLocations |
| filter.announcegroups | IDs do grupo de anúncios disponíveis para este aluno | Tratando-o como um filtro sobre qualquer grupo de usuários de conta arbitrária |
| idioma | Idiomas considerados pela pesquisa do aluno, como en, fr | Presumindo que converta metadados ou altere a autorização |
| sortLanguage | Preferência de ordenação de idioma, no máximo 4; exemplo fr-FR. Um valor sem suporte foi rejeitado | Confundir isso com cadeias de caracteres de localidade localizedMetadata, como fr\_FR, ou assumir que isso cria traduções |
| filter.creationDate.range | Exatamente dois carimbos de data e hora ISO 8601 em um intervalo | Mais de dois valores, carimbos de data/hora inválidos, limites invertidos ou como um filtro modificado desde |
| filter.jobAidType | AI\_COACH; significativo para consultas de ajuda de tarefa | Esperando que as consultas do curso se transformem em ajudas de tarefa de treinador de IA |
| filter.alternateCompleteLo.mode | união ou interseção de resultados de conclusão alternativa com resultados normais | Tratando isso como uma alteração de conclusão |
| filter.alternateCompleteLo.exclude | Apenas concluído é publicado; o modo também deve ser definido | Fornecimento de excluir sem modo |

Use limites de intervalo não negativos e bem formados e valide-os localmente. Alguns valores malformados são rejeitados, enquanto alguns valores de filtro podem ser normalizados ou não aplicados dependendo da função/caminho. O HTTP 200 sozinho não prova que um filtro com erro ortográfico/sem suporte restringiu os dados conforme pretendido.

### Exemplos do aluno

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.catalogIds=123&filter.loTypes=course,learningProgram,certification,jobAid&filter.ignoreEnhancedLP=false&page[limit]=10&include=instances,skills.skillLevel.skill&sort=name
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course&filter.learnerState=enrolled,started,completed&sort=dueDate&page[limit]=10
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.bookmarks=true&page[limit]=10&include=instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Para ler a inscrição pessoal de um aluno em um curso listado, use `include=enrollment` na solicitação de detalhes do objeto de aprendizado (Ponto de extremidade 4).

### Exemplos de administradores

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.catalogIds=123&filter.loTypes=course,learningProgram,certification,jobAid&filter.ignoreEnhancedLP=false&sort=-date&page[limit]=10
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?ids=course:77341,learningProgram:9102&include=instances
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Uma solicitação de administrador não é uma auditoria de disponibilidade específica do aluno e não retorna o relacionamento de inscrição somente do aluno. Use o contexto do aluno relevante ou uma operação de inscrição/relatório administrativo documentada separadamente para essa pergunta.

### Resposta e resultados vazios

Cada elemento da lista usa a estrutura do LO na Seção 5. Os recursos incluídos são unidos por tipo e ID. Os resultados do aluno podem incluir uma contagem; não assuma que cada lista administrativa inclua uma contagem idêntica ou que ela seja sempre igual a data.length. Uma página vazia bem-sucedida pode significar que não há conteúdo acessível correspondente, e não um token incorreto.

### Falhas típicas

Valores permitidos incorretos, IDs inválidas, muitas IDs, paginação inválida/negativa, erros de inclusão, caminhos loResources obsoletos/inacessíveis, filtros de cidade/anúncio inválidos, marcadores incompatíveis, mais de quatro idiomas de classificação, intervalos de datas inválidos, classificação de data de conclusão/inscrição sem um learnerState apropriado e classificação de data de criação de auxílio de tarefa sem suporte. Consulte a tabela de erros e os exemplos de solicitação incorreta na Seção 14.

### Resolver um erro de solicitação

1. Verifique o status/mensagem da resposta e siga as etapas correspondentes em [Solucionar erros](#troubleshoot-errors). Confirme as permissões de ponto de extremidade e o exemplo de solicitação antes de tentar novamente.
2. Peça ao administrador para marcar Catálogos > Conteúdo e compartilhamento.
3. Peça ao autor para confirmar a publicação, a disponibilidade da instância, as tags/habilidades e as entradas de idioma solicitadas.

## Ponto de extremidade 4: obtenha uma definição de OA e recursos relacionados selecionados

**GET /learningObjects/{id}**

**Finalidade:** uma definição de objeto de aprendizado e recursos relacionados selecionados. **Funções:** aluno:read e administrador:read. Este guia aborda essas duas permissões. Outros escopos de função que aparecem na definição da API não são abordados aqui e não significam que essas funções podem chamar as outras seis operações.

| Parâmetro | Localização | Obrigatório | Significado |
| --- | --- | --- | --- |
| id de catálogo padrão | Caminho | Sim | ID de OA público, por exemplo, curso:77341 |
| incluir | Consulta | Não | Caminhos de relacionamento válidos do OA para a função efetiva |

Não há filtros de lista, classificação ou paginação publicados para esta operação. Uma leitura de detalhes não pode ser convertida em uma leitura de administrador específica do aluno adicionando userId.

### Exemplo de aluno

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341?include=instances,instances.badge,skills.skillLevel.skill,enrollment,prerequisiteLOs
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Exemplo de administrador

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341?include=instances,instances.badge,skills.skillLevel.skill,prerequisiteLOs
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

O acesso do aluno é verificado para visibilidade. Um LO invisível pode ser reportado como OBJECT\_DOESNT\_EXIST em vez de expor se um registro oculto existe. As leituras do administrador ainda operam na conta autorizada, não entre contas, e não obtêm campos somente do aluno simplesmente por meio da inclusão deles.

Use esta operação para carregar uma página de detalhes selecionada após a lista, em vez de emitir uma chamada de detalhes para cada cartão de lista. Para inspecionar medalhas configuradas, siga instance.badge; para inspecionar medalhas **obtidas**, use os endpoints userBadge, que estão fora desta família.

### Falhas típicas

Um ID numérico simples, prefixo/caixa incorreto, ID do objeto de aprendizado malformado, caminho de inclusão inválido, inclusão muito profunda, conta/região incorreta, LO desconhecido ou inacessível e função/escopo insuficiente. Erros de LO ausentes/invisíveis geralmente usam HTTP 400 com OBJECT\_DOESNT\_EXIST, não um estilo REST 404. Consulte a Seção 14 para obter a ressalva real da estrutura de resposta a erros.

### Resolver um erro de solicitação

1. Verifique o status/mensagem da resposta e siga as etapas correspondentes em [Solucionar erros](#troubleshoot-errors). Confirme as permissões de ponto de extremidade e o exemplo de solicitação antes de tentar novamente.
2. Peça ao administrador para confirmar o acesso do aluno ao catálogo/conteúdo pretendido.
3. Peça ao autor para verificar a publicação, o ciclo de vida e o curso ou instância do programa de aprendizado selecionada.

## Ponto de extremidade 5: recuperar objetos de aprendizado relacionados do aluno autenticado

**GET /learningObjects/{id}/relatedLOs**

**Finalidade:** recuperar objetos de aprendizado relacionados para o aluno autenticado. **Escopo:** aluno:read somente. Não há suporte para **Admin:** na referência à API Swagger. **Retorna:** lista de OAs, recursos opcionalmente incluídos e meta.count.

### Parâmetros

| Parâmetro | Tipo | Obrigatório/padrão | Função | Significado/valores permitidos |
| --- | --- | --- | --- | --- |
| `include` | cadeia de caracteres | Opcional | Aluno | Recursos adicionais relacionados a serem retornados com cada objeto de aprendizado |
| `limit` | número inteiro | Opcional; `5` | Aluno | Limite superior do número de OAs relacionados que serão retornados |
| `id` | cadeia de caracteres | Obrigatório | Aluno | A ID do objeto de aprendizado para o qual os dados estão sendo solicitados, sujeita às permissões do aluno |
| `type` | cadeia de caracteres | Opcional; `"recommendations"` | Aluno | O tipo de LOs relacionados a serem buscados. `recommendations` retorna os LOs recomendados, enquanto `learningPrograms` retorna os Programas de Aprendizado relacionados. Permitido: `recommendations`, `learningPrograms`, `sourceAlternateLOs` |

### Modos de relacionamento

| type | Significado | Dependências / advertências |
| --- | --- | --- |
| recomendações | Objetos de aprendizado relacionados recomendados; padrão | Os dados de recomendação devem existir. Os candidatos são objetos de aprendizado que o aluno pode ver e que estão abertos para inscrição; os cursos já contidos em um programa de aprendizado ou certificação de origem e os programas de aprendizado incorporados em outro são removidos |
| learningPrograms | Programas de aprendizado relacionados | Depende das relações realmente configuradas e da visibilidade do aluno; não é um sinônimo de conteúdo recomendado |
| sourceAlternateLOs | LOs alternativos de origem visíveis que podem concluir o LO de destino | Somente as metas do curso e do programa de aprendizado são aceitas. A configuração de conclusão alternativa deve existir. No máximo 50 alternativas visíveis são consideradas |

### Resolver um erro de solicitação

1. Verifique o status/mensagem da resposta e siga as etapas correspondentes em [Solucionar erros](#troubleshoot-errors). Confirme as permissões de ponto de extremidade e o exemplo de solicitação antes de tentar novamente.
2. Peça ao administrador para confirmar a visibilidade do aluno e o recurso de recomendação relevante.
3. Peça ao autor para verificar os itens publicados, as atribuições de habilidades/etiquetas e o Programa de aprendizado aplicável ou a configuração de conclusão alternativa.

### Exemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/relatedLOs?type=recommendations&limit=5&include=instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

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

### Contagens, limites e resultados vazios

- **limite**, não página\[limite], controla o resultado N superior. O padrão é 5.
- A API limita as recomendações e os programas de aprendizado a 10, mesmo se um limite maior for solicitado. Não há sequência de solicitação de cursor/deslocamento publicada para esta operação.
- sourceAlternateLOs considera no máximo 50 alternativas visíveis e não é regido pelo mesmo limite incondicional de 10 resultados. Nenhum máximo portátil maior é estabelecido por este guia; use um pequeno limite positivo e confirme a implantação de destino se uma lista alternativa maior for necessária.
- meta.count é calculado antes que o resultado seja cortado no limite; ele pode exceder data.length. Para alternativas de origem, não é prova de uma contagem exaustiva de toda a conta.
- Nenhum candidato relacionado ou nenhum candidato visível pode produzir uma lista vazia bem-sucedida com a contagem 0. Isso não é por si só uma falha de autenticação. `limit=0` retorna uma lista de dados vazia enquanto `meta.count` ainda relata o número de candidatos.
- Os itens retornados ainda exigem suas próprias verificações de instância/inscrição. Uma recomendação não é uma inscrição, um pré-requisito concluído ou um direito de compra.
- Os LOs alternativos de origem não são a mesma coisa que **alternateCompletions**, que descreve a relação real de conclusão alternativa de um aluno em um LO.

### Solicitações incorretas

IDs de LO malformados, valores de tipo desconhecido, uma ID de origem inválida, caminhos de inclusão inválidos e um destino de certification/jobAid sem suporte com type=sourceAlternateLOs podem falhar. O erro de destino alternativo usa BAD\_REQUEST e explica que as alternativas têm suporte apenas para cursos e programas de aprendizado. Um ID de LO de origem desconhecida retorna HTTP 400 “LoId inválido” para type=recommendation. Use limites inteiros positivos; um limite negativo retorna um HTTP 400 genérico quando há candidatos e não é uma maneira suportada de solicitar todos os resultados. Um token de administrador não é aceito apenas porque seu proprietário também tem uma função de aluno na interface.

## Ponto de extremidade 6: GET /learningObjects/isMemberOfVisibleCatalogs

**Finalidade:** para um lote de **IDs de curso** públicas, informe se cada curso é membro de um catálogo visível para o aluno autenticado, diretamente em um catálogo habilitado compartilhado ou pelo catálogo padrão da conta.

**Escopo:** aluno:read somente. Não há suporte para **Administrador:**. **Isto é somente uma associação, não uma verificação completa de inscrição ou permissão de OA.**

| Parâmetro | Localização | Tipo | Obrigatório | Regras |
| --- | --- | --- | --- | --- |
| ids | Consulta | IDs de curso públicos separados por vírgula | Sim | Não vazio; no máximo 10 IDs enviadas; cada uma deve ter um curso válido: formato `<id>` |

Não é publicada nenhuma userId de inclusão, classificação, paginação, corpo ou destino.

### Solicitação

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/isMemberOfVisibleCatalogs?ids=course:77341,course:77342
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Resposta: um mapa direto

```json
{
  "course:77341": true,
  "course:77342": false
}
```

Este não é um recurso de catálogo, recurso de OA ou matriz de dados. A ordem das chaves não tem significado.

### Interpretação exata

- Cada ID de curso solicitada e bem formada exclusiva é mantida como uma chave de resultado; as duplicatas são recolhidas para uma chave.
- Uma ID de formato válido que não é membro, não foi encontrada ou pertence a outra conta mapeia para **false**. A API retorna falso quando nenhum resultado de associação é encontrado, em vez de descartar a chave ou retornar nulo.
- Esta ambiguidade deliberada significa que falso não é **prova de que o curso não existe globalmente**.
- verdadeiro não é a prova de que o curso é publicado, está inscrito no momento, é autoinscrito, pago, tem vagas, tem um prazo de inscrição aberto, atende aos pré-requisitos ou pode ser iniciado por este aluno.
- Esta não é uma API de visibilidade em lote geral para learningProgram, certificação ou jobAid. Esses prefixos são rejeitados, mesmo que outros endpoints de aprendizado sejam compatíveis com eles.

### Ordem de validação e solicitações incorretas comuns

1. As IDs ausentes são rejeitadas como um erro de parâmetro obrigatório. ids= foi rejeitado explicitamente como entrada inválida/vazia.
2. A API remove valores duplicados antes de verificar o formato e o tipo de cada ID. Tokens malformados ou prefixos fora do curso são rejeitados antes da validação do tamanho do lote.
3. O limite de ID conta os IDs separados por vírgula enviados. Manter a **lista enviada** em ou abaixo de 10, incluindo duplicatas; não confie na exclusão de dados duplicados para ignorar o limite.
4. Somente então a associação ao catálogo é resolvida no contexto da conta do chamador e do aluno.

| Solicitação incorreta | Por que está errado |
| --- | --- |
| ?ids=\[”curso:77341”,”curso:77342”] | A sintaxe da matriz JSON não é o formato de lista de consulta; colchetes/aspas tornam-se tokens malformados |
| ?ids=77341 | Prefixo público do curso ausente |
| ?ids=learningProgram:9102 | Família de OAs válida em outro lugar, mas não suportada por este ponto de extremidade somente do curso |
| ?ids=curso:77341,,curso:77342 | Token vazio/malformado; não gere vírgulas duplicadas |
| Mais de 10 valores enviados | Limite de lote, mesmo se houver duplicatas |
| Adicionar userId=someoneElse | Nenhum parâmetro de usuário de destino é publicado; ele não altera o aluno autenticado |

Use um construtor de URL/consulta e associe IDs validadas com vírgulas. Trate uma solicitação inteira 400 como um erro de entrada, não como um mapa no qual todos os cursos devem ser marcados como falsos. Nunca substitua uma chamada falha por um mapa falso fabricado com êxito.

### Resolver um erro de solicitação

1. Verifique o status/mensagem da resposta e siga as etapas correspondentes em [Solucionar erros](#troubleshoot-errors). Confirme as permissões de ponto de extremidade e o exemplo de solicitação antes de tentar novamente.
2. Peça ao administrador para confirmar a associação ao catálogo, o status ativado, o compartilhamento e a rota do catálogo padrão para o aluno.
3. Confirme a identidade do curso. A associação não é uma garantia de publicação ou disponibilidade de inscrição.

## Ponto de extremidade 7: POST /learningObjects/query

**Finalidade:** execute uma consulta de OA do aluno somente leitura com filtros em um corpo JSON. É útil para filtros e cargas complexos que são difíceis ou muito longos para um GET URL. Retorna a mesma família de recursos do OA que a lista de GET do aluno, não um recurso recém-criado.

**Escopo:** aluno:read somente. Não há suporte para **Administrador:**. Para consultas de administrador compatíveis, use GET /learningObjects e o conjunto de parâmetros de administrador. Não envie um token de administrador para esta operação e espere uma exportação de administrador.

### Parâmetros de URL versus campos de corpo

| Onde | Nomes | Regra |
| --- | --- | --- |
| Consulta de URL | incluir, página\[cursor], página\[limite], classificar | Coloque esses controles no URL. Os valores no URL substituem quaisquer valores correspondentes no corpo |
| corpo JSON | Chaves de filtro pontilhadas planas, ids, idioma, sortLanguage, filtros complexos compatíveis | Use matrizes/booleanos/objetos JSON reais, não strings separadas por vírgula, a menos que o próprio campo seja uma string |
| Cabeçalhos | Autorização, Aceitar, Tipo de Conteúdo | Usar o tipo de mídia da Seção 4 |

**O corpo é um objeto JSON simples, não uma estrutura de resposta de dados/tipo/atributos JSON:API.** Uma propriedade chamada filter.catalogIds é uma chave literal; não a transforme em um objeto de filtro aninhado.

O corpo é opcional na API; sem filtros significa padrões, incluindo curso como o tipo de objeto de aprendizado padrão. Não depende de chaves de corpo desconhecidas serem rejeitadas. Um campo com ortografia incorreta ou um corpo empacotado incorretamente pode falhar ao aplicar os filtros desejados em algumas implantações.

Envie a consulta de objeto de aprendizado como um objeto JSON simples, conforme mostrado no exemplo. Coloque `include`, `sort`, `page[cursor]` e `page[limit]` na URL. Não use um wrapper `data.attributes` ou um campo de corpo chamado `pageLimit` para controlar esta consulta.

### Campos do filtro principal

Os filtros compartilhados do GET do aluno mantêm os significados e as restrições descritos na Seção 9. Os principais formulários JSON são:

| Chave do corpo | Tipo de JSON | Valores/regras |
| --- | --- | --- |
| filter.loTypes | Matriz de cadeias de caracteres | course, learningProgram, certification, jobAid; o padrão é course |
| filter.catalogIds | Matriz de cadeias de caracteres | IDs de catálogo na conta/contexto do aluno |
| filter.learnerState | Matriz de cadeias de caracteres | inscrito, iniciado, concluído, não inscrito |
| filter.bookmarks | Booleano | verdadeiro seleciona o caminho de marcadores separado; não combinar com outros filtros |
| filter.cityName | Matriz de cadeias de caracteres | Nomes de cidade de conta válidos |
| filter.lo.locationId | Matriz de cadeias de caracteres | Valores hierárquicos de localização de StructuredLocations |
| filter.announcegroups | Matriz de cadeias de caracteres | IDs do grupo de anúncios disponíveis para este aluno |
| filter.skillName | Matriz de cadeias de caracteres | Nomes de habilidade configurados exatos |
| filter.skill.level | Matriz de cadeias de caracteres | Níveis de habilidade, por exemplo, \[”2”] |
| filter.tagName | Matriz de cadeias de caracteres | Nomes de tag configurados exatos |
| idioma | Matriz de cadeias de caracteres | Pesquisar valores de idioma, por exemplo, \[”en”,”fr”] |
| ids | Matriz de cadeias de caracteres | No máximo 10 IDs de LO públicos; pesquisa direta em vez de uma interseção de pesquisa arbitrária |
| filter.duration.range | Matriz de cadeias de caracteres | Intervalos de duração numéricos, por exemplo, \[”0-200”,”300-1200”] |
| filter.priceRange | Matriz de cadeias de caracteres | Faixas de preços numéricas, por exemplo, \[”0-200”] |
| filter.price | String | gratuito ou pago |
| filter.loFormat | Matriz de cadeias de caracteres | Atividade, Mesclado, Sala de aula, Ritmo individualizado, Sala de aula virtual |
| filter.jobAidType | String | AI\_COACH; significativo para jobAid |
| filter.ignoreHigherOrderLOEnrollment | Booleano | Controla se os cursos dentro de um programa de aprendizado ou certificação pai aparecem na pesquisa do aluno |
| filter.ignoreEnhancedLP | Booleano | O padrão é true; false para incluir programas de aprendizado aprimorados |
| filter.excludeAdaptiveLps | Booleano | Excluir programas de aprendizado adaptáveis na pesquisa de aluno suportada |
| filter.excludeIgnoredRecommendations | Booleano | Excluir OAs de recomendação ignorados pelo aluno |
| filter.creationDate.range | Matriz de exatamente duas cadeias de caracteres de carimbo de data/hora | Início/fim do ISO 8601; é a hora da criação, não um ponto de verificação de data modificada incremental |
| sortLanguage | Matriz de cadeias de caracteres | No máximo quatro valores de ordenação de idioma |
| filter.alternateCompleteLo.mode | String | união ou interseção |
| filter.alternateCompleteLo.exclude | String | somente concluído; requer modo |

### Filtros e dependências complexas

| Chave do corpo | Forma | Regras/advertências |
| --- | --- | --- |
| filter.authors | Matriz de objetos com authorId e authorType | Use Interno ou Externo. Enviar objetos do autor, não uma lista de strings. A API rejeita a mistura de autores internos e externos em uma solicitação (INCORRECT\_FILTER) |
| filter.recommendationProducts | Matriz de objetos do produto | O exemplo público usa nome e níveis; requer critérios configurados válidos |
| filter.recommendationRoles | Matriz de objetos de função | O exemplo público usa nome e níveis; requer critérios configurados válidos |
| filter.advanced.catalogLabel | Matriz de matrizes de identificadores de valores de etiquetas de catálogo | OR em uma linha e AND nas linhas; os rótulos devem existir e estar em uso |
| filter.advanced.tagName | Matriz de matrizes de cadeias de caracteres de marcas exatas | OU em uma linha, E em linhas |
| filter.availability | Matriz de cadeias de caracteres | seatAvailable e/ou waitlistAvailable; no máximo dois valores. A disponibilidade não é uma licença reservada ou uma transação de inscrição |
| filter.session.range | Matriz de cadeias de caracteres | Cada valor une uma hora de início e uma hora de término com um sublinhado (startTime_endTime), ambos no ISO 8601. O término deve ser posterior ao início, o início não deve estar no passado e os dois podem ter no máximo 365 dias de intervalo; caso contrário, a solicitação retorna BAD\_REQUEST. Confirme o formato exato do carimbo de data/hora em uma conta de teste antes de confiar nele. |

A validação avançada de marca/rótulo permite no máximo **10 linhas AND** e **20 valores OR em qualquer linha**. Use linhas não vazias; a matriz externa agrupa condições, não catálogos. Por exemplo, \[\[A,B],\[C,D]] significa **(A OU B) E (C OU D)**.

Não use `filter.effectiveModifiedDate.fromDate` e `filter.effectiveModifiedDate.toDate` como atalho de sincronização de aluno. Eles são aceitos, mas não são aplicados às consultas do aluno, portanto não recuperam apenas os registros alterados. Use uma nova verificação ou um fluxo de trabalho de sincronização compatível separadamente.

Use apenas os parâmetros descritos para o ponto final e a função. Verifique a referência da API do Swagger ou entre em contato com o suporte da Adobe Learning Manager antes de usar um filtro cujo formato não esteja especificado.

### Localizar cursos

Comece com esta solicitação na exibição **Aluno** da [referência regional da API Swagger](#test-in-the-swagger-api-reference). Autorize como aluno registrado. Insira `page[limit]` e `sort` nos campos de consulta e cole apenas o JSON no campo de corpo. Nenhuma ID de catálogo, marca ou outro valor específico da conta é necessário para esta primeira consulta.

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

A resposta lista os cursos disponíveis para esse aluno. Uma lista vazia significa que nenhum curso correspondeu ou estava disponível para o aluno. Para testar uma consulta filtrada, adicione `"filter.catalogIds": ["123"]` ao mesmo objeto JSON e substitua `123` por uma ID retornada por `GET /catalogs` para o mesmo aluno.

### Tags AND/OR avançadas

Use o mesmo ponto de extremidade POST e o acesso do aluno para os exemplos restantes. Cole um corpo JSON de cada vez. Substitua as tags de amostra, as IDs de rótulo e as IDs de autor por valores da mesma conta.

```json
{
  "filter.loTypes": ["course"],
  "filter.advanced.tagName": [
    ["Security", "Privacy"],
    ["Foundation", "Intermediate"]
  ]
}
```

Isso solicita uma correspondência de curso (Segurança OU Privacidade) E (Fundação OU Intermediário), sujeito à visibilidade do aluno. Isso não cria tags nem modifica o curso.

### Etiquetas de catálogo avançadas

```json
{
  "filter.loTypes": ["course", "learningProgram"],
  "filter.ignoreEnhancedLP": false,
  "filter.advanced.catalogLabel": [
    ["catalogLabel:1934_3990", "catalogLabel:1934_3991"],
    ["catalogLabel:1934_3992"]
  ]
}
```

Os identificadores de etiqueta acima ilustram o formato no exemplo público, não IDs existentes em sua conta. Descubra valores válidos e verifique se as etiquetas de catálogo estão configuradas e em uso. Uma consulta de rótulo pode falhar mesmo quando o aluno pode recuperar o curso.

### Exemplos de autor e disponibilidade

Para filtrar por autor, use IDs de autor reais e o `authorType` correspondente. Mantenha todos os autores em uma solicitação do mesmo tipo.

```json
{
  "filter.loTypes": ["course"],
  "filter.authors": [
    {"authorId": "123", "authorType": "Internal"},
    {"authorId": "124", "authorType": "Internal"}
  ]
}
```

```json
{
  "filter.loTypes": ["course"],
  "filter.loFormat": ["Classroom", "Virtual Classroom"],
  "filter.availability": ["seatAvailable", "waitlistAvailable"]
}
```

Use o exemplo de disponibilidade sozinho. Peça ao administrador ou autor para confirmar se o aluno pode acessar um curso em uma sala de aula ou sala de aula virtual com vagas ou uma lista de espera. Uma solicitação válida não pode retornar correspondências.

### Paginação de uma consulta POST

Mantenha o corpo do filtro original para cada página e mantenha as mesmas configurações de classificação/inclusão. Extraia o cursor do próximo link da resposta; recrie o URL do POST com esse cursor. Não siga um link como GET e acidentalmente perder o corpo.

Ao armazenar resultados, faça a correspondência de registros por tipo e ID, verifique erros de resposta e evite armazenar o mesmo registro duas vezes. Verifique novamente um conjunto de dados alterado conforme necessário; a paginação não fornece um instantâneo permanente ou garante que cada registro apareça exatamente uma vez.

### Falhas típicas

Função/escopo incorreto, JSON malformado, forma do corpo incorreta, tipos de valor JSON incorretos, tipos de objeto de aprendizado/estados/preço/entrega inválidos valores permitidos, lotes de ID excessivos, erros de caminho de inclusão, caminhos de recursos obsoletos, filtros de cidade/anúncio inválidos, tipos de autor mistos, acesso de rótulo indisponível, expressões AND/OR excessivamente grandes, muitos idiomas de classificação, intervalos de data/sessão inválidos, valores de disponibilidade inválidos e filtros de marcador incompatíveis.

### Resolver um erro de solicitação

1. Verifique o status/mensagem da resposta e siga as etapas correspondentes em [Solucionar erros](#troubleshoot-errors). Confirme as permissões de ponto de extremidade e o exemplo de solicitação antes de tentar novamente.
2. Peça ao administrador para verificar o acesso ao catálogo, etiquetas, locais e grupos de anúncios usados pela consulta.
3. Peça ao autor para confirmar as tags, as habilidades, a publicação e as configurações de idioma para o conteúdo desejado.

## Solução de problemas de erros

Verifique o status HTTP e as informações de erro retornadas com a solicitação. Uma resposta de erro contém o status HTTP, uma mensagem `title` e uma mensagem `source.info` com os detalhes. Um campo `code` é retornado somente quando o título é `Object doesn't exist`, e algumas respostas adicionam detalhes `meta` ou `errors`. Corresponda o status e `title` às etapas abaixo.

Erros de solicitação de validação normalmente usam HTTP 400, e verificações de função de API usam HTTP 401. As falhas de serviço podem retornar outros status, incluindo HTTP 503; não classifique cada 5xx como uma resposta somente de gateway. Inspect o status HTTP real e os campos de erro disponíveis.

>[!IMPORTANT]
>
>Corrija falhas de validação identificáveis antes de tentar novamente. Um HTTP 400 genérico por si só não identifica a causa; inspecione a mensagem e a configuração de destino em vez de assumir que cada falha é permanente.

### Problema de logon ou token de acesso (HTTP 401; título `Unauthorized Access` ou `Execution Error`)

1. Verifique se a solicitação inclui `Authorization: Bearer <access-token>` e se o token pertence à conta regional correta. Atualize um token expirado por meio do fluxo OAuth suportado.
2. Peça ao **Administrador de Integração** para abrir **Aplicativos**, selecionar o aplicativo e verificar suas permissões de aluno ou administrador. Peça ao **Administrador** para confirmar que a pessoa que autoriza o aplicativo tem a função necessária e uma conta ativa.
3. Ligue para `GET /user` com o token para confirmar o usuário conectado antes de repetir a solicitação original. Um autor não precisa alterar o conteúdo do curso para resolver um problema de token.

### O aplicativo não tem permissão para usar esta operação (HTTP 401 ou HTTP 403)

1. Verifique a tabela de permissões de ponto de extremidade. Um token de aluno não se torna um token de administrador quando você altera uma ID de usuário no URL. Um token cujas permissões não correspondem à função exigida pelo ponto de extremidade foi rejeitado com HTTP 401.
2. Peça ao **Administrador de Integração** para verificar as permissões do aplicativo em **Aplicativos**. Peça ao **Administrador** para confirmar a função de usuário pretendida em **Usuários** e o acesso aprovado para essa integração.
3. Use uma operação com suporte para essa função. Não conceda ao aluno acesso mais amplo nem altere o compartilhamento do catálogo simplesmente para contornar uma restrição do ponto de extremidade.

### O registro está indisponível (HTTP 400; título `Object doesn't exist`)

1. Verifique o host e a conta regionais e copie a ID de uma resposta de lista autorizada. Use a ID completa e o tipo de recurso correto. Um registro ausente ou oculto retorna HTTP 400 em vez de 404.
2. Peça ao **administrador** para confirmar se o usuário ou item existe na conta e se o aluno tem o acesso pretendido. Para o conteúdo do catálogo, verifique **Catálogos > Conteúdo**, o status do catálogo e **Compartilhar Internamente** com o grupo de usuários correto.
3. Peça ao **Autor** para confirmar se o conteúdo foi publicado e se a instância pretendida está disponível. Se o registro for intencionalmente excluído, retirado ou não compartilhado com esse aluno, use o registro disponível apropriado em vez de tentar novamente a mesma ID.

### Informações necessárias ausentes (títulos `Data object missing`, `Field Missing`, `Missing Param` ou `Missing Parameter`)

1. Compare a solicitação com o exemplo de ponto final. Forneça os valores de caminho/consulta necessários e, para `POST /learningObjects/query`, um corpo JSON simples.
2. Para informações ausentes do curso ou instância, peça ao **Autor** ou ao **Administrador** para confirmar o conteúdo e a instância desejados.
3. Envie a solicitação corrigida. Não é necessário alterar uma configuração da interface quando o problema é simplesmente um parâmetro ou campo de corpo omitido.

### Um valor ou tipo de dados não é aceito (títulos `Field Type incorrect` ou `Incorrect field value` ou outro HTTP 400)

1. Verifique o nome do campo, a capitalização, os valores permitidos e o tipo JSON na tabela de pontos finais. Envie um número como número, um booleano como `true` ou `false` e IDs como cadeias de caracteres.
2. Se o valor vier da configuração da conta, peça ao **Administrador** para confirmar o nome do campo e as opções permitidas. Se se referir a um curso, módulo, habilidade ou instância, peça ao **Autor** para verificar se o item está configurado como esperado.
3. Recupere novas IDs por meio da API de leitura apropriada e tente novamente depois que a solicitação for corrigida. Não altere as configurações da conta não relacionada para fazer um passe de valor inválido.

### Um caminho de informações relacionadas não está disponível (título `Model path doesn't exist`)

1. Remova `include` e confirme se a chamada básica foi bem-sucedida. Verifique se o ponto de extremidade e a função oferecem suporte a `include`.
2. Use os relacionamentos de resposta e o modelo na referência da API Swagger para adicionar um relacionamento de cada vez. Use apenas nomes de relação, não `data`, `included`, nomes de atributo ou IDs.
3. Se o caminho for válido, mas um valor relacionado estiver vazio, peça ao **Autor** para verificar a habilidade, medalha, instância ou associação de conteúdo aplicável. Peça ao **Administrador** para verificar o acesso. Uma alteração de configuração não pode tornar válido um nome de relação sem suporte.

### Um caminho de inclusão é muito longo (título `Model path too long`)

1. Conte os nomes das relações separadas por ponto em cada caminho de inclusão separado por vírgula. Mantenha cada caminho dentro de sete segmentos.
2. Divida uma solicitação longa em uma inclusão menor e uma chamada de detalhes suportada separadamente. Mantenha a mesma conta e permissões de usuário.
3. Nenhuma alteração na interface do administrador ou autor é necessária para o comprimento do caminho. Confirme o acesso separadamente se a solicitação mais curta ainda não puder recuperar o item relacionado.

### Foram fornecidas muitas IDs (título `Bad request. Check url, params and headers`; `source.info`: o número máximo de IDs que podem ser passadas por vez é 10)

1. Contar as IDs enviadas, incluindo as duplicatas. Mantenha cada solicitação em no máximo 10 IDs e use o formato de lista exato exigido pelo endpoint.
2. Remova entradas vazias, colchetes ou aspas de listas de consultas separadas por vírgula. Mantenha matrizes JSON reais somente onde o corpo da solicitação as espera.
3. Divida pesquisas maiores em lotes. Nenhuma configuração de administrador ou autor aumenta esse limite de solicitações.

### O tamanho de página solicitado é muito grande (título `Page limit exceeded`)

1. Defina `page[limit]=10` e tente novamente. Qualquer solicitação com `include` está limitada a 10 registros por página.
2. Mantenha a mesma função, os mesmos filtros e os valores de continuação compatíveis ao ler as páginas subsequentes. Verifique a referência da API do Swagger antes de usar uma página maior sem `include`.
3. Nenhuma configuração de conteúdo precisa ser alterada por um administrador ou autor.

### Um campo selecionado não é reconhecido (títulos `Incorrect field key` ou `Incorrect field value`)

1. Verifique `fields[resourceType]` e os nomes de campo selecionados na referência da API do Swagger. Um atributo é lido de `attributes`; ele não é automaticamente uma relação `include`.
2. Para conteúdo traduzido ausente, peça ao **Autor** para verificar a entrada de idioma do curso ou do Programa de Aprendizado.
3. Corrija a seleção ou remova-a para inspecionar a resposta padrão. Um erro ortográfico ou de tipo de recurso deve ser corrigido na solicitação, não alterando as permissões de um aluno.

### Não há suporte para a ordem de classificação selecionada (títulos `Incorrect sort field`, `Sort field not supported`, `Incorrect field value` ou `Field Type incorrect`)

1. Use um dos valores de classificação listados para a extremidade e a função. Um valor de classificação fora da lista permitida retorna o título `Field Type incorrect`. Não assuma que cada tipo suporta um sinal de menos à esquerda ou funciona com cada tipo de objeto de aprendizado.
2. `dueDate` ou `dateEnrolled` sem um `filter.learnerState` inscrito/iniciado/concluído retorna o título `Incorrect field value`, e `dateCreated` junto com `jobAid` retorna o título `Incorrect sort field`. Para uma classificação de data de vencimento ou data de inscrição de aluno compatível, use um filtro apropriado de inscrições/iniciadas/concluídas. Peça ao **Administrador** para verificar a inscrição do aluno e ao **Autor** para verificar as datas da instância relevantes quando as datas esperadas estiverem ausentes.
3. Escolha uma classificação com suporte diferente para uma combinação sem suporte. Alterar o prazo de um curso não ativa uma classificação que não está disponível para esse ponto de extremidade ou função.

### Os filtros não podem ser combinados ou um valor de filtro é rejeitado (títulos `Incorrect filter`, `Field Unexpected`, `Incorrect field value` ou `Bad request. Check url, params and headers`)

1. Comece com a chamada básica e adicione filtros, um de cada vez. Siga as regras de ponto de extremidade para IDs, marcadores, tipos de autor e estados de aluno. O título informa a área: autores internos e externos mistos retornam `Incorrect filter`; `filter.availability` e mais de quatro valores `sortLanguage` retornam `Incorrect field value`; uma cidade desconhecida, grupo de anúncios, rótulo, marca, duração malformada, problema de ID, valor de paginação negativo ou intervalo de datas inválido retorna `Bad request. Check url, params and headers`.
2. Peça ao **Administrador** para verificar os valores de conta usados pelo filtro, como grupos de usuários, públicos de comunicado ou rótulos. Peça ao **Autor** para confirmar as marcas, habilidades ou atribuições de autor relevantes.
3. Use solicitações separadas para seleções incompatíveis. Uma configuração de interface do usuário não pode tornar válida uma combinação de filtros sem suporte.

### O corpo, método ou cabeçalhos da solicitação estão incorretos (HTTP 400; outros status HTTP também podem ocorrer)

HTTP 400 pode usar `Method Not Supported`, `Unsupported Media Types`, `Missing Parameter` ou `Invalid format supplied for attributes/body, please check your input payload`. Corrija a solicitação de acordo com o título e as informações retornados.

1. Verifique o método HTTP, a URL, o cabeçalho `Accept` e o exemplo de solicitação do ponto de extremidade. Para a consulta POST, use o tipo de conteúdo necessário e um JSON válido.
2. Não mova parâmetros de consulta para um corpo JSON ou adicione um wrapper `data` ao corpo plano da consulta POST.
3. Não é necessário alterar o conteúdo do autor ou administrador. Peça ao **Administrador de Integração** para verificar um proxy ou middleware somente se ele estiver regravando o método, cabeçalhos ou corpo.

### As solicitações estão sendo limitadas (HTTP 429)

1. Pause as solicitações e siga `Retry-After` (o número de segundos de espera) quando elas forem retornadas. Uma solicitação limitada retorna HTTP 429 com o corpo `{"message":"429 Too many requests"}` e os cabeçalhos `Retry-After`, `x-rate-limit` e `x-burst`; ela não usa o formato de erro padrão. As taxas em [Taxas de solicitação anunciadas](#advertised-request-rates) são rótulos de referência, e o limite imposto pode ser diferente.
2. Peça ao **Administrador de Integração** para verificar trabalhos paralelos, sondagem repetida e outros aplicativos usando a mesma conta. Reduza solicitações paralelas e use paginação ou lotes dentro dos limites aceitos.
3. Tente novamente com um atraso limitado. Um autor não precisa alterar o conteúdo de aprendizado.

### Não foi possível concluir a solicitação (título `An internal error occurred` ou HTTP 5xx)

1. Registre o status da resposta, a mensagem de erro e qualquer ID de solicitação. Remova tokens, segredos, URLs assinados e dados pessoais antes de compartilhar diagnósticos.
2. Para uma resposta HTTP 5xx, tente novamente após uma breve espera limitada. Para um HTTP 400 com o título `An internal error occurred` (por exemplo, uma solicitação de aluno para um catálogo que é invisível ou desconhecido), corrija a ID ou a configuração de compartilhamento; repetir a solicitação inalterada não ajuda. Uma falha inesperada também pode retornar HTTP 400 com o título `Generic Error. Check your input.`
3. Peça ao **Administrador** para verificar o registro de destino e ao **Autor** para verificar o conteúdo relacionado quando a mensagem identificar um problema de conteúdo. Se o problema continuar, entre em contato com o suporte da Adobe Learning Manager com a solicitação e a resposta ocultas.

### Um catálogo ou curso está ausente nos resultados do aluno

1. Confirme o chamador com `GET /user`. Comece com uma consulta simples, solicite o `filter.loTypes` pretendido e use o `filter.ignoreEnhancedLP=false` quando forem necessários Programas de Aprendizado aprimorados.
2. Peça ao **Administrador** para verificar **Catálogos > Conteúdo**, confirmar se o catálogo está habilitado e verificar **Compartilhar Internamente** para o grupo real do aluno. Verifique também o catálogo padrão e qualquer outro catálogo que forneça acesso.
3. Peça ao **Autor** para confirmar se o curso ou programa de aprendizado foi publicado e se a instância pretendida está disponível. Repita a solicitação do aluno após salvar as configurações desejadas; o resultado de um administrador não é uma visualização do aluno.

### Um curso visível não pode ser inscrito

1. Leia o curso e a instância desejados. Um resultado catalog-membership de `true` não confirma que a inscrição está disponível.
2. Peça ao **Administrador** para verificar a inscrição existente do aluno, a disponibilidade da instância, os limites de vagas, os prazos e qualquer fluxo de trabalho de acesso pago ou aprovação.
3. Peça ao **Autor** para verificar o tipo de inscrição e os pré-requisitos necessários nas configurações do curso. Use o fluxo de inscrição compatível com essas configurações; não tente ignorá-las com uma chamada de catálogo ou visibilidade.

### Um rótulo de catálogo, local ou filtro de comunicado foi rejeitado

1. Use os valores disponíveis na conta. Verifique o nome exato do filtro e remova filtros não relacionados ao testar. Para rótulos/tags avançados, mantenha dentro de 10 grupos AND e 20 opções por grupo.
2. Peça ao **Administrador** para confirmar as etiquetas de catálogo configuradas (**Configurações > Etiquetas de Catálogo**) e se as etiquetas são exibidas (**Configurações > Geral > Mostrar Etiquetas de Catálogo**), ou os locais de sala de aula e audiências de comunicado relevantes para a solicitação.
3. Para filtros de marca ou habilidade, peça ao **Autor** para verificar as marcas e habilidades atribuídas ao conteúdo. Corrija valores desconhecidos na solicitação. Alterar um curso não habilita um filtro sem suporte.

### Exemplos de resposta

Use o status HTTP e todos os detalhes da resposta para escolher as etapas apropriadas de solução de problemas. O exemplo abaixo mostra uma resposta de erro. Uma resposta vazia bem-sucedida não precisa ser analisada como JSON.

```json
{
  "status": "BAD_REQUEST",
  "code": "OBJECT_DOESNT_EXIST",
  "title": "Object doesn't exist",
  "source": {"info": "course:77341"}
}
```

## &#x200B;15. Observações importantes sobre o uso

1. **As marcas de catálogo agrupam operações, não em um modelo de permissão uniforme.** Quatro oferecem suporte ao aluno e ao administrador; três são somente para o aluno. Verifique novamente a matriz de funções ao alterar tokens.
2. **A consulta do OA padrão retorna apenas cursos.** Um catálogo aparentemente incompleto geralmente é um valor filter.loTypes ausente.
3. **Programa de Aprendizado é o nome da API do Caminho de Aprendizado.** A nomenclatura da interface do usuário não renomeia IDs, valores de parâmetro permitidos ou o loType do recurso, que permanece learningProgram.
4. **IDs conhecidas não concedem acesso.** As consultas de IDs do aluno são filtradas por visibilidade e as leituras de detalhes podem relatar OAs ocultos como inexistentes.
5. **Associação, visibilidade, qualificação e consumo são verificações separadas.** Nunca use membership=true como único motivo para habilitar a inscrição ou a inicialização.
6. **A associação é somente do curso e deliberadamente ambígua para falso.** IDs desconhecidas e outras IDs de conta não revelam se um curso existe.
7. **Uma resposta do administrador não é uma visualização do aluno.** A inscrição pessoal e vários campos do aluno não são publicados no modelo de administrador.
8. **A publicação não está disponível na instância.** Os prazos de inscrição, a política de aposentadoria, as vagas, a aprovação, o acesso pago, os pré-requisitos e o estado da instância do curso ainda são aplicáveis.
9. **A visibilidade de catálogo pode ter mais de uma rota.** O catálogo padrão, outro catálogo compartilhado e a inscrição do aluno existente podem explicar as diferenças após a alteração de um catálogo personalizado.
10. **Desativação configurável.** A documentação da interface pública descreve a configuração **Desativar** que controla se os alunos inscritos mantêm acesso.
11. **Sinalizadores de catálogo não são intercambiáveis.** Ativado, listável, pesquisável internamente e padrão, cada um descreve coisas diferentes; não crie autorização a partir de um booleano.
12. **Nenhuma tradução está implícita.** Os metadados devem ser criados para o local; a filtragem de idioma e sortLanguage não os traduzem.
13. **Os nomes de objeto de aprendizado são atributos localizados.** Uma pesquisa flat attributes.name está incorreta para OAs, embora o catálogo tenha um nome simples.
14. **O texto de tamanho de página publicado e o comportamento real são diferentes.** Use 10 portáveis; páginas grandes sem inclusão (até 100) precisam de validação na sua conta e de um fallback. Adicionar include pode fazer com que um tamanho de página válido anteriormente falhe.
15. **IDs de lote ainda estão limitadas a 10.** Uma página não incluída maior não é uma permissão de pesquisa de lote maior.
16. **As pesquisas de ID explícita não são equivalentes à pesquisa filtrada.** Não confie que todos os outros filtros ou classificações sejam respeitados nesse caminho.
17. **Os cursores são tokens de continuação, não assinaturas.** Eles não estabelecem sincronização incremental durável, instantâneos estáveis ou um feed de exclusão em toda a conta.
18. A paginação do **POST deve preservar o corpo do POST.** Um próximo link não substitui a carga útil do filtro original.
19. **Os LOs relacionados são N superiores, não um catálogo paginado.** A contagem pode exceder a matriz retornada; os resultados dependem dos dados relacionados e da visibilidade.
20. **Valores ausentes ou vazios são normais.** Verifique se há campos ausentes, nulos ou vazios e registros relacionados não resolvidos, incluindo os campos marcados como **\[imposto]**.
21. **Os recursos do OA não podem ser incluídos indiscriminadamente nas listas.** os caminhos loResources são preteridos/inacessíveis por lá; use operações com suporte direcionadas.
22. **Alguns parâmetros de administrador são anunciados, mas não aplicados como filtros.** Consulte a Seção 9.3 antes de usá-los para afirmar um relatório completo; valores inválidos ainda são rejeitados.
23. **HTTP 200 não é o critério de sucesso completo.** Erros de metadados/recursos Inspect, próximos links e IDs solicitadas ausentes.
24. **HTTP 400 não é apenas uma sintaxe malformada.** Pode representar recursos ocultos/ausentes ou uma falha genérica. As formas de resposta a erros não são uniformes.
25. **Imagens/links de inicialização podem ser protegidos ou temporários.** Alguns URLs de mídia estão assinados. Não os mantenha como ativos públicos permanentes ou remova assinaturas de consulta.
26. **A lista e as leituras de detalhes podem ser alteradas em momentos diferentes.** Atualizações de conteúdo, alterações de grupo, indexação e armazenamento em cache podem criar inconsistências temporárias. Leia novamente os detalhes e compare os resultados; nenhum compromisso de atualização fixo é publicado aqui.
27. **A API somente leitura não significa a reutilização irrestrita de dados.** Respeite o licenciamento do aluno, a visibilidade do público, a privacidade e os direitos de conteúdo ao armazenar em cache/exportar.
28. **Uma leitura de conteúdo não é uma API de gravação.** O POST query não cria, inscreve, publica, compartilha, concede ou conclui nada.

### Comportamento da interface do usuário versus comportamento da API

| Observação da interface do usuário | Interpretação da API | Resposta de integração correta |
| --- | --- | --- |
| O administrador vê um curso; a lista de alunos não | Contexto diferente, publicação/compartilhamento, instância/política de aposentadoria ou atualização de pesquisa | Teste com o aluno pretendido e inspecione a configuração |
| Um curso aparece em um catálogo | A associação é estabelecida nesse modo de exibição, não necessariamente a permissão de autoinscrição | Política de registro/instância/OA da Inspect |
| Um programa de aprendizado está visível na interface do usuário, mas ausente de uma consulta padrão | O loTypes=course padrão e ignoreEnhancedLP=true podem ocultar o tipo/variante pretendido | Definir explicitamente o comportamento de loTypes e do programa aprimorado |
| A interface oferece uma medalha configurada em um curso | Existe uma configuração de definição/instância de medalha | Ler instance.badge para configuração; userBadges para o registro ganho |
| A interface é exibida em francês, mas a API mostra os metadados em inglês primeiro | Os metadados contêm entradas de localidade; a ordem da matriz não é o seletor de localidade | Selecione a entrada e o fallback de metadados localizados corretos deliberadamente |
| A interface permite que um autor edite ou visualize um rascunho | O fluxo de trabalho de criação não é uma descoberta de aluno | Não use as APIs do catálogo do aluno como visualização/exportação de rascunho |
| O curso tem várias instâncias/inscrições | Uma definição de OA e uma inscrição de aluno principal não representam todas as tentativas | Usar APIs de instância/inscrição para o fluxo de trabalho completo |
| Um novo catálogo não é visível para os alunos | O conteúdo existe, mas a ativação/compartilhamento/associação a grupos pode estar incompleta | Verificar todas as etapas de configuração em vez de repetir a mesma solicitação indefinidamente |
| Um catálogo compartilhado externamente foi alterado inesperadamente | Atualizações do proprietário, edições locais, aceitação/expiração de compartilhamento ou restrições afetam o conteúdo adquirido | Verificar a configuração de compartilhamento de ambas as contas e ler as IDs de conta de recebimento |
| Lista de catálogos e lista relacionada discordam | Finalidades diferentes: procurar inventário versus relações N superiores visíveis | Não espere cobertura ou pedidos idênticos |

## Crie fluxos de trabalho comuns

### Navegador do catálogo do aluno

1. Autentique o aluno licenciado e chame GET /catalogs.
2. Renderize somente as entradas de catálogo apropriadas para a experiência; não reinterprete um sinalizador de apresentação como uma decisão de permissão.
3. Na seleção do catálogo, chame GET /learningObjects com filter.catalogIds e loTypes explícitos. Decida se os programas de aprendizado aprimorados devem ser incluídos.
4. Renderize campos de metadados, arte e resumo disponíveis localizados. Resolver inclusões direcionadas por tipo/ID.
5. Continue usando o cursor retornado até que nenhuma página seguinte permaneça, com proteções de repetição de cursor e de registro duplicado.
6. Na seleção de um item, busque detalhes e informações relevantes sobre instância/inscrição antes de decidir quais ações oferecer.

**Dependências:** catálogo habilitado/compartilhado; aluno no público pretendido; conteúdo publicado; instâncias utilizáveis e recursos configurados. **Evite:** um token de administrador por trás de uma interface de usuário com aparência de aluno, uma solicitação de detalhes por cartão e uma apresentação da associação como qualificação de inscrição.

### Estoque do catálogo administrativo

1. Use admin:read no catálogo suportado e nos pontos de extremidade do GET do LO.
2. Enumere catálogos com paginação de deslocamento e OAs com paginação de cursor, solicitando cada tipo de OA pretendido.
3. Normalizar registros por (tipo, id); um LO pode aparecer em mais de um catálogo, portanto, não somar contagens por catálogo como contagens de LO distintas.
4. Preservar o estado do catálogo, o estado do LO, as entradas de localidade e todos os avisos retornados. Não invente campos ausentes apenas do aluno, como duração.
5. Inicie uma nova sequência de solicitações em execuções subsequentes e adicione ou atualize registros por (tipo, id); somente esses pontos finais não garantem alterações/exclusões desde a execução anterior.

**Dependências:** contexto de administrador com suporte e acesso à conta aplicável. **Evite:** consulta POST para administradores, filtros somente do aluno e pressupondo que um registro do administrador prove que um aluno específico pode vê-lo.

### Comprovação de associação do curso para um widget de aluno

1. Validar IDs de candidatos localmente como IDs de curso públicos.
2. Remova IDs duplicadas localmente e, em seguida, lote no máximo 10 por solicitação.
3. Chame isMemberOfVisibleCatalogs e mapeie cada chave retornada para o candidato pretendido.
4. Use estes resultados para verificar somente a associação ao catálogo. Use os fluxos de trabalho de inscrição e detalhes suportados para verificar a visibilidade, a inscrição ou iniciar a disponibilidade.
5. Em uma falha de solicitação, mostre um estado de indisponível/erro em vez de tratar cada item como falso.

**Dependências:** contexto de aluno autorizado válido. **Evite:** aplicar este ponto de extremidade a certificações, ajudas de tarefa ou programas de aprendizado.

### Descoberta de aprendizado orientada a habilidades

1. Consulte os LOs do aluno usando nomes/níveis de habilidade configurados exatos ou filtros complexos de POST suportados.
2. Inclua skill.skillLevel.skill para resolver o gráfico de habilidades real.
3. Para programas de aprendizado e certificações, a relação de habilidades do LO é documentada para agregar habilidades sub-LO; evite andar cegamente cada criança apenas para reconstruir o mesmo conjunto.
4. Use as APIs de habilidades de usuário dedicadas, fora deste guia, quando precisar de créditos pessoais/progresso em vez de tags de habilidades de conteúdo.

**Dependências:** associações de habilidades criadas e níveis válidos. **Evite:** confundir uma medalha de habilidade configurada com uma medalha obtida.

### Descoberta do programa de aprendizado aprimorado

1. Solicite filter.loTypes=learningProgram.
2. Defina filter.ignoreEnhancedLP=false quando os programas aprimorados são planejados.
3. Leia isEnhancedLP, seções, sub-LOs e campos de pedido/pré-requisito onde retornados.
4. Investigue separadamente a visibilidade do curso constituinte; o programa de aprendizado principal ou o controle de pesquisa do aluno de certificação pode afetar se os cursos do componente estão listados.

**Dependências:** recursos de conta, configuração de programa criado, publicação e compartilhamento. **Evite:** substituir learningProgram por learningPath na sintaxe da API.

### Painel Conteúdo relacionado

1. Para o OA selecionado, chame os OAs relacionados com um tipo explícito e um limite modesto.
2. Renderize um estado vazio normalmente quando não houver resultados relacionados visíveis.
3. Mantenha recomendações, programas de aprendizado relacionados e OAs de origem alternativa separados na lógica do produto.
4. Ao exibir opções de preenchimento alternativo, use os tipos de destino suportados. A recuperação de alternativas não conclui o objeto de aprendizado de destino.

**Dependências:** relacionadas/recomendação/dados alternativos e visibilidade do aluno. **Evite:** criar uma exportação de catálogo em massa a partir de um ponto de extremidade de relação N superior.

### Navegação avançada de tags ou rótulos

1. Descubra valores configurados válidos e confirme se as etiquetas de catálogo estão configuradas e em uso.
2. Crie o corpo do filtro POST como chaves pontilhadas literais com matrizes aninhadas para expressões booleanas.
3. Manter entre 10 linhas AND e 20 alternativas OR por linha.
4. Enviar classificação, inclusão e paginação no URL; manter o corpo do filtro para cada POST de continuação.
5. Confirme se um item excluído/incluído conhecido se comporta como esperado; uma resposta 200 não é um substituto para a verificação da semântica de filtro.

**Dependências:** marcas/rótulos criados e acesso a recursos relevantes do aluno. **Evite:** linhas vazias, identificadores adivinhados, tipos de autor mistos e objetos de filtro aninhados silenciosamente.

### Visualização da medalha de pré-conclusão e confirmação da credencial de pós-conclusão

1. No detalhe do OA, leia instance.badge ou a medalha de nível de habilidade relevante para exibir a recompensa configurada.
2. Após a conclusão real do aluno, consulte as userBadges desse aluno usando as permissões de API da medalha documentadas separadamente.
3. Associe a medalha obtida às suas relações de definição/aluno/modelo; não analise IDs de userBadge para IDs de OA.

**Dependências:** uma medalha configurada no nível de instância/habilidade correto e a conquista subjacente realmente adquirida. **Evite:** tratar um anexo de medalha como prova de emissão ou tratar uma URL JSON de asserção como um download de imagem/PDF feito bake pronto.

## Resolver problemas e preparar para iniciar

### Tabela de solução de problemas

| Sintoma | Explicação provável | O que verificar |
| --- | --- | --- |
| O token de administração falha na consulta de POST | Nenhum escopo de administrador nesta operação | Use o administrador suportado ou o fluxo de trabalho do aluno adequado |
| O administrador vê mais/diferentes conteúdos do que o aluno | Semântica de função/visibilidade diferente | Público do aluno, compartilhamento de catálogo, publicação e token do aluno real |
| Programas de aprendizado/certificações/ajudas de tarefa ausentes | O padrão é loTypes=course | Definir os tipos desejados explicitamente |
| Programas aprimorados ausentes | ignoreEnhancedLP defaults true | Definir falso e confirmar recurso/visibilidade |
| O catálogo existe, mas o aluno não pode recuperá-lo | Regras de compartilhamento/ativação/grupo | Lista de /catálogos do aluno e configuração do catálogo do administrador |
| O curso permanece visível após a alteração de um catálogo personalizado | Padrão ou outro catálogo/roteiro de inscrição existente | Todas as rotas de acesso e política de aposentadoria aplicáveis |
| O curso visível não pode ser inscrito | Visibilidade não qualificada | Tipo de inscrição, aprovação/indicação do gerente, pré-requisitos, prazo, vagas, preço/direito, estado da instância |
| A associação retorna falso para uma ID conhecida | Não é um membro de catálogo visível nesta conta/contexto ou ausente/outra conta | Corrigir aluno, conta, região, ID do curso público; não inferir inexistência global |
| A associação dá 400 | IDs vazias/malformadas/sem suporte ou solicitação superdimensionada | Somente IDs de curso separados por vírgula, no máximo 10 |
| A resposta da associação não tem campo de dados | Resposta esperada do mapa direto | Ler a resposta como um mapa ID-para-booleano |
| Apenas uma página é exibida | Paginação não implementada pelo cliente | Deslocamento para catálogos; cursor para listas de OA |
| a próxima página do POST fica sem filtro | O cliente seguiu em seguida como GET ou perdeu o corpo | Repita o POST com o corpo original e o cursor extraído |
| Falha em páginas maiores após adicionar inclusão | O limite de inclusão efetivo é 10 | Reduzir tamanho da página e manter IDs de lote separadas |
| O filtro parece ignorado | Função/caminho, erro de digitação, ramificação de pesquisa de ids, corpo delimitado ou um parâmetro de administrador anunciado, mas não aplicado | Compare a referência exata da API de função e verifique em relação ao conteúdo conhecido |
| A solicitação de marcador falha com outros filtros | Caminho de API mutuamente incompatível | Executar uma consulta de marcador autônomo |
| Falha na classificação de dueDate/dateEnroll | notenroll foi incluído implícita ou explicitamente | Definir o subconjunto learnerState como inscrito/iniciado/concluído |
| A dueDate do administrador retorna um aviso ou ordem estranha | Anunciado, mas não significativo no caminho do administrador | Usar ordenação suportada; inspecionar meta avisos |
| A classificação dateCreated falha para jobAid | Combinação de tipo/classificação sem suporte | Escolher outra classificação publicada |
| Incluir falhas | Atributo usado como relação, caminho/caso inválido, profundidade excessiva, loResources inacessível | Verificar cada cadeia de relacionamento e ponto de extremidade/função |
| O administrador não tem duração/inscrição | Campos de modelo somente do aluno | Não assumir campos de resposta idênticos por função |
| A visualização da medalha aparece, mas não há medalha obtida | Configuração versus prêmio | Verificar a conclusão real e os registros de userBadge |
| Idioma incorreto | Tradução de autoria ausente, seleção de localidade incorreta ou confusão de classificação/filtro | localizedMetadata seleção de local e fallback |
| Falha na consulta de autor misto | Autores internos/externos não podem ser misturados na consulta do aluno | Dividir solicitações por authorType |
| Falha nos rótulos avançados | O rótulo não existe, os rótulos não estão em uso ou a expressão é muito grande | Configurações da conta, valores configurados, limites de 10 por 20 |
| Lista temporária/desacordo de detalhes após alterações | Diferente temporização de atualização de pesquisa/cache | Releia e compara; não assume consistência total imediata |
| Corpo do erro não-JSON | Resposta de gateway/autenticação/infraestrutura | Preserva o status e o diagnóstico redigido; não falhe na análise JSON sem contexto |
| O conteúdo compartilhado externo está desativado/indisponível | Compartilhamento não aceito, expirado, não compartilhado, limitado ou modificado localmente | Configuração do catálogo da conta de origem e de recebimento |
| Limitação de solicitações inesperadamente | Cota horária versus minuto ou limites compartilhados | Unidade anunciada exata, como os limites são compartilhados, concorrência/retrocesso |

### Antes de começar a transmissão

Use esta lista de verificação em uma conta de teste antes de iniciar a integração. Inclua usuários e conteúdo que represente os fluxos de trabalho aos quais você planeja dar suporte.

- [ ] Corrija o host regional, a permissão do aplicativo OAuth, o contexto efetivo do aluno/administrador e o uso licenciado do aluno.
- [ ] Um aluno em uma audiência compartilhada vê o catálogo esperado; um segundo aluno fora dessa audiência não obtém acesso por meio de uma ID adivinhada.
- [ ] As rotas de catálogo padrão e de catálogo alternativo são contabilizadas durante o teste de restrições.
- [ ] Todos os tipos de objeto de aprendizado são consultados; os Programas de Aprendizado aprimorados se comportam como esperado.
- [ ] Pelo menos duas páginas de catálogo e duas páginas do LO são percorridas sem descartar ou repetir registros indefinidamente.
- [ A continuação do POST ] preserva o corpo, a função, a classificação e a inclusão.
- [ ] O tamanho de página 10 funciona com as inclusões desejadas. Qualquer modo sem inclusão maior opcional é verificado e tem um fallback.
- [ ] Falha limpa em um lote de 11 IDs; as IDs estão localmente em lote em 10.
- [ A associação ] preserva cada chave de curso exclusiva bem formada e distingue resultados falsos da falha de solicitação.
- [ ] LOs ausentes/ocultos, IDs malformadas, chamadas de função incorretas, inclusões inválidas e tokens expirados produzem estados apropriados voltados para o usuário.
- [ ] Formas de filtro/erros de digitação inválidos não podem ampliar silenciosamente uma exportação confidencial; exemplos conhecidos de inclusão/exclusão são testados.
- [ Os campos ] somente de administrador e somente de aluno são opcionais em modelos de resposta compartilhados e não são fabricados.
- [ ] Nomes localizados, conversões ausentes, relações nulas/ausentes e listas vazias são renderizados corretamente.
- [ Os controles de registro/inicialização de ] usam o fluxo de trabalho de qualificação com suporte relevante, não somente a associação de catálogo.
- [ ] diretivas de limitação e falha transitória são limitadas; credenciais e URLs assinadas são redigidas.
- [ ] A política de cache/exportação escolhida respeita as alterações de visibilidade, privacidade e licenciamento de conteúdo.

## Perguntas frequentes

**Um administrador pode chamar todos os sete pontos de extremidade?**
Não. As referências de API de função pública oferecem suporte a leituras de administrador para lista/detalhes de catálogo e lista/detalhes de LO. Os LOs relacionados, a associação ao curso do catálogo visível e a consulta de POST são somente do aluno.

**Escolher Admin na referência de API autoriza meu token existente?**
Não. Isso altera a referência de API exibida. O token/permissão/função efetiva ainda controla a solicitação real.

**Por que o POST é usado para uma leitura?**
Transportar filtros complexos em um corpo. Essa operação não cria um OA, inscreve um aluno ou mantém a consulta.

**Devo colocar os filtros de POST em data.attributes?**
Não. Use um objeto JSON plano com teclas pontilhadas literais, conforme mostrado na Seção 13. Insira a inclusão, a classificação e a paginação no URL.

**Posso consultar o catálogo em nome de qualquer aluno adicionando a userId?**
Não com esses caminhos. A semântica do aluno se refere ao aluno autenticado. Uma chamada de inventário do administrador não é equivalente à exibição desse aluno.

**Como obter todos os cursos em um catálogo?**
Use /learningObjects com filter.catalogIds, filter.loTypes=course e a sequência de solicitações de cursor. /catalogs/{id} são metadados de catálogo, não uma lista de conteúdo completa inserida.

**Por que os Programas de Aprendizado estão ausentes?**
Solicite learningProgram explicitamente e verifique filter.ignoreEnhancedLP, que é o padrão verdadeiro. Em seguida, verifique a publicação, o compartilhamento e a visibilidade do aluno.

**O tamanho máximo da página é 10 ou 100?**
Use 10 como o tamanho de página padrão, especialmente com `include`. Algumas solicitações de lista/consulta podem permitir até 100 sem `include`. Verifique o ponto final na referência da API do Swagger e teste a solicitação maior antes de usá-la. Os lotes de ID permanecem limitados a 10.

**Posso salvar o cursor final para buscar apenas os novos objetos de amanhã?**
Inicie uma nova verificação para cada execução agendada ou use um fluxo de trabalho de alteração/sincronização compatível. Um filtro de data de criação não fornece um registro completo de alterações ou exclusões posteriores.

**A associação=true significa que devo mostrar um botão Inscrever?**
Não por si só. Ele indica apenas que o curso pertence a um catálogo visível para o aluno. Verifique a disponibilidade da instância e o workflow de inscrição/qualificação suportado.

**Por que membership=false não retorna um erro de objeto ausente?**
O ponto de extremidade mapeia intencionalmente IDs de curso que não são membros, que estão ausentes ou que não são de outra conta como falsas, mantendo as chaves solicitadas sem revelar se um curso existe em outro lugar.

**Posso usar a operação de associação para um programa de aprendizado?**
Não. Aceita apenas IDs de curso públicos.

**Por que os campos de administrador e aluno diferem?**
Os modelos publicados são específicos da função. Por exemplo, o relacionamento de inscrição do OA e a duração são somente do aluno; adaptiveConfigs é somente do administrador na referência da API Swagger.

**Por que um LO ausente conhecido retorna 400?**
A API geralmente relata objetos ausentes ou invisíveis com HTTP 400. Inspect os detalhes da resposta e qualquer código; não confie somente no 404.

**Todos os erros são apenas erros e detalhes?**
Não. As formas de erro de referência e reais são diferentes. Manipular o status real e o código/título/origem ou meta diagnóstico de nível superior disponível e tolerar erros de gateway/não-JSON.

**Posso mostrar catálogos a visitantes anônimos do site usando um token de aluno?**
A referência pública diz explicitamente que as APIs do aluno não devem ser usadas como estão para acesso não conectado/compartilhado do usuário. Use um produto/fluxo de trabalho com suporte adequado e confirme os requisitos de licenciamento/segurança com o Adobe.

**O idioma ou sortLanguage traduz nomes de cursos?**
Não. O fluxo de trabalho do autor deve fornecer as traduções. Sua interface seleciona uma entrada localizedMetadata e aplica um fallback deliberado.

**Posso baixar todo o conteúdo de uma imagem retornada ou de uma URL de inicialização?**
Um URL retornado não tem permissão ampla para redistribuir conteúdo e alguns URLs de mídia/inicialização podem ser assinados ou temporários. Siga as regras de licenciamento e a API do conteúdo/player relevantes.

**A busca de sourceAlternateLOs conclui o LO de destino?**
Não. Ele descobre alternativas configuradas; a conclusão é um fluxo de trabalho separado de realização do aluno.

**O compartilhamento do catálogo e a criação do curso são configuráveis por meio dessas sete operações?**
Não. Eles leem dados de descoberta/consulta. Use a interface do administrador/autor relevante ou APIs compatíveis documentadas separadamente para alterações.

## Recursos adicionais

Continue desenvolvendo sua integração com estes recursos da Adobe Learning Manager:

- [Manual do desenvolvedor: autenticação, modelos de API, parâmetros e exemplos](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/integration/developer-manual).
- [Referência da API do Swagger por região](#test-in-the-swagger-api-reference). Selecione a função que corresponde ao seu aplicativo.
- [Adicionar e gerenciar usuários](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/admin/user-management/add-users-user-groups).
- [Configurar catálogos e compartilhamento](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/admin/catalogs).
- [Criar cursos e configurar instâncias](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/authors/courses).
- [Configurar gamificação](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/admin/gamification).

Em caso de erro persistente, entre em contato com o suporte da Adobe Learning Manager com o ponto de extremidade, as IDs de conta/registro afetadas, o status da resposta e os detalhes do erro ocultado. Nunca inclua tokens de acesso ou segredos de cliente.
