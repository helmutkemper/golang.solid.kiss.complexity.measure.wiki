Princípio do Aberto/Fechado - Você deve ser capaz de estender um comportamento de um 
objeto sem a necessidade de o modificar.

Esse texto começou [em **LSP - Liskov substitution principle**](https://github.com/helmutkemper/golang.solid.kiss.complexity.measure/wiki/6-LSP---Liskov-substitution-principle)

Ou seja: basta fazer:

```golang
    type ClientGeneric struct {
      Client
    }
```

E **ClientGeneric** herda dotas as propriedades e métodos de **Client**, bastando 
escrever o método, **func (el ClientGeneric) ToDb() ClientMongoDB {}**

```golang
    type ClientGeneric struct {
      Client
    }

    func (el ClientGeneric) ToDb() ClientMongoDB {
      . . .
    }
```

Resumindo: isso é o mesmo de: 

```
    class ClientGeneric extends Client {
      override function ToDb() :ClientMongoDb {...}
    }
```

Percebe como ficou fácil? Quando você coloca um tipo dentro do outro, o novo tipo herda 
todas as propriedades e métodos, então, basta reescrever apenas o necessário. 

```golang
    var c ClientGeneric
    c.Password = "pass" // Password foi herdado de Client
```

Há ainda duas outras formas de modificar um struct. A primeira forma funciona desde que 
os structs envolvidos tenham chaves de nomes diferentes.

Exemplo:

```golang
    type ClientGeneric struct {
      Client
      OutroStruct
    }
```

Caso contrário, basta adicionar uma chave com um novo nome para pelo menos uma das chaves 
em conflito.

```golang
    type ClientGeneric struct {
      NovoNome Client
      NomeOpcional OutroStruct
    }
```

E para finalizar com chave de ouro, vamos criar um módulo chamado  **factoryClient**. 

Esse é um padrão de boas práticas de software e não é usado só pelo Golang. A ideia do 
factory é simplificar a inicialização de objetos muito complexos. 

O outro ponto, é **Golang não aceita sobrecarga de métodos**, aquele monte de funções com 
o mesmo nome e tipos diferentes, pois, a turma do Golang deixa bem claro dois pontos:

* Sobrecarga pode causar erros difíceis de serem percebidos em códigos complexos;
 
* Golang não aceita parâmetros opcionais pelo mesmo motivo. 

Então, a saída criar dentro do módulo factory um monte de função iniciada por **New** + 
**NomeFunção**.

> O módulo **factory** sempre deve começar pela palavra **factory** e ser concatenado com 
> o nome do módulo pai, assim, basta começar a digitar **factory** e deixar a magia do 
>autocompletar atuar.

Arquivo: funcFactoryClient.go
Pacote: factoryClient
```golang
    //Create a new Client with id, phone, email and password
    func New(id, phone interface{}, email, password string) *Client {
      var idConverted UniqueIdentifier
      idConverted.Set(id)
    
      var phoneConverted NullString
      phoneConverted.Set(phone)
    
      // golang não deixa você cometer os principais erros cometidos por programadores C, 
      // ou seja, este é um ponteiro válido, pois, o retorno da função não limpa a 
      // memória. Quem limpa é o garbage collector quando a referência deixar de ser 
      // usada.
      return &Client{
        ID: idConverted,
        Phone: phoneConverted,
        Email: email,
        Password: password,
      }
    }

    //Create a new Client with id, email and password (without phone)
    func NewWithoutPhone(id interface{}, email, password string) *Client {
      var idConverted UniqueIdentifier
      idConverted.Set(id)
    
      var phoneConverted NullString
      ph.Set(nil)
    
      return &Client{
        ID: idConverted,
        Phone: phoneConverted,
        Email: email,
        Password: password,
      }
    }
```

A grande magia do factory sempre vai ser vista pelo seu eu do futuro, aquela mesma pessoa 
doida para ir viver um pouco e sem a menor lembrança de que código é este, graças a magia 
do autocompletar.

```golang
    var client1 = factoryClient.New(1, 123456, "mail@company.com", "pass")
    var client2 = factoryClient.NewWithoutPhone(1, "mail@company.com", "pass")
```
