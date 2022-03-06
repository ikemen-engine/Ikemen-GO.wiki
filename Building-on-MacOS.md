## Setup the development environment. (execute only once)
For mac, the easier way is using homebrew. Install homebrew [following these instructions](https://brew.sh)  
Next, open a terminal and use homebrew to install the dependencies.
```
brew install caskroom/cask/brew-cask
brew install git go
brew install openal-soft
```

The following packages are not required but they makes it a lot easier to code.  
`brew cask install goland visual-studio-code`

Get the code:  
`git clone https://github.com/Windblade-GR01/Ikemen-GO.git`

## Compiling
Open a terminal, move to downloaded folder:  
`cd Ikemen-GO`

Then run the makefile:  
`make Ikemen_GO_MacOS`

The compiled Ikemen GO binary now should be inside the `bin` folder.
And now, Ikemen can be opened double clicking `Ikemen_GO.command`, or with the terminal:
`./bin/Ikemen_GO_MacOS`

**PS:**  
To run the engine you need the `data`, `external`, and `font` folders and a motif.  
You can to download the motif files at this [repo](https://github.com/Windblade-GR01/Ikemen_GO-Elecbyte-Screenpack),
they need to be extracted at the `bin` directory, next to the created executable.