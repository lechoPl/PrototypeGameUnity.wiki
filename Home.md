Welcome to the PrototypeGameUnity wiki!

Notes:
https://docs.google.com/document/d/1owJoPP2kwWf_rbenurwSZHhm54y0_eiXLNK1Svbxn6k/edit


Propozycja struktury mapy:

`Board : Tile {`
 `List<Tile> childTiles; // `

 `addTile(Tile tile) {`
  `childTiles.add(tile);`
 `}`

 `addBoard(Board board) {`
  `childTiles.add(board);`
 `}`

 `draw(Canvas canvas) {`
  `super.draw(canvas);`
  `for(Tile tile : childTiles) {`
   `tile.draw(canvas);`
  `}`
 `}`
`}`

`Tile { `
 `protected int width, height;`
 `protected int posX, posY;`
 `private Image image;`

 `draw(Canvas canvas) {`
  `canvas.draw(image, posX, posY);`
 `}`
`}`