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
