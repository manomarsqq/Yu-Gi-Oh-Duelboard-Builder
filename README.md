# Duel Board Builder

Open [index.html](index.html) in a browser to build a Yu-Gi-Oh! duel for AO3 or fiction.live. The editor saves your current board in that browser. A local file and the hosted site keep separate drafts, including the selected posting platform. Copy a scene before switching examples or replay steps.

## Try the example

1. Choose **Load the example duel**. Select Sogen, the green Field Spell in the middle of Joey’s hand.
2. Choose **Play face-up in the Field Zone**. The hand shrinks, grassland replaces the black field, and both Warriors gain 200 ATK and DEF. Select the Field Zone and choose **Empty this zone** to remove the scenery and bonus.
3. Turn on **Reader view**. Open a face-up card, Graveyard, Extra Deck or banished pile. Open a listed card to see its picture and details. Close the section with the same control. Switch Reader view off to edit again.

## Publishing on AO3

1. Choose **AO3** and **Copy the Work Skin**. In *Dashboard → Skins → My Work Skins*, create a Work Skin or replace the previous builder CSS in your existing one. Preserve any unrelated rules you added. The stylesheet retains styling for older boards.
2. Select the Work Skin on your work’s Edit page. Use **Copy board code** for each scene, then paste into the chapter editor in **HTML** mode. Leave blank lines between your prose and each block. Use Preview before posting.
3. Check the chapter with and without creator styling. The field layout needs the Work Skin. Cards and piles use native expandable HTML, so the text still opens without JavaScript or hover. Remote pictures require a working host and the reader’s image settings must allow them.
4. To continue the duel, paste the HTML into **Edit a board you made before**. A pasted scene restores what readers could see. Hidden identities stay in the browser draft only. Loading another board replaces that draft.

## Make your own theme

1. In **Board appearance**, choose a theme and open **Customize theme**. Pick colors or enter six-digit hex codes. Set one mat color for a solid field or both for a gradient. Changing the mat replaces the preset pattern. A direct HTTPS image can sit over the mat, and a face-up Field Spell takes priority. The image link will be public in the board code.
2. Change the lettering and zone style. Use the arrow beside a color to undo that override, or **Restore preset** to remove all edits to this preset. Every preset keeps its own edits in the current draft.
3. Give your design a name and choose **Save** to keep it in this browser. Choose a saved theme and **Apply** to reuse it. A board pasted back into the builder restores its own design even on a different computer.
4. Copy the **board code** and **Work Skin** after customizing. The full stylesheet includes your current design and saved themes. To keep custom designs from other chapters that aren't saved in this browser, use **Copy theme CSS** and append those rules to your existing updated skin. The same approach works with the story CSS on fiction.live.

## Setting the scene

- **Board appearance** controls the theme, layout, field scenery and stat changes. Choose classic DM / GX to hide both Extra Monster Zones. Switching back restores their draft contents. The classic export omits those zones’ cards.
- **Field Spells** use the artwork area of the linked card image. Set a landscape URL in the Field Zone for a different crop or custom card. Automatic selection checks the bottom and top fields, then the partners. Choose a preferred field when multiple spells are active, or turn scenery off. Set cards do not reveal their scenery.
- **Stat changes** are attached to the card that causes them. Select a Field Spell, Spell/Trap or monster and choose **Add ATK / DEF change**. Enter signed values such as +500 and -200. Leave a stat blank to keep it unchanged. Choose whose monsters are affected and optionally limit them by type (comma-separated) and attribute. Add a second change for a different group. Sogen starts with its editable +200/+200 rule.
- **Stats** show ATK in Attack Position and DEF in Defense Position. Open the card for current and printed values. Matching changes stack while their sources are face-up in play. A manual **Current ATK** or **Current DEF** takes priority for that stat. Imported replays start with changes disabled to preserve their numbers.
- **Themes** include Black void, Battle City at sunset, Duel Academy with a two-tone mat, and Holographic with a neon grid. An active Field Spell’s scenery replaces the mat. Its stat changes are independent of the scenery setting.
- **Missing pile descriptions** can be filled from YGOPRODeck using **Fill missing descriptions** in a Graveyard, Extra Deck or banished pile. Only names of revealed cards with blank text are queried. For your own cards, open **Edit card or visibility** and enter **Card text**.
- **Portraits and card sleeves** take direct image links for each duelist. Leave a sleeve blank to use the classic back.
- **Visibility** is per card. Reveal individual hand cards, set cards face-down and mark pile entries as concealed, or enter a total larger than the visible list. The Main Deck shows a count. The export omits hidden names, pictures and effects. Check that your own chain descriptions and damage lines avoid spoilers.
- **Card reveals** can be copied from a selected public card for use between paragraphs. Use **Highlight this card** to feature its details below the field.
- **Chains** take one activation per line, optionally followed by a vertical bar and its result. The builder displays activation order and lists outcomes in reverse. Include the chain below the board or copy it separately. The author supplies the outcomes.
- **Damage lines** preview LP before and after a change. Copy the line before applying the change to the board.

