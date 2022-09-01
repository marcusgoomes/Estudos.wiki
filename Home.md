FIAP
CSS geral utiliza dentro da tag <head>
<style type="text/css"> por exemplo quando quero aplicar CSS nos textos
p{
color: red
}
</style>  ISSO APLICARIA EM TODOS OS TEXTOS P a cor vermelha
--------------------------------------------------------------------------
O ideal mesmo pra CSS é ter uma folha de estilo
 <link rel="stylesheet" href="./CSS/style.css" essa função na <head> chama a folha de estilo
--------------------------------------------------------------------------
A especificidade que funciona em CSS é que o inline prevalece, depois vem o interno e depois vem o externo
--------------------------------------------------------------------------
HTML para inserir links você abre a tag que quer, no caso se for uma de texto, fica assim:
<p>
        <a href="https://www.airbnb.com.br/" target="_blank">Veja onde se hospedar</a>
    </p>
p pra criar o texto
<a> para colocar o link
target="_blank" para abrir em nova aba
--------------------------------------------------------------------------
a{
    color: black;
    text-decoration: none;
    font-weight: 900;
} ESSA É UMA FORMATAÇÃO DE ELEMENTO LINK, TEXT-DECORATION TIROU O SUBLINHADO
a:hover{
    text-decoration: underline;
} ESSA É UMA FORMATAÇÃO PARA O QUANDO PASSARMOS O CURSOR EM CIMA DO LINK, ELE FICA SUBLINHADO
--------------------------------------------------------------------------
    <h1 id="titulo1">Gulliver Traveller</h1>
<a href="#titulo1">Topo da página
    </a>
--------------------------------------------------------------------------
CRIANDO LISTAS
<p>
        3 lugares para conhecer em Natal/RN com lista ordenada
        <ol>
            <li>Varandinha</li>
            <li>Oxe Bar</li>
            <li>Faaca</li>
        </ol>
    </p>

    <p>
        3 lugares para conhecer em Natal/RN com lista não ordenada
        <ul>
            <li>Varandinha</li>
            <li>Oxe Bar</li>
            <li>Faaca</li>
        </ul>
    </p>
li*X onde X é a quantidade de elementos e cria mais rápido

Lista de definição
<body>   
<h2>Entenda as gírias paulistanas</h2>
        <dl>
            <dt>Ibira</dt>
            <dd>O Parque do Ibirapuera</dd>
            <dt>Daora</dt>
            <dd>Bom, bacana, muito legal</dd>
            <dt>Na faixa</dt>
            <dd>Grátis</dd>
            <dt>Osso</dt>
            <dd>Difícil, complicado, complexo</dd>
        </dl>
</body>
-----------------------------------------------------------------------
p{
    font-weight: 900;
} ESSA FUNÇÃO VAI DEFINIR A GROSSURA DA FONTE E VAI DE 100 ATÉ 900, TAMBÉM PODE ESCREVER BOLD, BOLDER LIGHTER OU NORMAL
-----------------------------------------------------------------------
p{
    font-style: italic (PODERIA SER OBLIQUE OU NORMAL);
}
-----------------------------------------------------------------------
p{
    color: rgb(255, 255, 255, AQUI VAI O VALOR DA OPACIDADE INDO DE 0 ATÉ 1.0 SENDO SEMPRE DECIMAL);
}
-----------------------------------------------------------------------
p{
    text-align: center;
} PODE SER LEFT, RIGHT, CENTER OU JUSTIFY
-----------------------------------------------------------------------
h1{
    text-transform: uppercase;
}
p{
    text-transform: lowercase;
} PODE SER UPPERCASE TUDO MAIÚSCULO, LOWERCASE TUDO MINÚSCULO OU CAPITALIZE QUE A PRIMEIRA LETRA DE CADA PALAVRA FICA MAIÚSCULA
-----------------------------------------------------------------------
h1{
    letter-spacing: 5px;
} DEFINE O ESPAÇAMENTO ENTRE AS LETRAS
-----------------------------------------------------------------------
word spacing
DEFINE O ESPAÇAMENTO ENTRE AS PALAVRAS
-----------------------------------------------------------------------
p{
    text-indent: 25px;
} DEFINE O RECUO DA PRIMEIRA LINHA DE CADA PARÁGRAFO
-----------------------------------------------------------------------
margin dentro de div se for 20px 30px 40px 50px
20px seria margem pra cima
30 pra direita
40 pra baixo
50 pra esquerda
-----------------------------------------------------------------------
Reset CSS
*{
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}
-----------------------------------------------------------------------
.classeteste{
    width: 500px;
    height: 100px;
    background-color: aqua;
    margin: 20px;
    border: 1px solid;
    padding: 10px;
    box-sizing: border-box;
}

