**NOTE:**
Given the time, execute the command 'vimtutor' on the Ubuntu terminal. This page is only meant as a slightly descriptive cheat sheet.  

There's not much of a point in learning to customize a piece of software that we can barely even navigate. And the rumoured Vim learning curve speaks for itself. Nevertheless, the seemingly strange conventions that Vim follows are little more than a slight roadbump on the way to using one of the most versatile text editors ever.

There's two rules of thumb to keep in mind while traversing Vim's 'handbook', so to speak.

_1) Vim is designed for text editing:_

Most text editors designed for coding are designed with typing code in mind. Vim is designed for editing text. That is why, for instance, that the Normal mode (to be explained below) is the default mode in Vim, and the Insert mode (to be explained below) requires an additional key press on starting.

_2) Vim is designed for the keyboard:_

Making even the save and open options keystroke only seems like a radical choice, but it is more a relic of an era where the mouse was non existent. And it is a rather powerful relic at that. Moving your hand away from the keyboard and to the mouse is an inexcusable waste of time to the experienced typist. The ability to do everything on the keyboard, once you are used to it, will improve your speed manyfold. This principle is also reflected in the choice of making the h,j,k,l keys movement keys (will be elaborated further below), instead of just leaving that job to the arrow keys.

**The modes of Vim**

On opening Vim, the first thing to note is that characters you type will most likely not be visible on the screen. This is because Vim starts off in the Normal mode, where commands can be executed, but text cannot be entered. To begin typing anything, press the 'i' key. This changes the mode to Insert mode, where all typing is done. Except for a select few key combinations, almost everything entered in the Insert mode will be added to the current 'file'.

At this point, we should probably save anything that we've typed so far. To do so, we need to enter Normal mode once again. This is done by pressing the 'Esc' key. Once in this mode, type ':w ' followed by the filename to save to, and press 'Enter'. After saving with a certain filename once, saving again only requires typing ':w' in Normal mode.

What about opening a file? In Normal mode, typing ':e ' followed by a file name opens that file for editing in Vim. Alternatively Vim can be opened with the file name as a command line argument. Alternatively, ':o ' followed by a file name can also be used to open a file for editing. This of course, is done again in Normal mode. ':o ' and ':e ' have subtle differences however. For instance, type ':set wildmenu' in Normal mode. Then type ':e ' and then press the 'Tab' key. A list of directories and files in the current directory should show up. This however won't work with the ':o ' command.

What's that? You pressed 'Tab' after typing only ':e' before pressing the space bar? And a list of commands starting with 'e' showed up? .... You didn't do that? Well try it out.

It didn't work? It only expanded to ':earlier'? Try typing ':set wildmenu' and do it again. 

The fact of the matter is that the ':e ' stands for ':edit '. Infact, any prefix of the string ':edit' can be used to execute this command. Similarly, ':w ' stands for ':write ' and ':o ' stands for ':open '.

Finally, to close Vim, type ':q' and press 'Enter'. The 'q' here stands for 'quit'. Note that Vim is rather picky and won't let you quit if you haven't saved your work. To bypass this restriction, type ':q!' and then press enter. To save and quit, type ':wq' and then press 'Enter'. 