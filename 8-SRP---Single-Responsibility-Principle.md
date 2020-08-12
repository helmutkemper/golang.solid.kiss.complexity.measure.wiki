Princípio da Responsabilidade Única - Um objeto deve ter uma, e somente uma, 
responsabilidade para cuidar.

Esse é o princípio mais simples de todos e, ao mesmo tempo, o mais fácil de ser esquecido
a medida que escrevemos o código.

Minha dica é, deixe o código fluir e faça ele funcionar, depois, revise.

Basicamente, o **SRP - Single responsibility principle** diz para você dividir as funções
de modo a cada função ser responsável apenas por uma coisa. Já o trabalho **Cognitive 
Complexity** do **Sr Thomas J. McCabe** e o **Kiss - Keep It Stupid Simple / Keep It 
Simple, Stupid!** complementam a visão do **Uncle Bob** te dizendo para deixar as funções
pequenas e fácil de entender.

Veja um exemplo de código real:

```golang
    func (el *Analytics) OnExecutionEndWithSuccess() {
	    el.addExecutionTimeWithSuccess()
	    el.incrementSuccessCounters()
	    el.resetConsecutiveErrosCounter()
	    el.resetRouteHasErrorOnLastRoundFlag()
	    el.onExecutionEndCurrentExecutionsConterDecrementOne()
    }
```

Nem sempre um código pode fazer uma coisa única, então a solução é colocar um monte de
funções, todas com a uma responsabilidade única dentro dela.

Outra dica dada pelo meu Mentor 
[**Rodrigo Carneiro**](https://www.linkedin.com/in/rodrigoteoria/) é adicionar o termo
**Manager** quando uma função tiver de fazer várias coisas, como no exemplo acima.

```golang
    func (el *Analytics) OnExecutionEndWithSuccessManager() {
	    el.addExecutionTimeWithSuccess()
	    el.incrementSuccessCounters()
	    el.resetConsecutiveErrosCounter()
	    el.resetRouteHasErrorOnLastRoundFlag()
	    el.onExecutionEndCurrentExecutionsConterDecrementOne()
    }
```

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

Logo, o exemplo acima tem cinco chamadas de funções e cada chamada de função leva três
ciclos para ser executado, aumentando o tempo de execução em quinze ciclos de máquina.

Isto é um tempo totalmente desprezível, tipo, um núcleo de processador ARM rodando a 3GHz
levaria 5uS (0.000005s) a mais para executar o código.

O grande resumo do que todos esses trabalhos querem dizer é: sempre escreva um código 
para ser lido por um programador cansado e sem tempo.

A minha dica pessoal é: escreva o seu código e faça funcionar. Depois de funcionar, 
refaça o mesmo código e veja como a segunda versão fica melhor do que a primeira, então,
refaça e veja como terceira versão fica melhor do que a segunda. 

Pegue este hábito até o dia em que ele não seja mais necessário. A única maneira de 
ganhar experiência é fazer.

Um dia, você vai participar de um projeto super longo e não vai ter medo de mudanças. 
Nesse dia, você vai ter conseguido.