---
description: Explica como os administradores podem publicar páginas de aprendizado e catálogos públicos para visitantes anônimos, incluindo recursos principais, widgets compatíveis, pré-requisitos (Conector de acesso a dados de treinamento), limitações e orientação para configuração, escalabilidade e migração da página inicial herdada não conectada.
jcr-language: en_us
title: Configurar e gerenciar páginas não conectadas
exl-id: e4685cab-08ca-4b6b-93f4-a9eecf382dc4
source-git-commit: 08bee52ef36e08ec7c1d5904b422a5e13a246037
workflow-type: tm+mt
source-wordcount: '2946'
ht-degree: 4%
---

# Aprendizado não conectado no Adobe Learning Manager

A experiência não conectada no Adobe Learning Manager permite que as organizações tornem seu conteúdo de aprendizado e as páginas do portal acessíveis aos visitantes sem que eles precisem fazer logon. Isso ajuda as organizações a alcançar públicos externos, promover programas de treinamento e fornecer aos alunos potenciais, clientes e parceiros acesso a recursos de aprendizado disponíveis publicamente.

Os administradores podem criar e personalizar páginas voltadas para o público por meio de uma interface de arrastar e soltar. Eles podem exibir cursos, programações de aprendizado, categorias e conteúdo promocional usando widgets compatíveis. As opções de marca e localização ajudam as organizações a adaptar a experiência de aprendizado aos requisitos de identidade de marca e público-alvo.

Os visitantes podem navegar em catálogos públicos, pesquisar e filtrar conteúdo de aprendizado e exibir páginas de visão geral para cursos, programações de aprendizado e certificações.

<!-- When Administrators enable content playback, visitors can also play eligible self-paced learning modules that authors have marked for public consumption. Enrollment and personalized learning features continue to require visitors to sign in.-->

A página Catálogo público em Configurações permite que os administradores selecionem quais catálogos podem ser acessados publicamente e gerenciem a maneira como os mecanismos de pesquisa e assistentes de IA descobrem páginas de aprendizado público. Os administradores também podem configurar metadados de página e configurar a entrega de dados para experiências de aprendizado personalizadas ou sem periféricos.

>[!NOTE]
>
> Os recursos do Catálogo público, em Configurações do administrador, substituem o conector Acesso a dados de treinamento (TDA) anteriormente disponível no Administrador de integração. Para clientes existentes, as configurações são preservadas e os catálogos ativados anteriormente são selecionados automaticamente nas configurações do Catálogo público.

## Casos de uso reais de experiência não conectada

- **Marketing e extensão**: as organizações podem promover seus programas de treinamento para públicos externos, como clientes potenciais, parceiros ou candidatos a emprego, tornando catálogos de cursos e detalhes do programa acessíveis publicamente.
- **Portais de treinamento corporativo**: as empresas podem fornecer um portal público para informações de conformidade ou integração, permitindo que novos contratados ou prestadores de serviço vejam qual treinamento está disponível antes de receberem credenciais.
- **Páginas de aterrissagem de evento ou campanha**: as organizações que executam campanhas de aprendizado ou eventos podem criar páginas públicas dedicadas para destacar cursos, agendas ou recursos em destaque, aumentando a visibilidade e o envolvimento.
- **Pesquisa e capacidade de descoberta de IA**: torne as páginas de aprendizado públicas detectáveis por mecanismos de pesquisa e assistentes de IA compatíveis.
<!-- **Public learning**: Allow visitors to access eligible learning content without creating an account or signing in. -->

## Principais conceitos de experiência não conectada

A experiência não conectada permite que você exiba publicamente conteúdo de aprendizado e páginas do portal, permitindo que os visitantes naveguem sem fazer logon.

- **Configurar o Catálogo Público:** ative o Catálogo Público em **Configurações > Catálogo Público** e selecione os catálogos que você deseja tornar acessíveis publicamente.
- **Personalizar páginas direcionadas ao público**: crie páginas e menus, adicione widgets com suporte, configure a identidade visual e a localização e visualize experiências de entrada e de não entrada. A visibilidade do widget se adapta com base no status de logon do visitante.
- **Habilitar a descoberta de conteúdo de aprendizado:** permite aos visitantes navegar em catálogos públicos, pesquisar e filtrar conteúdo de aprendizado e exibir páginas de visão geral para cursos, programações de aprendizado e certificações sem fazer logon.
- **Configurar a pesquisa e a capacidade de descoberta de IA:** controle como os mecanismos de pesquisa e assistentes de IA descobrem páginas de aprendizado público. Configure metadados de objetos de aprendizado padrão e individuais para oferecer suporte à descoberta.
- **Configurar a entrega de dados:** gerencie domínios com lista de permissões e pontos de extremidade de serviço para experiências de aprendizado personalizadas ou sem periféricos. <!-- Use Public Catalog reports to monitor anonymous content consumption and monthly active visitors.-->
<!-- **Enable content playback:** Allow visitors to play eligible self-paced learning modules that authors have marked for public consumption. Enrollment and personalized learning features continue to require authentication. -->

