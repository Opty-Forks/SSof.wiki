# Buffer Overflow Exploitation

For this lab we propose a series of simple exercises `00_simple.c` to `06_game_of_chance.c` that were adapted from the [Exploit Exercises Project](https://exploit-exercises.com/) namely the [Protostar Project](https://exploit-exercises.com/protostar/) and from the book ___Hacking, The Art of Exploitation___ by Jon Erickson.

The goal of this session is to analyse and exploit buffer-overflow vulnerabilities.
Buffer-overflow vulnerabilities usually occur when someone is allowed to write and/or to execute code in areas that one should not, and usually derives from the usage of unsafe function like `gets`.

Modern OS's and compilers already incorporate some security features that prevent these attacks such as _canaries_, _Executable space protection (XP)_/_Data Execution Prevention (DEP)_, and _Address Space Layout Randomisation_ (ASLR).

1. _Canaries_ (or _Stack Cookies_) are known values that are placed between a buffer and control data on the stack to monitor buffer overflows. When the buffer overflows occur, the first data to be corrupted will be the canary, and a failed verification of the canary data is therefore an alert of an overflow; 
2. _Executable space protection (XP)_ prevents certain memory sectors, e.g. the stack, from being executed; and 
3. _Address Space Layout Randomisation (ASLR)_ is a technology used to help prevent shell-code from being successful. It does this by randomly offsetting the location of modules and certain in-memory structures.  

Combining these techniques makes it very difficult to exploit vulnerabilities in applications using shell-code or return-oriented programming (ROP) techniques. In order for our attacks to succeed we'll thus need to disable them. For that we compiled our programs using the following flags (we use here `vuln.c` as the program to be compiled, and `vuln` as the generated binary).

__Disable canaries:__ `gcc vuln.c -o vuln -fno-stack-protector`

__Disable XP:__ `gcc vuln.c -o vuln -z execstack`

To disable ASLR we do it for the whole system:

__Disable ASLR:__}__ `echo 0 | sudo tee /proc/sys/kernel/randomize_va_space`



# Setup

These exercises will run on the machine downloaded for the first lab.

Disable ASLR now as we need it for all our exercises.

__If you are working on a VM other than the one we provided you, make sure you have 32-bit libraries installed__

    sudo dpkg --add-architecture i386 &&
    sudo apt-get update &&
    sudo dpkg --configure -a &&
    sudo apt-get install libseccomp-dev:i386 seccomp:i386 libc6-dev-i386


## Task 1 -- Exercises with No Protection

## 0-Simple Overflow

Let us start with program `00_simple.c`. The goal of this attack is to print the message `YOU WIN!!!` in the screen. How can we de it?

* Recall how variables are recorded in the stack; can variable `buffer` interfere with variable `control`?
* You might want to use GDB to see where `buffer` and `control` are stored in memory. Look at the end of this document for a list of basic GDB commands.

This file was compiled with no-canaries and is running at `nc mustard.stt.rnl.tecnico.ulisboa.pt 9990`.


## 1-Match an Exact Value

Now that you know how to overflow a buffer, can you do it with an exact value?. `01_match.c` file was compiled with no-canaries. The goal of this attack is to print the `Congratulations` message in the screen. Can you do it?


* Recall that `0x61626364` is the string `abcd`;
* Are you getting `0xXXYYZZWW` instead of `0xWWZZYYXX`? Have you heard of `little-endian` and `big-endian`? 

This challenge is running at `nc mustard.stt.rnl.tecnico.ulisboa.pt 9991`.

## 2-Calling Functions

Ok, we already know how to overflow a buffer in a controlled way and change variables. But can I call a function that is not called anywhere in our code?
File `02_functions.c` was compiled with no-canaries. The goal of this attack is to call function `win` and print the `Congratulations` message on the screen. Can you do it?

* Recall that the name of a function in C is the address where this function is written in the memory;
* Can `fp` be `win`?

This challenge is running at `nc mustard.stt.rnl.tecnico.ulisboa.pt 9992`.

## 3-Return Address

We now know everything about the stack and how to change its values, change the functions that are called and so on.
But can I call a function _even if NO function is called_ anywhere in our code?

File `03_return.c` was compiled with no-canaries.  The goal of this attack is to call function `win` and print the `Congratulations` message in the screen. Can you do it?


* Recall that the name of a function in C is the address where this function is written in the memory;
* Is it true that no function is called in our program? How can I call `win`? Recall how the stack is organised and what are the values stored in the stack.

This challenge is running at `nc mustard.stt.rnl.tecnico.ulisboa.pt 9993`.


## 4-Unhauthorized Access

The goal of this attack is to gain access to the system without introducing the correct password. Can you do it?
Elaborate on Exercise~1.

File `04_auth.c` was compiled with no-canaries and is running at `nc mustard.stt.rnl.tecnico.ulisboa.pt 9994`.


## 5-Unhauthorized Access

The goal of this attack is again to gain access to the system without introducing the correct password. But now, we have changed lines 8 and 9 of the previous challenge. Can you still do it?
Elaborate on Exercise~3.

File `05_auth2.c` was compiled with no-canaries and is running at `nc mustard.stt.rnl.tecnico.ulisboa.pt 9995`.


## 6-Game of Chance

We have now a more serious game. Can you make a profit out of the house? Can you win the jackpot?

File `06_game_of_chance.c` was compiled with no-canaries and is running at `nc mustard.stt.rnl.tecnico.ulisboa.pt 9995`.

___


## Extras - Strings with non-printable chars

To perform these attacks you may need to input chars that are non-printable. 
If you do not want to script it, the easier way to do it is to write such input string to a file, and then use this file as input to the program. For this, do the following:

`python -c 'print string1 + string2 + ... + stringn' > input-file.txt`

`./program < input-file.txt`

Example:

`python -c 'print "\x48\x31\xc0\x48" + "\x90" * 30 + "\x7f\x00\x00"' > input-exerciseX.txt`

`./file < input-exerciseX.txt`

## Extras - Some GDB commands

* `gdb ./file` --- open GDB to debug `file`

* `disas function` --- disassemble function `function`

* `disas address` --- disassemble function at this `address`

* `b address` --- inserts a breakpoint at address `address`

* `r < file` --- run the program with input `file`

* `s` --- execute next step of program

* `c` --- execute until the next breakpoint of the program

* `p expr` --- prints the value `expr`. `expr` can be a var, the pointer to a var (its address), a register, etc. It can even be `address1 - address2` and in this case returns the difference between the addresses.

* `info f` --- returns the info of a frame. Particularly usefull whenever you need to know where the return address of the function is stored and/or the value conteined there.

* `stack n` --- show the `n` registers after the stack pointer

* `x/nx \$rsp` --- show the `n` registers after the register `\$rsp`

* `x/nx address` --- show the `n` registers after the address `address`

___

