# REPL

Standard node_repl-server, for now...

It makes sense to munge operational logic using REPL commands on files using built-in REPL commands:

`.save file.name`
	Saves all of the commands you've entered in the REPL.

`.load file.name`
	Loads a file and executes it's contents.

---

`.clear`
	This clears the *entire* context - including what you loaded via `index.js`.  Better not to use this for our purposes.

***

Simple, one-line expressions can be entered via the REPL command-line.  If you build up a good sequence you can save them to a local file.

After a point it's easier to edit code via a text editor and the load it back into the REPL.

When you have a module reasonably "done" it's probably best to `require` it in your code and rely on the hot-load to bring it into context.

Note:
- loading a file via the REPL does not reload the context within `index.js` - it simply 'runs' what was in the loaded file
- saving the context to a file will trigger `nodemon` to restart the process (structure you context accordingly)
