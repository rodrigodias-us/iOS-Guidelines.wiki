# Instruments

Para fazer a análise de performance de aplicativos iOS, utilizamos o **Instruments**, ferramenta que já vem integrada e instalada junto com o Xcode desde a versão 3.0. Sua versão atual permite realizar análises em devices a partir do iOS 6.

O Instruments é uma ferramenta poderosa e complexa, mas o fluxo de utilização é sempre o mesmo independente do item a ser analisado. O que muda, são os pré-requisitos sobre os itens a serem analisados, como por exemplo: Para fazer analise de memória é preciso ter conhecimento sobre gerenciamento de memória e quais os tipos mais comuns de problemas.

![Fluxo de tabalho com o Instruments](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/instruments_0.png)

Aconselhamos que seja feita uma análise dos principais recursos (apresentados abaixo) sempre que novas features forem adicionadas ao projeto, como por exemplo ao final de cada ciclo de desenvolvimento, assim garantimos a qualidade do aplicativo e uma fácil identificação de quando surgir o problema.

### Como utilizar

Abra seu projeto no Xcode, selecione para fazer a build em um device e acesso o menu **Product** > **Profile** ou digite o atalho **Command + I**, o Instruments será aberto automaticamente bastando selecionar qual item deseja analisar. Lembre-se, os testes em Simuladores não são aconselhados, pois não apresentam resultados semelhantes aos devices.
 
 ![Instruments](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/instruments_1.png)
 
Abaixo apresentamos explicações de como analisar nossos aplicativos com 4 dos principais recursos do Instruments.

