## How does the board work?

The Board is a predefined list of tiles where each tile knows it's neighbors.
This could be achieved by giving the Tile class a neighbors list so each Tile-Object has its neighbors saved in said list.
To differentiate between next movable tiles and the last tile, a last-tile field could be added as well.
