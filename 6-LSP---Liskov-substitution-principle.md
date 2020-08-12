Princípio da substituição de Liskov - Os objetos derivados devem ser substituíveis por 
seus objetos base.

Quando a gente vem de hardware, a gente aprende a otimizar todo o código, mas, certas 
otimizações de desempenho não são muito legais para a organização do código, 
principalmente para bancos de dados e afins.

Por exemplo, muitos programadores usam o JSon, JavaScript Object Notation, já os drivers 
do MongoDB usam o BSon, JSon binário, os bancos SQL devolvem valores próprios do drive, 
e assim vai, cada um faz de um modo.

O problema disso é a compatibilidade, também conhecida como portabilidade do código.

Por exemplo, o SQL Server tem o tipo **mssql.UniqueIdentifier**, mas, na verdade, este 
tipo é um **[16]byte**, definido por **type UniqueIdentifier [16]byte**.

Veja o exemplo abaixo tirado de um parser de SQL para MongoDB.

```golang
    type Client struct {
	ID                      int
	Phone                   sql.NullString
	Email                   string
	Password                string
	UniqueID                mssql.UniqueIdentifier
    }
```

Esse struct usa os tipos, não nativos do golang, **sql.NullString** e 
**mssql.UniqueIdentifier** para arquivar dados e isto deixa o código não portável.

A maneira de resolver isto é dividir o software em camadas. Lembre-se, arquitetura de 
software é multicamada, por isso, multicamada é a primeira coisa dita por Uncle Bob no 
seu manifesto do **SOLID**.

No final das contas, tanto o Uncle Bob quanto o Liskov dizem para você dividir o seu 
código em camadas distintas.

Por exemplo, vamos pegar dados de um banco SQL Server e devolver esse dado a nossa 
aplicação. A forma mais fácil **E ERRADA DE FAZER ISTO** é ler o dado e usar ele na forma 
nativa imaginada pelo criador do drive. 

A única forma de deixar o código reaproveitável é criar uma camada de dados e converter o 
dado para um formato nativo do golang.

Por exemplo, **sql.NullString** pode virar

```golang
  type NullString struct {
    String string
    Valid  bool
  }
```
 
e **mssql.UniqueIdentifier** pode virar
 
```golang
    type UniqueIdentifier [16]byte
```

Na prática, você vai montar um pequeno módulo seu com os tipos nativos e todos os dados 
vão passar por este módulo.
 
```
  consumidor           modulo                 banco            
  +--------------+     +---------------+      +---------------+
  |              |     |               |      |               |
  |    formato   |     |  parser para  |      |  inserção do  |
  |    nativo    | --> |  formato do   | -->  |    dado no    |
  |    golang    |     |     banco     |      |     banco     |
  |              |     |               |      |               |
  +--------------+     +---------------+      +---------------+

  banco                modulo                 consumidor
  +--------------+     +---------------+      +---------------+
  |              |     |               |      |               |
  |  leitura do  |     |  parser para  |      |  dado nativo  |
  |   dado no    | --> |    formato    | -->  |    pronto     |
  |    banco     |     |    nativo     |      |   para uso    |
  |              |     |               |      |               |
  +--------------+     +---------------+      +---------------+

```

Uma dica são as funções **MarshalJSON() ([]byte, error) {...}** e 
**UnmarshalJSON(data []byte) error{...}** para fazer o parser personalizado do JSon de 
forma a atender todas as suas necessidades. 

A grande questão do JSon são dois pontos de vista, a conversão de dados deixa o 
processamento mais lento, porém, ao mesmo tempo, ela deixa o código modular e 
independente. Veja o caso do Linux, você pode ter uma interface gráfica bonita instalando 
o Ubuntu ou uma interface gráfica leve instalando o Lubuntu, onde os dois usam os mesmos 
núcleos de código e todas as informações entre ambiente gráfico e comando são passados 
por um texto padronizado. 

Por outro lado, o fato do Ubunto ser modular de mais faz o desempenho dele não ser muito 
bom para jogos.

Abaixo temos um exemplo simples de como escrever um parser personalizado JSon em Golang 
para ajudar a deixar o código mais modular.

A ideia básica é bem simples, você pode usar as funções nativas do Golang, ou pode 
reescrever em caso de necessidade para personalizar.

