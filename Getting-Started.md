##Prerequisites

Before doing anything, you need to grab the Visual Studio 2015 update 1 compiler or better. No other library is required.

##Setup

To build the library itself, opening the PeParser.sln solution file and building as usual should do the trick. But you more likely want to configure a project to be able to work on the library directly. In this case, you have multiple solutions :
- the easy way involves using the template contained in the "template" folder. This way, you will directly have a correctly set project with any binding required, and a little example code. However, if you like doing things yourself you can take the hard way.
- the hard way involves doing all the configuration yourself. Useful if you want more controle over your what happen during the build. If you're not accustomed to linking libraries and doing configuration, I invite you to check [our configuration guide](#).

##Your first application

Right after this, you should have a fully functional workspace. It's time to do something with the code, so let extract some data !
First of all, open your previously created project inside visual studio, either by double clicking on the solution file, or by opening it from the visual studio context menu. From here, you should have a file called after the name of your project in your "src" directory. Open it. If you did the easy way, you should already have a little code already typed in. Delete it, and write :

``` C++

#include <PeHeaderParser.h>

int main()
{
    PEHeaderParser myParser(#); // Replace the # with a string containing the path to your file.
    system("pause"); // Dirty hack make the window not closing right after the program.
    return 0;
}

```

Fine, now build it and run it. If your file name is correct, the program should do nothing. The other way, it should generate an exception. Let not make this exception go unhandled :

``` C++

```