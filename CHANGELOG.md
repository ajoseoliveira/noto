# Histórico de mudanças do Noto

Aqui ficam as mudanças de cada versão que você pode notar ao usar o Noto, da mais nova para a mais antiga.

Cada versão é um título no formato `## [X.Y.Z] — AAAA-MM-DD`. Uma versão que ainda não foi publicada leva `não publicada` no lugar da data.

## [0.3.0] — 2026-12-05

- **Projeto de trabalho, com quadro.** No cabeçalho de um projeto, o botão **Projeto de trabalho** troca a lista por um quadro com quatro colunas: **A fazer**, **Fazendo**, **Em revisão** e **Feito**. Você move as tarefas arrastando com o mouse ou pelo teclado, com os botões de cada cartão, e cada movimento tem **Desfazer**. A barra lateral mostra quantas tarefas de cada projeto esperam em **Em revisão**. Só você marca **Feito**, e o agente do Noto não vê nem mexe nesses projetos. Desligar o botão volta à lista sem perder nada.
- **Tarefa de erro.** No painel de uma tarefa do quadro, **Marcar como tarefa de erro** abre três campos de texto: **O que aconteceu**, **O que era para acontecer** e **Como repetir**. **Voltar para tarefa comum** tira a marca e, se havia texto, o **Desfazer** o devolve.
- **Histórico da tarefa, com quem fez cada coisa.** O painel de cada tarefa do quadro tem a seção **Histórico**: o que aconteceu com ela, em ordem, e quem fez (você, um agente ou alguém no GitHub). Ao aprovar ou devolver uma tarefa pelo painel, com **Aprovar e marcar Feito** ou **Devolver para A fazer**, você pode deixar um comentário, que entra no histórico. Se um agente mexer no Noto depois de uma ação sua, o **Desfazer** dela deixa de valer, e o Noto avisa que nada mudou.
- **Projetos abertos a agentes.** Dá para ligar um agente de programação do seu computador ao Noto. Você escolhe quais projetos de trabalho ficam **Aberto a agentes**; todo projeto começa fechado, e a **Chave geral**, em **Ajustes › Agentes**, começa desligada e corta de uma vez o acesso de todos os agentes do seu computador. O agente lê e pega as tarefas desses projetos, comenta, marca as subtarefas que entregou nas tarefas que pegou e manda para **Em revisão**; notas, memória e as outras tarefas nunca ficam à vista dele.
- **Ponte com as Issues do GitHub.** Em **Ajustes › Agentes**, no bloco **Ponte com o GitHub**, você conecta um repositório privado seu; repositório público é recusado. No painel de uma tarefa do quadro, **Enviar ao GitHub** manda aquela tarefa como Issue, uma de cada vez; mudanças feitas depois do envio não vão ao GitHub. O que acontecer lá (comentário, solicitação de mudança ligada, Issue fechada ou reaberta) aparece no **Histórico** da tarefa, sozinho a cada 15 minutos com o Noto aberto ou na hora com **Ver retorno agora**. Uma Issue fechada leva a tarefa para **Em revisão**, nunca para **Feito**. A ponte não depende da chave geral: ela se desliga no próprio bloco.
- **O Noto na barra de tarefas.** Cópias de teste ou de desenvolvimento do Noto usam uma identidade própria no Windows e não se agrupam mais com o Noto instalado na barra de tarefas.
- **Se você voltar para a 0.2.4.** Na 0.3.0, restaurar uma cópia nunca abre um projeto que está fechado. A 0.2.4 não conhece essa regra: se você restaurar nela uma cópia feita na 0.3.0, os projetos abertos a agentes na cópia voltam abertos quando você atualizar de novo.

## [0.2.4] — 2026-12-02

- **Subtarefa que não some mais.** Se uma tarefa tinha uma subtarefa em outro projeto e o projeto da tarefa foi excluído, aplicar ou desfazer uma mudança do agente apagava essa subtarefa, e o **Desfazer** não a devolvia. Agora ela fica, com as subtarefas dela. Se o agente a excluir, o **Desfazer** a devolve.

## [0.2.3] — 2026-12-01

