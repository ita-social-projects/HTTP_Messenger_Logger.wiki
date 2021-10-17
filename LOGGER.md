## Log levels

There are 4 log levels: 
- t_DEBUG
- t_VERBOSE 
- t_ERROR
- t_FATAL

### Setting log levels

```c++
SET_LOG_LEVEL(any_type_you_want);
```
---
## Saving logs to file

### File for logs
Each time your application is executed Logger saves logs to file.
By default Logger will create a new file with date and time in it's name.
It appears to be something like this: "log_2021-11-12_10-14.txt" <br>
However, you can specify it by calling

```c++
SET_LOGS_FILE("name_of_file.txt");
```
### When Logger is saving logs to file?


- <b>Option #1</b>: After ending your program
- <b>Option #2</b>: Max amount of logs reached

At the begining this number equals 500<br>
To change it simply use:

```c++
SET_MAX_AMOUNT_OF_LOGS(X);  
```
but replace "X" with the number you want


- <b>Option #3</b>: After using function for saving logs immediately
```c++
SAVE_LOGS_NOW();   
```

---
## Showing logs

If for some reasons you need to see logs at the time of execution, add this to your code:

```c++  
SHOW_LOGS_IN_CONSOLE(true);
```

or if you don't:

```c++  
SHOW_LOGS_IN_CONSOLE(false);
```

(by default this option is set to false)

---
## Logging itself

To log a new message use one of the following options

```c++  
LOG_DEBUG("your message");

LOG_VERBOSE("your message");

LOG_ERROR("your message");

LOG_FATAL("your message");
```
---


# Final words..

If you are using this Logger instead of "std::cout", THANK YOU we highly appreciate this! 😁<br>
.. but if you are not 🤨, you better change it RIGHT NOW!! 😡