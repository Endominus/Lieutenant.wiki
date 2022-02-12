# What is Lieutenant and Why Should I Use It?

It's a terminal-based deck builder, organizer, and analyzer for Magic: the Gathering Commander. Use it if you would like to be in control of your deck information, rather than having to go through a website like tappedout.net. Use it if the current solutions in the space don't really fit your needs; you need to be able to tag cards to remember their role in the deck, and keep lists of hundreds of cards to "think about" including. Or use it if you really like terminal applications.

# Installation Instructions

Go to the [releases page](https://github.com/Endominus/Lieutenant/releases/latest) and download the zip file that corresponds to your operating system. Unzip it and run the lieutenant executable in your terminal emulator of choice. Enjoy! You can update it by running `lieutenant[.exe] update`, which will also add any newly released cards to the database. This doesn't quite work from Powershell at the moment due to an upstream bug in the update code, but you can work around that by updating the Windows executable from WSL, which does work for some reason.

Please note that there are three files there. The executable needs both the settings.toml file and the database file to function, and will only look for them in the directory it's already in. If you want easier access to the program, maybe add the location it's in to your PATH if you want or make an alias for it; if you're installing a terminal-based deck manager off of GitHub, I can assume that you're comfortable doing that. Personally, I stuck the whole directory in a NextCloud directory so that I can view and edit my decks from multiple devices. Just make sure to exit the program on one before opening it on another, since Lieutenant overwrites the settings file every time it closes.

# Why Did You Make This?

It was medical, honest. I was suffering from a crippling lack of having developed any Rust applications. It's a disease that's ravaging the software development community.

In all seriousness, I wanted to use it. Other sites didn't really fit my needs. I wanted to iterate on my decks more quickly without having to keep separate lists of cards I wanted to use in a spreadsheet, with their possible roles in the deck; I tend to be a pack-rat when it comes to my deckbuilding, adding every card that could be relevant and filtering things down later. If you have a similar deckbuilding style, this software could be useful to you. If not, then we have no choice but to declare total war upon one another and vie for the other's utter destruction. I look forward to pillaging your cities and salting your fields. 