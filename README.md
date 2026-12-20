# Symbol Match Generator

Turn your own pictures into a printable card game: 31 round cards with 6 symbols each, and **any two cards always share exactly one symbol**. The first player to spot it wins the round. Great for kids, using photos of family, pets or favourite characters.

![Six sample cards: any two of them share exactly one symbol](docs/cards.png)

You may know the idea from games like Dobble or Spot It!. This project is independent, not affiliated with their publishers, and contains no original artwork.

## How to use it

1. Download [`index.html`](index.html) and open it in your browser. Nothing to install.
2. Drop in your pictures or click to choose them: at least 6, ideally 31 different ones.
3. Click **Generate cards**. You get an A4 PDF with 6 cards per page.
4. Print, cut out, play.

![The generator with 31 pictures uploaded](docs/upload.png)

Want to try it right away? Use the 31 sample symbols in [`examples/symbols`](examples/symbols). This is what comes out: [`docs/example-cards.pdf`](docs/example-cards.pdf).

Your pictures never leave your computer: everything runs locally in the browser. Only the font (Google Fonts) and the PDF library [jsPDF](https://github.com/parallax/jsPDF) are loaded from the web.

## How it works

The cards are the lines of a finite projective plane of order 5: 31 points (symbols), 31 lines (cards), 6 points on every line, and any two lines meet in exactly one point. That is why every pair of cards shares exactly one symbol.

On each card one large symbol sits in the middle; the other five are placed around it with random rotation and size, checked for collisions with each other and with the card edge.

## License

[MIT](LICENSE). The sample symbols in `examples/symbols` are simple shapes drawn for this project and fall under the same license.
