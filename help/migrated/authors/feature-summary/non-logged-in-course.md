---
title: Gerenciar metadados de pesquisa para objetos de aprendizado
description: Edite metatítulos e descrições para controlar como cursos, programações de aprendizado e certificações são exibidos em mecanismos de pesquisa e assistentes de IA no Adobe Learning Manager.
source-git-commit: d0e6ca1bc7e74c18b555ee253caae2ee4b7c8943
workflow-type: tm+mt
source-wordcount: '426'
ht-degree: 0%
---
<!--
# Create a course for non-logged-in Learners

Adobe Learning Manager allows Authors to make selected self-paced modules available to visitors without requiring them to sign in. This helps prospective learners preview course content before creating an account and allows organizations to make learning content accessible to a wider audience.

As an Author, you can control which supported course modules are publicly consumable, restrict public access when needed, and manage metadata for courses, learning paths and certifications to improve discoverability through search engines and AI assistants.
-->

# Gerenciar metadados de pesquisa para objetos de aprendizado

O Adobe Learning Manager permite que os autores gerenciem metadados de cursos, programações de aprendizado e certificações para melhorar sua capacidade de descoberta por meio de mecanismos de pesquisa e assistentes de IA. Isso ajuda os alunos potenciais a descobrir oportunidades de aprendizado relevantes.

Como autor, você pode gerenciar metatítulos e metadescrições de objetos de aprendizado para controlar como suas informações aparecem nos resultados de pesquisa.

>[!NOTE]
> 
> Os objetos de aprendizado são detectáveis publicamente somente quando um administrador ativa o catálogo público e torna públicos os catálogos associados. A edição de metadados personalizada requer a configuração do administrador. A pesquisa e a descoberta de IA estão disponíveis somente para contas com um domínio personalizado.

## Editar metadados de pesquisa e IA para objetos de aprendizado

Quando o administrador ativa a geração automática de metadados, o Adobe Learning Manager gera automaticamente metadados para cursos, programações de aprendizado e certificações, incluindo o metatítulo, a metadescrição e os dados estruturados. Os mecanismos de pesquisa e os assistentes de IA usam essas informações para descobrir e exibir detalhes do objeto de aprendizado. Eles não recebem o conteúdo do módulo.

A página **Pesquisa e Metadados de IA** está disponível somente para cursos publicados, programações de aprendizado e certificações quando um administrador habilita o **preenchimento de autores para cada objeto de aprendizado** nas configurações do **Catálogo público**. Se essa opção não estiver ativada, o Adobe Learning Manager usará os metadados gerados automaticamente.

Os autores podem fornecer um meta título e uma meta descrição para cursos, programações de aprendizado e certificações. Estes são os valores padrão:

- **Metatítulo**: usa o título do objeto de aprendizado.

- **Metadescrição**: usa a descrição curta do objeto de aprendizado.

Para personalizar os metadados de um curso publicado:

1. Navegue até a página **Catálogo do curso**.

2. Abra o curso para o qual deseja editar os metadados.

   ![Página de metadados de pesquisa do curso](./assets/course-search-metadata-page.png)

3. Selecione **Pesquisar Metadados**.

   Isso abre a página **Pesquisar metadados** do curso com os seguintes detalhes:

   1. **Metatítulo**: exibe o título do objeto de aprendizado.

   2. **Metadescrição**: exibe a breve descrição do objeto de aprendizado.

4. Selecione **Editar**.

   ![Editar metadados de pesquisa do curso](./assets/edit-course-search-metadata.png)

5. Insira uma **Metadescrição** e uma **Metadescrição** para o curso.

6. Selecione **Salvar**.

   Os mecanismos de pesquisa e assistentes de IA usam valores personalizados em vez de valores gerados automaticamente para os campos editados. Se você personalizar apenas o metatítulo ou a metadescrição, o outro campo manterá seu valor gerado automaticamente.

### Perguntas frequentes

<!--
+++ Why cannot an Author see the public consumption option?

The public consumption controls are available to Authors only after the Administrator enables public content playback in the Public Catalog settings. The Administrator must verify that public content playback is enabled in **Admin Settings** > **Public Catalog**.

+++
-->

+++ Por que um autor não pode adicionar ou editar metadados de pesquisa?

As opções para editar o metatítulo e a metadescrição tornam-se disponíveis somente após o objeto de aprendizado ser publicado. O autor deve publicar o objeto de aprendizado antes de adicionar ou editar os metadados de pesquisa.

+++
