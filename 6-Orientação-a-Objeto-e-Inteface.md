Por experiência própria, demorei muito entre o dia onde estudei orientação a objeto e o dia onde realmente comecei a pensar em orientação a objeto. 
Se você ainda está a estudar, ou faz pouco tempo, não se preocupe, você, provavelmente vai demorar a entender esta afirmação, pois, é muito mais fácil pensar sem ela.

A base da orientação a objeto em Golang é o **[Struct{}](https://gobyexample.com/structs)**. Na prática, o struct é um tipo definido pelo usuário com a capacidade de agrupar vários outros tipos e funções.

Veja o seguinte código genérico de exemplo:

```
  class Quadrado implements Area{
    private var comprimento;
    
    public function set(x) {
      comprimento = x
    }
    
    public function area() {
      return comprimento * comprimento
    }
  }
  
  class Circulo implements Area{
    private var comprimento;
    private var raio;
    
    public function set(x) {
      comprimento = x
    }
    
    public function getRaio() {
      return comprimento/2
    }
    
    public function area() {
      return math.PI * getRaio()*getRaio()
    }
  }
  
  interface Area{
    function set(x)
    area()
  }
```

Esse é um código simples onde há duas classes, uma para calcular a área de um quadrado e outra para calcular a área de um círculo além de uma interface simples.

Todos os livros lidos por mim se concentravam muito na classe e explicavam um monte de coisas sobre ela, mas, hoje vejo a interface como sendo uma parte muito importante e vou começar por ela.

A interface é um simples contrato de como todas as funções públicas vão ser quando estiverem prontas, por tanto, ela deveria ser a primeira coisa a ser montada em um trabalho em grupo.

Na prática, o grupo vai se reunir e imaginar algo tipo, temos dois grupos de trabalho, o primeiro grupo vai trabalhar nas funcionalidades de como implementar a área de um círculo e o segundo grupo vai implementar as funcionalidades de cálculo da área de um quadrado.
Os grupos discutem e decidem, necessitamos no mínimo de dois métodos, um para definir o valor e outro para pegar o resultado da área.
É nesse ponto onde a interface se mostra extremamente eficiente. Ela é um contrato a ser seguido por todos os grupos, mas, a interface é um contrato de funções mínimas, e não uma armadilha a suas classes. Na prática, a sua classe vai ter obrigatoriamente os mesmos métodos com os mesmos tipos da interface, mas, isto não obriga a ter apenas eles, por isto, na segunda classe há um método a mais, o getRaio().

Agora vamos imaginar o seguinte, existe um terceiro grupo, inesperado, encarregado de montar uma interface gráfica. Obviamente, esse grupo necessita de mais tempo para confeccionar uma interface gráfica surpresa do que os desenvolvedores necessitam para implementar, mas, como em todo projeto, o tempo é muito apertado e eles não podem esperar as funcionalidades ficarem prontas.

A grande beleza da interface é o fato dela permitir dados "mokados", ou seja, dados fantasia próximos ao real e com a finalidade de permitir o grupo da interface gráfica começar a trabalhar enquanto o resto fica pronto.

Por exemplo:

```
  class Mokado implements Area{
    public function set(x) {
      
    }
    
    public function area() {
      return 16
    }
  }

  interface Area{
    function set(x)
    area()
  }
```

Como dá para ver no exemplo acima, a classe **Mokado** compila e é funcional a ponto da equipe de interface gráfica começar a trabalhar e vê se a parte dela funciona como esperado.

Porém, além de tudo, a interface também é a base da mudança inesperada de forma mais segura, e falaremos disso mais tarde.

O outro ponto a ser lembrado é o **ISP - Interface segregation principle**, ou princípio da segregação de interfaces - Muitas interfaces específicas são melhores que uma interface única geral.

Na prática, isto diz o seguinte, faça interfaces específicas para grupo de funcionalidades específicas.

Imagine um código de player de vídeo. Ele necessita de um monte de controles de vídeo, tipo, play, pausa, velocidade, legenda, etc.
Você pode fazer uma interface gigante com todas as funcionalidades, provavelmente vai funcionar, mas, pode ser um tiro no pé e o **ISP** é justamente para evitar isto, ou seja, crie uma interface para as funções básicas de vídeo, tipo, play e pausa, e crie outra para as funções de legendas, e assim por diante.

O grande segredo é: divida as suas interfaces em grupos por necessidade.

Agora vamos ver a mesma coisa pelo ponto de vista do Golang antes de continuar.

```go
  import "math"
  
  type Quadrado struct {
    comprimento float64 // 'c'omprimento = private e 'C'omprimento = public
  }
  
  func(el *Quadrado) Set(comprimento float64) {
    el.comprimento = comprimento
  }
  
  func(el *Quadrado) Area() float64 {
    return el.comprimento * el.comprimento
  }

  type Circulo struct {
    comprimento float64
    raio float64
  }
  
  func(el *Circulo) Set(comprimento float64) {
    el.comprimento = comprimento
  }
  
  func(el *Circulo) Area() float64 {
    return el.GetRaio() * el.GetRaio() * math.Pi
  }
  
  func(el *Circulo) GetRaio() float64 {
    return el.comprimento/2
  }
  
  type Area interface {
    Set(comprimento float64)
    Area() float64
  }
```

No exemplo temos o equivalente a uma classe escrita em Golang.
Nos livros, você vai ver três formas de escrever uma função associada a um struct:
* Separando todas as funções de forma padronizada; 
* Com a função implementada em outro local e sendo apontada; 
* Escrever a função dentro do próprio struct.

Primeira regra, caso você goste de escrever as funções dentro do struct, para você, **Kiss** quer dizer **Keep It Simple, Stupid!**, caso contrario, **Kiss** quer dizer **Keep It Stupid Simple** e não se iluda, se você pensa que isso foi grosseria, espera até uma outra pessoa receber seu código e ouvir algo tipo, você só vai para casa hoje depois disso ficar pronto.

Segunda regra, só aponte para uma função se você necessitar reescrever uma função que já existe, caso contrário, siga o padrão acima e deixa tudo muito claro.

```golang
  import "math"
  
  type Quadrado struct {
    comprimento float64 // 'c'omprimento = private e 'C'omprimento = public
  }
  
  func(el *Quadrado) Set(comprimento float64) {
    el.comprimento = comprimento
  }
  
  func(el *Quadrado) Area() float64 {
    return el.comprimento * el.comprimento
  }

```

Como regra simples, a primeira letra maiúscula para nomes de chaves dentro do struct ou nomes de funções as tornam públicas, e letras minúsculas privadas.

**func(el \*Quadrado) Set(comprimento float64)** é uma função pertencente ao struct Quadrado, e **el \*Quadrado** define o termo **el** como sendo o **this** de várias linguagens, onde **el \*Quadrado** permite o valor dentro do struct ser alterado e **el Quadrado**, sem o asterisco de ponteiro, permite apenas a leitura do valor.

No início, eu sempre usava termos mais explicativos para o **el**, tipo, **func(elementoDeArea \*Quadrado) Set(comprimento float64)**, mas, a prática mostrou a necessidade de copiar/colar muito cabeçalho de função, e hoje coloco simplesmente **el** de element.

```golang
  type Area interface {
    Set(comprimento float64)
    Area() float64
  }
```

Já o uso da interface é bem simples, basta apontar o objeto assim: **var variável nomeInterface = &nomeStruct{}**

```golang
  var a Area = &Quadrado{}
      a.Set(16.0)
  fmtPrintf("área: %v\n", a.Area())
```

Para o desenvolvedor, apenas definir o tipo da variável como sendo a interface, **var a Area**, já faz o editor reconhecer e usar o autocompletar.

> Meu código só vai ser desenvolvido por mim e eu não necessito disso...

Nunca cometa o erro de não criar a interface. Tecnicamente, a interface é apenas um contrato, mas, na verdade, ela é um grande salva-vidas para quando os parâmetros de projeto mudam do dia para a noite.

Entenda agora a beleza da interface em Golang no exemplo abaixo:

```golang
  var a Area
      a = &Quadrado{}
      a.Set(16.0)
      fmtPrintf("área do quadrado: %v\n", a.Area())
      
      // circulo é um objeto completamente diferente
      a = &Circulo{}
      a.Set(16.0)
      fmt.Printf("área do círculo: %v\n", a.Area())
```

Esse é um exemplo bem simples e serve apenas de exemplo, mas, o ponto aqui é o seguinte, a interface **Area** foi feita para calcular área de figuras planas. Logo temos, **a = &Quadrado{}** permite ao ponteiro de interface **a** calcular a área de um quadrado, e **a = &Circulo{}** permite ao mesmo ponteiro calcular a área de um circulo, apenas mudando uma linha, ou seja, o código pode mudar e crescer de forma segura se houver um contrato bem escrito.

Um exemplo real simples, muito comum e simples de acontecer, o projeto foi feito para usar MySql e já faz dois anos que trabalhamos nele, mas, hoje surgiu um cliente muito grande e ele só trabalha com PostgreSQL e a reunião é para ontem.

Regra simples para poupar muito tempo a você do futuro: sempre monte um objeto em vez de usar o objeto padrão criado por outras pessoas para todos os pontos do código importantes, por mais remota que seja esta possibilidade de mudança, e monte a sua interface para ela.

Exemplo prático:

```golang
  // código original de exemplo
  db, err := sql.Open("mysql", "root:password@tcp(127.0.0.1:3306)/test")
```

Nesse ponto, há vários problemas, tipo, o MongoDB tem métodos totalmente diferentes e é uma possibilidade bem real de acontecer um dia.
Pode ser que o drive de banco fique obsoleto por algum motivo qualquer. 

Exemplo real, um dia apareceu um texto tipo "esse código não é muito bom e eu não recomendo mais que seja usado" no repositório do drive mais usado para MongoDB em golang, o que é muito ruim, mas, para piorar, há ainda o fato não haver obrigação nenhuma de quem fez o novo drive de seguir o drive antigo.

Por isto, eu faria algo parecido como exemplo abaixo.

```golang
  const (
    KConnectionTypeTcp TypeConn iota + 1
    KConnectionTypeUdp
  )
  
  type BancoDeDados interface {
    User(user string)
    Password(pass string)
    TypeConnection(typeConn TypeConn)
    Host(host string)
    Port(port string)
    Connect() error
  }
  
  type MySql struct {
    db *sql.MySQLDriver
    ...
  }
  
  func(el *MySql) Connect() error {
    if el.user == "" {
      return erros.New("user name not set")
    }
    
    ...
    
    el.db.Open("mysql", el.user + ":" + el.password + "@(" + el.host + ":" + el.port + ")/" + el.dbName )
  }
```

Isso dá um pouco de trabalho inicial, mas, isto salva a vida quando algo muda no projeto, e todo programador sabe, o projeto muda o tempo todo.

Apenas para deixar bem claro, crie um encapsulamento para todos os códigos críticos e tente deixar o objeto dele com funções genéricas, assim, você pode usar uma interface e apenas mudar o ponteiro do objeto sempre que houver necessidade de mudanças críticas no código.

> Motivação: Lá pelo início dos anos 2000 assinei um contrato pagando muito bem para fazer um projeto em MySql e tudo foi feito no prazo combinado e entregue conforme o contrato. No dia da apresentação técnica para o pessoal da implantação, o técnico responsável diz: nós só trabalhamos com Postgre e o sistema tem de mudar... cobrei um valor bem alto e pedi 30 dias; fui para casa, mudei uma string, testei e segui a vida de forma mais feliz.

Entendeu a beleza do encapsulamento junto com interface em golang? O contrato permite mudanças seguras. Apenas lembre de fazer várias interfaces, uma para cada grupo de funcionalidade.