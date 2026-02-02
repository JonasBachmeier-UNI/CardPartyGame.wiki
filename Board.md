# Description
The Board is a predefined list of tiles where each tile knows it's next neighbors. The Tiles are indexed from _000_ to _n00_ with parallel paths having _m01_ to _mxy_ as index

# How moving on the board works
Knowing the neighbor could be achieved by giving the Tile class a neighbors list. 
To know the previous Tile, the tiles with a lower index may be retrieved.
Actual player movement is handled by the **_GameManager_**

