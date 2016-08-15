## Documento de Requisitos: Emulador de uma calculadora Casio
### Prefácio

O projeto visa aplicar atividades de Engenharia de Requisitos, Gerência de Projetos e Métodos ágeis em um projeto real de desenvolvimento de software, destinado para leitores que também estejam interessados em exemplos para elaboração de um Software.

Versão atual 0.1 - versão no qual será feita a documentação dos requisitos

### Introdução

(Aparentemente o software tem que resolver algum problema do mundo real, então escrevi isto) No mundo acadêmico, é comum os casos de estudantes de engenharia emprestarem suas calculadoras para amigos fazerem provas ou para estudarem. É muito comum também, que neste período, que envolve o momento que emprestou até o momento que a pessoa devolveu, seja longo. Durante esse tempo, o estudante que emprestou a calculadora pode vir a precisar dela para estudar, e por esse motivo resolvemos desenvolver um emulador de uma calculadora científica, para que o estudante não faça o papel de chato cobrando a devolução da calculadora.

O software consiste, basicamente, do desenvolvimento de um emulador que esteja o mais próximo de uma calculadora científica real, consistindo de uma imagem de uma calculadora científica, onde será possivel clicar em todos os botões existentes na imagem da calculadora. O emulador deve ser capaz de reconhecer qual botão foi selecionado e invocar um  método correspondente à ele. O emulador possuirá também o display de uma calculadora que se comportará igual ao de uma calculadora real, exibindo resultados, equações, operações, etc.

Um diferencial para deste software, é que além da calculadora, será desevolvido um dicionário que dirá a definição das operações realizadas por determinado botão da calculadora. Assim como, formas de como usar determinada função contida no botão.

Segue abaixo um modelo de uma calculadora científica.

![Calculadora FX-82 MS](http://www.extra-imagens.com.br/Papelaria/Calculadora/Cientifica/158929/3858137/Calculadora-Cientifica-Casio-FX-82MS-158929.jpg)

### Glossário

* Software:
* Emulador:
* Display:

* Estudante de Engenharia: pessoas que aderiram ao estilo de vida de tomar 2L de café por dia, e varar madrugadas estudando para provas e fazendo trabalhos.

### Definição de requisitos de usuário

**Requisitos Funcionais**

    RF1. O sistema deve possuir todos os botões clicáveis funcionando.

    RF2. O sistema deve ser capaz de reconhecer comandos que envolvem mais de um comando (Ex: o botão shift fará com que alguns botões levem a outros métodos quando clicados).

    RF3. O sistema deve ser capaz de lançar uma mensagem de erro caso algum comando (ou combinação) não tenha sido implementado.

    RF4. O sistema deve verificar se as operações pedidas está de acordo com as regras sintáticas da calculadora (Ex: você não pode pedir para calcular o valor de algum número divido por zero).

    RF5. O sistema deve lançar mensagem de erro caso a operação pedida não se encaixe nas regras sintáticas da calculadora.

    RF6. O sistema deve possuir um botão a mais onde será possível ver a definição das operações que determinado botão faz.


**Requisitos não funcionais**

* Confiabilidade

        RN1. O sistema deve ser capaz de ser reiniciado em caso de falha.

        RN2. O sistema deve fornecer precisão de no mínimo cinco casas decimais.

* Eficiência

        RN3. O sistema deve chegar o mais próxima da eficiência de uma calculadora real.

* Portabilidade

        RN4. O sistema deve ser executado em computadores com sistema operacional Windows 8 ou 10.

### Arquitetura do Sistema



### Especificação de requisitos do sistema
### Modelos do sistema
### Evolução do sistema
### Apêndices
### Índice