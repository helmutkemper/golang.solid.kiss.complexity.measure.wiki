Antes de continuar, vamos entender o **sync.Mutex** e a concorrência em threads.

Por pura curiosidade, thread começou na Nasa para permitir um único núcleo de processador
dá a impressão de rodar várias partes do código simultaneamente durante a ida à Lua, e 
isso já me salvou em projetos Arduino.

No nosso caso, a thread é quando um código Golang gera um novo processo e começa a fazer 
algo em paralelo ao código principal de forma autônoma.

A thread é infinitamente útil, mas, o seu código não pode induzir mais de um processo a
escrever no mesmo lugar da memória ao mesmo tempo, ou o código vai travar.

Veja o exemplo abaixo, as vezes ele trava, as vezes não.
```golang
package main

type Insecure map[int]interface{}

func main() {
  var list Insecure = make(map[int]interface{})

  for i := 0; i != 10; i += 1 {
    go listWrite(i, &list)
  }
}

func listWrite(i int, list *Insecure) {
  (*list)[i] = true
}
```

A thread em Golang é chamada na forma de função e começar com a palavra reservada **go**,
como em **go listWrite(i, &list)**.

Como curiosidade, a função também pode ser anônima:
```golang
package main

type Insecure map[int]interface{}

func main() {
  var list Insecure = make(map[int]interface{})

  for i := 0; i != 100; i += 1 {
    go func(i int, list *Insecure) {
      (*list)[i] = true
    } (i, &list)
  }
}
```

Depois de tentar rodar o código, o Golang vai retornar o erro **fatal error: concurrent 
map writes** e travar o código.

Agora vamos fazer a mesma coisa de forma segura:
```golang
package main

import "sync"

type Secure struct{
  data map[int]interface{}
  sync.Mutex
}

func(el *Secure) Add(key int, value interface{}) {
  el.Lock()
  defer el.Unlock()
  
  if len(el.data) == 0 {
    el.data = make(map[int]interface{})
  }

  el.data[key] = value
}

func main() {
  var list Secure

  for i := 0; i != 100; i += 1 {
    go listWrite(i, &list)
  }
}

func listWrite(i int, list *Secure) {
  list.Add(i, true)
}
```

## Passo a passo

O **struct{}** permite encapsular o mapa dentro de um novo tipo complexo.

```golang
type Secure struct{
  data map[int]interface{}
  sync.Mutex
}
```

A função **Add()** permite adicionar uma nova chave ao mapa com todo o suporte que ele
necessita.

```golang
func(el *Secure) Add(key int, value interface{}) {
  el.Lock()
  defer el.Unlock()
  
  if len(el.data) == 0 {
    el.data = make(map[int]interface{})
  }

  el.data[key] = value
}
```

**el.Lock()** trava a função **Add()** e faz qualquer nova chamada de **Add()** esperar
até **el.Unlock()** ser executado.

```golang
  el.Lock()
  defer el.Unlock()
```

Em seguida, o mapa é inicializado, por garantia.

```golang
  if len(el.data) == 0 {
    el.data = make(map[int]interface{})
  }
```

Só depois de todas as restrições de segurança verificadas, a chave tem o seu valor 
adicionado ou alterado.

```golang
  el.data[key] = value
```

Por isto, não estranhe nos códigos o uso de **sync.Mutex**, mesmo quando desnecessário.

**Lembre-se:** escrava o código como **se houvesse amanhã**, pois, provavelmente, será você o 
encarregado de fazer mudanças as pressas em um código que você nem lembra mais se existe.
