Nesse ponto do código, uma fonte de dados simples foi criada e testada para as situações
previstas inicialmente. O próximo passo, é permitir a portabilidade do código, ou seja,
uma fonte de dados é muito importante, mas, uma fonte de dados não pode ser um banco de 
dados, tem que ser QUALQUER banco de dados, API, ou qualquer tecnologia nova.

## Usar MVC, MVP ou MVVM

É muito bom conhecer estas técnicas, mas, **vou ser chato**: elas só existem porque as 
pessoas não estudam orientação a objeto.

Quando comecei com PHP, algumas pessoas costumavam misturar código PHP, SQL e HTML tudo
no mesmo lugar. Era o reino do caos. O manifesto do SOLID é, na verdade, um grito pela
orientação a objeto, e técnicas como o MVC, MVP e MVVM são uma forma de normatizar a 
organização do código, justamente por falta de orientação a objeto.

Na época do PHP 4, comecei a explicar a um amigo como eu organizava o código e do nada 
ele exclamou algo tipo: você está copiando as técnicas lá da empresa... e eu só 
expliquei, isto é orientação a objeto e está descrito em livros.

**Um bom código tem as funções isoladas em camadas, e uma camada deve poder ser 
substituída por outra camada compatível sem risco ao funcionamento do sistema.**

Nossa fonte de dados, tem as funções iniciais abaixo:
```golang
  AddRoute()
  GetStretchByDestination()
  GetStretchByOrigin()
```

Vamos então criar um módulo contendo uma interface assim:
```golang
package testDataSourceInterface

import "commomTypes"

type TestDataSourceInterface interface{

  // Adiciona uma nova rota a fonte de dados
  AddRoute(
    origin commomTypes.Origin,
    destination commomTypes.Destination,
    price commomTypes.Price,
  )

  // Pega a rota pelo destino
  GetStretchByDestination(
    destination commomTypes.Destination,
  ) (
    stretchList []commomTypes.RouteStretch,
    err error,
  )

  // Pega a rota pela origem
  GetStretchByOrigin(
    origin commomTypes.Origin,
  ) (
    dataList []commomTypes.RouteStretch,
    err error,
  )
}
```

Na prática, o que fiz, foi:
```golang
package testDataSourceInterface

type TestDataSourceInterface interface{

}
```

Depois copiei e colei o cabeçalho das funções desejadas, **exatamente** como estas estão 
no código. 

Perceba: **exatamente** é uma parte bem importante do processo. Os nomes das funções, 
parâmetros de entrada e saída devem ser idênticos para todas as funções, sem exceção, ou 
a coesão da interface será perdida e o Golang vai acusar erro.

Feito isto, vamos testar:
```golang
package main

import (
  "commomTypes"
  "fmt"
  "testDataSource"
  "testDataSourceInterface"
)

func main() {
  var err error
  var dataList []commomTypes.RouteStretch

  var tds testDataSourceInterface.TestDataSourceInterface
  tds = &testDataSource.TestDataSource{}

  tds.AddRoute("Recife", "João Pessoa", commomTypes.Price(20))
  dataList, err = tds.GetStretchByOrigin("Recife")
  if err != nil {
    panic(err)
  }

  fmt.Printf("%+v", dataList)
}
```

A variável **tds** foi criada como uma interface, no sentido de contrato de código, ou 
seja, qualquer objeto com as três funções, **AddRoute()**, **GetStretchByDestination()**
e **GetStretchByOrigin()** da mesma forma declarada na interface, pode ser usado.

Entendeu? Você pode fazer um objeto especializado em MongoDB, PostgreSQL, API AWS ou 
qualquer tecnologia a disposição, basta o objeto ter as mesmas funções do cabeçalho.

```golang
  var tds testDataSourceInterface.TestDataSourceInterface
```

**tds** recebe o ponteiro do objeto, compatível com a interface, a ser usado.

```golang
  tds = &testDataSource.TestDataSource{}
```

O comportamento das funções **AddRoute()** e **GetStretchByOrigin()**, já conhecemos.

```golang
  tds.AddRoute("Recife", "João Pessoa", commomTypes.Price(20))
  dataList, err = tds.GetStretchByOrigin("Recife")
  if err != nil {
    panic(err)
  }
```

O pacote **fmt**, ou format, é bem útil para usar o terminal. 

```golang
  fmt.Printf("%v", dataList)
  // [{Recife João Pessoa 20}]

  fmt.Printf("%+v", dataList)
  // [{Origin:Recife Destination:João Pessoa Price:20}]
```

A outra beleza da interface é permitir **mockups**, dados falsos, porém, próximo ao real, 
para testes enquanto o código principal não fica pronto.

```golang
package main

import (
  "commomTypes"
  "fmt"
  "testDataSourceInterface"
)

func main() {
  var err error
  var dataList []commomTypes.RouteStretch

  var tds testDataSourceInterface.TestDataSourceInterface
  tds = &Mockups{}

  tds.AddRoute("Recife", "João Pessoa", commomTypes.Price(20))
  dataList, err = tds.GetStretchByOrigin("Recife")
  if err != nil {
    panic(err)
  }

  fmt.Printf("%+v", dataList)
}

type Mockups struct{}

// Adiciona uma nova rota a fonte de dados
func (el *Mockups)AddRoute(
  origin commomTypes.Origin,
  destination commomTypes.Destination,
  price commomTypes.Price,
) {
  fmt.Printf("{Origin:%v Destination:%v Price:%v}", origin, destination, price)
}

// Pega a rota pelo destino
func (el *Mockups)GetStretchByDestination(
  destination commomTypes.Destination,
) (
  stretchList []commomTypes.RouteStretch,
  err error,
) {
  stretchList = []commomTypes.RouteStretch{
    {
      Origin:      "Recife",
      Destination: "João Pessoal",
      Price:       20,
    },
  }
  return
}

// Pega a rota pela origem
func (el *Mockups)GetStretchByOrigin(
  origin commomTypes.Origin,
) (
  dataList []commomTypes.RouteStretch,
  err error,
) {
  dataList = []commomTypes.RouteStretch{
    {
      Origin:      "Recife",
      Destination: "João Pessoal",
      Price:       20,
    },
  }
  return
}
```

> Várias interfaces pequenas funcionam melhor do que uma interface única, não se esqueça.