## Experiência não conectada no ALM Nativo

### Pré-requisitos para experiência não conectada

Antes de configurar a experiência não conectada no Adobe Learning Manager, verifique o seguinte:

- Você tem acesso de administrador ao Adobe Learning Manager.
- Os catálogos que você deseja tornar acessíveis a visitantes não conectados são configurados como catálogos públicos.
- Sua conta do Adobe Learning Manager é configurada com um domínio personalizado se você deseja habilitar a descoberta pública por meio de mecanismos de pesquisa e assistentes de IA.

### O que os visitantes podem fazer sem fazer logon

Dependendo da configuração do Catálogo Público, os visitantes podem:

- Procure catálogos públicos e filtre objetos de aprendizado disponíveis.
- Pesquise conteúdo de aprendizado disponível publicamente.
- Exiba páginas de visão geral para cursos, programações de aprendizado e certificações.
- Explore conteúdo promocional, banners e widgets compatíveis em páginas públicas.
<!-- Play eligible self-paced learning modules when content playback is enabled and the modules are marked for public consumption by the author. -->
- Os visitantes devem fazer logon para se inscreverem em objetos de aprendizado ou acessar recursos que exigem um usuário autenticado.

### O que não está disponível sem efetuar login

Em um site não conectado, os visitantes não podem acessar recursos ou conteúdo que exigem autenticação do usuário. Eles não podem se inscrever em treinamentos, iniciar ou consumir cursos ou acessar widgets personalizados, como Meu aprendizado, Calendário, Conformidade, Quadro de classificação ou Aprendizado social. Esses widgets dependem de dados específicos do usuário e só ficam disponíveis após o login.

### Widgets compatíveis em modo não conectado

No modo não conectado, somente os widgets que não exigem dados específicos do usuário são compatíveis. São eles:

- O widget Categorias, que exibe as categorias de treinamento disponíveis.
- Widget Cursos e caminhos, que mostra cursos e caminhos de aprendizado do catálogo público.
- Caixa Conteúdo, para adicionar texto estático, imagens ou conteúdo promocional.
- widget HTML, para incorporar o conteúdo de HTML personalizado.
- Widget Iframe, para exibir sites, vídeos ou ferramentas externas na página.
- Os widgets que exigem contexto de usuário, como Meu aprendizado, Calendário, Conformidade, Quadro de classificação e Aprendizado social, não estão disponíveis no modo não conectado.

Os widgets que exigem contexto de usuário, como Meu aprendizado, Calendário, Conformidade, Quadro de classificação e Aprendizado social, não estão disponíveis no modo não conectado.

### Executar as opções da página inicial

Na página inicial do Adobe Learning Manager, selecione **Marcas**. Em seguida, no painel esquerdo, selecione Não conectado na página inicial.

![opções de home page](assets/non-logged-in-homepage.png)

*Selecione a opção Não conectado na Página Inicial*

### Adicionar um banner

Adicione um banner a qualquer anúncio de marketing ou destaque os tópicos em alta do dia. Selecione **Adicionar banner**.

![banner](assets/add-banner-image.png)

*Adicionar um banner*

Navegue até o local da imagem a ser usada como banner. Em seguida, forneça um link como um botão de ação na imagem do banner.

### Adicionar categorias

Este componente pode ser usado para filtrar o catálogo por marcas, habilidades e catálogo. Esta seção contém um cabeçalho e uma descrição para cada categoria. Ao clicar, o usuário é redirecionado para a página do catálogo com os filtros aplicados.

Selecione **[!UICONTROL Adicionar categoria]**. Em seguida, insira os detalhes da categoria.

![adicionar categoria](assets/add-category.png)

*Adicionar as categorias*

