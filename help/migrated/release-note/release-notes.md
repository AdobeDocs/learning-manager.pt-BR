---
description: Notas de versão do Adobe Learning Manager
jcr-language: en_us
title: Notas de versão do Adobe Learning Manager
contentowner: mmanuel
exl-id: ae9251b6-5326-42c2-881e-2ab3393d9e17
product_v2:
  - id: ed12e5b7-96e3-45e7-a17f-de222065ebcb
    internal-label: Learning Manager
source-git-commit: 3c6d3dec8801036d695bd80f9d862fbc79213b65
workflow-type: tm+mt
source-wordcount: '40498'
ht-degree: 55%
---
# Notas de versão do Adobe Learning Manager

<!--
<table>
 <tbody>
  <tr>
   <td><img src="assets/cp-prime-appicon-88x84.png"></td>
   <td>
    <p><a href="https://business.adobe.com/br/products/learning-manager/adobe-learning-manager.html">Adobe Learning Manager</a> was launched in August 2015. As part of our continuous improvement efforts to enhance the product, we have been rolling out regular updates. Read on to know the features enhanced/issues fixed in update releases.<br></p></td>
  </tr>
 </tbody>
</table>

-->

+++ Atualização 114: versão de 5 de dezembro de 2026 do Adobe Learning Manager

## Liberar destaques

A versão de dezembro de 2026 do Adobe Learning Manager apresenta gráficos e painéis de controle no Report Builder, integração com o Adobe Experience Manager Assets e recursos expandidos de envio de arquivos, incluindo envios para a equipe e o plano de avaliação. A versão também adiciona suporte ao E-mail Builder para e-mails no nível do curso e da instância, integração do Navegador de exame seguro para questionários, um servidor MCP (Model Context Protocol) para o Assistente do aluno e acesso controlado ao conteúdo de aprendizado sem exigir que os usuários façam logon.

O Live Hub agora oferece suporte a sessões de até 5.000 participantes, legendas ocultas multilíngues e uma interface localizada. O Live Hub agora está disponível para clientes do Ultimate, enquanto os canais estão disponíveis para todos os clientes.

## Recursos nesta versão

**Gráficos de Report Builder e painéis:** agora os administradores podem visualizar dados de relatório em Report Builder. Crie gráficos de número, linha, barra e pizza grandes e tabelas dinâmicas a partir de colunas de relatório, com agregação e filtragem em cada gráfico. Um painel de relatório contém gráficos criados a partir de um relatório. Um painel de controle personalizado combina gráficos de vários relatórios e suporta até 20 widgets. Os gráficos que pertencem a um relatório são compartilhados quando você compartilha o relatório. Não é possível exportar painéis.

[Saiba mais](/help/migrated/administrators/feature-summary/report-builder-visualization.md)

**Relatórios do Agente do Insights no Report Builder:** Os administradores podem abrir, revisar, editar e salvar uma resposta do Agente do Insights como um relatório de Report Builder e, em seguida, usar recursos de Report Builder, como assinaturas. Se parte de uma pergunta não puder ser expressa com campos Report Builder, o relatório lista essa parte como uma lacuna.

