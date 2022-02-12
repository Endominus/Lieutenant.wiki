There are two ways to create a deck in Lieutenant. You can either generate it from nothing with the `Create a new deck` menu option on the main screen, or you can import a preexisting deck list from the command line. (Yes, importing a deck from the menu is on the roadmap, but it's not a high priority, given that the current solution works).

## Create a new deck

Each deck created will need a title and a commander. The system will guide you through the process. Just enter a string on the top bar for your title and press enter. Focus will switch to the commander entry. As you type, the program will filter lists of potential commanders. You can press the up and down arrow keys to highlight your desired commander. When your desired commander is selected, hit enter again to select it. If the commander has partner, you will be prompted to choose a second commander, same as the first. Note that you can press enter without entering any text for the second commander if you don't want one (although that seems a little strange). If your commander has the "Partner with" keyword, it can only partner with a specific other card, which will be filled out automatically. If you don't want a partner, just leave the second commander entry empty - although that's a bit odd, to be honest.

## Import a deck

To import a deck, you will need a text or CSV file containing all the cards in your deck. A text file is probably better, as it doesn't require you to encapsulate any card names with commas in quotation marks. The CSV option is useful when making backups of your decks in Lieutenant; it preserves the tags you set for the cards, but I wouldn't recommend it when you are initially importing your preexisting decks. Make sure there's only one card name per line. Below is the command to import a deck.

`lieutenant import {DECK NAME} {PATH TO FILE} {COMMANDER} {SECONDARY COMMANDER}`

Note that both the `{COMMANDER}` and `{SECONDARY COMMANDER}` variables are optional. If not given, the program will look at the first card in the file to see if it is a legendary creature or a planeswalker that can be a commander. If so, it will use that card as the commander (and the second card as partner, if they both have that ability), and proceed as normal. Otherwise, the command will fail. The import will also warn you if there is a problem importing a card, such as if its color identity does not match your commander(s).

## Delete a deck

To delete a deck, select the `Load a deck` menu option in the main menu, highlight the deck you want to delete, and hit the `Delete` key. A confirmation screen will pop up; press Enter to confirm your choice.