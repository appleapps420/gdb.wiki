
more information than usual when you press TAB or M-? to request word completion:

(gdb) p ’func< M-?
func<int>() func<float>()
(gdb) p ’func<

you want to set a breakpoint on a function:

(gdb) b func< M-?
func<int>() func<float>()
(gdb) b func<

info This command (abbreviated i) is for describing the state of your program. For
example, you can show the arguments passed to a function with info args,
list the registers currently in use with info registers, or list the breakpoints
you have set with info breakpoints. You can get a complete list of the info
sub-commands with help info.

for example, when debugging the shell itself or diagnosing startup
failures such as:
(gdb) run
Starting program: ./a.out
During startup program terminated with signal SIGSEGV, Segmentation fault.
which indicates the shell or the wrapper specified with ‘exec-wrapper’ crashed,
not your program. Most often, this is caused by something odd in your shell’s
non-interactive mode initialization file—such as ‘.cshrc’ for C-shell, $‘.zshenv’
for the Z shell, or the file specified in the ‘BASH_ENV’ environment variable for
BASH.

set auto-connect-native-target
set auto-connect-native-target on
set auto-connect-native-target off
show auto-connect-native-target
By default, if not connected to any target yet (e.g., with target remote), the
run command starts your program as a native process under gdb, on your
local machine. If you’re sure you don’t want to debug programs on your local
machine, you can tell gdb to not connect to the native target automatically
with the set auto-connect-native-target off command.
If on, which is the default, and if gdb is not connected to a target already, the
run command automaticaly connects to the native target, if one is available.
If off, and if gdb is not connected to a target already, the run command fails
with an error:
(gdb) run
Don’t know how to run. Try "help target".

Prelinking shared libraries provides a startup performance advantage but it
makes addresses in these libraries predictable for privileged processes by having
just unprivileged access at the target system. Reading the shared library binary
gives enough information for assembling the malicious code misusing it. Still
even a prelinked shared library can get loaded at a new random address just
requiring the regular relocation process during the startup. Shared libraries not
already prelinked are always loaded at a randomly chosen address.
Position independent executables (PIE) contain position independent code similar
to the shared libraries and therefore such executables get loaded at a randomly
chosen address upon startup. PIE executables always load even already
prelinked shared libraries at a random address. You can build such executable
using gcc -fPIE -pie.



