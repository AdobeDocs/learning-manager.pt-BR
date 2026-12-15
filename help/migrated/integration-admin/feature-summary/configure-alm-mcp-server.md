---
description: Configure o servidor MCP (Model Context Protocol) uma vez para sua organização, para que os assistentes de IA possam acessar com segurança o treinamento dos alunos.
jcr-language: en_us
title: Configurar o servidor Adobe Learning Manager MCP
exl-id: b5d2c08e-a11e-4f55-9ba5-a652a9575678
source-git-commit: a4a64151456fda9f995ce148b0c9142ea06b6736
workflow-type: tm+mt
source-wordcount: '2193'
ht-degree: 1%
---

# Configurar o servidor Adobe Learning Manager MCP

## Visão geral

A configuração tem duas etapas. Primeiro, crie um servidor MCP no Adobe Learning Manager. Em segundo lugar, conecte o servidor ao seu assistente de IA. Depois disso, os alunos se autenticam com o Adobe Learning Manager usando o assistente do AI e podem usar as ferramentas do MCP.

## Requisitos

* O servidor MCP é ativado para sua conta do Learning Manager. Entre em contato com o gerente de sucesso do cliente da Adobe ou o suporte da Adobe para ativá-la. Até lá, cada pedido retorna 403 Proibido.
* O servidor MCP é um recurso de sinalizador de back-end que está disponível apenas para contas de **nível Ultimate**.
* O administrador do seu assistente de IA tem permissão para adicionar e configurar conectores nessa plataforma.

## Como funciona

Um cliente MCP, como Claude ou ChatGPT, envia solicitações ao URL do servidor MCP junto com o token de acesso OAuth do aluno. Cada ferramenta é executada com as permissões do aluno que o token representa. Um aluno pode, portanto, fazer por meio do servidor MCP apenas o que já está autorizado a fazer no Adobe Learning Manager.

O servidor usa o fluxo de código de autorização OAuth 2.0. O assistente de IA autentica como um cliente confidencial com a ID do cliente e o Segredo do cliente de um aplicativo da Adobe Learning Manager. O servidor não oferece suporte ao Registro de Cliente Dinâmico OAuth.

## Criar um servidor MCP no Adobe Learning Manager

A criação de um servidor MCP configura um aplicativo OAuth e fornece o URL do servidor MCP, a ID do cliente e o Segredo do cliente.

1. Faça logon no Learning Manager como Administrador de Integração.
2. No menu de navegação, selecione **Servidores MCP**.
3. No canto superior direito, selecione **Criar**.

   ![](/help/migrated/integration-admin/feature-summary/assets/1.5-Integration-Administrator-Configure-ALM-MCP-server-image1.png)

4. Na página **Detalhes do Aplicativo**, insira o seguinte e selecione **Próximo**:

   * **Nome do Aplicativo:** insira até 50 caracteres, por exemplo, ALM para Claude. Os alunos veem esse nome quando autorizam a conexão, portanto, escolha um nome que reconheçam.
   * **Domínios de redirecionamento:** insira o domínio HTTPS de cada assistente do AI que será conectado, um domínio por linha. Por exemplo, digite https://claude.ai ou https://chatgpt.com. Não inclua o caminho de retorno de chamada ou os parâmetros de consulta. Esse campo é obrigatório.
   * **Descrição:** insira até 150 caracteres. Por exemplo, permite que os alunos usem o ALM de Claude.

5. Na página **Configuração de Ferramenta**, revise as ferramentas e as descrições que os assistentes de IA usam para decidir quando chamar cada ferramenta. Para alterar uma descrição, selecione **Ações** (**...**) > **Editar**. Para restaurar o padrão, selecione **Redefinir**. Depois, selecione **Próximo**.
6. Na página **Credenciais do Cliente**, copie a **URL do Servidor MCP**, a **ID do Cliente** e o **Segredo do Cliente**. Armazene-os com segurança. Você precisa deles para conectar seu assistente de IA.

O servidor MCP sempre tem o escopo do aluno, portanto não há escopos a serem selecionados.

