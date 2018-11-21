# Continuous Integration - C.I.

Nesse domcumento vamos mostrar como configurar um ambiente de C.I. para iOS. Para mais informações sobre integração continua, a importância e as vantagens, visitem a sessão de C.I. na [Academia de Great Coders](https://sites.google.com/a/ciandt.com/academia-de-great-coders/03-devops-expert/02-continuous-integration).

## Pré-requisitos

### Ambiente

Para buildar e compilar um projeto iOS precisamos ter um computador com o Mac OS X instalado, isso implica em em termos uma **Mac** para essa função, na CI&T temos duas opções: a compra de um MacMini ou a utilização do [MacInCloud](http://www.macincloud.com/). Lembrar sempre de atualizar a versão do Xcode do Mac Server sempre que o time atualizar os mesmos em suas maquinas, para evitar quebras de builds.

## Jenkins

Para a configuração do ambiente de C.I. para projeto iOS, indicamos a utilização do *Jenkins*, robusta e reconhecida ferramenta de continuous integration e continuous delivery, caso não conheça, pode ve rum pouco mais sobre ele também na [Academia de Great Coders](https://sites.google.com/a/ciandt.com/academia-de-great-coders/03-devops-expert/02-continuous-integration).

### Plugins

Para sua utilização do *Jenkins* em projetos iOS, precisamos fazer a instalação de alguns plugins para possibilitar ações como integração visual com o Xcode Command Line Tools e acesso ao fonte.

* **Obrigatórios**
	* [Xcode](https://wiki.jenkins-ci.org/display/JENKINS/Xcode+Plugin)
	* [GIT](https://wiki.jenkins-ci.org/display/JENKINS/Git+Plugin) ou [SVN](https://wiki.jenkins-ci.org/display/JENKINS/Subversion+Plugin)
* **Opcionais**
 	* [HockeyApp]()
	* [Fabric]()

### Criação de Jobs

Para criar um job, vá até o Dashboard -> Novo Job -> Construir um projeto de software free-style.

0. **Descrição do Projeto**
	
	![image alt text](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/ci_1.png)
	
	0. Nome do Job e descrição.
	0. Número máximo de versões compiladas mantidas. Neste caso, apenas as duas últimas compilações serão mantidas. Isso ajuda a manter o Jenkins rápido e o disco rígido do servidor sem muita utilização. Pode ser alterado conforme necessidade.

0. **Configuração do Git**

	Deve-se adicionar à configuração de gerenciamento de código fonte (Git/Subversion). 
	Após a seleção, deve-se configurar as opções de URL do repositório, as credenciais de acesso e a Branch que a build irá trabalhar.

	![image alt text](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/ci_2.png)

	0. Tipo do sistema de SCM utilizado no projeto.
	0. Endereço do repositório.
	0. A branch desejada para obter o código.
	0. Adicionar opção para sempre limpar o workspace antes de atualizar as alterações do repositório.
	
0. **Configurações de Compilação**

	0. **Xcode**
	
		Aqui incluimos as configurações gerais do plugin Xcode. O target que iremos utilizar para a compilação, o tipo de configuração que será utilizado e informações sobre a geração do pacote final.

		![image alt text](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/ci_3.png)
	
		0. Nome do **Target** configurado no Xcode.
		0. Tipo de pacote. Sempre será release.
		0. Nome do arquivo final com a extensão .ipa. O $BUILD_NUMBER representa o número da build.

	0. **Assinatura**

		Configuramos aqui o processo de assinatura no IPA. Nessa etapa, o keychain do usuário da maquina onde está rodando o Jenkins deve conter o Certificado de Distribuição usado pelo Provisioning durante o processo.

		Também é possivel alterar o Bundle Identifier e o Provisioning especificados dentro do projeto. Com isso garante-se que os mesmos estejam identificados corretamente.
	
		![image alt text](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/ci_4.png)
		
		0. Nome do Provisioning que será utilizado na assinatura. Provisioning deve ser compativel com o Bundle Identifier especificado no projeto.
		0. Caminho do arquivo de credenciais do servidor. Sempre será /Users/{usuario}/Library/Keychains/login.keychain. Também deve ser colocado a senha do usuário que está conectado no servidor (e que o processo do Jenkins estiver rodando). O Keychain também deve conter o Certificado para validação do provisioning utilizado a cima.

	0. **Configurações Adicionais**
	
		Aqui adicionamos algumas configurações especificas, como Build Scheme, o diretório do projeto e o diretório de saida do pacote.
		
		![image alt text](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/ci_5.png)
		
		0. Nome do Scheme utilizado.
		0. Caminho da pasta dentro do workspace do Jenkins (que será o mesmo do repositório) onde encontram-se os arquivos de configuração de projeto do Xcode.
		0. Caminho da pasta dentro do workspace do Jenkins onde será depositado o pacote.

	0. **Versão**
		
		No Xcode a etapa de configuração de versão vem agora.
		Basta configurar com a versão do pacote. No exemplo abaixo utilizamos o próprio build number do jenkins.

		![image alt text](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/ci_6.png)
