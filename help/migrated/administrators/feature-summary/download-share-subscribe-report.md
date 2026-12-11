---
jcr-language: en_us
title: Baixar, compartilhar e assinar um relatório usando o Report Builder
description: Gere, compartilhe com outros administradores e agende a entrega de relatórios no Adobe Learning Manager Report Builder.
contentowner: mmanuel
product_v2:
  - id: ed12e5b7-96e3-45e7-a17f-de222065ebcb
    internal-label: Learning Manager
source-git-commit: 95c2bacbc78fa155a28c6ef69aa7e82db86a6f18
workflow-type: tm+mt
source-wordcount: '733'
ht-degree: 2%
---

# Baixar, compartilhar e assinar um relatório

## Visão geral

Baixe relatórios, compartilhe relatórios com outros administradores e agende a entrega de relatórios para usuários em sua conta da Adobe Learning Manager, independentemente de suas funções atribuídas.

Depois de salvar um relatório no Report Builder, você pode baixá-lo por demanda, compartilhá-lo com outros administradores em sua conta ou agendar a entrega recorrente de emails para usuários e grupos de usuários em sua conta do Adobe Learning Manager. Os destinatários da assinatura podem receber e baixar relatórios independentemente de suas funções atribuídas.

## Baixar um relatório

1. Na guia **Relatórios**, localize o relatório que você deseja baixar.
2. Selecione **Baixar**.
3. Selecione **OK**.

   ![](assets/report-builder-0048.png)

   A geração de relatórios é executada de forma assíncrona. Você receberá uma notificação no aplicativo quando o arquivo estiver pronto.

4. Abra a notificação e baixe o arquivo.

>[!NOTE]
>
>Se o relatório não tiver dados correspondentes, por exemplo, porque os filtros não retornam resultados, um arquivo vazio ainda é gerado. Você não receberá um erro; o arquivo baixado terá cabeçalhos, mas nenhuma linha.

## Compartilhar e assinar um relatório no Report Builder

Compartilhe relatórios salvos com outros administradores e configure a entrega agendada de emails para usuários e grupos de usuários no Adobe Learning Manager.

A caixa de diálogo **Compartilhar e assinar** tem dois recursos independentes:

* Compartilhar: Conceda a outros administradores acesso a um relatório salvo no Report Builder.
* Assinar: agende a entrega de relatórios para usuários em sua conta da Adobe Learning Manager, independentemente de suas funções atribuídas.

Você pode configurar o compartilhamento e as assinaturas de maneira independente.

## Permissões de compartilhamento e assinatura de relatórios

| Recurso | Compartilhar | Assinar |
|---|---|---|
| Finalidade | Fornecer acesso a um relatório salvo | Agendar entrega do relatório |
| Destinatários qualificados | Administradores | Qualquer usuário na conta do ALM |
| Grupos de usuários | Sujeito à restrição de compartilhamento apenas com administrador | Todos os membros recebem o email de assinatura |
| Acesso a relatórios | Através do Report Builder | Por meio do email de assinatura |
| Baixar | Através do Report Builder | No email de assinatura |
| Entrega recorrente | Não | Diariamente, semanalmente ou mensalmente |


## Compartilhar um relatório com outros administradores

Administradores compartilhados podem exibir, duplicar e editar o relatório.

1. Abra o relatório que deseja compartilhar.
2. Selecione **Ação** > **Compartilhar e assinar**.

   ![](assets/report-builder-0049.png)

3. Em **Administradores com acesso compartilhado**, selecione **Editar**. Depois, selecione o campo **Selecionar usuários/grupos de usuários**.
4. Pesquise e selecione os administradores ou grupos de usuários com os quais deseja compartilhar.
5. Selecione **Salvar**.

>[!NOTE]
>
>Compartilhar e assinar relatórios são recursos separados. O compartilhamento de um relatório é restrito a administradores. Os usuários que recebem um relatório por meio de uma assinatura podem acessar e baixar o relatório pelo email de assinatura, mas a assinatura não concede a eles acesso compartilhado ao relatório no Report Builder. Isso evita que os usuários confundam o acesso a relatórios por email com permissões de compartilhamento de Report Builder.


Os administradores selecionados agora podem acessar o relatório em sua exibição de Report Builder.

Crie um relatório uma vez e compartilhe-o com todos os administradores que precisam dos mesmos dados para suas tarefas regulares. Isso evita relatórios duplicados em que diferentes administradores criam variações do mesmo relatório de maneira independente, dificultando a manutenção da consistência e o rastreamento da versão oficial. Quando você compartilha um relatório, os destinatários podem visualizá-lo, duplicá-lo e editá-lo, de modo que um relatório bem configurado pode servir como base para qualquer variação específica da equipe.

>[!NOTE]
>
>Administradores com acesso compartilhado podem exibir, duplicar e editar o relatório. Para remover o acesso, retorne a **Compartilhar e assinar** e desmarque o usuário ou grupo de usuários.

## Inscrever usuários em um relatório

Configure a entrega de email recorrente de um relatório para usuários ou grupos de usuários em sua conta do Adobe Learning Manager. Os destinatários da assinatura podem receber e baixar relatórios independentemente de suas funções atribuídas.

1. Abra o relatório no qual deseja inscrever administradores.
2. Selecione **Ações** **Compartilhar e assinar**.
3. Em **Administradores com assinatura**, selecione Editar.
4. Selecione o menu suspenso **Frequência de emails**.
5. Escolha uma frequência:

   * **Enviar diariamente**

   * **Enviar semanalmente**

   * **Enviar mensalmente**

6. No campo **Selecionar usuários/grupos de usuários**, procure e selecione os administradores ou grupos de usuários que deseja assinar.
7. Selecione **Salvar**.

Os destinatários recebem o email de assinatura do relatório de acordo com a frequência selecionada.

>[!TIP]
>
>Aplique pelo menos uma classificação ao relatório antes de configurar uma assinatura. Isso garante que a ordem das linhas seja consistente em todas as entregas programadas.

>[!NOTE]
>
>Assinaturas de relatórios não são restritas a administradores.


* Qualquer usuário que pertença à conta da Adobe Learning Manager pode receber um email de assinatura, independentemente da função atribuída.
* Quando você seleciona um grupo de usuários, todos os membros desse grupo recebem o email de assinatura.
* Os destinatários da assinatura podem acessar e baixar o relatório do e-mail.
* O recebimento de um email de assinatura não concede ao administrador de destinatários acesso ao Report Builder.
