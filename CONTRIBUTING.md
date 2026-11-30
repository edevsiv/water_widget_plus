# Contribuindo

Correções, traduções e melhorias no desenho são bem-vindas.

## Fluxo

1. Faça um fork e crie um branch para a alteração.
2. Edite apenas `market-islate1-water.owl` e/ou a documentação.
3. Valide o widget com o launcher:

   ```sh
   cp market-islate1-water.owl ~/.config/omalauncher/widgets/
   cd ~/.config/omalauncher/widgets
   owl-check market-islate1-water.owl
   ```

4. Abra o PNG indicado por `owl-check` e confira se texto, copo, gráfico e botões cabem
   no tile 3×1. A saída não pode conter erros de compilação.
5. Atualize o README e os arquivos de `docs/` quando o comportamento mudar.
6. Abra um pull request descrevendo o que mudou e o que foi visto no preview.

## Regras para o `.owl`

- Mantenha `requires { pacman: [] }` enquanto não houver comandos no arquivo. Se adicionar
  `cmd`, `stream`, `file` ou `Terminal`, declare os pacotes em `requires` e documente a
  mudança.
- Não coloque chaves, tokens ou senhas no arquivo. Use `state chave = null secret`.
- Respeite o limite de nós do tile (500) e mantenha o desenho abaixo de ~4 ms por quadro.
- Novos textos precisam entrar em cada bloco de `strings { }` e ter glifo no mapa `FONT`.

## Reportando problemas

Inclua a versão do launcher (`omalauncher version`), a saída de
`owl-check market-islate1-water.owl`, o conteúdo de
`~/.config/omalauncher/widgets/.errors/market-islate1-water.owl.txt` e, se possível, o
print gerado em `.preview/`.
