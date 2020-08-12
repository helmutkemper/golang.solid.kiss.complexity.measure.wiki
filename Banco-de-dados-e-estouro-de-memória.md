> A vida tem duas regras básicas e se você não as entender, você não entendeu a vida:
>
> Tudo na vida, incluindo a própria vida é uma concessão de 24h e pode ser que você não tenha mais 24h, por isto, faça por onde merecer;
>
> Aconteça o que acontecer, siga em frente. Se foi algo ruim, fique triste, aprenda e siga em frente. Se foi algo bom, comemore, aprenda e siga em frente. Mas, sempre siga em frente.

Este é um código perigoso, feito para consumir muita memória e travar o computador 
inteiro por falta de memória.

Imagine o seguinte cenário, estamos em uma instituição bancaria com grandes quantidades 
de movimentações financeiras diárias e necessitamos pegar dados de um banco de dados para 
uma aplicação de segurança qualquer. Esse é um microsserviço rodando dentro de um 
container e este container tem pouca memória, pois, o servidor tem outros serviços 
rodando em paralelo.

As vezes, esse código roda, as vezes esse código trava o computador/container inteiro e 
log não registra absolutamente nada.

O ponto importante aqui é, você não tem acesso/controle aos dados contidos no banco de 
dados e a sua função é converter o formato dos dados contidos no banco de dados em um 
formato usado por outro software de terceiros para ser processado.

Você recebeu a missão de fazer funcionar, mas, você não tem ideia se esse código vai 
rodar em uma máquina dedicada ou um container com apenas 500MB de RAM liberado para ele.

A função **MyDatabaseDataSource()** foi feita para ser exagerada, mas, ela representa 
um **SELECT \* FROM tabela INNER JOIN outra_tabela ...** e você não tem controle sobre o 
volume de dados retornado e nem sobre a memória RAM disponível.

```golang
  package main
  
  import (
    "fmt"
    "math/rand"
    "runtime"
    "time"
  )
  
  func MyDatabaseDataSource() (data [][]byte) {
    data = make([][]byte, 0)
    var line = make([]byte, 0)
    randSource := rand.NewSource(time.Now().Unix())
    random := rand.New(randSource)
    total := random.Intn(1000)
    for found := 0; found != total; found += 1 {
      for i := 0; i != 1024*1024*1024; i += 1 {
        line = append(line, byte(random.Intn(255)))
      }
      data = append(data, line)
    }
  
    return
  }
  
  func main() {
    var bigDataInMemory = make([][]byte, 0)
    var m runtime.MemStats
  
    for i := 0; i != 100; i += 1 {
      bigSpaceInMemory := MyDatabaseDataSource()
      bigDataInMemory = append(bigDataInMemory, bigSpaceInMemory...)
  
      runtime.ReadMemStats(&m)
      fmt.Printf("Alloc = %v MiB\n", bToMb(m.Alloc))
      fmt.Printf("TotalAlloc = %v MiB\n", bToMb(m.TotalAlloc))
      fmt.Printf("Sys = %v MiB\n\n", bToMb(m.Sys))
    }
  
    processaDados(bigDataInMemory)
  }
  
  func processaDados(dado [][]byte) {
  
  }
  
  func bToMb(b uint64) uint64 {
    return b / 1024 / 1024
  }
```

O grande erro, e é um erro bem comum, é pegar todos os dados para só depois poder 
processar os dados e não usar ponteiro para passar os dados. Veja os erros nas linhas:

```golang
    bigDataInMemory = append(bigDataInMemory, bigSpaceInMemory...)
    ...
    processaDados(bigDataInMemory)
```

Evite fazer isto sempre que possível. Processe cada linha do banco separadamente, mesmo 
que isto fique mais lento, ou o container pode travar de forma tão inesperada que o log 
não registrara evento algum.

O outro ponto que não deve passar despercebido é o uso do ponteiro.

Imagine o seguinte, você tem um dado qualquer e esse dado ocupa 1KB na memória. 
Quando o dado é passado por uma chamada de função comum, sem ponteiro, 1KB de dado vai
ser copiado na pilha e depois a função vai ser chamada para receber e processar o dado.
Isso vai fazer com que o mesmo dado passe a ocupar 2KB de memória e demore mais tempo
para ser processado, pois, tem o tempo da cópia.

Para pequenas quantidades de dados, sem problemas, porém, quando o dado é grande e a 
memória pequena, a coisa pode complicar muito.

```golang
  package main

  import (
    "fmt"
    "math/rand"
    "runtime"
    "time"
  )

  func MyDatabaseDataSource() (data [][]byte) {
    data = make([][]byte, 0)
    var line = make([]byte, 0)
    randSource := rand.NewSource(time.Now().Unix())
    random := rand.New(randSource)
    total := random.Intn(1000)
    for found := 0; found != total; found += 1 {
      for i := 0; i != 1024*1024*1024; i += 1 {
        line = append(line, byte(random.Intn(255)))
      }
      data = append(data, line)
    }

    return
  }

  func main() {
    var m runtime.MemStats

    for i := 0; i != 100; i += 1 {
      bigSpaceInMemory := MyDatabaseDataSource()
      processaDados(&bigSpaceInMemory)
      bigSpaceInMemory = make([][]byte, 0)
      runtime.GC()

      runtime.ReadMemStats(&m)
      fmt.Printf("Alloc = %v MiB\n", bToMb(m.Alloc))
      fmt.Printf("TotalAlloc = %v MiB\n", bToMb(m.TotalAlloc))
      fmt.Printf("Sys = %v MiB\n\n", bToMb(m.Sys))
    }
  }

  func processaDados(dado *[][]byte) {

  }

  func bToMb(b uint64) uint64 {
    return b / 1024 / 1024
  }
```

Com a mudança no código, agora temos:

```golang
    bigSpaceInMemory := MyDatabaseDataSource()
    processaDados(&bigSpaceInMemory)
```

Isto faz o dado ser processado de imediato e consumir menos memória. Mas, o pulo do gato
está em:

```golang
  bigSpaceInMemory = make([][]byte, 0)
  runtime.GC()
```

Meu pai sempre me dizia que pulo do gato não se ensina, pulo do gato se pega no ar, então
não esqueça esta parte muito importante. Golang tem o conceito de **garbage colector** 
para limpar memória e isto faz o dado ficar na memória enquanto houver uma referência a 
ele.

Então, **bigSpaceInMemory = make([][]byte, 0)** mata a referência ao espaço de memória
usado para arquivar **bigSpaceInMemory** e em seguida, **runtime.GC()** faz parar toda a 
execução do código para limpar toda a memória não usada de forma forçada.

Isto é mais lento, mas, isto garante sempre o menor uso possível de memória, 
principalmente para se trabalhar com container.