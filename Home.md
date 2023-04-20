# :desktop_computer: Welcome to the minitalk wiki!

<div align=center>

  ![badge](https://raw.githubusercontent.com/angelamcosta/angelamcosta/main/42_badges/minitalke.png)
  
  [![forthebadge](https://forthebadge.com/images/badges/made-with-c.svg)](https://forthebadge.com) [![forthebadge](https://forthebadge.com/images/badges/built-by-codebabes.svg)](https://forthebadge.com) [![anlima's 42 minitalk Score](https://badge42.vercel.app/api/v2/cl9oe5ogt00110fm6h34z9iu9/project/2986314)](https://github.com/JaeSeoKim/badge42)
  
</div> 

<div align=center>

  <img alt="GitHub Language Count" src="https://img.shields.io/github/languages/count/angelamcosta/minitalk" /> <img alt="GitHub Top Language" src="https://img.shields.io/github/languages/top/angelamcosta/minitalk" /> <img alt="GitHub Contributors" src="https://img.shields.io/github/contributors/angelamcosta/minitalk" /> <img alt="GitHub Last Commit" src="https://img.shields.io/github/last-commit/angelamcosta/minitalk" /> <img alt="Github License" src="https://img.shields.io/github/license/angelamcosta/minitalk" /> <a href="https://wakatime.com/badge/user/0c29d5b3-c30b-4e1a-ad07-2da3bd4f7e05/project/1a40875b-ebac-448a-bb65-c1350315dcea"><img src="https://wakatime.com/badge/user/0c29d5b3-c30b-4e1a-ad07-2da3bd4f7e05/project/1a40875b-ebac-448a-bb65-c1350315dcea.svg" alt="wakatime"></a>

</div>

## :card_file_box: Introduction

The purpose of this project is to code a small data exchange program using UNIX signals. It is an introductory project for the bigger UNIX projects that will appear later on in the cursus. The aim of this wiki is to explain a few core concepts of the project.

The project subject states that we have to create two executables, a server and a client, and those two processes must communicate by passing a string through the client to the server. This communication must be done using signals (we can only use the SIGUSR1 and SIGUSR2 signals) and the server process PID.

## Project instructions

### General

* Name your executable files client and server.
* You have to turn in a Makefile which will compile your source files. It must not relink.
* You must create a communication program in the form of a client and a server.
* You can have one global variable per program (one for the client and one for the server), but you will have to justify their use.

We will then create two c files, server.c and client.c, a header file and our Makefile. Since the subject states that ours executables must be named     `client` and `server`, in our `make all` rule, we will compile our files using `cc -o <name of executable> <name of c file>`:

- `cc -o client client.c` will compile the client file and create an executable named `client`.
- `cc -o server server.c` will compile the server file and create an executable named `server`.

### The server

* The server must be started first. After its launch, it has to print its PID.
* The server has to display the string pretty quickly. Quickly means that if you think it takes too long, then it is probably too long.
* Your server should be able to receive strings from several clients in a row without needing to restart.
* The communication between your client and your server has to be done only using UNIX signals.
* You can only use these two signals: SIGUSR1 and SIGUSR2.

:bangbang: _**NOTE:**_ 1 second for displaying 100 characters is way too much!

### The client

* The client takes two parameters:
    * The server PID.
    * The string to send.
* The client must send the string passed as a parameter to the server. Once the string has been received, the server must print it.