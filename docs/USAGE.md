# Como usar

## As duas telas do tile

O widget tem duas faces, como uma moeda:

1. **Frente** (estado inicial): copo, gráfico de 7 dias e contador.
2. **Meta** (`META`): mostra a meta em ml e permite ajustá-la com os mesmos botões `+` / `−`.

Toque na área central (entre o copo e os botões) para girar; a transição leva cerca de 0,45 s.
Toque na área central novamente para voltar.

## Zonas de toque

Coordenadas em "pixels de arte" internos (a largura `gw` é calculada a partir da largura real do tile):

| Zona | Toque |
|---|---|
| `x < 18` (copo) ou `x ≥ gw − 22` (botões), exceto a linha de baixo | Adiciona 1 copo, até 30 |
| `x ≥ gw − 22` e `y > 18` (botão `−`) | Remove 1 copo, nunca abaixo de 0 |
| `18 ≤ x < gw − 22` (meio, sem botões) | Gira entre frente e meta |
| Na tela de meta, botão `+` / `−` | Meta +1 / −1 copo, limitada a 1–30 |

Ao pressionar qualquer botão há um feedback háptico leve (`haptic("light")`).

## Contador, meta e ml

- Cada copo vale **250 ml** (`ml = glasses * 250`).
- Meta padrão: **8 copos = 2000 ml = 2 L**. Na tela de meta ela aparece como `2000 ML`.
- A água no copo é desenhada em 20 linhas; a altura é `glasses / goal`, limitada a 0–1.
- Quando a meta é batida, o número fica com cor de destaque e aparecem faíscas.

## Animações

| Efeito | Duração |
|---|---|
| Água subindo / descendo após `+` ou `−` | 0,4 s (ease cúbico) |
| Respingos após `+` | 0,6 s |
| Bolhas subindo no copo | 1,2 s |
| Giro entre as duas faces | 0,45 s |

Os quadros por segundo sobem para 30 enquanto qualquer animação acontece e voltam a 8
quando o tile está parado, para economizar bateria.

## Gráfico dos 7 dias

- As sete barras vão de **segunda (mais antiga) até hoje (mais recente)**; as letras
  `STQQSSD` (pt-BR) ou `MTWTFSS` (inglês) aparecem embaixo.
- O valor de hoje é o contador atual; os seis anteriores vêm de `log`, um mapa
  persistente com chaves no formato `yyyyMMdd`.
- A altura de cada barra é proporcional ao maior valor entre as barras e a meta
  (`top`), e uma linha pontilhada marca a meta.
- Uma barra que atingiu a meta ganha cor mais clara.

## Virada do dia

O widget usa `clock` a cada 30 s e compara `yyyyMMdd` com o dia salvo em `day`.
Quando o dia muda:

1. o total do dia anterior é gravado em `log[dia]`;
2. o contador volta a zero;
3. o dia atual passa a ser o novo `day`.

Não é preciso zerar manualmente. A meta e o histórico permanecem intactos.

## Dados salvos

Estados com `persist` (sobrevivem a reinícios do launcher):

| Estado | Conteúdo |
|---|---|
| `glasses` | copos registrados hoje |
| `day` | data atual em `yyyyMMdd` |
| `goal` | meta em copos |
| `log` | mapa data → copos dos dias anteriores |

Os demais estados (`tapAt`, `from`, `press`, `bubbleAt`, `face`, `flipFrom`, `flipAt`)
são apenas animação e voltam ao inicial quando o widget recarrega.