```golang
  type Time struct {
    time.Time
  }

  func (t Time) MarshalJSON() (data []byte, err error) {
    var limit = time.Date(2000, time.January, 1, 0, 0, 0, 0, nil)
    if t.Before( limit ) {
      err = errors.New("invalid date")
      return
    }
    return json.Marshal(t.Time.Unix())
  }
  
  func (t *Time) UnmarshalJSON(data []byte) (err error) {
    var limit = time.Date(2000, time.January, 1, 0, 0, 0, 0, nil)
    var i int64
    if err = json.Unmarshal(data, &i); err != nil {
      return err
    }
    t.Time = time.Unix(i, 0)
    if t.Before( limit ) {
      err = errors.New("invalid date")
      return
    }
    return
  }
```

Vamos ao exemplo prático: a nossa aplicação tem um módulo de cliente com as seguintes 
regras:

| Campo          | Descrição                                                                                                         |
|----------------|-------------------------------------------------------------------------------------------------------------------|
| Id             | inteiro maior do que zero (16 bytes)                                                                              |
| Phone          | string ou nil (opcional)                                                                                          |
| Email          | string                                                                                                            |
| Password       | string                                                                                                            |

É início de projeto e vamos usar um banco SQL, tipo SQL Server, logo, o struct Client 
pode facilmente ser este: 

```golang
    type Client struct {
      Id                      mssql.UniqueIdentifier
      Phone                   sql.NullString
      Email                   string
      Password                string
    }
```

Como você poder ver, **Client** vai atender todas as nossas necessidades atuais e você 
vai terminar logo, claro, o código não é portável e usa dois tipos nativos do drive de 
banco SQL, **mssql.UniqueIdentifier** e **sql.NullString**, mas, este é um problema para 
você do futuro.

Como o futuro é amanhã e estamos vivendo o hoje, basta fazer algo tipo:

```golang
      var id mssql.UniqueIdentifier
      id.Scan(1)
      
      var phone sql.NullString
      phone.Scan("123456")
      
      var a = Client{
        Id: id,
        Phone: phone,
        Email: "user@company.com",
        Password: "pass",
      }
```

Como você pode ver, foi simples e prático popular **client** com dados e inserir no 
banco. Claro, estamos falando de um sistema complexo com várias tabelas grandes.

**Problema:**, o código não é portável e agora estamos no futuro! Fechamos contrato com 
uma empresa muito grande, pagando muito bem, mas, a empresa usa um banco noSQL e você não 
lembra mais como esse código foi feito (isto é um exemplo bem real, acredite em mim!).

Antes de prosseguir, um problema de usar códigos de terceiros, são pequenos erros, tipo, 
**sql.NullString** é, na verdade,

```golang
    type NullString struct {
      String string
      Valid  bool // Valid is true if String is not NULL
    }
```

Porém, **String** com 'S' maiúsculo é reservado pelo golang para ser a função 
obj.String(), mas, o compilador vai aceitar a construção **String string** dentro do 
**struct**. 

O problema disso é fato de todo tipo criado pelo desenvolvedor aceitar a função 
**func (el novoTipo) String() string {...}** como sendo uma função automática para 
converter o tipo em string, por exemplo, **fmt.Printf("%v", novoTipo)**.

Dica:
> **func (el novoTipo) String() string {...}** não tem ponteiro, ou seja, não pode ser 
> **func(el \*novoTipo)**

Vamos fazer a mesma coisa do modo certo e explicar:

Primeiro você vai criar um módulo **Client** seguindo a seguinte ideia, todo tipo 
customizado de terceiros deve poder ser substituído por um tipo nativo do Golang e 
vice-versa. Porém, as vezes isso é complicado e você necessita de tipos complexos, então, 
quando isto acontecer, você deve criar um módulo intermediário com todos os tipos 
necessários, mesmo que eles sejam uma cópia do original. 

Seguindo esta ideia, o tipo **mssql.UniqueIdentifier** é, na verdade, o tipo **[16]byte**, 
logo temos o código abaixo:

