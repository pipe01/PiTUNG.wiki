# Getting a PiTUNG binary

## Requirements
* [Visual Studio 2017](https://www.visualstudio.com) (older versions may work as well)
* [Git](https://git-scm.com/downloads)
* A copy of The Ultimate Nerd Game (download [here](https://iamsodarncool.itch.io/tung) or [here](https://gamejolt.com/games/tung/304428))

## Getting the code
We are going to use Git to download PiTUNG's code. Open a command prompt and execute the following command:

    git clone https://github.com/pipe01/PiTUNG.git

This will have created a folder called "PiTUNG" wherever you executed this command. 

## Building PiTUNG
Go to the "lib" folder under the previously created "PiTUNG" folder and copy the required files. More info on this can be found in [a text file](https://github.com/pipe01/PiTUNG/blob/master/lib/files-that-must-go-here.txt) under the "lib" folder.

Go to the "PiTUNG" folder and you will find a file named "PiTung Bootstrap.csproj". Open it with Visual Studio and press compile. If all goes well, you will have successfully built PiTUNG!