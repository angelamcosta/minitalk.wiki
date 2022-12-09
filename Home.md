# :desktop_computer: Welcome to the minitalk wiki!

## :card_file_box: Introduction

The purpose of this project is to code a small data exchange program using UNIX signals. It is an introductory project for the bigger UNIX projects that will appear later on in the cursus. The aim of this wiki is to explain a few core concepts of the project.

The project subject states that we have to create two executables, a server and a client, and those two processes must communicate by passing a string through the client to the server. This communication must be done using signals (we can only use the SIGUSR1 and SIGUSR2 signals) and the server process PID.