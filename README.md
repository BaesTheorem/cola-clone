# cola-clone

An open recipe for a cola that tastes like Coca-Cola.

The formula is version 111C from the YouTuber LabCoatz, who spent about a year on it. He had friends run Coke through mass spectrometers, read the published flavor chemistry, and then tuned test batches with orthogonal arrays until blind tasters couldn't reliably tell the two apart. He calls the result LabCola. His video is [here](https://www.youtube.com/watch?v=TDkH3EbWTYc) and the numbers below come from the "current recipe" in its description, which updates a few values shown on screen.

This is not Coca-Cola's secret formula. Coke has never published that, and it uses a decocainized coca leaf extract you can't legally buy. Tea tree oil and fenchol stand in for the coca leaf. Coca-Cola is a trademark of The Coca-Cola Company, which has nothing to do with this repo.

`recipe.json` has the same recipe in machine-readable form. [SOURCING.md](SOURCING.md) covers where to buy the phosphoric acid and fenchol, which are the two ingredients you can't find in a store.

## How it works

One liter of soda is:

| Amount | Ingredient |
| --- | --- |
| 104 g | sugar, dissolved in as little water as you can |
| 1 mL | flavor solution A |
| 10 mL | flavor solution B |
| to 1 L | cold carbonated water |

Solutions A and B are concentrates. A full batch of each is 1 L, which is enough for 1000 L and 100 L of soda. The small batch column makes enough for about 10 L of soda from B, and A lasts far longer than that either way.

## Flavor solution A (oils in alcohol)

Mix the oils first. Then take 20 mL of the oil mix (2 mL for the small batch) and dilute it with food-grade 95% ethanol. Keep the leftover oil mix sealed.

| Oil | Full batch | Small batch |
| --- | --- | --- |
| Lemon oil | 45.8 mL | 4.58 mL |
| Lime oil | 36.5 mL | 3.65 mL |
| Tea tree oil (Melaleuca alternifolia) | 8 mL | 0.80 mL |
| Cassia cinnamon oil | 4.5 mL | 0.45 mL |
| Nutmeg oil | 2.7 mL | 0.27 mL |
| Sweet orange oil | 1.2 mL | 0.12 mL |
| Coriander oil | 0.7 mL | 0.07 mL |
| Alpha-fenchol (over 90%) | 0.6 mL | 0.06 mL |
| Oil mix used | 20 mL | 2 mL |
| Diluted with 95% ethanol to | 1 L | 100 mL |

## Flavor solution B (water-based)

Combine everything, then top up with water.

| Ingredient | Full batch | Small batch |
| --- | --- | --- |
| Durkee caramel color | 185 mL | 18.5 mL |
| Food-grade vegetable glycerin | 150 g | 15 g |
| 85% phosphoric acid | 43 mL | 4.3 mL |
| Wine tannin | 10 g | 1.0 g |
| Caffeine | 9.65 g | 0.965 g |
| 5% white vinegar | 10 mL | 1.0 mL |
| Vanilla extract (or 0.95 g/L vanillin solution) | 10 mL | 1.0 mL |
| Diluted with water to | 1 L | 100 mL |

If you have Shanks caramel color, use 320 mL in place of 185 mL of Durkee. Durkee is much stronger.

## Checks

At 10 mL of B per liter, the soda has about 97 mg of caffeine per liter, or 34 mg per 12 oz can. That's the figure Coca-Cola publishes. 104 g of sugar per liter works out to about 417 kcal, against roughly 420 for Coke.

## Notes

- For glass-bottle Mexican Coke, add more lime oil.
- Nothing replaces fenchol. Basil doesn't contain a useful amount of it, whatever Wikipedia says. It smells musty and earthy on its own.
- Fenchol melts at 35 to 40 °C, so it's a solid at room temperature. Weigh it (about 0.57 g for the full batch) or melt the vial in hot water before you pipette.
- There's no "food grade" standard for essential oils, so buy oils sold as pure. LabCoatz used NOW and Aura Cacia. The [Hackerspace Nijmegen build log](https://hackerspacenijmegen.nl/Projects:Making_cola) lists every brand they bought.
- The small amounts in solution A need a micropipette or at least a 1 mL syringe. A 0.01 g scale covers the caffeine and tannin.
- Vegan, apart from one thing to check: US cane sugar is sometimes filtered through bone char. Beet sugar avoids it.

## Safety

85% phosphoric acid is corrosive. Wear gloves and eye protection, and add it to water rather than the other way around. Undiluted essential oils irritate skin and are toxic if swallowed. Don't taste either concentrate on its own.

Tea tree oil appears to be GRAS but isn't FDA-approved as a food additive, and it's toxic in large doses. This recipe uses about a fifth of the 10 ppm beverage limit. Don't sell drinks made from it without looking into that properly.

## Sources

- LabCoatz, [the video](https://www.youtube.com/watch?v=TDkH3EbWTYc) (January 2026)
- The paper he worked from: [doi:10.1021/jf504954p](https://pubs.acs.org/doi/10.1021/jf504954p)
- [OpenCola](https://en.wikipedia.org/wiki/OpenCola_(drink)), the GPL cola recipe from 2001, for anyone who wants a non-Coke cola

## License

The formula comes from LabCoatz's work, so credit him if you build on it. Everything written in this repo is released under CC0 1.0 (see `LICENSE`). Pull requests with tasting notes or better measurements are welcome.
