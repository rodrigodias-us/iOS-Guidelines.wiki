# Building 

### Build Configuration

Build Configuration é uma camada adicional sobre as Build Settings de um Target, onde são especificadas informações como Cetificacados à serem utilizados e até, por exemplo, otimizações em tempo de compilação para debugging quando em Development. Por padrão todo novo projeto já vem com as opções Debug e Release, já configuradas e indicadas pela Apple para Development e App Store/In-house distribution, respectivamente.

![image alt text](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/building_0.png)

### Targets 

Targets permitem que você tenha configurações específicas para cada ambiente.

Um target especifíca um produto e contém instruções para construí-lo a partir de um conjunto de arquivos em um projeto ou workspace. Um target é referente a um único produto, porém os source files podem ser compartilhados entre os múltiplos targets que um projeto possa ter.

Recomendamos targets para facilitar na separação e fácil configuração do ambiente de CI para gerar build para cada ambiente visto que as sessões de build settings, capabilities, build phases e o plist são exclusivas para cada target.

![image alt text](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/building_1.png)

### Criando Targets

O ideal é duplicar o target já existente e então apenas renomear o novo target para algo que faça sentido, geralmente colocamos o NomeDoProjeto+ambiente.

![image alt text](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/building_2.png)

### Schemes

Schemes definem basicamente o que acontece quando clicamos em Run, Test, Profile, Analyze ou Archive. Contem informações como Targets a serem executados, build configuration e launch arguments.

Você pode ter quantos schemes você quiser, mas somente um estará ativo por vez, até mesmo porque esse será o scheme que será utilizar para executar o app, seja o destino o hardware ou o simulador.

É recomendado que se tenha um schema por target de ambiente criado.

![image alt text](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/building_3.png)

### Plist

Cada Target possui o seu plist, ele contém informações como bundle identifier, nome do aplicativo e versão. É também um ótimo lugar para manter configurações exclusivas do target.

![image alt text](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/building_4.png)

