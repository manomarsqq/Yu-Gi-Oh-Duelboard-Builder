# Duel Board Builder

Make Yu-Gi-Oh! duel boards for your AO3 or fiction.live story by clicking and typing — no code to write.

**Open the builder:**

## What it does

- Shows the whole field: both duelists' LP, hands, Deck/Extra Deck/Graveyard piles, Monster, Spell & Trap, Field and Extra Monster Zones, phase and turn.
- **Look up** fills in a card's type, attribute, level, ATK/DEF and text by name, from [YGOPRODeck](https://ygoprodeck.com/api-guide/)'s free card database, and its picture from [Cardsrealm](https://cardsrealm.com/en-us/api).
- Cards in hand can be kept secret or **revealed** face-up.
- **Tag Duels** (two against two): each team can share one field and Graveyard, with each partner's own Deck and Extra Deck beside their hand, or every duelist can have their own field. Each team can share its Life Points, or every duelist can have their own. The board marks whose turn it is.
- **All against all:** four duelists, each with their own field, Life Points and colour.
- **Dueling Nexus replays:** paste a replay link from duelingnexus.com and step through the duel (every summon, activation, attack and phase), copying a board for any moment. Card details and pictures are filled in automatically, and each Dueling Nexus account can be given the name to use in your story (remembered for later replays). If a link won't load, a *Copy from Dueling Nexus* bookmark can copy the replay from its page instead (in browsers that keep scripts as bookmarks, like Chrome).
- **Graveyard, Extra Deck and banished lists:** readers point at or tap a Graveyard, Extra Deck or banished pile to see the cards in it, with pictures. A Graveyard lists its newest card first; for an Extra Deck you list only the cards readers should know about.
- Real card pictures: on the field, as a pop-up when a reader points at a card, or in the info panel. The builder checks each picture link and explains what's wrong with a bad one.
- Pointing at a card can swap the info panel to that card's details.
- **Copy board code** gives you HTML to paste into your chapter (in AO3's HTML mode, or fiction.live's Source view). Paste a board back in to keep editing it next turn.
- **Where you're posting** (AO3 or Fiction.live) at the top of the builder changes the board code and the steps to suit that site.

## Using it on AO3

1. **Once per work:** copy the Work Skin (the button in the builder, or `ao3-work-skin.css`), create it under *Dashboard → Skins → My Work Skins → Create Work Skin*, and select it on your work's Edit page.
2. Build your board, press **Copy board code**, and paste it into your chapter with the editor in **HTML** mode.

## Using it on fiction.live

1. Set **Where you're posting** to **Fiction.live** in the builder.
2. **Once per story:** turn on **scripting** in your story's Story Settings (fiction.live only uses a story's CSS while it's on). Open your story's CSS page by adding `/css` to the end of the story's address, press **Copy the story CSS** in the builder, and paste it into the box. It saves by itself.
3. Build your board, press **Copy board code**, click **Source** in the update editor's toolbar, paste, click **Source** again, and post the update.

Fiction.live's editor breaks tables apart and cleans HTML out of a story's CSS, so its board code builds the field from divs and its stylesheet has no comments. Use the builder's fiction.live versions rather than the AO3 ones.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The builder. Everything it needs is inside this one file. |
| `ao3-work-skin.css` | The AO3 Work Skin, with comments explaining every part. The builder makes fiction.live's copy from it. |
| `duel-board-template.html` | A hand-written, commented example board, for anyone who wants to edit the HTML directly. |

## Pictures

AO3 can't store images, so boards link to pictures hosted elsewhere. **Look up** fills in the card's picture link from Cardsrealm's image server for you.

To use a different picture, upload it to an image host and paste the **direct** link (it usually ends in `.png` or `.jpg`). YGOPRODeck asks people not to link its card pictures directly, so save those and re-host them instead.
