Welcome to the functiontemplates wiki!

# Introduction

## Why functiontemplates?
* Helps you write highly reusable code.
* Helps you connect and organize your code whether you are starting from scratch or your code is already written.
* Helps you write code in fully modular and loosely coupled format.
* Helps you debug the code by isolating problems at the granular function level.
* In same context of debugging, it can give you full control and visibility of the code path and data flow.
* Helps you collect important statistics at function level which can be used to make improvements in your code for performance and scalability.

Function Templates provides you with 2 constructs to organize you code in a modular and functional format.
It can be directly used for use cases where you have to run different functions in a sequence and it is not restricted to only this application.
It allows  you to define and change sequence of function execution. These different functions can lie inside any importable file or module in your project. It provides you a mechanism to share variables to exchange and mantain states between these functions.

You can also use the functiontemplate on set of variables or data just like how we use class encapsulation around data with methods that operate on that data i.e. oops way of approach. Advantage functiontemplates provides over traditional OOPS way is that it is very loosely coupled with data. Gives you best of both worlds i.e., functional programming and OOPs programming.

# Installation
You can use this by simply downloading functiontemplates.py and copying it in your PYTHONPATH location.
Usually site-packages is part of PYTHONPATH locations. So you can just put this file in site-packages and start using.

# Quick Start Guide

To use it in your project. Simply import the functiontemplate and functiongroup class in your python file by using following statemnt at the start of your file.
```
from functiontemplates import functiontemplate, functiongroup
```

## 1. Function Group:
This is the basic construct. It is also used to derive the more advanced and highly useful functiontemplates construct. Function Group in it's simplest form is a list of functions executed serially within a series of decorator functions. Much like shown in the diagram below.

[[images/functiongroups.png]]

* ### Create
```
Testfg = functiongroup(**kwargs)
```
kwargs - Initialization of data that the functions in this group can work on

* ### Add functions
```
Testfg.add(<function>, *args, **kwargs, template=<functiontemplate or functiongroup>)
```
*args, **kwargs - Arguments and key-value arguments passed to the function when it is executed.

template - one or more functiontemplate or functiongroup or any decorator that will decorate the actual function when it is executed. 
* ### Add decorators
```
Testfg.addecorator(<function>, *args, **kwargs)
```
*args, **kwargs - Arguments and key-value arguments passed to the decorator function when it is executed.
* ### Execute
```
Testfg.run(**kwargs)
```
kwargs - data that functions can use when executing. This will update the data that was initialized when the functiongroup was created at runtime. This keyword args can also have some attributes that will be consumed by functiongroup itself. You can find these keywords in howtos, i.e."parallel","randomize" 

It will return a list of output of execution of each function. Each function execution output will be as follows.
```
{'endtime’: <epoch timestamp float>,
            'h_end’: <human readable timestamp>,
            'h_start': <human readable timestamp>,
            'hadexception': [{'exception’: <exception object>,
              'ignoreexception’: <True/False>,
              'msg’: <exception msg>,
              'traceback’:<traceback>}],
            'name’: <functionname>,
            'output’: <Output of the function or exception msg if exception occurs>,
            'run_id’: <random run id of the execution>,
            'starttime': <epoch timestamp float>,
            'timetaken’: <float delta time in seconds>}
```
** 'hadexception':
It will be present in the output only when an exception occurs. It will capture the exception and details about the exception including the stacktrace. You can specify when you add a function to functiontemplate/functiongroup whether you want to ignore the exception or not. If you do not ignore the exception then current execution will be halted with the exception that occured. If you ignore the exception then after capturing exception details, execution will continue from next function in the sequence.

** 'run_id':
It will assign a random number to each execution of each function. This random number will be logged in the logging file at start and end of the function. This can help you identify the section of log associated with each function in the log file.

** You can also note that it will record start time and end time in both epoch timestamp format and a human readable format. This can help you optimize your application by speeding up the function that are slowing you down.


* ### Use as decorator
```
@Testfg
Testfg(<decoratedfunction>, **kwargs)
```
kwargs - data that functions can use when executing. This will update the data that was initialized when the functiongroup was created at runtime.
## 2. Function Template:
This is a contruct derived from functiongroup. It is basically a functiongroup which has 3 functiongroups acting as central functions, i.e., prefunctions, centraltasks, postfunctions. The Executionof function template happens as mentioned in below diagram

[[images/functiontemplate.png]]

* ### Create
```
Testft = functiontemplate(**kwargs)
```
kwargs - Initialization of data that the functions in this group can work on
* ### Add functions
```
Testft.prefunctions.add(<function>, *args, **kwargs, template=<functiontemplate or functiongroup>)
Testft.tasks.add(<function>, *args, **kwargs, template=<functiontemplate or functiongroup>)
Testft.postfunctions.add(<function>, *args, **kwargs, template=<functiontemplate or functiongroup>)
```
*args, **kwargs - Arguments and key-value arguments passed to the function when it is executed.

