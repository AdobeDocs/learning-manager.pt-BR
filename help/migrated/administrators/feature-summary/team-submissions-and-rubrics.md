---
description: Saiba como os envios de equipe e a avaliação baseada em rubricas funcionam no Adobe Learning Manager e o que cada função faz, da configuração à avaliação.
jcr-language: en_us
title: Envios e rubricas de equipe no Adobe Learning Manager
exl-id: fa22d160-770e-4a39-aa66-0f0c58eb1980
source-git-commit: f087a34e49c4bb160e5a92797415abc637ff5934
workflow-type: tm+mt
source-wordcount: '1760'
ht-degree: 0%
---

# Envios e avaliação de equipes no Adobe Learning Manager

## Visão geral

Muitos programas de treinamento dependem de duas coisas: alunos que colaboram em trabalhos reais e professores que avaliam esses trabalhos de forma consistente. Por exemplo, um programa de integração de vendas pode solicitar novas contratações para analisar um cliente em pequenas equipes. Um grupo de treinadores, em seguida, analisa cada submissão com base nos mesmos padrões. Envios de equipes e avaliação baseada em rubricas em programas de suporte da Adobe Learning Manager como este.

Os envios para equipes permitem que os alunos em uma instância do curso colaborem e enviem um único arquivo para a equipe. Um membro faz upload do arquivo, o professor o avalia uma vez e a pontuação e o feedback são enviados para cada membro da equipe. A avaliação com base em rubricas permite que um professor avalie uma submissão com base em critérios definidos pelo autor, de modo que cada aluno é medido com base nos mesmos padrões. Você pode usar cada recurso sozinho ou em conjunto. Uma rubrica funciona para envios individuais e de equipe.

>[!NOTE]
>
>O Adobe permite envios de equipes para sua conta. Se você não vir a opção com base em equipe, entre em contato com seu gerente de sucesso do cliente da Adobe ou com o suporte da Adobe.

## Casos de uso comuns

Esses recursos são adequados a programas baseados em coortes, como integração de funcionários, ativação de parceiros e treinamento de clientes. Os cenários típicos incluem:

* **Atribuições colaborativas.** Uma coorte de 25 novos contratados é dividida em cinco equipes de cinco. Cada equipe analisa uma empresa cliente e seu setor, e um membro envia a análise da equipe. O envio é concluído para todos os cinco membros e o professor o avalia uma vez.
* **Avaliação consistente entre treinadores.** Uma organização quer que todos os treinadores apliquem os mesmos padrões. O autor cria uma rubrica com critérios como concisão, personalização e tipo de pergunta, cada um classificado em uma escala de quatro níveis. A pontuação geral é calculada a partir das classificações, portanto os resultados não dependem de quem avalia.
* **Feedback detalhado e acionável.** Os alunos visualizam o resultado de cada critério, a pontuação geral, o feedback por escrito do professor e o nome do revisor. Eles podem aplicar esse feedback em sua próxima atividade.
* **Carga de trabalho de revisão compartilhada.** Uma coorte pode ter vários treinadores. Qualquer professor atribuído à instância do curso pode avaliar seus envios, para que os treinadores possam dividir o trabalho e terminar rapidamente.
* **Corrigindo erros.** Um professor avalia o aluno errado, por exemplo, porque dois alunos têm nomes semelhantes. O professor cancela o envio desse envio e avalia o aluno correto. Isso funciona enquanto o curso ainda não estiver concluído para o aluno.

Use envios de equipe quando o trabalho for colaborativo. Use uma rubrica sozinha quando cada aluno enviar individualmente, mas você precisar de uma avaliação consistente.

## Como funcionam os envios para a equipe

Os autores adicionam um módulo de envio de arquivo com base em equipe ao curso antes de publicá-lo. Um curso pode misturar módulos de envio de equipe e individuais, e todos os módulos de equipe em uma instância compartilham as mesmas equipes.

Em seguida, os professores dividem os alunos em cada instância do curso em equipes. Eles podem criar equipes manualmente ou o Adobe Learning Manager pode criá-las automaticamente antes que a instância seja iniciada.

Qualquer membro da equipe pode fazer upload do arquivo para a equipe, e o professor o avalia como um envio. O resultado se aplica a todos os membros da equipe.