Salve a categoria. A categoria é adicionada à seção.

### Adicionar um catálogo

Adicione um catálogo para usuários não conectados para que eles possam navegar por todo o treinamento na plataforma.

![adicionar catálogo](assets/add-catalog.png)

*Adicionar um catálogo*

Todo o treinamento exportado estará presente.

## Ativar catálogo público no Adobe Learning Manager {#activate-public-catalog}

As configurações do **Catálogo Público** substituem o conector TDA anteriormente disponível no **Administrador de Integração**, que era necessário para tornar o conteúdo de aprendizado acessível a visitantes não conectados. Agora você pode gerenciar o acesso público ao conteúdo de aprendizado diretamente de **Configurações** > **Catálogo Público** sem configurar um conector separado.

>[!NOTE]
>
> A partir da versão de dezembro de 2026, o conector TDA não estará mais disponível no **administrador de integração**. Para clientes existentes, as configurações são preservadas e os catálogos habilitados anteriormente são selecionados automaticamente nas configurações do **Catálogo Público**.

Antes da ativação, a página **Catálogo Público** exibe um banner com o botão **Ativar Catálogo Público**. As configurações abaixo do banner permanecem indisponíveis até que você ative o Catálogo público. Uma vez ativado, você pode configurar o acesso ao catálogo, a pesquisa do <!--content playback --> e a descoberta de IA, os metadados da página de visão geral e a entrega de dados.

Para ativar o **Catálogo Público**:

1. Entre no Adobe Learning Manager como **Administrador**.

2. Selecione **Configurações** no painel de navegação esquerdo.

   ![Navegação de configurações do administrador](./assets/administrator-settings-navigation.png)

3. Selecione **Catálogo Público**.

   A página **Catálogo Público** é aberta.

   ![Página de configurações do catálogo público](./assets/public-catalog-settings-page.png)

4. Selecione **Ativar Catálogo Público**.

   A janela pop-up **Ativar Catálogo Público** é exibida.

   >[!NOTE]
   > 
   > A ativação do Catálogo Público para uma conta não pode ser revertida.

   ![Ativar confirmação de catálogo público](./assets/activate-public-catalog-confirmation.png)

5. Selecione **Continuar**.

   Uma mensagem de confirmação aparece indicando que o **Catálogo Público** foi ativado. Agora você pode definir as configurações do **Catálogo Público**.

   ![Êxito na ativação do catálogo público](./assets/public-catalog-activation-success.png)