MARGIN é a borda externa, distância da div para os outros elementos
única ou pode ser top, right, bottom, left

BORDER é como se fosse a moldura
única ou pode ser top, right, bottom, left
BORDER-RADIUS arredonda os cantos de uma borda

PADDING é a margem interna (preenchimento) da div
Sempre que usar PADDING usar o box-sizing
-----------------------------------------------------------------------
<div class="classeteste">1</div>
    <div>2</div>
    <div>4</div>
-----------------------------------------------------------------------
DIV é um elemento block, ou seja, ocupa todo o espaço da linha onde está
Quando criada, ela tem o tamanho exato de seu conteúdo
-----------------------------------------------------------------------
Comentário em HTML: <!-- + ENTER ou command + k + c
Comentário em CSS: /* */ ou command + k + c
-----------------------------------------------------------------------
div {
      max-width: 300px;
      min-width: 100px;
      max-height: 300px;
      min-height: 200px; 
      border: 5px solid #dc143c;
      padding: 10px;
      box-sizing: border-box;
    }
MAX e MIN definem as larguras e alturas máximas que um elemento pode ter quando exibido no navegador, funciona pelo que entendi, principalmente pra responsividade da tela quando em dispositivos móveis
-----------------------------------------------------------------------
OVERFLOW define o que acontecerá quando um conteúdo for maior que a div
<img width="943" alt="image" src="https://user-images.githubusercontent.com/111567346/187026149-f0fd5fb9-964a-4662-bc5f-4e93a430f164.png">
-----------------------------------------------------------------------
box-shadow: deslocamento horizontal, deslocamento vertical, desfoque, extensão, cor
<img width="934" alt="image" src="https://user-images.githubusercontent.com/111567346/187026406-8c360c37-8029-4faa-91a8-13b6d5b7ea52.png">
-----------------------------------------------------------------------
body {
background-image: url(../images/fundo-ibirapuera.jpg);
}

Essa função insere uma imagem de background

body {
background-image: url(../images/fundo-ibirapuera.jpg);
background-repeat: no-repeat; (AQUI VAI DEIXAR DE REPETIR A IMAGEM PRA PREENCHER O ELEMENTO TODO, PODERIA SER REPEAT-X PARA REPETIR SÓ NO EIXO X, OU FAZER O MESMO COM Y)
background-size: cover; (AQUI SE EU DIMINUIR O ZOOM, ELE NÃO DIMINUI O BACKGROUND TBM, ELE MANTÉM)
}
-----------------------------------------------------------------------
background-position: pode ser em px, %, pode ser também por exemplo middle center ou top center;
-----------------------------------------------------------------------
background-attachment: a imagem ficará fixa se for fixed ou scroll para acompanhar o rolamento da página;
-----------------------------------------------------------------------
div {
    background-repeat: no-repeat;
    background-position: center center;
    background-size: 100px 100px;
 }
    div {
    background-repeat: no-repeat;
    background-position: center 50px;
    background-size: contain;
 }
    div {
    background-repeat: no-repeat;
    background-position: center 50px;
    background-size: cover;
 }

