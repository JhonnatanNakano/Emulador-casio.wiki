## Documento de Requisitos: Emulador de uma calculadora Casio
### A - Prefácio

O projeto visa aplicar atividades de Engenharia de Requisitos, Gerência de Projetos e Métodos ágeis em um projeto real de desenvolvimento de software, destinado para leitores que também estejam interessados em exemplos para elaboração de um Software.

Versão atual 0.1 - versão no qual será feita a documentação dos requisitos

### B - Introdução

No mundo acadêmico, é comum os casos em que estudantes de engenharia emprestam suas calculadoras para colegas fazerem provas ou para estudarem. Infelizmente, é igualmente comum que este período, que envolve o momento que emprestou até o momento que a pessoa devolveu, seja longo.
Durante este período, o estudante que cedeu a calculadora pode vir a ficar solitário, sem a companhia de sua querida calculadora. Além disso, é surpreendente o número de alunos que não sabem utilizar nem metade das funções da calculadora, já que este tipo de coisa não é ensinada na universidade. Para evitar o incômodo de solicitar a devolução da calculadora e o constrangimento de não saber utiliza-la, decidimos criar um emulador de calculadora científica com instruções de utilização.

O software consiste, basicamente, do desenvolvimento de um emulador que esteja o mais próximo de uma calculadora científica real, consistindo de uma imagem de uma calculadora científica, onde será possível clicar em todos os botões existentes na imagem da calculadora. O emulador deve ser capaz de reconhecer qual botão foi selecionado e invocar um  método correspondente à ele. O emulador possuirá também o display de uma calculadora que se comportará igual ao de uma calculadora real, exibindo resultados, equações, operações, etc.

O grande diferencial deste software é que, além da calculadora, será desenvolvido um dicionário que dirá a definição das operações realizadas por determinado botão da calculadora e formas de como usar determinada função contida no botão. Em outras palavras, além de simular uma calculadora científica, ele ensina a utiliza-la.

Segue abaixo um modelo de uma calculadora científica.

![Calculadora FX-82 MS](http://www.extra-imagens.com.br/Papelaria/Calculadora/Cientifica/158929/3858137/Calculadora-Cientifica-Casio-FX-82MS-158929.jpg)

### C - Glossário

* Software: programas que comandam o funcionamento de um computador. Existe uma definição bem simples de software, em que o computador é dividido em software e hardware. Basicamente, hardware você pode quebrar e software você só consegue xingar.
* Emulador: um emulador expõe as funções de um sistema para reproduzir seu comportamento, permitindo que um software criado para uma plataforma funcione em outra. (O software da calculadora científica foi criado para funcionar somente na calculadora científica, não necessariamente em um computador de propósito geral).
* Display: dispositivos para apresentação de informações de modo visual (painel eletrônico).
* Função: a relação entre dois ou mais conjuntos.
* Regras léxicas: regras sobre a entrada de caracteres e seu alfabeto.
* Regras sintáticas: regras sobre a estrutura gramatical da entrada.
* Números com ponto flutuante: formato de representação de números reais usada em computadores.
* Área de transferência: recurso fornecido pelo sistema operacional para o armazenamento temporário e transferência de pequenas quantidades de dados.
* Estudante de Engenharia: pessoas que aderiram ao estilo de vida de tomar 2L de café por dia, e varar madrugadas estudando para provas e fazendo trabalhos.

### D - Definição de requisitos de usuário

**D1 - Requisitos Funcionais**

RF1. O sistema deve ser capaz de executar as operações de uma calculadora científica comum no modo de cálculos básicos. São eles:
* Cáculos aritméticos
* Operações com frações (cálculos fracionários, conversão decimal/fração, conversão de fração mista/fração imprópria).
* Cálculos de porcentagem.
* Cálculos com graus, minutos e segundos.
* FIX, SCI, RND (deve suportar a notação com números de casas decimais, dígitos significativos e exibição exponencial).
* Cálculos com memória.
* Cálculos com funções científicas:
  * Funções trigonométricas/trigonométricas inversas.
  * Funções hiperbólicas/hiperbólicas inversas. 
  * Logaritmos decimais e naturais/antilogaritmos.
  * Raízes quadradas, raízes cúbicas, raízes, quadrados, cubos, recíprocas, fatorais, números aleatórios, pi(π) e permutação/combinação
  * Conversão da unidade angular.
  * Conversão de coordenadas (Polar e retangular).
  * Cálculos com notação de engenharia.

RF2. O sistema deve possuir todos os botões clicáveis funcionando.

RF3. O sistema deve ser capaz de reconhecer comandos que envolvem combinações de botões (Ex: o botão shift fará com que alguns botões levem a outros métodos quando clicados).

RF4. O sistema deve ser capaz de lançar uma mensagem de erro caso algum comando (ou combinação) não tenha sido implementado.

RF5. O sistema deve verificar se as operações pedidas estão de acordo com as regras léxicas e sintáticas da calculadora.
* Não dividir por zero.
* Não aceitar funções com número de parâmetros indevidos.
* Não aceitar operadores aritméticos sem número entre eles.
* Não aceitar raiz de número negativo.
* Fazer fatorial apenas de números naturais.

RF6. O sistema deve lançar mensagem de erro caso a operação pedida não se encaixe nas regras sintáticas da calculadora.

RF7. O sistema deve ser capaz de mostrar ao usuário a definição das operações relacionadas à cada botão, instruções de como utiliza-lo e exemplo de uso.

RF8. O sistema possuirá um botão que copia o resultado para a área de transferência.


**D2 - Requisitos não funcionais**

* **D2.1 - Confiabilidade**

  RN1. O sistema deve ser capaz de ser reiniciado em caso de falha.

* **D2.2 - Eficiência**

  RN2. O sistema deve chegar o mais próximo da eficiência de uma calculadora científica comum.

  RN3. O sistema deve computar o resultado de todas as operações em até 500ms.

* **D2.3 - Portabilidade**

  RN4. O sistema deve ser capaz de ser executado em computadores com sistema operacional Windows 7 ou mais recente.

### E - Arquitetura do Sistema

(em construção)

### F - Especificação de requisitos do sistema

**F1 - Requisitos Funcionais**

  RF1. O sistema deve gerar um arquivo de log ao ocorrer erros com as informações do estado em que o software estava.

  RF2. O sistema será desenvolvido na linguagem de programação C#.

  RF3. O sistema será utilizada a IDE do Visual Studio 2015.

  RF4. O sistema deve ser capaz de realizar contas com números decimais grandes e sem perda de precisão.

**F2 - Requisitos não funcionais**

  RN1. O sistema utilizará como métrica para avaliação da eficiência o tempo decorrido entre o início da execução de um método até o fim deste.

### G - Modelos do sistema

(em construção)

### H - Evolução do sistema

Um sistema de emulação de calculadora científica é pouco suscetível a alterações. As funcionalidades principais (as funções da calculadora física) são bem definidas e não sofrerão alterações.
As áreas que podem evoluir e tendem a sofrer alterações são relacionadas à interface gráfica e o sistema de ajuda e ensino ao usuário, que devem ser aprimoradas de acordo com feedback de usuários.

### I - Apêndices

(em construção)

### J - Índice

(em construção)