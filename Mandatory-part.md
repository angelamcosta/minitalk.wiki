# Project instructions

## General

* Name your executable files client and server.
* You have to turn in a Makefile which will compile your source files. It must not relink.
* You must create a communication program in the form of a client and a server.
* You can have one global variable per program (one for the client and one for the server), but you will have to justify their use.

For that, we will create the server.c and the client.c files. 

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

First, we create a instance of the `sigaction` struct called `sigact`. Then, we point the `sa_handler` variable of our struct to our handler function named `sig_handle` (the `sa_handler` will be the custom function that we will execute to handle our signals). Finally, we set the `sa_flags` variable to `SA_RESTART`, ie, restart functions if interrupted by handler and we call the `sigaction` function to our signals `SIGUSR1` && `SIGUSR2`.

### 