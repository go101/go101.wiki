I admit if the developer of a Go program checked every line of outside dependency packages,
the threat doesn't exist. But it is hard to make such guarantee if the program depends on
tons of third-party modules.

Now, many package-level exported variables in standard packages are just variables.
The variables can be modify by any third-party packages.
This might be exploited by some elaborately designed malicious packages.
Some malicious code is easy to be detected, bu such ones are hard to.
Might vet or linters be helpful here to detect such threats?
For example, by detecting exported package-level variables will be potentially modified.