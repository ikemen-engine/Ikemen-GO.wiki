On Linux it can be compiled executing the following commands on a terminal:

Install golang, git, [GLFW](https://github.com/go-gl/glfw) dependencies, and OpenAL:  
`sudo apt install golang-go git libgl1-mesa-dev xorg-dev libopenal1 libopenal-dev`

Download Ikemen GO repository:  
`git clone https://github.com/Windblade-GR01/Ikemen-GO.git`

Move to downloaded folder:  
`cd Ikemen-GO`

Compile for any non-Debian-based Linux:  
`make Ikemen_GO_Linux`

Compile on Ubuntu (Or any Debian-based OS):  
`make linux tags=cmpt`

**PS:**  
To to run the engine you need the `external` and `font` folders and a motif.  
You can to download the motif files at this [repo](https://github.com/Windblade-GR01/Ikemen_GO-Elecbyte-Screenpack),
they need to be extracted at the `bin` directory, next to the executable.

`*`**Compatibility Workaround:**  
To ensure compatibility with your system, append `MESA_GL_VERSION_OVVERIDE=3.0` before your binary, like this: `MESA_GL_VERSION_OVERRIDE=2.1 ./Ikemen_GO` this should fallback to software rendering if necessary.