Arquivo: typeUniqueIdentifier.go
Pacote: client
```golang
  type UniqueIdentifier [16]byte
  
  func(el *UniqueIdentifier) Set(value interface{}) (err error) {
  
    // faz a conversão de tipos
    switch converted := value.(type) {
    case nil:
      *el = [16]byte{0x00}
  
    case int64:
      b := make([]byte, 16)
      // BigEndian e LittleEndian é a ordem como os bits são organizados, da direita para
      // a esqueda ou da esqueda para a direita
      // Basta respeitar a mesma ordem para recuperar os dados
      // Essa tecnica permite transformar qualquer dado em binário e arquivar.
      binary.LittleEndian.PutUint64(b, uint64(converted))
      for i := 0; i != 16; i += 1 {
        el[i] = b[i]
      }
  
    case string:
      var v int
      v, err = strconv.Atoi(converted)
      err = el.Set(int64(v))
  
    default:
      err = errors.New("invalid type")
    }
  
    return
  }
  
  // apenas a função String() funciona de forma automática, Int64() deve ser feita
  func(el UniqueIdentifier) Int64() int64 {
    b := make([]byte, 16)
    for i := 0; i != 16; i += 1 {
      b[i] = el[i]
    }
  
    // BigEndian e LittleEndian é a ordem como os bits são organizados, da direita para
    // a esqueda ou da esqueda para a direita
    // Basta respeitar a mesma ordem para recuperar os dados
    // Essa tecnica permite transformar qualquer dado em binário e arquivar.
    return int64(binary.LittleEndian.Uint64(b))
  }
  
  // Eu sempre faço a função String() para ajudar na hora do debug
  func(el UniqueIdentifier) String() string {
    return strconv.FormatInt(el.Int64(), 10)
  }
```

Basicamente, o código acima converte um tipo nativo no formato necessário para o 
SqlServer e vice-versa, tornando o código portável.

Arquivo: typeNullString.go
Pacote: client
```golang
    type NullString struct {
      // Acredito que o termo certo seria protected para value e valid, em vez de private
      value string

      // valid is true if String is not NULL
      valid bool 
    }
    
    func(el *NullString) Set(value interface{}) {
    
      el.valid = true
    
      switch converted := value.(type) {
      case nil:
        el.value = ""
        el.valid = false
    
      case int64:
        el.value = strconv.FormatInt(converted, 10)
    
      case string:
        el.value = converted
      }
    }
    
    func(el NullString) String() string {
      if el.valid == false {
        return "nil string"
      }
    
      return el.value
    }
```

Arquivo: typeClient.go
Pacote: client
```golang
    type Client struct {
      ID                      UniqueIdentifier
      Phone                   NullString
      Email                   string
      Password                string
    }
    
    func (el Client) ToDb() ClientSql {
      var id mssql.UniqueIdentifier
      id.Scan(el.ID.Int64())
    
      // el.Phone.'v'alue, funciona apenas dentro do mesmo módulo
      var phone sql.NullString = struct {
        String string
        Valid  bool
      }{String: el.Phone.value, Valid: el.Phone.valid}
    
      return ClientSql{
        ID: id,
        Phone: phone,
        Email: el.Email,
        Password: el.Password,
      }
    }
```

Arquivo: typeUniqueIdentifier.go
Pacote: clientSql
```golang   
    // este é um arquivo dentro do módulo client
    type ClientSql struct {
      ID                      mssql.UniqueIdentifier
      Phone                   sql.NullString
      Email                   string
      Password                string
    }
```

Agora vamos explicar o código acima:

Você teve um trabalhão e chegou a copiar os tipos nativos do SQL Server para o seu módulo
**client**, e o motivo disso foi: **portabilidade**! O termo mais importante para o 
sossego do seu eu do futuro.

Agora você tem um pacote **client** com a capacidade de receber tipos nativos Golang ou
previstos no pacote **client**, um pacote dominado por você, e o pacote **client** 
consegue converter tipos nativos para o banco de dados SQl Server.

Só que agora estamos no futuro, e o seu eu do futuro ainda não sabe, mas, em cinco 
minutos ele vai ser chamado para uma reunião, e todo mundo vai está muito nervoso. Então, 
o seu eu do futuro vai ouvir a frase: necessitamos mudar tudo para MongoDb o mais rápido 
possível, e se isto acontecer sem falhas, você vai merecer um aumento.

Regra de ouro:
> Código legado não quer dizer código ruim!
>  
> Código legado só que dizer: **a gente não usa mais este código**. 
>
> Código ruim é sinonimo de inexperiência. 

## OCP - Open/closed principle

Princípio do Aberto/Fechado - Você deve ser capaz de estender um comportamento de um 
objeto sem a necessidade de o modificar.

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
