# How to Log into a Linux Server Using SSH

## Overview

SSH stands for **Secure Shell**. SSH is _SSL (Secure Socket Layer)_ encrypted protocol used to access a remote linux server and run shell commands. There are two ways of SSH access, namely; 
    1. Password access 
    2. SSH keys access

You can access linux remote server from any machine with any operating system including Windows, MacOS or Linux (Ubuntu, Centos, e.t.c). In this article, you’ll learn how to access remote linux server using ssh password access from Windows machine.

## Requirements

Before you start, you must have the SSH login details for the remote linux server 
* IP Address/Domain Name 
* Username
* Password

## Download Putty

Putty is an open source ssh client based on Windows and Unix. This tool will help you log into linux remote server via ssh. [Download](the.earth.li/~sgtatham/putty/latest/x86/putty.exe) the putty tool from its [official website](http://www.putty.org/).

Go to the folder with the downloaded putty and double click on `putty.exe` file to launch the application.

![Putty Application](http://tecflax.co.ke/img1.png)

Enter the ip address or domain name of the remote linux server in the _Host Name (or IP Address)_ field, then click on the _Open_ button to initiate the SSH session.

If it’s the first time logging into the server from your Windows machine, you’ll see the prompt below.

![](http://tecflax.co.ke/img2.png) 

Click yes to accept the connection.

Terminal with prompt below appears.
   login as:
Enter username and then click enter

Then a password prompt appears.
`user@eurovps.ssh.com’s password:`
Enter password and then click enter.

> Note: You’ll not see any characters displayed or cursor moving as you type your password as this is SSH inbuilt security feature.

Upon successful entry of the password you’ll see an output like below, indicating that you’ve successfully logged into the remote linux server via ssh
`Last login: Wed Nov  4 10:06:20 2015 from 198.10.0.5`
`user@eurovps.ssh.com [~]#`

Congratulations, you can now run shell commands in the server.