px define tamanho máximo em altura e largura
contain tentará ocupar a caixa toda, caso não preencha toda, veremos a cor de fundo da caixa
cover vai preencher a caixa toda, independente do tamanho do container
-----------------------------------------------------------------------
usar background-image quando a imagem não tiver interação com o usuário e img quando houver
-----------------------------------------------------------------------
        <tr>
            <!-- replicaria na coluna 3 o conteúdo chamado "Com café" -->
            <td rowspan="3">Com café</td>
        </tr>
-----------------------------------------------------------------------
Seletores:
ID usa com = e só uma tag pode ter um ID, não se replica
CLASS usa com . e várias tags podem ter a mesma class
* aplica formatações em todos os elementos de uma página, é como se fosse um reset
ul li por exemplo se eu quiser formatar as LI's dentro de uma UL
+ quando quero formatar o próximo elemento depois de uma tag, se for ul + p formata o próximo p depois de uma UL
~ quando quero formatar todos os próximos elementos depois de uma tag, se for div ~ p formata todos os p's depois de uma div
> quando quero formatar os descendentes diretos, se for .container > p formato somente os p's dentro da class container
-----------------------------------------------------------------------
PSEUDOCLASSES
hover pra mostrar quando o cursos estiver em cima

nth-child
.box p:nth-child(4){
       background-color: #DC143c;
       color: #fff;
    } SERIA PARA DEIXAR SOMENTE O 4º PARÁGRAFO COM CONFIGURAÇÕES DIFERENTES
PODE USAR ODD PARA PARÁGRAFOS ÍMPARES E EVEN PARA PARÁGRAFOS PARES

first-child 
deixa o primeiro elemento com configurações diferentes

last-child
deixa o último elemento com configurações diferentes
-----------------------------------------------------------------------
PSEUDOELEMENTOS

.box p::first-line{
        background-color: #dc143c;  
        color: #fff;
    } APLICA CONFIGURAÇÕES DIFERENTES APENAS NA PRIMEIRA LINHA DE UM PARÁGRAFO, POR EXEMPLO

AFTER E BEFORE SERVEM PARA APLICAR ALGO ANTES OU DEPOIS DE UM DETERMINADO ELEMENTO, EXEMPLO ABAIXO ELE APLICA UMA LINHA DEPOIS DE UM H2
h2::after {
        content: '';
        width: 150px;
        height: 3px;
        background-color: #FFF;       
        margin: 20px auto 10px;
        display: block;
    }

SELECTION APLICARÁ UMA FORMATAÇÃO DIFERENTE ASSIM QUE UMA PARTE DO CONTEÚDO FOR SELECIONADA
.container p::selection{
        background-color: #1f1f68;
        color: #fff;        
    }
-----------------------------------------------------------------------
Fonts Awesome
PEGA O LINK DA IMAGEM QUE QUISER NESSE SITE: https://fontawesome.com/
COLOCA NO HEAD O DO HTML O CÓDIGO PRA ALGUM SERVIDOR REPLICADOR DE FONT AWESOME CDN
-----------------------------------------------------------------------
display: inline
MOSTRA OS ELEMENTOS UM AO LADO DO OUTRO E DESCONSIDERA VALORES PRÉ-DEFINIDOS DE ALTURA E LARGURA, O TAMANHO SE ADEQUA AO CONTEÚDO

display: block
MOSTRA SOMENTE AQUELA ELEMENTO NAQUELA LINHA E CONSIDERA O QUE VOCÊ DEFINIR COMO ALTURA E LARGURA

display: inline-block
MOSTRA OS ELEMENTOS UM AO LADO DO OUTRO E CONSIDERA O QUE VOCÊ DEFINIR COMO ALTURA E LARGURA
-----------------------------------------------------------------------
float: left
COLOCA TODOS OS ELEMENTOS COMO SENDO ALINHADOS DA ESQUERDA PRA DIREITA ATÉ ONDE DER NAQUELA LINHA E SE NÃO COUBER TUDO, VAI INDO PRA LINHA DE BAIXO E VAI EMBORA

float: right
COLOCA TODOS OS ELEMENTOS COMO SENDO ALINHADOS DA DIREITA PRA ESQUERDA ATÉ ONDE DER NAQUELA LINHA E SE NÃO COUBER TUDO, VAI INDO PRA LINHA DE BAIXO E VAI EMBORA

