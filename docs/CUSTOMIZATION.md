# Personalização

Todo o comportamento está em um único arquivo, `market-islate1-water.owl` (OWL 23).
Edite uma cópia, salve e rode `owl-check market-islate1-water.owl` para ver o resultado.

## Antes de mexer

- OWL não é JavaScript nem QML. Leia o README da pasta de widgets e
  `docs/declarations.md`, `docs/nodes.md`, `docs/expressions.md` e `docs/handlers.md`
  do launcher antes de alterar a lógica.
- Um `let` só vê os `let`s acima dele. Um `let` dentro de um nó vale para os filhos,
  não para as propriedades daquele nó.
- O valor de cada copo em ml, a meta e as cores aparecem em vários pontos; troque todos
  os lugares relacionados para não deixar o texto e o desenho dessincronizados.

## Idioma dos textos

Os textos ficam em `strings { }`:

```owl
strings {
  en { title: "WATER"; unit: "ML"; days: "MTWTFSS" }
  pt { title: "ÁGUA"; unit: "ML"; days: "STQQSSD" }
}
```

Para adicionar outro idioma, inclua um bloco com o código do idioma e as mesmas três chaves.
O widget usa `str.title`, `str.unit` e `str.days`. O fallback em inglês vale enquanto o
aparelho estiver em um idioma sem bloco próprio. A fonte em pixel art (`FONT`) só tem
glifos para os caracteres usados nesses textos; caracteres novos precisam de glifo novo.

## Meta e tamanho de copo

- `state goal = 8 persist` — meta padrão em copos. O limite de 1 a 30 está nos handlers
  (`if goal > 1`, `if goal < 30` na face de meta).
- `let ml = str(glasses * 250)` e `let goalMl = str(goal * 250)` — os 250 ml por copo.
- `state glasses = 0 persist` e o limite `glasses < 30` no `onTap` definem o teto de copos.

## Cores

Todas as cores vêm do tema do Omarchy, então o tile acompanha mudanças de tema:

- `accent` — água, barras atingidas e número da meta;
- `foreground` / `muted` — textos e contornos do copo;
- `surface` / `background` — copo vazio e fundo dos botões;
- `border` — moldura.

`mix(a, b, t)` e `alpha(c, a)` ajustam as cores derivadas. Se quiser uma cor fixa,
substitua por um valor de cor explícito — mas o widget deixa de seguir o tema.

## Tamanho e densidade de pixels

```owl
size: 3x1
minSize: 3x1
padding: 0
```

O desenho usa uma grade conceitual de 100×30 "pixels de arte":

```owl
let W = tileWidth ?? 305
let H = tileHeight ?? 106
let P = max(2, floor(min(W / 100, H / 30) * 2) / 2)
```

`P` é o tamanho de cada pixel de arte em pixels reais. Em um tile de 516×178 px, `P = 5`.
Se você aumentar o widget, as formas crescem junto; se o tile ficar abaixo de 3 colunas,
`gw < 72` e o gráfico invade os botões — mantenha `minSize: 3x1`.

## Velocidade

```owl
fps: since < 0.8 || time - bubbleAt < 1.2 || time - flipAt < 0.5 ? 30 : 8
```

Ajuste os números para animações mais longas ou mais curtas. O desenho leva cerca de
4 ms por quadro; se o aparelho ficar lento, o launcher reduz a taxa pela metade e registra
um aviso em `.errors/market-islate1-water.owl.txt`.

## Dependências

Se você adicionar um `cmd("...")`, `stream`, `file` ou um `Terminal`, declare os pacotes
necessários e instale-os antes de testar:

```owl
requires { pacman: ["jq", "curl"] }
```

```sh
pacman -S --needed jq curl
```

Use **nomes de pacote**, não nomes de executável (`dig` vem de `bind`). Ferramentas básicas
(coreutils, grep, sed, awk, bash) não precisam ser declaradas. Sem novos comandos, mantenha
`requires { pacman: [] }` — é o caso do widget original.
