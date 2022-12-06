## Project objectives

The aim of the project is to send a signal from one process to another, that signal being a string. The minitalk project focus on teaching us about a few core concepts of the UNIX signals and how to handle them properly. It also makes us look at our makefile and at out compiling process in a different light (if you, like me, have only made the Libft, Printf, Get Next Line and Born2BeRoot projects).

### The `sigaction` struct

The server has the following main function:

```c
int	main(void)
{
	struct sigaction	sigact;

	sigact.sa_handler = &sig_handle;
	sigact.sa_flags = SA_RESTART;
	sigaction(SIGINT, &sigact, 0);
	write(1, "The server is up and running. It's PID is: ", 43);
	ft_putnbr(getpid());
	write(1, "\n", 1);
	while (1)
		sleep(1);
	return (0);
}
```

First, we create a instance of the `sigaction` struct called _sigact_. Then, we point the _sa_handler_ variable of our struct to our handler function named _sig_handle_ (the _sa_handler_ will be the custom function that we will execute to handle our signals). Finally, we set the _sa_flags_ variable to _SA_RESTART_, ie, restart functions if interrupted by handler.