OBS: QUANDO USAMOS FLOAT, ELE PUXA TUDO PARA FLUTUAR NAQUELA LINHA, ATÉ O QUE VEM EM SEGUIDA
OBS: USAR O CLEAR NO ELEMENTO LOGO EM SEGUIDA QUE ELE LIMPA E NÃO APLICA MAIS O FLOAT DALI EM DIANTE, CLEAR ACEITA OS VALORES "LEFT", "RIGHT" OU "BOTH"
-----------------------------------------------------------------------
FLEX BOX

display: flex
APLICA O FLEX-BOX PARA AQUELE ELEMENTO E OS DENTRO DELE SE TORNAM FLEX ELEMENTS

flex-direction:
row PARA ALINHAR ELES NA LINHA
column PARA ALINHAR ELES NA COLUNA
row-reverse PARA ALINHAR ELES NA LINHA DA DIREITA PARA A ESQUERDA
column-reverse PARA ALINHAR ELES NA COLUNA DE BAIXO PARA CIMA

flex-wrap:
nowrap É O PADRÃO E ELE NÃO QUEBRA LINHAS, DARÁ UM JEITO DE AGRUPAR TODOS OS ELEMENTOS NA MESMA LINHA
wrap PERMITE A QUEBRA DE LINHAS QUANDO NÃO COUBEREM NA MESMA LINHA
wrap-reverse PERMITE A QUEBRA POSICIONANDO DA PARTE INFERIOR PARA A SUPERIOR

justify-content:
flex-start ALINHARÁ HORIZONTALMENTE NO INÍICO DO ELEMENTO PAI
flex-end ALINHARÁ HORIZONTALMENTE NO FINAL DO ELEMENTO PAI
center ALINHARÁ HORIZONTALMENTE NO CENTRO DO ELEMENTO PAI
space-between ALINHARÁ HORIZONTALMENTE NAS EXTREMIDADES DO ELEMENTO PAI DEIXANDO UM ESPAÇO IGUAL ENTRE OS FLEX ITENS
space-around ALINHARÁ HORIZONTALMENTE NO MEIO DO ELEMENTO PAI DEIXANDO ESPAÇAMENTOS CENTRAIS MAIORES DO QUE OS DA EXTREMIDADE

align-itens:
flex-start ALINHARÁ VERTICALMENTE NO INÍICO DO ELEMENTO PAI
flex-end ALINHARÁ VERTICALMENTE NO FINAL DO ELEMENTO PAI
center ALINHARÁ VERTICALMENTE NO CENTRO DO ELEMENTO PAI
stretch DEIXARÁ OS ITENS COM A MESMA ALTURA DO ELEMENTO PAI, PARA ISSO, OS FLEX ITENS NÃO PODEM TER ALTURA DECLARADA
baseline DEIXARÁ OS ITENS COM A ALTURA DE ACORDO COM O CONTEÚDO QUE RECEBEREM, OS FLEX ITENS NÃO PODEM TER ALTURA DECLARADA

flex-grow
DEFINE A LARGURA DOS FLEX ITENS SENDO QUE O VALOR 0 É O PADRÃO, 1 ELES TENTARÃO TER A MESMA LARGURA E ASSIM VAI

flex-basis
DEFINE A LARGURA DOS FLEX ITENS CASO EXISTA ESPAÇO SUFICIENTE

order
.container{
      display: flex;
      align-items: baseline;
}
.box-um{order:3;}
.box-dois{order:4;}
.box-tres{order:1;}
.box-quatro{order:2;}
DEFINE A ORDEM QUE OS ELEMENTOS SERÃO MOSTRADOS SEM PRECISAR ALTERAR O CÓDIGO HTML

position
DEFINE A POSIÇÃO QUE UM ELEMENTO FICARÁ EM RELAÇÃO AO BODY OU AO SEU ELEMENTO PAI, TEM DE TER VALORES PARA TOP, RIGHT, BOTTOM E LEFT

