# Format Strings Vulnerability Lab

For this lab we propose a series of simple format string exercises `00_format.c` to `08_format_return.c` 

The goal of this session is to analyse and exploit format-strings vulnerabilities.
Formta String Vulnerabilities exist whenever a `printf` is improperly used and the format string is controlled by the adversary. This allows reading arbitrary memory content, write to arbitrary memory content, and hijack of the execution control flow.

Interact with the server: [netcat_template.py](https://raw.githubusercontent.com/pedromigueladao/SSof/master/netcat_template.py)

# Setup

- Notice that these files do not need to be compiled with `-fno-stack-protector` nor `-z execstack` but you need to disable the ASLR for all of them (this is global for the OS)

		echo 0 | sudo tee /proc/sys/kernel/randomize_va_space

Compilation info is at the header of each source file.


## Task 1 -- Reading Arbitrary Values from Memory

### 0-Simple Local Read

Let us start with exercise `00_format.c`. The goal of this attack is to read `secret_value`. How can you do it?

* Recall how you can read an entire stack with `printf`.
* Where is `secret_value` located?

This chalenge is running at `nc mustard.stt.rnl.tecnico.ulisboa.pt 10050`.


### 1-Short Local Read

Now we have a much smaller buffer to write into. Can we still do it?

* Recall that you can use postional arguments `%N$t` in `printf` (where `N` is a number and `t` is a format specifier).
* Where is `secret_value` located?

This chalenge is running at `nc mustard.stt.rnl.tecnico.ulisboa.pt 10051`.


## Task 2 -- Writing Values to Memory

### 2-Write to Memory

Function `printf` also allows you to write on variables using the format string `%n`.

* Can you change the value of `target` to a value other than `0`?
* Notice that target is not in the stack.

This chalenge is running at `nc mustard.stt.rnl.tecnico.ulisboa.pt 10052`.


### 3-Write Specific Value

And can you change the value of `target` to a specific value?

This chalenge is running at `nc mustard.stt.rnl.tecnico.ulisboa.pt 10053`.


### 4-Write Specific Byte

And can you write a specific value in `target`? One whose _most significant byte_ is not `0`?

This chalenge is running at `nc mustard.stt.rnl.tecnico.ulisboa.pt 10054`.


### 5-Write Big Numbers

Well, but you cannot do it if you have to write a very big number. Or can you?

This chalenge is running at `nc mustard.stt.rnl.tecnico.ulisboa.pt 10055`.


### 6-Write Given Number

Enough! Now I tell you what to write. Can you so it?

* Do not forget the modifiers `hh` and `h`.

This chalenge is running at `nc mustard.stt.rnl.tecnico.ulisboa.pt 10056`.

    

## Task 3 -- Call Functions

### 7-Call Function

Let's see if you can now call functions. Can you call function `win`?

* Notice that function `exit` is beig called...

This chalenge is running at `nc mustard.stt.rnl.tecnico.ulisboa.pt 10057`.


## 8-Call Function Again

I will not call `win` for you anymore. Can you do it yourself?

This chalenge is running at `nc mustard.stt.rnl.tecnico.ulisboa.pt 10068`.
