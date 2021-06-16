Default command

Command name: edit  
Command format: edit [file]  
Command purpose: Command allows a user to edit the specified file. If the file does not exist it will create the file. If file name ends in '.exe' then file will be executable, and the `data` member of the File object will be of type `ArrayList<ProcessedText>`, otherwise it will be of type `ArrayList<String>` but it is recommended to have the extension '.txt' if you're storing text.

Using the Editor:

As I am constrained by the functionality of the command line it is difficult to make a usable text editor, and while the solution I came up with is not perfect it will work while Haxit is in its beta. All input except for certain keywords are stored to the file, and the keywords which will not be saved are as follows:

* \exit\\: This keyword will exit the editor
* \remove line\\: This keyword will prompt you for a line to remove, and then remove it. There will not be a visual update and the lines start at one.
* \replace line\\: This keyword will prompt you for a line to replace, then any input is will replace the specified line. There will no be a visual update and the lines start at one.
* \update\\: This keyword will clear the screen and print the current state of the file being edited.