## Documento de Requisitos: Emulador de uma calculadora Casio
### Prefácio

O projeto visa aplicar atividades de Engenharia de Requisitos, Gerência de Projetos e Métodos ágeis em um projeto real de desenvolvimento de software, destinado para leitores que também estejam interessados em exemplos para elaboração de um Software.

Versão atual 0.5

### Introdução

No mundo acadêmico, é comum os casos em que estudantes de engenharia emprestam suas calculadoras para colegas fazerem provas ou para estudarem. Infelizmente, é igualmente comum que este período, que envolve o momento que emprestou até o momento que a pessoa devolveu, seja longo.
Durante este período, o estudante que cedeu a calculadora pode vir a ficar solitário, sem a companhia de sua querida calculadora. Além disso, é surpreendente o número de alunos que não sabem utilizar nem metade das funções da calculadora, já que este tipo de coisa não é ensinada na universidade. Para evitar o incômodo de solicitar a devolução da calculadora e o constrangimento de não saber utiliza-la, decidimos criar um emulador de calculadora científica com instruções de utilização.

O software consiste, basicamente, do desenvolvimento de um emulador que esteja o mais próximo de uma calculadora científica real, consistindo de uma imagem de uma calculadora científica, onde será possível clicar em todos os botões existentes na imagem da calculadora. O emulador deve ser capaz de reconhecer qual botão foi selecionado e invocar um  método correspondente à ele. O emulador possuirá também o display de uma calculadora que se comportará igual ao de uma calculadora real, exibindo resultados, equações, operações, etc.

O grande diferencial deste software é que, além da calculadora, será desenvolvido um dicionário que dirá a definição das operações realizadas por determinado botão da calculadora e formas de como usar determinada função contida no botão. Em outras palavras, além de simular uma calculadora científica, ele ensina a utiliza-la.

Segue abaixo um modelo de uma calculadora científica.

