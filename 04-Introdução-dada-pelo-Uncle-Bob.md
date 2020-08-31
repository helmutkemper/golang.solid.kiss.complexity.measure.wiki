O que é arquitetura de software? A resposta é, multicamada.

No topo superior, há os padrões de arquitetura definindo o formato geral e a arquitetura da aplicação de software. Na camada abaixo há a arquitetura relativa ao propósito da aplicação, e na camada abaixo, reside a arquitetura dos módulos e as suas interconexões.

Este é o padrão de projeto para pacotes, componentes e classes e este é o nível que nos preocuparemos nesse capítulo. O nosso escopo, neste capítulo, é bastante limitado, porém, há muito mais a ser dito sobre os princípios e padrões expostos aqui.


Arquitetura e dependências

O que dá errado com o software? 

O design de muitos aplicativos de software começam como uma imagem vital na mente dos seus projetistas. Nesta fase, ele é limpo, elegante e atraente. Ele tem uma beleza simples fazendo com que os designers e implementadores desejem vê-lo funcionando. Alguns desses aplicativos conseguem manter essa pureza de design durante o desenvolvimento inicial e no primeiro lançamento. Então, algo começa a acontecer. O software começa a apodrecer. No começo não é tão ruim. Uma verruga feia aqui, um truque desajeitado ali, mas a beleza do design ainda persiste. No entanto, com o tempo, à podridão continua a crescer, as partes feias e feridas apodrecedoras acumulam-se até dominarem o design do aplicativo. O programa se torna uma massa de código onde os desenvolvedores acham cada vez mais difícil de manter. 

Eventualmente, o simples esforço necessário para fazer as alterações mais simples da aplicação se torna tão alto que os engenheiros e gerentes da linha de frente choram por uma reformulação do projeto original.

Tais reformulações raramente são bem sucedidas. Embora os designers comecem com boas intenções, eles acham que estão a atirar em alvos em movimento. O sistema antigo continua a evoluir e mudar, e o novo design deve acompanhar. As verrugas e úlceras se acumulam no novo design antes mesmo de chegar ao seu primeiro lançamento. Nesse dia fatídico, geralmente muito mais tarde do esperado, o pântano de problemas no novo design pode ser tão ruim que os designers já estão chorando por outra reformulação.


Sintomas do projeto em decomposição

Existem quatro sintomas principais que nos dizem, os projetos estão apodrecendo. Eles não são ortogonais, mas estão relacionados entre si de maneira muito simplista, ou seja, sempre há: rigidez, fragilidade, imobilidade e viscosidade.

Rigidez: Rigidez é a tendência para o software ser difícil de mudar, mesmo de maneiras simples. Toda a mudança causa uma cascata de mudanças subsequentes nos módulos dependentes. Geralmente começa como uma simples mudança de dois dias em um módulo, mas, a mudança se transforma em uma maratona de várias semanas, passando de módulo em módulo, enquanto os engenheiros buscam o fio da mudança através do aplicativo.

Quando o software se comporta dessa maneira, os gerentes temem a permitir aos engenheiros resolvam problemas não críticos. Essa relutância deriva do fato de eles não saberem, com nenhuma confiabilidade, quando os engenheiros finalizarão as mudanças. Se os gerentes soltarem os engenheiros para mergulharem nesses problemas, eles poderão ficar imersos por longos períodos, então, o design do software começa a assumir algumas características de um motel barato - os engenheiros fazem check-in, mas não fazem check-out.

Quando os medos do gerente se tornam muito agudos eles passam a se recusam a permitir alterações no software, a rigidez passa a ser oficial, ou seja, começa como uma deficiência de design e vira uma política de gerenciamento adversa.

Fragilidade: Intimamente relacionada à rigidez está a fragilidade. Fragilidade é a tendência do software quebrar em muitos lugares a cada alteração. Frequentemente, a quebra ocorre em áreas sem relação conceitual com a área alterada. Tais erros enchem os corações dos gerentes de presságios. A cada autorização de correção, eles temem uma falha inesperada em algum lugar não relacionado no software.

A fragilidade só piora e a probabilidade de quebrar aumenta com o tempo, aproximando-se cada vez mais da certeza até fica impossível manter esse software. Cada correção piora ainda mais o problema, introduzindo mais problemas do que resolvido.