Registre o domínio de cada assistente de IA que você planeja conectar.

| **Assistente de IA** | **Redirecionar domínio para registro** | **URL de retorno de chamada completo (referência)** |
|----|----|----|
| Claude | [https://claude.ai](https://claude.ai/) e [https://claude.com](https://claude.com/) | <https://claude.ai/api/mcp/auth_callback> |
| ChatGPT | [https://chatgpt.com](https://chatgpt.com/) | <https://chatgpt.com/connector/oauth/&lt;id>\> (O ChatGPT mostra a ID durante a configuração) |

>[!IMPORTANT]
>
>Insira apenas o domínio em **Domínios de Redirecionamento**, não a URL de retorno de chamada completa. Por exemplo, para o URL de retorno de chamada https://claude.ai/api/mcp/auth_callback, digite https://claude.ai. Para um URL de retorno de chamada do ChatGPT, como https://chatgpt.com/connector/oauth/\&lt;id\>, digite https://chatgpt.com. Os URLs de retorno de chamada completos na tabela são apenas para referência.

Um servidor MCP pode atender vários assistentes de IA se você listar todos os seus domínios de redirecionamento. Para revogar o acesso de um assistente sem afetar os outros, crie um servidor MCP separado para cada um. Todos os servidores usam o mesmo URL de servidor MCP.

Você precisa apenas da URL do servidor MCP. Claude e ChatGPT descobrem automaticamente os endpoints OAuth do Learning Manager. Para configuração manual, exiba [endpoints OAuth para o servidor MCP do Learning Manager](#oauth-endpoints-reference).

>[!AVAILABILITY]
>
>Clientes de IA compatíveis: o servidor Adobe Learning Manager MCP é compatível com ChatGPT e Claude. O Microsoft 365 Copilot não é compatível.


## Conectar o cliente MCP

O administrador do assistente de IA conecta o servidor MCP. As interfaces de cliente mudam com frequência. Se essas etapas não corresponderem mais, consulte a documentação do cliente.

>[!NOTE]
>
>Quando você faz uma pergunta sobre o conteúdo de aprendizado, o Adobe Learning Manager retorna o resultado por meio da ferramenta answer_learning_content_question. O cliente de IA usa seu próprio modelo de idioma, suas preferências, instruções do projeto e o texto da pergunta para compor a resposta exibida. Portanto, seu texto, formatação e nível de detalhe podem diferir de uma resposta à mesma pergunta no Adobe Learning Manager Learning Assistant. Esse é o comportamento esperado. O Adobe Learning Manager não controla a apresentação final do cliente AI.

Antes de começar, confirme se o servidor MCP está habilitado para sua conta e se você tem o URL do servidor MCP, a ID do cliente e o Segredo do cliente da seção anterior.

### Conectar Claude Pro ou Max

1. No Claude, vá para **Personalizar** > **Conectores**.
2. Selecione **Adicionar** (+) e selecione **Adicionar conector personalizado**.
3. Insira os detalhes do conector e selecione **Continuar**:

   * **Nome:** insira um nome que os alunos reconheçam, por exemplo, Adobe Learning Manager.
   * **URL do servidor MCP remoto:** insira a URL do servidor MCP na página Credenciais do Cliente, no formato [https://\[alm-host\]/v1/mcp](https://[alm-host]/v1/mcp).

4. Em **Autenticação**, mantenha **entrar agora**. Claude lê as configurações e marca as opções de correspondência de OAuth do Learning Manager como *Detectado*.
5. Em **Cliente OAuth**, selecione **Usar seu próprio cliente OAuth**. Cole a **ID do Cliente** e o **Segredo do Cliente**.
6. Selecione **Adicionar**. Claude abre a página de logon do Learning Manager. Depois que você faz logon, o conector é exibido como conectado.

>[!NOTE]
>
>Claude rotula o campo Segredo do cliente como opcional, mas o Learning Manager o exige. Se você deixá-lo vazio ou inserir um valor incorreto, o logon falhará com a mensagem “Falha na autorização”.

### Conectar Claude para equipes ou corporações

Somente um Proprietário da organização, ou um membro com uma função que possa gerenciar conectores, pode adicionar o conector. Os membros nunca veem a ID do cliente ou o Segredo do cliente.

1. No Claude, faça logon como proprietário da organização ou membro com permissão para gerenciar conectores.
2. Vá para **Configurações da organização** > **Conectores**.
3. Selecione **Adicionar**, passe o mouse sobre **Personalizado** e selecione **Web**.
4. Insira o nome e a URL do servidor MCP e defina a **Autenticação** e o **cliente OAuth** conforme descrito nas etapas 4 e 5 do procedimento anterior.
5. Selecione **Adicionar**.

O conector agora está disponível para sua organização. Cada membro seleciona **Conectar** e faz logon no Learning Manager com sua própria conta.

### Conectar ChatGPT para equipes ou corporações

1. Faça logon no ChatGPT como proprietário ou administrador do espaço de trabalho.
2. Na barra lateral esquerda, clique em **Plug-ins**.
3. Clique em **Adicionar** no canto superior direito e selecione **Criar Aplicativo MCP**.
4. Na janela **Novo Plug-in**, configure a conexão:

   * **Nome:** Adobe Learning Manager ou o nome pelo qual os alunos conhecem sua plataforma de aprendizado.
   * **Conexão:** mantenha a **URL do servidor** selecionada e insira [https://\[alm-host\]/v1/mcp](https://[alm-host]/v1/mcp)
   * **Autenticação:** OAuth

   ![](/help/migrated/integration-admin/feature-summary/assets/1.5-Integration-Administrator-Configure-ALM-MCP-server-image2.png)

5. Clique em **Configurações OAuth avançadas**. O ChatGPT descobre os endpoints OAuth do ALM automaticamente.
6. Em **Registro de cliente**, mantenha o **método de registro** definido como **Cliente OAuth definido pelo usuário** e insira a **ID de cliente OAuth** e o **segredo de cliente OAuth** da etapa 1.
7. Verifique a **URL de retorno de chamada** mostrada neste painel. Seu domínio, como https://chatgpt.com, deve estar listado nos **Domínios de redirecionamento** do servidor MCP. Não copie o caminho de retorno de chamada ou os parâmetros de consulta nesse campo.

   ![](/help/migrated/integration-admin/feature-summary/assets/1.5-Integration-Administrator-Configure-ALM-MCP-server-image3.png)

   **Os pontos de extremidade são descobertos automaticamente**

   Normalmente, você não precisa alterar os pontos de extremidade OAuth. Se o ChatGPT solicitar, use: URL de Autenticação [https://\[alm-host\]/oauth/o/authorize](https://[alm-host]/oauth/o/authorize), URL de Token [https://\[alm-host\]/oauth/token](https://[alm-host]/oauth/token), URL de Registro vazia, Recurso [https://\[alm-host\]/v1/mcp](https://[alm-host]/v1/mcp), aluno de escopo:write.

8. Selecione **Entendo e quero continuar** e clique em **Criar**.
9. Na janela **Conectar**, clique em **Continuar** e entre no ALM. A janela deve mostrar *Aprovado pelo administrador*.
10. Disponibilize o plug-in para os usuários de destino em seu espaço de trabalho.

    ![](/help/migrated/integration-admin/feature-summary/assets/1.5-Integration-Administrator-Configure-ALM-MCP-server-image4.png)

## Autenticação do usuário final

Depois que o administrador conclui a configuração, os alunos adicionam o conector do Adobe Learning Manager na lista de conectores do assistente do AI e selecionam Conectar. Isso abre a página de logon da Adobe Learning Manager. Depois que o aluno faz logon (por meio do SSO, se a conta o usar) e aprova o acesso, o assistente do AI é vinculado à conta do Adobe Learning Manager do aluno.

>[!NOTE]
>
>Se o navegador já tiver uma sessão ativa do Adobe Learning Manager, o assistente se conectará a esse usuário sem solicitar credenciais. Para se conectar como um usuário diferente, faça logoff do Adobe Learning Manager primeiro ou use uma janela privada do navegador.

A autenticação é uma etapa única. Se o acesso de um aluno for revogado ou sua sessão expirar, o assistente solicitará que ele faça logon novamente.

## Girar o Segredo do cliente ou revogar o acesso

Não é possível gerar novamente um Segredo do cliente. Para girá-lo:

1. Crie um novo servidor MCP, conforme descrito anteriormente neste artigo.
2. Atualize seu assistente de IA com a nova ID do cliente e o Segredo do cliente.
3. Em **Administradores de Integração** \> **Servidores MCP**, selecione **Ações** (**...**) \> **Excluir** do servidor antigo.

Os alunos devem fazer logon novamente depois de alternar.

Para desconectar um assistente do AI para todos os alunos, exclua seu servidor MCP da mesma página.

## Ferramentas disponíveis

O servidor MCP expõe as seguintes ferramentas. Todos eles são executados com as permissões do aluno conectado.

<table>
<colgroup>
<col style="width: 46%" />
<col style="width: 31%" />
<col style="width: 21%" />
</colgroup>
<thead>
<tr>
<th><strong>Ferramenta</strong></th>
<th><strong>O que ela faz</strong></th>
<th><strong>Exemplos de prompts</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td>search_learning_itemsread-only</td>
<td>Pesquisa no catálogo cursos, programações de aprendizado, certificações, ajudas de tarefa, medalhas, habilidades, catálogos e etiquetas. Filtros: tipo, estado do aluno, habilidade, tag, catálogo, formato de entrega, preço e idioma. Retorna até 10 resultados por página.</td>
<td>“Cursos de Python para iniciantes”<br />
“Treinamentos em sala de aula grátis em francês”</td>
</tr>
<tr>
<td>list_my_learning_enrollmentsread-only</td>
<td>Lista o aprendizado inscrito, em andamento e concluído do aluno, com estado, progresso e prazo final. O mais recente está inscrito primeiro por padrão.</td>
<td>“Em que estou inscrito?”<br />
“O que deve acontecer em breve?”<br />
“Meus treinamentos concluídos”</td>
</tr>
<tr>
<td>get_learning_objectread-only</td>
<td>Obtém detalhes completos de um curso, caminho de aprendizado, certificação ou ajuda de tarefa por ID, incluindo opcionalmente instâncias, habilidades e subitens.</td>
<td>“Conte-me mais sobre o segundo curso”</td>
</tr>
<tr>
<td>get_my_learning_profileread-only</td>
<td>Obtém o perfil ALM do aluno, incluindo a conta e o gerente.</td>
<td>“Quem é meu gerente no ALM?”</td>
</tr>
<tr>
<td>answer_learning_content_questionuses créditos de IA</td>
<td>Responde a perguntas sobre o assunto do curso usando o Assistente de aprendizado ALM, com base no conteúdo do curso com citações. Retorna uma ID de conversa que o assistente usa para perguntas de acompanhamento.</td>
<td>“Explique o TCP versus o UDP como abordado no meu curso sobre rede”</td>
</tr>
<tr>
<td>custom_learning_path</td>
<td>Fornece caminhos de aprendizado personalizados no Adobe Learning Manager personalizados para os objetivos, tópicos e necessidades de aprendizado de um aluno. Oferece suporte à geração de recomendações de curso, ao salvamento de um caminho de aprendizado selecionado na conta do aluno, à lista de caminhos de aprendizado salvos do aluno (lista de ações) e à obtenção de detalhes e cursos de um caminho de aprendizado salvo por sua ID (detalhes da ação). Ajuda os alunos a identificar conteúdo de aprendizado relevante para desenvolver habilidades e alcançar objetivos de aprendizado.</td>
<td>“Salve o caminho de aprendizado selecionado na minha conta.”</td>
</tr>
</tbody>
</table>

As conversas iniciadas por meio de answer_learning_content_question aparecem no relatório Conversas de IA do aluno, o mesmo que as conversas no Assistente de aprendizado do ALM.

## Limites

| **Limite** | Valor **1&rbrace;** |
|----|----|
| Resultados por página (pesquisa e inscrições) | Até dez. Use o cursor retornado para mais páginas. |
| taxa de answer_learning_content_question | 10 solicitações por minuto por aluno (intermitência de 5), com no máximo 2 em andamento de uma só vez |
| Versões de protocolo MCP com suporte | 2025-11-25, 2025-06-18, 2025-03-26 |
| Transporte | HTTP de fluxo contínuo, sem estado (somente POST; nenhum fluxo de eventos enviado pelo servidor) |

## Referência de endpoints OAuth {#oauth-endpoints-reference}

Claude e ChatGPT descobrem isso automaticamente. Eles estão listados aqui para clientes ou proxies que precisam inseri-los manualmente. Substitua \[alm-host\] pelo host no URL do servidor MCP (seu host de região ou domínio personalizado do ALM).

| Valor **1&rbrace;** | **URL** |
|----|----|
| URL do servidor MCP | [https://\[alm-host\]/v1/mcp](https://[alm-host]/v1/mcp) |
| URL de autorização | [https://\[alm-host\]/oauth/o/authorize](https://[alm-host]/oauth/o/authorize) |
| URL do token | [https://\[alm-host\]/oauth/token](https://[alm-host]/oauth/token) |
| Atualizar URL | [https://\[alm-host\]/oauth/token/refresh](https://[alm-host]/oauth/token/refresh) |
| Base do servidor de autorização | [https://\[alm-host\]](https://[alm-host]) |
| Recurso | [https://\[alm-host\]/v1/mcp](https://[alm-host]/v1/mcp) |
| Escopo | aluno:write |

## Solução de problemas

| **Sintoma** | **Causa e correção** |
|----|----|
| Redirecionamento não registrado durante o logon | O domínio de retorno de chamada do assistente de IA não está nos **Domínios de redirecionamento** do aplicativo. Adicione-o (por exemplo, <https://claude.ai>) e tente novamente. |
| O logon é bem-sucedido, então o assistente informa falha na autorização (cliente inválido) | O Segredo do cliente inserido no assistente não corresponde ao aplicativo. Copie-o novamente do ALM, verifique se há espaços extras e reconecte. |
| Todas as solicitações retornam 403 Proibido | O servidor MCP não está habilitado para sua conta. Entre em contato com o suporte de Adobe. |
| Conectado como usuário errado do ALM | O navegador já tinha uma sessão ALM. Desconecte-se, faça logoff do ALM (ou use uma janela privada) e conecte-se novamente. |
| “Limite de taxa excedido” da ferramenta de Perguntas e Respostas | O aluno excedeu o limite de taxa de perguntas e respostas. Aguarde um minuto e tente novamente. |
| O assistente pede para fazer logon novamente | O token do aluno expirou ou foi revogado. Clique em **Conectar** novamente. |
| Selecionar **Avançar** em **Configuração de Ferramenta** retorna 400 BAD_REQUEST com a mensagem “Não fornecer nenhum caminho ou parâmetros de consulta”. | Um valor em **Domínios de Redirecionamento** inclui um caminho de retorno de chamada ou parâmetros de consulta. Retorne aos **Detalhes do aplicativo** e insira apenas o domínio HTTPS de cada assistente do AI, como https://claude.ai ou https://chatgpt.com. Depois, selecione **Avançar** para continuar a instalação. |

## Perguntas frequentes

**Os alunos podem usar o servidor MCP sem um administrador configurá-lo?**
Não. Um administrador de integração deve criar um servidor MCP no Adobe Learning Manager (Etapa 1), pois o servidor MCP não oferece suporte ao registro de cliente dinâmico.

**Podemos usar nosso próprio domínio?**
Sim Se sua conta do Adobe Learning Manager tiver um domínio personalizado, use-o no lugar de [alm-host] em todas as URLs.

**Quais funções do ALM podem usar o servidor MCP?**
Qualquer usuário do Adobe Learning Manager pode se conectar. As ferramentas agem no contexto do aluno e as próprias verificações de permissão do ALM se aplicam a cada solicitação.
