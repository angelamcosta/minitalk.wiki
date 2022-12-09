# Project instructions

## General

* Name your executable files client and server.
* You have to turn in a Makefile which will compile your source files. It must not relink.
* You must create a communication program in the form of a client and a server.
* You can have one global variable per program (one for the client and one for the server), but you will have to justify their use.

We will then create two c files, server.c and client.c, a header file and our Makefile. Since the subject states that ours executables must be named     `client` and `server`, in our `make all` rule, we will compile our files using `cc -o <name of executable> <name of c file>`:

- `cc -o client client.c` will compile the client file and create an executable named `client`.
- `cc -o server server.c` will compile the server file and create an executable named `server`.

## The server

* The server must be started first. After its launch, it has to print its PID.
* The server has to display the string pretty quickly. Quickly means that if you think it takes too long, then it is probably too long.
* Your server should be able to receive strings from several clients in a row without needing to restart.
* The communication between your client and your server has to be done only using UNIX signals.
* You can only use these two signals: SIGUSR1 and SIGUSR2.

:bangbang: _**NOTE:**_ 1 second for displaying 100 characters is way too much!

### The `sigaction` struct

The server has the following main function:

```c
int	main(void)
{
	struct sigaction	sigact;

	sigact.sa_handler = &sig_handle;
	sigact.sa_flags = SA_RESTART;
	sigaction(SIGUSR1, &sigact, 0);
	sigaction(SIGUSR2, &sigact, 0);
	write(1, "The server is up and running. It's PID is: ", 43);
	ft_putnbr(getpid());
	write(1, "\n", 1);
	while (1)
		pause();
	return (0);
}
```

Keeping in mind the instructions and limitations stated in the project subject, we start our server code by creating an instance of the `sigaction` struct called `sigact`. Then, we point the `sa_handler` variable of our struct to our handler function named `sig_handle` (the `sa_handler` will be the custom function that we will execute to handle our signals). Finally, we set the `sa_flags` variable to `SA_RESTART`, ie, restart functions if interrupted by handler and we call the `sigaction` function to our signals `SIGUSR1` && `SIGUSR2` (the only signals we are allowed to use).

### 