A página **Catálogo Público** também exibe as configurações do conector **Acesso a Dados de Treinamento (TDA)** anteriormente disponíveis no **Administrador de Integração**, incluindo os domínios permitidos e as URLs de serviço na seção **Entrega de dados**. Exiba [Entrega de dados](#update-training-data-access-integrations-for-public-catalog) para obter mais informações.

## Selecionar catálogos para acesso público

Escolha os catálogos que os visitantes podem procurar. Somente os objetos de aprendizado nesses catálogos são exibidos publicamente e estão disponíveis para mecanismos de pesquisa e assistentes de IA. Somente catálogos ativados estão qualificados para experiências não conectadas.

Para ativar o acesso ao catálogo:

1. Selecione **Editar Catálogos** de **Acesso ao catálogo**.

   A caixa de diálogo **Selecionar catálogos públicos** é exibida.

   ![Caixa de diálogo Selecionar catálogos públicos](./assets/select-public-catalogs-dialog.png)

2. Use as seguintes opções para selecionar os catálogos que deseja tornar públicos:

   | Opção | Descrição |
   | --- | --- |
   | Pesquisar catálogos | Pesquise um catálogo específico pelo nome. |
   | Tornar todos os catálogos públicos | Tornar todos os catálogos habilitados públicos. Todos os catálogos adicionados ou habilitados posteriormente serão tornados públicos automaticamente. |
   | Selecionar tudo | Selecione todos os catálogos atualmente listados na caixa de diálogo. |
   | Selecionar catálogos individuais | Marque as caixas de seleção ao lado dos catálogos que deseja tornar públicos. <br> **Observação**: para novas contas, todos os catálogos são desmarcados por padrão. Para contas existentes, os catálogos ativados anteriormente são selecionados automaticamente. |

3. Selecione **Aplicar**.

   Os objetos de aprendizado dos catálogos selecionados aparecem no site público.

   ![Resumo de seleção de catálogo público](./assets/public-catalog-selection-summary.png)

4. Selecione **Salvar**.

## Configurar a descoberta pública de cursos

As configurações de pesquisa e descoberta de IA aplicam-se a academias hospedadas pelo Adobe Learning Manager, também conhecidas como academias nativas, e exigem um domínio personalizado. As academias sem periféricos gerenciam a renderização e o rastreamento em seu próprio front-end e usam os metadados que o Adobe Learning Manager fornece por meio da API pública.

O Adobe Learning Manager pode tornar suas páginas públicas de cursos para cursos, programações de aprendizado e certificações detectáveis por mecanismos de pesquisa e assistentes de IA. Como administrador, você escolhe quais rastreadores podem acessar suas páginas públicas e quais títulos e descrições eles mostram.

### Sobre a descoberta pública de cursos

Os mecanismos de pesquisa e os assistentes de IA usam programas automatizados, chamados de rastreadores, para ler páginas da Web. O Adobe Learning Manager permite permitir ou bloquear dois grupos de rastreadores para os catálogos que você tornou públicos. Para cada curso público, o Adobe Learning Manager gera um metatítulo do curso, uma metatescrição da descrição curta e dados estruturados.

Quando um rastreador visita, o Adobe Learning Manager fornece uma versão pré-renderizada da página que inclui o título, a descrição, os detalhes do curso e a lista de módulos. O Adobe Learning Manager também gera um mapa do site e um arquivo robots.txt para cada academia, com base nas suas configurações. O mapa do site lista apenas os cursos nos catálogos selecionados e usa URLs legíveis que incluem o título do curso.

Os rastreadores veem apenas o que um visitante pode ver sem fazer logon. A permissão de um rastreador não garante que um mecanismo de pesquisa ou um assistente de IA indexe, classifique ou cite suas páginas.

>[!NOTE]
> 
> Quando a **capacidade de descoberta pública** está habilitada, os rastreadores de IA podem ler metadados do curso, como título, descrição, ID do curso, tipo de aprendizado, duração, habilidades e informações de conclusão. Os rastreadores não recebem o conteúdo do módulo.

Para habilitar a capacidade de descoberta pública:

1. Habilitar **Descoberta pública**.

   As opções de **rastreadores permitidos** e **metadados de página padrão** são exibidas.

   >[!NOTE]
   > 
   > A possibilidade de descoberta pública só pode ser ativada em contas com um domínio personalizado.

   ![Configurações de descoberta pública](./assets/public-discoverability-settings.png)

2. Selecione um ou ambos os tipos de rastreador nos **Rastreadores permitidos**:

   1. **Rastreadores de pesquisa**: permite que os mecanismos de pesquisa, como Googlebot, Bingbot e outros rastreadores de pesquisa, descubram páginas públicas de cursos.

   2. **Rastreadores de IA**: permite que os assistentes de IA, como OAI-SearchBot, Claude-SearchBot, PerplexityBot e outros, descubram e façam referência a cursos públicos.

   >[!NOTE]
   > 
   > O Adobe Learning Manager atualiza o arquivo **robots.txt** com base na seleção do rastreador. Quando a **capacidade de descoberta pública** está desabilitada, as páginas públicas permanecem acessíveis por meio de links diretos, mas os rastreadores regidos por essas configurações não podem acessá-las.

3. Insira o seguinte nos **Metadados de página padrão**:

   1. **Metatítulo**: insira o título que aparece como o título nos resultados da pesquisa. É possível inserir até 60 caracteres.

   2. **Metadescrição**: insira a descrição que aparece abaixo do título nos resultados da pesquisa. É possível inserir até 160 caracteres.

      O Adobe Learning Manager usa esses metadados para páginas de catálogo e de pesquisa e como recuo para objetos de aprendizado sem metadados gerados ou especificados pelo autor.

4. Selecione **Salvar**.

### Controlar metadados de objetos de aprendizado individuais

A seção **Metadados da página de visão geral** permite configurar metadados, como metatítulos e meta descrições, para objetos de aprendizado individuais. Você pode optar por fazer com que o Adobe Learning Manager gere metadados automaticamente ou permitir que os autores forneçam metadados para cada curso, caminho de aprendizado e certificação.

Para configurar os metadados da página Visão Geral:

1. Se a descoberta pública estiver habilitada, habilite os **metadados por objeto de aprendizado** para usar metadados individuais em cursos, programações de aprendizado e certificações. Se esta opção estiver desativada, todas as páginas de visão geral usarão os metadados de página padrão.

   **Observação:** o Adobe Learning Manager gera automaticamente dados estruturados (JSON-LD) independentemente da configuração de metadados. Os metadados estão disponíveis por meio de APIs públicas para academias hospedadas em Adobe e sem periféricos.

   ![Configurações de metadados da página de visão geral](./assets/overview-page-metadata-settings.png)

2. Selecione uma das seguintes opções:

   | **Opção** | **Descrição** |
   |----|----|
   | **Gerar automaticamente para cada objeto de aprendizado** | O Learning Manager grava os metadados de cada curso, caminho de aprendizado e certificação do seu conteúdo. |
   | **Preencher autores para cada objeto de aprendizado** | Os autores escrevem o meta título e a meta descrição. |

   >[!NOTE]
   > 
   > O Adobe Learning Manager gera automaticamente dados estruturados (JSON-LD), independentemente de os metadados da página serem gerados automaticamente ou inseridos manualmente pelo autor. Ele adiciona o JSON-LD à seção HTML head da página para ajudar os mecanismos de pesquisa e outros rastreadores a entender o conteúdo e a estrutura das páginas de aprendizado público.
   >
   > Os autores podem fornecer metadados, como o metatítulo e a descrição, quando o administrador ativa a opção, mas não precisam criar o JSON-LD manualmente.

3. Selecione **Salvar**.

   >[!NOTE]
   > 
   > As alterações no título do curso, na descrição do curso, no metatítulo ou na metatescrição aparecem no site não conectado em aproximadamente 10 a 15 minutos.

## Atualizar integrações de Acesso a Dados de Treinamento para Catálogo Público

A seção **Entrega de dados** permite configurar os pontos de extremidade de serviço e os domínios permitidos para entrega e pesquisa de conteúdo de aprendizado público por meio de um front-end personalizado ou sem periféricos.

Se você usou anteriormente o conector TDA (Acesso a Dados de Treinamento) para fornecer conteúdo de aprendizado por meio de um site sem periféricos ou uma experiência não conectada, o Adobe Learning Manager agora determina quais catálogos exibir com base nas configurações do **Catálogo Público**. Verifique os catálogos selecionados, os domínios permitidos e os pontos de extremidade de serviço para garantir que a sua experiência de aprendizado público existente continue funcionando.

### Verificar catálogos para sua integração

A seção **Entrega de dados** fornece os pontos de extremidade de recuperação e pesquisa necessários para entregar e pesquisar o conteúdo do catálogo público em um front-end personalizado ou sem periféricos. O Adobe Learning Manager gera automaticamente esses endpoints ao ativar o **Catálogo Público**. Use os endpoints gerados para configurar a integração.

Conclua estas etapas para cada catálogo usado por sua experiência pública:

1. Insira os domínios em **Permitir domínios listados** em **Pontos de extremidade**. **Permitir domínios listados** especifica os domínios com permissão para chamar os pontos de extremidade. Este campo é obrigatório para front-ends personalizados ou sem periféricos. Caso contrário, é opcional.

   ![Configurações de pontos de extremidade de entrega de dados](./assets/data-delivery-endpoints-settings.png)

2. Selecione **Copiar** para copiar as URLs de serviço que você deseja usar:

   1. **URL do serviço de recuperação de dados**: o ponto de extremidade CDN que fornece conteúdo e ativos de treinamento para o front-end.

   2. **URL do serviço de pesquisa**: um ponto de extremidade que possibilita a pesquisa e a filtragem no catálogo público.

3. Selecione **Salvar**.

<!--
## Download Public Catalog Reports

Public Catalog Reports in Adobe Learning Manager allow Administrators to track learning content consumption by visitors who access public catalogs without signing in. These reports provide insights into the content accessed by visitors and the number of unique non-logged-in users who consume learning content each month.

The following reports are available:
- **Content consumption**: Provides details of the learning content accessed by non-logged-in visitors within a selected date range, including the visitor ID, access date and time, content type, and associated learning objects.
- **Monthly active users**: Provides a monthly count of unique non-logged-in visitors who consume learning content. Multiple content accesses by the same visitor within a month are counted as a single user.

Both reports are available for download in CSV format.

View [Download Public Catalog reports](../feature-summary/reports.md#public-catalog-reports) for more information.
-->

### Entender quando as alterações aparecem no site público

As alterações nas configurações de objetos de aprendizado, catálogos e catálogos públicos no Adobe Learning Manager podem levar algum tempo para serem exibidas no site público. A tabela a seguir descreve o tempo esperado para que cada alteração entre em vigor.

| **Ação** | **Como as alterações são processadas** | **Hora de aparecer** |
|----|----|----|
| Criar, atualizar ou excluir um objeto de aprendizado | A sincronização é executada a cada 15 minutos, seguida de 1 a 5 minutos de processamento. | 15 a 20 minutos |
| Adicionar ou remover um objeto de aprendizado de um catálogo | A sincronização é executada a cada 15 minutos, seguida de 1 a 5 minutos de processamento. | 15 a 20 minutos |
| Adicionar ou remover catálogos em **Configurações** > **Catálogo Público** > **Editar Catálogos** | A sincronização é executada a cada 30 minutos, seguida de 5 a 30 minutos de processamento. Aguarde até um dia para que as alterações sejam exibidas. | Até 1 dia |
| Habilitar ou desabilitar a capacidade de descoberta pública | As alterações são aplicadas uma vez por dia. | Até 1 dia |

## Usar conteúdo do Catálogo Público em sites AEM

Saiba como disponibilizar objetos de aprendizado e módulos do curso para visitantes anônimos em sites do Adobe Experience Manager (AEM) usando o recurso Catálogo público no Adobe Learning Manager.

O Adobe Learning Manager amplia a funcionalidade do Catálogo público para experiências de aprendizado AEM compatíveis. Os visitantes anônimos podem descobrir objetos de aprendizado associados a catálogos públicos. <!-- and access eligible course modules that authors have enabled for public consumption. -->

### Visibilidade do catálogo público

O AEM respeita a configuração do Catálogo público no Adobe Learning Manager. Em apoio às experiências de aprendizagem do AEM:

- Somente catálogos configurados como públicos estão disponíveis para visitantes anônimos.
- Visitantes anônimos podem exibir apenas cursos e programações de aprendizado associados a catálogos públicos.
- Os objetos de aprendizado não associados a um catálogo público não são exibidos aos visitantes que não fizeram logon.

Os administradores podem gerenciar a visibilidade do catálogo público navegando até **Configurações** > **Catálogo Público** no Adobe Learning Manager.

>[!NOTE]
>
> Somente objetos de aprendizado associados a catálogos públicos estão disponíveis para visitantes anônimos em experiências de aprendizado de AEM compatíveis.

### Acessar conteúdo de aprendizado em sites AEM

Os visitantes anônimos podem navegar em catálogos públicos e visualizar os detalhes dos objetos de aprendizado associados sem fazer logon no Adobe Learning Manager.

Na página do objeto de aprendizado no AEM:

- Os visitantes podem exibir os detalhes do objeto de aprendizado e os módulos disponíveis sem fazer logon.
- Os visitantes devem fazer logon para iniciar módulos e acessar o conteúdo de aprendizado.

As organizações podem disponibilizar publicamente as informações do objeto de aprendizado enquanto restringem o acesso ao conteúdo de aprendizado aos alunos conectados.

>[!NOTE]
>
> Tornar um catálogo público permite que os visitantes descubram objetos de aprendizado associados, mas não concede acesso ao conteúdo de aprendizado subjacente.

## Perguntas frequentes

+++ Por que as alterações nos objetos de aprendizado não são refletidas imediatamente no site público?

As alterações nos objetos de aprendizado e nos metadados associados podem levar algum tempo para aparecerem na experiência não conectada. As atualizações são refletidas em aproximadamente 10 a 15 minutos, em comparação com o ciclo de exportação diário anterior.

Se as alterações recentes não estiverem visíveis no site público, Administradores e Autores deverão permitir que o processo de sincronização seja concluído antes de verificar novamente.

>[!NOTE]
>
>O intervalo de sincronização de 10 a 15 minutos foi observado durante a demonstração do recurso. Consulte o Contrato de nível de serviço (SLA) de sincronização do Adobe Learning Manager publicado para obter o período de produção suportado.

+++

+++ Por que um administrador não pode habilitar o acesso de rastreador?

O acesso do rastreador para descoberta pública requer que a conta do Adobe Learning Manager use um domínio personalizado. O administrador deve verificar se um domínio personalizado está configurado para a conta antes de habilitar o acesso do rastreador.

+++
