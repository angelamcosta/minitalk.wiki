## Catching signals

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

## Solving using array

Initially i've solved the challenge proposed by the subject using arrays. But, in my final version, i've decided to learn and use bitwise operators to solve the problem. I however have decided to leave both versions in the wiki. The following version uses arrays and a global variable. 

### Sending signals 

```c
void	ft_send_signal(int pid, char c)
{
	unsigned int	nb[8];
	int				n;
	int				i;

	n = c;
	i = 8;
	while (n > 0 && i > 0)
	{
		nb[--i] = n % 2;
		n /= 2;
	}
	while (i > 0)
		nb[--i] = 0;
	while (i < 8)
	{
		if (nb[i] == 0)
			kill(pid, SIGUSR1);
		else if (nb[i] == 1)
			kill(pid, SIGUSR2);
		usleep(50);
		i++;
	}
}
```

In our client, we will reiceve as arguments the server PID and the string to be sent to the server. Since the subject states that we can only use two signals, the `SIGUSR1` and the `SIGUSR2` signals, the solution chosen is to iterate the string, catching every char and sending them to the server as binary. To do so, we convert them to binary and after we send zeros and ones to the server by signaling `SIGUSR1` or `SIGUSR2`.

### Handling signals

```c
static unsigned int	g_i;

void	sig_handle(int signal)
{
	unsigned int	nb[8];
	unsigned int	n;
	int				i;

	if (signal == SIGUSR1)
		nb[g_i] = 0;
	else if (signal == SIGUSR2)
		nb[g_i] = 1;
	if (g_i == 7)
	{
		n = 0;
		i = 0;
		while (i < 8)
			n = n * 2 + (nb[i++]);
		write(1, &n, 1);
		g_i = 0;
	}
	else
		g_i++;
}
```

We then receive the binaries and convert them back to chars. After they are properly converted, we use write to show them on the server terminal.

## Solving using bitwise operators

### Sending signals 

```c
void	ft_send_signal(int pid, char c)
{
	int	arr[8];
	int	n;
	int	i;

	n = c;
	i = 7;
	while (i >= 0)
	{
		if (n == 0 || (n & 1) == 0)
			arr[i] = 0;
		else if ((n & 1) == 1)
			arr[i] = 1;
		if (n > 0)
			n >>= 1;
		i--;
	}
	while (++i < 8)
	{
		if (arr[i] == 0)
			kill(pid, SIGUSR1);
		else
			kill(pid, SIGUSR2);
		usleep(50);
	}
}
```

In our client, we will reiceve as arguments the server PID and the string to be sent to the server. Since the subject states that we can only use two signals, the `SIGUSR1` and the `SIGUSR2` signals, the solution chosen is to iterate the string, catching every char and sending them to the server as binary. To do so, we initally create a array of size 8. Then we take the int value of our char c and start filling our array backwards. We do it this way because otherwise our binary would be backwards. To then fill the array, we use the n & 1 operation (where n is our int) which will give us the value zero or one. Next, we set the value of n equal to the result of the left shift operation of 1 (n >>= 1).

To explain a little how the process works, let's take the value of `a` for example. The char a has a value of 97. So, we have 97 & 1 = 1. Our array now is [1] and n = 97 >> 1, so n = 48. We repeat the process until we reach 0, so we have:

|    | n >> 1 | n & 1 |
|----|--------|-------|
| 97 | 48     | 1     |
| 48 | 24     | 0     |
| 24 | 12     | 0     |
| 12 | 6      | 0     |
| 6  | 3      | 0     |
| 3  | 1      | 1     |
| 1  | 0      | 1     |
| 0  | 0      | 0     |

But remember that we are filling our array backwards, so at the end we have an array equal to [0,1,1,0,0,0,0,1]. That is the value of 97 in binary, 1100001. After filling our array, we proceed to send the signals accordingly.

### Handling signals

```c
void	sig_handle(int signal)
{
	static int	i;
	static int	n;
	int			nb;

	if (signal == SIGUSR1)
		nb = 0;
	else
		nb = 1;
	n = (n << 1) + nb;
	i++;
	if (i == 8)
	{
		write(1, &n, 1);
		i = 0;
		n = 0;
	}
}
```

Then, we take the signals and convert them back to integer as follows:

| i  | nb | (n << 1) + nb |
|----|----|---------------|
| 0  | 1  | 0 + 1         |
| 1  | 1  | 2 + 1         |
| 3  | 0  | 6 + 0         |
| 6  | 0  | 12 + 0        |
| 12 | 0  | 24 + 0        |
| 24 | 0  | 48 + 0        |
| 48 | 1  | 96 + 1        |
| 97 | 0  | -             |

When finally i = 8, we have our char and then we print it using write and zero our variables ```i``` and ```n```. We do this until we print all the characters in the sentence. 

We can use the website [BitwiseCmd](https://bitwisecmd.com/) to better visualize the operations we are doing. The bibliography on this wiki also contains some reading material that can help you understand the concepts of bitwise operations.