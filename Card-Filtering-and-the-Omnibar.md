The omnibar is the text entry field at the top of the Deck view and Database view. It has slightly different behavior depending on which view you're in, but always has two primary functions; filter the list of cards you are looking at, or input a command to the program.

# Universal Interactions

## Navigation

When the omnibar is focused, the following navigation commands are useful to know;
- `Enter` switches to the Card List (assuming there are cards there after the filters are applied)
- `Tab` switches between the Deck view and the Database view. The former shows cards already added to the deck, while the latter allows you to search for and add new cards to the deck.
- `Esc` returns to the main menu.

## Specific Filtering
Use the below shortcuts to filter the card list.
- `n:{VALUE}` requires that {VALUE} be part of the card's name.
- `te:{VALUE_LIST}` requires that {VALUE} be part of the card's text. 
  - To input a string that includes spaces or other non-alphabetical symbols, please enclose the entire string in quotation marks.
  - A {VALUE_LIST} can be composed using the `+` or `&` symbols to represent a logical AND, and the `/` or `|` symbols to represent a logical OR. There are no parentheses or other ways of indicating precedence at the moment (this is planned for v2) so currently ANDs take precedence by default.
- `ty:{VALUE_LIST}` requires that {VALUE} be part of the card's types.
  - There are several shortcuts for common types:
    - `l`: legendary
    - `c`: creature
    - `p`: planeswalker
    - `e`: enchantment
    - `a`: artifact
    - `i`: instant
    - `s`: sorcery
    - `per`: permanent (i.e. not instant or sorcery)
- `cmc:{RANGE}` filters based on a card's converted mana cost (aka mana value)
- `p:{RANGE}` filters based on a card's power
- `t:{RANGE}` filters based on a card's toughness
  - {RANGE} can take the form of a number, optionally preceded by a less-than or greater-than sign, or a range. In the case of power and toughness, {RANGE} can also be the `*` symbol.
  - `4` or `<2` or `>5` or `3-6` or `*`
- `c:{COLOR}` filters based on the colors of the card's mana value.
- `ci:{COLOR}` filters based on the colors of the card's color identity.
- `r:{RARITY}` requires that the card's rarity be as given. The accepted values are `c`, `u`, `r`, and `m`.
- `tag:{TAG}` requires that the card have exactly the given tag in its tag list. Note that an exact match is required, so the tag `draw` is distinct from the tag `draws`, for example.

### Examples

`te:"draw a card"+"discard a card"` - selects all cards that have both the text "draw a card" and "discard a card" in their card text.

`ty:e/a ci:u` - selects all enchantments and artifacts that have Blue as part of their color identity.

`ty:c te:"+1/+1 counter" cmc:<3` - selects all creatures with cmc 0, 1, or 2 that have the phrase "+1/+1 counter" in their card text.

`tag:main r:c` - selects all common-rarity cards in the deck's mainboard.

Note that the program will automatically filter by a deck's color identity, so there is no need to specify that.

## Default Filtering
Any text typed into the omnibar that does not belong to a Specific Filter, above, will be processed according to the default set in the settings.toml file for that deck or, if that is not specified, then the program as a whole. This is going to be the card's name, unless this value is changed by the user.

# Deck View Interactions

Every character input into the omnibar makes the program recalculate the cards shown, giving you a dynamic window into the deck. There are two commands that change behavior.

## Commands
- `/tag:{TAG}` adds the given tag to the tag list for this deck. You may place this command at the end of a normal filter string. As soon as the Enter key is pressed, the tag will be added and selected in the tag list, control will switch as normal to the card list, and you will be able to assign the tag to cards as normal. You only need to call this command per {TAG} you add to a deck.
- `/stat` switches to the Deck Stat screen, which analyzes and prices the deck, and displays several statistics such as mana curve, type dominance, tag breakdown, mana colors (WIP), and possible issues (WIP). Note that it only considers cards with the `main` tag, as those are cards considered to be in the deck's mainboard.

# Database View Interactions

In Database View, the card list will not be generated until the Enter key is pressed when modifying the omnibar, since otherwise performance would be negatively impacted. If cards are found that match the given filters, focus will shift as normal to the Card List. There is only one currently planned special command for the Database View

## Commands

- `/basics` generates a list of cards common in the given deck's color identity. Note that this command has not been implemented yet; it is coming soon. The list is not dynamically generated, but based off of the common cards for each color identity on EDHRec.