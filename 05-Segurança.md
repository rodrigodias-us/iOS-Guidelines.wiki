# SQLCipher

## Criptografia de Banco de dados

O SQLCipher é um framework open-source para seguranca de um banco de dados SQLite.
Como nossa estrutura de database atual utiliza o FMDB como wrapper, iremos integrar o SQLCipher com o FMDB, fazendo assim ajustes minimos na utilização do SQLite durante o desenvolvimento.

**Benefícios:**

* 100% de dados Criptografados
* Open Source, e em constante evolução
* Fácil integração com FMDB

**Contras:**

* Tamanho da library é cerca de 5mb maior que a libsqlite3.a padrão
* O desempenho é cerca de 5% a 15% prejudicado
* É preciso gerenciar de forma segura a chave de criptografia


### Instalação

Para a instação do SQLCipher iremos utilizar o CocoaPods. O FMDB disponibiliza uma implementação já com integração ao SQLCipher, então basta substituir a utilização padrão pela integrada.

No seu arquivo **podfile** substitua a instalação do FMDB da seguinte maneira:

de:

```ruby
target 'ReferenceAplication' do
	pod 'FMDB'
end
```

para:
 
```ruby
target 'ReferenceAplication' do
	pod 'FMDB/SQLCipher'
end
```

Após a subistituição rode o comando **pod install** ou **pod updade** para atualizar os pods.

### Utilização

A utilização é simples, basta dizer ao nosso *CITDatabaseProvider* que queremos que nosso banco de dados seja criptografado adicionando uma linha a mais no setup do Database entro do metodo **application:didFinishLaunchingWithOptions:** em nosso *AppDelegate*

```objective-c
[CITDatabaseProvider registerDatabase:@"database"
                                 forUser:@"UserTest"
                      withDatabaseSchema:[CITDatabaseSchema new]];
[CITDatabaseProvider enableCrypto:YES];
[[CITDatabaseProvider sharedProvider] setup];
```

O *CITDatabaseProvider* já está pronto para suporte de criptografia usando *SQLCipher*. Para isso, na criação do database, geramos um chave randomica e transformamos em um hash MD5. 

A Chave gerada será armazenada em local seguro, no Keychain do dispositivo. E utilizada pelo *CITDatabaseQueue* sempre que iniciarmos nosso database.

Criação do database:

```objective-c
// Generate the database key
NSInteger randKey = arc4random();
NSString *randKeyHash = [[NSString stringWithFormat:@"%li", (long)randKey] MD5Hash];
    
// Store the database key on the keychain
[CITKeychain setPassword:randKeyHash forService:KEYCHAIN_SERVICE account:databaseUser];
    
// Create the database
CITDatabaseQueue* databaseQueue;
if (cryptoEnabled) {
    databaseQueue = [CITDatabaseQueue databaseQueueWithPath:_dbPath andKey:randKeyHash];
} else {
    databaseQueue = [CITDatabaseQueue databaseQueueWithPath:_dbPath];
}
```

Inicialiação:

```objective-c
- (id) initWithPath:(NSString*)aPath andKey:(NSString*)key
{
    self = [super initWithPath:aPath];

    if (self != nil) {
        NSString *pragmaKey = [NSString stringWithFormat:@"PRAGMA key = '%@';", key];
        [_db executeUpdate:pragmaKey];

        
#ifdef DEBUG
        [_db setLogsErrors:YES];
        [_db setTraceExecution:YES];
#endif
    }
    
    return self;
}
```

Todo os demais funcionamentos do CITDatabaseProvider e das demais partes do mecanismo de Persistencia permanecem inalterados ao nosso mecanismo com SQLCipher.

Documentação oficial do SQCipher [aqui](https://www.zetetic.net/sqlcipher/documentation/).
	
Documentação do Mecanismo de Persistencia [aqui](https://github.com/rodrigodias-us/iOS-Guidelines/wiki/3-Mecanismos#storage)


# Conexão HTTPS e SSL

Se sua aplicação tem integração com backend que possui conexão segura, ou seja HTTPS, pode optar por validar o certificado e o hostname. 

Por padrão, o iOS 8.0 confia automaticamente em 222 certificados. Isso significa que, se qualquer uma dessas duzentos e vinte e dois autoridades de certificação estiverem comprometidos, ou não forem confiáveis, não podemos garantir que nosso aplicativo esteja se comunicando diretamente para nosso servidor.

Uma das formas mais fortes de garantir a nossa aplicativo só está se comunicando com o nosso servidor é utilizar Certificate Pinning do seu certificado de servidor para a nossa aplicação.

Fazer isso em AFNetworking é simples. Temos uma subclasse de AFHTTPSessionManager, o [CITHTTPSessionProvider](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/ReferenceApplication/ReferenceApplication/Source/Provider/Service/CITHTTPSessionProvider.m), que nós construímos para nos dar um pouco mais controle sobre a implementação padrão.

```objective-c
#pragma mark - SSL Pinning

- (void)configureSecurityPolicy {
    
    NSSet *certificates = [AFSecurityPolicy certificatesInBundle:[NSBundle mainBundle]];
    
    if (certificates.count > 0) {
        AFSecurityPolicy *securityPolicy  = [AFSecurityPolicy policyWithPinningMode:AFSSLPinningModeCertificate
                                                             withPinnedCertificates:certificates];
        self.securityPolicy = securityPolicy;    
    }
}
```

O metodo **[CITHTTPSessionProvider configureSecurityPolicy:]** é chamado no init da nossa classe. 

Basta adicionarmos um ou mais certificados em nosso bundle para que o Pinning seja ativado. No nosso exemplo incluimos 2 certificatos:

![Exemplo](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/security_01.png)