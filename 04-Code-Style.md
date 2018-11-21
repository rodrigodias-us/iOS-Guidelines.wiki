# Code Style

## Nomenclaturas de arquivos

1. **Class**

    O padrão [UpperCamelCase](https://en.wikipedia.org/wiki/CamelCase) é recomendado para nomear arquivos de classes e utilizar o prefixo de 2 ou 3 letras que facilite identificar classes do projeto, exemplo:

    * HenrySchein
       * **HSN**LoginViewController
       * **HSN**HTTPClient
        
    * TetraPak
    	* **TPK**LoginViewController
    	* **TPK**OperationManager

      ![image alt text](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/codestyle_0.png)

    	E para as classes que herdam de um componente do UIKit 		framework, o nome deve terminar com o nome do componente, 		exemplo: 
    	
    	 - CITLogin**ViewController** 
    	 - CITDashboard**View**
    	 - CITClients**TableViewController**
    	 - CITCards**CollectionViewController**

0. **Resources**

    0. **Convenções para Button state:**

        <table>
          <tr>
            <td>Sufixo</td>
            <td>Exemplo</td>
          </tr>
          <tr>
            <td>_normal</td>
            <td>button_normal</td>
          </tr>
          <tr>
            <td>_pressed</td>
            <td>button_pressed</td>
          </tr>
          <tr>
            <td>_disabled</td>
            <td>button_disabled</td>
          </tr>
          <tr>
            <td>_selected</td>
            <td>button_selected</td>
          </tr>
        </table>

## Objective-C Style

1. **Properties**

    As propriedades devem ser cadastradas no inicio da classe, com as seguintes regras:

    * Componente, sempre utilizar o tipo do componente como sufixo, e.g: login**Button**, username**TextField**, information**Label**

    * Sempre iniciar com letra minúscula.

    * O nome declarado será o mesmo utilizado pelo getter/setter. Se a propriedade for escrita como um verbo ou substantivo o formato é:
		
		```objective-c
		@property (strong) NSString *title;
		@property (assign) BOOL showsAlpha;
		```

	* Se o nome for declarado como um adjetivo, então o nome da propriedade oculta o prefixo *"is", *você deve especificá-lo no get acessor.

		```objective-c
		@property (assign, getter=isEditable) BOOL editable;
		```

	* Certifique-se de que o nome de uma variável de instancia descreve exatamente o atributo alocado. Não se deve acessar a variável de instancia diretamente, para isso utilize os *"acessor methods"*. Só acessamos uma variável de instancia diretamente nos métodos init e dealloc, para isso faça.

		```objective-c
		@implementation MyClass{
			BOOL _showsTitle;
		}
		```

0. **Métodos**

	A assinatura do método deve ser algo auto explicativa quando lida. Por exemplo o método:

	```objective-c
	-(void)touchesBegan:(NSSet<UITouch *> *)touches withEvent:(UIEvent *)event
	```
	
	Se tiramos os parâmetros a assinatura lida seria: **touchesBeganWithEvent**

	O método sempre deve cuidar de pequenas funções, ter um objetivo, caso ultrapasse de 40 linhas pense na possibilidade de separar em outro método sem prejudicar a estrutura.

	* Em geral não abrevie nomes. Escreva mesmo que seja longo.

		![image alt text](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/codestyle_5.png)

	* Use palavras-chave antes de todos os argumentos.

		![image alt text](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/codestyle_6.png)

	* Faça com que a palavra que antecede o argumento o descreva.

		![image alt text](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/codestyle_7.png)

0. **Ordens dos itens da classe**

	Não existe uma forma correta de ordenar os itens de uma classe, mas uma ordem lógica e consistente facilita a leitura e entendimento do código. Nós recomendamos a seguinte ordem:

	1. Imports
	2. Constantes
	3. Protocolos
	4. Atríbutos
	5. Construtores
	6. Métodos publicos
	7. Métodos Privados
	8. Override de métodos e callbacks

0. **Ordenação dos parâmetros de métodos e callbacks**

	As interfaces de *callback* devem ser o último parâmetro.

	```objective-c
	- (void)someMethod:(NSString *)someParameter witCompletionBlock:(returnType (^)(parameterTypes))blockName;
	```

0. **Enumerated Constants**

	* Use *enumerations *para grupos de constantes relacionadas que possuem valores inteiros

		```objective-c
		typedef NS_ENUM(NSInteger, NSMatrixMode) {
		    NSRadioModeMatrix           = 0,
		    NSHighlightModeMatrix       = 1,
		    NSListModeMatrix            = 2,
		    NSTrackModeMatrix           = 3
		};
		```

0. **Delegate Methods**

	* Inicie o nome identificando a classe de objeto que está enviando a mensagem.

		```objective-c
		- (BOOL)tableView:(NSTableView *)tableView shouldSelectRow:(int)row;
		- (BOOL)application:(NSApplication *)sender openFile:(NSString *)filename;
		```

	* Use "did" ou "will" para métodos invocados para notificar o delegate de que algo aconteceu ou acontecerá.

		```objective-c
		- (void)browserDidScroll:(NSBrowser *)sender;
		- (NSUndoManager *)windowWillReturnUndoManager:(NSWindow *)window;
		```

	* Embora você possa usar *"did"* ou *"will"* para métodos que são invocados para perguntar ao delegate para fazer algo a favor de outro objeto, é melhor utilizar *"should"*

		```objective-c
		- (BOOL)windowShouldClose:(id)sender;
		```

0. **Blocks**

	* **Declarando e utilizando um Block**

	![image alt text](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/codestyle_13.png)

	* **Usando um Block diretamente**

		```objective-c
		char *myCharacters[3] = { "TomJohn", "George", "Charles Condomine" };
 
		qsort_b(myCharacters, 3, sizeof(char *), ^(const void *l, const void *r) {
		    char *left = *(char **)l;
		    char *right = *(char **)r;
		    return strncmp(left, right, 1);
		});
		 
		// myCharacters is now { "Charles Condomine", "George", "TomJohn" }
		```

	* **Padrões que devem ser evitados**

		```objective-c
		void dontDoThis() {
		    void (^blockArray[3])(void);  // an array of 3 block references
		 
		    for (int i = 0; i < 3; ++i) {
		        blockArray[i] = ^{ printf("hello, %d\n", i); };
		        // WRONG: The block literal scope is the "for" loop.
		    }
		}
		 
		void dontDoThisEither() {
		    void (^block)(void);
		 
		    int i = random():
		    if (i > 1000) {
		        block = ^{ printf("got i at: %d\n", i); };
		        // WRONG: The block literal scope is the "then" clause.
		    }
		    // ...
		}
		```

[**ObjClean:**](http://objclean.com/index.php)

* [FullVersion](https://checkout.paddle.com/pay/2005746-chrea8fe174f405-b68729dbe7)
* [Free Trial](http://bit.ly/1nI4auv)
* [Template File](https://drive.google.com/a/ciandt.com/file/d/0B-zev7olcxWtZFNkMXUtbFVobDQ/view?usp=sharing)

**Source:** [https://developer.apple.com/library/mac/documentation/Cocoa/Conceptual/CodingGuidelines/CodingGuidelines.html#//apple_ref/doc/uid/10000146-SW1](https://developer.apple.com/library/ios/documentation/Cocoa/Conceptual/CodingGuidelines/CodingGuidelines.html#//apple_ref/doc/uid/10000146-SW1)
