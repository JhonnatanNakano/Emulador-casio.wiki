## Documento de Requisitos: Emulador de uma calculadora Casio
### Prefácio

O projeto visa aplicar atividades de Engenharia de Requisitos, Gerência de Projetos e Métodos ágeis em um projeto real de desenvolvimento de software, destinado para leitores que também estejam interessados em exemplos para elaboração de um Software.

Versão atual 0.1 - versão no qual será feita a documentação dos requisitos

### Introdução

(Aparentemente o software tem que resolver algum problema do mundo real, então escrevi isto) No mundo acadêmico, é comum os casos em que estudantes de engenharia emprestam suas calculadoras para colegas fazerem provas ou para estudarem. Infelizmente, é igualmente comum que este período, que envolve o momento que emprestou até o momento que a pessoa devolveu, seja longo. ~~Durante esse tempo, o estudante que emprestou a calculadora pode vir a precisar dela para estudar, e por esse motivo resolvemos desenvolver um emulador de uma calculadora científica, para que o estudante não faça o papel de chato cobrando a devolução da calculadora.~~
Durante este período, o estudante que cedeu a calculadora pode vir a ficar solitário, sem a companhia de sua querida calculadora. Além disso, é surpreendente o número de alunos que não sabem utilizar nem metade das funções da calculadora, já que este tipo de coisa não é ensinada na universidade. Para evitar o incômodo de solicitar a devolução da calculadora e o constrangimento de não saber utiliza-la, decidimos criar um emulador de calculadora científica com instruções de utilização.

O software consiste, basicamente, do desenvolvimento de um emulador que esteja o mais próximo de uma calculadora científica real, consistindo de uma imagem de uma calculadora científica, onde será possível clicar em todos os botões existentes na imagem da calculadora. O emulador deve ser capaz de reconhecer qual botão foi selecionado e invocar um  método correspondente à ele. O emulador possuirá também o display de uma calculadora que se comportará igual ao de uma calculadora real, exibindo resultados, equações, operações, etc.

~~Um diferencial~~ O grande diferencial deste software é que, além da calculadora, será desenvolvido um dicionário que dirá a definição das operações realizadas por determinado botão da calculadora e formas de como usar determinada função contida no botão. Em outras palavras, além de simular uma calculadora científica, ele ensina a utiliza-la.

Segue abaixo um modelo de uma calculadora científica.

![Calculadora FX-82 MS](http://www.extra-imagens.com.br/Papelaria/Calculadora/Cientifica/158929/3858137/Calculadora-Cientifica-Casio-FX-82MS-158929.jpg)

### Glossário

* Software:
* Emulador:
* Display:
* Estudante de Engenharia: pessoas que aderiram ao estilo de vida de tomar 2L de café por dia, e varar madrugadas estudando para provas e fazendo trabalhos.

### Definição de requisitos de usuário

**Requisitos Funcionais**

    RFx. O sistema deve ser capaz de executar as operações de uma calculadora científica comum.

    RF1. O sistema deve possuir todos os botões clicáveis funcionando.

    RF2. O sistema deve ser capaz de reconhecer comandos que envolvem ~~mais de um comando~~ combinações de botões (Ex: o botão shift fará com que alguns botões levem a outros métodos quando clicados).

    RF3. O sistema deve ser capaz de lançar uma mensagem de erro caso algum comando (ou combinação) não tenha sido implementado.

    RF4. O sistema deve verificar se as operações pedidas estão de acordo com as regras léxicas e sintáticas da calculadora (Ex: você não pode pedir para calcular o valor de algum número divido por zero).

    RF5. O sistema deve lançar mensagem de erro caso a operação pedida não se encaixe nas regras sintáticas da calculadora.

    ~~RF6. O sistema deve possuir um botão a mais onde será possível ver a definição das operações que determinado botão faz.~~
    RF6. O sistema deve ser capaz de mostrar ao usuário a definição das operações relacionadas à cada botão, instruções de como utiliza-lo e exemplo de uso.


**Requisitos não funcionais**

* Confiabilidade

        RN1. O sistema deve ser capaz de ser reiniciado em caso de falha.

        RN2. O sistema deve fornecer precisão de no mínimo cinco casas decimais. **(sugiro mudar para que o usuário escolha a precisão, ou então adotarmos a mesma que calculadoras científicas de verdade adotam)**

* Eficiência

        RN3. O sistema deve chegar o mais próxima da eficiência de uma calculadora real.

* Portabilidade

        RN4. O sistema deve ser capaz de ser executado em computadores com sistema operacional Windows 8.* ou 10. **Windows 7 ou mais recente plz?**

### Arquitetura do Sistema

?????????????????????????????????????????? acho que isso não sai dessa vez  **apagar antes de enviar**

### Especificação de requisitos do sistema

        RN1. O sistema deve ser capaz de realizar contas com números decimais flutuantes grandes e sem perda de precisão.

### Modelos do sistema

?????????????????????????????????????????? isso também não **apagar antes de enviar**

### Evolução do sistema

Um sistema de emulação de calculadora científica é pouco suscetível a alterações. As funcionalidades principais (as funções da calculadora física) são bem definidas e não sofrerão alterações.
As áreas que podem evoluir e tendem a sofrer alterações são relacionadas à interface gráfica e o sistema de ajuda e ensino ao usuário, que devem ser aprimoradas de acordo com feedback de usuários.

**não tenho certeza se é esse tipo de coisa que precisamos colocar aqui. Apagar depois **

### Apêndices
### Índice