Esse software faz com que gerentes e clientes suspeitem que os desenvolvedores perderam o controle do software; A desconfiança reina e a credibilidade é perdida.

Viscosidade: A viscosidade vem de duas formas: viscosidade do design e viscosidade do ambiente. Quando confrontados com uma mudança, os engenheiros geralmente encontram mais de uma maneira de fazer a alteração. Algumas preservando o design, outras não (ou seja, são hacks). Quando as maneiras de se fazer uma alteração complicam a preservação do design, e os hacks começam a ser mais fáceis de se fazer, a viscosidade do design é alta indicando um erro do design e tornando o modo errado mais fácil de ser implementado do que o correto.

A viscosidade do ambiente ocorre quando o ambiente de desenvolvimento é lento e ineficiente. Por exemplo, se os tempos de compilação forem muito longos, os engenheiros serão tentados a fazer alterações que não forçam recompilações grandes, mesmo que essas alterações não sejam ideais do ponto de vista do design. Se o sistema de controle de código-fonte precisar de horas para fazer o check-in em apenas alguns arquivos, os engenheiros ficarão tentados a fazer alterações com um menor número possível de check-ins, independentemente do design ser preservado.


Nesse ponto, apenas gostaria de complementar o texto do **Uncle Bob** com um ponto a mais: viscosidade do contratante do projeto.

É a primeira reunião do projeto, todos estão reunidos e os prazos de desenvolvimento são lançados de forma honesta. Logo em seguida, alguém da diretora, provavelmente alguém que nunca participou de um projeto grande, começa a fazer uns cálculos de cabeça em voz alta e logo em seguida, corta todos os prazos pela metade. No meu caso, demorei a entender isto, mas, o projeto deu errado nesse momento e a maioria nos desenvolvedores ainda não notou isto. Eles apenas vão para os ambientes de trabalho e fazem o melhor possível. Algum tempo depois, todos passam a colocar a culpa em outra pessoa e o trabalho fica horrível, mas, na verdade, esse é só um sintoma tardio de algo muito mais sério. 

Conclusão: Esses sintomas são os sinais reveladores da arquitetura pobre. Qualquer software que os exiba, sofrerá de um design doente e apodrecerá de dentro para fora.

Mas, o que faz essa podridão ocorrer?

Alterando os requerimentos

A causa imediata da degradação do projeto é bem compreendida. Os requisitos foram alterados de formas não previstas pelo design inicial. Geralmente, essas alterações precisam ser feitas rapidamente e podem ser feitas por engenheiros sem familiaridade com a filosofia do design original. Portanto, mesmo a alteração no design funcionando, ela viola o design original e pouco a pouco, as mudanças continuam a chegar, essas violações se acumulam até a malignidade se instalar.

No entanto, não podemos culpar a deriva dos requisitos para a degradação do design. Nós, como engenheiros de software, sabemos muito bem como os requisitos mudam. De fato, muitos de nós percebemos a volatilidade excessiva do documento de requisitos do projeto. Se nossos projetos estão falhando devido à chuva constante de requisitos variáveis, são os nossos projetos que são os culpados. De alguma forma, precisamos encontrar uma maneira de tornar nossos projetos resilientes à essas mudanças.


Gerenciamento de dependência

Que tipos de mudanças fazem os projetos apodrecerem? Quando alterações introduzem novas e não planejadas dependências. Cada um dos quatro sintomas mencionados acima é causado direta ou indiretamente por dependências impróprias entre os módulos do software. É a arquitetura de dependência que está se degradando, e com ela, a capacidade do software de ser mantido.

Para evitar a degradação da arquitetura de dependência, as dependências entre os módulos em um projeto devem ser gerenciadas. Esse gerenciamento consiste na criação de firewalls de dependência. Entre esses firewalls, as dependências não se propagam.

O Design Orientado a Objetos está repleto de princípios e técnicas para criar esses firewalls e gerenciar dependências de módulos. São esses princípios e técnicas discutidos aqui. Primeiro, examinaremos os princípios e depois as técnicas ou padrões de design para ajudam a manter a arquitetura de dependência de um aplicativo.