## Como funciona um plano de avaliação

Uma rubrica é chamada de plano de avaliação no módulo de envio de arquivos. Cada módulo tem no máximo um plano, e você não pode reutilizar um plano em outro módulo. O Autor descreve a avaliação e adiciona critérios. Os professores respondem a cada parâmetro de avaliação ao avaliarem um envio.

* As perguntas do **parâmetro de avaliação** têm opções de resposta. Com a pontuação baseada em parâmetro, cada opção tem pontos.
* Perguntas **subjetivas** são perguntas em aberto. O professor insere uma resposta por escrito.

Os autores podem tornar um parâmetro opcional e ativar comentários para cada parâmetro e para todo o plano de avaliação. Como cada professor responde aos mesmos parâmetros de avaliação, a avaliação permanece consistente entre os alunos. O plano de avaliação funciona para envios individuais e de equipes.

## O que cada função faz

* **Os autores** adicionam um módulo de envio de arquivos baseado em equipe e um plano de avaliação a um curso e o publicam. Veja como adicionar um módulo com base em equipe.
* **Os professores** criam equipes para cada instância do curso e avaliam o envio de cada equipe. Veja como criar e gerenciar equipes.
* **Os alunos** trabalham com a equipe, enviam um arquivo para toda a equipe e exibem o resultado da avaliação. Veja como enviar em equipe.
* **Opcionalmente, os administradores** podem ativar a formação automática de equipe para a conta. Os envios para equipes funcionam sem ele, e os professores sempre podem criar equipes manualmente. Veja como ativar a formação automática de grupo.

## Onde se aplicam os envios de equipe

As equipes pertencem a uma instância do curso, não a um caminho de aprendizado ou certificação.

* Um curso baseado em equipe pode fazer parte de um caminho de aprendizado ou de uma certificação perpétua. As equipes são provenientes dos alunos inscritos na instância, independentemente da inscrição.
* Se um caminho de aprendizado tiver vários cursos com base em equipe, o professor gerenciará as equipes de cada curso separadamente.
* Um curso baseado em equipe não pode fazer parte de uma certificação recorrente.

## Como as equipes são formadas

Os professores criam equipes para cada instância do curso com base nos alunos inscritos nele. Um professor pode criar uma equipe de cada vez ou dividir os alunos não atribuídos em várias equipes de uma vez. Os professores podem editar equipes até que uma equipe envie seu primeiro arquivo, que bloqueia a equipe.

Opcionalmente, o Adobe Learning Manager pode criar equipes automaticamente antes que uma instância seja iniciada.

## Como funciona a formação automática de equipes

Os professores podem criar equipes manualmente. Se você deseja que o Adobe Learning Manager crie equipes para você, um administrador pode ativar o treinamento automático da equipe para a conta e os autores podem definir as regras de cada curso. O Adobe Learning Manager cria equipes para cada instância antes de começar. O recurso não faz nada, a menos que o curso tenha um módulo de envio de arquivos com base em equipe e a instância tenha uma data de início.

**Quando as equipes são criadas?**

* As equipes são criadas uma vez para cada instância, às 12:00h do dia do prazo de entrega, no fuso horário da instância. Com um prazo de entrega de 3 dias, as equipes são criadas às 12:00h, três dias antes da data de início.
* A criação ocorre antes de qualquer envio, não no momento do envio.
* Nenhum job de criação será executado se a instância não tiver data inicial ou se a data inicial for mais próxima do que o lead time. Em seguida, os professores criam equipes manualmente.
* Se a data de início for posterior, o trabalho será agendado novamente.

**Quais alunos estão incluídos?**

* Somente os alunos inscritos e que ainda não fazem parte de uma equipe quando o trabalho é executado.
* Os alunos que se inscreveram mais tarde permanecem sem atribuição até que um professor os adicione.

**Como os alunos são atribuídos**

