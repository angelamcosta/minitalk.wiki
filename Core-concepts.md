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
		sleep(1);
	return (0);
}
```

First, we create a instance of the `sigaction` struct called _sigact_. Then, we point the _sa_handler_ variable of our struct to our handler function named _sig_handle_ (the _sa_handler_ will be the custom function that we will execute to handle our signals). Finally, we set the _sa_flags_ variable to _SA_RESTART_, ie, restart functions if interrupted by handler and we call the _sigaction_ function to our signals _SIGUSR1_ && _SIGUSR2_.