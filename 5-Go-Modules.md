Não tem como falar de orientação a objetos em golang sem falar antes de repositórios, 
módulos e pacotes, onde um repositório pode conter um conjunto de um ou mais módulos e
um módulo, pode conter um conjunto de um ou mais pacotes. 

Hierarquicamente, um repositório deve ser publicado on-line e você pode usar um servidor 
git da sua escolha, mesmo que seja privado. Já o módulo é um caminho dentro do 
repositório e um pacote é uma pasta dentro do módulo.

Supondo que você está usando o github, o caminho ficaria assim: 

github.com/usuario/modulo/pacote/subpacote_opcional

A dica dentro do pacote é a visibilidade, pública e protected, onde a primeira letra 
**minúscula** determina protected e a primeira letra **maiúscula** determina visibilidade 
pública.

Isto vale para as funções, variáveis, constantes e tipos. O pacote, sempre começa com 
letra minúscula e pode ser camelcase.

#### Organizando versões

Como há um compromisso de imutabilidade do golang, uma vez que o pacote for publicado na
versão 1 em diante, o pacote deve ser compatível com as versões anteriores e se uma 
função ficar obsoleta, basta comentar com a palavra **deprecated** e explicar como usar 
as novas funcionalidades, mas, as funções obsoletas devem continuar imutáveis para que
códigos antigos possam rodar normalmente.

O código em desenvolvimento pode ficar na raiz do repositório e as versões podem ficar 
contidas em pastas com a versão, por exemplo, v1-alpha-2.5.

Você é livre para usar letras do alfabeto americano e números, ou seja, nada de acentos e
caracteres especiais.

Vamos imaginar agora um módulo simples com a função de pegar um valor dentro de um JSon:

Arquivo hello.go:
```golang
package helloWorld

include (
    "fmt"
    import "github.com/tidwall/gjson"
)

func GetHello() string {
    json := `{"list":{"hello":"Hello","world":"World"}}`
    value := gjson.Get(json, "list.world")
    return value.String()
}
```

Arquivo hello_test.go:
```golang
package helloWorld

include (
    "fmt"
    import "github.com/tidwall/gjson"
)

func ExampleGetHello() {
    fmt.Printf("Hello %v!\n", GetHello())
    
    // Output:
    // Hello World!
}
```

Como este texto é para desenvolvedores, você compreende a necessidade de escrever os 
testes antes de distribuir o seu código para outras pessoas usarem, mas, vamos falar 
disto em outro ponto.

Nesse ponto, o seu módulo está terminado e testado, basta agora entrar no terminal e rodar
os comandos de inicialização do módulo:

```
$ go mod init github.com/_seu_nome_/hello
go: creating new go.mod: module github.com/_seu_nome_/hello
```

Em seguida, vamos testar o módulo para que o processo possa terminar (isto vai instalar o 
módulo):
```
$ go test
go: finding module for package github.com/tidwall/gjson
go: downloading github.com/tidwall/gjson v1.6.0
go: found github.com/tidwall/gjson in github.com/tidwall/gjson v1.6.0
go: downloading github.com/tidwall/match v1.0.1
go: downloading github.com/tidwall/pretty v1.0.0
PASS
ok      github.com/helmutkemper/hello   1.029s
```

Dentro do diretório, você vai encontrar mais dois arquivos, **go.mod** e **go.sum**.

Arquivo go.mod:
```
module github.com/_seu_nome_/hello

go 1.14

require github.com/tidwall/gjson v1.6.0
```

Arquivo go.sum:
```
github.com/tidwall/gjson v1.6.0 h1:9VEQWz6LLMUsUl6PueE49ir4Ka6CzLymOAZDxpFsTDc=
github.com/tidwall/gjson v1.6.0/go.mod h1:P256ACg0Mn+j1RXIDXoss50DeIABTYK1PULOJHhxOls=
github.com/tidwall/match v1.0.1 h1:PnKP62LPNxHKTwvHHZZzdOAOCtsJTjo6dZLCwpKm5xc=
github.com/tidwall/match v1.0.1/go.mod h1:LujAq0jyVjBy028G1WhWfIzbpQfMO8bBZ6Tyb0+pL9E=
github.com/tidwall/pretty v1.0.0 h1:HsD+QiTn7sK6flMKIvNmpqz1qrpP3Ps6jOKIKMooyg4=
github.com/tidwall/pretty v1.0.0/go.mod h1:XNkn88O1ChpSDQmQeStsy+sBenx6DDtFZJxhVysOjyk=
```

Com isto, o seu módulo está pronto para ser usado por terceiros.

O novo padrão do Golang diz para você mover o módulo, todo o conteúdo da pasta, para
pastas com a versão do módulo, por exemplo, a primeira versão seria a pasta **v1** e 
assim por diante.

####Seja responsável com os seus módulos

**1:** Algumas licenças como a [GNU](https://www.gnu.org/licenses/licenses.pt-br.html) se 
propagam por todo o código e se você usar uma dependência com a licença GNU no seu código,
todos os códigos que usarem o seu código, passam a ter a licença GNU também, por isto, 
mesmo com você usando a licença [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) 
em seu código, **todo o código que importar licença GNU passa a ter licença GNU também**;

**2:** Evite ao máximo importar código de terceiros em seus módulos. Deixe os módulos 
simples e fazendo apenas aquilo que eles se propõem a fazer. Tarefas diferentes devem ser
feitas por módulos diferentes;

**3:** Nunca importe módulos em seus módulos com licenças diferentes da licença escolhida 
por você, pois, isto pode gerar muito problema para quem usar o seu módulo em código 
comercial fechado;

**4:** Se um teste inacabado não funciona, nunca deixe um teste com erro no código 
publicado, pois, pode comprometer a pipeline de testes do servidor de outra pessoa;

**5:** Nunca importe um módulo que não passe em todos os testes;

**6:** Uma vez publicada uma versão, todos os módulos posteriores devem ter 
compatibilidade retroativa com as versões anteriores. 
Caso uma função se torne obsoleta, comente-a com o termo **deprecated** para que o editor
avise ao desenvolvedor, e não esqueça de deixar uma explicação de como solucionar o 
problema;

**7:** Sempre deixe uma API pública documentada com exemplos de uso e lembre-se: exemplos 
podem ser feitos nos testes;

**8:** Sempre teste todos os módulos. Faça testes unitários na forma de **example 
function** para virar documentação; sempre teste tudo aquilo que você tiver dúvida na 
hora de desenvolver; sempre teste primeiro os pontos críticos, depois, teste os de maior 
valor para o cliente final, e por fim, o resto do código;

**9:** Sempre que um objeto tiver uma inicialização complexa, escrevas funções de 
inicialização dentro do padrão **factory**;

**10:** Sempre faça um código para ser usado por outro desenvolvedor cansado e doido para 
ir para casa ou não faça.