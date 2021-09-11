## Part 1: Setting up the compiler (This is only required to do one time)

Step 1: download the Release version of MinGW-w64 and extract it.  
http://winlibs.com/

-----------------------------------------------------------------------------------------
Step 2: Add the `/mingw64/bin` folder to your PATH  
https://www.architectryan.com/2018/03/17/add-to-the-path-on-windows-10/

On 32 bit OS the folder is called `/mingw32/bin`

-----------------------------------------------------------------------------------------
Step 3: Download openAL  
https://openal-soft.org/openal-binaries/  
`openal-soft-1.21.1-bin.zip` is the version that needs too be used.

**On 64-bit OS:**

From that file, inside include folder, extract `AL` folder to the  
`mingw64\x86_64-w64-mingw32\include` directory.

Also from that .zip file, inside libs folder, `libOpenAL32.dll.a` file should be extracted to  
`mingw64\x86_64-w64-mingw32\lib` directory.

**On 32-bit OS:**

From that file, inside include folder, extract `AL` folder to the  
`mingw32\i686-w64-mingw32\include` directory.

Also from that .zip file, inside libs folder, `libOpenAL32.dll.a` file should be extracted to  
`mingw32\i686-w64-mingw32\include` directory.

-----------------------------------------------------------------------------------------
Step 4: Install Git:  
https://git-scm.com/

-----------------------------------------------------------------------------------------
Step 5: Install GO-lang (The newest version should work)  
https://golang.org/

-----------------------------------------------------------------------------------------
## Part 2: Building the code

Step 1: Download the repo.  
Step 2: Open the Build folder inside the `Ikemen_GO` folder.  
Step 3: Run the `get.cmd` file.  
Step 4: Once `get.cmd` finishes run the `build.cmd` file.

Now you should have a new folder called `bin` inside the `Ikemen_GO` folder you can find the compiled exe there.

**Warning:**  
The OpenAL dlls are required to run the .exe file.  
Place these besides the .exe file.  
[\[32-bit DLL\]](https://github.com/ikemen-engine/go-openal/raw/master/openal/lib/SoftOpenAL32.dll)
[\[64-bit DLL\]](https://github.com/ikemen-engine/go-openal/raw/master/openal/lib/SoftOpenAL64.dll)  

**PS:**  
To to run the engine you need the `external` and `font` folders and a screenpack.  
You can to download the screenpack files at this [repo](https://github.com/Windblade-GR01/Ikemen_GO-Elecbyte-Screenpack),
they need to be extracted at the `bin` directory, next to the created exe.