* O Autor escolhe uma regra para o curso: **Membros por equipe** ou **Número de equipes**. O valor deve ser 1 ou superior.
* Uma equipe pode ter até 100 membros.
* **Membros por equipe:** defina o tamanho de cada equipe. O Adobe Learning Manager forma o máximo possível de equipes completas desse tamanho. Todos os alunos que não preenchem toda a equipe são restos.

  * Se as sobras forem metade de um time ou menos, cada um se junta a um time diferente. Essas equipes terminam em um aluno maior.
  * Se as sobras são mais de metade de um time, eles formam um time menor.
  * Se não houver alunos suficientes para formar uma única equipe completa, todos eles formam uma equipe.
  * Se algumas equipes já existirem e tiverem menos membros do que o tamanho definido, o Adobe Learning Manager as preencherá primeiro.

  Com um tamanho de equipe de cinco, um ou dois alunos restantes participam de equipes existentes. Três ou quatro alunos restantes formam uma nova equipe.

  | Alunos | Resultado com tamanho de equipe de 5 | Motivo |
  |---|---|---|
  | 25 | 5 equipes de 5 | Sem sobras. |
  | 27 | 3 equipes de 5 e 2 equipes de 6 | 2 sobras se juntam a duas equipes diferentes. |
  | 28 | 5 equipes de 5 e 1 equipe de 3 | 3 sobras são mais de metade de um time, então eles formam seu próprio time. |
  | 3 | 1 equipe de 3 | Poucos alunos para uma equipe completa. |

* **Número de equipes:** defina quantas equipes deseja. O Adobe Learning Manager divide os alunos da maneira mais uniforme possível, para que a maior equipe nunca seja mais de um aluno maior que o menor. Uma equipe nunca está vazia. Se houver menos alunos do que equipes, menos equipes serão criadas.

  | Alunos | Resultado com 5 equipes | Motivo |
  |---|---|---|
  | 25 | 5 equipes de 5 | Divide uniformemente. |
  | 23 | 3 equipes de 5 e 2 equipes de 4 | Os três alunos extras vão para três equipes diferentes. |
  | 3 | 3 equipes de 1 | Menos alunos do que equipes, portanto, apenas 3 equipes são criadas. |

**O que a formação automática não altera**

* Ele nunca move nem remove um aluno que já esteja em uma equipe.
* Isso não altera as equipes bloqueadas.
* Se todos já estão em uma equipe, nada acontece.
* As equipes que os professores criaram manualmente não são reagrupadas.

**Após a formação das equipes**

* Os professores podem renomear equipes, mover alunos, criar equipes e excluir equipes. Os alunos não podem alterar equipes.
* Equipes automáticas se comportam como as manuais. Qualquer membro pode enviar, o envio pertence à equipe e a avaliação do professor se aplica a cada membro.
* Uma equipe é bloqueada após seu primeiro envio. Ao cancelar o envio, ele é desbloqueado.

## Como a aprovação e a pontuação afetam a conclusão

O autor controla o que acontece após o envio de uma equipe.

* **A aprovação do revisor é necessária:** o professor deve aprovar ou rejeitar o envio. O módulo é concluído somente após a aprovação.
* **A aprovação do revisor não é necessária:** o módulo é concluído para cada membro da equipe assim que a equipe envia.

Para a pontuação, o autor escolhe a pontuação manual ou a pontuação baseada em critérios. Com a pontuação manual, o professor insere uma pontuação geral. Com a pontuação baseada em critérios, o sistema calcula a pontuação a partir dos pontos nas opções selecionadas.

## O que acontece quando um professor cancela o envio

Cancelar o envio permite que um professor envie um envio de volta para que a equipe possa enviar novamente. Por exemplo, uma equipe pode ter feito upload do arquivo errado ou um membro da equipe pode ter saído e a equipe precisa ser alterada. Um professor pode cancelar o envio somente enquanto o curso não estiver concluído para os membros da equipe.

O cancelamento do envio envolve o seguinte:

1. **O professor cancela o envio** e insere comentários. O módulo retorna ao estado de envio pendente e o grupo desbloqueia. Os membros da equipe recebem uma notificação e um email. Eles não veem o envio ou os comentários anteriores.
2. **O professor edita a equipe, se necessário.** Por exemplo, o professor remove um membro que saiu.
3. **Um membro da equipe carrega um novo arquivo.** Nada é reenviado automaticamente. O novo arquivo substitui o anterior.
4. **Um professor avalia o novo envio.** A nova avaliação substitui a anterior e o Adobe Learning Manager não mantém a avaliação anterior.
