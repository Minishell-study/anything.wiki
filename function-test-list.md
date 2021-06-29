함수 테스트

1. cat | cat | ls | cat
2. cat | grep h | "ls -al"
3. find ./ -type f -print | xargs grep "printf"

- echo with option -n
- cd with only a relative or absolute path
- pwd with no options

- export with no options
- unset with no options
- env with no options or arguments
- exit with no options
- ’ inhibit all interpretation of a sequence of characters.
- " inhibit all interpretation of a sequence of characters except for $.

Redirections: 
- < should redirect input.
- > should redirect output.
- “<<” read input from the current source until a line containing only the de-limiter is seen. it doesn’t need to update history!
- “>>” should redirect output with append mode.
- Pipes | The output of each command in the pipeline is connected via a pipe to the input of the next command.
- Environment variables ($followed by characters) should expand to their values.
- $? should expands to the exit status of the most recently executed foreground pipeline.
- ctrl-C ctrl-D ctrl-\should work like in bash.

When interactive:
- ctrl-C print a new prompt on a newline.
- ctrl-D exit the shell.
- ctrl-\ do nothing.

Anything not asked is not required.For every point, if you have any doubt take bash as a reference!!!!!!!

BONUS
- &&,||with parenthesis for priorities.
- the wilcard * should work for the current working directory.