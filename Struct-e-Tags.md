Quando comecei com o Golang, sempre via as tags para conversão de json e imaginava como 
fazer as minhas próprias tags.

O exemplo mais conhecido de tag deve ser o uso no pacote json, como no exemplo abaixo:
```golang
package main

import (
  "encoding/json"
  "fmt"
)

type User struct {
  Name string `json:"name"`
  Email string `json:"user"`
  Password string `json:"pass"`
}

func main() {
  var err error
  var out []byte

  var user = User{
    Email: "mail@com",
    Password: "pass",
  }

  out, err = json.Marshal(&user)
  if err != nil {
    panic(err)
  }

  fmt.Printf("%s", out)
}
```

O código acima vai imprimir:
```json
{"name":"","user":"mail@com","pass":"pass"}
```

Agora vamos imaginar uma função para converter o struct em json e verificar se todos os
campos obrigatórios foram preenchidos.
```golang
  type User struct {
    Name string `json:"name" required:"true"`
    Email string `json:"user" required:"true"`
    Password string `json:"pass" required:"true"`
  }
```

O segredo do Golang é entender reflexão, mas, isto é para outro texto. Basicamente, 
o pacote de reflexão implementa análises de memória em tempo real, permitindo ao programa
manipular objetos com tipos arbitrários.

```golang
package main

import (
  "encoding/json"
  "errors"
  "fmt"
  "os"
  "reflect"
  "strconv"
)

type User struct {
  Name string `json:"name" required:"true"`
  Email string `json:"user" required:"true"`
  Password string `json:"pass" required:"true"`
}

func (el *User) verify() (err error) {
  var tagKey string
  var required bool

  element := reflect.ValueOf(el).Elem()
  for i := 0; i < element.NumField(); i += 1 {
    field := element.Field(i)
    typeField := element.Type().Field(i)
    name := typeField.Name
    tag := typeField.Tag

    tagKey = tag.Get("required")
    
    if tagKey == "" {
      tagKey = "false"
    }
    
    required, err = strconv.ParseBool(tagKey)
    if err != nil {
      return
    }

    if required == true && field.String() == "" {
      err = errors.New("field "+name+" is required")
      return
    }
  }

  return
}

func (el *User) ToJson() (js []byte, err error) {

  err = el.verify()
  if err != nil {
    return
  }

  js, err = json.Marshal(el)
  if err != nil {
    return
  }

  return
}

func main() {
  var err error
  var out []byte

  var user = User{
    Name: "Silva Sauro",
    Password: "pass",
  }

  out, err = user.ToJson()
  if err != nil {
    fmt.Printf("Error: %v", err)
    os.Exit(1)
  }

  fmt.Printf("%s", out)
}
```

### Passo a passo

A tag é opcional, e as regras são:
* Deve ficar entre aspas simples, **``**; 
* Ser separada por espaços, exemplo: **`json:"name" required:"true"`**;
* Ter uma chave única formada por letras, números sao opcionais;
* O valor deve está em aspas duplas;
* A chave e o valor devem ser separados por dois pontos sem espaço.

Exemplo:
```golang
type User struct {
  Name string `json:"name" required:"true"`
  Email string `json:"user" required:"true"`
  Password string `json:"pass" required:"true"`
}
```

A função de verificação, abaixo, deve seguir as boas regras, por isto, existe uma função
pequena com a responsabilidade única de verificar os dados e os valores de retorno são
nomeados. Isto deixa o código mais claro e facilita programadores cansados a não se 
perderem. 
```golang
func (el *User) verify() (err error) {
  var tagKey string
  var required bool

  element := reflect.ValueOf(el).Elem()
  for i := 0; i < element.NumField(); i += 1 {
    field := element.Field(i)
    typeField := element.Type().Field(i)
    name := typeField.Name
    tag := typeField.Tag

    tagKey = tag.Get("required")

    if tagKey == "" {
      tagKey = "false"
    }

    required, err = strconv.ParseBool(tagKey)
    if err != nil {
      return
    }

    if required == true && field.String() == "" {
      err = errors.New("field "+name+" is required")
      return
    }
  }

  return
}
```

O primeiro passo é percorrer a estrutura do **struct{}** como se fosse um array:
```golang
  element := reflect.ValueOf(el).Elem()
  for i := 0; i < element.NumField(); i += 1 {
    ...
  }
```

Pegar os dados do campo dentro do **struct{}**:
```golang
  field := element.Field(i)
  typeField := element.Type().Field(i)
  name := typeField.Name
  tag := typeField.Tag
```

Pegar o valor da tag:
```golang
  tagKey = tag.Get("required")
```

O valor escolhido por mim, foi o booleano, logo, a tag é opcional e booleano deve ser 
sempre **true**/**false**, ou seja, uma string vazia não é aceita pelo Golang e vai dar 
erro.
```golang
  if tagKey == "" {
    tagKey = "false"
  }

  required, err = strconv.ParseBool(tagKey)
  if err != nil {
    return
  }
```

Resta verificar o valor final e retornar:
```golang
  if required == true && field.String() == "" {
    err = errors.New("field "+name+" is required")
    return
  }
```

Como deu para vê, a tag é uma ferramenta poderosa e fácil de ser implementada.