> Ignorância, quando não mata, dá a luz (filosofia de boteco)

Dependendo de como os microsserviços são configurados, é comum o uso de environment vars 
para configurar os serviços dentro do servidor de aplicação, porém, este pode ser um 
trabalho tedioso e uma variável pode ser esquecida.

Em um projeto na qual participei, os desenvolvedores passaram uma semana procurando 
falhas nos drivers do código, quando o erro era uma única variável esquecida.

Para evitar isto, hoje, uso um código parecido com o código abaixo. A função dele é
abortar a execução do microsseviço e abortar a propagação do erro.

```go
package main

import (
  "errors"
  "fmt"
  "os"
  "strconv"
)

type SecureEnvVar struct {
  EnvVar   string
  Dest     interface{}
  Critical bool
}

func main() {

  var err error
  var destination string

  var list = []SecureEnvVar{
    {
      EnvVar:   "server_env_var",
      Dest:     &destination,
      Critical: true,
    },
  }

  for _, item := range list {
    tmp := os.Getenv(item.EnvVar)
    if item.Critical == true && tmp == "" {
      err = errors.New("configuration error: environment var '" + item.EnvVar + "' not found")
      panic(err)
    }

    switch converted := item.Dest.(type) {
    case *int:
      if tmp == "" {
        tmp = "0"
      }
      *converted, err = strconv.Atoi(tmp)
      if err != nil {
        panic(err)
      }

    case *bool:
      if tmp == "" {
        tmp = "false"
      }
      *converted, err = strconv.ParseBool(tmp)
      if err != nil {
        panic(err)
      }

    case *string:
      *converted = tmp
    }
  }

  fmt.Printf("destination: %v", destination)
}
```

##### Trabalhando com ponteiros no código acima:

**item.Dest** é uma interface, por isto, **item.Dest = tmp** escreve um novo valor dentro 
da interface, mas, **switch converted := item.Dest.(type)** converte a variável de nome 
**converted** no ponteiro contido dentro da interface.

A dica final é colocar um valor padrão antes de chamar as funções do pacote **strconv**
para evitar erro de conversão.
