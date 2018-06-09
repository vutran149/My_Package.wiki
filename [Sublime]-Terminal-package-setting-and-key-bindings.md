//---Setting---
{
	// The command to execute for the terminal, leave blank for the OS default
	// See https://github.com/wbond/sublime_terminal#examples for examples
	"terminal": "C:\\Program Files\\ConEmu\\ConEmu64.exe",

	// A list of default parameters to pass to the terminal, this can be
	// overridden by passing the "parameters" key with a list value to the args
	// dict when calling the "open_terminal" or "open_terminal_project_folder"
	// commands
	"parameters": 
	[
		"-run", 
		"{cmd}"
	],

	// An environment variables changeset. Default environment variables used for the
	// terminal are inherited from sublime. Use this mapping to overwrite/unset. Use
	// null value to indicate that the environment variable should be unset.
	"env": {}
}
//--------------------------------

//---Key Bindings---
[
	//{ "keys": ["ctrl+shift+t"], "command": "open_terminal" },
	//{ "keys": ["ctrl+shift+alt+t"], "command": "open_terminal_project_folder" }
]