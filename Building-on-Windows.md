## Part 1: Setting up the compiler (This is only required to do one time)

Step 1: download MSYS2 and follow the steps on the page.  
https://www.msys2.org/

-----------------------------------------------------------------------------------------
Step 2: Write this onto the console to install mingw-w64 (The MSYS2 console)  
for 32-bit:  
`pacman -S mingw-w64-i686-gcc`  
for 64-bit:  
`pacman -S mingw-w64-x86_64-gcc`

Install the one based on your os version (Most computer today are 64-bit)

-----------------------------------------------------------------------------------------
Step 3: Add the `<insert MSYS2 install folder here>/mingw64/bin` to your PATH  
https://www.architectryan.com/2018/03/17/add-to-the-path-on-windows-10/

-----------------------------------------------------------------------------------------
Step 4: Download openAL `openal-soft-1.19.1-bin.zip` is the version that needs too be used.  
https://kcat.strangesoft.net/openal-releases/

From that file, inside include folder, extract AL folder to the  
`<insert MSYS2 install folder here>/mingw64/include` directory.  

Also from that .zip file, inside libs folder, `libOpenAL32.dll.a` file should be extracted to  
`<insert msys64 install folder here>/mingw64/lib` directory.

-----------------------------------------------------------------------------------------
Step 5: Install GO-lang (The newest version should work)  
https://golang.org/

## Part 2: Buildidng the code

Step 1: Download the repo.  
Step 2: Open the Build folder inside the `Ikemen_GO` folder.  
Step 3: Run the GET.cmd file  
Step 4: Run the BUILD.cmd file.

Now you should have a new folder called `bin` inside the `Ikemen_GO` folder you can find the compiled exe there.

PS: If you want to run the engine you can to donwload the mugen font and screenpack files at this [repo](https://github.com/Windblade-GR01/Ikemen_GO-Elecbyte-Screenpack),
they need to be extracted at the `bin` directory.