- **Cara nova.** O Noto ganhou uma identidade visual própria: cores novas no tema claro e no escuro, as letras da família Noto e um ícone novo, que também aparece na bandeja do Windows, nos dois temas. A página de download acompanha o visual novo.
- **Subtarefas de tarefas que se repetem.** Ao concluir uma tarefa que se repete, as subtarefas dela abrem de novo para a próxima vez, com a mesma data e o mesmo lembrete que tinham. O aviso diz **As subtarefas abriram de novo** (ou **A subtarefa abriu de novo**), e o **Desfazer** devolve tudo como estava. O mesmo vale quando o agente conclui a tarefa por você.
- **Origem clicável.** No painel da tarefa, a **Origem** virou um botão: ele abre a nota de onde a tarefa veio no Cérebro, a partir do começo, para ler. Se a nota tiver sido apagada ou mudado de nome, aparece um aviso curto e você continua na tarefa.
- **Tarefas ligadas.** O painel da nota mostra as **Tarefas ligadas** a ela, com o estado de cada uma (atrasada, aberta ou concluída). Um toque abre a tarefa.

## [0.2.2] — 2026-11-27

- **Anotar com a tecla N.** Em qualquer tela, com o cursor fora de um campo de texto, aperte **N**, escreva e aperte **Ctrl+Enter** (ou o botão **Anotar**): o texto entra no fim da página de hoje do Cérebro, com a hora, sem mexer no que já estava lá, e o Noto confirma com o aviso **Anotado na página de hoje**. Se você fechar a folha no meio, o que escreveu continua guardado.
- **Início do Cérebro.** O Cérebro tem uma página **Início do Cérebro**, na lista de notas, com a página de hoje, as notas **Recentes**, as **Notas soltas**, os **Mapas** e as **Perguntas em aberto**.
- **Lista e busca de notas.** A lista agrupa as notas em **Recentes**, **Mapas**, **Todas as notas** e **Dias**. A busca põe primeiro a nota com o nome igual ao que você digitou e mostra um trecho com o termo em destaque. O filtro por etiqueta virou uma pílula ao lado do campo de busca.
- **Painel da nota e mapa.** O painel **Conexões** mostra **Citada por** e **Esta nota cita**. No mapa (**Explorar conexões**), as notas soltas aparecem com o nome, e a busca e o filtro de etiqueta destacam as notas que combinam.
- **Revisar.** **Concluídas**, **Progresso** e **Metas** saíram da barra lateral e viraram um item só, **Revisar**: a sequência de dias, as **Metas do trimestre** (dizendo se você está **No ritmo** ou **Atrás do ritmo**), o que você concluiu nos últimos 7 dias, uma a uma, e o foco. As páginas **Concluídas** e **Metas** continuam, a um clique de lá (**Ver todas as concluídas** e **Ver as metas**). O botão **Fazer a revisão da semana com o Noto**, que precisa de uma IA conectada, abre uma conversa com o pedido pronto; ele só é enviado se você enviar.
- **Editar uma nota sem perder texto.** Se uma nota mudar por fora enquanto você escreve, você escolhe **Ficar com o meu**, **Ficar com a de fora** ou **Comparar**. Com **Ficar com o meu**, a versão de fora é guardada antes numa nota à parte, com o nome do original; se o Noto não conseguir guardá-la, ele avisa. Se ela foi guardada e o seu texto não pôde ser gravado, ou se a nota mudou de novo, a mensagem diz em que nota a versão de fora ficou, e o seu texto continua na tela.
- **Painel da tarefa.** As subtarefas e o **Quando** vêm primeiro; **+ Lembrete** e **+ Repetir** só abrem quando você precisa. **Projeto** e **Meta** ocupam a linha inteira.
- **Agenda, conversas e tutorial.** Em **Ajustes › Agenda**, o passo a passo para achar o endereço vem antes do campo, e **Atualizar agora** (**Atualizar todas**, com mais de uma agenda) fica no cartão de cada agenda, que cabe inteiro na coluna, mesmo em janela estreita. A lista de conversas vira gaveta em janelas mais estreitas, e o tutorial só cita botões que existem.

## [0.2.1] — 2026-11-27

- Nenhuma mudança para quem usa. Esta versão existe só para conferir que o aviso de atualização funciona.

## [0.2.0] — 2026-11-27

- O Noto tem uma página para baixar o instalador, em português e em inglês.
- O Noto avisa quando há uma versão nova, com dois botões: **Atualizar agora** e **Depois**. Ele nunca baixa nem instala nada sem você pedir.
- Para saber se há versão nova, o Noto consulta o GitHub. Nada do que você escreve vai junto.
- Há uma licença de uso: você pode baixar e usar o Noto de graça; todos os direitos reservados.
- O README e o guia de instalação são públicos, em português e em inglês.
