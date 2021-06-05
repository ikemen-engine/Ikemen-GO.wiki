With a debian based system, it can be compiled executing the following commands on a terminal:

Install golang:  
`sudo apt install golang-go`

Install git:  
`sudo apt install git`

Install [GLFW](https://github.com/go-gl/glfw) dependencies:  
`sudo apt install libgl1-mesa-dev xorg-dev`

Install OpenAL dependencies:  
`sudo apt install libopenal1 libopenal-dev`

Download Ikemen GO Plus repository:  
`git clone https://github.com/Windblade-GR01/Ikemen_GO.git`

Move to downloaded folder:  
`cd Ikemen_GO`

Then, move to the build folder:  
`cd build`

Execute get.sh to download Ikemen dependencies (it takes a while):  
`./get.sh`

FINALLY compile:  
If you are on Ubuntu (Or any Debian based OS) launch `build.sh` with `cmpt` as a argument.  
Example:  
`./build.sh cmpt` or `sh build.sh cmpt`

The compiled Ikemen GO binary now should be inside the bin folder.  
And now, Ikemen can be opened double clicking Ikemen_GO, or with the terminal:  
`./Ikemen_GO`

**PS:**  
To to run the engine you need the `external` and `font` folders and a screenpack.  
You can to download the screenpack files at this [repo](https://github.com/Windblade-GR01/Ikemen_GO-Elecbyte-Screenpack),
they need to be extracted at the `bin` directory, next to the executable.