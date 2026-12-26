## In one sentence

You can solve a Rubik's Cube by understanding one idea, moving a few pieces and then undoing the disturbance, instead of memorising dozens of move sequences.

## The solving order

```mermaid
%%{init: {"themeVariables": {"fontSize": "22px"}}}%%
flowchart TD
    A[Fix the viewing position] --> B[Build the left and right bridges]
    B --> C[Turn the top corners yellow side up]
    C --> D[Put the top corners in the right places]
    D --> E[Solve the last six edges]
```

## Summary

Popular methods ask beginners to learn long lists of sequences. CFOP, the best-known speed method, has over 100. Philo Li proposes learning why the sequences work.

The key idea is the commutator: do A, do B, undo A, undo B. The author compares it to a lift. A person walks in, the lift goes up, the person walks out, and the lift returns. The lift is back where it was, but the person has moved. On the cube, the simplest example is `R U R' U'`. Here R is the right face, U is the top face, and the apostrophe means anticlockwise. M is the middle layer.

1. **Fix the position.** Hold the cube with green in front, yellow on top and red on the left. Keep it that way.
2. **Build two bridges.** Make a 1×2×3 block on the left, then one on the right. When you need space, move the left block aside and put it back afterwards.
3. **Orient the top corners.** `R U' L' U R' U' L U` cycles three corners. Repeat it, or its mirror image, until all four show yellow on top.
4. **Place the top corners.** `R U2 R' U' R U2 L' U R' U' L` swaps the two corners on the right. Use it until the side colours match.
5. **Solve the last six edges.** Use only M and U moves. First turn every edge the right way with `M' U M`. Then place the red and orange side edges, and finally the blue and green ones with `M' U2 M`.

- The cube has about 4.3 × 10¹⁹ states.
- The author expects beginners to get below 90 seconds with a little practice.
- Competitive speed still requires long, rigorous training.

## Credibility

**High.** We simulated the main sequences, and they do what the solution needs. Three details are off.

- The promise of not memorising "a single algorithm" is too strong. Steps 3 and 4 use fixed sequences of 8 and 11 moves.
- The split of the corner sequence into A and B is wrong. It works with A = `R` and B = `U' L' U`.
- The last link to the scrambled cube omits a D move, so it shows a different scramble.

## Author's interest

**Yes, disclosed.** The article links to the author's own free online cube and says who made it. We found nothing for sale.

## Critique

The hardest part for a beginner, building the right bridge without breaking the left one, gets only a few lines and one worked example. The best counterargument is that a layer-by-layer method with a handful of memorised sequences may bring a first success sooner, and understanding can come later.