template - one or more functiontemplate or functiongroup or any decorator that will decorate the actual function when it is executed. Default is None.

Note: Functions in prefunctions run before functions in tasks and functions in postfunctions run after functions in tasks.
* ### Add decorators
```
Testft.addecorator(<function>, *args, **kwargs)
Testft.prefunctions.addecorator(<function>, *args, **kwargs)
Testft.tasks.addecorator(<function>, *args, **kwargs)
Testft.postfunctions.addecorator(<function>, *args, **kwargs)
```
*args, **kwargs - Arguments and key-value arguments passed to the decorator function when it is executed.
* ### Execute
```
Testft.run(**<keyword arguments to initialize the variables that will be used in functiontemplate>)
```
kwargs - data that functions can use when executing. This will update the data that was initialized when the functiongroup was created at runtime. This keyword args can also have some attributes that will be consumed by functiongroup itself. You can find these keywords in howtos, i.e."parallel","random"

* ### Use as decorator
```
@Testft
Testft(<decoratedfunction>, **kwargs)
```
kwargs - data that functions can use when executing. This will update the data that was initialized when the functiongroup was created at runtime.
***
# How To's
## 1. How to ignore exception?
Default ignoreexception is False
```
Testft.tasks.add(<function>, *args, **kwargs, template=<functiontemplate or functiongroup>, ignoreexception=True)
Each function will produce this output. 'hadexception' present in output only if exception is seen.
 {'endtime’: <epoch timestamp float>,
            'h_end’: <human readable timestamp>,
            'h_start': <human readable timestamp>,
            'hadexception': [{'exception’: <exception object>,
              'ignoreexception’: <True/False>,
              'msg’: <exception msg>,
              'traceback’:<traceback>}],
            'name’: <functionname>,
            'output’: <exception msg>,
            'run_id’: <random run id of the exceition>,
            'starttime': <epoch timestamp float>,
            'timetaken’: <float delta time in seconds>}
```
## 2. How to run function if condition is true?
```
Testft.tasks.add(<function>, *args, **kwargs, condition=“getresult.data.<key1”)
Testft.tasks.add(<function>, *args, **kwargs, condition=<function that return true/false>)
Testft.tasks.add(<function>, *args, **kwargs, condition=<function that return true/false>, condition_args=[],condition_kwargs={})
```
## 3. How to execute exceptionhandler on exception?
```
Testft.tasks.add(<function>, *args, **kwargs, exceptionhandler=<function>)
Testft.tasks.add(<function>, *args, **kwargs, exceptionhandler=<function>, exception_args=[“getresult.exception”],exception_kwargs={})
```
## 4. Pass variable to function at runtime?
You can set default value for the variables that are to be passed at runtime to the functions inside functiontemplate while defining the functiontemplate as shown below.
```
Testft = functiontemplate(key1=value1, key2=value2)
```
"getresult.data" fetches the variables passed along with "run" method call.
```
Testft.tasks.add(<function>, “getresult.data.<key1>”,key2 = “getresult.data.<key2>” ,template=<functiontemplate or functiongroup>, ignoreexception=True)
Testft.run(<key1>=<value1>, <key2>=<value2>)
```
## 5. How to access/pass output of one function to other?
```
deco_template= ft.functiontemplate()
deco_template.prefunctions.add(testfunction1, "getresult.data.x")

##### Gets the output of testfunction1 added in prefunctions and passes it as 1st input to testfunction3 ####
deco_template.postfunctions.add(testfunction3, "getresult.001-prefunctions.output[0].output")

##### Gets the output of testfunction3 added in postfunctions and passes it as 1st input to testfunction4 ####
deco_template.postfunctions.add(testfunction4, "getresult.003-postfunctions.output[0].output")

##### Gets the output of testfunction4 added in postfunctions and passes it as 1st input to testfunction5 ####
deco_template.postfunctions.add(testfunction5, "getresult.003-postfunctions.output[1].output")
```
## 6. How to run functions in parallel?
Runs the central tasks in parallel(threads)
```
Testft.run(<key1>=<value1>, <key2>=<value2>, parallel=True)
```
## 7. How to run selected subset of functions in specific sequence?
Runs the central tasks in specified sequence. The functions with the name in the sequence should be added before execution in the template.
```
Testft.run(<key1>=<value1>, <key2>=<value2>, sequence=[“test1”,”test3”,”test2”])
```
## 8. How to run functions in random sequence?
Runs all the functions in the central task in a random sequence.
```
Testft.run(<key1>=<value1>, <key2>=<value2>, randomize=True)
```
If you want to run specific functions only and skip other functions then use sequence keyword.
```
Testft.run(<key1>=<value1>, <key2>=<value2>, randomize=True, sequence=[“test1”,”test5”, “test3”])
```


