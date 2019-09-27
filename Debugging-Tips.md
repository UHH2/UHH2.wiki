- [0: Take a break](#0--take-a-break)
- [1: Basic checks](#1--basic-checks)
- [2: Quick fixes](#2--quick-fixes)
- [C++ debugging](#c---debugging)
  * [During compilation](#during-compilation)
  * [During running](#during-running)
- [XML debugging](#xml-debugging)
- [Python debugging](#python-debugging)
- [Shell/bash script debugging](#shell-bash-script-debugging)
- [Asking for help](#asking-for-help)
  * [Bad Ways](#bad-ways)
  * [Good Ways](#good-ways)

Here are some steps to check when trying to diagnose why your code isn't working. This is assuming you are operating within CMSSW, working with CMSSW or UHH2/SFrame code.

## 0: Take a break

You've stared at a screen for hour(s). Get up, go to the loo, have a drink. Have a nap, or go to bed (sleep is a miracle worker). Or talk to another human.

## 1: Basic checks

- Have you activated the correct CMSSW area? Check `echo $CMSSW_BASE`. Remember you need to `cmsenv`.

- Have you activated SFrame? Remember to `source setup.sh` (it will tell you if you've already done it)

- If using UHH2/SFrame, have when was the last time you did `git pull`? Is there a new bugfix that may solve your issue? Check https://github.com/UHH2/UHH2/pulls?utf8=✓&q=is%3Apr

## 2: Quick fixes

- Log out & back in again. Remember to setup your environment again when you log back in.

- Run `make` or `scram b` again. To make this more effective, do `make clean; scram b clean` first.

- Note any errors when running `scram b` - scram may keep printing output, when there are errors earlier up in the output 

If those don't work, there are more language-/task-specific tips below:

## C++ debugging

First step: make sure you recompile as per the "Quick fixes" above. 

Also: **read the error / stack trace thoroughly**. This should give you an idea of what has gone wrong and where.

If you still have errors:

### During compilation

- 

### During running

- You should get a "stack trace" of the lines of code called. This is extremely valuable, and you should check it carefully. Typically, the first line after `<signal handler called>` is the best place to start.

- If reading from a file, does that file actually exist? Make sure you `ls` it

- If `get`ting an object from within a ROOT file, does an object with that name actually exist in that file? Use `TBrowser` or `Print()` to check.

## XML debugging

- The XML parser is very strict: there are many things it dislikes, e.g. nested comments

- The XML file needs the file `JobConfig.dtd`, which defines the valid XML. Does this file exist, in the right place? (the same directory as the XML file).

- The XML file **must** conform to a specification that is defined by `JobConfig.dtd`. If it complains about invalid names, it means you have probably mis-typed something.

## Python debugging

- Error in libraries/lib files are often due to mixing up different installations of Python & associated packages:

    + Check `echo $PYTHONPATH` - this lists the locations where python looks for packages. Does it agree with your current `SCRAM_ARCH`?
    + If there is something weird in your `PYTHONPATH`, you may have added something in `~/.bashrc` or `~/.bash_profile` - check it
    + If you have to edit `PYTHONPATH`, either put it in your `~/.bashrc`, or better yet have a script that sets up your CMMSW/SFrame/UHH2 area, and include that in it.
    + If editing `PYTHONPATH`, make sure you include the existing version: `export PYTHONPATH=/a/b/c:$PYTHONPATH`
    + Did you install a package with `pip install`? This can be problematic, since it "compiles" it against the version of python (and its libraries) at the time you did `pip install`. So if you then change python (e.g. different CMSSW area), it will complain about libraries missing

- Check your indentation: python doesn't use braces (`{}`) so whitespace is important!

- Make sure you are not mixing tabs and spaces: some editors by default insert tab characters, whilst some like spaces. It doesn't matter which you use, so long as it is the same for the whole file. To check this, run your code with `python -tt MYSCRIPT.py`

### CMSSW config debugging

- Remember that modules must be added to a `Task` object (via `task.add(process.XXX)`), and that task must be associated with the `process` object

- You can dump the entire config to one big python file, that resolves all the imports, etc:

```
with open('myconfig.py', 'w') as f:
    f.write(process.dumpPython())
```

- You can also open the config in (i)python interactively, and explore/manipulate objects:

```
ipython -i XXX.py
```

then once it has loaded, e.g. `process.source`, `help(process.p)`, etc

(ipython is like the python shell but better: colours, can scroll through past commands and edit them, can recall previous outputs, can time things, can get help... https://ipython.readthedocs.io/en/stable/interactive/python-ipython-diff.html)

## Shell/bash script debugging

- Add `set -e` to make sure it does not ignore failing commands

- Add `set -o pipefail` to ensure that bash considers all exit codes in piped commands, not just the rightmost (e.g. `foo | bar | echo "a"`)

- Add `set -u` to ensure that undefined variables are not used (which default to "")

- Use `set -x` to print each command before executing it. This also expands variables, e.g. `$HOME`.

- To turn any of these off, use `set +` instead of `set -`. You can therefore add them at the top, or just around a buggy few lines of code.

- Links:
    + https://vaneyckt.io/posts/safer_bash_scripts_with_set_euxo_pipefail/
    + https://robertmuth.blogspot.com/2012/08/better-bash-scripting-in-15-minutes.html

## Asking for help

Don't spend too long debugging by yourself; a colleague will probably have seen the same error before. Whilst learning to solve it yourself is admirable, after a while it's just wasted time. Better to use your time to do actual physics!

When asking for help, there are Good Ways and Bad Ways of doing so:

### Bad Ways

- "This doesn't work."

- "My jobs failed."

- "It crashed."

### Good Ways

- Provide **context**:
    + What were you trying to do/run?
    + What should it have done?
    + What did it do instead?
    + Did you try the basic/quick fixes at the top of this page?
    + Did it give an error message? If you ran interactively, it should be printed to screen. If you ran a batch job, it may be in the STDOUT file (e.g. `xxx.o123`) or the STDERR file (e.g. `xxx.e123`) - check both! In `sframe_batch`, these are put in `<workdir>/Stream_XXX`, where `<workdir>` is the name you specified with the `Workdir` argument in your XML file.
    + What steps have you already tried to debug the problem?
    + Have other colleagues seen the same thing?
    + Has this happened before? Is it reproducible, or random?

- Link to the code:
    + on `/nfs` (which is viewable & copyable by all)
    + or on github
    + or your `public` directory on `/afs`

- Show the **complete** error message / stack trace - not just the last line