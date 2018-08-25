# logbook

Built-in Python logging module is a powerful tool to provide your programs with high quality logs. This project is a continue of conception and alternative for native python logging.

*Logbook* is not a rework and even not based on python logging objects but it is a rethink totally written from zero (honestly with use similar namings and tricks for easier migration and use). We choosed this path when found out that python logging is not enough functional and not enough flexible when we speak about integration with other our products.

## Getting started
### Requirments
Operation systems: Windows, Linux, Mac OS.

Python version: 3.7.0.

### Installation
To install Just download the latest release of *[logbook](https://github.com/tm7tai/logbook/releases)* and copy src/logbook folder to your/python/folder/Lib/site-packages/.

## How to use
You can find some good exampes of use in file src/test.py.

Basically for start you need to declare  log class instance:
```
import logbook

log = logbook.log('test')
```
By default this code will generate folder *logs* in your present directory. If you run a debug session or just logging to file is not a field of your interest by now you can output log records directly to console by adding to declaration argument *console*:
```
log = logbook.log('test', console = True)
```
Now all functionality available to you through the object *log*.

For example if you want to log some information in different record types:
```
info = 'Very interesting information'

log.write(info)
log.debug(info)
log.error(info)
log.warning(info)
log.critical(info)
```
And you will recieve output:
```
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
+                                                                              +
+  Application: test                                                           +
+  Description:                                                                +
+  Local Time: 2018-08-25 11:11:11                                             +
+  Hostname: Computer                                                          +
+  System: Windows                                                             +
+                                                                              +
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

2018-08-25 11:11:11 | INFO     | Very interesting information
2018-08-25 11:11:11 | DEBUG    | Very interesting information
2018-08-25 11:11:11 | ERROR    | Very interesting information
2018-08-25 11:11:11 | WARNING  | Very interesting information
2018-08-25 11:11:11 | CRITICAL | Very interesting information

CRITICAL ERROR CAUSED AN EXIT FROM THE PROGRAM!
```
The last one by default will abort the program so any actions after that row in code will be not executed! This feature is very useful in points where error gives negative effects on further execution and program must be stopped to prevent this. You can change this by setting *log.control* parameter to *False*.


But the most often you will want to log something when need to check how your application works. In that case try-except construction in pair with logbook errors is a good choice:
```
try:
  log.write('Divide const into i ...')
  const/i
except:
  log.error()
else:
  log.ok()
```
When *i* is not zero.
```
2018-08-26 11:11:11 | INFO     | Divide const into i ...
2018-08-26 11:11:11 | INFO     | SUCCESS
```
When *i* is zero:
```
2018-08-26 11:11:11 | INFO     | Divide const into i ...
2018-08-26 11:11:11 | ERROR    | FAIL! Error: ZeroDivisionError. File: test.py. Line: 17. Reason: division by zero.
```