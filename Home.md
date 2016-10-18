Welcome to the guisan wiki!

Guisan is an updated version of Guichan for SDL2.

# Installation

Once you have cloned the repository, build the library and its examples by typing

    scons

Note: this will not build the demo.
To install, type

    sudo scons install

which will install the library, its header files and the pkg-config file at the appropriate places. 
The authors of Guichan have made an amazing work in documenting their code, but to generate a more user-friendly documentation in HTML, type

    doxygen Doxyfile

# Adding guisan to your project

As is the case with most libraries, make sure you link your program with the `-lguisan` option. Because guisan requires SDL2, SDL2\_image and SDL2\_ttf, guisan needs to appear before them in the compilation command. It may also be necessary to indicate the correct directory where the headers are installed. 

If your project uses autotools, you can check for the presence of guisan on the system by inserting the following code snippet in your `configure.ac` file: 


# Using guisan

Note: this part builds upon the knowledge gained from reading the examples provided. 