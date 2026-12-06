---
description: Autorize seu cliente de IA a acessar o Adobe Learning Manager uma vez para que possa perguntar sobre seus cursos, inscrições e programações de aprendizado em linguagem natural.
jcr-language: en_us
title: Conectar seu cliente de IA ao Adobe Learning Manager
exl-id: dfb3d08d-405d-468c-9126-71a345815d5c
source-git-commit: 4dd14225ae90a344f9090e7a415077c3b449240b
workflow-type: tm+mt
source-wordcount: '271'
ht-degree: 0%
---

# Conectar seu cliente de IA ao Adobe Learning Manager

## Visão geral

O administrador de integração deve configurar primeiro o conector. Se não encontrar um conector do Adobe Learning Manager, entre em contato com o administrador. **O conector está disponível somente para contas de nível do Adobe Learning Manager Ultimate**. Os administradores podem exibir [Adicionar o Adobe Learning Manager ao cliente de IA da sua empresa](/help/migrated/administrators/feature-summary/add-alm-to-ai-client.md).

1. Abra o cliente de IA da sua organização, como Claude ou ChatGPT Enterprise.
2. Localize o conector do Adobe Learning Manager na lista de conectores.
3. Selecione **Conectar**.
4. Autentique a conexão e forneça os detalhes da sua conta da Adobe Learning Manager quando solicitado.
5. Faça uma pergunta sobre seu aprendizado. Para ideias, veja [Prompts de exemplo para alunos](/help/migrated/learners/feature-summary/sample-prompts-for-learners.md).

>[!NOTE]
>
>Você autentica uma vez. Suas solicitações são executadas com suas próprias permissões, de modo que você veja apenas o que pode acessar no Adobe Learning Manager. As respostas a perguntas sobre conteúdo de aprendizado podem diferir em termos de texto, formatação e nível de detalhe das respostas no Adobe Learning Manager Learning Assistant. Seu cliente de IA compõe a resposta exibida usando seu próprio modelo e instruções. Esse é o comportamento esperado.

## Solução de problemas

**Você não pode encontrar o conector**
Peça ao administrador para habilitar o conector para você.

**O cliente de IA não se lembra da sua pergunta anterior**
O servidor trata cada solicitação como nova. A continuação de uma conversa depende do seu cliente de IA. Repita os detalhes relevantes em sua próxima pergunta.

**O cliente AI não chama o conector do Adobe Learning Manager**
Nomeie o que deseja em sua pergunta, como suas inscrições ou um tópico do curso.