Esse sessão é apenas um overview deste tópico, para mais informações veje a documentação oficial aqui: [iOS Developer Library: Xcode Concepts](https://developer.apple.com/library/ios/featuredarticles/XcodeConcepts)


# Logging

1. **NSLog**

	Nativo disponível no Foundation Framework.
Somente output no debug console. Sempre ter um controle para não deixar logs importantes na build de production.

	```objective-c
	#ifdef DEBUG
	#   define DLog(fmt, ...) NSLog((@"%s [Line %d] " fmt), __PRETTY_FUNCTION__, __LINE__, ##__VA_ARGS__)
	#else
	#   define DLog(...)
	#endif
	
	// ALog always displays output regardless of the DEBUG setting
	#define ALog(fmt, ...) NSLog((@"%s [Line %d] " fmt), __PRETTY_FUNCTION__, __LINE__, ##__VA_ARGS__)
	```

	Para mais informação, consulte a documentação oficial da Apple [**aqui**](https://developer.apple.com/library/mac/documentation/Cocoa/Reference/Foundation/Miscellaneous/Foundation_Functions/#//apple_ref/c/func/NSLog).
	
0. **CocoaLumberjack**

	CocoaLumberjack é framework de loggin rápido, simples e flexível, onde podemos definir onde queremos os logs, podendo escolher mais de um destino, até mesmo salvar em arquivos para posterior envio para um server. Pode ser instalado via Cocoapods.

	* Criando Loggers
	
		```objective-c
		[DDLog addLogger:[DDTTYLogger sharedInstance]]; // TTY = Xcode console
		[DDLog addLogger:[DDASLLogger sharedInstance]]; // ASL = Apple System Logs
		
		DDFileLogger *fileLogger = [[DDFileLogger alloc] init]; // File Logger
		fileLogger.rollingFrequency = 60 * 60 * 24; // 24 hour rolling
		fileLogger.logFileManager.maximumNumberOfLogFiles = 7;
		[DDLog addLogger:fileLogger];
		```

	* Opções de log
	
		```objective-c
		DDLogVerbose(@"Verbose");
		DDLogDebug(@"Debug");
		DDLogInfo(@"Info");
		DDLogWarn(@"Warn");
		DDLogError(@"Error");		
		```
		
	* Setando o nível de log
	
		* Por ambiente
		
			```objective-c
			#ifdef DEBUG
			  static const DDLogLevel ddLogLevel = DDLogLevelVerbose;
			#else
			  static const DDLogLevel ddLogLevel = DDLogLevelWarn;
			#endif
			```

		* Por Logger
		
			```objective-c
			[DDLog addLogger:[DDASLLogger sharedInstance] withLevel:DDLogLevelInfo];
			[DDLog addLogger:[DDTTYLogger sharedInstance] withLevel:DDLogLevelDebug];
			```
	
	**Notes:** Para simplificar a utilização através de todo o projeto, coloque o import do framework no arquivo de Precompiled Header. Mas atenção porque nos novos Xcode projects os aquivos *pch* não são criados automaticamente, você terá que adiciona-lo manualmente.
	
	Para mais informação, consulte a documentação e exemplos no github do projeto [**aqui**](https://github.com/CocoaLumberjack/CocoaLumberjack).
	
0. **Answers**

	Utilizar o *Answers* permite um acompanhamento remoto em real-time da sua aplicação, entedendo melhor o comportamento do usuário dentro.
	
	* Events
		
		Permite rastrear ações e eventos da aplicação, podem aproveitar os eventos já implementedos pelo framework, como Sign Up, Log in, Share, Search e podendo também criar seus próprios eventos customizados.
		
		```objective-c
		[Answers logSignUpWithMethod:@"Digits"
                      success:@YES
                      customAttributes:@{}];
       
       [Answers logShareWithMethod:@"Twitter"
                      contentName:@"Answers named #2 in Mobile Analytics"
                      contentType:@"tweet"
                      contentId:@601072000245858305
                      customAttributes:@{}];
                      
       [Answers logSearchWithQuery:@"mobile analytics"
                      customAttributes:@{}];
		```
		
	* Metrics
		
		Answers SDK coleta automaticamente várias informações importantes sobre a aplicação.
		
		![image alt text](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/logging_0.png)

	Para mais informação, consulte a documentação oficial do Answers no ste do Fabric clicando [**aqui**](https://docs.fabric.io/ios/answers/index.html)


# Push Notifications

O mecanismo de push é muito utilizado para propagar informação a partir de um servidor, alguns exemplos de uso seriam: um novo comentário na rede social, uma nova mensagem no chat, algum relatório o qual o processamento foi concluído no servidor. E todos esses casos quando você deseja realmente garantir a entrega ao usuário, mesmo que o app não esteja em execução ou nem sequer em background. Dois pontos de atenção são: a conexão a internet é fundamental para receber essa notificação e é necessário habilitar o mecanismo de push notification no certificado de sua app.

1. **A Remote Notification and Its Path**

	* Apple Push Notification service é responsável por transportar e entregar uma remote notification de um determinado provider a um determinado device. A notificação é uma curta mensagem constituída por duas partes de dado: o device token e o payload. O device token é análogo ao número de telefone; ele contém informações que permitem a APNs para localizar cada device para um client app instalado. O payload é uma JSON-defined que especifica como o usuário de uma app no device irá ser alertado.

		

		![image alt text](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/push_0.png)
		Figure 1  Pushing a remote notification from a provider to a client app

	

		![image alt text](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/push_1.png)
		Figure 2  Pushing remote notifications from multiple providers to multiple devices

0. **Service-to-Device Connection Trust**

	* Estabelece a identidade de um dispositivo de conexão através TLS peer-to-peer authentication

	![image alt text](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/push_2.png)

0. **Provider-to-Service Connection Trust**

	* A conexão segura entre o provider e APNs é também estabelecida através deTLS peer-to-peer authentication.

	![image alt text](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/push_3.png)

0. **Token Generation and Dispersal**

	A app precisa se registrar para receber remote notifications. Isso geralmente acontece logo após abrir o app pela primeira vez, pois no método *didFinishLaunchingWithOptions *colocamos o seguinte código para tal propósito.

	```objective-c
	[[UIApplication sharedApplication] registerUserNotificationSettings:[UIUserNotificationSettings settingsForTypes:(UIUserNotificationTypeBadge | UIUserNotificationTypeAlert | UIUserNotificationTypeSound) categories:nil]];
	[[UIApplication sharedApplication] registerForRemoteNotifications];
	```

	Esse trecho de código permite o funcionamento ilustrado abaixo:

	![image alt text](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/push_5.png)

	O token gerado chegará no seguinte método, que também deve ser implementado.

	```objective-c
	- (void)application:(UIApplication *)application didRegisterForRemoteNotificationsWithDeviceToken:(nonnull NSData *)deviceToken {
	    const unsigned *tokenBytes = [deviceToken bytes];
	    
	    NSString *hexToken = [NSString stringWithFormat:@"%08x %08x %08x %08x %08x %08x %08x %08x", ntohl(tokenBytes[0]), ntohl(tokenBytes[1]), ntohl(tokenBytes[2]), ntohl(tokenBytes[3]), ntohl(tokenBytes[4]), ntohl(tokenBytes[5]), ntohl(tokenBytes[6]), ntohl(tokenBytes[7])];
	    
	    [RATokenManager saveToken:hexToken];
	}
	```

	O hexToken é o código identificador do seu device para sua app, esse é o código que deverá ser enviado ao web service provider, como mostra o esquema abaixo:

	![image alt text](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/push_7.png)

	É necessário também implementar o seguinte método pelo qual os dados do push será recebido.

	```objective-c
	- (void)application:(UIApplication *)application didReceiveRemoteNotification:(NSDictionary *)userInfo {
	    //Handle your push notification here
	}
	```

Para saber mais detalhes e características dos mecanismos de push veja a docuementação oficial [AQUI](https://developer.apple.com/library/ios/documentation/NetworkingInternet/Conceptual/RemoteNotificationsPG/Chapters/ApplePushService.html#//apple_ref/doc/uid/TP40008194-CH100-SW9).


# Storage

No iOS temos 4 opções de armazenamento:

* User Defaults
* Keychain
* SQLite
* File system

Saber quando utilizar cada um deles é crucial para uma boa manutenibilidade do código.

1. **User Defaults**

	Utilize quando precisar gravar dados simples do tipo chave/valor. Não Possui limitação de tamanho de objeto, a capacidade do device é o limite.
Área exclusiva por aplicativo, não é possível compartilhar dados entre aplicativos nessa área. Um ponto importante para ter em mente é que essa área não é segura, portanto nunca salve dados sensíveis aqui.
Ex. Preferências do aplicativo, timestamp de obtenção de token de API, flags indicando que o usuário já visualizou um determinado tutorial ou passou por certo fluxo, etc.

0. **Keychain**

	Basicamente atende ao mesmo propósito do User Defaults, salvar chave/valor, porém de forma segura. Altamente recomendado para armazenar dados sensíveis do usuário.
Ex: Armazenar token de sessão, password e etc.

0. **SQLite**

	Utilize o SQLite para armazenar dados inerentes às entidades de seu modelo de negócio. 
Ex. Para um aplicativo de força de vendas, os dados dos clientes como nome, endereço, telefone, etc devem ser armazenados em uma tabela do SQLite e mapeados em uma entidade do seu modelo de negócio, como por exemplo uma classe Customer. Idealmente, cada entidade tem uma tabela no SQLite para armazenar seus dados.

	É recomendado que a implementação de acesso ao SQLite seja feita através da library [FMDB](https://github.com/ccgus/fmdb).

	Alguns pontos a se considerar seriam:

	* A classe **CITDatabaseProvider** possui protocolos para os scripts de criação/migração e versionamento.
	* Não possui ORM, portanto é preciso escrever as queries.
	* O FMDB deverá ser instalado através do CocoaPods.
	* Todos os callbacks são feitos com blocks.
	* Tente sempre criar constantes para as queries.
	* O FMDB já se encarrega da concorrência, para fazer isso de modo fácil e rápido utilize a classe `CITDatabaseQueue`.

	![image alt text](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/storage_0.png)

	**Entendendo o CITDatabaseProvider**

	Para utilizar o *CITDatabaseProvider* com o *FMDB*, precisamos criar os scripts de criação do banco na classe *CITDatabaseSchema* e criar categorias de **CITDataAccess** para cada entidade. Mais detalhes abaixo:

	**Database Schema**

	Esse arquivo deve assinar os protocolos contidos no arquivo *CITDatabaseProvider*.
	Nessa classe deve conter todas as queries de create table no método `createTableQueries` e index em `createIndexQueries` caso exista.
	Para que a migração funcione é necessário implementar os métodos `schemaVersion` e `newVersion`.

	**DataAccess Categories**

	Deve ser uma category por tabela do banco da classe *CITDataAccess*.
	Nessa classe estarão todos os métodos e queries de insert, update, delete e select.

0. **File System**

	O sistema de arquivos do dispositivo pode ser utilizado para armazenar arquivos criados pela aplicação ou dados serializados. Arquivos nesta área são criados utilizando a classe [NSFileManager](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSFileManager_Class/). 

	![image alt text](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/storage_1.png)

* **Data Container**

	Area privada por aplicação. Deve ser utilizada para armazenar dados privados ou que interessam somente à aplicação como imagens adicionais baixadas para serem mostradas dentro do aplicativo, PDFs gerados pelo app e etc . Esta área também é utilizada como área de cache padrão do framework. Ao desinstalar o aplicativo, todos os dados salvos nesta área removidos.

	* **Documents**

		Use esse diretório para salvar conteúdo gerado pelo o usuário. 
O conteúdo desse diretório poderá ficar disponível para o usuário atráves do compartilhamento de arquivo, portanto esse diretório deve conter apenas arquivos que você queira expor ao usuário. 
O conteúdo desse diretório é salvo pelo backup do iTunes.

	* **Library**

		Ideal para todo e qualquer arquivo que você não deseja expor ao usuário.
Todos o conteúdo, com exceção dos subdiretórios da pasta Cache, serão salvos pelo o backup do iTunes.
Sua app não deve usar esse diretório para arquivos de dados do usuário.

	* **Temp**
 
		Use esse diretório para salvar arquivos temporários.
Quando não forem mais necessários, quando sua app não estiver mais em uso os arquivos desse diretório serão deletados.
O conteúdo desse diretório não é salvo pelo backup do iTunes.

* **iCloud Container**
	
	Também utiliza NSFileManager com o Ubiquitous, ideal para salvar arquivos que tem certa relevância a ponto de não poder perder tais arquivos caso o app seja resetado ou deletado.

Para saber mais sobre os tipos de armazenamento e suas características veja a documentação oficial [aqui](https://developer.apple.com/library/ios/documentation/FileManagement/Conceptual/FileSystemProgrammingGuide/Introduction/Introduction.html#//apple_ref/doc/uid/TP40010672-CH1-SW1).


# Services

Com o propósito de comunicação com o web service, utilizamos o AFNetworking como library de alta abstração do [Foundation URL Loading System](http://developer.apple.com/library/mac/#documentation/Cocoa/Conceptual/URLLoadingSystem/URLLoadingSystem.html). O AFNetworking possui uma arquitetura modular e bem desenhada que simplifica os callbacks e serializações do Foundation URL.

O Foundation URL funciona da seguinte forma:

![image alt text](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/service_0.png)

O AFNetworking está acima de tudo isso, ou seja, toda a parte de cache management, cookie storage, protocolo, autenticação e etc ele cuida para nós e nos proporciona objetos e flags simples para a configuração dos mesmos.

Abaixo podemos conferir como encaixar essa library em nossa arquitetura.

![image alt text](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/service_1.jpg)


* **CITHTTPSessionProvider**

    * Herda a principal classe do AFNetworking, *AFHTTPSessionManager.*

    * Para melhor controle das requisições e configuração do Header aplicamos o *singleton pattern *para garantir a integridade.

    * Faça o override do método *initWithBaseURL *e configure o *request* e *response* *serializer*.

	```objective-c
	static NSString * const kBaseURL = @"https://api.parse.com";

	@implementation CITHTTPSessionProvider
		
	#pragma mark - Singleton
		
	+ (instancetype)sharedInstance {
		
	    static CITHTTPSessionProvider *_sharedInstance = nil;
	    
	    static dispatch_once_t onceToken;
	    dispatch_once(&onceToken, ^{
	        NSURL *url = [NSURL URLWithString:kBaseURL];
	        _sharedInstance = [[CITHTTPSessionProvider alloc] initWithBaseURL:url];
	    });
	    
	    return _sharedInstance;
	}
		
	#pragma mark - Override
		
	- (instancetype)initWithBaseURL:(NSURL *)url {
	    self = [super initWithBaseURL:url];
	    if (self) {
	        self.requestSerializer = [AFJSONRequestSerializer serializer];
	        [self.requestSerializer setValue:@"oUZjvMyLohNCAlAmoi8rWQdUq1MXyDNxHvjTwVUM"
	                      forHTTPHeaderField:@"X-Parse-Application-Id"];
	        [self.requestSerializer setValue:@"lr9YZR4n4eJ0DGTlp46rxKgWdlF2V4k3L2djCIoL"
	                      forHTTPHeaderField:@"X-Parse-REST-API-Key"];
	        
	        self.responseSerializer = [AFJSONResponseSerializer serializer];
	    }
	    
	    return self;
	}
	```

* **CITHTTPSessionProvider Category**

    * Deve se criar uma category exclusiva para cada serviço.

    * Para callback do service response devemos usar blocks.

    * Caso sejam poucos parâmetros a serem enviados no body podemos construir o dicionário no método da categoria, porém se for muito complexo essa serialização deverá ficar no modelo.

	```objective-c
	#import "CITHTTPSessionManager+Login.h"

	@implementation CITHTTPSessionManager (Login)
	
	+ (void)executeLoginWithUsername:(NSString *)username
	                     andPassword:(NSString *)passwod
	             withCompletionBlock:(CITServiceRequestSuccessful)completion {
	
	    NSDictionary *parameters = @{@"username": username,
	                                 @"password": passwod};
	    
	    [[self sharedInstance] GET:@"/1/login"
	                    parameters:parameters
	                       success:^(AFHTTPRequestOperation * _Nonnull operation, id  _Nonnull responseObject) {
	                           completion(YES);
	                       } failure:^(AFHTTPRequestOperation * _Nullable operation, NSError * _Nonnull error) {
	                           completion(NO);
	                       }];
	}
	
	@end
	```