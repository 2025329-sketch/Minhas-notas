# Minhas notas

App para acompanhar as notas da faculdade. Você cadastra as matérias e os trabalhos, com peso e nota, e ele mostra quanto falta para passar.

## O que ele faz

- Calcula os pontos garantidos e a nota que você precisa tirar no que falta
- Mostra uma barra de 0 a 100 com a marca da nota mínima (40, mas dá para mudar)
- Simula notas futuras em "E se eu tirar…"
- Guarda lembretes e datas de entrega
- Copia tudo em texto

## Como usar

Abra o `index.html` no navegador. Não precisa instalar nada.

As notas ficam guardadas só no navegador de quem usa (`localStorage`). Elas não vão para nenhum servidor e não passam de um aparelho para outro.

## Como a conta funciona

É uma média ponderada: um trabalho que vale 40% com nota 60 garante 24 pontos (40 x 60 / 100). Para passar com 40, faltam 16 pontos, divididos pelo peso que ainda não tem nota.

O app só olha a média final. Se a sua matéria exige nota mínima em um trabalho, confira com a faculdade.

## Feito com

HTML, CSS e JavaScript, sem frameworks. Desenvolvido com a ajuda do Claude.
