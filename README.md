# Rose Studio

An offline bouquet designer for Mira’s fictional flower shop.

![Rose Studio preview](./preview.png)

Choose roses, finishes, quantity, delivery and extras. Preview the bouquet, add a note, review an itemised quote and download it. The gift helper creates a prompt to take to a separate AI chat; paste its reply into the note. Local JavaScript calculates prices. There is no embedded model, API key, payment or order service.

## Run

Open `index.html` in a browser.

## Example

Six red and three pink roses, Sage paper, Gold ribbon and Baby’s breath:

`6 × 75 + 3 × 100 + 40 + 50 = Rs 840`

Two of these with delivery and no extras:

`2 × 840 + 80 = Rs 1,760`

## Manual checks

- [ ] Change bouquet size, colours and split; verify the preview and stem counts.
- [ ] Select Sage, Gold and Baby’s breath; confirm Rs 840.
- [ ] Set quantity to two and delivery; confirm Rs 1,760 with no extras.
- [ ] Review and download the quote; try the prompt, note limit and reset.

**Design change:** Botanical stationery styling, layered petals, folded paper, a ribbon bow, labelled swatches and phone-friendly total and next action.

**Test observation:** Checked Rs 450 default, Rs 840 bouquet, mobile controls, quote, note limit and reset.

AI-assisted development; human testing.