position relative
.box-um{position: relative; top: 50px;}
.box-dois{position: relative; left: 150px;}
.box-tres{position: relative; left: 250px;}
NESSE ÚLTIMO FICARÁ 250px À ESQUERDA DE SUA POSIÇÃO ORIGINAL

position absolute
.box-um{background: #777;}
.box-dois{background: #888; 
          position: absolute; 
          top: 0; 
          right: 0;}
.box-tres{background: #999;}
NESSE CASO FICARÁ NA EXTREMA DIREITA DO BODY, COLOCA O ELEMENTO ONDE QUISER
OBS: SE COLOCARMOS RELATIVE NO ELEMENTO PAI, A POSIÇÃO ABSOLUTA DO ELEMENTO FILHO SERÁ EM RELAÇÃO AO PAI E NÃO EM RELAÇÃO AO BODY

position fixed
<body> 
 <div class="box box-um">Fixo na tela</div>
 <h2>Projeto Traveller</h2>        
</body>
.box-um {
    position: fixed;
    top: 0;
    left: 0;
    }
NÃO IMPORTA O QUE ACONTEÇA, FICARÁ FIXO NA TELA NAQUELA POSIÇÃO

z-index
.box-um{
         background: #777;
         position: relative;
         left: 30px;}
.box-dois{
          background: #888;position: 
          relative;
          left: 60px; 
          top: -90px; 
          z-index: 1;}
.box-tres{
          background: #999;position: 
          relative; 
          left: 90px; 
          top: -180px;}
Z-INDEX PADRÃO É 0 E ACIMA DISSO QUEM TIVER O MAIOR VALOR TERÁ SOBREPOSIÇÃO, É O FAMOSO "PUXAR ELEMENTO PRA FRENTE"
-----------------------------------------------------------------------
<!-- action é o endereço de um script, method="get para pesquisas pois aparece na barra de URL e o post não aparece" id="identificador único" -->
    <form action=" " method="post" name="forms1" id="lp1">
        <!-- A tag fieldset hierarquiza um conjunto de dados que tenham relação entre si -->
        <fieldset>
            <!-- Insere uma legenda no elemento fieldset
            <legend>
                Dados pessoais
            </legend>
             -->
             
             <!-- label serve definir o título do campo, for é para onde vai aquele dado, placeholder é o espelho do campo, required o torna obrigatório, autofocus quer dizer que o cursor vai ficar automaticamente ali-->
            <p>
             <label for="nome">Seu nome: </label>
             <input type="text" id="nome" placeholder="Ex: Usuario123" required autofocus>
            </p>

            <!-- maxlength define o número máximo de caracteres no campo -->
            <p>
             <label for="senha">Senha: </label>
             <input type="password" id="senha" placeholder="Ex: senha123" required maxlength="5">
            </p>

            <!-- input de caixa de seleção -->
            <p>Selecione o quarto: 
            <select id="quarto" required>
                <option value="0">Selecione uma opção</option>
                <option value="1">Suíte com Varanda</option>
                <option value="2">Quarto</option>
            </select>
            </p>

            <!-- campo datalist onde você pesquisa digitando e ele encontra o termo a partir do que você digitou -->
            <p>
                <label for="comodidade">Seleciona uma comodidade de cortesia: </label>
                <input list="comodidades" id="comodidade" required name="comodidade">
                <datalist id="comodidades">
                    <option value="Elevador"></option>
                    <option value="Vista mar"></option>
                    <option value="Vista jardim"></option>
                    <option value="Café incluso"></option>
                    <option value="Hidromassagem"></option>
                </datalist>
            </p>   

            <!-- campo textarea para textos maiores -->
            <p>
                <label for="comentario">Deixe sua mensagem: </label>
                <textarea name="comment" id="comentario"></textarea>
            </p>

            <!-- inserir botão de duas formas -->
            <button type="submit">Enviar dados!</button>
            <button type="reset">Limpar dados</button>
            <input type="button" value="Enviar dados 2">
                
        </fieldset>

    </form>
