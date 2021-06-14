## Using in Game

The filesystem is, as of now, very simplistic in game. There's currently no way to create or delete files or folder but that's coming soon. As of now, the only commands are [ls](https://github.com/MorticiaGrey/Haxit/wiki/ls) and [cd](https://github.com/MorticiaGrey/Haxit/wiki/cd). ls lists the files and folders in the current directory, and cd changes the directory to the specified one.

## Using the API

The filesystem object is automatically instanced in every computer object. It can be optionally instanced with the default folders bin and Home. Through the filesystem you can delete or copy a file given the path(s) of them, with a folder object you can get the children of the folder as well as the parent and search through it's children and through a file you can access the data in the file, change the data in the file, or access it's parent folder.