0. [Allocations](#Allocations)
0. [Leaks](#Leaks)
0. [Time Profile](#TimeProfile)
0. [Zombies](#Zombies)


## Allocations

A análise com **Allocations** auxilia para identificar referências de memória abandonadas, referencias que são mantidas na memória mas que não são mais utilizadas na aplicação. Esta análise depende muito do desenvolvedor, o Instruments não identifica a causa, apenas mostra ponteiros que podem não mais ser necessários. 

Para fazer a análise, iniciamos o Instruments selecionando a opção **Allocations** e pressione o botão Record ![](https://developer.apple.com/library/ios/documentation/DeveloperTools/Conceptual/InstrumentsUserGuide/Art/inline_record_button_2x.png).

1. Navegue pela aplicação, passando pelos passos em que deseja fazer a análise. Finalizando sempre no passo inicial (ex: Na mesma tela)

	![Allocations](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/instruments_2.png)
	
2. Clique no botão Mark Generation no painel Inspetor. Você verá uma bandeira identificando que foi gerado um Snapshot dos passos realizados. Se desejar, pode refazer os passos e gerar novas marcação para comparar.
3. Pressione o botão Stop ![](https://developer.apple.com/library/ios/documentation/DeveloperTools/Conceptual/InstrumentsUserGuide/Art/inline_stop_button_2x.png) quando estiver pronto para começar a análise.
4. Expanda a marcação que deseja analisar e navegue entre os objetos alocados, utilize o campo de busca para filtrar os objetos da sua aplicação.

	![Allocations](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/instruments_3.png)
	
5. Tente identificar uma alocação que não deveria mais ser exibida, por exemplo, uma tela que já foi desalocada.
6. Selecione o endereço de memória do objeto desejado e pressione **Command+3** para visualizar o stack trace responsável pela alocação desde objeto.
7. Clique no botão de Colapse ![](https://developer.apple.com/library/ios/documentation/DeveloperTools/Conceptual/InstrumentsUserGuide/Art/inline_hidesystemcalls_button_2x.png) para esconder as chamadas feitas pelo sistema, exibir somente as chamadas realizadas pela sua aplicação. Chamadas realizadas pelas suas classes são identificadas pelo ícone ![](https://developer.apple.com/library/ios/documentation/DeveloperTools/Conceptual/InstrumentsUserGuide/Art/inline_usercode_icon_2x.png).
8. De um duplo clique no método que deseja analisar e caso deseje fazer uma alteração no código, clique no icone do Xcode para abrir o arquivo para edição.
9. Em alguns casos, não é possível identificar pelo Instruments, onde esta sendo feita a chamada dos objetos, para esses casos você precisará fazer uma análise minuciosa do seu código para identificar o que pode estar segurando a referência para essa classe. Os casos mais comuns são gerados por *Retain Cycle*, referências fortes trocadas, causadas, por exemplo, por um delegate declarado como strong.


## Leaks

O **Leaks** é um complemento do **Allocations**. Com a finalidade de mensurar o uso de memória utilizada para alocar objetos que não são mais referenciados ou localizáveis.

1. Na tela de *Profiling Template* selecione a opção Leaks. ![Leaks on Porfiling Template](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/instruments_6.png)

2. Clique no botão Record ![](https://developer.apple.com/library/ios/documentation/DeveloperTools/Conceptual/InstrumentsUserGuide/Art/inline_record_button_2x.png) ou pressione **Command+R**.

3. Use sua app normalmente.

4. Irá aparecer linhas vermelhas no momento que apareceu o leak. ![](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/instruments_7.png)

5. É interessante usar a opção **Call Tree** para que possamos melhor visualizar os métodos de chamada até o ponto que ocorre o leak. ![](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/instruments_8.png)

6. Por fim podemos selecionar as opções *Invert Call Tree*, que permitirá visualizarmos facilmente o método onde está o leak logo de cara, e *Hide System Libraries* que ocultará os possíveis leaks dos frameworks nativo. ![](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/instruments_10.png)


## Time Profiler

O **Time Profiler** tem como objetivo mapear o uso do core e threads. Com essa ferramenta é possível identificar a carga em determinada thread além de identificar facilmente qual função está sobrecarregando a CPU. Resumindo, esse template te ajuda a identificar quão bem você está utilizando os multiplos cores, threads e outros recursos.

1. Na tela de *Profiling Template* selecione a opção *Time Profiler*. ![Time Profiler](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/instruments_11.png)

2. Clique no botão Record ![Time Profiler](https://developer.apple.com/library/ios/documentation/DeveloperTools/Conceptual/InstrumentsUserGuide/Art/inline_record_button_2x.png) ou pressione **Command+R**.

3. Use sua app normalmente.

4. Nesse momento já será possível identificar os processos que consomem maior processamento.

5. Para facilitar a identificação dos processos que exigem mais da CPU é interessante marcar as opções *Separated By Thread*, *Invert Call Tree*, *Hide System Libraries* and *Top Functions*. ![](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/instruments_12.png)


## Zombies

Zombies auxilia na identificação de chamadas para objetos depois de serem desalocados. Para identificar zombies em nosso código, nós precisamos fazer uma configuração no nosso projeto antes de abrir o Instruments.

1. Precisamos habilitar nosso projeto para identificar NSZombie.
	
	- Editar Scheme
	![Zombie](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/instruments_4.png)
	
	- Marcar a opção "Enable Zombie Objects"
	![Zombie](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/instruments_5.png)
	
2. Abra o Instrument, selecione a opção **Zombies** e pressione o botão Record ![](https://developer.apple.com/library/ios/documentation/DeveloperTools/Conceptual/InstrumentsUserGuide/Art/inline_record_button_2x.png).

3. Navegue normalmente pela sua aplicação. Caso algum mensagem seja enviada para um objeto desalocado, uma mensagem Zombie será exibida.
4. Selecione a seta ![](https://developer.apple.com/library/ios/documentation/DeveloperTools/Conceptual/InstrumentsUserGuide/Art/icon_detail_pane_gotoarrow_2x.png) próxima ao endereço de memória da zombie para ver o histórico de memória do objeto zombie no painel de detalhes, junto com seu contador de referências e as chamadas de métodos.
5. Selecione um evento Zombie ou qualquer outro evento que deseje investigar no painel de detalhes.
6. Pressione **Command+3** para visualizar o stack trace responsável evento selecionado.
7. Clique no botão de Colapse ![](https://developer.apple.com/library/ios/documentation/DeveloperTools/Conceptual/InstrumentsUserGuide/Art/inline_hidesystemcalls_button_2x.png) para esconder as chamadas feitas pelo sistema, exibir somente as chamadas realizadas pela sua aplicação. Chamadas realizadas pelas suas classes são identificadas pelo ícone ![](https://developer.apple.com/library/ios/documentation/DeveloperTools/Conceptual/InstrumentsUserGuide/Art/inline_usercode_icon_2x.png).
8. De um duplo clique no método que deseja analisar e caso deseje fazer uma alteração no código, clique no ícone do Xcode para abrir o arquivo para edição.

Mesmo com o Instruments ajudando a identificar zombies, você ainda vai precisar olhar cuidadosamente para o seu código para identificar e resolver um problema de zombie. Abaixo os principais cenários que podem causa referências zombies:

- Tentar desalocar um objeto que que já desalocado ou ou auto-desalocado.
- Um objeto que deveria ter sua referência incrementada em +1 mas não foi.
- Chamada feito para um objeto depois do mesmo ser desalocado.