![Calculadora FX-82 MS](http://www.extra-imagens.com.br/Papelaria/Calculadora/Cientifica/158929/3858137/Calculadora-Cientifica-Casio-FX-82MS-158929.jpg)

### A - Requisitos Funcionais

* **A1 - Diversos**

  RF1. O sistema deve ser capaz de mostrar ao usuário a definição das operações relacionadas à cada botão, instruções de como utiliza-lo e exemplo de uso.

  RF2. O sistema possuirá um botão que copia o resultado para a área de transferência.

* **A2 - Operações Básicas**

  RF3. O sistema deverá realizar cálculos aritméticos (multiplicação, divisão, subtração, soma). 

    > Exemplo: 5 x (9 + 7) =, deverá retornar 80.

  RF4. O sistema deverá realizar as seguintes operações com frações:
  * Cálculos fracionários. 

    > Exemplo: 2![](http://goo.gl/nHCMT5)3 + 1![](http://goo.gl/nHCMT5)5 =, deverá retornar 13/15
  * Conversão de decimal <-> fração. 

    > Exemplo: 2,75 =, deverá retornar 11/4
  * Conversão de fração mista <-> fração imprópria. 

    > Exemplo: 1![](http://goo.gl/nHCMT5)2![](http://goo.gl/nHCMT5)3 =, deverá retornar 5/3

  RF5. O sistema deverá realizar cálculos com porcentagem. 

    > Exemplo: Para adicionar 15% a 2500 -> 2500 x 15 ![](http://goo.gl/vxgQgo) +, deverá resultar 2875

* **A3 - Operações Avançadas**

  RF6. O sistema deverá realizar cálculos com graus, minutos e segundos. 

    > Exemplo: Para executar o executar o seguinte cálculo: 12(graus)34(minutos)56(segundos) x 3,45. Terá que executar os seguintes comandos: 12 ![](http://goo.gl/YU6UVe)34 ![](http://goo.gl/YU6UVe) 56 ![](http://goo.gl/YU6UVe) ![](http://goo.gl/ypYUVF) 3.45 ![](http://goo.gl/zoE5bE). Resultando em 43(graus)24(minutos)31.2(segundos).

  RF7. O sistema deverá suportar comandos FIX, SCI, RND.
  * FIX: Número de casas decimais fixas. 

    > Exemplo: Especificar três casas decimais. Pressionar a tecla ![](http://goo.gl/sGwYnk) até exibir a tela de FIX(1), SCI(2), NORM(3), apertar 1(FIX) e depois 3.
  * SCI: Número de dígitos significativos. 

    > Exemplo: Exibir resultado com dois dígitos significativos. Pressionar a tecla ![](http://goo.gl/sGwYnk) até exibir a tela de FIX(1), SCI(2), NORM(3), apertar 2(SCI) e depois 2.
  * RND: Arrendondamento interno. 

    > Simplesmente digitar ![](http://goo.gl/dIKIBx) para que a última resposta seja arrendondada

  RF8. O sistema deverá suportar cálculos com memória.
    > Exemplo: (23 + 9) - (45 x 2) utilizando memória fica. 23 ![](http://goo.gl/vwqi2c) 9 ![](http://goo.gl/0diS0b)--> 45 ![](http://goo.gl/ypYUVF) 2 ![](http://goo.gl/jWkbQT)--> ![](http://goo.gl/ZFgLQ5) ![](http://goo.gl/bzMwBB)

* **A4 - Funções Científicas**

  RF9. O sistema deverá realizar cálculos com funções trigonométricas e trigonométricas inversas.

    > Exemplo 1: sin 63°52'41" = 0,897859012
    > Exemplo 2: cos(π/3 rad) = 0,5
    > Exemplo 3: cos^-1(√2 / 2) = 0,25
    > Exemplo 4: tan^-1(0,741) = 36,53844577°

  RF10. O sistema deverá realizar cálculos com funções hiperbólicas e hiperbólicas inversas.

    > Exemplo 1: sinh 3,6 = 18,28545536
    > Exemplo 2: sinh-1 30 = 4,094622224

  RF11. O sistema deverá realizar cálculos com logaritmos decimais e naturais.

    > Exemplo 1: log 1,23 = 0,089905111
    > Exemplo 2: ln e = 1
    > Exemplo 3: e^10 = 22026,46579
    > Exemplo 4: 10^(1,5) = 31,6227766

  RF12. O sistema deverá realizar as seguintes funções de raízes e potências: 

  * Raízes quadradas. 

    > Exemplo: √2 + √3 x √5 = 5,287196909

  * Raízes cúbicas. 

    > Exemplo: ∛5 + ∛-27 = -1290024053

  * Raízes genéricas. 

    > Exemplo: 123^(1/7) = 1,988647795

  * Quadrados. 

    > Exemplo: 123 + 30² = 1023

  * Cubos. 

    > Exemplo: 12³ = 1728

  * Recíprocas. 

    > Exemplo: (1/(1/3 - 1/4)) = 12

  * Fatoriais. 

    > Exemplo: 8! = 40320

  * pi(π).

    > Exemplo: 3π = 9,424777961

  * Permutação/combinação.

    > Exemplo: Para determinar quantos valores diferentes de 4 dígitos podem ser produzidos usando números de 1 a 7, deve-se pressionar: 7 [shift] [nPr] 4 [=]. Deverá retornar 840.

  RF13. O sistema deverá calcular conversão da unidade angular. Pressionar os botões [1] [2] ou [3] deverá converter o valor exibido para a unidade angular correspondente.

    > Exemplo: Para converter 4,25 radianos para graus deve-se pressionar: [mode] ..... \[1](Deg) 4.25 [shift] [drg>] \[2](R) = . Deverá ser retornado 243.5070629

  RF14. O sistema deverá calcular conversão de coordenadas (Polar e retangular).

    > Exemplo: Para converter as coordenadas polares (r=2, θ=60°) para coordenadas retangulares (x,y)(Deg) deve-se pressionar: [shift] [Rec(] 2'60) = . Deverá ser retornado x = 1 e y = 1,732050808

  RF15. O sistema deverá calcular cálculos com notação de engenharia.

    > Exemplo: Para converter 56.088 metros para quilômetros deve-se pressionar: 56088 = [ENG]. Deverá ser retornado 56,088 x 10³

*  **A5 -Definições do dicionário**
  
  RF16. O sistema deve permitir que o usuário visualize a definição do botão ![](http://i.imgur.com/ahjfvxP.png)![](https://cloud.githubusercontent.com/assets/21039110/18151146/f1e7bedc-6fba-11e6-8544-dd5558ee7f21.png) com a seguinte orientação de uso:
    > Soma: Utilizado para somar dois termos
    
    > Exemplo: 2 + 2, 2/3 + 3.14, ans + 4, √2 + sin 63°52'41"

  RF17. O sistema deve permitir que o usuário visualize a definição do botão ![](https://cloud.githubusercontent.com/assets/21039110/18151136/de5f9416-6fba-11e6-90d8-3854d3089c48.png) com a seguinte orientação de uso:
    > Multiplicação: Utilizado para multiplicar dois termos

    > Exemplo: 2 * 2, 2/3 * 3.14, ans * 4, √2 * sin 63°52'41"

  RF18. O sistema deve permitir que o usuário visualize a definição do botão ![](https://cloud.githubusercontent.com/assets/21039110/18151141/e99ee8d6-6fba-11e6-9d8f-859a479faca1.png) com a seguinte orientação de uso:
    > Divisão: Utilizado para dividir dois termos

    > Exemplo: 2 / 2, ans / 4, √2 / sin 63°52'41"

    > Exceção: Não pode dividir um termo por zero

  RF19. O sistema deve permitir que o usuário visualize a definição do botão ![](https://cloud.githubusercontent.com/assets/21039110/18151147/fa801e40-6fba-11e6-8019-f3b401a48938.png) com a seguinte orientação de uso:
    > Subtração: Utilizado para subtrair dois termos

    > Exemplo: 2 - 2, 2/3 - 3.14, ans - 4, √2 - sin 63°52'41"

  RF20. O sistema deve permitir que o usuário visualize a definição do botão ![](https://cloud.githubusercontent.com/assets/21039110/18149340/94343fe8-6fad-11e6-8a29-9f3e26032c75.png) com a seguinte orientação de uso:
    > Normal: Algarismo um

    > SHIFT: Utilizado para obter os seguintes símbolos estatístico:

    > ![](https://cloud.githubusercontent.com/assets/21039110/18149646/691491f8-6faf-11e6-8700-2bd1d283f8b4.png)

    > Exemplo: Para calcular n, ![](https://cloud.githubusercontent.com/assets/21039110/18149788/5f0fcc08-6fb0-11e6-9068-620fe49c3e5c.png), ![](https://cloud.githubusercontent.com/assets/21039110/18149786/5d488752-6fb0-11e6-9996-475450979191.png) para os seguintes dados: 55, 54, 51, 55, 53, 53, 54, 52.

    > Numero de dados (n) = 8 ->  [SHIFT] [S-SUM] [3] [=]

    > Soma dos valores (![](https://cloud.githubusercontent.com/assets/21039110/18149788/5f0fcc08-6fb0-11e6-9068-620fe49c3e5c.png)) = 427 -> [SHIFT] [S-SUM] [2] [=] 

    > Soma de quadrados dos valores (![](https://cloud.githubusercontent.com/assets/21039110/18149786/5d488752-6fb0-11e6-9996-475450979191.png)) = 22805 -> [SHIFT] [S-SUM] [1] [=]

  RF21. O sistema deve permitir que o usuário visualize a definição do botão ![](https://cloud.githubusercontent.com/assets/21039110/18149436/14001044-6fae-11e6-9746-0e01b607245c.png) com a seguinte orientação de uso:

    > Normal: Algarismo dois

    > SHIFT: Utilizado para obter os seguintes símbolos estatísticos:

    > ![](https://cloud.githubusercontent.com/assets/21039110/18150496/322b95dc-6fb5-11e6-92f1-a463fc04cea0.png)

    > Exemplo: Para calcular ![](https://cloud.githubusercontent.com/assets/21039110/18150517/7b7f1e84-6fb5-11e6-98e9-a136c14acb8f.png), ![](https://cloud.githubusercontent.com/assets/21039110/18150522/89149e20-6fb5-11e6-91cd-ace6afed4967.png), ![](https://cloud.githubusercontent.com/assets/21039110/18150528/936a30f6-6fb5-11e6-9d4a-02bea2647a3f.png) para os seguintes dados: 55, 54, 51, 55, 53, 53, 54, 52.

    > Desvio padrão de amostra (![](https://cloud.githubusercontent.com/assets/21039110/18150528/936a30f6-6fb5-11e6-9d4a-02bea2647a3f.png)) = 1,407885953 -> [SHIFT] [S-VAR] [3] [=]

    > Desvio padrão populacional (![](https://cloud.githubusercontent.com/assets/21039110/18150522/89149e20-6fb5-11e6-91cd-ace6afed4967.png)) = 1,316956719 -> [SHIFT] [S-VAR] [2] [=]

    > Média aritmética (![](https://cloud.githubusercontent.com/assets/21039110/18150517/7b7f1e84-6fb5-11e6-98e9-a136c14acb8f.png)) = 53,375 -> [SHIFT] [S-VAR] [1] [=]

  RF22. O sistema deve permitir que o usuário visualize a definição do botão ![](https://cloud.githubusercontent.com/assets/21039110/18149437/15dec43c-6fae-11e6-936e-0617b45e74d4.png) com a seguinte orientação de uso:

    > Normal: Algarismo 3

  RF23. O sistema deve permitir que o usuário visualize a definição do botão ![](https://cloud.githubusercontent.com/assets/21039110/18149439/18f56bee-6fae-11e6-9df7-6bba19df1441.png) com a seguinte orientação de uso:

    > Normal: Algarismo 4

  RF24. O sistema deve permitir que o usuário visualize a definição do botão ![](https://cloud.githubusercontent.com/assets/21039110/18149441/1a2d4810-6fae-11e6-80f9-f333fbedf230.png) com a seguinte orientação de uso:

    > Normal: Algarismo 5

  RF25. O sistema deve permitir que o usuário visualize a definição do botão ![](https://cloud.githubusercontent.com/assets/21039110/18149442/1b693d6a-6fae-11e6-9fb1-b5be6b4b20b1.png) com a seguinte orientação de uso:

    > Normal: Algarismo 6

  RF26. O sistema deve permitir que o usuário visualize a definição do botão ![](https://cloud.githubusercontent.com/assets/21039110/18149443/1cb86a24-6fae-11e6-9cf1-d423ef375e59.png) com a seguinte orientação de uso:

    > Normal: Algarismo 7

  RF27. O sistema deve permitir que o usuário visualize a definição do botão ![](https://cloud.githubusercontent.com/assets/21039110/18149444/1db3426e-6fae-11e6-97e5-56d8bf351e29.png) com a seguinte orientação de uso:

    > Normal: Algarismo 8

  RF28. O sistema deve permitir que o usuário visualize a definição do botão ![](https://cloud.githubusercontent.com/assets/21039110/18149446/215de982-6fae-11e6-9fcf-24007939d13f.png) com a seguinte orientação de uso:

    > Normal: Algarismo 9

  RF29. O sistema deve permitir que o usuário visualize a definição do botão ![](https://cloud.githubusercontent.com/assets/21039110/18150804/a6f26916-6fb7-11e6-94b9-0e601e489f86.png) com a seguinte orientação de uso:

    > Normal: Algarismo 0

    > SHIFT: Arrendondamento interno. O argumento desta função torna-se um valor decimal e, em seguida, é arrendondado segundo o numero atual definido de dígitos de exibição (Norm, Fix ou Sci). Com Norm o argumento é arrendondado para 10 dígitos. Com Fix e Sci, o argumento é arrendondado para o dígito especificado.

    > Exemplo: Quando a definição de dígitos de exibição for Fix 3, o resultado de 10/3 é exibido com 3,333, mas a calculadora preserva o valor 3,333333333333333 (15 dígitos) para cálculos. No caso de [SHIFT] [Rnd] [=] -> 3,333; tanto o valor exibido como o valor interno da calculadora tornam-se 3,333. Por causa disso, uma série de cálculos produzirá resultados diferentes dependendo de Rnd se usado (Rnd(10/3) * 3 = 9,999) ou não (10/3 * 3 = 10).

  RF30. O sistema deve permitir que o usuário visualize a definição do botão ![](https://cloud.githubusercontent.com/assets/21039110/18185160/484e461a-706a-11e6-95dd-02223734e091.png) com a seguinte orientação de uso:

    > Normal: Ponto decimal.

    > SHIFT: Gera valores aleatórios de 0,000 a 0,999.

  RF31. O sistema deve permitir que o usuário visualize a definição do botão ![](https://cloud.githubusercontent.com/assets/21039110/18185174/5403efd2-706a-11e6-8622-50417655279a.png) com a seguinte orientação de uso:

    > Normal: Exponencial. Utilizado para potenciação de um termo.

    > Exemplo: 2^5= -> [2][EXP][5][=]

    > SHIFT: valor de pi

  RF32. O sistema deve permitir que o usuário visualize a definição do botão ![](https://cloud.githubusercontent.com/assets/21039110/18185183/619e0fe2-706a-11e6-8c0b-126f8d2a60ea.png) com a seguinte orientação de uso:

    > Normal: Pressionar a tecla [Ans] chama o último resultado obtido, que você pode usar num cálculo subsequente. A memória de resposta pode armazenar até 12 dígitos para a mantissa e dois dígitos para o expoente. Pressionar uma tecla de operador enquanto um resultado está exibido faz que o valor exibido mude para Ans, indicando que esse é valor que está armazenado atualmente na memória de resposta.

    > O resultado de um cálculo também pode ser usado com um função do tipo A subsequente( x², x³, x^(-1), x!, [DRG]), +, -, ^(x^y), raízes genéricas, multiplicação, divisão, nPr, e nCr.

    > Exceção: O conteúdo da memória de resposta não é atualizado se a operação realizada por uma das operações de teclas acima produz um erro.

  RF33. O sistema deve permitir que o usuário visualize a definição do botão ![](https://cloud.githubusercontent.com/assets/21039110/18185192/6f438852-706a-11e6-85f8-995bb7dafcbf.png) com a seguinte orientação de uso:

    > Normal: Toda vez que é pressionado depois de introduzir valores ou uma expressão, o conteúdo da memória é atualizado automaticamente com o armazenamento do resultado calculado.

    > SHIFT: Cálculos de porcentagem

    > Exemplo 1: Para calcular 12% de 1500 -> 1500[*]12[SHIFT][%]

    > Exemplo 2: Para calcular a porcentagem de 660 contra 880 -> 660 ![](http://goo.gl/fEBcP5) 880 [SHIFT][%]

    > Exemplo 3: Para adicionar 15% a 2500 -> 2500[*]15[SHIFT][%][+]

    > Exemplo 4: Para descontar 25% de 3500 -> 3500[*]25[SHIFT][%][-]

    > Exemplo 5: Para descontar a soma de 168, 98 e 734 em 20% -> 168[+]98[+[734][=][Ans][SHIFT][STO][A] -> [ALPHA][A][*]20[SHIFT][%][-]

    > Exemplo 6: Se 300 gramas são adicionadas a uma amostra de teste que pesa originalmente 500 gramas, qual é a porcentagem de aumento do peso? -> 300[+]500[SHIFT][%]

    > Exemplo 7: Qual é a mudança de porcentagem quando um valor é aumentado de 40 para 46? -> 46[-]40[SHIFT][%]

  RF34. O sistema deve permitir que o usuário visualize a definição do botão ![](https://cloud.githubusercontent.com/assets/21039110/18185200/7b3fed44-706a-11e6-9ba4-b457aefb6b6b.png) com a seguinte orientação de uso:

    > Normal: Pressione para apagar o número ou função na posição atual do cursor.

    > SHIFT: Pressione para mudar para um cursor de inserção ![](https://cloud.githubusercontent.com/assets/21039110/18187251/096cccf8-7076-11e6-9124-bc7f8b3ad090.png). Introduzir algo enquanto o cursor de inserção está no mostrador insere os dados na posição do cursor de inserção. Pressionar [INS] ou [=] restaura o cursosr normal desde o cursor de inserção.

  RF35. O sistema deve permitir que o usuário visualize a definição do botão ![](https://cloud.githubusercontent.com/assets/21039110/18185215/86734e86-706a-11e6-9d80-91ab339b32df.png) com a seguinte orientação de uso:

    > Normal: Apaga toda operação feita até o momento(não apaga a memória de releitura e, portanto, você pode chamar o último cálculo mesmo depois de pressionar [AC]). Pode ser pressionado para cancelar mensagens de erro. 

    > SHIFT: Desliga a calculadora.

  RF36. O sistema deve permitir que o usuário visualize a definição do botão ![](https://cloud.githubusercontent.com/assets/21039110/18187665/8b35eec4-7079-11e6-8326-9ee0d2f11326.png) com a seguinte orientação de uso:

    > Direcionais para caminhar na horizontal e vertical de operações, que facilita a correção de erros ao escrever a operação, ou para navegamento em funções.

  RF37. O sistema deve permitir que o usuário visualize a definição do botão ![](https://cloud.githubusercontent.com/assets/11896084/18187388/ff5910c2-7076-11e6-99c6-0ea43413a0cf.png) com a seguinte orientação de uso:

    > Liga a calculadora.

  RF38. O sistema deve permitir que o usuário visualize a definição do botão ![](https://cloud.githubusercontent.com/assets/11896084/18187386/f7bcb148-7076-11e6-9124-b4bfa225a064.png) com a seguinte orientação de uso:

    > Normal: Apertando uma vez, você poderá executar os tipos de cálculos abaixo:

    > ![](https://cloud.githubusercontent.com/assets/21039110/18187852/24d0c54e-707b-11e6-9863-9e51557187eb.png)

    > Pressionar a tecla [MODE] mais de uma vez exibe as telas de configuração adicionais.
	
    > SHIFT: Utilizado para retornar o modo de cálculo e configuração às predefinições iniciais mostradas abaixo, pressione [SHIFT][2][=].

    > ![](https://cloud.githubusercontent.com/assets/21039110/18187971/026f2aa8-707c-11e6-8453-cb3f671c8e5b.png)

    > [SHIFT][CLR][3][=] -> inicializa o modo e configuração da calculadora, e apaga a memória de releitura e variáveis

    > [SHIFT][CLR][1][=] -> apaga os valores designados para todas as variáveis

  RF39. O sistema deve permitir que o usuário visualize a definição do botão ![](https://cloud.githubusercontent.com/assets/11896084/18187384/f3fbd476-7076-11e6-9e66-4961f1abcdd8.png) com a seguinte orientação de uso:

    > É uma tecla modificadora que disponibiliza funções alternativas (escritas em vermelho) às outras teclas.

  RF40. O sistema deve permitir que o usuário visualize a definição do botão ![](https://cloud.githubusercontent.com/assets/11896084/18187380/eea72d22-7076-11e6-97b5-38dfc1e4ac01.png) com a seguinte orientação de uso:

    > É uma tecla modificadora que disponibiliza funções alternativas (escritas em laranja) às outras teclas.

  RF41. O sistema deve permitir que o usuário visualize a definição do botão ![](https://cloud.githubusercontent.com/assets/11896084/18186604/a9a16bac-7071-11e6-872d-c499710d7b30.png) com a seguinte orientação de uso:

    > Normal: Inverte o termo atual (de x passa a ser 1/x).

    > Exemplo: ![](https://cloud.githubusercontent.com/assets/21039110/18189203/af669660-7086-11e6-9d96-688c99ffe396.png) -> [(]3![](https://cloud.githubusercontent.com/assets/21039110/18189218/d9215c88-7086-11e6-80a6-1751bbf556f5.png)[-]4![](https://cloud.githubusercontent.com/assets/21039110/18189218/d9215c88-7086-11e6-80a6-1751bbf556f5.png)[)]![](https://cloud.githubusercontent.com/assets/21039110/18189218/d9215c88-7086-11e6-80a6-1751bbf556f5.png)
	
    > SHIFT: Faltorial do termo atual

    > 8! -> 8[SHIFT]![](https://cloud.githubusercontent.com/assets/21039110/18189220/e0d7f54a-7086-11e6-83a5-be17b8467da2.png)
	
  RF42. O sistema deve permitir que o usuário visualize a definição do botão ![](https://cloud.githubusercontent.com/assets/11896084/18186607/b25c104e-7071-11e6-96ea-f49246f8b6e2.png) com a seguinte orientação de uso:

    > Normal: utilizado para exibição como fração mista. Escrita de fração mista

    > Exemplo: 1 ![](http://goo.gl/nHCMT5) 2 ![](http://goo.gl/nHCMT5) 3 -> ![](https://cloud.githubusercontent.com/assets/21039110/18189295/8d96ec0a-7087-11e6-933a-8a6e87e22d2f.png)
	
    > SHIFT: utilização para conversão entre decimal <-> fração. Fração mista <-> fração imprópria.

    > Exemplo: 2,75 [=] -> [SHIFT][d/c] exibirá 11/4
	
  RF43. O sistema deve permitir que o usuário visualize a definição do botão ![](https://cloud.githubusercontent.com/assets/11896084/18186614/b651e57a-7071-11e6-90a9-c0bdcccbaee3.png) com a seguinte orientação de uso:

    > Normal: Para uso de números negativos
	
    > ALPHA: Variável A, pode ser usada para armazenar dados, constantes, resultados e outros valores.
	
  RF44. O sistema deve permitir que o usuário visualize a definição do botão ![](https://cloud.githubusercontent.com/assets/11896084/18186615/b94b64e0-7071-11e6-9d07-8fdafc095353.png) com a seguinte orientação de uso:

    > Normal: Usando durante a conversão de coordenadas de coordenadas, onde [RCL][E] exibe o valor de x, e o [RCL][F] exibe o valor de y.
	
    > SHIFT: tecla utilizada para dizer que o dado/constante/resultado atual será armazenado em uma variável (informada logo após o comando)

    > [SHIFT][STO][ALPHA][A] -> diz para armazenar o valor na variável A
	
  RF45. O sistema deve permitir que o usuário visualize a definição do botão ![](https://cloud.githubusercontent.com/assets/11896084/18186618/beb9c7c8-7071-11e6-826a-5acf01a409ad.png) com a seguinte orientação de uso:

    > Normal: 
	
    > SHIFT: 
	
  RF46. O sistema deve permitir que o usuário visualize a definição do botão ![](https://cloud.githubusercontent.com/assets/11896084/18186624/c2563f56-7071-11e6-8677-c26d3831feb5.png) com a seguinte orientação de uso:

    > Normal: 
	
    > SHIFT: 
	
  RF47. O sistema deve permitir que o usuário visualize a definição do botão ![](https://cloud.githubusercontent.com/assets/11896084/18186627/c869f8b0-7071-11e6-9807-8f1f7aac3953.png) com a seguinte orientação de uso:

    > Normal: 
	
    > SHIFT:  
	
  RF48. O sistema deve permitir que o usuário visualize a definição do botão ![](https://cloud.githubusercontent.com/assets/11896084/18186633/cdd320d8-7071-11e6-8aca-3ddcf178d0b1.png) com a seguinte orientação de uso:

    > Normal:
	
    > SHIFT:  
	
  RF49. O sistema deve permitir que o usuário visualize a definição do botão ![](https://cloud.githubusercontent.com/assets/11896084/18186637/d2ee0d76-7071-11e6-8e40-a677ec4c9e1a.png) com a seguinte orientação de uso:

    > Normal: 
	
    > SHIFT: 
	
  RF50. O sistema deve permitir que o usuário visualize a definição do botão ![](https://cloud.githubusercontent.com/assets/11896084/18186639/d6f2f6de-7071-11e6-8b63-c3c36a17ff18.png) com a seguinte orientação de uso:

    > Normal: 
	
    > SHIFT: 
	
  RF51. O sistema deve permitir que o usuário visualize a definição do botão ![](https://cloud.githubusercontent.com/assets/11896084/18186644/db96d0a2-7071-11e6-8107-3fffb312912a.png) com a seguinte orientação de uso:

    > Normal: 
	
    > SHIFT: 
	
  RF52. O sistema deve permitir que o usuário visualize a definição do botão ![](https://cloud.githubusercontent.com/assets/11896084/18186646/e14fdcd2-7071-11e6-8f67-b256a669f51c.png) com a seguinte orientação de uso:

    > Normal: 
	
    > SHIFT:  
	
  RF53. O sistema deve permitir que o usuário visualize a definição do botão ![](https://cloud.githubusercontent.com/assets/11896084/18186649/e9024988-7071-11e6-9757-349797b3fe39.png) com a seguinte orientação de uso:

    > Normal: 
	
    > SHIFT: 
	
  RF54. O sistema deve permitir que o usuário visualize a definição do botão ![](https://cloud.githubusercontent.com/assets/11896084/18186657/f49c523e-7071-11e6-84f9-2cef9cc07e94.png) com a seguinte orientação de uso:

    > Normal: 
	
    > SHIFT:  
	
  RF55. O sistema deve permitir que o usuário visualize a definição do botão ![](https://cloud.githubusercontent.com/assets/11896084/18186663/f7ca8b60-7071-11e6-9308-ab19f0baf01e.png) com a seguinte orientação de uso:

    > Normal: 
	
    > SHIFT: 
	
  RF56. O sistema deve permitir que o usuário visualize a definição do botão ![](https://cloud.githubusercontent.com/assets/11896084/18186665/fbfb2af0-7071-11e6-9ed8-a7b69e09a561.png) com a seguinte orientação de uso:

    > Normal: 
	
    > SHIFT: 
	
  RF57. O sistema deve permitir que o usuário visualize a definição do botão ![](https://cloud.githubusercontent.com/assets/11896084/18186669/009100e4-7072-11e6-81c0-0c1e733c9311.png) com a seguinte orientação de uso:

    > Normal: 
	
    > SHIFT: 
	
  RF58. O sistema deve permitir que o usuário visualize a definição do botão ![](https://cloud.githubusercontent.com/assets/11896084/18186671/0345c59a-7072-11e6-96a6-45f1ff14bfa0.png) com a seguinte orientação de uso:

    > Normal: 
	
    > SHIFT:  
	
  RF59. O sistema deve permitir que o usuário visualize a definição do botão ![](https://cloud.githubusercontent.com/assets/11896084/18186676/0c2f27e6-7072-11e6-9e63-0a2739478dbd.png) com a seguinte orientação de uso:

    > Normal: 
	
    > SHIFT:  
	
  RF60. O sistema deve permitir que o usuário visualize a definição do botão ![](https://cloud.githubusercontent.com/assets/11896084/18186685/1425c72a-7072-11e6-9a70-725211de98e9.png) com a seguinte orientação de uso:

    > Normal: 
	
    > SHIFT:  
	
  RF61. O sistema deve permitir que o usuário visualize a definição do botão ![](https://cloud.githubusercontent.com/assets/11896084/18186689/18a8d4b8-7072-11e6-9bc4-d2c7b1f27b0e.png) com a seguinte orientação de uso:

    > Normal: 
	
    > SHIFT:  
	
  RF62. O sistema deve permitir que o usuário visualize a definição do botão ![](https://cloud.githubusercontent.com/assets/11896084/18186692/1d7b03da-7072-11e6-8be5-9224063cb651.png) com a seguinte orientação de uso:

    > Normal: 
	
    > SHIFT: 

### B - Requisitos não funcionais

* **B1 - Lançamento de erro**

  RN1. O sistema deve ser capaz de lançar uma mensagem de erro caso algum comando (ou combinação) não tenha sido implementado.

  RN2. O sistema deve gerar um arquivo de log ao ocorrer erros com as informações do estado em que o software estava.

* **B2 - Confiabilidade**

  RN3. O sistema deve ser capaz de ser reiniciado em caso de falha.

  RN4. O sistema deve ser capaz de reconhecer comandos que envolvem combinações de botões (Ex: o botão shift fará com que alguns botões levem a outros métodos quando clicados).

* **B3 - Eficiência**

  RN5. O sistema deve chegar o mais próximo da eficiência de uma calculadora científica comum.

  RN6. O sistema deve ser capaz de realizar contas com números decimais grandes e com precisão o suficiente para que o display não mostre casas decimais erradas.

  RN7. O sistema utilizará como métrica para avaliação da eficiência o tempo decorrido entre o início da execução de um método até o fim deste.

  RN8. O sistema deve computar o resultado de todas as operações em até 500ms.

* **B4 - Portabilidade**

  RN9. O sistema deve ser capaz de ser executado em computadores com sistema operacional Windows 7 ou mais recente.

  RN10. O sistema será desenvolvido na linguagem de programação C#.

  RN11. O sistema será desenvolvido utilizando a IDE do Visual Studio 2015.

### Glossário

* Software: programas que comandam o funcionamento de um computador. Existe uma definição bem simples de software, em que o computador é dividido em software e hardware. Basicamente, hardware você pode quebrar e software você só consegue xingar.
* Emulador: um emulador expõe as funções de um sistema para reproduzir seu comportamento, permitindo que um software criado para uma plataforma funcione em outra. (O software da calculadora científica foi criado para funcionar somente na calculadora científica, não necessariamente em um computador de propósito geral).
* Display: dispositivos para apresentação de informações de modo visual (painel eletrônico).
* Função: a relação entre dois ou mais conjuntos.
* Regras léxicas: regras sobre a entrada de caracteres e seu alfabeto.
* Regras sintáticas: regras sobre a estrutura gramatical da entrada.
* Números com ponto flutuante: formato de representação de números reais usada em computadores.
* Área de transferência: recurso fornecido pelo sistema operacional para o armazenamento temporário e transferência de pequenas quantidades de dados.
* Estudante de Engenharia: pessoas que aderiram ao estilo de vida de tomar 2L de café por dia, e varar madrugadas estudando para provas e fazendo trabalhos.

### Evolução do sistema

Um sistema de emulação de calculadora científica é pouco suscetível a alterações. As funcionalidades principais (as funções da calculadora física) são bem definidas e não sofrerão alterações.
As áreas que podem evoluir e tendem a sofrer alterações são relacionadas à interface gráfica e o sistema de ajuda e ensino ao usuário, que devem ser aprimoradas de acordo com feedback de usuários.

### Apêndices

(em construção)

### Índice

(em construção)