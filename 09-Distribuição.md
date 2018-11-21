# Distribuição

## Cloud - Beta by Crashlytics (Fabric)

O Beta é o meio de distribuição integado ao Crashlytics e parte do pacote de ferramentes Fabric distribuido pelo Twitter.

O Fabric inclui ferramentas de crash report, distribuição de builds, analytics, gerenciamento de anúncios e etc. Faça seu cadastro [aqui](https://get.fabric.io/).


### Instalação

Para iOS devemos realizar o download da App do Fabric para Mac OS através do seguinte link: [https://fabric.io/downloads/apple] (https://fabric.io/downloads/apple)

Após a instalação, vamos logar o configurar nosso primeiro App.

![](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/dist_1.png)

Ele irá identificar os projetos que você possui, se seu projeto não aparecer na lista, é possível procurá-lo. Selecione o seu Projeto. 

![](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/dist_2.png)

Vamos instalar o Crashlytics no Projeto. Seleciona **install** e selecione a opção de instalar através do CocoaPods. 

Agora será necessário incluir as seguintes linhas em seu Podfile:

`pod 'Fabric'`

`pod 'Crashlytics'`

E executar um pod install para instalar as novas Libs na pasta do projeto.

`pod install`

![](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/dist_3.png)

Irá ser apresentado script para ser adicionado em nosso build phases. Vá no XCode selecione seu projeto e então Build Phases. Adicione um novo item: New Run Script Phase. E cole o script gerado pelo Fabric.

![](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/dist_4.png)

Agora Build o projeto (command+B). O script será executado e o Fabric reconhecerá a execução.

Em seguida abra o seu AppDelegate.m e Adicione as libs do Fabric e Crashlytics. E dentro de seu application:didFinishLauchWithOptions: adicione o seguinte comando:

Obj-C:
`[Fabric with:@[[Crashlytics class]]];`

Swift:
`Fabric.with([Crashlytics.self])`

![](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/dist_5.png)

Rodando o seu aplicativo o Fabric agora deve reconhecer a instalação.
Para gerar uma nova versão para distribuição, basta gerar uma versão no XCode em Product > Archive


![](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/dist_6.png)

![](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/dist_7.png)

#### Jenkins
Para conferir a configuração do Fabric no Jenkins, acesse [Integração Contínua > Distribuição](https://github.com/rodrigodias-us/iOS-Guidelines/wiki/06-Integracao-Continua)


## Interno - HockeyKit Server

O HockeyKit Server é um servidor para distribuição de iOS e Android bem simplificado. Recomendamos a utilização apenas quando não é possível a utilização do Fabric ou HockeyApp para realizar as distribuições. O HockeyKit server substitui apenas a distribuição do aplicativo, não substitui todas as features fornecidas pelo Fabric.

É possível também a integração da SDK do porém não a recomendamos, por possíveis conflitos com o Fabric ou HockeyApp. 

###Configuração do Server

Essa configuração assume que esteja instalando o Hockey em um servidor Apache.

1. Servidor com suporte a PHP 5
1. Criar um diretório onde iremos disponibilizar as aplicações.
1. Copie o conteúdo do diretório **public** contido no repositório do Hockey, incluindo o arquivo **.htaccess**, para a pasta que você criou no passo anterior.
1. Crie outro diretório no seu servidor, de preferencia fora da pasta de acesso publico HTML.
1. Copie o conteúdo da diretório **includes** para o diretório criado no passo anterior.
1. Abra o diretório **public** (criado no passo 2) e edite o arquivo **config.php** ajustando o path para o path correto de seu diretório de **includes** (criado no passo 4)
1. Abra o diretório **stats** dentro da pasta **public**
1. Garanta acesso de escrita para ao processo PHP na pasta **stats**. Mudar o owner da pasta para o usuário do do Server pode já resolver.
1. Para restringir o acesso a pasta **stats**, edite o arquivo **.htaccess** dentro da pasta stats.
1. Ajuste o parâmetro AuthUserFile para apontar para um arquivo .htpasswd que contenha o usuário e senha de acesso para acessar a pasta **stats** via browser.

Nota: Tenha certeza que o seu servidor esteja configurado para sobrescrever as configurações do diretório do Hockey. No Apache isso é configurado pela flag de AllowOverride All. E também que o modulo de rewrite no Apache esteja ativo:

`LoadModule rewrite_module libexec/apache2/mod_rewrite.so`

###Setup das Aplicações

1. Abra a pasta **public**
2. Cria um novo diretório com o nome do **bundle indentifier** da sua aplicação. Ex.: com.ciandt.referenceApplication.
3. recomendamos separar os bundle identifier para as diferentes versões do seu app (Prod, Dev, Test, etc.). Assim mantêm-se diferentes versões na loja, com a possibilidade de instalação simultânea.

### Adicionar uma nova versão

#### Single Version


Faça o upload do seu app para o diretório criado acima. E também arquivo de manifesto para o download. 

- iOS: O arquivo .ipa e o .plist

- Android: o arquivo .apk e o arquivo .json


#### Multiple Versions

Para distribuir múltiplas versões, é possível criar dentro da pasta de aplicação uma pasta para cara uma de suas verões. A única regra é que que as pastas possuam o mesmo prefixo, e um numero de versão concatenado para que o PHP ordene e consigo recuperar a ultima versão.

Exemplo de nomes:

- refApp1
- refApp2
- refApp3
- refApp4
- refApp5

Neste exemplo a pasta **refApp5** conterá a ultima versão do app.

Os arquivos de app e do manifest agora devem ser colocado dentro das pastas de cada versão e não mais na root da pasta de Aplicativo.

### Opcionais

##### Release Notes

O release notes devem ser escritos em um arquivo .html e fornecido no mesmo diretório da versão.


##### Icone

Uma imagem pode ser fornecida como ícone da aplicação. Deve ser um arquivo .png localizado na root da pasta de Aplicação

##### Escondendo uma aplicação

Colocar um arquivo com o nome de **private** no diretório de Aplicação, faz com que a aplicação não seja mais acessada na página principal do Hockey. Ainda é possível acessa-lá através da página direta, adicionando **/apps/bundleidentifier** na URL de acesso ao Hockey2