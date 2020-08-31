> Nunca encontrei uma pessoa tão ignorante que não pudesse ter aprendido algo com sua ignorância. (Galileu Galilei - 15 de Fevereiro de 1564 a 8 de  Janeiro de 1642)

Princípio da Responsabilidade Única - Um objeto deve ter uma, e somente uma, 
responsabilidade para cuidar.

Esse é o princípio mais simples de todos e, ao mesmo tempo, o mais fácil de ser esquecido
a medida que escrevemos o código.

Minha dica é, deixe o código fluir e faça ele funcionar, depois, revise.

Basicamente, o **SRP - Single responsibility principle** diz para você dividir as funções
e os objetos de modo a cada um deles ser responsável apenas por uma coisa. Já o trabalho 
[**Cognitive Complexity**](http://www.literateprogramming.com/mccabe.pdf) do **Sr Thomas J. McCabe** e o **Kiss - Keep It Stupid Simple / 
Keep It Simple, Stupid!** complementam a visão do [**Uncle Bob**](http://www.cleancoder.com/products) te dizendo para deixar as 
funções pequenas e fáceis de entender.

Veja um exemplo de código real:

```golang
  func (el *Analytics) OnExecutionEndWithSuccess() {
    duration := time.Since(el.timeOnStarEvent)
  
    if duration > el.ExecutionSuccessDurationMax {
      el.ExecutionSuccessDurationMax = duration
    }
  
    if el.ExecutionSuccessDurationMin == 0 || el.ExecutionSuccessDurationMin > duration {
      el.ExecutionSuccessDurationMin = duration
    }
  
    el.ExecutionDurationEntireList = append(el.ExecutionDurationEntireList, executionInfo{Duration: duration, Error: error, Date: time.Now()})
    if len(el.ExecutionDurationEntireList) > KListMaxLength {
      el.ExecutionDurationEntireList = el.ExecutionDurationEntireList[1:]
    }
  
    el.ExecutionDurationSuccessList = append(el.ExecutionDurationSuccessList, executionInfo{Duration: duration, Error: false, Date: time.Now()})
    if len(el.ExecutionDurationSuccessList) > KListMaxLength {
      el.ExecutionDurationSuccessList = el.ExecutionDurationSuccessList[1:]
    }
  
    el.ExecutionDurationSuccessAverage = 0
    for _, durationEvent := range el.ExecutionDurationEntireList {
      el.ExecutionDurationSuccessAverage += durationEvent.Duration
    }
  
    el.ExecutionDurationSuccessAverage = time.Duration(int64(el.ExecutionDurationSuccessAverage) / int64(len(el.ExecutionDurationEntireList)))
  
    el.ConsecutiveSuccess += 1
    el.TotalSuccessCounter += 1
  
    el.ConsecutiveErrors = 0
  
    el.LastRoundError = false
  
    el.NumberCurrentExecutions -= 1
  }
```

Ela é uma função simples, faz algumas anotações de tempos de execuções, mas, você do 
futuro estará muito cansado e vai demorar mais a entender para que serve cada linha
da função, então, vamos refazer assim:

```golang
    func (el *Analytics) OnExecutionEndWithSuccess() {
      el.addExecutionTimeWithSuccess()
      el.incrementSuccessCounters()
      el.resetConsecutiveErrosCounter()
      el.resetRouteHasErrorOnLastRoundFlag()
      el.onExecutionEndCurrentExecutionsConterDecrementOne()
    }
```

Percebe como a função **OnExecutionEndWithSuccess()** ficou mais fácil de entender por
qualquer um?

Já o bloco todo de código ficaria assim:

```golang
    func (el *Analytics) OnExecutionEndWithSuccess() {
      el.addExecutionTimeWithSuccess()
      el.incrementSuccessCounters()
      el.resetConsecutiveErrosCounter()
      el.resetRouteHasErrorOnLastRoundFlag()
      el.onExecutionEndCurrentExecutionsConterDecrementOne()
    }

    func (el *Analytics) addExecutionTimeWithSuccess() {
      duration := el.getTimeInterval()
    
      el.calculateMaxExecutionSuccessDuration(duration)
      el.calculateMinExecutionSuccessDuration(duration)
      el.addExecutionTimeToEntireList(duration, false)
      el.addExecutionTimeToSuccessList(duration)
      el.calculateExecutionSuccessDurationAverage()
    }

    func (el *Analytics) getTimeInterval() time.Duration {
      return time.Since(el.timeOnStarEvent)
    }

    func (el *Analytics) calculateMaxExecutionSuccessDuration(duration time.Duration) {
      if duration > el.ExecutionSuccessDurationMax {
        el.ExecutionSuccessDurationMax = duration
      }
    }

    func (el *Analytics) calculateMinExecutionSuccessDuration(duration time.Duration) {
      if el.ExecutionSuccessDurationMin == 0 || el.ExecutionSuccessDurationMin > duration {
        el.ExecutionSuccessDurationMin = duration
      }
    }

    func (el *Analytics) addExecutionTimeToEntireList(duration time.Duration, error bool) {
      el.ExecutionDurationEntireList = append(el.ExecutionDurationEntireList, executionInfo{Duration: duration, Error: error, Date: time.Now()})
      if len(el.ExecutionDurationEntireList) > KListMaxLength {
        el.ExecutionDurationEntireList = el.ExecutionDurationEntireList[1:]
      }
    }
    
    func (el *Analytics) addExecutionTimeToSuccessList(duration time.Duration) {
      el.ExecutionDurationSuccessList = append(el.ExecutionDurationSuccessList, executionInfo{Duration: duration, Error: false, Date: time.Now()})
      if len(el.ExecutionDurationSuccessList) > KListMaxLength {
        el.ExecutionDurationSuccessList = el.ExecutionDurationSuccessList[1:]
      }
    }
    
    func (el *Analytics) calculateExecutionSuccessDurationAverage() {
      el.ExecutionDurationSuccessAverage = 0
      for _, durationEvent := range el.ExecutionDurationEntireList {
        el.ExecutionDurationSuccessAverage += durationEvent.Duration
      }
    
      el.ExecutionDurationSuccessAverage = time.Duration(int64(el.ExecutionDurationSuccessAverage) / int64(len(el.ExecutionDurationEntireList)))
    }
    
    func (el *Analytics) incrementSuccessCounters() {
      el.ConsecutiveSuccess += 1
      el.TotalSuccessCounter += 1
    }
    
    func (el *Analytics) resetConsecutiveErrosCounter() {
      el.ConsecutiveErrors = 0
    }
    
    func (el *Analytics) resetRouteHasErrorOnLastRoundFlag() {
      el.LastRoundError = false
    }
    
    func (el *Analytics) onExecutionEndCurrentExecutionsConterDecrementOne() {
      el.NumberCurrentExecutions -= 1
    }
```

Cada função faz o que ela se propõe a fazer, e somente o que ela se propõe a fazer, e nada 
mais. Isto deixa o código fácil de entender por qualquer um, e o mesmo vale para um 
objeto, onde nesse caso, o objeto seria o **Analytics** e a função única dele é gerar 
análises de execução, e somente só.

Porém, na vida real, nem sempre um objeto pode fazer uma coisa única, e quando isto 
acontecer, esse objeto com várias responsabilidades deve ser um objeto cheio de objetos
com responsabilidade única dentro dele, como aconteceu com a função 
**OnExecutionEndWithSuccess()**, onda a função dela é apenas orquestrar a execução das
demais funções.

> Excesso de funções muito pequenas deixam o código mais lento...

Isto é verdade, mas, nem tanto. Vamos pegar como exemplo o funcionamento de processador 
ARM.

Quando escrevemos um código em Golang, esse código vai ser convertido em binário, e 
binário tem uma relação de 1:1 com o assembly, a forma humana da linguagem de máquina. 
Logo, **el.addExecutionTimeWithSuccess()** vira a instrução assembly, **BL**, **Branch 
with Link** e a 
[documentação do **ARM**](https://developer.arm.com/documentation/ddi0222/b/instruction-cycle-times/branch-and-arm-branch-with-link) 
fala que **BL** leva três ciclos de máquina para ser executado.

Ou seja, a instrução assembly mais rápida de todas leva um ciclo de máquina para ser
executada, e todas as outras instruções têm tempos múltiplos do tempo de máquina.

Logo, se o núcleo estiver a 3.0GHz, uma chamada de função, sem parâmetros sendo passados, 
leva 1uS (0.000001S), um acréscimo de tempo depressível para a maioria das aplicações.

O grande resumo do que todos esses trabalhos querem dizer é: sempre escreva um código 
para ser lido por um programador cansado e sem tempo.

As minhas dicas pessoais são: 

Escreva o seu código e faça funcionar. Depois de funcionar, refaça o mesmo código e veja 
como a segunda versão fica melhor do que a primeira, então, refaça e veja como terceira 
versão fica melhor do que a segunda. 

Pegue este hábito até o dia em que ele não seja mais necessário. A única maneira de 
ganhar experiência é fazer;

Leia código de outros programadores e analise como eles resolvem problemas. Eu 
particularmente cresci muito lendo o código fonte de outras pessoas, principalmente os
do próprio Golang;

Arrume uns amigos e discuta código com eles, é sempre bom ver a opinião de outras pessoas.
Eu gosto muito de discutir a forma de fazer as coisas com o 
[**Rodrigo Carneiro**](https://www.linkedin.com/in/rodrigoteoria/) pela experiência dele;

Antes de começar um projeto, discuta as suas ideias de como implementar com os amigos e 
colegas da área. Meu amigo [**Dimi**](https://www.linkedin.com/in/dimiantoni/) é fera nisso.

Um dia, você vai participar de um projeto super longo e não vai ter medo de mudanças. 
Nesse dia, você vai ter conseguido.