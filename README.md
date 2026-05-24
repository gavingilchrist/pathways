# pathways
A card-placement puzzle game made with pygame.

## Installation

```
pip install pathways-game
```

## How to play

```
python -m pathways
```

Place 4x4 colored cards onto the board to build contiguous regions of the same color. Larger regions score more points.

### Controls

- **Left click** -- place the current card
- **Right click** -- rotate the current card
- **Mouse** -- move the current card
- **Backspace** -- quit

### Rules

- The first card is placed automatically in the center of the board.
- Each subsequent card must be placed adjacent to an existing card.
- Cards cannot overlap.
- When you place a card, any same-color squares that touch (horizontally or vertically) merge into a region. You score points equal to the total size of each region that grows.
- The game ends after all 42 cards have been placed. Try to maximize your final score!

## Requirements

- Python >= 3.9
- pygame >= 2.6
- numpy >= 2.0
