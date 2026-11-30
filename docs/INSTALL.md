# Instalação

## Requisitos

- **omalauncher** com suporte a OWL 23 ou superior (esta versão do launcher tem OWL 28).
- **Nenhum pacote do Arch.** O widget não executa comandos: sua única fonte é `clock` e ele
  declara `requires { pacman: [] }`. Funciona até em aparelhos sem o Linux instalado.
- Nenhuma permissão do Android é solicitada: não usa localização, calendário, notificações nem rede.

## Instalar

1. Copie o arquivo para a pasta de widgets:

   ```sh
   cp market-islate1-water.owl ~/.config/omalauncher/widgets/
   ```

2. O launcher detecta o arquivo em menos de um segundo e coloca o widget na tela inicial
   com o tamanho declarado no arquivo (`size: 3x1`, `minSize: 3x1`).

3. Confira a instalação:

   ```sh
   cd ~/.config/omalauncher/widgets
   owl-check market-islate1-water.owl
   ```

   A saída deve dizer `compiles` e mostrar o caminho do PNG do preview, por exemplo:

   ```
   market-islate1-water.owl: compiles
     preview: /root/.config/omalauncher/widgets/.preview/market-islate1-water.owl.png (3x1 cells, 516x178 px, with live data); look at it to check the layout
     on home: 3x1 cells at x=3 y=2, as ~/.config/omalauncher/home/layout.toml has it; change it there, not with size:
   ```

## Posição e tamanho na tela inicial

A posição e o tamanho atuais ficam em `~/.config/omalauncher/home/layout.toml`, não no `.owl`:

```toml
{ widget = "market-islate1-water.owl", x = 3, y = 2, w = 3, h = 1 }
```

- `x` / `y`: célula inicial (a grade tem 6 colunas e cerca de 12 linhas).
- `w` / `h`: largura e altura em células. O mínimo recomendado é `3x1`; em larguras menores
  o copo, o gráfico e os botões deixam de caber.
- Mova e redimensione também direto na tela do celular. Alterações no `layout.toml`
  aparecem em segundos; `errors.txt` na mesma pasta aponta o que foi ignorado.

O widget não declara `page:` nem `order:`, então ele é colocado pela ordem padrão do launcher.
Se quiser que ele comece em outra página ou posição, ajuste `layout.toml` após a primeira
colocação, como descrito no README de `~/.config/omalauncher/widgets`.

## Atualizar

Substitua o arquivo `.owl` pela versão nova com o mesmo nome e rode `owl-check` novamente.
Os valores `persist` (copos de hoje, meta e histórico) ficam no launcher e não são apagados
pela troca do arquivo.

## Desinstalar

Remova o arquivo da pasta de widgets e a linha correspondente de
`~/.config/omalauncher/home/layout.toml`. Não há arquivos de configuração ou serviços
criados fora dessas duas pastas.
