# Solução de problemas

## `owl-check` não compila

Erros de compilação aparecem na saída do comando e em
`~/.config/omalauncher/widgets/.errors/market-islate1-water.owl.txt`. Corrija o `.owl` e rode
`owl-check` de novo. O tile nunca derruba a tela inicial: o valor que falha aparece como `…`.

Erros comuns ao editar:

- `unknown name 'x'` — um `let` tentou ler outro `let` declarado depois dele. Reordene.
- `unknown unit 'e'` — você escreveu `1e9`; use `1000000000`.
- `"start" isn't a value here` — palavras como `start` e `title` precisam de aspas dentro
  de expressões ternárias.
- Handler ou `animate` dentro de um componente — essas propriedades vão no nó que usa o
  componente, não na definição dele.

## `animating at half rate`

A linha `runtime: drawing takes 4,0 ms per frame; animating at half rate` é um aviso de
desempenho, não erro de compilação. Ela aparece quando o desenho fica pesado para o aparelho;
o launcher reduz os quadros por segundo pela metade. O widget já usa `fps` adaptativo
(30 durante animação, 8 parado). Se o aviso incomodar, reduza o número de glifos/bolhas ou
o `fps` em `market-islate1-water.owl`.

## O preview não muda quando uso `owl-send`

O PNG em `.preview/` é gerado por `owl-check`. Rode o comando depois de `owl-send`:

```sh
owl-send market-islate1-water.owl set face 1
owl-check market-islate1-water.owl
```

Estados não persistentes podem voltar ao valor inicial quando o arquivo é recarregado.
Se quiser ver a face de meta no preview, ajuste temporariamente `state face = 1` no
arquivo, rode `owl-check`, copie o PNG e restaure `state face = 0`.

## O widget não aparece na tela inicial

- Confira se o arquivo está diretamente em `~/.config/omalauncher/widgets/` (não em
  `examples/` nem em uma subpasta).
- Veja se existe uma entrada para `market-islate1-water.owl` em
  `~/.config/omalauncher/home/layout.toml` e se `errors.txt` na mesma pasta aponta algo.
- Rode `owl-check`: se ele mostrar `on home: ...`, o widget está colocado.

## O contador zerou

É a virada do dia. O total anterior foi para o histórico (`log`) e o contador recomeça em
zero. Veja [USAGE.md](USAGE.md#virada-do-dia).

## Os textos aparecem em inglês

O aparelho está em um idioma sem bloco em `strings { }`. O fallback é `en`. Adicione um bloco
para o idioma desejado, como em [CUSTOMIZATION.md](CUSTOMIZATION.md#idioma-dos-textos).

## Falta um caractere no texto

A fonte de pixel art `FONT` só desenha os caracteres que estão nela. Caracteres fora do
conjunto ficam invisíveis; adicione o glifo correspondente no mapa `FONT`.

## Como reinstalar do zero

1. Apague `market-islate1-water.owl` da pasta de widgets.
2. Remova a linha do widget em `home/layout.toml`.
3. Copie o arquivo deste repositório novamente e rode `owl-check`.

Os valores `persist` (copos, meta e histórico) ficam no launcher e não são apagados ao
trocar apenas o arquivo `.owl`.