## Other duel formats


- **Tag Duels** (two against two): each team can share one field and Graveyard, with each partner's own Deck and Extra Deck beside their hand, or every duelist can have their own field. Each team can share its Life Points, or every duelist can have their own. The board marks whose turn it is.
- **All against all:** four duelists, each with their own field, Life Points and colour.
- **Dueling Nexus replays:** paste a replay link from duelingnexus.com and step through the duel (every summon, activation, attack and phase), copying a board for any moment. Card details and pictures are filled in automatically, and each Dueling Nexus account can be given the name to use in your story (remembered for later replays). If a link won't load, a *Copy from Dueling Nexus* bookmark can copy the replay from its page instead (in browsers that keep scripts as bookmarks, like Chrome).

## Using it on fiction.live

1. Set **Where you're posting** to **Fiction.live** in the builder.
2. **Once per story:** turn on **scripting** in your story's Story Settings (fiction.live only uses a story's CSS while it's on). Open your story's CSS page by adding `/css` to the end of the story's address, press **Copy the story CSS** in the builder, and paste it into the box. It saves by itself.
3. Build your board, press **Copy board code**, click **Source** in the update editor's toolbar, paste, click **Source** again, and post the update.

Fiction.live's editor breaks tables apart, so its board code builds the field from divs. The site also ties single colors in a story's CSS to light or dark mode, so the builder writes its stylesheet's colors in a form that holds in both. Use the builder's fiction.live versions rather than the AO3 ones, and paste the story CSS again after updating the builder. Card and pile details open on hover there.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The builder. Open locally in a browser. Lookups and linked images use the internet. |
| `ao3-work-skin.css` | The AO3 Work Skin, with comments explaining every part. The builder makes fiction.live's copy from it. |
| `duel-board-template.html` | The original annotated template, kept for older chapters. |
| `sogen-example.html` | Current AO3 chapter fragment with Sogen in play. Paste it in HTML mode or load it back into the builder. |

## Pictures

AO3 can't store images, so boards link to pictures hosted elsewhere. **Look up** fills in the card's picture link from Cardsrealm's image server for you.

To use a different picture, upload it to an image host and paste the **direct** link (it usually ends in `.png` or `.jpg`). YGOPRODeck asks people not to link its card pictures directly, so save those and re-host them instead.

New cards can use **Look up** for data from [YGOPRODeck](https://ygoprodeck.com/api-guide/) and art from [Cardsrealm](https://cardsrealm.com/en-us/api). For a custom card, enter the name, type, text and image link yourself. Pile editors also offer **Add custom card**. The sample uses [linked card images](https://github.com/Karvp/ygocards) and a [spiral back](https://github.com/RedRaptor10/ygopro-classic). Like all remote pictures, they depend on their hosts.

## Maintenance

Keep the contents of `ao3-work-skin.css` identical to the embedded `skin-css` block in `index.html`. AO3 adds the `#workskin` prefix. The first 19 sections preserve existing chapters. The night board uses section 20 in addition to those rules.

When changing the exporter, check the [chapter HTML filter](https://github.com/otwcode/otwarchive/blob/master/config/initializers/gem-plugin_config/sanitizer_config.rb), [paragraph conversion](https://github.com/otwcode/otwarchive/blob/master/lib/paragraph_maker.rb), [CSS cleaner](https://github.com/otwcode/otwarchive/blob/master/lib/css_cleaner.rb) and [Work Skin rules](https://github.com/otwcode/otwarchive/blob/master/app/models/work_skin.rb). Test a saved board after filtering and re-import it. Check that private names, face-down artwork and hidden effects never reach the exported markup.
