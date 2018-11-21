#Unit Test

O Unit Test é uma parte muito importante para manter a saúde do projeto. O xCode suporta facilmente de modo nativo o **teste funcional** que é focado na funcionalidade de código e o **teste de performance** o qual o foco está em mensurar o tempo de execução.

Assim que o projeto é criado no Xcode, automaticamente é criado o target de testes.

![Unit Test target](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/unit-test-1.png)

Esse target de testes já inclui uma classe template a qual contém os métodos *tearDown*, *setUp* e *testExample*.

![Unit Test class](https://github.com/rodrigodias-us/iOS-Guidelines/blob/master/screenshots/unit-test-2.png)

Outro ponto importante é que para que o método seja válido e reconhecido pelo compilador como um teste a ser executado ele precisa conter a palavra **test** como prefixo na declaração do método, como por exemplo:

 * Class BreakPrice**Tests**
 * func **test**EntityParse

Para entendermos melhor sobre o unit test em iOS é importante entendermos os componentes e sua disponbilidade no Xcode.

![](https://developer.apple.com/library/ios/documentation/ToolsLanguages/Conceptual/Xcode_Overview/Art/XC_O_about_test_navigator_2x.png)

##Third Part Libraries

As duas libraries que recomendamos para auxiliar no unit test são: 

- Nimble 

Framework utilizado para fazer validações mais robustas e mais legíveis.

```swift
expect(1 + 1).to(equal(2))
expect(1.2).to(beCloseTo(1.1, within: 0.1))
expect(3) > 2
expect("seahorse").to(contain("sea"))
expect(["Atlantic", "Pacific"]).toNot(contain("Mississippi"))
expect(ocean.isClean).toEventually(beTruthy())
```

- OHHTTPStubs

Framework para facilitar o mock de chamadas de serviços.

```
stub(isHost("mywebservice.com")) { _ in
  // Stub it with our "wsresponse.json" stub file (which is in same bundle as self)
  let stubPath = OHPathForFile("wsresponse.json", self.dynamicType)
  return fixture(stubPath!, headers: ["Content-Type":"application/json"])
}
```