[Saiba mais](/help/migrated/administrators/feature-summary/insights-agent.md#create-report-insights-agent)

**Integração com o Adobe Experience Manager Assets:** os autores podem navegar e selecionar conteúdo de aprendizado aprovado e ativos de imagem do Experience Manager Assets sem sair do Adobe Learning Manager. Quando um ativo é alterado no gerenciador de ativos digitais, a atualização pode fluir para os cursos que o usam. Os autores veem apenas os ativos aos quais já têm acesso no Experience Manager Assets.

[Saiba mais](/help/migrated/integration-admin/feature-summary/aem-assets-integration.md)

**Aprimoramentos no envio de arquivos:** os módulos de envio de arquivos agora oferecem suporte ao seguinte:

* **Envios para a equipe:** os professores criam equipes de até 100 membros. Cada equipe envia um arquivo e a avaliação do professor se aplica a cada membro. Os professores gerenciam equipes na nova página **Gerenciamento de equipes**.

  [Saiba mais](/help/migrated/learners/feature-summary/submit-assignment-as-team.md)

* **Avaliações do Plano de Avaliação:** os autores definem um Plano de Avaliação, com perguntas objetivas que têm opções pontuadas e perguntas subjetivas que têm revisão escrita. Um plano de avaliação comporta até 100 perguntas.

* **Aprovação do professor ou conclusão automática:** os autores escolhem se um envio requer a aprovação do professor ou se é concluído automaticamente. Esta configuração é independente do plano de avaliação.

[Saiba mais](/help/migrated/administrators/feature-summary/team-submissions-and-rubrics.md)

**Servidor do Protocolo de Contexto Modelo para o Assistente de Aluno:** os alunos podem acessar o Learning Manager a partir de ferramentas que já usam, como ChatGPT, Claude e agentes personalizados, por meio de um servidor MCP (Protocolo de Contexto Modelo). Os administradores configuram o servidor no aplicativo do administrador de integração. Ele fornece pesquisa, inscrições em listas, obtenção de objeto de aprendizado, obtenção do perfil do usuário, resposta a perguntas de conteúdo de aprendizado e recursos personalizados do Caminho de aprendizado.

[Saiba mais](/help/migrated/integration-admin/feature-summary/configure-alm-mcp-server.md)

**O suporte de LTI para NRPS:** o Adobe Learning Manager agora lê atributos personalizados do aluno por meio do ponto de extremidade opcional Nomes e Serviços de Provisionamento de Função da Interoperabilidade das Ferramentas de Aprendizado. Ele também os lê a partir da solicitação de inicialização. Atributos como país ou cidade são armazenados em campos de perfil agrupáveis. Os parâmetros de inicialização precisam de um prefixo obrigatório para que o Adobe Learning Manager os reconheça. Alguns sistemas de aprendizado, como o Moodle, não oferecem suporte a esse ponto de extremidade. Saiba mais na documentação de integração.

[Saiba mais](/help/migrated/integration-admin/feature-summary/lti-support-for-nrps.md)

**Criador de e-mail para cursos e instâncias:** A experiência completa do Criador de e-mail agora está disponível para e-mails no nível do curso e da instância. Os administradores definem layouts e modelos de contas, e os autores personalizam os e-mails do curso e da instância enquanto herdam o layout e a formatação. Um modelo é vinculado ao layout mais próximo disponível, e você pode desvincular um modelo para editá-lo de forma independente. As configurações de **Banner** e **Assinatura** foram movidas da guia **Configurações**, que foi removida, para o **Layout global**. Se o E-mail Builder já estiver ativado para sua conta, você receberá essas alterações automaticamente.

[Saiba mais](/help/migrated/authors/feature-summary/customize-course-instance-emails.md)

**Integração do Navegador de Exame Seguro para questionários:** os administradores podem habilitar a integração no nível da conta e carregar um arquivo de configuração do Navegador de Exame Seguro (.seb) para definir restrições de avaliação. Os autores escolhem quais questionários exigem o navegador Safe Exam. Os alunos que tentarem fazer esse quiz serão solicitados a iniciar ou baixar o Navegador de exame seguro.

[Saiba mais](/help/migrated/administrators/feature-summary/safe-exam-browser.md)

**Aprimoramentos na experiência não conectada:** o Adobe Learning Manager apresenta o Catálogo Público, uma página de configuração centralizada que permite que os administradores gerenciem o acesso público ao conteúdo de aprendizado e controlem como as ofertas de aprendizado são descobertas por visitantes não conectados, mecanismos de pesquisa e assistentes de IA.

O conector Acesso a dados de treinamento (TDA), anteriormente disponível para Administradores de integração, foi descontinuado e sua funcionalidade agora está disponível em configurações do catálogo público.  Os administradores podem gerenciar os domínios com lista de permissões e a recuperação de dados, bem como os endpoints do serviço de pesquisa a partir da entrega de dados nas configurações do Catálogo Público.

**Como funcionam os catálogos públicos**

* Os administradores podem ativar o Catálogo público em Configurações avançadas, selecionar os catálogos a serem exibidos na academia pública e controlar como os mecanismos de pesquisa e os assistentes de IA descobrem páginas de aprendizado público. O Adobe Learning Manager também oferece suporte à descoberta por meio de mapas de site, arquivos robots.txt e dados estruturados gerados automaticamente. Exiba [Experiência não conectada](../administrators/feature-summary/non-logged-in-experience.md) para obter mais informações.
* Os autores podem criar e gerenciar conteúdo de aprendizado que pode ser disponibilizado por meio de catálogos públicos. Exiba [Criar um curso não conectado](/help/migrated/authors/feature-summary/non-logged-in-course.md) para obter mais informações.
* Os alunos podem explorar conteúdo de aprendizado disponível publicamente sem fazer logon e descobrir oportunidades de aprendizado relevantes por meio de mecanismos de pesquisa e assistentes de IA. Veja [Explorar cursos sem fazer logon](../learners/feature-summary/non-logged-in-course-learners.md) para saber mais.

**Virtual Coach:** o Virtual Coach é uma solução de treinamento e interpretação baseada em IA que permite que os alunos pratiquem conversas realistas no local de trabalho. Ele suporta nove idiomas e pode ser usado como uma ajuda de tarefa independente ou incorporado em um curso.

[Saiba mais](../authors/feature-summary/virtual-coach/what-virtual-coach-is.md)

**Live Hub:** o Live Hub agora está disponível para clientes do Ultimate e permanece na versão beta para clientes do Prime.

[Saiba mais](../administrators/feature-summary/billing-management.md)

**Suporte para até 5.000 participantes no Live Hub**: os autores agora podem selecionar uma capacidade de até 5.000 participantes ao adicionar um módulo de Sala de Aula Virtual. Para sessões grandes, o acesso à câmera, o compartilhamento de tela e a funcionalidade do quadro de comunicações são limitados a professores. As salas para sessão de grupo não estão disponíveis para essas sessões.

[Saiba mais](../getting-started-with-live-hub/create-a-live-hub-session.md#create-a-course-for-large-session-create-large-session)

**Legendas ocultas multilíngues no Live Hub**: os professores agora podem selecionar o idioma da legenda oculta nas **Configurações da sala**. Todos os participantes exibem legendas no idioma selecionado pelo professor.

[Saiba mais](../getting-started-with-live-hub/closed-captions-in-live-hub.md)

**Reserva de inscrição em grupo e gerenciamento de lista de espera:** os autores podem alocar vagas nos cursos de Sala de Aula e Sala de Aula Virtual para grupos de usuários específicos, definir datas de abertura de inscrições separadas para esses grupos e para todos os outros alunos e ativar a promoção automática de listas de espera com uma data limite.

[Saiba mais](../authors/feature-summary/courses.md#configure-enrollment-window-and-seat-allocation-for-a-classroom-course)

**Suporte para várias conexões de Zoom:** os administradores de integração podem configurar várias conexões de Zoom em uma única conta e atribuí-las a funções ou grupos de usuários específicos. Os autores selecionam entre as conexões disponíveis para eles ao criar ou editar uma sessão.

[Saiba mais](../integration-admin/feature-summary/zoom-connector.md)

**Canais:** canais geralmente estão disponíveis para todos os clientes.

[Saiba mais](../administrators/feature-summary/create-channels.md)

## Aprimoramentos nesta versão

**Faixas de edição e de identidade visual personalizadas do Caminho de Aprendizado:** os alunos podem remover tópicos ou cursos sugeridos em uma única etapa. Os administradores podem reposicionar a faixa Caminhos de aprendizado personalizados na página inicial do aluno por meio da página **Marcas**.

[Saiba mais](/help/migrated/administrators/feature-summary/customize-learner-homepage.md#add-reorder-homepage-strips)

**Citações do Caminho de Aprendizado no Assistente de Aluno:** As respostas agora citam o Caminho de Aprendizado que contém um curso de origem, junto com o curso. As respostas retiradas de uma ajuda de tarefa incluem um link para download.

[Saiba mais](/help/migrated/learners/feature-summary/learner-ai-assistant.md#learning-path-citations)

**Configurações do Assistente de IA:** o Assistente de Administrador oferece dois agentes, o Agente do Insights e o Agente do Conhecimento. O Assistente de aluno oferece três agentes: Agente de conhecimento, Agente de resposta e Agente de caminho de aprendizado. Você pode configurar cada agente individualmente.

[Saiba mais](/help/migrated/learners/feature-summary/learner-ai-assistant.md#configure-la-agents)

**Reenviar convites de sessão de sala de aula virtual:** administradores com permissão de edição de curso podem reenviar um convite de sessão da página de instância. A opção está disponível para sessões atuais e futuras.

[Saiba mais](/help/migrated/instructors/feature-summary/resend-session-invite.md)

**Presença automática nas exibições de gravação do Adobe Connect:** o Learning Manager marca a presença quando um aluno executa a gravação de uma sessão de sala de aula virtual perdida. Uma integração programada compara o tempo de exibição real com os critérios de conclusão definidos para a conta.

[Saiba mais](/help/migrated/integration-admin/feature-summary/track-attendance-through-adobe-connect.md)

**Alterações de cabeçalho de coluna em relatórios de Report Builder baixados:** Os cabeçalhos de coluna padrão em relatórios de Report Builder baixados agora incluem o nome do conjunto de dados. Por exemplo, o **Nome** do conjunto de dados do Objeto de Aprendizado aparece como **Objeto de Aprendizado - Nome**. Para colunas agregadas, o título também inclui a função, como **Contagem de Objeto de Aprendizado - ID**. Os títulos que usam um nome personalizado no campo **Alias** permanecem inalterados.

**Cursos com várias inscrições no widget de conformidade:** o widget de conformidade lista todas as instâncias de um curso com várias inscrições que um aluno deve concluir. Se uma instância tiver um prazo, as instâncias sem prazo serão ocultas.

[Saiba mais](/help/migrated/learners/feature-summary/multi-enrolled-learner-compliance-widget.md)

**Classificação de relevância na pesquisa de catálogo do administrador:** a pesquisa de catálogo no modo de exibição do administrador classifica os resultados por relevância. As correspondências exatas aparecem primeiro, seguidas pelas correspondências parciais.

[Saiba mais](/help/migrated/administrators/feature-summary/catalogs.md#search-catalogs)

**Desative um curso sem tornar um Caminho de Aprendizado inacessível:** Um curso desativado ou um Caminho de Aprendizado aninhado é removido do objeto de aprendizado de nível superior, que permanece aberto para novas inscrições.

[Saiba mais](/help/migrated/administrators/feature-summary/settings/basic-settings.md#retiral-impact-ho-lo)

**Sincronização de cancelamento de sessão do Adobe Workfront:** sessões canceladas no Adobe Workfront são transferidas para o Learning Manager através da migração. A migração adiciona uma coluna **Estado** opcional que aceita **Ativo** ou **Cancelado**.

[Saiba mais](/help/migrated/integration-admin/feature-summary/alm-workfront-cancellation.md)

**Limite de caracteres para nomes:** o campo de nome agora aceita até 255 caracteres, de até 63. O limite se aplica aos usuários adicionados na interface, por meio da importação de CSV, no autorregistro e como usuários externos. Os usuários existentes não são afetados. Nomes longos são abreviados em células de tabela, itens de lista suspensa e resultados de pesquisa. Passe o mouse sobre um nome abreviado para exibi-lo por completo.

[Saiba mais](/help/migrated/deployment-guide/user-setup.md#character-limit-username)

**Interface do Live Hub localizada e player de gravação**: o Live Hub agora exibe sua interface no idioma selecionado para o Adobe Learning Manager, com suporte para os mesmos 18 idiomas. O reprodutor de gravação é localizado com base no idioma do curso.

**Informações de blocos para cursos e caminhos de aprendizado:** quando os autores adicionam um curso ou caminho de aprendizado, a janela lista os cursos e caminhos de aprendizado existentes com informações de blocos, status de publicação e formato do curso, como ritmo individualizado, virtual, sala de aula ou mesclado.

[Saiba mais](/help/migrated/authors/feature-summary/create-learning-path.md). Consulte a etapa 24.

**URL de página não conectada para perfis de autorregistro:** cada perfil de autorregistro pode ter sua própria URL de menu compartilhável não conectada, incorporada ao Experience Builder. Os usuários que selecionarem **Inscrever-se** dessa URL serão adicionados ao perfil ao qual ela pertence.

[Saiba mais](/help/migrated/administrators/feature-summary/experience-builder/non-logged-in-menu-url-self-registration.md)

**Atributos personalizados do aluno em Interoperabilidade das Ferramentas de Aprendizado:** o Learning Manager lê atributos personalizados do aluno por meio do ponto de extremidade opcional Nomes e Serviços de Provisionamento de Função e da solicitação de inicialização. Alguns sistemas de aprendizado, como o Moodle, não oferecem suporte a esse ponto de extremidade.

[Saiba mais](/help/migrated/integration-admin/feature-summary/lti-support-for-nrps.md)

**Notificações do professor do quadro de discussão:** os clientes sem periféricos podem enviar aos professores e gerentes de coortes um resumo da atividade do quadro de discussão por meio da API.

[Saiba mais](/help/migrated/discussion-board-instructor-notifications.md)

**Webhooks para edições de professor em instâncias de objeto de aprendizado:** o webhook de modificação de instância de objeto de aprendizado agora também é acionado quando um professor edita uma sessão de sala de aula virtual.

[Saiba mais](/help/migrated/integration-admin/feature-summary/webhook-instructor-edits.md)

**Data do último acesso para inscrições no Caminho de Aprendizado:** você pode anexar metadados personalizados, como uma data de último acesso, a uma inscrição no Caminho de Aprendizado por meio da API.

[Saiba mais](/help/migrated/api-changes-dec-2026.md#last-access-date-lp-enrollment)

## Alterações de API

* **Pedidos de API de marcador e tratamento de conteúdo desativado:** os marcadores agora são retornados como os mais recentes primeiro e os marcadores para objetos de aprendizado desativados não são mais retornados. Nenhum ponto final, parâmetro ou atributo de resposta foi adicionado.

  [Saiba mais](/help/migrated/api-changes-dec-2026.md#bookmark-api-ordering-retired-content)

* **APIs para notificações do professor do quadro de discussão:** as novas APIs inscrevem os professores e gerentes de coortes nos quadros de discussão e controlam qual atividade aparece nos emails de resumo.

  [Saiba mais](/help/migrated/api-changes-dec-2026.md#api-discussion-board-instructors)

* **Suporte da API para instâncias com várias inscrições no aplicativo do aluno:** adicione o parâmetro `includeMultiInstanceEnrollments=true` opcional a `GET /enrollments` para incluir instâncias com várias inscrições. O padrão é `false`.

  [Saiba mais](/help/migrated/api-changes-dec-2026.md#api-multienrolled-instances-lc-widget)

* **Última data de acesso para inscrição em Caminhos de Aprendizado:** defina metadados personalizados em uma inscrição em um Caminho de Aprendizado com um token de administrador. Leia-o com um token de administrador ou aluno.

  [Saiba mais](/help/migrated/api-changes-dec-2026.md#api-last-access-date-lp-enrollment)

* **Tipo de trabalho de API de trabalho para exportações de Report Builder:** O novo tipo de trabalho `generateCustomReport` exporta um relatório de Report Builder salvo por ID de relatório. Os tipos de trabalho existentes, incluindo `generateQuizReport`, não foram alterados.

  [Saiba mais](/help/migrated/api-changes-dec-2026.md#api-job-report-builder-exports)

* **APIs para o conector do Zoom:** as novas APIs recuperam e gerenciam conexões do Zoom, salvam credenciais do Zoom e definem os grupos de usuários e funções personalizadas que podem usar uma conexão. As APIs usam autenticação baseada em sessão e exigem um logon do administrador de integração.

  [Saiba mais](../api-changes-dec-2026.md#apis-to-create-and-manage-the-zoom-connector)

## Alterações interruptivas nesta versão

### Fluxo de trabalho de exportação do conector do Salesforce para transcrição do aluno

A chave primária da tabela Transcrição do aluno (LT) no conector do Salesforce é atualizada para suportar vários cenários de inscrição. Esta é uma mudança inovadora que exige que os dados LT existentes no objeto do cliente do Salesforce sejam liberados com a versão de dezembro de 2026. A falha ao liberar os dados pode resultar em registros duplicados.

### Implementação do E-mail Builder para todos os clientes

O recurso Criador de e-mail, introduzido na versão de agosto de 2026, agora está sendo lançado para todos os clientes. Incentivamos os clientes a explorar o recurso em suas contas de sandbox ou de produção.

>[!NOTE]
>
> Depois que uma conta é migrada para o novo editor do E-mail Builder, ela não pode ser revertida para o editor de e-mail anterior. Se o E-mail Builder ainda não estiver ativado em sua conta de produção ou sandbox, entre em contato com seu Gerente de sucesso do cliente (CSM) ou Suporte do Adobe para obter assistência.

### Alterações de seleção de catálogo não conectadas causam quebras

A partir da versão de 5 de dezembro de 2026, o Adobe Learning Manager não exportará mais catálogos desativados por meio do conector TDA. Anteriormente, os clientes podiam usar catálogos desativados para criar experiências não conectadas.

Essa alteração afeta os clientes que usam catálogos desativados para experiências não conectadas. O conteúdo desses catálogos não estará mais disponível pelo conector TDA.

**Solução alternativa**: habilite todos os catálogos desabilitados usados para experiências não conectadas antes da versão de 5 de dezembro de 2026 para garantir o acesso contínuo ao seu conteúdo.

## Erros corrigidos nesta versão

**Redimensionamento de vídeo do módulo de atividade:** os vídeos do Vimeo ou YouTube inseridos em um módulo de Atividade não foram redimensionados quando o aluno alterou o tamanho da janela do navegador na Web. O vídeo exibia bandas pretas ao redor dele, ou os controles de vídeo estavam ocultos atrás da barra de ferramentas do player, até que o módulo fosse reaberto. Os alunos agora podem ver vídeos do módulo Atividade com a imagem completa e os controles visíveis em qualquer tamanho de janela.

**Status de conclusão do módulo SCORM 2004:** Os alunos que passaram pelo módulo SCORM 2004 (por exemplo, conteúdo criado no Storyline Articulado) às vezes eram registrados como aprovados, mas não concluídos. Como resultado, o curso e qualquer caminho de aprendizado associado permaneceram em andamento. Isso ocorreu quando o conteúdo relatou seus status aprovados e concluídos quase no mesmo momento. Os cursos e caminhos de aprendizado agora são movidos para Concluído assim que os alunos terminam todos os módulos necessários.

**Widgets AEM:** o widget Cursos e caminhos não mostrava cursos nos quais um aluno estava inscrito por meio de um caminho de aprendizado, mesmo quando a configuração de conta para mostrar todos os cursos inscritos estava ativada. Os alunos inscritos em uma programação de aprendizado viram poucos ou nenhum dos cursos esperados. Os alunos agora veem todos os cursos nos quais estão inscritos, incluindo os atribuídos por meio de um caminho de aprendizado.

**Autor:** na página Visão geral de cursos, programações de aprendizado, certificações e ajudas de tarefa, o catálogo padrão aparecia sob seu nome originalmente armazenado em vez do nome localizado. Isso afetou contas que foram criadas em um idioma diferente do inglês. Por exemplo, o campo Selecionar catálogos mostrava “Catálogo padrão” em vez de “Catálogo padrão”. O nome do catálogo padrão é exibido no idioma do usuário conectado, de acordo com a página Catálogos no Administrador.

**Relatórios:** os relatórios que filtraram um nome de grupo de usuários que contém caracteres que não sejam do inglês, como japonês, não puderam ser baixados e exibiram o erro “Não foi possível carregar a visualização, tente novamente”. A geração de relatórios agora usa codificação de caracteres UTF-8. Relatórios com filtros em grupos de usuários com caracteres diferentes do inglês em seus nomes agora são baixados com êxito.

**Relatórios:** no relatório de transcrição do aluno, a coluna Créditos estava em branco no curso, no caminho de aprendizado e nos níveis de certificação quando o relatório foi gerado sem informações no nível de módulo. Os créditos são calculados corretamente para todos os níveis, independentemente de os detalhes do nível de módulo serem incluídos no relatório.

**Geral:** erros de console apareceram quando os usuários acessaram fluxos de trabalho e recursos específicos do Adobe Learning Manager, como painéis sociais. Esses fluxos de trabalho agora são carregados sem erros do console.

**Caminhos de aprendizado:** na página Alunos de um caminho de aprendizado, a opção Cancelar inscrição estava disponível quando um curso filho ou caminho de aprendizado era selecionado. Selecioná-lo removeu a inscrição do aluno de todo o caminho de aprendizado em vez do curso individual. Cancelar inscrição agora fica desativado quando um curso secundário ou caminho de aprendizado é selecionado, o que é consistente com o comportamento das certificações.

**Habilidades:** as habilidades que foram excluídas continuaram a aparecer nos cartões de treinamento do aluno, no catálogo e nos resultados da pesquisa com um nome alterado, como “Geral Excluído”. As habilidades excluídas são excluídas onde quer que as habilidades sejam exibidas aos alunos. Os alunos agora veem apenas habilidades ativas.

**Caminhos de aprendizado:** os alunos não puderam enviar o formulário de feedback de Nível 1 após concluir um curso que faz parte de um caminho de aprendizado. A seleção de **Enviar** pareceu não fazer nada e nenhum erro foi exibido. Isso ocorria quando o feedback estava ativado para o curso, mas não para o caminho de aprendizado. Os alunos podem enviar feedback com base na configuração no nível do curso e qualquer falha de envio agora é relatada ao aluno.

**Modelos de email:** na página Modelos de Email, em Lembretes e atualizações, os canais de notificação de Aprendizado Externo às vezes apareciam como chaves de localização raw, como “notification.externalLearning::submissionApproved.name”. Esses canais são somente no aplicativo e não enviam email.Canais somente no aplicativo não aparecem mais na página Modelos de email.

**Presença e pontuação:** ao marcar presença em massa colando IDs de email, os emails contendo letras maiúsculas foram rejeitados com o erro “na linha número nulo não é um email válido de usuário para marcar presença” e nenhum aluno foi marcado como participado. As IDs de e-mail são correspondidas independentemente de letras maiúsculas e minúsculas, espaços extras ou duplicatas. As mensagens de erro agora mostram o número de linha correto. A presença em massa com IDs de e-mail coladas agora se comporta da mesma forma que a opção de upload de CSV.

**Construtor de Email:** as linhas em branco adicionadas entre parágrafos em um bloco de texto foram removidas quando o modelo foi salvo, visualizado ou enviado. Linhas em branco intencionais são preservadas. Os e-mails agora exibem espaçamento de parágrafo exatamente como foram criados no Email Builder.

**Aluno:** a formatação em negrito na seção Visão geral detalhada de um curso estava visível na visualização do autor e do administrador, mas desapareceu na exibição do aluno após a publicação. O texto em negrito é exibido aos alunos como criado e a formatação em itálico e sublinhado não é afetada.

**Cursos:** quando um autor editava um módulo existente para oferecer suporte a um tipo de entrega adicional, como alterar um módulo de Sala de Aula Virtual para Sala de Aula Virtual e Sala de Aula, a exibição do aluno continuava a mostrar o tipo de entrega anterior. As visualizações do administrador e do autor exibiram corretamente Mesclado. O tipo de entrega mostrado aos alunos é atualizado quando o módulo é editado. Os alunos agora veem o mesmo tipo de entrega que administradores e autores.

**Pesquisa:** quando um filtro de catálogo foi aplicado, os resultados da pesquisa não incluíam cursos nos quais o aluno foi inscrito indiretamente, como por meio de um caminho de aprendizado, um grupo ou uma atribuição de gerente. A pesquisa não retornou resultados, mesmo que os cursos estivessem disponíveis para o aluno. A pesquisa filtrada por catálogo agora inclui inscrições diretas e indiretas.

**Certificados personalizados:** quando um curso, caminho de aprendizado ou certificação foi excluído, sua associação com um modelo de design de certificado personalizado não foi removida. Como resultado, a exclusão do modelo falhou com o erro “Não é possível excluir este certificado, pois ele está anexado a um objeto de aprendizado ou instância”, mesmo que o objeto de aprendizado não existisse mais. As associações são removidas quando o objeto de aprendizado é excluído. Os administradores agora podem excluir modelos de certificado personalizados não utilizados sem erros.

**Funções personalizadas:** usuários com uma função personalizada configurada receberam o erro “Falha ao carregar arquivo de legenda” ao abrir a caixa de diálogo Revisar legendas para um arquivo de legenda gerado automaticamente (VTT). O download do arquivo funcionou como esperado e os usuários sem uma função personalizada não foram afetados. Os usuários com uma função personalizada podem abrir e revisar legendas geradas automaticamente.

**Códigos QR:** depois que a URL personalizada do aluno de uma conta foi atualizada, os códigos QR gerados para os cursos existentes continuaram a ser redirecionados para a URL configurada anteriormente. Os códigos QR para inscrição, conclusão e lista de alunos exportada usam o URL do aluno personalizado atual.

**Aplicativo móvel:** os módulos foram bloqueados entre tentativas, mesmo que os critérios de conclusão não tenham sido atendidos. Isso ocorria quando um aluno fechava um quiz no modo imersivo antes de concluí-lo. Os módulos não são mais bloqueados quando os critérios de conclusão não são atendidos. Os alunos agora podem tentar novamente o quiz.

**Acessibilidade do Live Hub:** as melhorias de acessibilidade abordam problemas relacionados a leitores de tela, navegação por teclado, legendas codificadas, contraste de cores e zoom e refluxo, melhorando a usabilidade para os participantes.

## Problemas conhecidos na versão

**A página de visão geral do curso mostra os detalhes da instância errada para cursos de várias instâncias**
A página de visão geral do curso pode mostrar o prazo, as sessões ou a contagem de inscrições de uma instância anterior em vez da instância ativa atual.

Isso pode ocorrer para cursos que têm duas ou mais instâncias ativas quando o visualizador não está inscrito no curso, por exemplo, quando um autor visualiza o curso como um aluno ou quando um aluno navega em um curso antes de se inscrever. Como resultado, os alunos podem ver um prazo que já passou ou uma sessão que já ocorreu ou foi cancelada. Os alunos inscritos veem os detalhes de sua própria instância e não são afetados. Uma correção está planejada para uma versão futura.

**As alterações feitas em um modelo de email de nível de curso também podem alterar o modelo de nível de conta**
Editar o curso - modelo de e-mail de autoinscrição no nível do curso também pode alterar o modelo no nível da conta.

Isso pode ocorrer quando as configurações de e-mail do curso são salvas pela primeira vez por um administrador cujo idioma da interface é diferente do idioma no qual o modelo de nível de conta foi personalizado. As edições subsequentes ao modelo de nível de curso também são aplicadas ao modelo de nível de conta. Uma correção está planejada para uma versão futura.

**A contagem de inscrição direta inclui inscrições no plano de aprendizado**
Na seção Alunos de um curso, os alunos inscritos por meio de um plano de aprendizado são incluídos na contagem de inscrição direta. No entanto, a dica de ferramenta no cartão Instâncias lista as inscrições no plano de aprendizado como indiretas.

A contagem e a descrição da dica de ferramenta estão inconsistentes. A dica de ferramenta será atualizada para corresponder à contagem em uma versão futura.

**Os vídeos do YouTube incorporados ao conteúdo do SCORM não são reproduzidos no Chrome**
Um vídeo do YouTube incorporado ao conteúdo do SCORM pode não ser reproduzido na experiência do aluno quando o conteúdo é aberto no Google Chrome.

Nenhuma correção está incluída nesta versão e o problema está sendo avaliado para uma versão futura.

**A página Autor no aplicativo do aluno não carrega mais cursos em telas de alta resolução**
Na página do autor no aplicativo do aluno, apenas os seis primeiros cursos são exibidos na exibição de grade em telas de alta resolução, e os alunos não podem carregar cursos adicionais.

Os cursos adicionais são carregados quando o aluno rola para a parte inferior da página. Em telas de alta resolução, o primeiro conjunto de cursos se ajusta totalmente à tela, portanto, não há nada para rolar e o próximo conjunto nunca é solicitado. Uma correção está planejada para uma versão futura.

**O relatório de quiz de Nível 2 exportado da interface do usuário contém menos linhas do que o relatório da API de Trabalho**
Quando um relatório de quiz de Nível 2 é exportado da interface do usuário, o arquivo exportado contém um número limitado de linhas, como 3.000 usuários. O mesmo relatório gerado por meio da API de trabalho inclui todas as linhas.

A exportação da interface do usuário tem um limite de linha inferior ao da API de trabalho. Isso está sendo tratado em uma versão futura. Use a API de trabalho para exportar o relatório completo enquanto isso.

O painel **e o relatório baixado do Excel são diferentes em um curso excluído**
Quando um curso é desativado e excluído, um relatório do painel que tem Mostrar dados para os valores atuais selecionados ainda lista o aluno como inscrito e concluído. O relatório do Excel baixado do mesmo painel não inclui os detalhes do aluno.

O painel e o relatório baixado não são consistentes para cursos excluídos. Uma correção está planejada para uma versão futura.

**Os nomes das colunas não estão localizados no CSV de Locais de Sala de Aula exportado**
Quando o idioma da interface do usuário é definido para um idioma diferente do inglês, o arquivo CSV exportado da página Locais de sala de aula exibe os nomes das colunas (a linha de cabeçalho) em inglês, e não no idioma selecionado.

Esse comportamento ocorre durante a exportação de Locais de sala de aula do perfil do administrador > Configurações > Locais de sala de aula. Embora os dados do local no arquivo sejam retornados corretamente, os cabeçalhos das colunas não são convertidos para corresponder ao local da interface do usuário escolhido pelo administrador. Como resultado, um administrador que trabalha em um local diferente do inglês vê os nomes de colunas em inglês em um ambiente localizado.

Somente a linha de cabeçalho é afetada; os dados do local subjacente no arquivo exportado não são afetados. Nenhuma correção está incluída nesta versão e o problema está sendo avaliado para uma versão futura.

**O professor não pode ingressar na Sala de Aula Virtual entre módulos**
Os professores não podem ingressar na sala de aula virtual ao tentar entrar em uma sala fora do horário agendado de seu módulo de curso atribuído.

O Adobe Learning Manager usa uma única sala de aula virtual para todos os módulos de um curso. Quando um professor inicia a sala, a sessão é associada ao módulo vinculado ao URL de ingresso desse professor. Qualquer solicitação de associação subsequente deve corresponder ao módulo ativo associado à sala. Se outro professor tentar ingressar usando o link de ingresso de um módulo diferente enquanto um módulo diferente estiver ativo, o acesso à sala será negado. Somente um módulo pode estar ativo na sala compartilhada por vez.

Esse comportamento é esperado na versão atual. As melhorias para permitir que os professores do curso ingressem na sala independentemente do módulo ativo estão planejadas para uma versão futura.

**O áudio é interrompido quando o microfone e o alto-falante diferem no macOS**
O áudio pode quebrar ou soar distorcido intermitentemente durante uma sessão de sala de aula virtual no macOS quando o microfone e o alto-falante selecionados forem dispositivos diferentes. Esse comportamento pode ocorrer quando diferentes dispositivos são usados para entrada e saída de áudio, como AirPods para o microfone e alto-falante integrado para reprodução. Como cada dispositivo introduz seu próprio atraso de áudio, o cancelamento de eco é menos eficaz e a supressão de ruído de fundo pode, ocasionalmente, identificar incorretamente partes da fala como ruído. Isso pode resultar em breves interrupções de áudio. O problema é mais perceptível quando a voz do alto-falante é capturada em um volume baixo, como quando o microfone é posicionado mais longe.

Esta é uma limitação de plataforma conhecida e não é específica do Adobe Learning Manager. Um comportamento semelhante foi observado em outros aplicativos de conferência. Nenhuma correção está incluída nesta versão e o problema está sendo avaliado para uma versão futura.

Use o mesmo dispositivo para microfone e alto-falantes para evitar esse comportamento.

**O vídeo compartilhado congela no Chrome após perder o foco**
Quando um professor compartilha uma janela do Chrome reproduzindo um vídeo e depois muda o foco para longe dele, os participantes podem ver o conteúdo compartilhado congelado ou exibir uma tela preta. O vídeo continua a ser reproduzido localmente para o professor, mas os participantes remotos podem não ver a atualização de conteúdo enquanto a janela compartilhada estiver fora de foco. O comportamento varia de acordo com o sistema operacional:

* No Windows, os participantes veem uma tela preta.
* No macOS, os participantes veem a última quadro de vídeo exibida.

A reprodução de vídeo para participantes geralmente reinicia quando o foco retorna à janela do navegador compartilhado.

Esta é uma limitação do navegador e do sistema operacional e não é específica do Adobe Learning Manager. Nenhuma correção específica do produto está disponível para esta versão.

Mantenha a janela do navegador compartilhado em foco ao apresentar o conteúdo do vídeo. Evite alternar de volta para a janela Sala de aula virtual durante a reprodução.

**Os alunos podem ingressar em uma sessão do Live Hub antes da janela de 15 minutos permitida usando uma URL direta**
No Adobe Learning Manager, os alunos podem ingressar em uma sessão do Live Hub pelo portal somente em 15 minutos após a hora de início agendada. No entanto, os alunos com um URL de sessão direta, como um compartilhado por um professor, podem ingressar na sessão antes, desde que estejam conectados à Adobe Learning Manager. Essa é uma limitação conhecida e pode ser resolvida em uma versão futura.

**O professor não pode ingressar em um módulo que já está em uso**
Quando os professores tentam iniciar dois módulos do curso que usam a mesma sala de aula virtual ao mesmo tempo, apenas o primeiro professor pode entrar com sucesso na sala.

O Adobe Learning Manager usa uma única sala de aula virtual compartilhada para uma instância do curso. Quando o primeiro professor entra na sala, a sala é associada ao módulo desse professor. As solicitações de junção adicionais são validadas em relação ao módulo ativo. Se outro professor tentar ingressar usando um link de módulo diferente, o acesso será negado. Como resultado, as sessões simultâneas ministradas por instrutor não podem ser conduzidas na mesma instância do curso usando módulos separados que compartilham uma sala.

Esse comportamento é esperado na versão atual e é consistente com a arquitetura da sala existente. A funcionalidade está sendo revisada para aprimoramento futuro com base no feedback do cliente.

**O modo de tela cheia não funciona no Firefox no iPad**
Quando os participantes acessam uma sessão de Hub ao vivo usando o navegador Firefox em um iPad, selecionar o botão Tela cheia não alterna a sessão para o modo de tela cheia. A sessão permanece na visualização padrão do navegador em vez de ser expandida para preencher a tela.

Essa é uma limitação conhecida do navegador, específica para o Firefox no iPad. A funcionalidade de tela cheia não está disponível nesta combinação de navegador e dispositivo. Essa é uma limitação conhecida e pode ser resolvida em uma versão futura.

**Limitações de qualidade de legendas no Live Hub**

As legendas do Live Hub podem ter níveis variáveis de precisão entre os idiomas compatíveis. A qualidade da legenda depende do idioma e pode afetar a precisão do texto gerado durante as sessões ao vivo.

O Adobe Learning Manager oferece suporte a legendas ativas em vários idiomas, com taxas de erro de palavras variáveis (WER). A precisão da legenda difere entre os seguintes idiomas:

| Taxa de erro | Qualidade da legenda | Idiomas |
|---|---|---|
| Até 5% | Boa precisão | inglês, espanhol, japonês, alemão, italiano, coreano, português |
| Superior a 5 % e inferior a 10 % | Pequenas imprecisões | francês, holandês, russo, turco, chinês, sueco, finlandês |
| 10% e acima | Precisão reduzida | Norueguês, dinamarquês |

Essa é uma limitação conhecida na versão atual. Aprimoramentos para melhorar a precisão e a qualidade da legenda nos idiomas compatíveis estão planejados para uma versão futura.

+++

+++Atualização 113: versão de 27 de outubro de 2026 do Adobe Learning Manager

## Aprimoramentos nesta versão

Integração com o Go1: a integração com o Go1 no Adobe Learning Manager foi aprimorada para tornar o controle da conclusão do curso mais confiável. As conclusões do Go1 dos alunos agora são gravadas com precisão, mesmo que eles deixem o reprodutor do curso logo após a conclusão. Esta correção ajuda a garantir que as transcrições do aluno e os relatórios do administrador permaneçam completos e atualizados. Nenhuma configuração é necessária e os cursos Go1 existentes continuam funcionando como antes. [Saiba mais](/help/migrated/integration-admin/feature-summary/go1-webhooks.md).

## Erros corrigidos

**Dispositivo móvel:** em iPhones usando o iOS Safari, iniciar um curso na orientação retrato do catálogo ou pesquisar CTA exibiu o prompt “Gire seu dispositivo”. O prompt permaneceu mesmo depois de girar para paisagem, impedindo o início do curso. Esse problema foi corrigido e o reprodutor agora se recupera ao girar e inicia o curso conforme esperado.

**Aluno:** Os alunos não puderam enviar arquivos do Excel, do PowerPoint, de vídeo, ZIP e outros tipos em módulos de Envio de Arquivos e receberam um erro genérico. Esse problema foi corrigido e os alunos agora podem carregar e enviar esses tipos de arquivo conforme esperado.

**Modelo de email:** os emails de convite do calendário exibiam um corpo em branco e uma descrição vazia do evento .ics quando os modelos de sessão eram desvinculados do Layout Global. Esse problema foi corrigido e os modelos desvinculados agora exibem os detalhes da sessão e o conteúdo do layout configurados no email e na descrição do evento do calendário, conforme esperado.

+++

+++Atualização 112: versão de 30 de setembro de 2026 do Adobe Learning Manager

## Recursos nesta versão

**Treinador virtual:** o Treinador virtual é uma solução de treinamento viabilizada por IA no Adobe Learning Manager que ajuda os alunos a desenvolverem habilidades por meio de cenários realistas de interpretação de funções, feedback personalizado e prática sob demanda antes de aplicar essas habilidades em situações reais. [Saiba mais](/help/migrated/authors/feature-summary/virtual-coach/what-virtual-coach-is.md).

**Compartilhamento de vagas:** o compartilhamento de vagas permite que uma conta compartilhe uma parte de suas licenças licenciadas com outra conta, permitindo que os alunos da conta receptora acessem o Adobe Learning Manager usando as vagas compartilhadas. O compartilhamento de vagas está disponível apenas para contas do Ultimate; as contas do Prime não podem compartilhar nem receber vagas e as contas faturadas por cartão de crédito estão no plano do Prime por padrão. As contas de avaliação são uma exceção e podem receber licenças compartilhadas de uma conta do Ultimate. Durante um relacionamento de compartilhamento de licença ativo, a conta de avaliação recebe acesso a recursos de nível mais avançado. [Saiba mais](/help/migrated/administrators/feature-summary/tiering-seat-sharing.md).

**Aprimoramentos no Learning Path Agent:** agora o Learning Path Agent fornece mais flexibilidade para criar e refinar programações de aprendizado personalizadas antes de salvá-las.

* **Criar mais programações de aprendizado:** Os alunos agora podem criar até 20 programações de aprendizado, o que aumentou em relação ao limite anterior de 10.
* **Refine um caminho antes de salvar:** os alunos podem pedir ao agente em linguagem natural para adicionar, remover ou substituir cursos antes de salvar um caminho de aprendizado. O agente atualiza apenas o curso solicitado, mantendo o restante do caminho inalterado, permitindo que os alunos continuem refinando o caminho até atender às suas necessidades.
* **Tratamento aprimorado de caminhos de aprendizado completos:** um caminho de aprendizado pode conter até cinco cursos. Se um aluno pedir para adicionar outro curso a um caminho completo, o agente solicita que escolha um curso existente para substituir.
* **Orientação mais inteligente para alterações de curso:** se a solicitação de um aluno não for clara, o agente solicitará esclarecimentos antes de modificar o caminho. Se um curso de substituição adequado não estiver disponível, o agente explica a limitação e recomenda a alternativa correspondente mais próxima.

[Saiba mais](/help/migrated/learners/feature-summary/learning-path-agent.md).

**Relatório de Registro de Auditoria do Administrador:** o Relatório de Registro de Auditoria do Administrador fornece um registro histórico das alterações de configuração para que você possa determinar:

* Quem fez a alteração
* Quando a alteração foi feita
* A configuração anterior à alteração
* Qual é a configuração após a alteração

O relatório abrange as alterações feitas em:

* Noções básicas
* Avançado
* Integrações

Este relatório também pode ser gerado pela API de trabalho. Consulte [Relatório de registro de auditoria do administrador](/help/migrated/administrators/feature-summary/reports.md#adminaudittrailreport) e [API de trabalho para o Relatório de registro de auditoria do administrador](/help/migrated/api-changes-sep-2026.md#apiaudittrailreport)

## Aprimoramentos nesta versão

### Agente de insights

Foram feitos dois aprimoramentos ao Agente do Insights. São eles:

* **Suporte à terminologia do produto:** se o administrador tiver personalizado termos padrão usando a Terminologia do Produto em Configurações > Geral, o Agente do Insights reconhecerá e usará esses termos em vez da terminologia padrão. Por exemplo, se sua organização renomeou Curso para Capítulo, você pode perguntar “Quantos capítulos foram concluídos no mês passado?” O Agente do Insights interpreta o termo personalizado e usa “capítulo” nos cabeçalhos de resposta e coluna.

* **Inscrição no curso, excluindo a lista de espera por padrão:** Para consultas de inscrição direta e indireta sem filtros, a contagem de inscrições diretas inclui alunos com um status Aguardando, mesmo que eles estejam na lista de espera e não participem ativamente. Por padrão, o painel Abordagem não indica que os alunos da lista de espera estão incluídos na contagem. Os alunos em lista de espera são excluídos somente quando o administrador solicita explicitamente a exclusão, caso em que a regra aplicada é divulgada.

[Saiba mais](/help/migrated/administrators/feature-summary/insights-agent.md).

### Certificado personalizado - Certificado Designer

Quando uma medalha era adicionada a um design de certificado, o sistema de geração de certificados oferecia suporte apenas ao campo de medalha baseada em texto. Como resultado, a imagem da medalha do aluno estava ausente ou era exibida incorretamente no PDF gerado. Com essa correção, o sistema agora reconhece o alocador de espaço de imagem da medalha e a substitui pela imagem da medalha obtida do aluno, preservando a posição e o tamanho configurados no designer do certificado.

## API

* **API para acesso ao catálogo de objetos de aprendizado:** A API de acesso ao catálogo de objetos de aprendizado permite determinar se um ou mais objetos de aprendizado estão diretamente acessíveis a um aluno por meio de um catálogo atribuído. Use a resposta para controlar os elementos de interface relacionados à inscrição. Por exemplo, exiba a opção Inscrever-se somente quando o acesso direto ao catálogo for confirmado, permitindo que os alunos visualizem a página do curso independentemente do acesso ao catálogo.
Saiba mais.

* **API de trabalho para o Relatório de Registro de Auditoria do Administrador:** Esta API é usada para trabalhar com trabalhos de relatório de Registro de Auditoria — criando um trabalho que gera um relatório de Registro de Auditoria de Alteração de Configuração para um determinado intervalo de datas e um conjunto de tipos de configuração.

[Saiba mais](/help/migrated/api-changes-sep-2026.md).

## Correções

**Instância do Caminho de Aprendizado:** as datas de início e término do Caminho de Aprendizado (LP) eram exibidas incorretamente quando o fuso horário da instância do LP era diferente do fuso horário do sistema ou do navegador do administrador. A edição de datas fez com que a Data de Início exibisse o dia errado do calendário e o mesmo problema de conversão de fuso horário afetou os alertas de notificação no calendário.

**Aplicativo móvel:** o reprodutor não foi redimensionado corretamente no Safari e Edge quando os alunos alternaram entre as orientações paisagem e retrato, resultando em problemas de exibição, como uma linha branca na seção Visão geral e impedindo o acesso ao sumário e às notas.

**Gamificação:** os alunos não recebiam pontos de gamificação ao revisitar um curso concluído na seção Marcadores.

+++

+++Atualização 111: versão de 31 de agosto de 2026 do Adobe Learning Manager

## Aprimoramentos nesta versão

**Widget Salvo por mim**

* **Administrador:** os administradores podem colocar o widget Salvo por mim em uma página para que os alunos possam encontrar facilmente o conteúdo marcado. Isso permite que os alunos retornem aos cursos salvos anteriormente sem precisar pesquisá-los ou navegar até eles novamente. Saiba mais sobre o widget [Salvo por mim](/help/migrated/administrators/feature-summary/experience-builder/add-a-widget.md#bookmark-widget).

* **Aluno:** o widget **Salvo por mim** mostra cursos, programações de aprendizado, certificações e ajudas de tarefa que você marcou para mais tarde. Use esse widget para acessar rapidamente o conteúdo salvo em um só lugar, sem precisar pesquisar o catálogo novamente. Saiba mais sobre o widget [Salvo por mim](/help/migrated/learners/feature-summary/saved-by-me-widget.md).

**Cor do tema do canal:** ao criar um canal, você tem mais cores do tema do canal para escolher. As cores do tema são contextualmente aplicadas para destacar o contraste após a seleção. Quando você seleciona uma cor de tema para o canal, a cor selecionada é aplicada à interface do canal e é projetada para manter o contraste com miniaturas e texto do canal. Uma cor padrão é atribuída automaticamente quando você cria um canal, mas é possível escolher uma cor diferente nas opções disponíveis a qualquer momento.

**Miniaturas de vídeo:** agora o aluno pode identificar rapidamente um vídeo por seu bloco, que, por sua vez, exibe uma miniatura para ajudar a identificar seu conteúdo rapidamente. Se o vídeo de origem não fornecer sua própria imagem em miniatura, o Adobe Learning Manager gerará uma automaticamente usando a cor do tema do canal, um padrão abstrato e o título do vídeo.

**Canais:** a opção de navegação Canais é visível para os alunos somente quando pelo menos um canal foi criado, contém pelo menos um vídeo de sua origem e está marcada como Visível para os alunos. Saiba mais sobre [Canais](/help/migrated/administrators/feature-summary/create-channels.md).

## Erros corrigidos

**Componente do Adobe Experience Manager:** após atualizar para o pacote do Site de Referência da Adobe Learning Manager v2.0.1, o painel Notificações não foi carregado quando os usuários clicaram no sino de notificações. O carregador continuou girando indefinidamente, impedindo que as notificações fossem exibidas. O problema também causou chamadas repetidas ao endpoint /userNotifications, resultando em respostas HTTP 429. O fluxo de trabalho de carregamento de notificação foi corrigido para evitar solicitações excessivas de API e resolver o problema de carregamento. As notificações agora são carregadas corretamente, e o painel é aberto conforme esperado sem limitação desnecessária da API.

**Aplicativo móvel do Adobe Learning Manager > Caminho de aprendizado:** os cursos concluídos em um caminho de aprendizado no aplicativo móvel do Adobe Learning Manager eram exibidos incorretamente com um indicador amarelo e um ponto vermelho, mesmo que o status estivesse marcado como concluído. Essa inconsistência visual ocorreu somente nos cursos dentro dos Caminhos de aprendizado, enquanto os módulos concluídos eram exibidos corretamente. A lógica do indicador de status foi corrigida para os cursos do Caminho de Aprendizado no aplicativo móvel. Os cursos concluídos agora exibem o indicador de conclusão verde correto. Isso garante uma experiência consistente de conclusão no aplicativo móvel e no navegador de desktop.

+++


+++Atualização 110: versão de 16 de agosto de 2026 do Adobe Learning Manager

## Liberar destaques

A versão de agosto de 2026 do Adobe Learning Manager oferece avanços significativos em aprendizado personalizado, IA, relatórios e integrações.

O gradiente repleto de recursos adiciona pontuação ponderada e agrega o cálculo de aprovação/reprovação aos cursos, dando às organizações uma medida precisa e configurável do desempenho do aluno, além do rastreamento da conclusão simples.

No plano de IA, o Assistente de IA para alunos recebe resumos de cursos, comparação de objetos de aprendizado, respostas do Adobe Experience League e consultas de conteúdo de terceiros dos catálogos Go1 e LinkedIn Learning, um novo agente do Caminho de aprendizado orienta os alunos por meio de uma conversa para gerar automaticamente um caminho de aprendizado sequenciado personalizado e o Agente do Insights traz a consulta de linguagem natural para os relatórios do administrador. Todos os recursos de IA são regidos por um novo sistema de créditos Gen AI na página Faturamento, fornecendo aos administradores limites de uso por recurso e alertas de consumo.

O gerenciamento de conteúdo é fortalecido com um criador de modelos de e-mail baseado em componentes WYSIWYG, uma estrutura de pastas de conteúdo hierárquico com acesso baseado em funções, um recurso de aprendizado externo para enviar e aprovar treinamento fora da plataforma e um novo recurso de canais que agrega conteúdo de vídeo de páginas da Web corporativas e páginas de conferência.

Saiba mais sobre as [Novidades do lançamento do Adobe Learning Manager em agosto de 2026](/help/migrated/whats-new.md).

## Alterações interruptivas na versão

### Recurso de aprendizado externo: novas colunas na transcrição do aluno

Eles adicionam campos personalizados de Aprendizado externo específicos da conta ao relatório LT. No LT do administrador, novas colunas de campo personalizado são adicionadas ao final; no LT do aluno, o nome do aprendizado externo e o comentário de conclusão são inseridos perto dos campos relacionados do módulo e do revisor, com os campos personalizados restantes adicionados no final.

Saiba mais sobre as [alterações de relatórios na versão de agosto de 2026 do Adobe Learning Manager](/help/migrated/reporting-changes-august-2026.md).

### ID de treinamento raiz para certificações na transcrição do aluno

Isso adiciona uma nova coluna ID de treinamento raiz ao LT de administrador e ao LT de aluno. A coluna aparece no final do relatório e ajuda a identificar o contexto de certificação pai do registro do aluno.

Saiba mais sobre as [alterações de relatórios na versão de agosto de 2026 do Adobe Learning Manager](/help/migrated/reporting-changes-august-2026.md).

### Alinhamento do formato de data-hora do Webhook com a transcrição do aluno

Isso padroniza os valores de data-hora do objeto de dados do webhook para precisão de minuto. Os segundos são sempre emitidos como 00, alinhando os carimbos de data/hora do webhook com o formato de relatório LT.

Saiba mais sobre as [alterações de relatórios na versão de agosto de 2026 do Adobe Learning Manager](/help/migrated/reporting-changes-august-2026.md).

### Coluna de espessura na transcrição do aluno

Uma coluna Espessura é adicionada ao relatório LT para módulos em cursos habilitados para Gradebook. Isso expõe o peso do módulo diretamente na saída do relatório.

Saiba mais sobre as [alterações de relatórios na versão de agosto de 2026 do Adobe Learning Manager](/help/migrated/reporting-changes-august-2026.md).

### Detalhes do autor do curso compartilhado na API learningObjects

Os detalhes atualizam a resposta do OA da API learningObjects para cursos compartilhados, de modo que as contas de recebimento não mostrem mais o administrador de aceitação como autor. Somente os detalhes do autor externo original são expostos em contas entre parceiros; o comportamento da conta principal permanece inalterado.

### Detecção de intenção no Agente do AI Orchestrator

O Agente do AI Orchestrator move a detecção de intenção para solicitações de consulta única para o orquestrador e remove os alternadores manuais da Interface do usuário. O roteamento de consultas pode mudar entre os fluxos de Perguntas e Respostas e PLP, dependendo da intenção detectada.

## Erros corrigidos na versão

**Transcrição do aluno:** as datas no Relatório de transcrição do aluno eram usadas para registrar 00 por segundos, enquanto no webhook os segundos apareciam como deveriam - em dois dígitos. Esse problema foi corrigido. A transcrição do aluno agora também mostra corretamente os segundos de dois dígitos.

**Instância:** quando uma sessão Microsoft Teams ou Adobe Connect VC foi cancelada na página da instância, alguns detalhes da sessão associada permaneceram após uma atualização da página. Esse problema foi corrigido e as sessões canceladas agora removem corretamente todos os detalhes associados, incluindo as configurações do organizador de equipes e de desvio da sala de espera e o professor primário do Connect.

**API:** um problema em um fluxo de trabalho automatizado do AWS fez com que solicitações repetidas de download para a API HTTP do CMS usassem URLs codificadas incorretamente, resultando em erros HTTP 500 intermitentes e grandes volumes de tráfego inválido. O fluxo de trabalho foi atualizado para codificar corretamente espaços e outros caracteres especiais em URLs de solicitação de download. Como resultado, as solicitações de download de ativos da conta são processadas com êxito, reduzindo erros e aumentando a confiabilidade da recuperação automatizada de ativos.

**Aluno:** um problema fez com que a formatação em itálico aplicada na seção Visão geral detalhada de um curso fosse exibida corretamente durante a criação, mas não na página de visão geral do curso voltada para o aluno após a publicação. A lógica de renderização foi atualizada para preservar a formatação em itálico do texto quando o conteúdo do curso é publicado. Como resultado, os itálicos aplicados na seção Visão geral detalhada são exibidos de forma correta e consistente para os alunos na página de visão geral do curso publicado.

**Certificações personalizadas:** a visualização do certificado exibiu um fundo branco quando uma imagem de SVG foi carregada como fundo do certificado para um certificado de conquista. O processo de renderização da visualização do certificado foi atualizado para oferecer suporte e exibir corretamente as imagens de fundo de SVG carregadas. Como resultado, as visualizações do certificado agora renderizam o plano de fundo do SVG configurado conforme esperado, fornecendo uma representação precisa do certificado final.

**Autor:** a geração de arquivos VTT para vídeos interativos longos pode sofrer atrasos significativos, com tempos de processamento excedendo duas horas para alguns carregamentos. Esse problema foi investigado e otimizado para melhorar o desempenho e a confiabilidade da geração de VTT para arquivos de vídeo grandes. Como resultado, os arquivos VTT agora são gerados com mais eficiência, fornecendo um fluxo de trabalho de legendas mais rápido e consistente para uploads de vídeo interativo.

**API:** alguns registros de conclusão de aluno não estavam sendo retornados pela API de Exportação de Relatório, mesmo que os dados de conclusão existissem no back-end, correspondessem ao intervalo de datas especificado e aos filtros de grupo de usuários e atendessem a todos os critérios de relatório. O processo de exportação de relatório para conclusões do aluno em várias tarefas e na lógica de recuperação de dados foi aprimorado para garantir que os registros de conclusão qualificados sejam incluídos consistentemente nas exportações de API. As respostas da API de exportação de relatório agora retornam dados completos de conclusão do aluno para usuários cujos carimbos de data de conclusão estão dentro do intervalo de datas e do escopo do filtro solicitados, fornecendo resultados de relatórios mais precisos e confiáveis.

**Webhook:** quando um aluno se inscreveu em uma sessão que foi cancelada posteriormente, a inscrição em outra sessão do mesmo curso não acionava um novo evento de inscrição no webhook, a menos que o aluno fosse cancelado pela primeira vez na sessão cancelada. Isso fez com que os sistemas downstream perdessem atualizações de registro válidas para instâncias canceladas ou concluídas anteriormente. O fluxo do webhook foi atualizado para que um novo evento de inscrição seja acionado quando um aluno se inscrever em outra sessão do mesmo curso após a sessão anterior ser cancelada ou concluída, garantindo que a atividade de inscrição seja relatada de forma consistente.

**API:** as solicitações da API do administrador para caminhos de aprendizado que incluíam muitos dados relacionados (como instâncias, inscrições, recursos e graus) sofreram uma degradação significativa no desempenho, com os tempos de resposta aumentando dos típicos cinco para oito segundos para até 45 para 60 segundos, afetando os fluxos de trabalho de integração e os sistemas downstream. As otimizações de desempenho foram implementadas para incluir solicitações pesadas de objetos de aprendizado para melhorar a eficiência da recuperação de dados. As chamadas de API do Caminho de aprendizado que incluem relações aninhadas complexas agora retornam resultados de forma mais consistente e com tempos de resposta aprimorados, ajudando a garantir um desempenho de integração confiável.

**Emails e notificações:** os alunos que concluíam cursos de certificação recorrentes recebiam emails de conclusão do curso mesmo quando o modelo de email de conclusão estava desabilitado no curso original. Isso ocorria porque certificações recorrentes criavam novos cursos e instâncias sem copiar as configurações originais de notificação do nível do curso, fazendo com que os cursos duplicados usassem as configurações de e-mail padrão. O processo de recorrência foi atualizado para preservar as configurações de notificação do curso ao duplicar cursos. Como resultado, os e-mails de conclusão agora são enviados somente quando explicitamente ativados na configuração original do curso.

**Aluno:** os comunicados de manchete configurados com vídeos exibiam somente o quadro de vídeo inicial na página inicial do aluno e a reprodução não iniciava automaticamente conforme esperado. O comportamento de reprodução de vídeo foi atualizado para garantir que a reprodução automática de vídeos de manchete suportados ocorra corretamente quando o comunicado for carregado. Os alunos agora podem ver anúncios de manchetes com base em vídeo sem exigir reprodução manual, fornecendo uma experiência mais envolvente.

**Aluno:** o widget **Tendências na sua rede** exibiu incorretamente um cartão vazio **Iniciar aprendizado** em ambas as linhas horizontais. Esse problema foi corrigido com a renderização do cartão de estado vazio apropriado para cada linha. A primeira linha agora exibe um link **Ir para o catálogo**, enquanto a segunda linha continua a exibir o cartão **Iniciar aprendizado** conforme o esperado.

**API:** quando os alunos classificavam o catálogo por nome em ordem crescente (A-Z), a API pública retornava resultados usando a classificação com distinção entre maiúsculas e minúsculas, fazendo com que os nomes dos cursos em maiúsculas (AA, BB, CC) aparecessem antes dos nomes em minúsculas (aa, bb) em vez de seguir a ordem alfabética padrão. A lógica de classificação foi atualizada para usar a comparação sem diferenciação de maiúsculas e minúsculas. Os resultados do catálogo agora são exibidos na sequência alfabética esperada, independentemente da capitalização das letras, garantindo uma ordem consistente dos nomes dos cursos.

**CR-VC:** quando um novo professor era adicionado a um curso de sala de aula virtual, nenhum email de convite de sessão era enviado se o modelo de email “Você foi adicionado como professor/organizador/coorganizador” estivesse desabilitado, impedindo que os professores recebessem detalhes da sessão. A lógica de notificação foi corrigida para garantir que os convites de sessão do professor sejam gerados independentemente do modelo.

**Cliente comum:** quando a duração de um módulo de atividade era atualizada após o curso ter sido adicionado a um plano de aprendizado AET (Atom Enrollment Trigger), a visualização do aluno continuava a exibir a duração da instância AET em vez da duração atualizada da instância padrão do curso. Esse problema foi corrigido garantindo que a visualização do aluno recuperasse a duração do módulo da instância correta do curso. As visualizações do aluno agora exibem a duração mais recente do módulo publicado com precisão, refletindo as atualizações feitas no conteúdo do curso.

**Aluno:** em uma certificação ordenada, os alunos podiam ignorar um primeiro curso com falha e acessar um segundo curso bloqueado preenchendo seu pré-requisito, permitindo que a certificação fosse marcada como concluída quando o requisito fosse definido como qualquer curso. A validação foi atualizada para aplicar as regras de bloqueio e ordem de cursos de forma consistente. Os alunos agora podem concluir os requisitos de certificação apenas na sequência definida, impedindo que os cursos bloqueados contribuam para a conclusão da certificação.

**API:** quando um recurso foi adicionado a um curso sem uma descrição, a API GET /learningObject/{id} não retornava uma descrição recém-adicionada se o recurso foi atualizado posteriormente. Isso resultou em metadados de recurso obsoletos sendo expostos por meio da API. O problema de sincronização foi corrigido e a API agora retorna a descrição de recurso mais recente, independentemente de quando foi adicionada.

**API:** quando um módulo foi migrado com uma descrição e a descrição foi atualizada posteriormente, o valor atualizado foi salvo corretamente na tabela do módulo, mas não foi refletido na interface do usuário. A interface do usuário continuou a exibir a descrição mais antiga porque estava sendo originada do registro content_group, que não estava sendo atualizado durante a modificação. Esse problema de sincronização foi resolvido, e as descrições atualizadas do módulo agora são refletidas de forma consistente na interface do usuário após a migração.

**Modelos de Email e Configuração:** quando os administradores atualizaram o banner de email nas Configurações de Modelo de Email, o novo banner apareceu corretamente no Outlook Desktop, mas não foi exibido no Outlook Web, resultando em uma experiência de email inconsistente entre os clientes. A renderização do modelo de email foi atualizada para garantir a compatibilidade do banner nas plataformas do Outlook. Os banners de email atualizados agora são exibidos corretamente nas versões do Outlook para desktop e do Outlook para Web.

## Problemas conhecidos na versão

### O professor não pode ingressar na sala de aula virtual entre módulos

Os professores não podem ingressar na sala de aula virtual ao tentar entrar em uma sala fora do horário agendado de seu módulo de curso atribuído.

O Adobe Learning Manager usa uma única sala de aula virtual para todos os módulos de um curso. Quando um professor inicia a sala, a sessão é associada ao módulo vinculado ao ingresso desse professor
URL. Qualquer solicitação de associação subsequente deve corresponder ao módulo ativo associado à sala. Se outro professor tentar ingressar usando o link de ingresso de um módulo diferente enquanto um módulo diferente estiver ativo, acesse o
sala negada. Somente um módulo pode estar ativo na sala compartilhada por vez.

Esse comportamento é esperado na versão atual. As melhorias para permitir que os professores do curso ingressem na sala independentemente do módulo ativo estão planejadas para uma versão futura.

### O áudio é interrompido quando o microfone e o alto-falante diferem no macOS

O áudio pode quebrar ou soar distorcido intermitentemente durante uma sessão de sala de aula virtual no macOS quando o microfone e o alto-falante selecionados forem dispositivos diferentes.

Esse comportamento pode ocorrer quando diferentes dispositivos são usados para entrada e saída de áudio, como AirPods para o microfone e alto-falante integrado para reprodução. Como cada dispositivo introduz seu próprio atraso de áudio, o eco
o cancelamento é menos eficaz e a supressão do ruído de fundo pode, ocasionalmente, identificar incorretamente partes da fala como ruído. Isso pode resultar em breves interrupções de áudio. O problema é mais perceptível quando a
a voz do alto-falante é capturada em um volume baixo, como quando o microfone é posicionado mais longe.

Esta é uma limitação de plataforma conhecida e não é específica do Adobe Learning Manager. Um comportamento semelhante foi observado em outros aplicativos de conferência. Nenhuma correção está incluída nesta versão e o problema está sendo avaliado para uma versão futura.

Use o mesmo dispositivo para microfone e alto-falantes para evitar esse comportamento.

### O vídeo compartilhado congela no Chrome após perder o foco

Quando um professor compartilha uma janela do Chrome reproduzindo um vídeo e depois muda o foco para longe dele, os participantes podem ver o conteúdo compartilhado congelado ou exibir uma tela preta.

O vídeo continua a ser reproduzido localmente para o professor, mas os participantes remotos podem não ver a atualização de conteúdo enquanto a janela compartilhada estiver fora de foco. O comportamento varia de acordo com o sistema operacional:

- No Windows, os participantes veem uma tela preta.
- No macOS, os participantes veem a última quadro de vídeo exibida.

A reprodução de vídeo para participantes geralmente reinicia quando o foco retorna à janela do navegador compartilhado.

Esta é uma limitação do navegador e do sistema operacional e não é específica do Adobe Learning Manager. Nenhuma correção específica do produto está disponível para esta versão.

Mantenha a janela do navegador compartilhado em foco ao apresentar o conteúdo do vídeo. Evite alternar de volta para a janela Sala de aula virtual durante a reprodução.

### O professor não pode ingressar em um módulo que já está em uso

Quando os professores tentam iniciar dois módulos do curso que usam a mesma sala de aula virtual ao mesmo tempo, apenas o primeiro professor pode entrar com sucesso na sala.

O Adobe Learning Manager usa uma única sala de aula virtual compartilhada para uma instância do curso. Quando o primeiro professor entra na sala, a sala é associada ao módulo desse professor. As solicitações de ingresso adicionais são
validado em relação ao módulo ativo. Se outro professor tentar ingressar usando um link de módulo diferente, o acesso será negado. Como resultado, as sessões simultâneas lideradas por instrutor não podem ser conduzidas na mesma
instância do curso usando módulos separados que compartilham uma sala.

Esse comportamento é esperado na versão atual e é consistente com a arquitetura da sala existente. A funcionalidade está sendo revisada para aprimoramento futuro com base no feedback do cliente.

### O conteúdo compartilhado exibe um efeito de túnel após retornar à janela do Live Hub

Quando um professor compartilha toda a tela e retorna à janela do Live Hub, os participantes podem experimentar um efeito de túnel no conteúdo compartilhado. Quando você compartilha sua tela inteira, o feed compartilhado inclui tudo o que é exibido em seu desktop. Alternar de volta para a janela do Live Hub pode fazer com que o conteúdo compartilhado capture e exiba repetidamente a interface do Live Hub, resultando em um comportamento visual inesperado. Essa é uma limitação conhecida do compartilhamento em tela cheia e está sendo avaliada para uma versão futura.

Compartilhe um aplicativo ou janela específica em vez de toda a tela. Por exemplo, compartilhe a apresentação ou janela do documento que você deseja que os participantes visualizem. Compartilhar um único aplicativo mantém o conteúdo compartilhado isolado e impede o efeito de túnel.

### O relatório do painel da sessão não estará disponível imediatamente após reingressar em uma sessão encerrada

O relatório do Painel de Sessão não estará disponível imediatamente após reingressar em uma sessão encerrada
Se um professor exibir o Painel de sessão após o término de uma sessão e depois reingressar na mesma sessão usando seu URL, o relatório existente do Painel de sessão pode não estar mais disponível. O relatório pode levar aproximadamente de cinco a sete minutos para ser atualizado e ficar disponível novamente enquanto a instância da sessão anterior é processada. Esta é uma limitação conhecida e está sendo avaliada para uma versão futura.

Aguarde de cinco a sete minutos após fechar a sessão antes de reabrir o URL do painel. Isso permite que a instância da sessão anterior conclua o processamento, após o qual o relatório do Painel da Sessão fica disponível novamente.

### Os nomes das colunas não estão localizados no CSV de locais de sala de aula exportado

Quando o idioma da interface do usuário é definido para um idioma diferente do inglês, o arquivo CSV exportado da página Locais de sala de aula exibe os nomes das colunas (a linha de cabeçalho) em inglês, e não no idioma selecionado.

Esse comportamento ocorre durante a exportação de Locais de sala de aula do perfil do administrador > Configurações > Locais de sala de aula. Embora os dados do local no arquivo sejam retornados corretamente, os cabeçalhos das colunas não são convertidos para corresponder ao local da interface do usuário escolhido pelo administrador. Como resultado, um administrador que trabalha em um local diferente do inglês vê os nomes de colunas em inglês em um ambiente localizado.

Somente a linha de cabeçalho é afetada; os dados do local subjacente no arquivo exportado não são afetados. Nenhuma correção está incluída nesta versão e o problema está sendo avaliado para uma versão futura.

### Entrada de limites do campo Duração do Crédito em 9999,99

Quando um usuário insere um valor de Duração de crédito maior que 9999,99, como 999999, no formulário de edição de sessão, o valor é limitado silenciosamente a 9999,99 ao salvar, sem nenhum erro de validação ou aviso mostrado ao usuário. O campo tem um atributo HTML max definido como 9999.99, que impõe esse limite no nível do navegador sem notificar o usuário de que sua entrada foi rejeitada ou modificada. Nenhuma correção foi aplicada para esta versão, pois esse comportamento foi confirmado como funcionando corretamente.

### A mensagem de erro não indica uma linha de idioma padrão ausente nos uploads de CSV

Quando um upload de CSV de local estruturado contém linhas apenas em localidades não padrão, como fr,de, e nenhuma linha no idioma padrão da conta, a mensagem de erro retornada é Locale no CSV, linha 1, e a coluna 2 é inválida ou não tem suporte. Isso não indica que a ocorrência real seja uma linha de idioma padrão ausente. Isso impede que os usuários carreguem CSVs de vários locais e diagnostiquem o problema apenas com mensagens de erro. Esse problema foi removido nesta versão sem nenhuma correção aplicada.

### O campo Limite de vagas permite valores irrealistas de até 4.294.967.295

O campo Limite de vagas no modal Local da sala de aula aceita qualquer valor de até 4.294.967.295 (~4,3 bilhões), um limite que é tecnicamente orientado pelo tipo de dados subjacente em vez de uma restrição de negócios realista. Os usuários podem inserir e salvar um número irreal de licenças, como 1.000.000.000, sem que nenhuma validação de nível empresarial os rejeite.
Nenhuma correção foi aplicada para esta versão; um valor máximo comercial realista ainda não foi acordado nem aplicado.

+++

+++Atualização 109: versão de julho de 2026 do Adobe Learning Manager

Data de lançamento: 16 de julho de 2026

## Erros corrigidos

**Modelos de email:** emails de lembrete para as próximas sessões foram enviados sem informações de data e hora da sessão para alunos inscritos nas instâncias do curso. Esse problema foi corrigido para preencher corretamente os detalhes do agendamento de sessões no modelo de email. Os alunos agora recebem e-mails de lembrete da próxima sessão que incluem a data e a hora relevantes da sessão, fornecendo informações completas de agendamento.

**Conectores:** autores encontraram erros HTTP 400 intermitentemente ao duplicar ou editar cursos em sala de aula virtual/sala de aula baseada em conector. Depois de acionado, o problema persistia e bloqueava a criação subsequente do curso ou as ações de edição até que a sessão fosse atualizada. Esse problema foi corrigido para garantir a duplicação e a edição confiáveis de cursos baseados em conector. Os autores agora podem duplicar, criar e modificar cursos em sala de aula/sala de aula virtual sem encontrar 400 erros recorrentes.

**Codificação de solicitação de API CMS:** um fluxo de trabalho automatizado da plataforma estava gerando solicitações de download repetidas para a API HTTP CMS com URLs codificadas incorretamente, causando erros HTTP 500 intermitentes e, às vezes, milhares de solicitações inválidas por segundo. A lógica de codificação do URL foi corrigida para garantir que os caminhos de ativos contendo caracteres especiais, como espaços, sejam codificados corretamente antes que as solicitações sejam enviadas. As solicitações de download para o NetStorage agora são executadas com êxito, eliminando os erros recorrentes de API e os picos de solicitação.

**Resiliência do fluxo de trabalho de tradução:** solicitações de tradução de inglês para norueguês Bokmal falharam porque o par de idiomas não é suportado pelo serviço de tradução subjacente, resultando na interrupção de todo o fluxo de trabalho de tradução. A lógica de manipulação de tradução foi aprimorada para gerenciar normalmente pares de idiomas sem suporte e isolar falhas de tradução individuais. As solicitações de tradução para idiomas sem suporte agora são ignoradas e relatadas corretamente, enquanto as traduções para todos os idiomas de destino com suporte restantes continuam a ser processadas com êxito.

+++

+++Atualização 108: versão de junho de 2026 do Adobe Learning Manager

Data de lançamento: 17 de junho de 2026

## Novidades desta versão

**Inscrição com um clique:** a inscrição com um clique permite que os alunos abram um link profundo para um módulo compartilhado por administradores e comecem a acessar o conteúdo instantaneamente, sem precisar se inscrever primeiro e, em seguida, iniciar o curso separadamente. Isso simplifica o acesso, economiza tempo e melhora a experiência geral de aprendizado. Para obter mais informações, consulte [Registro com um clique](/help/migrated/administrators/feature-summary/admin-one-click-enrollment.md).

**Disponibilidade de cursos adquiridos em certificações recorrentes:** anteriormente, os cursos adquiridos podiam ser adicionados apenas a certificações perpétuas. As certificações recorrentes não exibiam os cursos adquiridos no painel de seleção do curso, o que impedia as contas de destinatários de usar conteúdo compartilhado para programas que exigem renovação periódica. Os cursos adquiridos agora estão disponíveis nas certificações perpétua e recorrente. Para obter mais informações, consulte [Recursos de catálogo compartilhado no aplicativo receptor](/help/migrated/administrators/feature-summary/catalogs.md#sharedcatalogfeaturesinreceiverapplication).

**Migração de sessão VILT para o Adobe Learning Manager:** o Adobe Learning Manager agora oferece suporte à migração em massa e à atualização de dados de sessão de VILT (Virtual Instructor-led Training, treinamento virtual ministrado por instrutor) por meio de arquivos CSV. Use esse fluxo de trabalho para configurar datas de início da instância, associar instâncias do caminho de aprendizado a instâncias do curso e configurar sessões de sala de aula virtual para Microsoft Teams, Adobe Connect e Zoom. Para obter mais informações, consulte o [Manual de migração](/help/migrated/integration-admin/feature-summary/migration-manual.md#migrationofviltsessiontoalm)

## Aprimoramentos nesta versão

**Inversão da ordem da escala Likert:** no Adobe Learning Manager, a escala Likert é usada para classificar a experiência do aluno com objetos de aprendizado. A escala Likert no formulário Feedback da experiência do aluno foi revertida para corresponder à ordem padrão da esquerda para a direita. Anteriormente, a escala de Likert tinha uma ordem da direita para a esquerda - ao contrário da ordem padrão da esquerda para a direita. A pontuação agora começa com Discordo totalmente à esquerda e termina com Concordo totalmente à direita.

**Emails ad hoc para alunos de professores:** anteriormente, a opção Enviar email para todos permitia apenas que os professores copiassem os endereços de email dos destinatários. Agora permite que os professores enviem e-mails ad hoc diretamente aos alunos usando a mesma opção. A opção Copiar emails pode ser usada apenas para copiar endereços de email de destinatários.

### Etapas

1. Faça logon como professor.
2. Navegue até Sessões anteriores no painel de navegação esquerdo. Uma lista de sessões passadas é exibida na página.
3. Selecione um nome de sessão na lista de sessões passadas.
4. Navegue até Alunos no painel de navegação esquerdo.
   ![](assets/instructor-send-email1.png)
5. Selecione um aluno na lista de alunos.
6. No canto superior direito, a lista suspensa **Ações** é aberta para revelar mais opções (incluindo as esmaecidas). O **Enviar Email para Todos** é uma das opções.
   ![](assets/instructor-send-email2.png)

**Limpeza automática de usuários excluídos:** a limpeza automática de usuários excluídos foi definida como um ano como o período mínimo necessário para exclusão. Isso foi aprimorado para acomodar um número em “dias” também. Agora, os administradores podem solicitar essa alteração entrando em contato com o gerente de sucesso do cliente e fazendo as alterações no back-end.

## Erros corrigidos

**Criação**

1. As localidades com baixa pontuação na qualidade de tradução não são mais exibidas no modal de geração de legenda ao gerar arquivos de legenda VTT automaticamente. Isso evita que traduções de baixa qualidade, como a renderização imprecisa de caracteres chineses, sejam entregues aos alunos.

2. O modelo de email de boas-vindas (interno) agora tem configurações independentes para os métodos de logon do Adobe ID e SSO. Anteriormente, os dois métodos de logon compartilhavam um único canal de modelo, fazendo com que o modelo se reativasse quando o SSO era configurado após a desativação do modelo, resultando em e-mails de boas-vindas não intencionais enviados aos alunos.

**Certificação**

As certificações recorrentes agora originam cursos da versão mais recente (principal) da certificação em vez da versão original (raiz). Isso garante que o conteúdo atualizado do curso seja incluído corretamente em cada ciclo de certificação.

**Biblioteca de Conteúdo e Funções Personalizadas**

1. Os autores personalizados com acesso restrito às pastas de conteúdo selecionadas agora podem visualizar os módulos de curso AICC e Tincan usando a opção Visualizar como aluno sem receber o erro “Conteúdo não disponível”.

2. Os autores personalizados com acesso a pastas e catálogos de conteúdo selecionados agora podem abrir os recursos do curso na visualização Visualização como exibição do aluno sem encontrar um erro de acesso 403.

**Dados e relatórios**

A sincronização de dados de registro foi estabilizada por meio da resolução de uma falha no conector do banco de dados e de cargas de registro superdimensionadas no pipeline de dados. Os registros de inscrição agora são transmitidos de modo confiável para sistemas de relatórios downstream.

**Publicação e APIs**

As APIs públicas da **Pesquisa** e das **Categorias** agora retornam IDs de catálogo no formato numérico correto. Anteriormente, as IDs de catálogo eram retornadas no formato de sequência de caracteres “catalog123” em vez da ID numérica esperada.

**IU e administração**

1. A página Instância do curso para cursos indicados pelo gerente não exibe mais um layout quebrado para usuários administradores e administradores personalizados. Uma regressão de CSS que causou o estouro de elementos sem quebra foi corrigida.

2. Usuários externos que clicam nos links de convite da sessão VILT do email agora são redirecionados corretamente para o método de logon configurado (por exemplo, Adobe ID), em vez de serem direcionados incorretamente para a página de logon do SSO interno.

**Assistente de IA**

O Assistente de IA agora fornece uma resposta correta quando perguntado se um caminho de aprendizado pode ser adicionado a uma certificação. O assistente retornou anteriormente uma resposta afirmativa imprecisa; agora afirma corretamente que apenas os cursos podem ser adicionados às certificações no Adobe Learning Manager.

## Problema conhecido

**Tempo gasto na transcrição do aluno para a participação na sala de aula baseada em QR:** O tempo gasto mostrando como 0 minutos para os alunos que marcaram por conta própria a participação através do código QR foi confirmado como trabalhando conforme planejado. A duração da sessão registrada na transcrição do aluno é derivada dos dados da xAPI emitidos no momento da conclusão. Nos casos em que os dados da programação da sessão ainda não foram confirmados no banco de dados no momento em que a conclusão é processada, uma duração de zero é registrada. Nenhuma correção foi aplicada para esta versão.

+++

+++Atualização 107: versão de maio de 2026 do Adobe Learning Manager

Data de lançamento: 26 de maio de 2026

## Aprimoramentos nesta versão

**Data de Início de uma Instância:** Como administrador ou autor, agora você pode incluir uma data de início para uma instância ao criar ou editar uma instância. A data de início só pode ser exibida na interface do aluno por meio da API.

**Lembretes de Email antes da Data de Início:** Isso está relacionado ao campo recém-introduzido **Data de Início** em uma instância. Como administrador ou autor, agora você pode definir dois lembretes de email em momentos diferentes antes da data de início de uma instância com vários tipos de recorrências.

Para obter mais informações, consulte [Criando uma instância](/help/migrated/administrators/feature-summary/courses.md#createinstanceofacourse) para o Administrador e [Criar uma instância](/help/migrated/authors/feature-summary/courses.md#createaninstance) para o Autor.

**Email de Convite de Sessão:** quando um usuário é adicionado como professor para um tipo de sessão CR/VCR, o professor recebe um email de notificação automático. A aparência deste e-mail foi aprimorada esteticamente. Para obter mais informações, consulte [Convites do calendário](/help/migrated/instructors/feature-summary/learners.md#calendarinvites)

## Alterações de API

### Iniciar disponibilidade na API getLO

**Aprimoramento da API GET /learningObjects**

A API GET /learningObjects agora inclui um novo atributo startDate no recurso learningObjectInstance quando o relacionamento de instâncias é incluído.

**Objetivo final**

GET /learningObjects/{id}?include=instâncias

**Alteração**

Um novo campo, startDate, foi adicionado em:
incluído[].attributes.startDate

**Descrição**

startDate representa a data e a hora de início programadas de uma instância do objeto de aprendizado.

Para obter mais informações, [consulte Alterações de API na versão de maio](/help/migrated/api-changes-alm-may.md).


+++


+++Atualização 106: Versão de abril de 2026 do Adobe Learning Manager

Data de lançamento: 30 de abril de 2026

## Erro corrigido

**Substituição de VTT bloqueada pelo limite de caracteres:** corrigido um problema em que o usuário não conseguia substituir o arquivo VTT gerado automaticamente pelo ALM devido ao limite de caracteres no modo de revisão/edição. O limite de caracteres foi aumentado para um milhão no modo de edição VTT.


+++


+++Atualização 105: versão de abril de 2026 do Adobe Learning Manager

Data de lançamento: 11 de abril de 2026

## Novidades e alterações

A versão de abril de 2026 do Adobe Learning Manager apresenta aprimoramentos na experiência do aluno, administração, criação de conteúdo e relatórios, com vários recursos atualmente na versão beta e sujeitos a alterações.

**Aprimoramentos na experiência do aluno**

* Navegação aprimorada do Fluidic Player com rótulo “Next Module” (Próximo módulo) claro e uma ação de saída dedicada para melhorar o fluxo do curso.
* Suporte a vários idiomas estendido para ajudas de tarefa, listas de verificação e legendas de vídeo.
* O AI Assistant foi integrado à experiência de aprendizado para fornecer ajuda contextual.
* Experiência aprimorada em conteúdo de Captivate com sumário unificado, indicadores de conclusão e exportação aprimorada de notas.
* Suporte para definir o idioma do reprodutor por meio de LTI para uma experiência consistente em várias plataformas.

**Atualizações do administrador e do autor**

* O conector do Zoom agora suporta várias sessões virtuais simultâneas, melhorando a eficiência do agendamento.
* Capacidade de restringir o tempo de início do módulo e a visibilidade aprimorada da expiração do objeto de aprendizado por meio de APIs.
* Módulos de lista de verificação aprimorados com pontuação ponderada, suporte multilíngue e opções de feedback do revisor.
* Certificados personalizados atualizados com um editor de arrastar e soltar, campos dinâmicos e planos de fundo gerados por IA.
* Introdução de um Construtor de experiências não conectado para criar páginas de aprendizado público.
* Os cursos compartilhados agora exibem corretamente o autor original.

**Recursos de professor**

* Geração de código QR para registro de sessão e acompanhamento de participação.
* Capacidade de fornecer comentários e feedback durante as avaliações da lista de verificação.

**Melhorias no Reporting and analytics**

* Os relatórios SCORM foram aprimorados para capturar várias tentativas de questionário.
* Cálculo mais preciso do tempo de aprendizado nas transcrições do aluno.
* Atualizações nos relatórios de transcrição para administradores.
* Aprimoramento da funcionalidade de pesquisa avançada.

**Equivalentes e alternativas**

* Aprimoramentos em equivalentes e alternativas melhoram a flexibilidade nos caminhos de aprendizado, permitindo a substituição e o mapeamento mais precisos dos cursos.

**Impacto principal**
Essas atualizações melhoram a usabilidade, a escalabilidade e a automação, com foco no aprendizado assistido por IA, suporte multilíngue, gerenciamento simplificado de treinamento virtual e relatórios mais precisos.

Veja as [Novidades e alterações da versão de abril de 2026 do Adobe Learning Manager](/help/migrated/whats-new.md) para saber mais.

## Erros corrigidos nesta versão

**Pesquisa Avançada:** a pesquisa avançada não respeitou o acesso do OA com base na inscrição do usuário quando o acesso ao catálogo estava ausente. A pesquisa avançada agora aplica as mesmas verificações de acesso com base em inscrição que a pesquisa lexical, permitindo que os usuários inscritos acessem o LO sem acesso ao catálogo.

**Adobe Experience Manager:** o cabeçalho do widget catálogo não preservou o catálogo selecionado e abriu a página do catálogo com todos os objetos de aprendizado em vez do catálogo filtrado. Clicar em um cabeçalho do widget de catálogo agora abre a página do catálogo com o catálogo correspondente pré-selecionado e os objetos de aprendizado corretamente filtrados para esse catálogo.

**Aplicativo Móvel do Dispositivo:** em dispositivos móveis, os alunos podiam concluir todos os itens na primeira seção de um caminho de aprendizado ordenado, mas a segunda seção não foi desbloqueada mesmo após a conclusão bem-sucedida. Depois que todos os itens em uma seção são concluídos no dispositivo móvel, a próxima seção em um caminho de aprendizado ordenado agora é desbloqueada corretamente para o aluno.

**Migração do LMS:** quando uma instância do curso criada por meio da migração tinha uma ID de instância alfanumérica, executar novamente a migração para atualizar uma sessão de aula virtual criava uma nova sessão em vez de atualizar a existente. A migração agora atualiza corretamente as sessões de aula virtual existentes para as instâncias do curso com IDs alfanuméricas em vez de criar sessões duplicadas.

**Duração do curso:** para cursos VILT, a duração no nível do curso sempre foi tirada de um LO_DURATION estático na instância padrão, que se tornou 0 quando as sessões foram desativadas e não foi recalculada dos módulos de instância reais. A duração do curso VILT agora reflete os módulos da instância real em vez de depender exclusivamente de um valor LO_DURATION obsoleto ou zero da instância padrão.

**Conectores:** como o controlador Ember module-details foi reutilizado entre os módulos, vcHostingSystem não foi atualizado consistentemente, causando um comportamento VC/F2F misto e limpando incorretamente InstructorIds baseados apenas em vcHostingSystem. A manipulação de módulo agora mantém vcHostingSystem consistente e limpa apenas instrutorIds para sessões VC verdadeiras, portanto os instrutores são atualizados corretamente para sessões F2F convertidas.

**Migração do LMS:** a coluna CSV LearningProgramCourse para a ordem dos cursos não foi respeitada pelo back-end, portanto, a ordem dos cursos nas seções LP foi ignorada mesmo quando orderEnforced era verdadeiro. A coluna CSV não usada para a ordem dos cursos foi removida para combinar com o comportamento de back-end e evitar a implicação de pedidos não compatíveis via CSV.

**Desempenho:** um fluxo de trabalho de automação do AWS enviou repetidamente solicitações de download codificadas incorretamente (com um espaço não codificado) para a API HTTP do Akamai CMS, causando picos de 500 erros e excesso de tráfego inválido. O fluxo de trabalho automatizado agora codifica adequadamente os espaços no URL de download, evitando solicitações inválidas e eliminando os picos de erro associados a 500.

**Inscrição e cancelamento de inscrição:** em alguns fluxos de inscrição de administrador para programas de aprendizado, certificações e cursos, a origem da inscrição foi registrada incorretamente como SELF_ENROLL em vez de ADMIN_ENROLL. As inscrições orientadas pelo administrador agora são armazenadas de forma consistente com a fonte ADMIN_ENROLL nos fluxos afetados.

**Inscrição e cancelamento de inscrição:** para inscrições com base em limite em uma cadeia de recorrência de certificações, os alunos foram inscritos em uma recorrência posterior, mesmo quando não tinham concluído a recorrência anterior. A inscrição baseada em limite agora respeita a cadeia de recorrência, e os alunos não são inscritos em uma certificação posterior, a menos que tenham concluído a recorrência anterior necessária.

**Configurações de Administrador:** os administradores não puderam adicionar uma conta entre parceiros cujo subdomínio começou com um número, devido a uma regra de validação que exige que o subdomínio comece com uma letra. Contas entre parceiros com subdomínios que começam com um número agora são aceitas, desde que atendam às regras de caracteres permitidas.

**Curso - Pontuação do quiz:** no lançamento sem periféricos, após um administrador redefinir um módulo de quiz, o reprodutor mostrou um total incorreto de 12 perguntas em vez das 3 perguntas reais. Na inicialização sem periféricos, o reprodutor de questionários agora exibe o número total correto de perguntas após a redefinição de um módulo.

**Autor:** quando um grupo de conteúdo era atualizado de SCORM para CAPI, as informações de relatório e os critérios de conclusão não eram atualizados, deixando o grupo de conteúdo sem critérios de conclusão. A atualização de um grupo de conteúdo de SCORM para CAPI agora atualiza corretamente as informações de relatório e define os critérios de conclusão apropriados para o grupo de conteúdo.

**Aplicativo Móvel do Dispositivo:** no aplicativo móvel do Captivate Prime, os recursos para download que foram abertos em uma nova guia via target=”_blank” não foram baixados quando tocados. No aplicativo móvel, tocar em um recurso para download agora inicia corretamente o download, mesmo quando o conteúdo usa links target=”_blank”.

**Editor de Rich Text:** quebras de linha em descrições de LO de rich text foram removidas na exibição do autor após a publicação, mesmo que os alunos ainda tenham visto as quebras de linha. As descrições do OA de rich text agora retêm e exibem as quebras de linha corretamente nas exibições do autor e do aluno.

## Problema conhecido/Por design

### Comportamento de controle de versão para recursos do Second Nature

O Adobe Learning Manager (ALM) não incrementa a versão dos recursos do Second Nature (SN) durante os cenários de edição. Esse comportamento reflete como o ALM lida com atualizações de conteúdo SN em vez de uma opção de criação.

A Second Nature não oferece suporte ao gerenciamento de versões em seu sistema de origem. Quando um autor atualiza os dados do cenário no portal SN, os recursos do ALM e seus objetos de aprendizado (LOs) associados fazem referência automaticamente ao conteúdo atualizado sem criar uma nova versão.

Em comparação, o ALM oferece suporte ao controle de versão para recursos baseados em arquivo e LTI, nos quais os autores podem substituir arquivos ou atualizar links de inicialização. Como esses controles não estão disponíveis para integrações SN, o ALM não oferece suporte ao bumping de versão para o conteúdo do Second Nature.


+++


+++Atualização 104: Assistente do AI para alunos no Adobe Learning Manager

Data de lançamento: 2 de março de 2026

## Assistente de IA para alunos

Uma ferramenta de conversação viabilizada por GenAI projetada para ajudar seus alunos a encontrar respostas, recursos e cursos relevantes instantaneamente usando consultas de linguagem natural.

**Principais destaques**

* Usa a RAG (Retrieval-Augmented Generation, geração aumentada para recuperação) para pesquisar de forma inteligente o conteúdo do curso, as ajudas de tarefa e os materiais de aprendizado, a fim de fornecer respostas precisas e contextuais.
* Compreende o contexto, mantém interações anteriores e fornece respostas baseadas em citação como fonte básica da verdade, que podem ser consumidas posteriormente, conforme necessário.
* Permite que os alunos solicitem scripts personalizados, pontos de discussão e resumos personalizados de acordo com suas necessidades de aprendizado individuais.
* Pesquisa em todos os formatos de conteúdo compatíveis, incluindo PDF, DOCX, PPTX, Audio, Videos e SCORM 1.2 e 2004.

[Saiba mais](/help/migrated/learners/feature-summary/learner-ai-assistant.md)

+++

+++Atualização 103: versão de novembro de 2025 do Adobe Learning Manager

Data de lançamento: 25 de novembro de 2025

## Novidades desta versão

### Experience Builder

O Experience Builder está agora disponível para todas as contas do Adobe Learning Manager, permitindo que os clientes criem experiências de aprendizado de marca completas usando componentes de baixo código e layouts flexíveis. O Experience Builder permite que os administradores criem páginas e portais de aprendizado personalizados com capacidade de resposta totalmente móvel.

Para contas existentes, a atualização do Experience Builder será implantada automaticamente. O recurso Experience Builder não está disponível para contas que continuam usando a interface do usuário antiga ou a interface clássica.

Exiba o [Experience Builder](/help/migrated/administrators/feature-summary/experience-builder/overview.md) para obter mais informações.

### Interface Web móvel do Adobe Learning Manager

A interface da Web móvel foi reconstruída em uma base de código moderna para fornecer tempos de carregamento mais rápidos, melhor capacidade de resposta e uma experiência do aluno mais intuitiva em todos os dispositivos.

A experiência da Web em dispositivos móveis atualizada está ativada para todas as novas contas por padrão. As contas existentes também receberão a atualização automaticamente, exceto quando o Aprendizado social estiver ativado. Nesses casos, a experiência móvel anterior permanecerá ativa até que o Aprendizado social seja migrado para a nova estrutura compatível.

>[!NOTE]
>
>O Aprendizado social não é compatível com a nova interface da Web do Adobe Learning Manager para dispositivos móveis.

### Aprimoramentos do Fluidic Player

Anteriormente, o botão Próximo no Fluidic Player não exibia o título do próximo módulo, o que dificultava a antecipação da próxima etapa na jornada de aprendizado.

Com esse aprimoramento, o botão Próximo agora inclui o título do próximo módulo, permitindo que os alunos:

* Entenda quais conteúdos estão surgindo antes que eles continuem.
* Navegue pelos módulos com mais clareza e confiança.
* Mantenha um contexto melhor em todo o fluxo do curso.

![](assets/fluidic-player-next.png)
_O Fluidic Player agora mostra o botão Próximo com o título do próximo módulo_

### Formulário de feedback L1

O feedback N1 podia ser configurado apenas dentro de objetos de aprendizado individuais, o que limitava a flexibilidade e impedia que os administradores usassem diferentes formulários no catálogo. Os administradores agora podem criar e usar vários formulários de feedback N1 e cada formulário de feedback pode ser atribuído a cursos, programações de aprendizado e certificações específicos. O formulário agora é compatível com vários tipos de perguntas, incluindo perguntas de eficácia do curso, NPS, escala Likert e texto livre.

Os formulários de feedback podem ser traduzidos em idiomas adicionais, mantendo a mesma estrutura de perguntas em todos os locais. Os relatórios agora incluem o nome do formulário de feedback e a versão do formulário de feedback para ajudar a identificar qual formulário capturou cada resposta.

**Casos de uso**

* Atribuir formulários de feedback personalizados a diferentes programas de treinamento. Por exemplo, os cursos de vendas podem usar perguntas focadas no NPS, enquanto os cursos de conformidade podem usar perguntas de eficácia do curso e de escala Likert para medir a clareza e a compreensão das políticas.
* Use formulários de feedback separados com base em módulos de aprendizado. Por exemplo, três formulários diferentes para módulos mesclados, módulos de ritmo individualizado e módulos de sala de aula.

Exiba o [formulário de feedback N1](/help/migrated/administrators/feature-summary/l1-feedback-form.md) para obter mais informações.

+++

+++Atualização 102: versão de outubro de 2025 do Adobe Learning Manager

**Data de lançamento**: 12 de outubro de 2025

## Novidades desta versão

Veja as [Novidades da versão de outubro de 2025 do Adobe Learning Manager](/help/migrated/whats-new.md) para saber mais.
+++

+++Atualização 101: versão de julho de 2025 do Adobe Learning Manager

## Modelos de email baseados em função

### Público-alvo

Administradores e autores gerenciando modelos de email

### Visão geral

Você (administrador ou autor) pode ativar ou desativar modelos de e-mail com base na função do destinatário, aluno, gerente ou professor. Ele oferece mais controle sobre o tipo e a frequência de comunicação com os alunos.

### Caso de uso

* Os administradores e autores precisam enviar e-mail aos alunos sem notificar os gerentes (por exemplo, inscrições do aluno).
* A opção de ativar ou desativar e-mails em massa para uma função específica (por exemplo, desativar todos os e-mails para gerentes).

### Fluxo de trabalho existente

Se a intenção for enviar e-mails aos alunos, mas não aos gerentes (por exemplo, inscrição no curso), o modelo atual envia e-mails para todas as funções.

### Novidades

* Ativa/desativa a interface de modelos de email com base em funções.
* Ativar/desativar em massa para uma função específica.
* Visibilidade em funções por modelo.

Consulte este [artigo](/help/migrated/administrators/feature-summary/email-templates.md#enable-or-disable-email-at-a-role-level) para obter mais informações.

## Controle de versão de conteúdo aprimorado para alunos que concluíram um curso

### Visão geral

Quando o módulo de conteúdo de um curso concluído foi atualizado para uma versão mais recente, os alunos que já tinham concluído o curso ainda recebiam a versão atualizada do módulo em segundo plano. Isso causou um comportamento inesperado quando eles tentaram revisitar o curso, já que o conteúdo atualizado não era destinado a eles.

### Comportamento existente

Quando os autores atualizaram o conteúdo do curso para uma nova versão e optaram por aplicá-lo apenas aos alunos que ainda não tinham iniciado o curso, o Adobe Learning Manager ainda atualizava a versão do módulo para os alunos que já o tinham concluído. Como resultado, esses alunos não podiam acessar o conteúdo original conforme esperado.

Este aprimoramento garante que, quando um módulo de curso é atualizado e definido para ser aplicado apenas aos alunos que ainda não iniciaram, os alunos que já concluíram o curso mantêm acesso ininterrupto à versão original.

### O que mudou

O Adobe Learning Manager agora oferece aos autores opções mais claras para gerenciar atualizações de conteúdo. Os autores podem atualizar o conteúdo já disponível em um curso. Quando uma nova versão é adicionada, o número da versão é exibido ao lado do conteúdo.

Quando um administrador visita um curso com conteúdo atualizado, ele vê um botão Atualizar ao lado da nova versão. Os administradores também verão opções de atualização claras para escolher como a nova versão do conteúdo será aplicada aos alunos.

| Estado do aluno | Atualizar agora | Atualizar Eventualmente | Atualização Não Iniciada |
|---|---|---|---|
| Não inscrito | V2 | V2 | V2 |
| Ainda não iniciado | V2 | V2 | V2 |
| Em andamento | V2 * | V1 → V2 * | V1 |
| Concluído | V2 * | V2 * | V1 (preservado) |

(*) Indica que o módulo será redefinido quando a versão for atualizada.

Com a Atualização não iniciada, os alunos que já concluíram o curso continuam a ver a versão do conteúdo original (V1). Isso evita problemas inesperados de reprodução e garante uma experiência consistente para os alunos que revisitam cursos concluídos.

### Opções de atualização de conteúdo

Quando um administrador clica em **[!UICONTROL Atualizar]**, ele pode escolher entre as seguintes opções:

* **[!UICONTROL Atualizar todos os alunos agora]**: aplique a atualização de conteúdo imediatamente para todos os alunos. Alunos Não Iniciados, Em Andamento e Concluídos são movidos para a nova versão imediatamente.
* **[!UICONTROL Atualizar todos os alunos eventualmente]**: aplique a atualização para todos os alunos em fases. Os alunos não iniciados e concluídos recebem a nova versão agora. Os alunos em andamento recebem a atualização após concluírem a versão atual.
* **[!UICONTROL Atualizar apenas alunos não iniciados]**: aplique a atualização apenas aos alunos que ainda não iniciaram o curso. Os alunos em andamento e concluídos permanecem na versão original.

### Mudanças na interface do usuário

| Rótulo antigo | Nova opção |
|---|---|
| Aplicar a atualização de conteúdo a todos os alunos | Atualizar todos os alunos agora:Apply atualização de conteúdo para todos os alunos |
| Aplicar atualização aos alunos ainda não iniciados | Atualizar apenas alunos não iniciados: aplicar atualização de conteúdo apenas para alunos não iniciados |
| Os alunos em andamento recebem atualizações após a conclusão | Atualizar todos os alunos no final: aplicar a atualização de conteúdo a todos os alunos no final |

<!--
![](assets/version-control-options.png)
_Content update options_
-->

Consulte este [artigo](/help/migrated/authors/feature-summary/content-library.md#content-version-control-for-learners-who-have-completed-a-course) para obter mais informações sobre a biblioteca de conteúdo.

## Aprimoramentos no Fluidic Player

Esta versão traz um Fluidic Player atualizado para o Adobe Learning Manager com uma aparência moderna e uma experiência de aprendizado mais intuitiva. O player atualizado inclui uma interface mais limpa, controles de navegação aprimorados e um design consistente no desktop e em dispositivos móveis. Os alunos podem acessar e interagir facilmente com o conteúdo em qualquer modo de tela, incluindo retrato, paisagem, tela cheia ou exibição padrão.

* **Capa atualizada do Fluidic Player**: uma aparência modernizada com elementos de interface do usuário atualizados.
* **Controles de navegação aprimorados**: navegação mais suave e intuitiva para uma melhor experiência do aluno.
* **Design otimizado**: a aparência e a usabilidade aprimoradas em dispositivos móveis e no desktop oferecem suporte aos modos retrato, paisagem, tela cheia e tela padrão.

Todos os alunos que acessam conteúdo por meio do Adobe Learning Manager, usando a experiência nativa ou sem periféricos, verão automaticamente essas novas melhorias na interface do usuário e na navegação. Os alunos podem notar uma pequena mudança em como interagem com o reprodutor devido ao layout e aos controles atualizados.

>[!NOTE]
>
>Esse aprimoramento está disponível somente para conteúdo estático.

Consulte este [artigo](/help/migrated/learners/feature-summary/fluidic-player.md) para obter mais informações sobre o fluidic player.

## Erro corrigido nesta versão

* Correção de um problema em que os alunos que tinham concluído um curso viam uma tela em branco ao revisitá-lo após o módulo de conteúdo ter sido atualizado para uma nova versão.

Além disso, para obter detalhes sobre as próximas alterações no Adobe Learning Manager, consulte este [artigo](https://experienceleague.adobe.com/pt-br/docs/learning-manager/using/introduction/upcoming-changes-in-adobe-learning-manager).

+++

+++Atualização 100: versão de maio de 2025 do Adobe Learning Manager

**Data de lançamento**: 10 de maio de 2025

## Novidades desta versão

Consulte [Novidades do Adobe Learning Manager](/help/migrated/whats-new-may-2025.md) para obter mais informações.
+++

+++Atualização 99: versão de fevereiro de 2025 do Adobe Learning Manager

## Configurar o idioma da interface por meio do SAML

O Adobe Learning Manager (ALM) agora aceita um atributo SAML para o idioma. Esse atributo é mapeado para a interface do usuário e as configurações de idioma do conteúdo, garantindo uma interação tranquila com o LMS no idioma de sua preferência. A configuração dessas configurações de idioma é gerenciada por meio da plataforma IAM (Identity and Access Management), que utiliza SAML para logon único (SSO). Isso oferece suporte tanto a logons iniciados por provedor de serviços (SP) quanto a logons iniciados por provedor de identidade (IdP), permitindo que os usuários vejam a interface e o conteúdo em seu idioma escolhido.

Consulte este [artigo](/help/migrated/administrators/feature-summary/set-up-interface-language-through-saml.md) para obter mais informações.

## Aprimoramento nas APIs de migração

Anteriormente, os módulos de atividade com links externos migrados usando APIs (`GET /bulkimport/cansync` e `POST /bulkimport/startrun`) não exibiam a opção **[!UICONTROL Marcar como concluído]** para alunos após acessar o link. Esse problema foi corrigido. Agora, os módulos de atividade com links externos migrados por meio de APIs exibirão corretamente a opção **[!UICONTROL Marcar como concluído]** para os alunos.

## Classificação da funcionalidade no aplicativo do aluno

O recurso de classificação no aplicativo do aluno fornece recomendações personalizadas do curso com base no conteúdo e no idioma da interface. &#x200B; Esse aprimoramento simplifica o processo para que os alunos encontrem cursos em seu idioma de preferência e utilizem opções de classificação mais inteligentes.

Consulte este [artigo](/help/migrated/learners/feature-summary/catalogs.md#sorting-functionality-in-the-learner-app) para obter mais informações.

+++

+++Atualização 98: versão de novembro de 2024 do Adobe Learning Manager

**Data de lançamento**: 16 de novembro de 2024

## Novidades desta versão

Consulte [Novidades do Adobe Learning Manager](/help/migrated/whats-new-nov-24.md) para obter mais informações.
+++

+++Atualização 97: versão de julho de 2024 do Adobe Learning Manager

**Data de lançamento:** 13 de julho de 2024

## Novidades desta versão

Consulte [Novidades do Adobe Learning Manager](/help/migrated/whats-new-july-2024.md) para obter mais informações.
+++

+++Atualização 96: A versão de março de 2024 do Adobe Learning Manager

**Data de lançamento:** 16 de março de 2024

## Novidades desta versão

Consulte [Novidades do Adobe Learning Manager](/help/migrated/whats-new-march-2024.md) para obter mais informações.
+++

+++Atualização 95: A versão de novembro de 2023 do Adobe Learning Manager

**Data de lançamento:** 18 de novembro de 2023

## Novidades desta versão

Consulte [Novidades do Adobe Learning Manager](/help/migrated/whats-new-november-2023.md) para obter mais informações.
+++

+++Atualização 94

**Data de lançamento:** 23 de agosto de 2023

## Novidades desta atualização

* Selecione o ícone de engrenagem do reprodutor para alterar a qualidade do vídeo.
* Altere a qualidade e a velocidade de um vídeo nas redes sociais.
+++

+++Atualização 93: versão de julho de 2023 do Adobe Learning Manager

**Data de lançamento:** 10 de julho de 2023

Novidades desta versão

### Recomendações aprimoradas

O Adobe Learning Manager introduziu um sistema de recomendação novo e aprimorado para os cursos. Esse recurso de recomendações usa algoritmos de IA e interesses de usuários, como produtos, funções e níveis, para fornecer recomendações de conteúdo personalizadas.

### Várias Inscrições

Nesta versão do Adobe Learning Manager, estamos introduzindo o recurso de várias inscrições para alunos que permite que eles se inscrevam em mais de uma instância de um curso em um período ou em diferentes períodos de tempo.

### Descontinuação Do Conector Exavault

Esta versão do Adobe Learning Manager incluirá um novo conector, que usará o protocolo SFTP da família AWS Transfer.

Para obter mais informações, consulte [Novidades do lançamento do Adobe Learning Manager em julho de 2023](/help/migrated/whats-new-2023-july.md).
+++

+++Atualização: 92

**Data de lançamento:** 23 de junho de 2023

**Erros corrigidos nesta atualização**

* Depois de concluir um módulo, a API Grade não é acionada automaticamente, o que resulta na exibição da marca de seleção verde como esperado na Interface do usuário.
* Depois de concluir alguns módulos em um caminho de aprendizado ou uma certificação, a marca de seleção verde, que indica a conclusão bem-sucedida, não é exibida conforme esperado.
* O Adobe Learning Manager não é iniciado como esperado após o carregamento de um CSV de usuário com campos incorretos.
* O pop-up de aviso sobre como entrar em contato com o administrador também exibe outros endereços de e-mail.
* Todas as medalhas obtidas por um aluno não são exibidas na resposta.
* Durante a inscrição do usuário, um nome de usuário com &quot; &quot; deve ser aceito.

#### Reprodutor

* Adicione um menu para selecionar a resolução da tela ao reproduzir um vídeo.
+++

+++Atualização 91

**Data de lançamento:** 01 de junho de 2023

### Conectores

* O conector do Adobe Connect requer APIs para enviar tokens CSRF. Para obter mais informações, consulte Melhorar a segurança da conta da Adobe Connect.

### Alteração da cadeia de caracteres

* Renomeamos a cadeia de caracteres Classificar este treinamento para Classificar este curso, Classificar este caminho de aprendizado ou Classificar esta certificação, com base no treinamento que o aluno faz. Dependendo do tipo de treinamento, um aluno vê a sequência de caracteres de acordo.

### Erros corrigidos nesta atualização

* A descrição do aplicativo para dispositivos móveis Adobe Learning Manager da Play Store diz incorretamente que um aluno pode fazer um curso offline.
* Ocorreram problemas ao migrar o conteúdo (module_version.csv e course_module.csv) do LinkedIn para o Adobe Learning Manager.
* Se uma conta estiver em um estado inativo e tiver sido criada há mais de três anos, todos os usuários da conta serão excluídos do GDPR, independentemente do status dos usuários.
* No Aplicativo do instrutor, quando você define o limite da lista de espera para zero em uma sessão e salva a sessão, a interface do usuário exibe incorretamente &quot;Não aplicável&quot; em vez de zero.
* Ao gerar transcrições do aluno para o conector do Power BI, a coluna Duração do módulo ou treinamento (min) exibe valores nulos para determinados módulos de sala de aula ou de sala de aula virtual.
* Depois de marcar um curso como concluído para alunos em uma ou várias instâncias, todos os alunos do curso são marcados como concluídos, não apenas os alunos na instância ou instâncias atuais.
+++

+++Atualização 90

**Data de lançamento:** 04 de abril de 2023

### Erros Corrigidos Nesta Atualização

O logon no SAML falhará se o URL de logon com SSO contiver entity_id.
+++

+++Atualização 89: A versão de março de 2023 do Adobe Learning Manager

**Data de lançamento:** 01 de abril de 2023

### Novidades desta atualização

**Aprimoramentos na Experiência ILT (Instructor Led Training, treinamento ministrado por instrutor)**

Foram feitos vários aprimoramentos na experiência ILT (Instructor-Led Training, treinamento ministrado por instrutor). Os principais aprimoramentos incluem: capacidade de filtrar sessões de sala de aula com base no local, capacidade de alternar instâncias (VILT) sem perder o progresso, um novo “Assistente de agendamento” para gerenciar conflitos em professores de reserva e salas de aula, capacidade de anexar “Habilidades” aos professores e escolher professores com base nas habilidades.

**Melhorias na Lista de Verificação de Observação**:

Os autores agora podem selecionar “Gerente” e “Gerenciador de armazenamento” como o Observador para listas de verificação. Os gerentes podem visualizar e concluir as listas de verificação na interface do gerente sem precisar trocar a função para um professor. A notificação é enviada a um gerente quando uma lista de verificação é atribuída a ele.

**Usar qualquer câmera de aplicativo/smartphone para digitalizar códigos QR do Learning Manager**

Os alunos agora poderão usar qualquer aplicativo de digitalização do QR Code ou a câmera do smartphone para digitalizar os códigos QR gerados pelo Learning Manager para inscrição no curso, conclusão e muito mais.

**Aprimoramentos nos Relatórios**

Um novo relatório de utilização de instrutor, o relatório de revisão de treinamentos, o relatório de ajudas de tarefa e outros aprimoramentos na geração de relatórios.

**Suporte para Sessões &#39;Híbridas&#39;**

O Adobe Learning Manager agora oferece suporte à capacidade de criar sessões “híbridas” de ILT (Instructor Led Training, treinamento ministrado por instrutor). As sessões virtuais do ILT podem ser criadas com informações opcionais de local para que os alunos possam também participar da sessão pessoalmente, se estiverem disponíveis no local.

**Acompanhamento de progresso melhor para sala de aula e ILT virtual**

Os módulos Sala de aula e ILT virtual agora oferecem a capacidade de relatar o status do questionário de um aluno (aprovado ou reprovado) junto com o status de participação. Portanto, a participação e o sucesso do questionário podem ser considerados para decidir o progresso do aluno.

**Aplicativo Adobe Learning Manager para Microsoft Teams**

O novo aplicativo Adobe Learning Manager no Microsoft Teams foi desenvolvido para promover o aprendizado no fluxo de trabalho e impulsionar o aprendizado social. Os alunos poderão acessar o conteúdo de aprendizado na plataforma Microsoft Teams sem a necessidade de mudar para um navegador. Entre em contato com seu CSAM para obter a versão beta do aplicativo Adobe Learning Manager no MS Teams.

### Erros corrigidos nesta atualização

**Curso**

* Um autor personalizado não pode visualizar um módulo quando o curso está no estado &quot;UNDER_CONSTRUCTION&quot;. A resposta mostra o Erro 404.
* O título do curso na página do curso/adicionar de um aplicativo do autor excede quando o título do curso ultrapassa determinado limite de caracteres.

**Autor**

* No aplicativo Autor, o título do curso (se for longo) excede os limites da página ao criar um curso.
* Às vezes, um curso é adicionado, mesmo que nenhum autor seja selecionado.

**Relatórios do painel**

* As dicas de ferramenta são exibidas corretamente quando o idioma da interface é inglês, mas gera um erro de console quando o idioma da interface é diferente.
* Renomeie “Obrigatório” para “Obrigatório” no painel do aluno.

**Aplicativo do professor**

* O formato de hora no aplicativo do professor não é consistente com os outros aplicativos.

**Redes sociais**

* Para certos tipos de postagens, após a postagem, o painel social não abre como esperado.

**Admin**

* Um usuário com uma função personalizada não pode baixar recursos ao visualizar um curso.

**Modelos de e-mail**

* Quando um aluno cancela a inscrição em um programa de aprendizado que contém um curso de sala de aula/sala de aula virtual, ele não recebe nenhum e-mail de cancelamento.

**Ajudas de tarefa**

* Não é possível ver o nome do curso no widget Ajuda de tarefa.

**Publicação**

* A descrição do módulo adicionada no Adobe Captivate não fica visível no Learning Manager quando o módulo é publicado no ALM.

**Campos ativos**

* Quando um CSV com um grande número de registros está em processo, leva um tempo significativo, durante o qual, se um usuário fizer logon e inserir um valor para um dos atributos, ele poderá criar um novo grupo de usuários que poderá resultar em erros de CSV. Para corrigir isso, quando a importação de CSV estiver em andamento, a mensagem pop-up do atributo Campos ativos será desativada e reativada assim que o upload do CSV for concluído.
* Se a coluna no arquivo csv de Usuários tiver o mesmo nome do campo ativo de usuários externos, o carregamento do csv falhará.

**Correções relacionadas à API**

* Na resposta learningObjects, o atributo bookmark está ausente.
* Uma entrada de acesso é criada ao gerar tokens de atualização oauth para usuários excluídos.
* A API do LO retorna o formato lo incorreto, pois os módulos de pré-trabalho foram considerados para calcular o tipo de curso junto com o conteúdo principal.

**Problemas conhecidos nesta atualização**

* O botão Compartilhar no catálogo do aluno não funciona conforme o esperado no navegador safari e no aplicativo MS Teams para dispositivos móveis e iPad.
* As notificações não são exibidas na guia Atividade depois que o aplicativo é removido em outros computadores.
Nada acontece quando você clica nas notificações na guia Atividade do aplicativo no iPhone 14.
* No aplicativo MS Teams, as notificações do Learning Manager (conclusão, inscrição, prazo e encerramento) não exibem o status e o nome do curso na guia Atividade.
* Um pop-up com conteúdo XML é exibida quando o administrador de integração não aprova o aplicativo MS Teams.
* O idioma da interface do usuário no aplicativo Adobe Learning Manager no MS Teams às vezes não muda conforme esperado quando o idioma é alterado.
* Não é possível interagir com a primeira notificação quando o foco está no Iframe (Guias Início e Catálogo).

**Limitações do aplicativo Adobe Learning Manager para dispositivos móveis**

* Exibição de conteúdo offline.
* Exibição em grade/lista na página Catálogo/Meu aprendizado.
* Várias tentativas de fazer um curso.
* Prazo final para inscrição em um cartão do curso.
* Em dispositivos iOS, as notificações por push não aparecem quando o aplicativo está em primeiro plano.
* Links profundos em notificações push não são redirecionados para a página de aterrissagem desejada.
* Clicar no botão Registrar interesse redirecionará para a Web.
* Ao responder ou comentar no Aprendizado Social, você não poderá anexar um arquivo.
* Você não poderá fazer logon no LinkedIn Learning.
+++

+++Atualização 88

**Data de lançamento:** 7 de março de 2023

### Melhorias De Desempenho Nesta Versão

Quando uma inscrição em massa de alunos é executada, não haverá nenhum arquivo de registro gerado para cada aluno.
Otimizamos o processamento de planos de aprendizado para contas grandes. Isso evita quaisquer problemas ou lentidão na pesquisa.
+++

+++Atualização 87

**Data de lançamento:** 1 de março de 2023

## Erros Corrigidos Nesta Atualização

* Um aluno não recebia o e-mail de cancelamento de sessão se o módulo CR/VC fosse removido do curso inscrito.
* Altere GetNotificationData de GET para POST. A implementação original produziu o erro, **IllegalArgumentException: o cabeçalho da solicitação é muito grande**, que levou a notificações com falha.
+++

+++Atualização: 86

**Data de lançamento:** 17 de fevereiro de 2023

### Erro Corrigido Nesta Versão

No aplicativo do aluno, a pesquisa de usuários e grupos de usuários está falhando devido a alguns problemas com as configurações de localidade.
+++

+++Atualização 85

**Data de lançamento:** 13 de fevereiro de 2023

### O que mudou nesta atualização

Adição de suporte para código de idioma de quatro letras ao filtrar idiomas em GET learningmanagerapi/v2/learningObjects.

### Erros Corrigidos Nesta Atualização

Para algumas localidades, a pesquisa retorna resultados incorretos.
Os metadados do curso são substituídos quando o curso tem mais de uma variante da mesma localidade.
+++

+++Atualização 84

**Data de lançamento:** 2 de fevereiro de 2023

### O que mudou nesta atualização

**Relatório de ajuda de tarefa**

Esta atualização apresenta um novo relatório de ajuda de tarefa que lista todas as ajudas de tarefa na conta.

**Controle de versão**

Adicionamos o controle de versão para recursos ao adicionar os recursos durante a criação de um curso.

**Relatório de tentativas**

Você pode exibir um relatório de todas as repetições e revisões feitas por um aluno para cada treinamento.

**API de redefinição de módulo**

Um administrador agora pode redefinir um módulo usando a API de redefinição de módulo. Para mais informações, consulte [Referência da API do Adobe Learning Manager](https://captivateprime.adobe.com/docs/primeapi/v2/).

**Modelo de e-mail**

Para alguns modelos de e-mail, agora você pode adicionar um pré-requisito ao modelo.

**Outras alterações**

* Você pode adicionar um curso aprovado pelo gerente como pré-requisito.
* Melhoria de desempenho ao atualizar o painel de resumo do aprendizado.
* As IDs de e-mail e de conta são verificadas antes do envio de um relatório de rejeição.

### ERROS CORRIGIDOS NESTA ATUALIZAÇÃO

* Nomes de autor duplicados aparecem na página de visão geral do curso.
* Um hiperlink na página de criação da conta levou ao Erro 404.
* A localidade tcheca não refletia conforme o esperado nas configurações do reprodutor.
* Em alguns casos, as habilidades são exibidas como indefinidas para alunos em andamento e não iniciados.
* O tempo gasto em vários dias mostra o tempo diferente gasto na transcrição do aluno e nos relatórios de inscrição.
* O botão Voltar não responde para os perfis de administrador e gerente no curso > Pontuação do quiz L2 > guia Por pergunta e Presença e pontuação, respectivamente.
* Em alguns locais, em um modelo de email, parte do conteúdo no corpo do email está ausente e a tradução do idioma no modelo não é consistente.
+++

+++Atualização 83

**Data de lançamento:** 18 de janeiro de 2023

### O que mudou nesta atualização

**Nova coluna**

Uma nova coluna, **unenrollmentAllowed**, é adicionada a course.xlsx. Baixe o arquivo deste manual.

**Conector do Linkedin Learning**

Para o conector do LinkedIn Learning, há uma nova caixa de seleção apresentada que aluno pode cancelar a inscrição na página Filtros. Para mais informações, consulte [Conector de aprendizado do LinkedIn](/help/migrated/integration-admin/feature-summary/connectors.md).

### Erros Corrigidos Nesta Atualização

* Ao passar o mouse sobre os gráficos de barras, a dica de ferramenta do relatório do painel aparece conforme esperado.
* Em Relatórios na atividade do usuário, o relatório Tempo gasto no aprendizado exibe dados incorretos para dados diários/mensais.
* Em alguns casos, o gráfico de pontuação do questionário exibe valores incorretos.
* Em um curso com conteúdo SCORM com várias tentativas definidas, quando um aluno tenta o curso, o botão Rever é desativado.
* Em alguns casos, após inscrever um aluno em um curso e baixar um registro de auditoria de e-mail, o e-mail é entregue, mas não aparece no registro.
* O convite do calendário para um professor deve incluir o professor de texto no assunto.
* O ícone do cartão de treinamento não reflete na recomendação de cursos relacionados e nos cartões do plano de aprendizado presentes na página de visão geral do curso.
* Nas configurações da página inicial do aluno, adicione uma seção Salvo por mim.
* Para determinadas contas, um usuário é solicitado a fazer logon SSO para uma conta em que a ID Adobe é necessária.
* Em fusos horários com horário de verão, o campo &#39;start_time&#39; é calculado com base na diferença de hora atual, não com base na diferença de hora na data e hora de início reais. Isso causou convites com horários incorretos.
* Sempre que uma certificação se repete, uma cópia dos cursos subjacentes é criada internamente no banco de dados. Esses cursos então aparecem em busca, ao contrário do comportamento esperado.
* Quando o upload de um CSV falha, você não recebe nenhuma notificação por e-mail.
* Se os nomes dos campos ativos forem longos, eles desaparecem quando arrastados e soltos. Depois disso, o botão Salvar também não funciona conforme o esperado.
* Um relatório de sessão não é exportado por meio da página de participação e pontuação de um curso se o primeiro usuário no relatório tiver um registro na tabela de níveis de atividade com o comentário como nulo.
* Ao usar a conta de administrador para recuperar as medalhas, você pode classificar a lista conforme esperado. Mas quando você executa o mesmo para um aluno, os resultados não são classificados.
* Se você escolher um curso nos resultados da pesquisa e tentar voltar aos resultados usando o botão Voltar, os resultados da pesquisa desaparecem.
* Nem todos os usuários são adicionados a um grupo de usuários como professores em uma sessão.
* Modelos que contêm vários modelos de usuário, seu assunto é substituído por alguns valores.
+++

+++Atualização 82

**Data de lançamento:** 15 de dezembro de 2022

* A API do GET agora inclui informações de preços, se disponíveis.
* Uma nova coluna, Concluído por, é adicionada aos relatórios LT. Isso ajuda o administrador a identificar a fonte de conclusão de um LO.
* Adicionamos um novo módulo ILT que pode gravar o status de aprovação/reprovação do aluno junto com a participação. Os professores agora podem marcar um aluno como participou com aprovação ou participou com reprovação.
* Um administrador agora pode exigir que os alunos concluam e sejam aprovados antes de consumir o próximo módulo/curso. Isso se aplica a pré-requisitos, cursos solicitados e LPs.

**Correções de erros**

* Problemas do idioma Bahasa de experiência móvel imersiva na barra lateral e rodapé.
* Correções da exibição imersiva relacionadas à visualização do módulo.
* Uma pesquisa do curso em administrador e autor retorna resultados em um local diferente do local digitado.
* As alterações nos modelos de e-mail de boas-vindas não foram salvas após a edição.
* Os usuários com IDs de e-mail e Adobe IDs diferentes não conseguiam fazer logon no aplicativo móvel.
* Os usuários foram identificados incorretamente ao ingressar nas sessões de aula virtual do Zoom/BJ.
+++

+++Atualização 81 - Versão de novembro de 2022 do Adobe Learning Manager

**Data de lançamento:** 05 de novembro de 2022

**Observação:** com esta versão do Adobe Learning Manager, os usuários com contas inativas não podem mais acessar suas contas usando subdomínios. As contas podem ser acessadas usando a ID da conta ou usando a página acapindex.html e inserindo a ID de e-mail.

### Novidades desta versão

A versão de novembro de 2022 do Adobe Learning Manager consiste no seguinte:

* Configuração de SSO múltiplo
* Suporte ao recurso não conectado
* Melhorias na página de visão geral do treinamento
* Personalização do reprodutor
* Representação do aluno e do gerente

**Observação:** com a versão de novembro de 2022 do Adobe Learning Manager, o Zoom descontinuará a autenticação [JWT até junho de 2023](https://marketplace.zoom.us/docs/guides/auth/jwt/). Da mesma forma, o conector do Zoom com JWT continuará funcionando até a data mencionada, mas recomendamos que os usuários criem um aplicativo OAuth de servidor para servidor para substituir a funcionalidade na conta dele. Toda nova conexão terá a autenticação OAuth do Zoom por padrão.

### Erros corrigidos nesta atualização

* Como aluno, quando você tenta acessar um programa de aprendizado com mais de 10 cursos no dispositivo móvel, uma mensagem de erro é exibida.
* Se um curso definiu um lembrete para ser enviado n dias após o fim do prazo, o e-mail está sendo enviado após n dias, conforme esperado, mas o número de dias em que o prazo foi perdido é n-1 em vez de n.
* Um vídeo não é carregado no reprodutor se o feedback L1 estiver ativado para o curso no aplicativo do aluno e o usuário tiver apenas uma função de aluno.
* Um e-mail de lembrete de conclusão não exibe a hora no fuso horário do usuário conforme esperado.
* As transcrições do aluno geradas por relatórios do painel não obedecem os filtros e exibem mais informações do que o necessário.
* Não é possível selecionar conteúdo no qual o idioma da interface não é adicionado como idioma do conteúdo.
* Ao se registrar automaticamente em um curso pela segunda vez, o URL exibido estava incorreto.
* Quando um professor é removido de uma sessão de sala de aula virtual, ele não recebe nenhum e-mail notificando-o do cancelamento da sessão.
* O texto “minuto” em um bloco na página de treinamento do aluno não é traduzido para o indonésio bahasa como esperado.
* O painel Conformidade exibe dados incorretos para alunos que não estão em conformidade.
* Ao adicionar um relatório, não é possível selecionar cursos ou catálogos nos quais o idioma da interface não foi adicionado ao idioma do conteúdo.
* Adicionamos os seguintes idiomas de conteúdo nesta versão:
  * Búlgaro
  * Flamengo
  * Português (Brasil)

### Problemas conhecidos desta atualização

* Em alguns casos, o gráfico de pontuação do questionário não é exibido conforme esperado. Ao redimensionar o gráfico, um espaço em branco é exibido no início. Além disso, nem todas as perguntas são exibidas e os dados incorretos são exibidos intermitentemente.
+++

+++Atualização 80

**Data de lançamento:** 20 de setembro de 2022

* Os problemas de logon no aplicativo móvel no iOS foram corrigidos.
* Corrigido um problema com e-mails rejeitados.
* Os professores eram notificados incorretamente mesmo antes de os envios terem sido feitos pelos alunos.
* Um professor recebe uma notificação por e-mail mesmo que um aluno não tenha enviado uma atividade.
* Depois de criar uma sessão de aula virtual no MS Teams ou no Adobe Connect, os professores não recebem os convites de sessão.
* Status incorreto em um Caminho de Aprendizado.
* Desempenho aprimorado do aplicativo.
+++

+++Atualização 79

**Data de lançamento:** 18 de agosto de 2022

* A confirmação de convite do calendário para sessões ILT/VILT agora funciona com o calendário do Google.
* Um gerenciador de loja agora pode ver notificações para usuários abaixo deles, mesmo se eles forem removidos como um gerenciador de pessoas.
* Em alguns casos, a inscrição no curso falha e exibe o Erro 500.
* Em alguns casos, não é possível modificar uma instância virtual do curso para Equipes.
* Os administradores e professores podem adicionar comentários para usuários que não participaram de sessões ILT/VILT.
* Melhorias no desempenho ao baixar relatórios de tamanho grande.
* Quando o e-mail de um usuário é rejeitado, o administrador recebe uma notificação por e-mail. O e-mail contém um link que, quando clicado, baixa um CSV com a lista de usuários cujos e-mails foram rejeitados. O administrador pode tomar as medidas necessárias.
  * O e-mail é acionado quando um e-mail retorna ou é rejeitado.
  * O e-mail é acionado uma vez por dia para todos os administradores adicionados à lista.
  * O link expira em sete dias.
* Uma mensagem de erro é exibida ao tentar integrar uma conta do Adobe Connect já integrada a outra conta do Learning Manager.
+++

+++Atualização 78

**Data de lançamento:** 4 de agosto de 2022

### Erros corrigidos nesta atualização

* Se você tiver um curso que contém um módulo com uma visualização e usar uma API para recuperar os recursos do curso, a resposta não conterá nenhum dado de location, contentZipUrl e contentStructureInfoUrl.
* Resposta incorreta após enviar uma solicitação XAPI do documento Swagger, onde o nome do domínio é learningmanager.
* Na resposta da API /boards/{id}/posts, a propriedade “post.attributes.myPoll” aparece como um objeto vazio.
* Em alguns casos, para um usuário não conectado, o botão Adicionar ao carrinho é desativado para alguns cursos ou planos de aprendizado.
* URL de subdomínio incorreto na página de identidade visual.
+++

+++Atualização 77

**Data de lançamento:** 24 de maio de 2022

**Problemas corrigidos nesta atualização:**

* Os novos cursos não respeitam a sequência no aplicativo Salesforce. Se você alterar a sequência, o curso não será exibido na sequência desejada.
* Depois de modificar as configurações na página inicial clássica e salvá-las, as alterações não são salvas conforme esperado. Isso acontece intermitentemente.
* O código HTML é exibido quando os alunos verificam suas notificações, o que afeta negativamente a experiência.
* No painel, o tempo gasto no aprendizado é exibido incorretamente como zero horas.

## ATUALIZAÇÃO: O Adobe Learning Manager será renomeado para Adobe Learning Manager

Este é uma atualização sobre uma alteração futura que ajudará você a se preparar para isso.

O **Adobe Learning Manager como um produto será renomeado para Adobe Learning Manager em julho de 2022**. Isso é um esforço estratégico feito para refletir com mais precisão o alinhamento do produto com determinadas prioridades de negócios.

A equipe de produto está tomando todas as medidas para garantir que não haja impacto no uso da plataforma. Você pode continuar a utilizar o produto como habitualmente. Os administradores da plataforma podem notar o novo nome da marca em determinadas telas em julho.

Como parte dessa alteração, os URLs de acesso do Learning Manager são afetados.

Por exemplo, se a URL de acesso da sua conta for `https://learningmanager.adobe.com/XYZ`, a nova URL será `https://learningmanager.adobe.com/XYZ`.

Todos os URLs existentes continuarão funcionando.

Para concluir esta ação, contate o departamento de TI da sua organização. Para obter mais informações, entre em contato conosco em `learningmanagersupport@adobe.com`.
+++

+++Atualização 76

**Data de lançamento:** 20 de abril de 2022

* Correções nas terminologias do produto em alguns relatórios do painel.
* Uma barra dupla (&quot;//&quot;) no URL de um ponto de extremidade resultou em erros de validação.
* Após atualizar uma página, a porcentagem de conclusão e os últimos campos visitados exibiram informações incorretas.
* Fizemos algumas alterações em como o valor Certificado ou um plano de aprendizado é calculado.
* Um administrador personalizado podia adicionar todos os usuários como professores, mesmo que tivesse permissão para adicionar apenas um usuário.
* Em um PDF de medalha, uma data de conclusão incorreta era exibida.
+++

+++Atualização 75

**Data de lançamento:** 29 de março de 2022

* Em algumas contas, após copiar o csv bruto no local do FTP, a importação do usuário não ocorre conforme o esperado e há várias notificações de erros.
* Em versões anteriores do Learning Manager, para configurar um conector do Zoom, era necessário configurar primeiro o FTP do Exavault para copiar o arquivo csv. Nesta versão, o conector FTP não será mais usado para o arquivo csv e, portanto, você não precisa configurar primeiro o FTP.
+++

+++Atualização 74: Instância do Learning Manager AWS India

**Data de lançamento:** 15 de fevereiro de 2022

### Visão geral

Uma [instância](https://learningmanagerapac.adobe.com/acapindex.html) do Learning Manager agora será hospedada no AWS em Mumbai (ap-south-1). Para clientes que usam essa instância da Índia, as informações de identificação pessoal (PII) e os registros de aprendizado do usuário serão armazenados somente na região da Índia.

### O que é suportado

A instância da Adobe Learning Manager India está ao mesmo nível de outras instâncias, como regiões da UE e dos EUA, em termos de recursos. Existem alguns recursos que não são suportados na instância da Índia. São eles:

* Pagamento com cartão de crédito para compra de vagas
* catálogo de conteúdo do Creative Cloud
* Aplicativo Slack
* **&#42;** Aguardando certificação para conformidade com SOC2

### Perguntas frequentes

**Qual é a diferença entre esta instância em Mumbai e outros ambientes exclusivos para AWS?**

Não há diferença. A instância em Mumbai é igual as instãncias [AWS EUA](http://learningmanager.adobe.com/) ou [AWS UE](http://learningmanagereu.adobe.com/). Essa instância é hospedada na Índia e todos os registros de aprendizado e dados do usuário permanecem nesse país. Os seguintes recursos não são suportados na instância da Índia:

* Pagamento com cartão de crédito para compra de vagas
* catálogo de conteúdo do Creative Cloud
* Aplicativo Slack
* **&#42;** Aguardando certificação para conformidade com SOC2

**Este ambiente estará em conformidade com o CCF (Common Controls Framework)?**

Sim A nova instância está em conformidade com o CCF (Common Controls Framework).
+++

+++Atualização 73

Data de lançamento: 05 de fevereiro de 2022

* O suporte a modelos de e-mail já está disponível para idiomas de conteúdo, incluindo húngaro e finlandês.
+++

+++Atualização 72 - Versão de janeiro de 2022 do Learning Manager

Data de lançamento: 15 de janeiro de 2022

### Novidades e alterações

* Adicionar locais de sala de aula
* Alterações de gamificação
* Conector do Microsoft Teams
* Alterações de API
* Alterações na Web imersivas para dispositivos móveis

<!--
For more information, see What's new in the [**January 2022 release of Adobe Learning Manager**](../whats-new.md).

-->

### Erros corrigidos nesta versão

**Biblioteca de conteúdo**

* A pesquisa de arquivos de conteúdo em pastas de conteúdo privadas não estava funcionando para usuários com privilégios de função personalizados. Esse problema já foi corrigido.

**Cursos**

* A exclusão de um curso ou de uma programação de aprendizado não era possível se eles tivessem uma associação histórica com um plano de aprendizado. Esse problema já foi corrigido. Agora, os usuários podem excluir um curso ou uma programação de aprendizado se não estiverem associados a um plano de aprendizado.
* Ao visualizar um curso ou caminho de aprendizado, se o arquivo de recurso tiver um nome longo sem espaços, o nome do arquivo não será quebrado conforme esperado e transbordará para a próxima linha. Esse problema foi corrigido.
* No caso da sala de aula virtual, anteriormente você podia criar um módulo sem selecionar qualquer sistema de conferência de sala de aula virtual por meio de uma nova instância; o URL da sala de aula virtual não tinha as informações necessárias. Isso agora é evitado por uma mensagem de erro no estágio de criação do módulo solicitando que você especifique o sistema de conferência de sala de aula virtual antes de salvar o módulo.
* A página da lista de espera estava exibindo uma mensagem de banner incorreta nos usuários registrados, que foi removida agora.
* No caso do cancelamento de inscrição em massa dos cursos, o pop-up para inserir IDs de e-mail não era exibido, o que foi corrigido.
* A opção de enviar e-mail aos alunos na guia Participação e pontuação no aplicativo do administrador e professor não excluía os alunos desmarcados após a execução de todas as operações selecionadas. Portanto, o Learning Manager estava enviando um e-mail a todos os alunos. Agora esse problema foi corrigido.
* O relatório de inscrição é exibido como “Não iniciado”, mesmo que um aluno já tenha concluído o curso.

**SSO**

* Na configuração de SSO, se a ID da entidade tivesse espaços de treinamento ou de entrelinha, a configuração de logon não funcionava. Isso agora está sendo tratado como parte da correção.

**Comunicados**

* Como administrador, as datas de início e término de um comunicado não eram salvas se a interface e o idioma do conteúdo fossem definidos como Deutsch/Espanol. Agora esse problema foi corrigido.

**Modelo de e-mail**

* Convites de sessão que se estendem por vários dias, nos quais os convites não refletem as informações corretas sobre os dias que são bloqueados em alguns clientes de e-mail. Esse problema já foi corrigido.
* A variável “Nome do local” estava ausente no modelo de e-mail “Lembrete da próxima sessão” para alunos na localidade alemã. Isso já foi adicionado.
* O link para criar a conta como parte do e-mail de boas-vindas para o usuário não estava considerando a localidade do usuário, o que foi corrigido.

**Lembretes de email**

* Se os alunos foram inscritos no treinamento por meio de um plano de aprendizado, os e-mails de lembrete de conclusão eram enviados várias vezes com base no número de edições feitas nas datas de conclusão do mesmo plano de aprendizado. Agora esse problema foi corrigido.

**Usuário**

* A mensagem mostrada ao usuário quando sua conta está inativa/suspensa foi aprimorada, indicando que ele deve entrar em contato com o administrador para que suas contas sejam habilitadas novamente.

**Atividade**

* Um professor não podia ver os envios do aluno se o nome do arquivo de envio tivesse um caractere especial. Esse problema já foi corrigido.

**Denunciar**

* Um administrador não conseguia baixar o relatório de inscrição do curso se ele contivesse um aluno que estava inscrito indiretamente neste curso por meio de uma programação de aprendizado flexível, mas ainda não tinha escolhido uma instância para este curso no caminho de aprendizado. Agora esse problema foi corrigido.
* Reorganizar relatórios no painel de relatórios para funções de administrador e gerente não estava preservando o estado da ordem de relatórios. Agora esse problema foi corrigido.

**Conteúdo**

* O conteúdo de áudio no treinamento não era reproduzido automaticamente na visualização como modo de aluno devido às políticas de reprodução automática do navegador. Agora isso foi corrigido para navegadores compatíveis, exceto o Safari.

**Gamificação**

* Se um aluno externo foi convertido como aluno interno na mesma conta, ele não conseguia acessar o quadro de classificação de gamificação no aplicativo do aluno. Agora esse problema foi corrigido.

**Player**

* O reprodutor não mostrava uma mensagem de aviso quando o usuário tentava pular módulos em um curso ordenado com o tipo AICC de módulos. Esse problema já foi corrigido.
* Para certos cursos adquiridos com módulos de vídeo em caso de LMS sem periféricos, a reprodução não funcionava para certos usuários. Esse problema já foi corrigido.

**Painel do gerente**

* Um gerente não podia exportar o relatório para sua equipe direta da página de habilidades da equipe do Painel do Gerente. Agora esse problema foi corrigido.

**Publish**

* Na instância europeia do conteúdo do Learning Manager que foi publicado diretamente no Adobe Learning Manager pelo Adobe Captivate, o conteúdo estava sendo publicado no local Deutsch por padrão. Esse problema já foi corrigido.

**API**

* O campo de duração foi adicionado ao modelo de ajuda de tarefa.
* Para as APIs de recomendação, às vezes uma solicitação GET retorna o Erro 500.
* Ao migrar treinamentos por meio do Exavault e se o texto contivesse caracteres que não fossem do inglês, ele costumava ser atualizado com caracteres residuais no texto. Agora esse problema foi corrigido.

**Localização**

* `NormalTextRun  BCX0 SCXW38820519 For the`Aplicativos de administrador, autor e aluno, parte do conteúdo em alemão não aparece conforme esperado.

## Problemas conhecidos nesta versão

* Na página Aprendizado social, ao criar uma publicação, não é possível gravar um áudio ou carregar o áudio depois de tocar no botão do microfone. Essa é uma limitação do navegador.
* No iOS, os arquivos de áudio H264 e WMA não são compatíveis com o navegador para dispositivos móveis.
* Os alunos que têm um + em seu endereço de e-mail não têm o progresso marcado. Isso é depois que eles fazem um curso de sala de aula virtual em Microsoft Teams.
* No navegador Safari para dispositivo móvel, os alunos não poderão carregar mais de 200 mb de arquivo no Aprendizado social. Esta é uma limitação do navegador.
+++

+++Atualização 71

Data de lançamento: 17 de novembro de 2021

### Compartilhar treinamento com gerentes

O Laerning Manager oferece um painel de conformidade para todos os administradores e gerentes. Os gerentes acham muito útil controlar a conformidade dos membros da equipe para um treinamento específico. Ao mesmo tempo, os administradores gostariam que todos os gerentes adicionassem treinamentos de conformidade ao painel e os monitorassem.

No Learning Manager, o fluxo de trabalho **Compartilhar com Gerentes** permite que os administradores compartilhem treinamentos com gerentes, para que eles possam ser adicionados ao Painel de Conformidade de um gerente. Assim, os gerentes não precisam executar nenhuma ação e podem começar a monitorar a conformidade imediatamente.

Para obter mais informações, consulte [**Compartilhar treinamento com gerentes**](../administrators/feature-summary/reports.md#share_training_managers).

### Erros corrigidos nesta atualização

* Se houver duas contas e o recurso Caminho de aprendizado aprimorado estiver desativado e houver um catálogo compartilhado da primeira conta para a outra, então o Caminho de aprendizado na segunda conta terá seções duplicadas na página do curso.
* Um FTP personalizado agora suporta sftp:// além de http:// e https://
* O conector Exavault agora usa APIs V2.
* Em alguns casos, a qualidade dos vídeos era inferior ao ideal. O problema já foi corrigido.
* Mesmo após um aluno ter concluído um curso obrigatório e aprovado pelo gerente, a certificação permanece no estado Aprovação pendente.
* Se os nomes dos autores contiverem caracteres acentuados, a migração do curso falhará.
* Se o Campo ativo tiver valores em maiúsculas, ele não será salvo como esperado.
* Não é possível filtrar Caminhos de aprendizado com base em habilidades.
* Quando um administrador cria uma instância e adiciona uma nova sessão, um professor não recebe o e-mail de convite da sessão. Esse problema ocorre nos cursos por videoconferência no Zoom.
+++

+++Atualização 70

Data de lançamento: 28 de outubro de 2021

### Erros corrigidos nesta atualização

* Em alguns casos, as informações sobre um caminho de aprendizado não são refletidas em uma transcrição do aluno.
* O texto dentro da caixa de diálogo **Marcar conclusão** é atualizado para refletir que a operação é irreversível.
* A API dos objetos de aprendizado, em alguns casos, retornou um erro de metadados.
+++

+++Atualização 69 - Versão de outubro de 2021 do Learning Manager

**Data de lançamento:** 09 de outubro de 2021

### Caminho do aprendizado

A **versão de outubro de 2021 do Adobe Learning Manager** apresenta o conceito de Caminhos de aprendizado.

>[!NOTE]
>
>A página **Configurações > Geral** tem uma nova opção para habilitar os recursos estendidos de Caminhos de Aprendizado. Se essa opção estiver ativada, você pode adicionar caminhos de aprendizado em outro caminho de aprendizado. Não é possível alterar a opção depois de ativada.

Os Caminhos de aprendizado substituem o nosso recurso existente de programas de aprendizado. Imagine os programas de aprendizado obtendo aprimoramentos poderosos sem descartar os recursos existentes. Além disso, o recurso é marcado como um caminho de aprendizado.

Para mais informações, consulte [***Caminhos de aprendizado***](../administrators/feature-summary/learning-paths.md).

### Outras alterações

* Novo aplicativo do Salesforce
* Hub de Conteúdo
* Alterações de relatórios
* Relatório de resumo da sessão
* Alterações no sumário do reprodutor
* Alterações de API
* Alterações relacionadas ao conector

Para mais informações, consulte [***Novidades do lançamento do Learning Manager em outubro de 2021***](../whats-new.md).

### Erros corrigidos nesta atualização

* Os modelos de e-mail, como Cancelamento de inscrição no curso, Cancelamento de inscrição no programa de aprendizado ou Cancelamento de inscrição de certificação, não refletem as terminologias de produtos mais recentes, conforme definidas no csv. Agora, o texto padrão nos modelos de e-mail oferecerá suporte a terminologias personalizadas.
* O idioma do usuário no Learning Manager não é suportado no fluxo de trabalho Publicar no Learning Manager. Se o idioma do usuário for diferente, Publicar no Learning Manager acontece em inglês.
* Se você adicionar vários catálogos a uma função personalizada, ocorrerá um erro ao atualizar a função. O limite de número de catálogos foi aumentado em até 50 catálogos.
* Em alguns casos, os treinamentos excluídos ainda são visíveis em um catálogo. Esse problema ocorreu somente no aplicativo de administração e está corrigido.
* Quando a função de gerente era alterada de um usuário para outro, a função de gerente do usuário anterior ainda refletia na interface do usuário. Esse problema já foi corrigido. Esse problema estava presente apenas para usuários externos, não para usuários internos.
* Em alguns cenários específicos para um grande conjunto de usuários que eram importados via csv do usuário, a importação falhava. Esse problema já foi corrigido.
* Uma transcrição de aprendizado não exibe a data de conclusão de um certificado externo se um curso obrigatório for adicionado após a criação do certificado externo e um usuário estiver inscrito nele. Esse problema já foi corrigido.
* Um certificado não exibia o nome localizado do aluno conforme esperado. Esse problema já foi corrigido.
* No caso de sessões de vídeo conferência do Zoom, um professor nem sempre recebia o convite para a sessão. Esse problema já foi corrigido. O professor agora recebe a comunicação necessária.
* Um aluno não recebia convites para uma sessão se os modelos de nível de curso estivessem ativados, mas os modelos de nível de conta estavam desativados. Esse problema já foi corrigido.
* Para fusos horários específicos, lembretes por e-mail eram entregues um dia depois do esperado. Esse problema já foi corrigido.
* Os alunos não recebiam e-mails de notificação de sessão se determinados modelos de e-mail estivessem desativados.
* Caso uma reunião do BlueJeans fosse atualizada por autores ou administradores, o URL da reunião do BJ ficava inutilizável. Esse problema já foi corrigido.
* Ao executar a API GET /LO, em alguns casos, os cursos que faziam parte de um programa de aprendizado não eram retornados.
* Se o aluno tentasse carregar o conteúdo cujo nome tivesse espaço em branco, ele encontraria um erro interno no servidor.
* Os PDF de emblema gerados para os alunos tinham problemas de formatação quando eram gerados em locais diferentes do inglês. Esses problemas já foram corrigidos.
+++

+++Atualização 68

Data de lançamento: 28 de setembro de 2021

### Erros corrigidos nesta atualização

* No navegador móvel, links profundos foram ativados para o seguinte:

  * Todos os painéis
  * Painel público e publicação
  * Painel particular e publicação com acesso
  * Painel particular e publicação sem acesso
  * Painel restrito e publicação
  * Comentário na publicação
  * Resposta ao comentário
  * Perfil de usuário social

* Para contas que usam domínio personalizado, o aplicativo do aluno não exibe o favicon.
* No AEM, o componente do Learning Manager exclui a configuração de outros componentes.
* A página de ajuda para o componemte do AEM é redirecionada para um local incorreto.
* Obtenção e armazenamento externo de e-mails/tokens do usuário para que os usuários possam implementar os seus próprios back-ends de armazenamento em vez de usar nós de usuário da AEM.
* Ao editar a descrição de texto sem formatação em Cursos, Programas de aprendizado, Certificados e Ajudas de tarefa, uma mensagem de aviso é exibida.
* Os relatórios do painel Gerente não são baixados quando um usuário tem funções personalizadas e de gerente.
* Uma compilação por e-mail exibe um valor incorreto da atividade de treinamento.
* Em alguns casos, o Learning Manager se comporta inesperadamente quando você se move do Marketplace de Conteúdo para a página do Aluno.
* No aplicativo Social, os filtros não funcionam conforme esperado na exibição de lista.
* O e-mail de boas-vindas que os usuários internos recebem também é recebido por usuários externos.
* Adicione o widget do Learning Manager no modelo de página no AEM.
* Se quiser publicar novamente um certificado após remover um curso, não será possível fazer isso.
* Os alunos não recebem e-mails que contêm detalhes de uma sessão.
+++

+++Atualização 67 - Atualizações para o Azure

Esta atualização apresenta uma nova instância do Azure.

>[!NOTE]
>
>Os seguintes itens não são suportados na instância:
>
>* [Domínio personalizado](../custom-domain.md)
>* [Compra com cartão de crédito](../administrators/feature-summary/billing-management.md)
>* [Catálogo de conteúdo](../administrators/feature-summary/content-catalogs.md)

+++

+++Atualização 66 - Versão de agosto de 2021 do Learning Manager

A versão de **agosto de 2021** **do Adobe Learning Manager** visa melhorar os fluxos de trabalho da Experiência do aluno, Relatórios e Administrações. Alguns dos destaques incluem:

* **Marketplace de conteúdo:** o Learning Manager agora oferece mais de 70.000 cursos de campos variados, como Tecnologia, Gerenciamento, Liderança e assim por diante.
* **Suporte de acessibilidade aprimorado: o** suporte de acessibilidade para a função do aluno fortalece por meio da navegação do teclado aprimorada, capacidade do leitor de tela e conformidade com a taxa de contraste.
* **Formatação de Rich Text:** o Learning Manager agora oferece edição de rich text para descrições em cursos, programas, certificados e ajudas de tarefa. Isso permite que os autores especifiquem descrições em rich text, incluindo hiperlinks, imagens e outras opções de formatação de texto, em vez de texto sem formatação.
* **Classificação por estrelas:** agora um aluno pode classificar um curso em uma escala de 5 pontos. Um administrador pode selecionar entre a classificação da eficácia existente ou a classificação de 5 estrelas.
* **Integração do Badgr:** os alunos agora podem autorizar o Learning Manager a enviar automaticamente as medalhas que ganharam no Learning Manager para a conta do Badgr, de onde podem compartilhar as medalhas em suas redes sociais.
* **Exportar eventos de aprendizado para o Salesforce:** o Learning Manager agora oferece a capacidade de exportar alguns eventos específicos no Learning Manager, como adição de novos usuários, inscrição e conclusão para um inquilino do Salesforce e fornece a capacidade de vinculá-los ao objeto de usuário ou ao objeto de contato apropriado no Salesforce.

Para obter mais informações, consulte [***Novidades do lançamento do Learning Manager em agosto de 2021***](../whats-new.md).


**Data de lançamento:** 7 de agosto de 2021

### Erros corrigidos nesta atualização

**Experiência do aluno**

* Depois que um aluno é adicionado a dois grupos de usuários e um plano de aprendizado é adicionado, o aluno é inscrito em uma instância diferente do mesmo curso.
* Em alguns casos, após a inscrição e o início do curso, o curso não é reproduzido conforme esperado.
* A descrição do curso exibe tags HTML, que agora foi corrigida.
* Se você comentar em uma publicaçao em um painel social que abrange várias linhas, o comentário será exibido em uma única linha. Esse problema já foi corrigido.

**Criação**

* Em alguns casos com inscrições automáticas, os alunos recebem vários e-mails de inscrição.

**Relatórios**

* Quando a interface é definida para alguns locais que não são em inglês, as transcrições do aluno não são geradas conforme o esperado.
* Capacidade de redefinir o progresso de um curso dentro de um programa de aprendizado e certificação.
* Se um CSV contiver campos ativos com o mesmo nome, mas com distinção de maiúsculas e minúsculas diferente, o CSV produzirá uma exceção.

**Outros**

* A opção para editar pontuações e comentários deve ser desativada quando nenhum aluno estiver selecionado ou se a presença do aluno selecionado não estiver marcada.
* Os valores nos campos ativos são exibidos em minúsculas na caixa de diálogo Editar usuário, mesmo que um usuário tenha adicionado os valores anteriormente em maiúsculas.
* Capacidade de administradores e gerentes visualizarem aprovações pendentes para cursos. Isso permite que o gerenciamento garanta que os gerentes controlem o aprendizado e o treinamento dos funcionários, além de permitir que os administradores do Learning Manager aprovem a inscrição no curso conforme necessário.
* Um usuário que tenha uma permissão personalizada de autor ou administrador/autor não pode editar uma ajuda de tarefa criada por outro usuário.
* Na função Administrador, quando o usuário navega até Curso > Instância e seleciona “Alunos inscritos” para qualquer instância, antes era usado para mostrar os alunos de “Instância padrão”. O administrador precisava alterar a instância no menu suspenso manualmente. Agora o Learning Manager direciona corretamente o usuário para a página dos alunos com a instância correta selecionada.

**Aplicativo de dispositivo**

* Em dispositivos Android e iPhone, um aluno não pode iniciar módulos do curso aleatoriamente. Isso produz o Erro 401 não autorizado.
* Um aluno pode digitalizar dois códigos QR, mas ao digitalizar o terceiro código QR, uma mensagem de erro é exibida.
* Em alguns dispositivos Android e iOS, um arquivo não é aberto como esperado para alguns cursos baixados.
* Tentar abrir uma ajuda de tarefa exibe uma mensagem de erro.
* O aplicativo do dispositivo se comporta inesperadamente quando um programa de aprendizado é usado offline.
* Quando um aluno volta online e abre o aplicativo, ele fica preso na tela inicial.
* Às vezes, quando um usuário está novamente online, o aplicativo muda para a exibição clássica.
* Às vezes, quando um curso é usado offline, o progresso não é salvo.
* Às vezes, o nome de um curso não é exibido como esperado desde o início quando o nome é longo.
* Na página do catálogo, os cursos não são classificados como esperado.
+++

+++Atualização 65

Data de lançamento: julho de 2021.

### Erros corrigidos nesta atualização

* Problemas com logons de usuários.
* O modelo de e-mail de inscrição do curso para gerente não exibe o prazo de conclusão do curso se a variável for adicionada ao modelo.
* TLS 1.0 e TLS 1.1 foram descontinuados.
* Problemas com exclusão de dados do RGPD para um usuário.
+++

+++Atualização 64

Data de lançamento: julho de 2021.

### Erros corrigidos nesta atualização

* A notificação de inscrição é enviada aos alunos que já estão inscritos em um curso.
* Quando um certificado personalizado como uma medalha é gerado, o formato de data não é suportado no idioma alemão.
+++

+++Atualização 63

Data de lançamento: junho de 2021

### Erros corrigidos nesta atualização

* Você pode criar um usuário com um nome em branco em um csv.
* Se houver um caractere &#39;/&#39; no campo ativo, depois de criar um trabalho para baixar user.csv, o estado do trabalho não é alterado de &quot;Enviado&quot; para &quot;Concluído&quot;.
* Os módulos ordenados não obedecem à sequência.
* Quando um autor externo é excluído, o curso que o autor criou não estará mais disponível.
* Pesquisar um objeto de aprendizado com mais de uma habilidade produz resultados inesperados.
+++

+++Atualização 62

Data de lançamento: junho de 2021

### Erros corrigidos nesta atualização

* Não é possível fazer logon no aplicativo quando a conta é iniciada pelo logon SP.
* Os vídeos não são renderizados da Brightcove conforme esperado.
* A API userGroupInfo não fica visível ao visitar o programa de aprendizado em nenhum dos aplicativos.
* Não é possível pesquisar um programa de aprendizado e uma certificação inativos ao criar um relatório do Painel.
* Um autor não pode editar ou atualizar uma ajuda de tarefa criada por outro autor.
* A API para envio de arquivos não funciona como esperado no cluster da UE.
+++

+++Atualização 61

Data de lançamento: maio de 2021

### Erros corrigidos nesta atualização

* Melhoria de desempenho em chamadas userGroupInfo.
* Depois de ativar os novos perfis da Brightcove, o Learning Manager suporta conteúdo com módulos de vídeo e áudio.
* As transcrições de aprendizado não capturam os dados se um intervalo de datas estreito for selecionado.
* Um convite de sessão é enviado aos alunos inscritos para todas as sessões, mesmo quando apenas uma nova sessão é adicionada.
* Os módulos de áudio não estão sendo carregados como esperado.
+++

+++Atualização 60

Data de lançamento: abril de 2021

### Erros corrigidos nesta atualização

**Denunciar**

* Depois de criar um relatório, se você procurar um curso inativo, não será possível fazer isso.
* Erros em um relatório se espalham para outros. Como resultado, esses relatórios levam a erros.

**Ajudas de tarefa**

* Após baixar uma ajuda de tarefa, você não poderá excluí-la.

**Player**

* As legendas WebVTT não são exibidas conforme esperado.

**Aplicativo do aluno**

* Na página Visão geral da certificação, a certificação externa não exibe a duração adicionada por um autor.
* Adicione a opção **Todos** no filtro Habilidade.
* Os alunos recebiam vários e-mails de resumo.
* O número de linhas selecionadas não corresponde ao esperado em uma página.

**Componente AEM**

* Os widgets não são atualizados como esperado após uma atualização de página.

**Localização**

* Algumas cadeias de caracteres em alemão não estão traduzidas como esperado.
* A tradução de cadeia de caracteres é padrão para inglês se um aluno não selecionou a interface e o idioma do conteúdo.

**Certificação**

* A ordem do módulo pode ser ignorada se os pré-requisitos não forem aplicados.

**Navegador**

* Os aplicativos de autor, gerente ou aluno não são exibidos conforme esperado no IE 11.

**Gamificação**

* Os pontos de gamificação não são resgatados como esperado.

**Biblioteca de conteúdo**

* Os cursos do aplicativo de avaliação de conteúdo não funcionam como esperado.

**Player**

* O player carrega apenas no espaço onde o widget está presente.
* Os vídeos dentro de um módulo do Captivate não são reproduzidos conforme esperado.

**Conector**

* Em alguns casos, os arquivos são excluídos de um conector FTP/Box.
* Os arquivos são excluídos do FTP se forem atualizados com os mesmos nomes.
* Um evento BlueJeans suporta paginação onde o número de eventos é maior que 100.

**Atualização do aplicativo móvel 3.3 - março de 2021**

Data de lançamento: 26 de março de 2021

### Novidades e alterações {#whatsnewandchanged}

A atualização do aplicativo móvel do Captivate Learning Manager 3.3 apresenta uma nova página inicial, que suporta manchetes e recomendações de treinamento baseadas em IA. Esta página inicial está disponível para todas as contas configuradas para a nova opção Layout imersivo. As contas configuradas com o Layout clássico continuam a ver a página inicial clássica/herdada. Elas não devem observar nenhuma alteração na página inicial.

Além disso, essa atualização também permite que os alunos baixem a medalha como PDF e uma imagem. A atualização também apresenta um pop-up de feedback, que permite aos alunos fornecer feedback anonimamente sobre o aplicativo.

Para mais informações, consulte [Aplicativo do dispositivo Learning Manager](../learners/feature-summary/ipad-android-tablet-users.md).

Leia para saber mais.

#### Nova página inicial

Para todas as contas com a opção Layout imersivo ativada, há uma nova página inicial para suportar a configuração de Layout imersivo.

#### Classificação de feedback

Nesta versão, o Learning Manager solicita que o usuário forneça feedback sobre a sua experiência com o aplicativo móvel.

#### Baixar medalha

Essa atualização permite que os alunos baixem medalhas no formato PDF e de imagem.

<!--## Previous update releases {#previousupdatereleases}-->
+++

+++Atualização 60 - Versão de fevereiro de 2021 do Learning Manager

Data de lançamento: 20 de fevereiro de 2021

### Novidades e alterações {#Whatsnewandchanged-1}

* Exibição do quadro no social.
* Personalizar o banner social.
* Filtros de catálogo no aplicativo do aluno.
* Cancelar inscrição no treinamento.
* Importar usuários dos contatos do Salesforce.
* ...e muito mais.

Para mais informações, consulte Novidades da [atualização do Learning Manager de fevereiro de 2021](../whats-new.md).

### Erros corrigidos nesta atualização {#bug-fixes}

**Certificação**

* Em alguns casos, o aluno não conseguiu tentar novamente um curso, que faz parte de uma certificação, embora o máximo de tentativas para o curso esteja definido como infinito. Esse problema já foi corrigido.
* Em alguns casos, o aluno não pode se inscrever em uma certificação, pois o botão **Inscrever-se** não está visível como esperado.

**Biblioteca de conteúdo**

* URL de ajuda incorreto na página **Adicionar novo conteúdo**. O URL correto foi atualizado.

**Curso**

* Um relatório de pontuação do quiz L2 baixado para um módulo de conteúdo AICC mostra a pontuação incorreta na coluna Pontuação total do usuário/Pontuação do quiz. Esse problema foi corrigido.
* Baixar recursos de um curso não funcionava se ele fosse duplicado de outro curso e se o aluno não tivesse acesso ao curso original, o que costumava criar um curso duplicado.
* Imagens de banner que não são excluídas quando o autor as remove, estando o curso no estado de rascunho. Esse problema foi corrigido.

**AEM**

* Após inserir o componente do Learning Manager no AEM, a página demorava a carregar, impedindo o acesso aos outros componentes. Esse problema foi corrigido.

**Admin**

* Os cursos retirados não aparecem nos resultados da pesquisa conforme esperado. Esse problema foi corrigido.
* O administrador não conseguiu pesquisar cursos retirados no **Aplicativo do administrador** -> **Relatórios personalizados** -> **Relatórios do Excel** -> **Relatórios do curso**, que agora foi corrigido.

* Baixar um relatório do quiz como Excel não funcionará se o arquivo contiver alunos que realizaram os treinamentos antes e depois da atualização do conteúdo. Esse problema foi corrigido.
* Um upload de CSV falhava se os campos ativos contivessem caracteres especiais. Esse problema foi corrigido.
* Em alguns casos, quando um aluno fazia um quiz, criado no Captivate, as respostas não eram capturadas da maneira esperada.
* Depois de criar uma assinatura e tentar editar a assinatura, os botões **Salvar** e **Cancelar** não aparecem conforme esperado. Esse problema foi corrigido.

**Player**

* Para um tipo específico de conteúdo do cenário de retomada SCORM-2004 que não estava funcionando. Assim, os alunos tinham que navegar até o ponto em que pararam. Esse problema já foi corrigido. O conteúdo agora deve ser retomado a partir do ponto que foi usado antes.
* Depois de se inscrever em um curso, em alguns casos, o conteúdo não era reproduzido conforme esperado. Esse problema foi corrigido.

**Cancelamento da inscrição**

* Um relatório de inscrição listava apenas 20 alunos não inscritos, mesmo quando havia mais alunos não inscritos no curso/certificação. Esse problema foi corrigido.
* Ocorria um problema ao exportar a lista de alunos não inscritos no relatório de inscrição em alguns casos. Esse problema já foi corrigido.

**Programa de aprendizado**

* Para um plano de aprendizado flexível, se um aluno estivesse inscrito em apenas uma instância do curso, ao clicar no link do curso dos outros cursos, cujas instâncias não foram selecionadas, uma página em branco era aberta.

**Aluno**

* Alguns alunos, cujos nomes de usuário têm caracteres especiais, não recebiam notificações por e-mail conforme esperado.
* Na exibição imersiva, em alguns casos, o widget Calendário não exibia as próximas sessões de aula virtual conforme esperado.
* No aplicativo do aluno, o filtro **Habilidade** não funcionava conforme esperado. Esse problema foi corrigido.

**Pesquisa**

* Em um cenário específico, o Gerente não conseguia procurar um grupo de usuários de um gerente anteriormente. Esse problema foi corrigido para a função Gerente.

**Grupo de usuários**

* Ao exportar o relatório de grupo de usuários com mais de 500 usuários, os valores de dados e os cabeçalhos de coluna no relatório não correspondiam, o que foi corrigido.
* Quando o administrador editava a assinatura por e-mail em modelos de e-mail e adicionava várias linhas, ele via tags html somente na interface do administrador. Esse problema já foi corrigido.
* No **Aplicativo do administrador > Catálogo > procurar catálogo**, não era possível pesquisar.

**Usuários**

* Alguns usuários externos ativos estavam sendo excluídos. Fizemos algumas alterações e o problema foi corrigido.

**Importar**

* A importação de um csv falhava se o cabeçalho csv contivesse espaços em branco à direita ou se o e-mail de um usuário contivesse acentos ou caracteres diacríticos.

**Envio de atividade**

* No aplicativo do instrutor - página de envios de atividade, o valor de data enviado costumava se sobrepor ao nome do arquivo, se fosse longo. Esse problema de interface do usuário agora está resolvido.

**O professor**

* O instrutor recebia convites de sessão para todas as suas sessões, mesmo que apenas uma nova sessão fosse adicionada. Esse problema foi corrigido.

**SCORM**

* Para determinados conteúdos do SCORM, havia alguns problemas relacionados ao navegador, problemas de navegação do reprodutor e inconsistências na gravação da pontuação do quiz. Esses problemas foram corrigidos.

**SAML e SSO**

* Atualizamos a mensagem de erro exibida quando as credenciais do SSO expiravam.

**API do Learning Manager**

* A API getlearningObject retornou dados de inscrição incorretos devido a problemas no armazenamento em cache. Esse problema foi corrigido.
* Uma sessão de aula virtual agora exibe o URL da reunião no campo Local em um convite de reunião.
* Se você configurou várias integrações de provedor de aula virtual e se alguma delas não funcionava como esperado, o menu suspenso de seleção de aula virtual costumava mostrar uma lista vazia. Esse problema já foi corrigido. A integração de aula virtual restante é listada corretamente agora.
* Os modelos de aula virtual do Connect não eram carregados como esperado quando um instrutor entrava na sessão.
* Uma duração incorreta era mostrada na interface do usuário após a migração de módulos com duração no arquivo csv module_version.
* Para algumas contas, a atualização de um usuário não funcionava como esperado. Esse problema foi corrigido.

### Problemas conhecidos desta atualização {#known-issues}

* Ao usar o filtro **Duração** no aplicativo do aluno, o conteúdo e o filtro podem não estar sincronizados se o aluno usar algum outro conteúdo local e não fizer parte da instância padrão em termos de inscrição.

>[!NOTE]
>
>Os filtros &#39;**Duração**&#39; e &#39;**Formato**&#39; de treinamento são identificados com base no conteúdo de treinamento disponível para a instância padrão e para a localidade preferida da conta.

+++

+++Atualização 59

## Atualização 59

Data de lançamento: 18 de dezembro de 2020

### Conector do BlueJeans Events {#bluejeanseventconnector}

O conector do BlueJeans Events conecta os sistemas do Learning Manager e do BlueJeans para automatizar a sincronização de dados. Com esse conector, você pode:

* **Configurar sessões virtuais usando o BlueJeans Events:** configure um novo evento no BlueJeans e configure uma sessão VC no Learning Manager selecionando o evento do BlueJeans apropriado. Os detalhes de data e hora são escolhidos automaticamente nos eventos do BlueJeans.
* **Sincronização de conclusão de usuário automatizada:** um processo automatizado de sincronização de conclusão do usuário permite que o administrador do Learning Manager busque registros de conclusão para eventos do BlueJeans automaticamente.

Este novo conector requer um conjunto separado de credenciais para configurar o conector.

Para obter mais informações, consulte [***Conector do BlueJeans Events***](../integration-admin/feature-summary/connectors.md#bj-events).

+++

+++Atualização 58 - Versão de dezembro de 2020 do Learning Manager

## Atualização 58 - Versão de dezembro de 2020 do Learning Manager

Data de lançamento: 05 de dezembro de 2020

### Novidades e alterações {#Whatsnewandchanged-2}

Esta versão concentra-se no seguinte:

* Experiência de página inicial do novo aluno
* Layout móvel responsivo para a função do aluno
* Recomendação baseada em IA para alunos
* E-mails de resumo semanais
* Lista de verificação
* Marketo para envolver a integração
* Domínio personalizado
* Importação do questionário do Adobe Connect
* Link profundo para o catálogo dos alunos
* Aprimoramentos do LinkedIn Learning
* ...e muito mais

Para obter mais informações, consulte [***Novidades do lançamento do Adobe Learning Manager em dezembro de 2020***](../whats-new.md).

### Recursos não suportados em experiência imersiva móvel {#unsupportedfeaturesinmobileimmersiveexperience}

Os seguintes recursos não são suportados:

* Aplicativo Social: um aluno é redirecionado para a experiência Clássica se clicar no widget Social na Página inicial
* Configurações de perfil/Editar perfil
* Exibir medalha/habilidades
* Quadro de classificação: um aluno é redirecionado para a experiência Clássica se clicar no widget Quadro de classificação na Página inicial
* Baixando ajudas de tarefa.
* Opções de filtro na Pesquisa.

### Erros corrigidos nesta atualização {#bug-fixes-1}

* Não é possível excluir uma pasta de conteúdo se ela contiver conteúdo excluído.
* O Plano de aprendizado permite que os administradores configurem um curso com instância automática. Para um curso com o módulo de envio de atividade, as informações do professor não estavam sendo configuradas corretamente anteriormente. Agora o Learning Manager atribui o professor da instância padrão a essa instância automática automaticamente.
* Uma medalha personalizada com um rótulo de catálogo com um espaço não permite que o pdf seja baixado conforme esperado.
* Um relatório baixado do painel é diferente do e-mail de assinatura recebido para o relatório do painel.
* Uma transcrição do aluno não tem dados atualizados para uma certificação periódica.
* Após iniciar um curso, se você deixar o curso expirar, o número de tentativas não será exibido conforme esperado. Também, há uma tela em branco às vezes quando você tenta um curso várias vezes.
* Há o erro 5xx após o carregamento de um módulo.
* Um quadro social privado não é visível para todos os alunos.

### Problemas conhecidos desta atualização {#known-issues-1}

Após concluir um curso ou certificação, você não verá o pop-up de feedback imediatamente. Esse problema ocorre somente quando você faz o curso na interface do usuário imersiva. Se você fizer o curso na interface do usuário clássica, poderá ver a janela pop-up de feedback como esperado.

+++

+++Atualização 57

## Atualização 57

Data de lançamento: 23 de setembro de 2020

**Biblioteca de conteúdo**

* Na biblioteca de conteúdo, desativar um conteúdo não remove o conteúdo na guia **Publicado**. Quando você atualiza a página, o conteúdo retirado não é mais exibido.
* Ao criar uma pasta de conteúdo, o campo **Nome** não é marcado como obrigatório, o que na verdade é um campo obrigatório.

**Solicitação do cliente**

* Para identificar todos os cursos nos quais cada aluno está inscrito e se ele o concluiu, inclua os seguintes campos no painel, Relatório de assinatura:

  * UUID
  * Endereço de e-mail

**Transcrição do aluno**

* Gerar uma transcrição do aluno no idioma indonésio estava causando erros.

**Pesquisa**

* Não é possível pesquisar um curso específico. Esse problema foi corrigido.

+++

+++Atualização 56 - Aplicativo móvel

Data de lançamento: 25 de agosto de 2020

### Faça cursos no LinkedIn Learning {#takecoursesfromlinkedinlearning}

O Learning Manager já é compatível com os cursos do LinkedIn Learning dentro da plataforma de aprendizado. Agora os alunos podem realizar esses cursos do LinkedIn Learning no aplicativo móvel do Learning Manager. No aplicativo do dispositivo, pesquise um curso e inicie-o.

Para obter mais informações, consulte Realizar cursos do [***LinkedIn Learning***](../learners/feature-summary/ipad-android-tablet-users.md#linkedin).

### Notificação push para inscrições de administrador {#pushnotificationforadminenrollments}

Quando o administrador inscreve os alunos em treinamentos, eles receberão notificações sobre as inscrições.

A notificação push agora também é suportada para comunicados.

### Feedback L1 obrigatório {#mandatoryl1feedback}

Na versão de agosto de 2020 mais recente, o Learning Manager permite que os administradores configurem feedback L1 de modo que todas as perguntas se tornem obrigatórias. O mesmo agora é compatível com a Perspectiva do aluno no aplicativo móvel.

### Melhorias na interface do usuário {#userinterfaceenhancements}

**Links do rodapé**

O administrador pode configurar vários links de rodapé na exibição Administrador na Web. Os alunos agora podem acessar esses links tocando no ícone Hambúrguer e no ícone Ajuda.

Por padrão, haverá dois links e o administrador pode adicionar outros três links (por meio da visualização do administrador na Web) que serão exibidos no aplicativo.

**Exibição de cartão para objetos de aprendizado**

Por padrão, nas seções Meu aprendizado e Catálogo do aplicativo, os treinamentos são exibidos como cartões em vez de listas. Isso é uma alteração para os alunos, pois antes a exibição padrão era “Exibição em lista”.

No entanto, os alunos podem alternar a exibição entre a Exibição em lista e a Exibição em cartão.

+++

+++Atualização 55 - Versão de agosto de 2020 do Learning Manager

Data de lançamento: 23 de agosto de 2020

### Novidades e alterações {#Whatsnewandchanged-3}

Esta versão concentra-se no seguinte:

* Melhorias nos relatórios
* Pastas de conteúdo privadas
* FTP personalizado
* Suporte a legendas para vídeos
* Melhorias no Power BI
* Melhorias no feedback
* APIs novas e alteradas
* Alterações na política de retenção de dados
* ...e muito mais

Para obter mais informações, consulte [***Novidades do lançamento do Adobe Learning Manager em agosto de 2020***](../whats-new.md).

### Notas sobre esta versão {#notes}

* Gerar uma transcrição do aluno (~1 GB) leva menos de 15 minutos.
* Em versões anteriores do Learning Manager, Pontuação do questionário das colunas de transcrição do aluno e Pontuação do questionário mais alta usadas para fornecer a pontuação e a pontuação máxima no formato 25/100. Para oferecer suporte a fim de uma melhor legibilidade e análise, a pontuação do questionário agora também é exportada como colunas separadas - **Pontuação_no_quiz, Pontuação_máxima_no_quiz, Pontuação_mais_alta_no_Quiz e Maior_pontuação_máxima_no_quiz**. Isso permite que os administradores façam cálculos e análises rápidamente.

### Erros corrigidos nesta atualização {#bug-fixes-2}

**Conector**

* Um aluno não pode participar de duas reuniões diferentes ao mesmo tempo, que são criadas por dois autores diferentes.
* Clicar na opção Gerenciar conexões do cartão Adobe Connect leva até a página de conexão FTP.
* Uma sincronização FTP programada é encerrada com uma exceção.
* Há problemas relacionados a senha ao se conectar ao Exavault.

**Curso**

* Você pode criar um módulo VC sem selecionar qualquer sistema de conferência. Como efeito colateral, o processo de criação de um curso gera o Erro 500.
* Um aluno não pode baixar recursos mesmo que esteja inscrito em um curso que foi duplicado.
* Ao visualizar um curso como aluno, um administrador ou autor não pode baixar recursos a menos que esteja inscrito no curso.

**Aplicativo de dispositivo**

* Em casos específicos de inscrições, o gráfico de rosca em Meu aprendizado pendente exibe valores diferentes do aplicativo do aluno do navegador para o aplicativo móvel.

**Certificação**

* O status do filtro de relatório não funciona como esperado ao tentar baixar um relatório do painel para certificação.

**Pesquisa**

* Na página do catálogo do aluno, quando você tenta pesquisar um curso pela nota, nenhum resultado de pesquisa é exibido.

**SCORM**

* Para alguns conteúdos, o player do SCORM exibe uma tela em branco.
* Um conteúdo do Storyline é identificado como um conteúdo do Captivate, se o projeto do Storyline publicado tiver um objeto da Web apontando para a saída publicada do Captivate.
* O conteúdo do SCORM não pode ser iniciado devido ao url incorreto.

**Função personalizada**

* Em determinadas situações, um administrador personalizado não pode ver a lista completa de objetos de aprendizado.
* Um administrador personalizado não pode procurar por um programa de aprendizado ou certificação nos relatórios do painel.
* Um administrador personalizado não pode procurar por um gerente em um painel.
* As transcrições do aluno geradas por um administrador personalizado não contêm dados de usuários excluídos.
* Um autor ou administrador personalizado não pode duplicar um programa de aprendizado ou um curso ou certificação.

**Relatórios**

* A coluna Tipo em uma transcrição do aluno exibe o valor como curso para os cursos que fazem parte de uma certificação, se o aluno não estiver inscrito na certificação.

**Habilidades**

* Ao adicionar uma habilidade para um curso, há alguns problemas ao procurar por uma habilidade.

**Gamificação**

* Se muitos usuários forem considerados confidenciais, ao clicar na guia confidencial do aluno no Edge e Internet Explorer, o navegador se comporta de forma inesperada.
* Quando a frequência de um critério é alterada, os pontos calculados com frequência mais antiga são adicionados ao cálculo atual.

**Administrador**

* Os alunos não podem ser marcados como participantes se a instância do curso mapeada para um programa de aprendizado for alterada.

**Modelos de e-mail**

* Para Programas de aprendizado e Certificações, o botão alternar no modelo de e-mail está ausente.

**Biblioteca de conteúdo**

* O conteúdo do SCORM não é iniciado conforme esperado devido ao url incorreto.

**Transcrições do aluno**

* Ao gerar transcrições do aluno, se você adicionar um aluno excluído na caixa de entrada Selecionar alunos e ativar a opção &quot;Incluir dados de alunos excluídos&quot; em Avançado, a página se comporta de forma inesperada.

**Pesquisa**

* Não é possível pesquisar um curso usando as suas notas.

**Relatórios do Excel**

* Se um relatório de trilha de auditoria do usuário levar mais de uma hora para baixar devido a dados grandes ou processamento lento, a conexão expira e o relatório nunca é baixado.
* Em uma transcrição do aluno, a coluna Tipo é exibida como &quot;Curso&quot; em vez de &quot;Certificação&quot; para os cursos que fazem parte da certificação, se o aluno não estiver inscrito na certificação.

**Aplicativo do aluno**

* Um aluno pode realizar um curso solicitado de forma não ordenada acessando os cursos por meio de um e-mail de cancelamento de inscrição ou de uma notificação de cancelamento de inscrição.
* Um aluno não recebe os e-mails de lembrete de sessão conforme esperado.
* Um curso não é iniciado como esperado se um determinado módulo estiver ausente.

**Comunicados**

* Se um comunicado contém a marca `<a>`, ele não é criado conforme esperado.

**A conta**

* Em alguns casos, as contas são desativadas mesmo que uma conta tenha uma OC válida.

**API**

* Se clicar em Gerenciar conexões no cartão do Adobe Connect, você será redirecionado para a página Conexão FTP.
* Em alguns casos, o administrador do Connect recebe alertas incorretos.
* A migração do LinkedIn Learning produz alguns erros.

### Problemas conhecidos desta atualização {#known-issues-2}

**Relatórios do painel**

* Quando um Programa de aprendizado de certificação é excluído, o relatório Treinamento ativo exibe os cursos presentes no Programa de aprendizado ou na certificação, mesmo que o Programa de aprendizado ou a certificação não tenham inscrições.

+++

+++Atualização 54 - Aplicativo móvel

## Atualização 54 - Aplicativo móvel

Data de lançamento: 16 de abril de 2020

Para obter os recursos mais recentes, atualizações e uma experiência melhor, recomendamos atualizar o aplicativo para dispositivos para a versão mais recente. A atualização é **obrigatória**.

### Recursos novos e aprimorados {#newandenhancedfeatures}

Um administrador pode comunicar informações importantes a todos os usuários do aplicativo. Os comunicados podem ser do tipo vídeo ou imagem ou uma mensagem de texto simples. Com esta versão do aplicativo para dispositivos, agora oferecemos suporte a comunicados no aplicativo. Um novo comunicado será exibido assim que o aplicativo for iniciado, para que os alunos não percam nenhuma comunicação importante enviada pelos administradores. Os alunos podem lê-lo instantaneamente ou posteriormente acessando a guia **Comunicados**.

Quando houver um anúncio ou vários comunicados, você poderá ver os comunicados na seção **Anúncios**.

Para ver um anúncio, toque em **Anúncios**. O anúncio mais recente é exibido na tela.

Para ver o próximo anúncio, toque em **Deslizar para a esquerda para ir para o próximo**.

### Comunicados {#announcements}

![](assets/read-later.png)

Se você não quiser ler o anúncio nesse momento, poderá optar por ler o anúncio mais tarde. Toque em **Ler mais tarde** no anúncio e o anúncio retornará ao estado não lido.

### Erros corrigidos nesta atualização {#bugsfixedinthisupdate}

* No iOS, um podcast para de ser reproduzido quando a tela estiver bloqueada. O problema foi corrigido e o áudio será reproduzido mesmo quando a tela estiver bloqueada.
* Se você fizer um curso no aplicativo para dispositivos, o slide de resultado pode às vezes aparecer em branco. Esse problema foi corrigido nesta atualização.

+++

+++Atualização 53 - Versão de abril de 2020 do Learning Manager

Data de lançamento: 04 de abril de 2020

O lançamento do Learning Manager em abril de 2020 focou no seguinte:

* [Aprimoramentos do desempenho](../whats-new.md#performance)
* [Treinamento em sala de aula](../whats-new.md#classroom)
* [Fluxos de trabalho do gerente](../whats-new.md#manager)
* [Aprendizado social](../whats-new.md#social)
* [Relatórios](../whats-new.md#reporting)
* [Experiência do aluno](../whats-new.md#learner)
* [Alterações a nível da API](../whats-new.md#api)

Para mais informações, consulte [***Novidades do lançamento do Learning Manager em abril de 2020***](../whats-new.md).

+++

+++Atualização 52 - Aplicativo móvel

## Atualização 52 - Aplicativo móvel

Data de lançamento: 20 de dezembro de 2019

### Recursos novos e aprimorados {#Newandenhancedfeatures-1}

#### Logotipo da marca da empresa {#companybrandinglogo}

O aplicativo agora tem a capacidade de exibir o nome da marca, o logotipo da marca ou ambos dentro do aplicativo do dispositivo, dependendo das configurações definidas pelo administrador.

#### Links profundos {#deeplinks}

O Learning Manager agora inicia o aplicativo do dispositivo assim que você clica em um link/URL suportado pelo Learning Manager. Se o aplicativo não estiver instalado no dispositivo, o URL é aberto no navegador.

Aqui estão alguns casos de uso, que serão suportados nesta atualização.

* Clique no URL de um treinamento recebido por e-mail.
* URLs de treinamento padrão que aparecem nos modelos de e-mail.
* URL da conta que aparece nos modelos de e-mail.
* URLs de acesso a Meus aprendizado e ao Catálogo.

Além disso, qualquer URL com um domínio *learningmanager.adobe.com* é aberto no aplicativo do dispositivo.

#### Carregar ativos no certificado externo como comprovante de conclusão {#uploadassetsinexternalcertificateasproofofcompletion}

Nesta atualização, o aluno pode carregar ativos como comprovante de conclusão de um certificado externo.

O aluno pode abrir um certificado externo e carregar ativos, tais como pdf, texto ou arquivos de imagem.

Para obter mais informações, consulte [***Carregar ativos no certificado externo***](../learners/feature-summary/ipad-android-tablet-users.md#externalcert).**&#x200B;**

### Problemas corrigidos nesta versão {#issuesfixedinthisrelease}

* O usuário não consegue fazer logon no aplicativo do dispositivo se o e-mail contiver caracteres especiais.
* Ao rolar, o ícone do Objeto de aprendizado pisca quando você estiver na visualização de lista.
* Agora você pode visualizar todas as notificações por push sem pressionar o botão de seta para baixo e ver as mensagens uma de cada vez.
* Ao clicar em uma notificação de uma publicação que foi aceita ou rejeitada na curadoria, uma página em branco é aberta no aplicativo. Nesta atualização, a página do painel é aberta.

+++

+++Atualização 51

Nesta atualização, você também pode alterar a imagem do banner para um Objeto de aprendizado.

Você também pode personalizar o banner em uma página de Aprendizado social.

## Atualização 51

Data de lançamento: 17 de dezembro de 2019

### Recursos novos e aprimorados {#Newandenhancedfeatures-2}

### Planos de aprendizado com escopo definido por funções configuráveis {#learningplansscopedbyconfigurableroles}

Você pode criar Funções personalizadas para Planos de aprendizado que permitam a definição de escopo de usuários e Objetos de aprendizado. Em outras palavras, os Planos de aprendizado podem ser criados com um escopo limitado, derivado do escopo da função de um administrador personalizado.

Agora, um Administrador pode definir ou restringir o escopo enquanto concede acesso ao gerenciamento do plano de aprendizado.

Para obter mais informações, consulte [***Planos de aprendizado com escopo definido por funções configuráveis***](../administrators/feature-summary/custom-role.md#scopeconfigure).

### Restringir campos ativos nos relatórios {#restrictactivefieldsinreports}

Para Campos Ativos, adicionamos duas novas opções: **Relatável** e **Exportável**.

Nos campos CSV e campos adicionados manualmente, se um Campo ativo estiver marcado como **Relatável**, o Campo ativo será pesquisável em um filtro dentro de um relatório do painel.

Para obter mais informações, consulte [***Restringir campos ativos nos relatórios***](../administrators/feature-summary/add-users-user-groups.md#restrictactivefields)***.***

### Exibir descrição do módulo de conteúdo {#viewdescriptionofcontentmodule}

Como autor, você pode ver a descrição dos módulos enquanto adiciona o módulo a um curso.

Ao criar um módulo, adicione sua descrição. Para saber mais sobre como criar um curso, consulte [***Criar um curso***](../authors/feature-summary/courses.md).

### Exibir nomes de curso e sessão {#displaycourseandsessionnames}

Como professor, você pode ver os nomes dos cursos e das sessões na visualização Presença. Você pode acompanhar as sessões que estão sendo modificadas.

### Anúncio para os alunos {#announcementforlearners}

Agora, os alunos podem visualizar um anúncio em tela cheia, em vez de em uma lista. Isso acontece quando o aluno tem um anúncio não lido. Isso melhora a experiência dos alunos na visualização do anúncio.

O Adobe Learning Manager agora permite que você personalize sua conta para proporcionar uma experiência mais completa aos seus usuários. Veja uma lista de elementos que podem ser personalizados. Contate o [suporte do Learning Manager](mailto:learningmanagersupport@adobe.com)para fazer essas alterações.

* Cores do cartão de treinamento.
* Ícone Progresso
* Imagem do ponteiro do mouse
* Fonte

Para obter mais informações, consulte [***Personalizar sua conta***](../administrators/feature-summary/themes.md#customize).

### Carregar imagens do banner {#uploadbannerimages}

Nesta atualização, você também pode alterar a imagem do banner para um Objeto de aprendizado.

Você também pode personalizar o banner em uma página de Aprendizado social.

### Suporte à API {#apisupport}

Esta atualização do Learning Manager inclui API para as seguintes operações:

**Baixar PDF da medalha**

Esta atualização inclui uma permissão para a API do aluno para baixar a medalha em PDF.

**Baixar transcrição do aluno**

Esta atualização inclui uma permissão para a API do aluno para baixar a transcrição do aluno.

**Baixar relatório do questionário**

Esta atualização inclui uma permissão para a API do administrador para baixar relatórios do questionário.

**Gamificação paginada**

A API do aluno agora permite a busca de todos os pontos do aluno e de gamificação no escopo do aluno. Isso ajuda a construir um quadro de classificação de gamificação.

**API:** `GET /users`

**Solicitação:** `GET\\ users?page[offset]=0&page[limit]=10&sort=id&filter=gamification`

**Resposta:** *A resposta conterá os usuários classificados por ordem de pontos de gamificação.*

**Não incomodar**

Atualmente, apenas os administradores podem adicionar usuários a uma lista Não perturbe através da interface do usuário. Após esta versão, o aluno poderá definir essas permissões por meio da API, desde que essa API seja ativada pelo administrador. A ativação da API em uma conta requer uma configuração de backend. Essa API permite que o aluno edite as permissões abaixo relacionadas aos e-mails.

* Direcionar e-mails ao aluno
* E-mails de escalonamento para gerentes de alunos
* Relatórios diretos do Sobre
* Sobre relatórios de nível superior

### Problemas corrigidos nesta versão {#Issuesfixedinthisrelease-1}

* Somente usuários pertencentes a um grupo de usuários específico devem receber anúncios destinados a eles. Outros usuários não devem receber os anúncios.
* O reprodutor exibe um ícone giratório de carregamento antes da exibição do conteúdo.
* Os metadados do usuário nos relatórios causam uma exceção Null Pointer.
* Ao adicionar um professor para uma instância padrão do curso Connect VC, a mensagem *&quot;Sem sessão para este módulo&quot;* é exibida na página Instância do curso do aplicativo do administrador.

* A exportação de uma transcrição do aluno gera um comportamento inesperado durante uma transferência FTP.
* O nome de um autor é exibido incorretamente nos cursos de um programa de aprendizado.
* As alterações na terminologia do produto da ajuda de tarefa não refletem conforme o esperado.
* O nome de um módulo fica truncado se o nome for longo e for exibido no modo retrato móvel.
* Não é possível criar uma instância para um curso mais antigo do Connect após atualizar a instância padrão com a implementação mais antiga do Connect.
* Um professor recebe um convite de calendário mesmo antes da publicação do curso.

+++

+++Atualização 50

## Atualização 50

Data de lançamento: 24 de outubro de 2019

### Recursos novos e aprimorados {#Newandenhancedfeatures-3}

#### Criar função personalizada com vários escopos de catálogo {#createcustomrolewithmultiplecatalogscopes}

Como administrador, você pode restringir uma função personalizada com base em catálogos e grupos de usuários. Todos os usuários pertencentes a essas funções podem ver apenas os objetos de aprendizado no catálogo que estão em seus escopos. Esses usuários podem executar somente as ações que foram definidas no escopo dos seus grupos de usuários.

Até o momento no Learning Manager, uma função personalizada pode estar no escopo de vários catálogos de um único grupo de usuários com permissões completas.

Nesta atualização do Learning Manager, você pode criar uma função personalizada que estará no escopo de vários catálogos e a cada catálogo será concedido um conjunto diferente de permissões. Para obter mais informações, consulte [***O escopo da função personalizada em vários catálogos***](../administrators/feature-summary/custom-role.md#multi-scope).

### Aprimoramentos na pesquisa {#enhancementstosearch}

**Plano de aprendizado**

Na página Planos de aprendizado de administradores e autores, agora existe uma barra de pesquisa que pode ser usada para pesquisar qualquer plano de aprendizado.

![](assets/search-for-as-learningplan.png)

**Aplicativos para administrador e autor**

Nesta atualização do Learning Manager, como administrador ou autor, além de executar uma pesquisa com preenchimento automático, é possível realizar a pesquisa livre para pesquisar qualquer objeto de aprendizado.

### O filtro de pesquisa é preservado {#searchfilterispreserved}

Isso se aplica somente a um perfil do aluno.

Nas páginas **Catálogo** e **Meu aprendizado**, o aluno pode aplicar filtros no painel esquerdo, por exemplo, **Cursos** ou **Programas de aprendizado** e, a seguir, clicar no item Curso ou Catálogo.

![](assets/choose-learning-objects.png)

Quando o estudante volta para as páginas **Catálogo** ou **Meu aprendizado** utilizando o botão Voltar do navegador, o filtro é preservado. O filtro que um aluno aplicou anteriormente não é mais redefinido.

### Controlar a visibilidade dos filtros de pesquisa {#controlvisibilityofsearchfilters}

Nas versões anteriores do Learning Manager, os administradores não tinham controle sobre as opções de visibilidade de um filtro do catálogo para que os alunos não vissem as habilidades e as etiquetas. Nesta versão do Learning Manager, o administrador pode filtrar tipos, habilidades e etiquetas de um catálogo.

Na página **Configurações**, na categoria Mostrar painéis de filtro, ao clicar em **[!UICONTROL Editar]**, é possível ver as seguintes opções. As opções determinam os painéis de filtro que estarão visíveis aos alunos para que os alunos possam definir os resultados da pesquisa.

Para obter mais informações, consulte [***Mostrar painéis de filtro***](../administrators/feature-summary/settings.md#filter-panels).

### Baixar código QR do aplicativo do administrador {#downloadqrcodefromadministratorapp}

Nas atualizações anteriores do Learning Manager, os administradores personalizados enfrentavam problemas ao baixar um código QR. Nesta atualização, os administradores personalizados que têm acesso a **Todos os alunos** e permissão para **Inscrição no curso** podem baixar o código QR.

O código QR ainda não está disponível para usuários personalizados com função personalizada caso eles tenham permissão para um escopo limitado de usuários.

### Adicionar comentários ao inscrever alunos {#addcommentswhileenrollinglearners}

Como administrador ou gerente, você pode adicionar comentários ao inscrever alunos em um curso. Você pode mencionar informações adicionais sobre o coorte dos usuários que estão sendo inscritos. Esses dados são exportados nos relatórios do curso.

Para obter mais informações, consulte [***Adicionar comentários ao inscrever alunos***](../administrators/feature-summary/courses.md#enroll-comments).

### Suporte para sala de reunião permanente do Adobe Connect {#supportforadobeconnectpersistentmeetingroom}

No Adobe Connect, os clientes usam as salas de reuniões existentes que já foram criadas no Connect. Todas as salas de reunião do Connect são permanentes e os modelos de sala de reuniões são configurados com cuidado para fornecer uma experiência unificada para cada sala permanente.

Nesta versão do Learning Manager, a integração com o Adobe Connect foi aprimorada agora para oferecer suporte também a salas permanentes. Isso significa que agora é possível criar uma sessão de sala de aula virtual usando uma sala já criada no Adobe Connect.

Agora, o Learning Manager também permite que os alunos entrem na sala do Connect para suas sessões virtuais usando a autenticação SSO.

Para obter mais informações, consulte [***Suporte a sala permanente no Adobe Connect***](../integration-admin/feature-summary/connectors.md#persistent).

### Aviso antes de marcar a participação se a duração da sessão for zero {#warningbeforemarkingattendanceifthesessiondurationiszero}

O autor ou administrador pode criar uma sessão com uma duração de 0. Isso é possível quando:

* A data de início e/ou a data de término estão vazias.
* A hora de início e/ou a hora de término estão vazias.

Nesta atualização, a **mensagem de aviso que afirma que a duração de uma sessão é zero** é mostrada ao administrador, gerente ou professor.

### Aviso se um módulo de sala de aula for criado sem adicionar dados da sessão {#warningifaclassroommoduleiscreatedwithoutaddingsessiondata}

Se um autor cria um curso adicionando um módulo de sala de aula ou de sala de aula virtual, o autor pode:

* Não adicionar uma data/hora de início/término.
* Adicionar uma data, mas não hora de início/término.
* Adicionar uma data e uma hora de início.

Em qualquer uma das situações acima, quando um administrador, gerente ou professor marca a participação ou a conclusão, os valores da data de início e da data de término da sessão são igualados, o que significa que em uma transcrição do aluno, o valor do tempo de aprendizado gasto é exibido como zero.

Nesta atualização, uma **mensagem de aviso que indica que os dados da sessão estão incompletos** é exibida ao autor.

### Problemas corrigidos nesta versão {#Issuesfixedinthisrelease-2}

**Aplicativo do aluno**

* Um aluno não pode visualizar um curso em um Programa de aprendizado se o curso tiver sido criado por um autor externo.
* Se um administrador adiciona uma publicação a um painel externo, a solicitação de curadoria vai para um SME interno, que tem essa habilidade atribuída a ele.
* Um aluno não pode visualizar o botão Iniciar ou Continuar depois de se inscrever nos cursos do LinkedIn.

**E-mail**

* Quando havia um grande número de usuários em uma lista de DNDs de e-mail, a página **Configurações** era carregada muito lentamente. Nesta atualização, é adicionada a paginação a uma lista de DNDs de e-mail.
* Um professor recebe atualizações/e-mails de sessões das quais não faz parte. Nesta atualização, isso foi corrigido.

**Habilidades**

* Em uma transcrição do aluno, o tipo de valor de uma habilidade é exibido incorretamente como texto.

**Aplicativo para dispositivos móveis**

* No aplicativo móvel, um aluno podia visualizar e se inscrever em uma instância do Plano de aprendizado, o que não era o comportamento pretendido. Nesta atualização, isso foi corrigido.

**Funções personalizadas**

* Como administrador personalizado, você não pode pesquisar por um gerente em um relatório do painel.

**Várias tentativas**

* Em algumas situações, alguns módulos do curso não são exibidos aos alunos.

**Inscrição externa**

* Não é possível alterar o perfil externo de um usuário se as vagas dos perfis principais foram preenchidas.

### Problemas conhecidos nesta versão {#knownissuesinthisrelease}

* Nos navegadores mencionados abaixo, ao passar o mouse sobre o painel esquerdo, o texto aparece após um pequeno atraso.

  * Edge 42.17134.1.0
  * Edge 44.17763.1.0
  * Internet Explorer 11.1006
  * Internet Explorer 11.615

* Um aluno pode entrar na sala de reuniões do Connect antes e depois da sessão.

+++

+++Atualização 49

## Atualização 49

Data de lançamento: 26 de agosto de 2019

### Recursos novos e aprimorados {#Newandenhancedfeatures-4}

**Aprimoramentos do desempenho**

* A importação de usuários no sistema é mais rápida em comparação às versões anteriores. Há uma melhoria importante ao importar grandes dados do usuário.
* Para gerentes e administradores, as opções na lista suspensa Configuração do relatório foram modificadas para carregar os dados sob demanda.
* O desempenho da API foi melhorado. Muitas APIs devem ter agora um melhor tempo de resposta.
* O tempo necessário para gerar transcrições do aluno melhorou.
* Não há atraso nas páginas nas quais os alunos internos e externos estão listados, especialmente quando há um grande número de usuários.

**Privilégios especiais de usuário**

Um administrador pode conceder privilégios especiais a um grupo de usuários, definindo quais membros do grupo podem participar em todos os painéis. Todas as restrições definidas na seção Configurações de escopo são ignoradas pelos grupo de usuários especiais. Para obter mais informações, consulte [***Privilégios especiais de usuário***](../administrators/feature-summary/social-learning-configurations-as-an-admin.md#privilege).

**Alterações na interface do usuário**

* Na caixa de diálogo **Adicionar relatório**, os seletores de **Intervalo de tempo** e **Filtros** aparecem como seções separadas, que estão no estado contraído, por padrão. Para obter mais informações, consulte [***Criar relatórios***](../administrators/feature-summary/reports.md#report).

* Na caixa de diálogo **Adicionar relatórios** de um grupo de usuários, você pode usar a pesquisa com preenchimento automático para escolher um único ou vários grupos de usuários. Para obter mais informações, consulte [***Relatórios do grupo de usuários***](../administrators/feature-summary/reports.md#user-group-reporting).

**Alterações nos valores das colunas Tempo**

Nas transcrições do aluno, nas colunas de tempo, os minutos são arredondados até o minuto mais próximo e o valor do segundo é 00. Para obter mais informações, consulte [***Colunas de tempo***](/help/migrated/administrators/feature-summary/reports/learner-transcripts.md).

### Problemas corrigidos nesta versão {#Issuesfixedinthisrelease-3}

**Painel do aluno**

* Um calendário de aprendizagem exibia o status **Inscrito na sessão** mesmo quando um gerente ainda não tinha aprovado a inscrição. Agora o status correto **Pendente** é exibido ao aluno até o gerente aprovar a inscrição.

* Em um caso específico, em uma sessão, o calendário de aprendizagem exibia o status **Inscrito** mesmo se o aluno tivesse concluído o curso.

**Painel do gerente**

* Os gerentes não podiam controlar os treinamentos de conformidade da sua equipe se os membros da equipe tivessem se inscrito através dos Planos de aprendizado.

**Pesquisa**

* Na visualização do professor, não era possível procurar um aluno.

**Interface do usuário**

* Em uma conta com alterações de taxonomia, as alterações não eram refletidas conforme esperado nas notificações.

### Problemas conhecidos nesta versão {#Knownissuesinthisrelease-1}

* Usando a barra de pesquisa, não é possível pesquisar por usuários excluídos na lista de usuários externos. Como solução alternativa, role para baixo para exibir a lista de todos os usuários e localize o usuário necessário manualmente.
* Se um usuário especial publicar em um painel externo, a solicitação de curadoria é recebida pelos SMEs no escopo seu escopo.

+++

+++Atualização 48

## Atualização 48

Data de lançamento: 02 de agosto de 2019

### Recursos novos e aprimorados {#Newandenhancedfeatures-5}

**Separação de escopo no Aprendizado social para usuários internos e externos** Um administrador pode definir escopos separados para alunos internos e externos. Existem duas novas seções para usuários internos e externos. Em ambas as seções, você pode definir os escopos para os grupos de alunos. Para usuários internos, você pode definir os valores da Característica do usuário. Para usuários externos, você pode definir o perfil externo, em que os alunos podem compartilhar o mesmo espaço social. Para obter mais informações, consulte [***Configurações do escopo***](../administrators/feature-summary/social-learning-configurations-as-an-admin.md#scopesettings).  **Social-Restringir criação de painéis sociais** Para restringir a criação de painéis por todos os alunos e moderar os painéis de forma eficaz, um administrador pode conceder permissões para criar painéis para um grupo seleto de usuários. O administrador pode restringir a criação de um painel a apenas um grupo selecionado e não a todos os alunos que participam do aprendizado social. Para obter mais informações, consulte [***Permissões de criação de painel***](../administrators/feature-summary/social-learning-configurations-as-an-admin.md#permission).  **Exibir apenas campos ativos vazios para os alunos** Um administrador pode optar por exibir os campos ativos ou ocultá-los depois que os valores forem preenchidos. Para obter mais informações, consulte a [***Exibição do usuário***](../administrators/feature-summary/add-users-user-groups.md#activefields).  **Os usuários internos são excluídos após uma duração especificada de inatividade** Um administrador pode definir a duração (em dias) dentro da qual um aluno interno é excluído se ele permanecer inativo durante a duração especificada. Para obter mais informações, consulte ***[Excluir usuários automaticamente](../administrators/feature-summary/settings.md#autodelete)***.  **Personalizar links no rodapé** Um administrador pode adicionar e personalizar links no rodapé. Os links também podem ser personalizados para várias localidades. O método existente de adicionar o link para Contatar administrador no rodapé também está disponível na seção **Links no rodapé**. Para obter mais informações, consulte [***Personalizar links de rodapé***](../administrators/feature-summary/settings.md#footer).

### Problemas conhecidos nesta versão {#Knownissuesinthisrelease-2}

* Os links de rodapé personalizados não aparecem para as funções do administrador de integração.

+++

+++Atualização 47 - Aplicativo móvel

## Atualização 47 - Aplicativo móvel

Data de lançamento: 24 de julho de 2019

Usuários do Android:

Esta atualização também suporta as alterações necessárias para aderir às recomendações revisadas da Google para implementar notificações por push. Portanto, você não receberá mais **notificações** se estiver usando a versão 2.7.4 ou mais antiga.

Para receber notificações, recomendamos atualizar para a versão 2.8.

### Recursos novos e aprimorados {#Newandenhancedfeatures-6}

**Aprendizado social**

Compartilhe sua experiência com colegas na forma de conteúdo gerado pelo usuário publicado em painéis de discussão baseados em tópicos. Outros alunos interessados em habilidades semelhantes podem seguir esses painéis para contribuir e aprender sobre o tópico, como em uma plataforma de mídia social.

Compartilhe ideias e insights significativos em um ambiente informal. Curta e deixe de curtir publicações, carregue conteúdo e comente em publicações. Para obter mais informações, consulte [***Aprendizado social no aplicativo móvel***](../learners/feature-summary/ipad-android-tablet-users.md#socialmobile).

**Compartilhar mídia em um painel**

Compartilhe imagens, documentos ou arquivos de áudio ou vídeo em qualquer painel, de forma que outros membros do painel possam visualizar sua publicação e começar uma interação.  Para obter mais informações, consulte [***Compartilhar publicação***](../learners/feature-summary/ipad-android-tablet-users.md#socialmobile).

**Enviar arquivos para os módulos de sala de aula e de atividade**

Envie de arquivos como comprovantes de conclusão do curso ao professor. O professor pode aprovar ou rejeitar o envio, com base no conteúdo do arquivo. Para obter mais informações, consulte [***Enviar arquivo para aprovação***](../learners/feature-summary/ipad-android-tablet-users.md#submitfile).

**Suporte atualizado da plataforma**

O aplicativo móvel Learning Manager para dispositivos móveis agora é compatível com dispositivos Android 7 e acima e dispositivos iOS 10 e superior. Para obter mais informações, consulte [***Requisitos do sistema***](../system-requirements.md).

### Problemas conhecidos nesta versão {#Knownissuesinthisrelease-3}

1. No Android, você não pode carregar um arquivo GIF em uma publicação, fazer comentários ou ao responder a um comentário.
1. Como moderador de qualquer painel, você não pode excluir publicações, comentários ou respostas dos usuários. No entanto, você pode executar essas ações no aplicativo da Web.
1. No aplicativo, você não pode marcar um tipo de pergunta.
1. Depois de ativar o aprendizado social no aplicativo, reinicie o aplicativo para ver a guia **Aprendizado social**. Se não vir a guia Aprendizado social, feche o aplicativo e, em seguida, reinicie-o. A guia Aprendizado social deveria estar visível.

+++

+++Atualização 46

### Recursos novos e aprimorados {#Newandenhancedfeatures-7}

## Atualização 46

Data de lançamento: 20 de junho de 2019

**Curadoria automática de conteúdo**

O aprendizado social permite dois métodos de curadoria do conteúdo publicado pelos alunos: **Sem curadoria** e **Curadoria manual**. Nesta versão, o Adobe Learning Manager aprimora o aprendizado social com recursos de curadoria automática por IA. Depois de publicado, o conteúdo é analisado para identificar se o conteúdo corresponde à habilidade atribuída. De acordo com a pontuação de confiança, o conteúdo pode ser publicado ou enviado para curadoria manual. Para obter mais informações, consulte *[**&#x200B; Curadoria assistida automaticamente &#x200B;**](../administrators/feature-summary/social-learning-configurations-as-an-admin.md#autocuration)**.***

**Mapear habilidades com domínios de habilidades**

Mapeie as habilidades da conta com os domínios de habilidades oferecidos no LMS do Learning Manager. Isso ajuda a vincular as habilidades da conta com os domínios de habilidades com suporte do Learning Manager para curadoria autoassistida. Para obter mais informações, consulte [***Mapear habilidade com domínios***](../administrators/feature-summary/curation-skills.md).

**Especificações do CSV e CSVs de amostra**

Especificações CSV atualizadas que você pode usar para mapear os dados existentes de migração do LMS. Use as especificações de csv para download mais recentes e os arquivos zip de csvs de amostra para entender o formato prescrito dos dados a serem inseridos. Para obter mais informações, consulte o [***Manual de migração***.](../integration-admin/feature-summary/migration-manual.md)

### Problemas corrigidos nesta versão {#Issuesfixedinthisrelease-4}

**API do Learning Manager**

* Quando um perfil externo é adicionado pelo método POST da API *externalProfile*, o e-mail de boas-vindas não é exibido.

**Painel do gerente**

* Se o gerente selecionasse a opção **Neste trimestre**, os detalhes de inscrição, andamento e conclusão do objeto de aprendizado não eram exibidos. Nesta versão, os detalhes são exibidos como esperado.

**Alunos em lista de espera**

* Nas versões anteriores do Learning Manager, depois do gerente inscrever os alunos, se um instrutor quisesse consultar os alunos em listas de espera, aparecia uma mensagem de erro. Nesta versão, um professor pode navegar na lista de alunos em lista de espera sem encontrar qualquer mensagem de erro.

**Visão geral da certificação**

* Quando um autor havia criado um curso e uma certificação com descrição e visão geral do conteúdo, caso um aluno acessasse a página do curso, a visão geral não era exibida como esperado. No entanto, o conteúdo estava visível nas páginas de visualização dos alunos nos aplicativos de Administrador e de Autor. Nesta versão, a visão geral aparece corretamente no aplicativo do Aluno.

**Catálogo**

* Em cada catálogo, o aluno pode exibir todos os objetos de aprendizado. Em versões anteriores, catálogos sem objetos de aprendizado ainda apareciam no início de outros catálogos. Nesta versão, catálogos que não possuem objetos de aprendizado aparecem na parte inferior dos catálogos.

+++

+++Atualização 45

Data de lançamento: 30 de maio de 2019

**Recursos novos e aprimorados**

* Pesquisa consolidada em todas as instâncias para alunos inscritos na seção Aluno do objeto de aprendizado. Pesquise por usuários inscritos na seção Aluno do objeto de aprendizado usando a pesquisa de digitação antecipada. Para obter mais informações, consulte [***Pesquisar por usuários inscritos***](../administrators/feature-summary/courses.md#searchforusers).
* Recursos completos de edição de objetos de aprendizado adquiridos através dos catálogos compartilhados. Para obter mais informações, consulte [***Controle de catálogos compartilhados***](../administrators/feature-summary/shared-catalog-full-control.md). Para ativar o recurso, entre em contato com o suporte do Learning Manager.
* Os professores agora podem identificar facilmente as sessões e os módulos com revisões pendentes. Para obter mais informações, consulte [***Revisões pendentes***](../instructors/feature-summary/learners.md#pending).

* As habilidades agora oferecem suporte à concessão de valores de crédito no formato decimal. Isso permite que os autores concedam valores decimais de crédito a um determinado curso. Para obter mais informações, consulte [***Suporte a casas decimais***](../administrators/feature-summary/skills-levels.md#decimal).
* Automatize a criação de funções personalizadas. Para obter mais informações, consulte [***Configurar funções através de arquivos .csv***](../integration-admin/feature-summary/configure-role-csv-files.md).
* Os envios necessários para certificações externas e módulos de atividade agora são opcionais. Isso permite que gerentes e professores avaliem sem um envio. Para obter mais informações, consulte [***Envio opcional***](../managers/feature-summary/learning-objects.md#optional).
* Baixe as transcrições de aluno dos usuários excluídos. Para obter mais informações, consulte [***Transcrições do aluno***](/help/migrated/administrators/feature-summary/reports/learner-transcripts.md).
* Suporte para os seguintes idiomas:

  * Coreano
  * Turco
  * Holandês
  * Polonês

**Problema conhecido**

* Os suporte a casas decimais nos créditos das habilidade é oferecido somente em inglês.
* Para os idiomas coreano, japonês e russo, o valor da hora do Meridiano de Greenwich da sessão não é exibido conforme o esperado.

**Problemas corrigidos nesta versão**

* As pontuações do questionário de um programa de aprendizado ou de uma certificação não são salvas nas guias Participação e Pontuação.
* Um administrador ou gerente não pode marcar como concluída uma certificação externa.
* Na caixa de diálogo Transcrições do aluno, um administrador não pode selecionar um intervalo de data personalizado se o idioma estiver definido como português ou espanhol.
* Um administrador não pode criar um perfil externo quando o idioma do perfil é o francês.
* Os campos ativos não estão visíveis na caixa de diálogo Editar usuário se o idioma não for o inglês.

+++

+++Atualização 44 - Aplicativo móvel

Data de lançamento: 26 de abril de 2019

* **Alterações na interface do usuário:** no aplicativo, as opções ![](assets/hamburger.jpg) e ![](assets/search-magnifying-glass-icon.png) agora aparecem na parte superior.

![](assets/1.png)

* **Digitalizar código QR para registrar:** os recursos de código QR foram aprimorados. Além do suporte à marcação de presença pelo código QR, esse recurso agora também oferece suporte à inscrição em cursos e à marcação da conclusão de um curso com o código QR.

  Para se inscrever e concluir um curso, você pode digitalizar um código QR fornecido pelo administrador. <!-- For more information on scanning QR codes in the web version of Learning Manager, see  [***Scan QR code***](https://helpx.adobe.com/captivate-Learning>Manager/whats-new.html#QRcodetoenrollcompleteenrollcompleteacourse) -->.

* **Várias tentativas no curso:** o aplicativo Learning Manager permite que o aluno realize cursos com várias tentativas habilitadas. <!-- For more information on setting up multiple attempts, see  [***Multiple attempts***](<https://helpx.adobe.com/captivate-Learning>Manager/authors/feature-summary/courses.html#Multiattempts). -->

<!-- NOTE TO AUTHORS: Above URLs are 404s -->

+++

+++Atualização 43

## Atualização 43

Data de lançamento: 28 de janeiro de 2019

* O tempo de aprendizagem usado por um aluno em um módulo podia ser contado várias vezes ao participar mais de uma vez. Esse problema foi corrigido.
* Marcar a presença de um objeto de aprendizado em uma sessão de vários dias pode exibir uma data de início incorreta da sessão para um aluno em uma transcrição de aprendizado. Esse problema foi corrigido.
* Os usuários podiam não ver um curso quando este curso era adicionado a um programa ou certificação de aprendizado concluído. Esse problema foi corrigido.
* A inscrição de usuários podia ocorrer de forma incorreta quando eles eram removidos de um grupo de usuários. Esse problema foi corrigido.
* O aluno e o instrutor podiam não receber um e-mail quando os detalhes da sessão eram alterados no aplicativo do instrutor. Esse problema foi corrigido.
* O URL do Adobe Connect podia não funcionar corretamente quando &#39;/’ era fornecido no final do URL. Esse problema foi corrigido.
* Uma mensagem de erro podia ser exibida na seleção de pelo menos um módulo obrigatório de um curso já publicado. Esse problema foi corrigido.
* Quando um aluno conclui um curso e este é marcado como obrigatório pelo autor, a conclusão do curso não pode ser marcada como concluída. Esse problema foi corrigido.
* O valor marcado de um módulo selecionado em um curso duplicado podia não aparecer imediatamente. Ele era exibido apenas como um curso duplicado quando a página era atualizada. Esse problema foi corrigido.
* Todos os módulos eram exibidos como desmarcados no modo de edição após a publicação de um curso. A página precisa ser atualizada para visualizar as alterações. Esse problema foi corrigido.
* A seleção de um módulo obrigatório podia estar disponível para um curso solicitado quando não deveria. Esse problema foi corrigido.
* Um módulo obrigatório continuava a aparecer na caixa de seleção suspensa mesmo após a remoção dele ao editar o curso. Esse problema foi corrigido.
* Os módulos de pré-trabalho e teste podiam estar marcados como obrigatórios por padrão. Esse problema foi corrigido.
* Ao clicar no link de feedback N3 no e-mail, o modo de feedback podia não abrir. Esse problema foi corrigido.
* A certificação podia estar ausente no relatório suspenso do painel, embora estivesse visível no aplicativo do gerente e na lista de API de dados. Esse problema foi corrigido.
* Alguns objetos de aprendizado não podiam ser desativados pelo administrador devido à falta de permissões, embora os catálogos compartilhados fossem independente das contas do Learning Manager. Esse problema foi corrigido.

+++

+++Atualização 42

Atualização 42

Data de lançamento: 11 de janeiro de 2019.

* A inserção de notificações do usuário pode falhar aleatoriamente e, como consequência, os e-mails associados não são entregues. Esse problema foi corrigido.
* `If a Learner is enrolled in Learning Program 1 and a Course in Learning Program 2, when the Learning Transcript is downloaded for a user group or more than one individual, the Learning Transcript may have missing data. This issue is fixed.`

+++

+++Atualização 41

Atualização 41Data de lançamento: 1º de dezembro de 2018.

* Os administradores podem controlar a permissão dada aos alunos para ver as pontuações do questionário nas transcrições do aluno. Isso pode ser ativado/desativado na página Configurações.
* A inserção de notificações do usuário pode falhar aleatoriamente e, como consequência, os e-mails associados não são entregues. Esse problema foi corrigido.
* Os dados do tempo gasto no aprendizado podem não ser exibidos na transcrição do aluno e nos relatórios do painel. Esse problema foi corrigido.
* As informações sobre atividades como inscrição/conclusão podem não estar presentes na transcrição do aluno baixada pelo gerente. Isso foi corrigido.
* Os módulos que fazem parte de um curso em andamento podem aparecer como concluídos na transcrição do aluno. Esse problema foi corrigido.
* A transcrição do aluno pode não exibir os dados baixados conforme o intervalo de datas selecionado. Esse problema foi corrigido.
* Somente para usuários com a função Autor atribuída, os catálogos podem não aparecer. Esse problema foi corrigido.
* Quando um administrador de função personalizada baixa a transcrição do aluno, o relatório baixado não terá informações sobre os OAs que faziam parte apenas dos catálogos padrão. Esse problema foi corrigido.
* Pode ocorrer incompatibilidade no número total de usuários e na lista de usuários na página do grupo de usuários. Isso foi corrigido.
* A janela pop-up do programa de aprendizado pode não ser exibida mesmo quando ativada e os usuários podem ser redirecionados para a página do objeto de aprendizado. Esse problema foi corrigido.
* Quando a lista de espera é apagada e os alunos estão registrados em um curso, o administrador pode receber uma notificação por e-mail com seu nome em vez do nome do aluno que está sendo indicado. Esse problema foi corrigido.
* O Sobrenome pode não aparecer na interface do usuário para um usuário adicionado por meio da API de usuário do POST. Esse problema foi corrigido.

+++

+++Atualização 40

Atualização 40

Data de lançamento: setembro de 2018.

Aprimoramento do desempenho

* Os usuários podem enfrentar problemas de tempo limite ao fazer grandes conjuntos de transcrição do aluno. Esse problema foi corrigido.
* Os usuários podem sofrer atraso ao baixar grandes conjuntos de relatórios de inscrição nos quais está gravada a pontuação do questionário do aluno. Esse problema foi corrigido.
* Baixar grandes conjuntos de relatórios de pontuação do questionário pode levar mais tempo que o normal. Isso foi corrigido.
* Quando o aluno termina um programa de aprendizado, o formulário de comentários N1 pode não ser exibido automaticamente, mesmo quando a janela pop-up automática é ativada pelo Admin Console. Esse problema foi corrigido.
* Nos relatórios baixados de registro de auditoria do usuário e do conteúdo, as colunas modificadas pelo nome do usuário e pelo e-mail do usuário podem não ser registradas. O relatório mostra o sistema em tais instâncias. Isso foi atualizado para ser marcado como Desconhecido.

+++

+++Atualização 39

Data de lançamento: 19 de maio de 2018.

* Esta versão do Adobe Learning Manager traz novos recursos e aprimoramentos. Ela oferece a capacidade de criar funções personalizadas, adicionar rótulos de catálogo, limpar usuários, gerenciar marcas, renomear objetos de aprendizado, integração do Slack, novas integrações do conector, suporte a xAPI e muito mais. Para obter mais informações sobre os novos recursos e aprimoramentos, consulte [Resumo dos novos recursos](../whats-new.md#main-pars_text).

* O Learning Manager está em conformidade com o GDPR. Para mais informações, consulte [Conformidade do Learning Manager com o GDPR](/help/migrated/kb/prime-gdpr.md).

## Problema conhecido {#knownissue}

* O hiperlink para o número dos cursos e certificações dentro da janela modal de etiquetas inclui cursos fantasmas e certificações repetidas. Ao clicar no hiperlink, estes cursos e certificações podem não ser listados, causando discrepância nos números.

+++

+++Atualização 38

* Os alunos nos estados Pendente ou Aguardando aceitação estavam sendo marcados como concluídos. Esse problema foi corrigido.
* Quando um professor pesquisa e seleciona todos os alunos, o número de alunos selecionados e a contagem mostrada têm disparidades. Esse problema foi corrigido.
* Quando você pesquisa e seleciona qualquer aluno e marca a presença do aluno, o Learning Manager pode marcar a presença para todos os alunos. Isso foi corrigido.
* O Learning Manager exibiria nos e-mails a hora no formato de 24 horas. Esse problema foi corrigido. A hora é exibida agora no formato de 12 horas.
* Quando um gerente indica um aluno para um curso usando o botão disponível na página de notificações, a janela modal de indicação pode não ser carregada. Esse problema foi corrigido.
* Nos relatórios exportados do Excel, a data do prazo, que deve ser a data de inscrição + dias para concluir o valor definido na instância automática dos OAs, seria exibida incorretamente. Esse problema foi corrigido.

* Os resultados da pesquisa de usuários são exibidos vazios quando não há nenhum usuário no grupo pesquisado. Esse problema já foi corrigido.
* Os gerentes não podiam ser excluídos mesmo se não houvesse subordinados diretos. Esse problema foi corrigido. Os gerentes agora podem ser excluídos.
* A funcionalidade de redefinição do progresso do módulo podia parar de funcionar. Esse problema já foi corrigido.
* A certificação excluída pode aparecer no widget para alunos. Esse problema foi corrigido.
* O problema com o cálculo da eficácia do curso foi resolvido.

* O problema de integração de novas contas do Connect foi corrigido.
* O pop-up automático do Feedback N1 podia não ser exibido se estivesse ativado nas instâncias não padrão. O problema foi corrigido.
* O professor não conseguia marcar a presença para todos os usuários de uma só vez nas sessões que faziam parte de programas de aprendizado/certificações. Isso foi corrigido.

+++

+++Atualização 37

Data de lançamento: 25 de março de 2018

A versão de março de 2018 de Adobe Learning Manager traz novos recursos e aprimoramentos incríveis. Ele traz até você, geração de relatórios de trilha de auditoria de usuários e relatórios de logon/acesso, fornece aos alunos a capacidade de escolher instâncias do curso, aprimoramentos para salas de aula e salas de aula virtuais e muito mais. Esta versão também oferece a você correções de erros e aprimoramentos no desempenho.

Para ler tudo o que há de novo nesta versão, consulte [Novidades no Adobe Learning Manager](../whats-new.md).

### Problema conhecido {#KnownIssue-1}

**Problema:** Acessar alguns objetos de aprendizado específicos que usam o Internet Explorer v11.1478.10586.0 pode travar o Learning Manager.

**Solução:** Atualize o navegador Internet Explorer 11 para a versão mais recente entrando em contato com a equipe de TI da sua empresa.

+++

+++Atualização 36

Data de lançamento: 22 de janeiro de 2018.

### Problemas corrigidos {#issuesfixed}

* Fazer qualquer alteração na configuração do modelo de e-mail pode fazer com que o banner de e-mail desapareça. Esse problema foi corrigido.
* Os alunos podem não conseguir adicionar/iniciar ajudas de tarefa privadas. Isso foi corrigido.
* Os grupos de usuários personalizados presentes em uma conta podem não estar listados no campo do grupo de usuários no modal de adicionar/editar relatório. Esse problema foi corrigido.
* Se uma imagem de medalha tiver espaço no nome, talvez ela não seja exibida para o aluno na página inicial.
* Quando um usuário registrado é excluído de um curso, o relatório do curso e o relatório do questionário podem não ser gerados para esse curso específico. Esse problema foi corrigido.
* Se o administrador muda o número de vagas indicadas de um gerente, o total pode parecer incorreto na solicitação de indicação quando aberto em locais diferentes. Esse problema foi corrigido.
* Ao converter um usuário externo em um usuário interno, o usuário pode não ser adicionado ao grupo Todos os alunos internos. Esse problema foi corrigido.
* Se pesquisar por um aluno individual, selecioná-lo e executar a ação de cancelar a inscrição, pode resultar em um cancelamento de inscrição de todos os alunos de tal grupo em vez de apenas o aluno selecionado. Esse problema foi corrigido.
* Como administrador, você pode não ser capaz de usar a caixa de verificação para selecionar um aluno dentro dos certificados. Esse problema foi corrigido.
* A criação e a atualização dos grupos de usuários com mais de 600 usuários individuais podem falhar. Esse problema foi corrigido. Agora você pode criar grupos de usuários com mais de 600 usuários individuais.
* Se excluir um grupo de usuários personalizado que faz parte de outro grupo de usuários personalizado, a regra de intersecção pode transferir o número de usuários para o grupo maior. Esse problema foi corrigido.
* Quando o catálogo padrão é desativado e um novo catálogo é criado, e se o gerente tem acesso a este catálogo recém-criado, ele talvez não consiga pesquisar nenhum curso em tal catálogo. Esse problema foi corrigido.
* Os usuários do aplicativo móvel podem não receber feedback N1 como notificações push. Esse problema foi corrigido.

+++

+++Atualização 35

Data de lançamento: 7 de janeiro de 2018.

Essa versão do Learning Manager traz as otimizações de desempenho voltadas para melhorar a estabilidade, o desempenho e a segurança.

### Aprimoramentos {#enhancements}

* Experimente pesquisas flexíveis ao pesquisar por cursos e usuários em todos os aplicativos. Isso inclui a pesquisa de cursos, usuários e grupo de usuários.
* Suporte ao uso do conector Box para integrar o Learning Manager aos sistemas externos a fim de automatizar a sincronização dos dados. Para obter mais informações, consulte o [conector Box](../integration-admin/feature-summary/connectors.md#main-pars_header_302653946).
* Especificações CSV atualizadas que você pode usar para mapear os dados existentes de migração do LMS. Use as especificações de csv para download mais recentes e os arquivos zip de csvs de amostra para entender o formato prescrito dos dados a serem inseridos. Para obter mais informações, consulte [Migração manual](../integration-admin/feature-summary/migration-manual.md).

+++

+++Atualização 34

### Problemas corrigidos {#IssuesFixed-1}

* Os comunicados podem falhar quando o número de usuários é alto. Esse problema foi corrigido.
* Acessar a conta do Learning Manager usando o URL de subdomínio na União Europeia poderia redirecionar os usuários para uma página diferente. Esse problema foi corrigido.
* Quando um LP é solicitado, um aluno pode consumir o LP somente na ordem especificada. Os alunos podiam realizar os cursos que não estavam listados primeiro usando os hiperlinks do curso. Esse problema foi corrigido. Os alunos não podem mais iniciar um curso até que ele termine o anterior.

* A mensagem de erro “Versão do navegador não suportada” pode não aparecer em versões não suportadas do Internet Explorer (IE 7, IE 8, IE 9 e IE 10) e do Safari (versão 7, 8 e 9). Esse problema foi corrigido.



+++

+++Atualização 33

Data de lançamento: 5 de outubro de 2017.

### Problemas corrigidos {#IssuesFixed-2}

* As alterações feitas em um curso compartilhado podiam não ser propagadas para a conta compartilhada se o autor salvasse automaticamente o curso na conta principal. Esse problema foi corrigido.
* Às vezes, em projetos específicos do Learning Manager, o conteúdo costumava congelar no Fluidic Player. Esse problema foi corrigido.

* A listagem do calendário no widget Calendário do aprendizado no Painel do aluno podia aparecer em ordem aleatória. Esse problema foi corrigido. A listagem agora será exibida de forma ordenada.
* Ao marcar a participação usando a opção Selecionar todos, a presença dos alunos era marcada em todos os objetos de aprendizado da mesma sessão. Esse problema foi corrigido.
* Em certas telas de alta resolução, o e-mail recebido do Learning Manager tinha problemas de alinhamento e truncamento na imagem e no texto do banner. Esse problema foi corrigido.
* Certos e-mails do Learning Manager, como e-mails sem dados de notificação, não estavam sendo acionados para os usuários. Por exemplo, o e-mail recebido ao criar e ativar o perfil externo e o e-mail recebido ao configurar uma conta do Connect. Esse problema foi corrigido.
* Ao criar uma LP, definir um lembrete, inscrever usuários e, em seguida, alterar o prazo da instância, o prazo alterado pode não ser refletido nos lembretes. Isso foi corrigido. Os lembretes agora mostram o prazo alterado.
* Em certos casos, para o conteúdo criado usando o Adobe Presenter, o tempo total e o tempo decorrido no fluidic player não estavam em sincronia com o conteúdo. Esse problema foi corrigido.
* Em alguns casos, após adicionar um programa de aprendizado a um catálogo, a opção para adicionar ainda podia ser ativada. Esse problema foi corrigido.
* Abrir o Learning Manager em um navegador do dispositivo exibe uma opção para experimentar o Learning Manager no aplicativo do dispositivo. Clicar em sim deve iniciar a Play Store (Android) se o aplicativo não estiver instalado ou iniciar o aplicativo se instalado (no Android e no iOS). Este fluxo de trabalho tinha problemas e foi corrigido.

+++

+++Atualização 32

Data de lançamento: 17 de agosto de 2017

### Problemas corrigidos {#IssuesFixed-3}

**Curso com várias versões de um módulo volta para a versão anterior na ação de exclusão.**

Quando um curso tem várias entradas de versão de um módulo em módulos específicos, ao excluir o módulo, ele podia voltar para a versão anterior e não ser totalmente excluído. Esse problema foi corrigido.

**As alterações feitas em um curso compartilhado podiam não ser propagadas se ele fosse salvo automaticamente ao mover-se pelas guias.**

As alterações feitas em um curso compartilhado podiam não ser propagadas para a conta inquilina se o autor na conta principal salvasse automaticamente o curso movendo para a guia seguinte. Esse problema foi corrigido.

**Os usuários não conseguiam alterar o prazo de conclusão das instâncias de um curso somente de atividade.**

Os usuários não conseguiam alterar o prazo de conclusão de uma instância em cursos de atividade visto que o prazo podia ser revertido para a data anterior. Esse problema foi corrigido.

**Impossibilidade de usar uma ID exclusiva depois de removida de um objeto de aprendizado.**

Ao atribuir uma ID exclusiva a um curso e removê-la, podia não ser possível usar a ID novamente. Esse problema foi corrigido.

**Um programa de aprendizado que já está registrado como parte de um evento de plano de aprendizagem pode aparecer como parte de outro evento no aplicativo do aluno.**

Se um programa de aprendizado já estivesse registrado como parte de um evento de plano de aprendizagem, ele podia aparecer como parte de outro evento no aplicativo do aluno. Esse problema foi corrigido.

**O aluno recebe e-mails de lembretes com data de conclusão/hora da sessão especificados incorretamente.**

Os alunos geralmente recebiam e-mails com lembretes de prazo incorretos/lembretes de tempo da sessão devido a correções de fuso horário. Esse problema foi corrigido.

**O cronograma do quadro de classificação da gamificação mostra alunos externos se forem convertidos de aluno externo em aluno interno.**

O cronograma do quadro de classificação da gamificação do aluno interno podia mostrar aluno externo se ele fosse convertido de aluno externo a aluno interno. Esse problema foi corrigido.

**O campo UUID de um aluno é exibido no formato editável ao criar usuários únicos e CSV em uma conta habilitada para UUID.**

O campo UUID era exibido ao aluno ao completar seu perfil mesmo quando o administrador tinha fornecido o UUID para usuários únicos e CSV. Esse problema foi corrigido.

**O tempo de aprendizagem gasto não está sendo captado nos relatórios em alguns casos.**

Os dados do tempo de aprendizado gasto não estavam sendo exibidos nos relatórios de um aluno:

* Se a sua presença for marcada automaticamente pelo sistema para os módulos de conexão.
* Quando um código QR era digitalizado para os módulos CR e VC usando o aplicativo Learning Manager do dispositivo.

**Esta versão do Learning Manager também introduziu aprimoramentos e correções de erros relacionados ao reprodutor do dispositivo.**

* Problemas relacionados à conclusão dos módulos de atividade. Esse problema foi corrigido.
* Quando o aluno estava reproduzindo um vídeo no modo retrato, os botões +10 e -10 podiam não funcionar. Esse problema foi corrigido
* A experiência de reprodução de determinados projetos de amostra foi aprimorada quando reproduzidos em um dispositivo Android (móvel e tablet), visto que anteriormente podia ocorrer uma reprodução trêmula.
* Quando uma nova nota é adicionada, o painel de notas deveria fechar e a reprodução deveria continuar no reprodutor. Isso não pode ocorrer em alguns casos. Esse problema foi corrigido.
* Ao abrir as notas adicionadas a um módulo, o botão Fechar podia não ser exibido. Esse problema foi corrigido.
* Quando o estudante abre o painel ‘Notas’ usando o marcador de notas, pode ser necessário clicar duas vezes no ícone de notas para fechar o painel.
* Ao clicar no índice, ele podia não se contrair automaticamente e precisava ser fechado manualmente para visualizar o conteúdo. Esse problema foi corrigido.
* Um curso com um módulo em vários idiomas não podia exibir todos os idiomas disponíveis porque a barra de rolagem não se ampliava corretamente. Esse problema foi corrigido.
* Ao abrir um módulo de curso da atividade de terceiros em um reprodutor no modo paisagem, a orientação do texto podia na se ajustar, dificultando a navegação. Esse problema foi corrigido.
* A área de toque do botão Fechar do reprodutor foi aumentada nos modos on-line e off-line.
* O índice não se fechava automaticamente quando a orientação do dispositivo era alterada. Esse problema foi corrigido.
* Alguns problemas menores relacionados à interface do usuário, como o alinhamento do botão Play, do botão de opção e de outras configurações nos modos paisagem e retrato, foram corrigidos.

* O problema da barra de busca ser exibida mesmo quando a opção mostrar controle de reprodução está desmarcada no conteúdo foi corrigido.
* O botão Fechar do reprodutor não era visível em determinados projetos quando a orientação do dispositivo era alterada. Esse problema foi corrigido.
* O problema relacionado à seção do índice do módulo que aparecia truncada no modo paisagem no reprodutor do dispositivo foi corrigido. Em alguns casos, o índice não era visível para o conteúdo no reprodutor do dispositivo. Isso também foi corrigido.

**Esta versão do Learning Manager também trouxe os aprimoramentos e correções listados abaixo para o aplicativo do dispositivo**.

* A notificação de envio relacionada aos prazos de conclusão podia não ser entregue em alguns dispositivos. Esse problema foi corrigido.
* Agora também oferecemos suporte ao ciclo de vida do objeto de aprendizado no aplicativo do dispositivo. Os alunos agora podem acessar o conteúdo mais recente nos objetos de aprendizado se tiverem sido editados pelo autor.

* Os problemas de orientação do aplicativo (incluindo a orientação padrão - modo retrato) Learning Manager foram corrigidos.
* Podia não haver uma opção para atualizar o conteúdo quando o usuário passava do modo off-line para o modo on-line.
* A ordenação do módulo agora é suportada nos cursos no aplicativo do dispositivo no modo on-line.

* Se um usuário não tivesse baixado nenhuma ajuda de tarefa, ao clicar na guia Minhas ajudas de tarefa no modo off-line o aplicativo podia travar no iOS e mostrar uma mensagem de erro de carregamento de dados no Android. Isso foi resolvido.
* O aplicativo Learning Manager fechava ou exibia um erro se o curso fosse acessado imediatamente depois de desativar a Internet, mesmo se fosse um curso baixado. Esse problema já foi corrigido.
* Às vezes, quando você digitalizava o código QR, ele exibia uma imagem capturada da digitalização anterior do código QR. Isso foi corrigido.
* Uma mensagem de erro podia ser exibida em determinadas ocasiões ao tentar remover uma ajuda de tarefa que já tinha sido adicionada a partir da guia Minhas ajudas de tarefa. Esse problema foi corrigido.

+++

+++Atualização 31

Data de lançamento: 16 de julho de 2017

### Aprimoramentos {#Enhancements-1}

**Gamificação**

Esta versão aumenta o escopo da gamificação. Os usuários externos agora podem participar da gamificação. Como administrador, você pode definir o escopo da gamificação alterando as configurações do escopo. É possível ativar de forma seletiva a gamificação entre usuários, grupos ou locais de perfil similar.

**Aprimoramentos em usuários externos**

Com esse aprimoramento, é possível definir uma escala de tempo depois do qual os usuários são excluídos automaticamente após o período de inatividade. O aprimoramento também permite que o administrador adicione novamente o usuário como aluno externo no caso de alunos excluídos manual e automaticamente.

**Ajuda de tarefa, comunicados e relatório de cancelamento de inscrição**

As ajudas de tarefa são um conteúdo de treinamento a que os alunos podem ter acesso sem ter de se inscrever em um objeto de aprendizado específico, como um curso ou programa de aprendizado. Com esse aprimoramento, os administradores podem extrair e fazer download de relatórios das ajudas de tarefa. Como administrador, você também pode gerar um relatório de todos os comunicados enviados por você. Os administradores e os gerentes também podem extrair um relatório dos alunos que cancelaram a inscrição.

**Conectores do Learning Manager**

Agora é possível exportar habilidades do usuário para um local FTP para fazer a integração com qualquer sistema de terceiros usando a opção de exportação dos dados. Especifique o nome da conexão da integração e escolha se deseja importar usuários internos ou exportar habilidades do usuário configurando-os ou buscando-os quando necessário.

**Copiar instâncias do curso**

Você já pode copiar o URL da instância clicando na seta suspensa no canto superior direito de uma instância.

### Problemas corrigidos {#IssuesFixed-4}

**Usuários que não recebem convite do calendário ao ser inscrito no programa de aprendizado**

Os usuários às vezes não recebiam o arquivo (.ics) de convite do calendário quando se inscreviam em programas de aprendizado, certificados em sala de aula e sessões do Connect. Esse problema foi corrigido. Agora os usuários receberão os arquivos .ics como anexos informando os detalhes da sessão junto com o e-mail de inscrição.

**A descrição da atividade, mesmo se fornecida em vários idiomas, ainda podia ser exibida em inglês**

Um usuário cuja a preferência de idioma do conteúdo estava definida como um idioma diferente do inglês via, ainda assim, a descrição do módulo de atividade em inglês. Esse problema foi corrigido.

+++

+++Atualização 30

Data de lançamento: 30 de junho de 2017

### Melhorias {#Enhancements-2}

**Os objetos de aprendizado múltiplos oferecem suporte ao plano de aprendizagem**

Como administrador ou autor, você pode atribuir vários objetos de aprendizado a um plano de aprendizagem. Se uma instância do objeto de aprendizado se aposentar ou se expirar, o plano de aprendizagem inteiro será desativado automaticamente. Com este melhoria, você também pode pesquisar nos campos **[!UICONTROL Aprendizados concluídos]** e **[!UICONTROL Aprendizados inscritos]** usando as IDs exclusivas de objetos de aprendizado.

**Acessibilidade**

Com esta atualização, o Learning Manager Learner Experience agora é compatível com o padrão de acessibilidade da seção 508. O Learning Manager também é compatível com a versão mais recente do **[!UICONTROL JAWS]**. Este recurso é compatível somente com o Aplicativo do aluno. Use o Internet Explorer 11, Windows Chrome ou Safari do MacOS para acessar esse recurso.

### Problemas corrigidos {#IssuesFixed-5}

**Informação incorreta em determinados fusos horários**

Os lembretes de prazo de conclusão comunicavam o número de dias restantes incorretamente para alunos em determinados fusos horários. Esse problema foi corrigido.

**Problemas do Programa de aprendizado no caso de programas expirados**

O lançamento dos módulos do Programa de aprendizado apresentava problemas se a ocorrência do programa houvesse expirado. Isso levou à expansão do módulo não funcionar e alunos não puderam iniciar o player e visitar o conteúdo. Esse problema foi corrigido.

**Problemas de tradução no aplicativo do aluno**

Os usuários avançados do Learning Manager tiveram alguns problemas de tradução no aplicativo do aluno. Esses problemas foram corrigidos.

**Problemas relacionados à assinatura de uma habilidade**

Em alguns casos, os alunos não conseguiam assinar uma habilidade nova. Esse problema foi corrigido.

+++

+++Atualização 29

Data de lançamento: 9 de abril de 2017

### Novos recursos {#newfeatures}

Para obter uma lista dos novos recursos e aprimoramentos da versão de abril do Learning Manager, consulte [Novidades](../whats-new.md).

**Aplicativo para aluno baseado em widget**

Use os widgets da página inicial para controlar seus cursos, habilidades e realizações. Use a barra de pesquisa para realizar pesquisas em todo o LMS que inclui todos os objetos de aprendizado, catálogos, habilidades, notas e discussões

Para obter informações detalhadas sobre a nova página inicial, consulte [Página inicial do aluno no Learning Manager](../learners/feature-summary/getting-started-learner.md).

**Configurações do administrador para o painel do aluno**

Como administrador, você pode controlar a página inicial do aluno ativando e desativando diferentes widgets.

**Aplicativo móvel do Learning Manager para alunos**

O novo aplicativo móvel do Learning Manager permite que os alunos usem o aplicativo para se inscreverem e realizarem cursos. O aplicativo também pode ser usado para gerenciar painéis.

Para saber mais sobre a utilização do Learning Manager em dispositivos móveis, consulte [Aplicativo para alunos do Learning Manager para dispositivos móveis](../learners/feature-summary/ipad-android-tablet-users.md#main-pars_header_1451175907).

**Marcar presença usando o código QR**

Use o código de digitalização QR para marcar sua presença nas sessões de sala de aula usando dispositivos móveis.

**Função de professor**

Agora o Learning Manager inclui professores nos módulos. Os professores podem gerenciar as sessões do módulo incluindo a hora, o local e o limite de vagas dos módulos que são atribuídos a eles.

Para exibir informações detalhadas sobre os professores, consulte [Professores no Learning Manager](../instructors/feature-summary/getting-started.md#main-pars_header).

**Conta entre parceiros**

Se for administrador, você pode criar contas entre parceiros com os quais pode compartilhar suas licenças compradas.

Para saber como criar e gerenciar contas entre parceiros, consulte [Contas entre parceiros](../administrators/feature-summary/peer-account.md#main-pars_text).

**Solicitações de equivalência de curso**

Use a opção **[!UICONTROL Adicionar Novo Idioma]** ao adicionar um módulo ou curso para disponibilizá-lo em vários idiomas e formatos.

**Transcrição do aluno**

O Learning Manager oferece aos administradores e gerentes a capacidade de baixar os dados da transcrição para controlar o histórico de aprendizagem dos indivíduos e das equipes.

**Integração com outros provedores de conteúdo**

O Learning Manager introduziu três novos conectores nesta versão, para que os alunos possam acessar e realizar cursos dos seguintes provedores de conteúdo: Lynda.com, getAbstract e Harvard ManageMentor.

Para saber como configurar e usar cada um desses conectores, consulte [Conectores](../integration-admin/feature-summary/connectors.md#main-pars_header).

**ID exclusiva dos objetos de aprendizado**

Ao criar objetos de aprendizado, agora os autores e os administradores podem especificar IDs exclusivas para cursos, programas de aprendizado ou certificações. Se desejar ativar a ID exclusiva ao criar um objeto de aprendizado, clique em Configurações > Geral. Selecione a caixa de seleção Ativar ao lado da opção IDs exclusivas do objeto de aprendizado.

**Quadro de discussão dos alunos**

Use o quadro de discussão dos cursos para interagir com colegas e professores. Como aluno, você pode exibir todas as postagens dos cursos. No entanto, pode excluir apenas as postagens que você publicou. Para obter mais informações sobre o Quadro de discussão, consulte [Exibindo e participando de discussões](../learners/feature-summary/courses.md#main-pars_header_1772461149).

### Aprimoramentos {#Enhancements-3}

**X de Y cursos**

Os critérios de conclusão dos objetos de aprendizado, como cursos, certificações e planos de aprendizado, podem ser configurados de forma que os alunos precisem concluir apenas X de Y módulos ou cursos. Os autores podem, da mesma forma, definir os critérios de conclusão das certificações e planos de aprendizado.

Para obter mais informações sobre este recurso, consulte [Critérios de conclusão do curso](../learners/feature-summary/courses.md#main-pars_image_1164377098).

**Moderação do curso**

Os administradores agora recebem notificações sempre que um autor edita ou atualiza os módulos e republica um curso.

**Configurações de redefinição de módulos do administrador**

Agora, os administradores têm a capacidade de configurar a opção Redefinir módulo para permitir que os alunos redefinam um curso com falha ou incompleto.

**Catálogo do relatório**

Ao criar relatórios no Learning Manager, agora você pode gerar relatórios e gráficos dos catálogos.

**Aprimoramentos do plano de aprendizagem**

Agora, os administradores podem criar os planos de aprendizado dos tipos Dentro do prazo. No Plano de aprendizagem dentro do prazo, um administrador pode especificar o nome do evento, escolher a data do evento e selecionar o grupo de usuários ao qual o evento pertence.

**Mensagens de inscrição específicas aos curso**

Agora, os administradores podem configurar e enviar mensagens de inscrição específicas ao curso através de e-mail para os alunos.

**Comunicados pop-up**

Como administrador, agora você pode habilitar o recurso Pop-up para comunicados.

**Suporte a URL em comunicados**

Você pode adicionar URLs como comunicados adicionando o URL no HTML.

**Adicionar novos tipos de entrega (cursos)**

O Adobe Learning Manager agora permite adicionar tipos de entrega dos cursos.

**Aprimoramentos da função de autor**

Os autores anteriores só podiam criar módulos e tutoriais. Agora, os autores também têm a capacidade de criar as certificações e programas de aprendizado para alunos.

**Função de autor para usuários externos**

Como administrador, você pode atribuir funções de autor aos usuários externos.

**Vários autores**

O Learning Manager agora permite que vários autores editem simultaneamente o mesmo grupo de conteúdo.

**Aprimoramentos do Adobe Connect**

Agora você pode configurar um único URL do Adobe Connect com várias contas do Learning Manager.

**Suporte a novos idiomas**

Nessa versão, há suporte aos idiomas japonês, português do Brasil e italiano.



+++

+++Atualização 28

Data de lançamento: 30 de janeiro de 2017

### Problemas corrigidos {#IssuesFixed-6}

#### Configurações da conta {#accountsettings}

Como administrador, ao clicar em Perfil externo e escolher Ações > Alterar perfil, não eram listados todos os perfis. Esse problema já foi corrigido.

#### Ciclo de vida do curso {#courselifecycle}

* Ao iniciar um curso criado com a ferramenta de e-learning da biblioteca do Biz, a ação “Retomar” não funcionava. Esse problema foi corrigido.
* Alguns usuários não conseguiam iniciar um curso no iPad usando o link do curso nos comunicados. Esse problema já foi corrigido.
* Ao clicar no botão Continuar no programa do aluno, você não podia acessar os cursos na ordem. Esse problema já foi corrigido.
* O rótulo Visão geral do curso para os cursos no programa do aluno foi colocado anteriormente no lugar errado. Esse problema já foi corrigido.

#### Aplicativo do aluno {#learnerapp}

* Em seu dispositivo, se você abrisse a imagem de um comunicado no modo de tela cheia, não era possível voltar ao aplicativo. Agora esse problema foi corrigido.
* O conteúdo da Tincan carregado do Captivate não era reproduzido no modo on-line em sistemas operacionais Android e iOS. Esse problema foi corrigido.

#### Relatórios do curso {#coursereports}

São gerados relatórios incorretos de transcrição do aluno no Learning Manager quando o curso tem várias versões dos módulos. Esse problema já foi corrigido.

#### Camada da API {#apilayer}

Você encontra um erro sempre que tenta obter as informações de versão do módulo usando AP/courses/{coursesid}. Isso agora foi corrigido.

+++

+++Atualização 27

Data de lançamento: 23 de dezembro de 2016.

### Novos recursos {#Newfeatures-1}

A Adobe permite que as empresas migrem os dados de treinamento e o conteúdo do treinamento da sua organização dos seus sistemas de gerenciamento de aprendizagem (LMS) existentes para o aplicativo de LMS do Learning Manager.

O Learning Manager fornece as ferramentas e modelos necessários para que o administrador de integração da sua organização possa configurar e executar as tarefas de migração.

Para obter mais informações sobre o recurso Migração, consulte a [Ajuda manual sobre migração](../integration-admin/feature-summary/migration-manual.md)

### Aprimoramentos {#Enhancements-4}

**Registro do usuário**

Como administrador, você pode adicionar nomes de domínio específicos ao adicionar usuários externos. Quando os alunos se registram na conta, podem inserir endereços de e-mail apenas desses nomes de domínio.

Você também pode enviar links de verificação de e-mail para o e-mail dos usuários quando os usuários se registram na conta. Para obter mais informações sobre esse aprimoramento, consulte [Adicionar usuários/grupos de usuários](../administrators/feature-summary/add-users-user-groups.md#main-pars_header_1217981931).

**Fluidic Player**

O Fluidic Player permite agora que você altere a velocidade de reprodução. Você pode escolher cinco variantes de velocidade disponíveis. O Fluidic Player também permite que você controle as configurações de volume ao fazer um curso.

Como aluno, você também pode avançar ou retroceder 10 segundos usando os novos ícones nos dois lados do botão Reproduzir do Fluidic Player. Para obter mais informações sobre esses aprimoramentos, consulte [Fluidic Player](../learners/feature-summary/fluidic-player.md).

Os aprimoramentos do Fluidic Player se aplicam somente aos vídeos.

+++

+++Atualização 26

Data de lançamento: 06 de dezembro de 2016.

### Aprimoramento {#enhancement}

Como parte desta atualização, o Learning Manager fornece um ponto final <!-- [PATCH/users/{id}](<https://learningmanager.adobe.com/docs/Learning>Managerapi/v1/#!/user/patch_users_id) --> para atualizar os usuários em um aplicativo. Você pode acessar esse ponto final da API na função Administrador. Ao usar&#x200B;**&#x200B;**&#x200B;este ponto final, você pode atualizar as seguintes informações dos usuários do Learning Manager:

* Nome
* E-mail
* Perfil
* Função
* Gerente

### Problema corrigido {#issuefixed}

**Fluidic Player**

Quando você consumia um curso desenvolvido em Captivate usando a variável `code cpQuizInfoStudentName`, o nome do aluno não aparecia conforme esperado. Esse problema foi corrigido.

+++

+++Atualização 25

Data de lançamento: 17 de novembro de 2016.

### Aprimoramentos {#Enhancements-5}

**Catálogos compartilhados**

O recurso Catálogo compartilhado permite que os administradores em todas as contas compartilhem ou adquiram Catálogos com objetos de aprendizado. Como extensão desse recurso de catálogo compartilhado, damos suporte à propagação das atualizações para os objetos de aprendizado, como Medalhas, Habilidades, Módulos, Cursos, Programas de aprendizado, Certificações e Ajudas de tarefa.

Para obter mais informações sobre este recurso, consulte a [Ajuda sobre catálogos compartilhados](../administrators/feature-summary/catalogs.md#propagation)

**Feedback N1 e N3**

* A caixa de diálogo do feedback N1 aparece assim que um aluno concluir a realização do curso. Além disso, o aluno recebe uma notificação sobre a conclusão do feedback N1.
* Uma opção para adicionar perguntas descritivas foi fornecida no recurso de feedback N1 e N3. Os administradores podem adicionar essas perguntas descritivas aos alunos. Essa condição está também no conjunto padrão de perguntas fornecidas pelo Learning Manager. Você pode adicionar duas perguntas descritivas do feedback N1 e uma pergunta descritiva do feedback N3.\
  Para obter mais informações sobre esse recurso, consulte Ajuda sobre as [Perguntas descritivas do feedback N1 e N3](../administrators/feature-summary/courses.md#descriptive)

**Exportar usuários**

* Com base na solicitação de alguns grandes usuários corporativos, foi fornecida uma nova opção de download da lista de todos os usuários da conta do Learning Manager. No logon do administrador, clique em **[!UICONTROL Usuários]** no painel esquerdo e clique em **[!UICONTROL Exportar dados do usuário]** para baixar a lista de usuários como uma planilha do Excel.

### Problemas corrigidos {#Issuesfixed-1}

**Inscrições no curso**

* Em alguns casos, quando um administrador tentava visualizar as inscrições do curso usando a guia dos alunos, alguns dos nomes dos alunos inscritos não eram exibidos. Esse problema foi corrigido.

**Adicionar cursos**

* Ao adicionar uma habilidade ao curso, se o autor adicionava uma habilidade que tivesse um espaço em branco no final do nome, ocorria um erro e o curso não era salvo. Esse problema foi corrigido.

**Realizar cursos**

* Em um curso solicitado, alguns alunos não conseguiam passar de um módulo para outro durante a realização do curso porque os módulos não eram marcados como concluídos. Esse problema foi corrigido.
* Em um curso solicitado, os alunos não conseguiam navegar entre os módulos dentro do sumário durante os modos normais e de revisão. Esse problema foi corrigido.

**Fluidic Player**

* Em alguns casos, quando um usuário carregava um conteúdo do módulo com quadros/slides ocultos, o sumário no painel esquerdo exibia os quadros/slides ocultos. Esse problema foi corrigido.

**Relatórios**

* O tempo necessário para carregar relatórios é maior na última atualização do Learning Manager. Esse problema foi corrigido.

+++

+++Atualização 24

Data de lançamento: 12 de outubro de 2016.

### Aprimoramentos {#Enhancements-6}

**Relatórios do curso**

* Nas contas do Learning Manager habilitadas para o identificador exclusivo universal (UUID), o UUID é exibido no relatório de inscrição do curso, nas transcrições do aluno e nos relatórios de pontuação do questionário.

### Problemas corrigidos {#Issuesfixed-2}

**Ajudas de tarefa**

* Em alguns casos, quando um aluno tentava navegar da guia Aprendizado>Ajudas de tarefa para Aprendizado>Cursos de aprendizado, os cursos não eram carregados conforme o esperado na guia Aprendizado>Cursos. Esse problema foi corrigido.

**Adicionar usuários**

* Em alguns casos, quando um único usuário era adicionado ao aplicativo Learning Manager, o usuário não recebia a notificação por e-mail. Esse problema foi corrigido.
* Os administradores não conseguiam fazer download do arquivo CSV se o processo de carregamento do CSV falhasse. Esse problema foi corrigido. Os administradores podem fazer download do CSV mais recente mesmo se o processo de carregamento do CSV falhar.
* Se um CSV fosse importado depois da modificação das informações do usuário que se registrou com letras maiúsculas e minúsculas misturadas, os detalhes do usuário inscrito não eram exibidos na interface do usuário do administrador. Esse problema foi corrigido.

**Relatórios do curso**

* Em alguns casos, as pontuações do questionário dos cursos não eram exibidas mesmo se as pontuações fossem exibidas nas transcrições do aluno. Esse problema foi corrigido.

**Relatórios de inscrição**

* Em alguns casos, os relatórios em Excel de inscrição do aluno não eram transferidos para os objetos de aprendizado. Esse problema ocorria sempre que caracteres especiais ou não ASCII eram utilizados no nome dos objetos de aprendizado. Esse problema foi corrigido.

**Logon do usuário**

* Ao configurar uma senha durante o registro ou durante a restauração, a mensagem de erro não era exibida mesmo se a senha inserida não estivesse de acordo com a política de senha. Esse problema foi corrigido.

**Eficácia do curso**

* Na função do aluno, a eficácia do curso era exibida como uma das opções de filtro **Classificar por** mesmo quando um administrador desativava a eficácia do curso dos alunos. Esse problema foi corrigido.

**Certificações**

* Quando um administrador removia alunos de uma certificação periódica, ocorria um erro e o aplicativo Learning Manager travava. Esse problema foi corrigido.

**Relatórios**

* Quando um administrador tenta gerar um relatório de certificação com **Data da caixa** como uma opção, os usuários inativos não são exibidos no relatório. Esse problema foi corrigido.
* Quando um administrador clicava no link Relatórios do curso na guia Relatórios>Meus relatórios, era exibida uma caixa de diálogo pop-up sem o botão Fechar. Esse problema foi corrigido.

**Fluidic Player**

* Ao visualizar cursos como administrador ou autor, quando um usuário escolhe o modo de Tela cheia no Fluidic Player, a tela aparece em branco. Esse problema foi corrigido.

**Suporte multilíngue**

* Eram exibidos caracteres de ponto de interrogação no lugar dos caracteres chineses em resposta às chamadas de API pelos usuários. Esse problema foi corrigido.

**Camada da API**

* Um erro costumava ocorrer sempre que um usuário tentava obter a ID de catálogo padrão usando a API get/catalog/catalog Id. Uma id de catálogo padrão pode ser semelhante a &#39;970_default&#39;. Esse problema foi corrigido.

**Interface do usuário**

* Alguns pequenos erros de digitação foram corrigidos na interface de usuário do aplicativo Learning Manager na função do aluno.

+++

+++Atualização 23

Data de lançamento: 19 de setembro de 2016.

### Problemas corrigidos {#Issuesfixed-3}

**Transcrições do aluno**

* Em alguns casos, se houvesse mais de vinte alunos inativos/excluídos em uma conta, os alunos inativos acima de vinte não eram exibidos na lista suspensa de pesquisa da caixa de diálogo de transcrição do aluno. Esse problema foi corrigido.
* Se uma conta de usuário externo estivesse vencida, os alunos não eram listados na transcrição gerada do aluno. Esse problema foi corrigido.

**Catálogos**

* Alguns dos clientes tinham problema com a exibição dos grupos de usuários em um catálogo. Mesmo se houvesse mais de vinte grupos de usuários em um catálogo, apenas 20 grupos de usuários eram exibidos. Nós corrigimos o problema exibindo 200 grupos de usuários em uma página.

+++

+++Atualização 22

Data de lançamento: 13 de setembro de 2016.

Nessa versão da atualização, corrigimos alguns dos problemas de backend da engenharia de produto para aprimorar a experiência do cliente.

### Problemas corrigidos {#Issuesfixed-4}

* Havia um problema com exportação dos dados do módulo nas transcrições do aluno resultando em dados de exportação inapropriados. Esse problema foi corrigido.
* Se um usuário usasse uma extensão de id do e-mail com mais de quatro caracteres, ela não era aceita. Por exemplo, se uma ID de email for <abcd@company.world>, ela não terá suporte, pois o universo da extensão tem mais de quatro caracteres. Corrigimos isso para oferecer suporte a extensões com mais de quatro caracteres.

+++

+++Atualização 21

Data de lançamento: 01 de setembro de 2016.

### Aprimoramentos {#Enhancements-7}

**Eficácia do curso**

Agora, os administradores podem personalizar o recurso de eficácia do curso ou do programa de aprendizado para ocultar a pontuação da eficácia da exibição dos alunos.

**Adicionar usuários externos**

O Learning Manager aumentou o limite máximo de registros externos a 5 dígitos.

**Relatórios**

Todos os relatórios e listas de alunos baixados de todos os objetos de aprendizado exibem usuários excluídos agora com delimitação clara dos usuários excluídos.

### Problemas corrigidos {#Issuesfixed-5}

**Ciclo de vida do curso**

Em alguns casos, quando um autor editava um curso compartilhado para atualizar informações alteradas do módulo, uma mensagem de aviso era exibida dizendo que o usuário não podia editar porque as alterações anteriores estavam sendo processadas. Esse problema foi corrigido.

**Suporte multilíngue**

Em alguns recursos da interface do usuário do Learning Manager, as mensagens não eram traduzidas e não eram exibidas ao usuário em frases no idioma apropriado. Esse problema foi corrigido.

**Adicionar usuários**

* Quando um usuário excluído era novamente adicionado como um único usuário, o usuário não era adicionado ao grupo de usuários ‘Todos os usuários’ por padrão. Esse problema foi corrigido.
* Um número limitado de perfis era exibido nas caixas de diálogo de alteração de perfil das inscrições externas e das autoinscrições. A paginação está agora implementada.

**Ajudas de tarefa**

Sempre que um aluno acessava a guia Ajudas de tarefa na conta do aluno, a mensagem de erro ‘Essa ajuda de tarefa não existe mais em sua lista&#39; era exibida antes de carregar o conteúdo. Esse problema foi corrigido.

**Catálogos**

Durante a criação do catálogo, ao adicionar cursos como conteúdo ao catálogo, o filtro Classificar por não funcionava conforme o esperado. Esse problema foi corrigido.

**Configurações**

Nas configurações da conta, quando um administrador usava um subdomínio que já era usado por outra conta, não era exibida uma mensagem de erro para o administrador. Esse problema foi corrigido.

**Camada da API**

* Quando a opção incluir gerente era usada ao pesquisar usuários, a hierarquia completa de gerentes era pesquisada em vez do gerente imediato do usuário. Esse problema foi corrigido.
* Quando um usuário com permissão de autorização do escopo do aluno tentava adicionar usuários, uma mensagem de erro genérica era exibida. Esse problema foi corrigido e agora uma mensagem de acesso não autorizado é exibida para o aluno.
* Quando um usuário tentava excluir o último usuário existente de um grupo de usuários, uma mensagem de erro 204 era exibida para o usuário. Esse problema foi corrigido exibindo uma mensagem de erro relevante para o usuário indicando que o grupo deve ter pelo menos um usuário.
* O espaço, se houvesse no início do nome, era cortado ao exibir o nome do usuário na API GET/users. Agora esse problema foi corrigido.
* Os cursos de rascunho também eram retornados em resposta quando o administrador tentava obter todos os cursos.Estes cursos preliminares são supostamente privados para o autor. Esse problema foi corrigido e os cursos de rascunho agora não são devolvidos.

**Integração do Adobe Connect**

* Em algumas instâncias das sessões de sala de aula virtual com base no Adobe Connect, a presença não estava sendo marcada automaticamente após a sessão. Esse problema ocorria somente quando uma id de logon era usada pelo professor para fazer logon em vez da id de e-mail. Agora esse problema foi corrigido.
* Em alguns casos, o nome do professor era exibido várias vezes na lista suspensa Professor durante a criação do módulo da sala de aula virtual com base no Adobe Connect. Esse problema foi corrigido.

+++

+++Atualização 20

Data de lançamento: 22 de agosto de 2016.

### Aprimoramentos {#Enhancements-8}

**Camada da API**

Como parte da atualização, adicionamos as seguintes novas APIs para atender a alguns de nossos requisitos do cliente:

1. POST Users
1. DELETE Users
1. GET userGroups
1. GET userGroups /{id}
1. DELETE userGroups /{id}/Users
1. POST userGroups /{id}/Users
1. GET /users/userId/userGroups

Também aprimoramos o modelo de usuários existente com as seguintes adições:

1. O modelo do gerente é adicionado como relação ao modelo do usuário
1. O userGroupId é adicionado como um novo parâmetro ao GetUsers

**Transcrição do aluno**

Quando um usuário gerava a transcrição para um aluno, a caixa de diálogo pop-up era exibida por pouco tempo e desaparecia sem solicitar nenhuma ação do usuário. Melhoramos a experiência do usuário fornecendo uma pop-up que pausa e solicita que o usuário clique em OK.

**Integração do Adobe Connect**

A ID de logon é fornecida como um campo opcional novo nas configurações de integração do Adobe Connect para usuários que não usam sua id de e-mail para fazer logon.

### Problemas corrigidos {#Issuesfixed-6}

**Relatórios do curso**

* Quando um módulo do curso continha perguntas abertas ou somente perguntas de pesquisa, um relatório vazio da pontuação do questionário era exibido ao ser exportado. Esse problema foi corrigido.
* Em alguns casos, o relatório de pontuação do questionário não era baixado quando o usuário usava o link de pontuação do questionário da exportação. Esse problema foi corrigido.

**Criar cursos**

A página Configurações do curso na função Autor não era exibida quando uma habilidade associada a esse curso era retirada pelo administrador. Esse problema foi corrigido.

**Recrutador inteligente**

O campo de pesquisa não oferecia suporte a caracteres especiais como entrada e, consequentemente, os resultados da pesquisa não eram exibidos. Esse problema foi corrigido.

+++

+++Atualização 19

Data de lançamento: 11 de agosto de 2016.

### Aprimoramentos {#Enhancements-9}

**Recrutador inteligente**

O desempenho do mecanismo de pesquisa foi aprimorado para proporcionar resultados de pesquisa mais precisos aos usuários.

**Integração do Adobe Connect**

O processo de verificação/autenticação da solicitação de integração foi melhorado no aplicativo Learning Manager.

### Problemas corrigidos {#Issuesfixed-7}

**Adicionar usuários**

* Quando havia um grande número de usuários do Learning Manager, ocorria um atraso na página de carregamento dos usuários e dos grupos de usuários. Esse problema foi corrigido.
* Depois que o administrador finalizava o carregamento do arquivo CSV com novos usuários, a lista de usuários na página não era atualizada com os novos usuários até que a página fosse atualizada. Esse problema foi corrigido.
* Às vezes, após a importação de usuários que usam CSV, o valor da id do usuário na página era substituído pela id de e-mail. Esse problema foi corrigido.

**Criar grupos de usuários**

Em alguns casos, a contagem do usuário não era exibida na página de grupos de usuários padrão do Learning Manager. Esse problema foi corrigido.

**Transcrição do aluno**

Os valores de atributo dos campos ativos eram exibidos incorretamente nas transcrições do aluno em Certificações. Esse problema foi corrigido.

**Compartilhamento entre várias contas**

Em uma situação na qual o administrador de conta compartilhava o catálogo do curso com o destinatário e atualizava mais tarde os módulos de avaliação ou de trabalho prévio, o conteúdo dos módulos de avaliação e de trabalho prévio era reproduzido no módulo de conteúdo do destinatário. Esse problema foi corrigido.

**Temas e marcas**

Quando um administrador alterava um tema no aplicativo usando o widget de visualização ao vivo e alternava sua função, o widget de visualização ao vivo não funcionava conforme o esperado em uma nova função. Esse problema foi corrigido.

**Suporte multilíngue**

Quando um administrador alterava o idioma do aplicativo para chinês simplificado ou espanhol, parte do conteúdo do menu no painel esquerdo, as instruções on-line e as mensagens pop-up eram exibidas em palavras ou frases sem significado. Esse problema foi corrigido.

**Fluidic Player**

* Quando um autor criava um curso com o conteúdo AICC ou Tin Can e tentava visualizá-lo, o conteúdo não era reproduzido. Esse problema foi corrigido.
* A visualização do módulo não funcionava quando o autor criava ou editava um curso. Esse problema foi corrigido.

**Catálogos**

Quando um aluno tentava acessar o URL dos programas de aprendizado/catálogos diretamente no navegador, ele era redirecionado para os cursos. Esse problema foi corrigido.

**Integração ao Salesforce**

* Depois de definir uma conexão FTP ou Salesforce, na página Atributos do mapa, as setas suspensas dos campos não eram exibidas nos navegadores IE, Edge e Safari. Além disso, algumas das mensagens pop-up não eram exibidas nos fluxos de trabalho. Esse problema foi corrigido.
* Em alguns casos, quando um administrador tentava fazer a sincronização dos dados do .csv importados no conector FTP, a sincronização falhava com entradas replicadas. Esse problema foi corrigido.

**Camada da API**

* Quando um administrador autorizava o aluno externo usando a autenticação OAuth, às vezes, os alunos externos não podiam fazer logon no aplicativo. Esse problema foi corrigido.
* Às vezes, quando havia uma chamada de API das Ajudas de tarefa, o erro de acesso não autorizado era exibido. Esse problema foi corrigido.

**Configurações**

Na página das fontes de dados, quando um horário agendado automático era definido e salvo, às vezes, ele era revertido para o estado antigo. Esse problema foi corrigido.

**Relatórios de grupo de usuários**

Os valores do grupo de usuários no filtro não eram preenchidos quando o tipo de relatório era escolhido como personalizado. Esse problema foi corrigido.

**Integração do Adobe Connect**

Era exibido um título de cabeçalho incorreto da integração do Adobe Connect depois de concluir a conexão com êxito. O texto do cabeçalho da página foi corrigido.

**Relatórios**

Às vezes, mesmo se a opção “mostrar dados de valores atuais” estivesse selecionada, os dados mais recentes não eram mostrados nos relatórios. Esse problema foi corrigido.

+++

+++Atualização 18

Data de lançamento: 31 de julho de 2016.

## Novos recursos e melhorias {#newfeaturesandenhancements}

Para obter uma lista dos novos recursos e aprimoramentos da versão de julho do Learning Manager, consulte [Novidades](../whats-new.md).

Alguns dos recursos de aprimoramento estão listados abaixo para sua referência.

**Transcrição do aluno**

O Learning Manager fornece um recurso para gerar transcrições para os alunos do Learning Manager da sua organização. Para obter mais informações, consulte o [conteúdo de ajuda do recurso Transcrições do aluno](/help/migrated/administrators/feature-summary/reports/learner-transcripts.md).

**Exportar medalha como PDF**

O Learning Manager permite que você exporte suas medalhas como arquivos PDF. Para obter mais informações, consulte o conteúdo do recurso [Medalhas](../administrators/feature-summary/badges.md).

**Pontuação no questionário dos módulos**

Você pode adicionar a pontuação do questionário nos módulos de sala de aula, sala de aula virtual e atividade.

**Adicionar usuários**

* Você pode mover alunos de um grupo de inscrição automática para outro grupo.
* Você pode mover usuários de um grupo externo para outro grupo externo.
* Você pode transformar um usuário do grupo externo em um Gerente do mesmo grupo externo.
* Depois de adicionar um grupo de usuários externo ao Learning Manager, você também pode pausar o processo de registro de usuários externos. A qualquer momento, você pode revogar o bloqueio (pausa) selecionando a opção Continuar.
* Agora, você pode editar o nome e a id de e-mail dos alunos.

**Autoinscrição**

Os alunos também podem cancelar suas inscrições em objetos de aprendizado como curso, programa de aprendizado ou certificação. No entanto, o aluno não poderá cancelar sua inscrição em um objeto de aprendizado depois de concluí-lo.

**Realização dos objetos de aprendizado**

Agora, os administradores podem marcar como concluída uma atividade de aprendizado dos alunos.

**Relatórios**

* Você pode assinar relatórios de cursos, programas de aprendizado ou certificados. Você também pode assinar relatórios de curso individuais para obter dados como o status da pontuação do questionário e do aluno. As assinaturas serão enviadas à sua id de e-mail conforme registrada na conta do Learning Manager. Você também pode alterar esta id de e-mail.
* Quando você exporta o relatório de inscrição de certificação, uma nova coluna denominada **Data de vencimento** também é exportada. Os dados dessa coluna permitem que os administradores saibam quais alunos ultrapassaram o prazo de realização do objeto de aprendizado.

**Modelos de e-mail**

Agora, você pode editar o cabeçalho dos modelos de e-mail.

+++

+++Atualização 17

Data de lançamento: 15 de junho de 2016.

### Problemas corrigidos {#Issuesfixed-8}

**Adicionar usuários**

Quando havia um grande número de usuários do Learning Manager, ocorria um atraso na página de carregamento dos usuários e dos grupos de usuários. Esse problema foi corrigido.

**Criar grupos de usuários**

Em alguns casos, a contagem do usuário não era exibida na página de grupos de usuários padrão do Learning Manager. Esse problema foi corrigido.

+++

+++Atualização 16

Data de lançamento: 10 de junho de 2016.

## Problema corrigido {#Issuefixed-1}

Alguns clientes tiveram problemas ao usar o recurso de logon único no Learning Manager. Esse problema foi corrigido ao fazer referência à entityId do Learning Manager para uma URL (<https://learningmanager.adobe.com>) em vez de uma palavra-chave. O Learning Manager está em conformidade com a especificação SAML 2.0.

+++

+++Atualização 15

Data de lançamento: 25 de maio de 2016

### Aprimoramentos {#Enhancements-10}

**Programas de aprendizado/certificações**

* Na lista de inscrição dos alunos nos programas de aprendizado e certificações, é exibido o nome completo (primeiro e último nomes). Anteriormente, somente o primeiro nome dos alunos era exibido.
* As habilidades com os níveis de créditos mais elevados são tomadas da lista de cursos nos programas de aprendizado/certificações e exibidas nos cartões como habilidades do programa de aprendizado/certificação. Se houver vários cursos com o mesmo valor de créditos, eles serão selecionados em ordem alfabética. Anteriormente, os nomes de habilidade dos programas de aprendizado/certificação eram retirados aleatoriamente de uma lista de cursos.

**Importar CSV**

No recurso de carregamento automático de CSV usando o FTP, os administradores recebem notificações por e-mail se houver alguma falha no carregamento do CSV.

**Adicionar parceiros externos**

Quando os alunos externos visitam a página de registro usando um URL de perfil externo, o nome do perfil externo é exibido na página de registro para uma melhor identificação.

### Problemas corrigidos {#Issuesfixed-9}

**Visualizar e publicar cursos**

* Na função de autor, ao visualizar um curso que foi carregado do Captivate como um conteúdo SCORM+SWF com a variável `code $$cpQuizInfoStudentName$$`, um valor nulo era exibido para a variável. Esse problema foi corrigido.
* Quando um curso do Presenter com um título que continha apóstrofo (&#39;) é publicado e exibido no Learning Manager, pontos de interrogação (???) usado para aparecer no sumário. Esse problema foi corrigido.

**Certificações**

* Se uma certificação está associada a um catálogo e quando a certificação se repete, ela aparece em todos os catálogos associados. Anteriormente, havia algumas poucas ocorrências nas quais os usuários não podiam ver as certificação periódicas em seus catálogos.
* Ao criar certificações, se um administrador inserir o valor de **dias para concluir**, que é maior ou igual ao período de validade da certificação, uma mensagem de aviso será exibida. Anteriormente, a mensagem de aviso não era mostrada para os administradores.
* A **vigência** da certificação é exibida aos usuários em meses. Anteriormente, o valor base estava era exibido em anos.

**Definir programas de aprendizado**

O prazo não aparece nas instâncias do programa de aprendizado padrão. Anteriormente, era exibido um prazo predefinido, o que podia não ser relevante para os usuários.

**Criar cursos usando módulos**

* Quando um autor atualizava um módulo de um curso misto, a página de participação não era exibida na função de administrador. Esse problema foi corrigido.
* Quando o nome de uma instância do curso continha dois pontos (:), a ação de exportação da lista de alunos falhava. Esse problema foi corrigido.

+++

+++Atualização 14

Data de lançamento: 04 de maio de 2016

### Aprimoramentos {#Enhancements-11}

**Catálogos**

Quando um aluno acessa o catálogo, o foco padrão se alterna entre as guias com base na disponibilidade dos objetos de aprendizado, na seguinte ordem: 1. Cursos 2. Programas 3. Certificações e 4. Ajudas de tarefa. Por exemplo, se os cursos não estão disponíveis na guia Cursos de tal aluno, o foco alterna para o próximo objeto de aprendizado que é Programas se houver programas de aprendizado.

**Configurações da conta**

Uma opção de feedback é fornecida na caixa de diálogo de confirmação de desativação da conta quando um administrador opta por desativar uma conta.

### Problemas corrigidos {#Issuesfixed-10}

**Exportar relatórios**

* A exportação da lista dos alunos costumava falhar quando um grande conjunto de usuários estava inscrito em um programa de aprendizado. Esse problema foi corrigido.
* Quando um curso tinha duas instâncias com o mesmo nome e o nome da instância era longo, não eram criadas duas planilhas no arquivo Excel exportado. Esse problema foi corrigido.

**Inscrição em massa**

Quando um grande número de usuários estavam inscritos nos objetos de aprendizado, como programas de aprendizado, cursos, certificações, ajudas de tarefa e planos da aprendizado, a inscrição falhava. Esse problema foi corrigido.

+++

+++Atualização 13

Data de lançamento: 20 de abril de 2016

### Problemas corrigidos {#Issuesfixed-11}

**Criar cursos usando módulos**

Quando o conteúdo de um módulo com nome de arquivo longo era carregado, havia problemas com aparência dos botões. Além disso, as opções de carregamento e exclusão do módulo não funcionava conforme esperado. Esse problema foi corrigido.

**Importar CSV**

Conforme a solicitação dos clientes dos EUA, o tempo de carregamento automático de FTP CSV foi alterado da meia-noite do horário GTM para a meia-noite do horário PST.

**Exportar relatórios**

A exportação de dados de inscrição costumava falhar se um dos alunos inscritos era excluído após realizar o curso. Esse problema foi corrigido.

**Modelos de e-mail**

* A palavra **parceiros,** que era usada para representar os grupos externos,**&#x200B;** foi **&#x200B;**&#x200B;removida do título e do corpo dos modelos de e-mail. Os grupos externos não são chamados necessariamente de parceiros.\
  **Observação:** este modelo atualizado não será exibido se o modelo padrão já estiver modificado. Para exibir o modelo atualizado, clique em **Reverter para Original** na caixa de diálogo **Visualização do Modelo**.

* O URL não será clicável no e-mail recebido pelos administradores sempre que os modelos de e-mail de **Perfil criado (autoinscrição)** e **Perfil criado (externo/parceiros)** estiverem editados. Esse problema foi corrigido.

+++

+++Atualização 12

Data de lançamento: 07 de abril de 2016

### Aprimoramentos {#Enhancements-12}

**Ajudas de tarefa**

Criar ajudas de tarefa usando um URL. Você pode mencionar apenas um nome de URL no fluxo de trabalho da ajuda de tarefa e criar ajudas de tarefa se quiser usar qualquer conteúdo existente on-line como uma ajuda de tarefa.

**Adicionar alunos**

É permitida a edição de dados de um único usuário, como nome, e-mail, perfil e nome do gerente. Todos os grupos de usuários correspondentes são atualizados com os dados de usuário mais recentes.

**Exportar relatórios**

O nome do gerente, o nome do objeto de aprendizado e as colunas de valores não exclusivos definidas pelo usuário do CSV são adicionados à lista de alunos exportados dos objetos de aprendizado. Anteriormente, somente os dados básicos dos alunos, como nome, data, e-mail e status, eram exibidos.

**Adicionar parceiros externos**

O aplicativo Learning Manager não permite que os alunos externos entrem no aplicativo após a conta ter expirado. Os parceiros externos podem exibir o status da sua conta no aplicativo.

**Certificações**

Você pode renovar as certificações em termos de meses indicando o valor no campo **Vigência**. Anteriormente, a renovação da certificação era permitida somente em anos.

### Problemas corrigidos {#Issuesfixed-12}

**Comunicados**

No logon do administrador, a paginação não funcionava na página Comunicados. Esse problema foi corrigido.

**Planos e programas de aprendizado**

* Quando um aluno tentava pular o módulo de um curso ordenado em um programa de aprendizado, não era exibida nenhuma mensagem de erro. Esse problema já foi corrigido. Uma mensagem de erro **Não é possível ignorar módulos** aparece.
* Os cursos não eram adicionados aos programas de aprendizado quando a paginação era usada na lista de cursos. Esse problema foi corrigido.
* A guia **Retirado** foi exibida duas vezes em Programas de aprendizado > instâncias. Esse problema foi corrigido.

**Ajudas de tarefa**

* Quando um aluno removia a ajuda de tarefa da guia **Aprendizado**, a classificação por **Nome** não funcionava conforme o esperado até que a página fosse atualizada. Esse problema foi corrigido.

* Se uma ajuda de tarefa fizesse parte de vários cursos, os cursos não eram exibidos na lista de ajudas de tarefa. Esse problema foi corrigido.
* Se um aluno aumentava ou diminuía o zoom no navegador, a paginação da lista de ajudas de tarefa não funcionava conforme o esperado. Esse problema foi corrigido.

**Realização do curso**

* Se um aluno aumentava ou diminuía o zoom no navegador, a paginação dos cursos não funcionava conforme o esperado. Esse problema foi corrigido.

**Criar habilidades**

No logon dos alunos, a dica de ferramenta de nome de habilidade no **Mapa de habilidades** não estava exibindo o nome completo. Esse problema foi corrigido.

**Adicionar parceiros externos**

* Uma mensagem de texto foi incluída na página de registro de usuários externos como **Os usuários devem primeiro se registrar e criar uma senha do nome de usuário para logons subsequentes**.

**Notificações do usuário**

* Quando um aluno externo clica no link **Abrir notas** na notificação por email sobre o curso novamente visitado, o reprodutor abre, mas o painel de notas não estava funcionando. Esse problema foi corrigido.
* Quando um aluno externo tentava abrir os módulos de avaliação e trabalho prévio usando o link **Abrir notas** na notificação de Rever curso enviada por e-mail, o conteúdo das notas não estava visível. Esse problema foi corrigido.

**Criar cursos usando módulos**

Quando um administrador tentava inscrever alunos em um curso misto que continha um módulo expirado de sala de classe, a caixa de diálogo de inscrição não abria. Esse problema foi corrigido.

**Exportar relatórios**

Se um texto de pergunta contiver mais de 255 caracteres e estiver habilitado para o formato SCORM 1.2, o relatório do quiz dessas perguntas não funcionará. Esse problema foi corrigido.

+++

+++Atualização 11

Data de lançamento: 15 de março de 2016

### Problemas corrigidos {#Issuesfixed-13}

**Criar cursos com módulos**

* No logon do administrador, ao tentar criar uma nova instância para cursos da guia **Retirado** ocorria um erro. Esse problema foi corrigido.
* No logon de administrador do conteúdo localizado, durante a inscrição de alunos em uma instância do curso, os layouts das ações e da tela de inscrição ficavam distorcidos. Esse problema foi corrigido.
* Quando um autor estava criando módulos de sala de aula ou de sala de aula virtual, o mês padrão do calendário era exibido como janeiro de 2015. Esse problema foi corrigido para refletir a data atual por padrão.
* Quando um nome da instância de um curso continha barra inclinada ou barra invertida, a ação de exportação da lista dos alunos falhava. Esse problema foi corrigido.

**Comunicados**

Quando um aluno passava o mouse sobre um comunicado em vídeo, o cursor não se alterava para a forma de mão com o indicador esticado conforme o esperado. Esse problema foi corrigido.

**Notificações do usuário**

Quando um aluno externo clica no link **Abrir Notas** na notificação por e-mail de nova visita ao curso, ele não funcionava. Esse problema já foi corrigido. Este link abre o reprodutor com notas, mesmo quando o usuário não estiver conectado no Learning Manager.

**Suporte aos idiomas francês e alemão**

Os URLs da ajuda no recurso de carregamento do CSV passavam para o conteúdo da ajuda em inglês. Esse problema foi corrigido.

**Visualizar e publicar cursos**

No logon do autor, ao visualizar o conteúdo da TinCan API do Presenter 10 e 11 (SWF/HTML), o conteúdo não funcionava. Esse problema foi corrigido.

**E-mails personalizáveis**

Os nomes de título em modelos de e-mail não eram apropriados. O conteúdo foi atualizado nesses títulos do modelo para torná-los legíveis.

**Ajudas de tarefa**

No navegador Internet Explorer 11, o nome e o ícone da ajuda de tarefa eram exibidos distorcidos na visualização do autor e do administrador. Esse problema foi corrigido.

+++

+++Atualização 10

Data de lançamento: 28 de fevereiro de 2016.

## Novos recursos {#Newfeatures-2}

### Ajudas de tarefa

As ajudas de tarefa correspondem a um repositório de conteúdo de treinamento acessível aos alunos sem nenhum tipo de inscrição nem critérios de conclusão. Os alunos podem consultar essas ajudas de tarefa para obter assistência na execução de qualquer atividade ou tarefa em uma empresa. O administrador pode controlar o número de downloads por ajuda de tarefa.

Para obter mais informações sobre este recurso, consulte a [Ajuda de ajudas de tarefa](../learners/feature-summary/job-aids.md).

### Comunicados

Um comunicado é uma mensagem multimídia (texto, imagem ou vídeo) que um administrador pode elaborar e transmitir para um conjunto definido de usuários. Use os comunicados para motivar alunos a realizarem treinamentos e, assim, criar para uma cultura de aprendizado.

Para obter mais informações sobre este recurso, consulte a [Ajuda de comunicados](../learners/feature-summary/announcements.md).

### Suporte à Tin Can API

O Adobe Learning Manager oferece suporte à especificação Tin Can API (também conhecida como Experience API ou xAPI). Você pode carregar e controlar o conteúdo compatível com a Tin Can API assim como controlar o conteúdo do SCORM e AICC.

Para obter mais informações, entre em contato com a equipe de suporte da Adobe.

### Sequência do curso

Você pode criar um caminho de aprendizagem atribuindo automaticamente um curso de seguimento ou qualquer atividade de aprendizagem.

Os eventos dos planos de aprendizado foram atualizados. Foram adicionados um par de novos eventos. Consulte [Planos de aprendizado](../learners/feature-summary/learning-programs.md) para obter mais informações.

### Lembrete de notas

Se tomar notas durante um curso, o Learning Manager envia um lembrete após 15 dias com uma notificação para você revisar as notas.

### Gamificação do nível de grupo

Os administradores podem definir o escopo da gamificação alterando as configurações do escopo. É possível ativar de forma seletiva a gamificação entre usuários, grupos ou locais de perfil similar. Consulte o recurso [Gamificação](../learners/feature-summary/gamification.md) para obter mais informações.

### Suporte aos idiomas francês e alemão

O aplicativo Learning Manager está disponível em francês e alemão. Você pode personalizar o idioma do feedback, das fases do curso e da comunicação.

### Aprimoramentos {#Enhancements-13}

Há aprimoramentos significativos nos recursos existentes do Learning Manager. Alguns dos aprimoramentos predominantes são os seguintes:

### Importar CSV

Se você excluir usuários, não poderá adicionar os mesmos usuários de volta ao aplicativo usando a adição do único usuário. No entanto, você pode adicionar o usuário excluído novamente usando o processo de carregamento de CSV. Há alterações significativas na restrição dos campos obrigatórios no recurso de carregamento de CSV. Consulte [Perguntas frequentes sobre CSV](/help/migrated/administrators/feature-summary/add-users-user-groups.md#bulk-upload-internal-users) para obter mais informações.

### Exibição da lista de cursos

Por padrão, você pode ver os cursos como cartões. Uma exibição em lista foi introduzida nesta versão. Você pode clicar no ícone da barra tripla ao lado do campo de pesquisa para alterar a exibição.

### Excluir cursos

Agora você pode excluir cursos nas fases de rascunho e retirado. Consulte o recurso [Cursos](../administrators/feature-summary/courses.md) para mais informações. Se um objeto de aprendizado for excluído, todos os seus dados de relatório também serão excluídos. Se um curso é excluído e ele fizer parte de qualquer outro objeto de aprendizado, uma mensagem apropriada é exibida ao usuário.

**Planos e programas de aprendizado**

Você pode impor a ordem em que os alunos podem realizar os cursos dentro dos programas de aprendizado. Você pode excluir programas de aprendizado nas fases de rascunho e retirado. Se um objeto de aprendizado for excluído, todos os seus dados de relatório também serão excluídos.

**Certificações**

Você pode excluir certificações nas fases de rascunho e retirado. Se um objeto de aprendizado for excluído, todos os seus dados de relatório também serão excluídos.

**Classificação da eficácia do curso**

No logon do administrador, você pode exportar dados do feedback N1 e N3 de qualquer curso.

**Criar cursos com módulos**

Você pode impor que os alunos façam cursos de pré-requisito antes de realizarem os cursos.

**Notificações do usuário**

Os alunos obtêm notificações sempre que se inscreverem em um programa de aprendizado.

**Módulos de sala de aula (ILT)**

É possível criar cursos em salas de aula em uma data anterior. Esse recurso permite que os administradores da empresa alimentem as informações de cursos em salas de aula mais antigos no Learning Manager e gerem relatórios.

**Exportar relatórios**

Os relatórios dos alunos foram aprimorados. É possível visualizar nome, e-mail, status do objeto de aprendizado, critérios de inscrição, data de inscrição, data de conclusão e data de início no relatório.

**Adicionar parceiros externos**

Depois de ter inscrito os alunos externos na conta do Learning Manager, você também pode reduzir número de alunos, se necessário. No entanto, não é possível reduzir o número de alunos além do número de vagas usadas. Como solução, você pode excluir os alunos inscritos primeiro e, depois, fazer novamente as inscrições com o número necessário de vagas.

### Problemas corrigidos {#Issuesfixed-14}

**Presença dos alunos**

Folha de presença na exibição do administrador exibe o nome completo do funcionário se estiver disponível. Anteriormente, somente o primeiro nome dos alunos era exibido.

**Planos e programas de aprendizado**

Todos os cursos dos programas de aprendizado são exibidos na ordem esperada. Anteriormente, havia problemas na ordenação dos cursos nos programas de aprendizado. Esse problema foi corrigido.

**Adicionar alunos**

Se um usuário já registrado tenta se registrar novamente usando o processo de autorregistro, uma mensagem apropriada é exibida. O formato e o conteúdo da mensagem foram corrigidos.

**Relatórios**

Para que o conteúdo identifique o tempo gasto pelo usuário no consumo de conteúdo, é possível identificá-lo usando uma variável, `code cmi.core.session_time`. A variável não estava definida anteriormente. Esse problema foi corrigido.

**Criar cursos com módulos**

Sempre que um módulo de curso existente é sobrescrito por outro módulo, uma nova versão dele é gerada. Se o questionário deste novo módulo fosse exportado, ocorria uma exceção e o relatório do questionário não era gerado. Esse problema já foi corrigido.

**Modelos de e-mail**

Os erros ortográficos nos modelos de e-mail foram corrigidos.

+++

+++Atualização 9

Data de lançamento: 09 de fevereiro de 2016.

## Comportamento atualizado da ação Fazer logoff {#signoutbehaviorupdated}

Quando os usuários clicam em **[!UICONTROL Fazer logoff]** no Learning Manager, agora eles saem do aplicativo Learning Manager e também se desconectam das suas IDs da Adobe.

+++

+++Atualização 8

Data de lançamento: 20 de janeiro de 2016.

### Aprimoramentos {#Enhancements-14}

**E-mails personalizáveis**

* Os usuários podem modificar a seção de rodapé dos modelos de e-mail. Você pode personalizar o rodapé de um modelo de e-mail com o texto de sua preferência. O rodapé personalizado é aplicado automaticamente a todos os tipos de modelos de e-mail.

**Realização do curso**

* Os objetos de recurso no modo de visualização de um curso são listados um após o outro em uma nova linha. Anteriormente, havia casos em que os recursos de um curso eram exibidos próximos um do outro em uma única linha.

**Link direto aos objetos de aprendizado**

* Você pode acessar os objetos de aprendizado (exceto a certificação) usando um URL direto. A opção **[!UICONTROL Copiar URL]** é exibida nos blocos de objetos de aprendizado. Os usuários podem clicar em **[!UICONTROL Copiar URL]** e colar o link em uma página separada do navegador para acessar diretamente o objeto de aprendizado.

**Criar cursos usando módulos**

* Ao criar um curso, os autores podem organizar cursos de pré-requisito em qualquer ordem. Anteriormente, essa opção não estava disponível no Learning Manager.

* Os autores podem adicionar ou excluir cursos de pré-requisito em cursos publicados. Anteriormente, este recurso estava disponível somente para cursos de rascunho.

**Registro do usuário**

* Os usuários podem fazer logon no Learning Manager sem nenhuma verificação adicional do URL se a sua ID da Adobe corresponder à ID de e-mail do Learning Manager. Ao adicionar usuários à conta, o administrador de uma empresa fornece a ID de e-mail do Learning Manager.

**Criar catálogo**

* Na função Administrador, ao criar catálogos usando a caixa de diálogo **Adicionar objetos de aprendizado**, os cursos retirados não eram exibidos na lista de cursos.

**Outras correções**

* Na função Administrador, o nome completo dos alunos é indicado na guia **Alunos**. Anteriormente, somente o primeiro nome dos alunos era exibido.

+++

+++Atualização 7

Data de lançamento: 13 de janeiro de 2016.

### Problemas corrigidos {#Issuesfixed-15}

**Realização do curso**

* Ao acessar conteúdo do curso, a barra de reprodução do conteúdo sempre aparece na tela. Havia um problema anterior com a barra de reprodução do conteúdo viso que ela desaparecia da tela de forma intermitente.
* Ao acessar o conteúdo do curso, se o conteúdo tiver uma caixa de diálogo pop-up que solicita aos usuários que confirmem se desejam realmente sair ou permanecer na página, ao optar por permanecer nessa caixa de diálogo, o usuário volta ao conteúdo. Em algumas situações, ao clicar no botão Permanecer, o usuário era levado para fora do conteúdo do curso.

**Outras correções**

* Alguns problemas relacionados à reprodução de conteúdo foram resolvidos.

+++

+++Atualização 6

Data de lançamento: 22 de dezembro de 2015

### Aprimoramentos {#Enhancements-15}

**Painel pessoal**

* Ao acessar cursos, catálogos e programas de aprendizado nas funções Administrador e Autor, a ordem das guias é alterado para **Publicado - Rascunho - Tudo - Retirado**. A seleção padrão é **Publicada.**

### Problemas corrigidos {#Issuesfixed-16}

**Realização do curso**

* Na função do aluno, ao consumir um curso, se o reprodutor for fechado com o botão Voltar do navegador ou com a tecla Backspace do teclado, o tempo de aprendizado gasto no curso é capturado nos relatórios. Em algumas situações, ocorria um problema no qual essa duração não era registrada nos relatórios.

**Registro do usuário**

* Se um usuário registra uma conta do Learning Manager usando autorregistro habilitado para SSO, o nome do usuário aparece corretamente na lista de nomes nos registros. Em alguns casos, o nome de usuário não era exibido corretamente.

**Criar cursos usando módulos**

* Quando um autor duplica um curso, os arquivos de recurso do curso duplicado podem ser removidos ou atualizados. Em alguns casos, os usuários tinham problema ao atualizar ou remover recursos dos cursos duplicados.

**Criar catálogos personalizados para grupo de usuários**

* Ao usar a caixa de diálogo **Adicionar objetos de aprendizado** na função Administrador, você pode filtrar cursos, escolher um curso e adicionar usando o botão **Adicionar** na parte inferior da caixa de diálogo. Em alguns casos, o botão **Adicionar** não estava aparecendo para alguns usuários.

+++

+++Atualização 5

Data de lançamento: 11 de dezembro de 2015

### Problemas corrigidos {#Issuesfixed-17}

**Logon do usuário**

* Quando um usuário tentava entrar no aplicativo Learning Manager sem usar o link de ativação, a mensagem de erro era exibida no formato errado. Esse problema foi corrigido.

**Aplicativo para tablets**

* Após instalar o Learning Manager em tablets Android ou iPhone, as mensagens de compatibilidade com o navegador não eram exibidas. Anteriormente, uma mensagem de compatibilidade com o navegador era exibida para os usuários. Esse problema foi corrigido.

+++

+++Atualização 4

Data de lançamento: 09 de dezembro de 2015

### Melhorias {#Enhancements-16}

**Adicionar usuários**

* Na função Administrador, quando o administrador registra usuários ou termina a adição de um único usuário, uma mensagem é exibida indicando a conclusão bem-sucedida do fluxo de trabalho junto com as próximas etapas a seguir.
* Quando um usuário tenta entrar no aplicativo Learning Manager diretamente sem usar o link de ativação do usuário, é exibida uma mensagem de erro solicitando que o usuário use o link de ativação.

**Navegadores suportados**

* Se algum usuário acessa o aplicativo Learning Manager em navegadores não suportados, ele recebe um alerta com a lista branca de navegadores.

### Problemas corrigidos {#Issuesfixed-18}

**Relatórios**

* Na função Administrador ou Gerente, ao criar um relatório com o eixo secundário como tempo de aprendizado gasto, aplicar o filtro Gerente e salvar o relatório, o usuário não conseguia fazer download desses relatórios. É possível fazer download de todos os tipos de relatórios.

**Adicionar usuários**

* Havia alguns erros de digitação na mensagem de alerta exibida ao ativar alunos externos na função Administrador. O problema foi corrigido.
* Na função Administrador, uma mensagem de erro apropriada é exibida quando o campo Gerente não estiver selecionado durante a adição de um único usuário.

**Registro do usuário**

* O e-mail de boas-vindas recebido pelos novos usuários realça a importância vincular a ID da Adobe à ID do Learning Manager para que o logon seja bem sucedido.

**E-mails personalizáveis**

* Ao adicionar vários alunos aos cursos em salas de aula que têm sessões como anexos, alguns alunos não recebiam notificações por e-mail. Esse problema foi corrigido.
* Os e-mails enviados aos alunos em relação às inscrições em objetos de aprendizado e outros eventos contêm o nome específico do objeto de aprendizado no assunto do e-mail.

**Outras correções**

* Os problemas relacionados aos links de URL nos modelos de e-mail foram corrigidos.
* O suporte fornecido a

  * Publish para Learning Manager
  * Suporte ao carregamento mais rápido de conteúdo para a versão CP 8 (a correção CP803 é necessária)

+++

+++Atualização 3

Data de lançamento: 26 de outubro de 2015.

### Melhorias {#Enhancements-17}

**Adicionar usuários**

* Link da ajuda on-line, fornecido na caixa de diálogo Adicionar usuários > Carregamento de CSV, para que os usuários entendam melhor como carregar o arquivo CSV.

**Fluidic Player**

* Ao carregar o conteúdo do curso do Captivate com mais de 500 MB, o conteúdo não era reproduzido no Fluidic Player. Essa restrição foi removida. Atualmente, o limite de tamanho foi alterado para 2 GB.

**Faturamento**

* Na função Administrador, quando um usuário introduz o número de alunos e clica em **Fazer pedido**, é exibida uma caixa de diálogo com detalhes sobre cobranças mensais e anuais da assinatura por usuário.

### Problemas corrigidos {#Issuesfixed-19}

**Criar cursos usando módulos**

* Ao criar cursos com módulos de atividades, os autores podem escolher URLs externos válidos mesmo que contenham caminhos de pasta no URL. Anteriormente, os URLs com caminhos de pasta não eram suportados. Esse problema foi corrigido.
* Se o conteúdo do curso fosse um projeto carregado com um arquivo zip no Learning Manager e se esse arquivo zip contivesse os caminhos de pasta, como Zip>pasta>conteúdo, esse tipo de conteúdo não era suportado. Esse problema foi corrigido.

**Aplicativo para tablets**

* Quando um usuário tentava baixar os arquivos de recurso de um curso no aplicativo Learning Manager para Android, os arquivos de recurso não podiam ser baixados. Esse problema foi corrigido.
* Ao realizar um curso usando o Fluidic Player, quando um usuário gravava a nota e tentava baixá-la mais tarde do curso, ela não estava disponível para download. Esse problema foi corrigido.

+++

+++Atualização 2

Data de lançamento: 28 de setembro de 2015

### Aprimoramentos {#Enhancements-18}

**Criar cursos usando módulos**

* O aplicativo Learning Manager oferece suporte ao carregamento de conteúdo SCORM mesmo se a versão não for indicada no arquivo manifest.xml. Por padrão, a versão é considerada como 1.2.
* Ao carregar o conteúdo do curso do Captivate com mais de 500 MB, o conteúdo não era reproduzido no Fluidic Player. Como parte da atualização 2, o limite de tamanho foi alterado para 800 MB.

**Faturamento**

* Na função Administrador, ao adquirir uma assinatura usando o cartão de crédito, o usuário poderá optar por fazer o primeiro pedido com 10 alunos. Os alunos mínimos necessários para o primeiro pedido diminuiu de 100 para 10.

**Registro do usuário**

* Um link de URL para criar a ID da Adobe foi fornecido no e-mail de boas-vindas recebido pelos alunos depois do registro.

**Adicionar usuários**

* Na função Administrador, a adição de usuários usando a opção de carregamento de CSV diretamente na conta de Exavault não funcionava para alguns clientes. Esse problema foi corrigido.

### Problemas corrigidos {#Issuesfixed-20}

**Planos e programas de aprendizado**

* Os alunos podem ser inscritos automaticamente no mesmo programa de aprendizado como parte de vários planos de aprendizado. Anteriormente, havia algumas exceções nesse fluxo de trabalho. Esse problema foi corrigido.

**Exibir quadro de classificação e medalhas**

* Na função do aluno, depois de realizar um curso que continha uma medalha, a imagem da medalha não era exibida no mapa de medalhas do painel do aluno nem no arquivo baixado. Esse problema foi corrigido.

**Aplicativo para tablets**

* Uma janela pop-up é exibida para indicar a disponibilidade do aplicativo do aluno quando o URL do aplicativo do aluno está aberto em navegador de dispositivos Android.

**Outras correções**

* Foi resolvido um problema com a criação de uma conta de usuário devido ao suporte líquido de armazenamento do Akamai.
* Foi resolvido um problema relacionado ao carregamento de conteúdo SCORM 1.2 que contém um arquivo zip com várias pastas.

+++
