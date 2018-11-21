# Desenho Arquitetural

Esse documento apresenta um modelo de arquitetura baseado em MVC, porém customizado para atender o desenvolvimento mobile em Objective-C.

No iOS, tanto em Objective-C quanto em Swift, as divisões em camada é apenas lógica, sendo separadas em grupos no XCode, podendo também ser separada fisicamente no repositório do seu projeto, sendo isso uma boa prática. No entanto é necessário disciplina por parte dos desenvolvedores, pois como o XCode não gera automaticamente um novo folder para cada grupo criado, precisamos criá-las sempre que um novo grupo for adicionado. Existem ferramentas que auxiliam nesse processo de criação da estrutura de folders no XCode como o [**synx**](https://github.com/venmo/synx)

A comunicação entre as camadas pode ser realizada utilizando Delegates ou Blocks como callbacks.

## Camadas
Separemos as principais camadas e suas responsabilidades:


**Modelo proposto**
![image alt text](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/desenhoarquitetural_6.png)


1. **View**

	A camada de view é um objeto na aplicação ao qual os usuários conseguem visualizar. Um view object sabe como se exibir na tela e pode responder às ações dos usuários.

	Ela será responsável por todo a parte de UI, captura de eventos e gestos do usuário, animações e componentes customizados. Aqui também estão as views de nossas controllers, assim como os IBOutlets.

	**Nomenclatura:** CITBuyListView, CITShoppingCartView. Como demonstrado nos exemplos a nomenclatura das classes dessa camada deve ser o prefixo do projeto + nome da tela que ela irá renderizar + sufixo View.

0. **Controller**

	Um controller object atua como um intermediário entre um ou mais dos view objects de um aplicativo e seus managers. Controller objects são, portanto, um canal através do qual view objects são notificados sobre mudanças no modelo e vice-versa. 
	
	A camada de controller também será responsável pelo controle de fluxo da aplicação ([UIStoryboradSegue](https://developer.apple.com/library/prerelease/ios/documentation/UIKit/Reference/UIStoryboardSegue_Class/index.html)), por validações e por escutar os eventos (IBActions). Implementará protocolos referentes aos componentes de UI, como por exemplo, UITableViewDataSource ou Delegate.
	
	Acessos diretos aos componentes de UI devem ser evitados. Para isso acessamos a Camada de View.

	**Nomenclatura:** CITBuyListController, CITShoppingCartController. Como demonstrado nos exemplos a nomenclatura das classes dessa camada deve ser o prefixo do projeto + nome da tela que irá controlar + sufixo Controller.

0. **Manager**

	Essa camada é responsável por controlar todo o fluxo de requisições. Se comunica diretamente com Controller e Business, podendo conter uma instancia de [NSOperationQueue](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/NSOperationQueue_class/) para controlar operações assíncronas e toda a facilidade de poder cancelar uma operação, pausar, estabelecer relação de dependência entre operações.

	Utilizamos um manager por controller.

	**Nomenclatura:** CITBuyListManager, CITShoppingCartManager. Como demonstrado nos exemplos a nomenclatura das classes dessa camada deve ser o prefixo do projeto + nome do módulo o qual ela é responsável + sufixo Manager.

0. **Business**

	Herdando de NSObject ela se propõe a concentrar toda a regra de negócio do cliente. O ideal, assim como nas outras camadas, é que os métodos sejam curtos e objetivos e essa camada deverá se comunicar apenas com as camadas manager e provider.

	**Nomenclatura:** CITBuyListBO, CITShoppingCartBO. Como demonstrado nos exemplos a nomenclatura das classes dessa camada deve ser o prefixo do projeto + nome do módulo que ela irá validar + sufixo BO que representa Business Object.

0. **Provider**

	O provider é responsável pela abstração das camadas da aplicação com as fontes de dados e 3rd libraries, fortemente baseado no design pattern Facade, garante assim, manutenabilidade e flexibilidade.

	O ideal é que tenhamos um provider por propósito, por exemplo: Em um app que temos integração com redes sociais poderíamos tranquilamente ter um provider que possuiria os métodos "authenticate", "post", "friendsList" e dessa forma caso precisássemos substituir a rede social por outra, o impacto seria mínimo pois alteraríamos somente o provider as demais camadas esperariam o mesmo retorno e continuariam chamando a mesma assinatura de método.

	![image alt text](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/desenhoarquitetural_3.gif)

	Ou em algum cenário mais complexo no qual a library não seria substituída, mas sim acrescentada de modo que o provider utilize recursos de duas, três, quatro…n libraries ao longo do ciclo de uso da app.

	Nesse caso nosso provider, além do Facade pattern, também precisaria do Strategy pattern.

	![image alt text](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/desenhoarquitetural_4.png)

	**Nomenclatura:** CITDataBaseProvider, CITBackendProvider. Como demonstrado nos exemplos a nomenclatura das classes dessa camada deve ser o prefixo do projeto + nome do módulo que ela irá validar + sufixo Provider.




Além do nosso esquema de camadas, temos ainda pacotes auxiliares, que englobam:

1. **Model**

	Objetos de modelo encapsulam dados específicos para um aplicativo e define a lógica que manipula e processa os dados. 
	A camada irá conter os objetos das entidades de seu aplicativo.

	**Nomenclatura:** CITCustomer, CITUser. Como demonstrado nos exemplos a nomenclatura das classes dessa camada deve ser o prefixo do projeto + nome da entidade.

0. **Infrastructure**

	* **Messages**

		Essa camada tem como propósito centralizar todos os textos de mensagem da app e abstrair ao máximo todos os mecanismos de mensagens que a app venha a utilizar, seja banner, alert, tooltip.

		![image alt text](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/desenhoarquitetural_5.png)

	* **Logging**

		A camada de logging também está presente na layer de infrastructure.

	**Nomenclatura:** CITLog, CITAppConfiguration. Como demonstrado nos exemplos a nomenclatura das classes dessa camada deve ser o prefixo do projeto + nome do recurso.

0. **Security**

	Na camada de segurança ficarão todos os algorítmos necessários para garantir o sigilo dos dados. Alguns desses mecanismos são: Keychain, RC4, NSKeyedArchive, SQLCipher.

	**Nomenclatura:** CITKeychain, CITSQLCipher. Como demonstrado nos exemplos a nomenclatura das classes dessa camada deve ser o prefixo do projeto + nome do recurso.