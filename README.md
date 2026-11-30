# Water Widget+

> **English:** A pixel-art water tracker home-screen widget for [omalauncher](https://github.com/SimonSchubert/omalauncher). It shows a glass that fills up, a 7-day bar chart, a daily goal you can change on the tile, and a live ml counter. Written in OWL (owl 23), 3×1 cells, no shell commands and no packages to install. See [docs/INSTALL.md](docs/INSTALL.md) to install and [docs/USAGE.md](docs/USAGE.md) to use it. MIT licensed.

**Water Widget+** é um widget de tela inicial para o [omalauncher](https://github.com/SimonSchubert/omalauncher) que acompanha o consumo de água em pixel art. Ele mostra um copo que enche, um gráfico de 7 dias, a meta diária configurável direto no tile e o total em mililitros — tudo com as cores do tema do Omarchy.

![Print do widget no tamanho real da tela, 3x1 células (516x178 px), com dados ao vivo](screenshots/water-front.png)

*Print gerado por `owl-check` no tamanho em que o widget está na tela inicial (3×1 células, 516×178 px), com dados ao vivo.*

## O que ele faz

- **Copo animado:** a água sobe suavemente quando você registra um copo; há ondas, bolhas, respingos e faíscas quando a meta é atingida.
- **Contador e meta:** mostra `copos / meta` e o equivalente em ml (cada copo = 250 ml). A meta padrão é 8 copos (2 L) e pode ir de 1 a 30.
- **Gráfico de 7 dias:** barras dos últimos sete dias, com uma linha tracejada na meta e letras de Seg a Dom.
- **Histórico automático:** ao virar o dia, o total do dia anterior vai para o histórico e o contador zera.
- **Configuração no próprio tile:** toque na área central para girar para a tela de meta e ajuste com `+` / `−`.
- **Sem Linux necessário:** a única fonte é `clock`; não há comandos, pacotes, chaves de API nem rede.
- **Textos em pt-BR e inglês** via `strings { }`, seguindo o idioma do aparelho (`ÁGUA` / `WATER`).
- **Leve:** usa `fps` adaptativo — 30 quadros/s durante animações, 8 quando parado.

## Instalação rápida

```sh
cp market-islate1-water.owl ~/.config/omalauncher/widgets/
owl-check ~/.config/omalauncher/widgets/market-islate1-water.owl
```

O launcher coloca o widget na tela inicial sozinho. Para movê-lo ou redimensioná-lo, edite
`~/.config/omalauncher/home/layout.toml` (veja [docs/INSTALL.md](docs/INSTALL.md)).

Não há pacotes para instalar: o arquivo declara `requires { pacman: [] }`.

## Como usar

| Ação | Resultado |
|---|---|
| Toque no copo ou no botão `+` | Adiciona 1 copo (250 ml) |
| Toque no botão `−` | Remove 1 copo |
| Toque na área central entre o copo e os botões | Gira para a tela de configuração da meta |
| Na tela de meta, `+` / `−` | Aumenta / diminui a meta em 1 copo |
| Na tela de meta, toque na área central | Volta para o copo |

Os valores de copos, meta, dia e histórico são `persist`: sobrevivem a reinícios do launcher.

## Estrutura do repositório

```
.
├── README.md                      # esta apresentação
├── market-islate1-water.owl       # widget OWL (owl 23) — o arquivo que vai para o launcher
├── screenshots/
│   └── water-front.png            # print do tile com dados ao vivo
├── docs/
│   ├── INSTALL.md                 # instalação, posição na home e remoção
│   ├── USAGE.md                   # interações, contadores e histórico
│   ├── CUSTOMIZATION.md           # o que e como alterar no código
│   └── TROUBLESHOOTING.md         # diagnósticos do owl-check e problemas comuns
├── CONTRIBUTING.md
└── LICENSE                        # MIT
```

## Desenvolvimento

O widget é um único arquivo `.owl`. Depois de editar, salve e rode:

```sh
cd ~/.config/omalauncher/widgets
owl-check market-islate1-water.owl
```

O comando espera o launcher carregar o arquivo, mostra erros de compilação e de execução e
imprime o caminho de um PNG do tile com dados ao vivo. Erros também vão para
`.errors/market-islate1-water.owl.txt`. Veja [docs/CUSTOMIZATION.md](docs/CUSTOMIZATION.md)
antes de mexer no código e [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) se algo não aparecer.

## Origem e licença

O arquivo `market-islate1-water.owl` vem da loja de widgets do omalauncher (publicado como
`islate1/water`) e declara `version: "2.2"`, `license: "MIT"`, `category: "sport"` e `owl: 23`
em seu bloco `meta`. Este repositório publica o widget com documentação e print.
Licença MIT — veja [LICENSE](LICENSE). Não há afiliação com o projeto omalauncher.
