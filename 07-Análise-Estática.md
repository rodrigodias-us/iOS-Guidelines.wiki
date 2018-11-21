## OBJECTIVE-CLEAN

[**Objective-Clean**](http://objclean.com/index.php) é uma ferramenta de code style para projetos *Objective-C* com integração ao Xcode, de fácil configuração e utilização. Ela faz ajustes simples automaticamente e os mais complexos são avisados ao desenvolvedor por meio de warnings e erros, dependendo da configuração escolhida pelo time.

Por ser executada em tempo de desenvolvimento, toda vez que o desenvolvedor buildar seu projeto, sem prejudicar a performance e tempo de build, temos várias vantagens, sendo as principais:
	
* Ajuda a todos do time para que sigam, mesmo que com backgrounds diferentes, o mesmo padrão de desenvolvimento sem dificuldades.
* Poupa tempo de code review, deixam essa tarefa somente para análise da lógica implementada.
* Quando novos membros entrarem no time durante o decorrer do projeto, ele já vai se adaptar ao processo de desenvolvimento do time de forma automática, sem precisar decorar o padrão do time.

### Configuração

1. O primeiro passo é a instalação do software, que pode ser feito através da [**Mac App Store**](https://itunes.apple.com/us/app/objective-clean/id713910413?ls=1&mt=12) ou direto pelo [**site**](http://objclean.com/mac.php). Existem 3 valores: Individual $9.99 (USD), Site License: $150.00 (USD) e Multi-Site License: $250.00 (USD), sendo as duas últimas opções compradas enviando uma transferencia via PayPal para a conta: support@objclean.com.

2. O próximo passo é selecionar quais as regras desejadas, temos um arquivo já criado com as regras adotadas na arquitetura de referência iOS que pode ser encontrada [aqui](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/ReferenceApplication/ReferenceApplication/StyleSettings.plist), caso o time queira escolher suas próprias regras, é possível responder um [survey online](http://objclean.com/survey.php) bem intuitivo e depois fazer o download do arquivo, existe também duas opções que estão disponíveis dentro da app, uma com as regras seguindo o code style do StackOverflow ou outra com regras mais adotadas pelos usuários da plataforma. Após ter o arquivo (.plist) finalizado, temos que adicioná-lo ao nosso projeto, basta adicionar como fazemos com uma imagem, um audio, etc.

3. Agora precisamos abrir a app e fazer algumas configurações.

	![Objective-Clean App](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/objeclean_0.png)
	
	Arrastamos nosso arquivo **.xcodeproj** para a area indica no aplicativo, podemos escolher quais Prefixos devem ser considerados e/ou excluídos da análise e também indicar uma pasta para não ser considerada. Feito isso basta clicar em **Install Run Script**. Nesse passo o nosso projeto é configurado para sempre que for feito um Run da aplicação, o script do Objective-Clean seja rodado e indique quais linhas precisão ser corrigidas. Os indicativos são bem descritivos e aparecem no arquivo e linha correspondente.
	
	![Objective-Clean App](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/objeclean_1.png)
	
	É importante lembrar que caso estejam utilizando um workspace, esse processo precisa ser feito com todos os *projects* desejados e não com o arquivo **.xcworkspace**.
	
	
Existe também para [**Swift**](http://www.swiftcleanapp.com/), que funciona exatamente igual, mas é preciso instar outra app e fazer um novo pagamento.


## Clang

O [**Clang**](http://clang.llvm.org/) é uma interface para o LLVM, compilador utilizado pelo Xcode em projetos iOS. Ela permite interpretar e analisar os warnings identificados pelo compilador de uma maneira mais amigável. Desde a versão 3.2 do Xcode, o Clang já vem totalmente integrado, não necessitando nenhuma instalação ou configuração extra. Vale lembrar que ele vale somente análise de linguagem baseadas em C, então não funcionará para analisar códigos em Swift caso tenho em seu projeto.

Alguns dos itens analisados

* Falhas de lógica, como acessar variáveis não inicializadas ou referenciando os ponteiros nulos

* Falhas de gerenciamento de memória, como vazamento de memória alocada

* Variável não utilizada

A lista completa de itens contemplados pode ser encontrada no diretório `lib/StaticAnalyzer/Checkers`, dentro da pasta do Clang.

### Analisando nosso código

A analise é feita por meio de 5 passos

0. Primeiro, precisamos rodamos o Clang, selecione: Product > Analyze.

	![](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/static_analysis_0.png)

0. Após receber a mensagem de Build Succeeded, no menu esquerdo, selecionamos o 4º item, chamado Issue Navigator, serão exibidas logo abaixo todas as issues encontradas.

	![](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/static_analysis_1.png)
	
0. Após selecionado o item desejado, clique na linha correspondente no editor de código. Será exibido o fluxo de execução com as respectivas mensagens para cada passo executado.

	![](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/static_analysis_2.png)
	
0. Após selecionada a linha do problema indicada pelo Clang, você verá que aparecerá a "Analysis Result Bar" logo acima do editor de código. Navegue entre os itens dela para estudar e entender o fluxo que esta gerando a falha.

	![](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/static_analysis_3.png)

0. Entendido o problema, edite seu código para corrigir a falha.


Para garantir a qualidade do seu código é aconselhável fazer a analise com uma certa frequência.

Vale lembrar que caso nenhum item seja apontado durante a análise estática, não significa que não existam falhas em seu código, porque nem todos os casos são identificados pela ferramenta.


## FAUX PAS


O [Faux Pas](http://fauxpasapp.com/) é uma ferramenta que inspeciona o seu projeto Xcode como um todo, e tenta achar erros comuns: possiveis bugs, má prática de programação, manutabilidade ou code style.

Enquanto o compilador Clang e sua análise estática apenas olham para o seu código, e o Xcode apenas inspeciona algumas partes do projeto, o Faux Pas inspecionar tudo isso junto:

1. Code
1. Project configuration (e.g. build settings)
1. Interface Builder files
1. Static assets (e.g. images)
1. Version control


### Instalação

É possivel realizar o download diretamente pelo [site](http://fauxpasapp.com/try/) ou instalar via CLI.

Para instalar o Faux Pas via CLI é necessário instalar o Homebrew:

` $ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

E o Brew Cask 

` $ brew tap caskroom/cask`

E executar a instalação pelo Brew Cask

` $ brew cask install fauxpas`


### Uso local

Abra o aplicativo e selecione o seu **.xcodeproj**. 

![](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/fauxpas_1.png)

Em **Options** é possível cuspomizar algumas informações. Atualize o **.workspace** e **scheme** caso voce esteja usando um workspace ao invez de xcodeproj.

Tembém é possvível adicionar arquivos para serem ignorados nas validaçães atrevés de regex, prefixo ou um grupo inteiro.

Selecione o Target e o Build Configuration desejado e selecione as regras que deseja aplicar para a análise.

Existem grupos de regras pré-definidos

![](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/fauxpas_2.png)

Utilizamos o grupo **Recommended**

![](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/fauxpas_3.png)

A análise é exibida na tela, onde é possível checar o tipo e a severidade do problema e também ser redirecionado para linha do erro ao clicar sobre ele. Também é exibida a descrição da issue e em alguns casos até artigos relacionados ao problema.

![](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/fauxpas_4.png)

É possivel exportar a análise clicando no botão a baixo, os formatos de exportação são .plist ou .json.

![](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/fauxpas_5.png)

### Integração com Jenkins

[FauxPas Jenkins Plugin](https://github.com/FauxPasApp/fauxpas-jenkins-plugin)

O Faux Pas possui um plugin próprio para o Jenkins, ajudando na configuração das builds.

#### Instalação

 O Plugin não está disponivel no repositório do Jenkins, então é necessário instalar o arquivo .hpi (encontrado na pasta **dist**) através de Manage Jenkins > Manage Plugins > Advanced > Upload Plugin.
 
 ![](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/fauxpas_ci_0.png)
 
Também é necessário instalar o Command Line Tools para integração, basta executar

` /Applications/FauxPas.app/Contents/Resources/install-cli-tools`

#### Configuração 

Basta configurar um step do **Faux Pas** em sua build

![](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/fauxpas_ci_1.png)

Para visualizar o diagnostico insira um post-build step **Publish Faux Pas checking results**

![](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/fauxpas_ci_2.png)

É possivel acessar o diagnostico atravez da página  **Faux Pas Diagnostics Trend** disponbilizada na home da sua Build no Jenkins.

 
### Licença

O uso do Faux Pas requer uma organization licença por desenvolvedor que possui acesso a ferramenta. 
Mesmo se ele estiver instalado em um servidor de CI, por exemplo, é necessária uma licença por colaborador que possui acesso ao ambiente de CI.

Mais informações sobre as licenças [aqui](http://fauxpasapp.com/buy/).