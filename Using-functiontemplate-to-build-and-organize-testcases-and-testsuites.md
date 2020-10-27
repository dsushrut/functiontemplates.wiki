### Why you should use functiontemplate to arrange your testsuites?

Helps you create your own framework for testing.
* Helps you write highly reusable testcase/verification/preparation code.
* Helps you connect and organize testcase/verification/preparation code whether you are starting from scratch or your code is already written.
* Helps you write code in fully modular and loosely coupled format.
* Helps you debug the code by isolating problems at the granular function level.

***

This document shows you a sample way to organize your testcode. You may choose to differ from this method and create your own structure suitable for your project. Nevertheless, studying this structure can help you understand how to use functiontemplate and functiongroup. The structure mentioned in this document applies to moderate sized testing project/testsuite. If your project/testsuite is very small, You can use simple single file for your testsuite and put everything in it. If your project/testsuite is bigger then you may choose multiple files and multiple folders and organize your code. This example uses functiontemplate and functiongroup construct. More details about functiontemplate and functiongroup can be found at [https://github.com/dsushrut/functiontemplates/wiki](https://github.com/dsushrut/functiontemplates/wiki)

In this example we create one single folder for one testsuite and put following files in that folder. As per your project you may or may not require each of these files. Only mandatory file is testsuite file. You may choose your own naming conventions for all of these files.
1) setup_testbed.py
2) testcases.py
3) validations.py
4) setup_cleanup.py
5) testsuite.py

Below we discuss each of these files in more detail.

# setup_testbed.py
Write your functions that help you setup the testbed and setup things required before testcase executes.
These functions could be executed before any testcase executes or before a specific testcase.
```
from functiontemplates import functiongroup, functiontemplate

def initsetup():
    pass

def configsetup():
    pass

def testcase_init_1():
    pass

def testcase_init_2():
    pass
```
Create functiontemplate objects for testcase initialization or preparation before testcase, that could be reused with multiple testcases. Functions in prefunctions will run before testcase functions.
```
init_ft1 = functiontemplate()
init_ft1.prefunctions.add(testcase_init_1)

init_ft2 = functiontemplate()
init_ft2.prefunctions.add(testcase_init_2)

```

# Testcases.py
Write your functions that do the action or activity to be tested.
```
def testcase1(var1,var2):
    pass

def testcase2():
    pass
```
# validations.py
Write your functions that validate the states to check system whether things have worked as expected or failed.
You may choose to raise a exception on failure condition.
```
from functiontemplates import functiongroup, functiontemplate

def validation1(var1,var2):
    pass

def verifytraffic():
    pass
```
Create functiontemplate objects for validations that could be reused with multiple testcases. Functions in postfunctions will run after testcase functions.
```
testvalidation1_ft=functiontemplate()
testvalidation1_ft.postfunctions.add(validation1)
```
Create functiontemplate objects for validations that could be reused with multiple testcases.Please note that in below example i am using both prefunctions and postfunctions. Functions in prefunctions will run before testcase functions. Functions in postfunctions will run after testcase functions.
```
testvalidation2_ft=functiontemplate()
testvalidation2_ft.prefunctions.add(verifytraffic)
testvalidation2_ft.postfunctions.add(validation1)
testvalidation2_ft.postfunctions.add(verifytraffic)
```
# suite_constants.py
Put all the constants that you use in this testsuite.
```
var1=value1
```

# setup_cleanup.py
Write your functions to cleanup the actions that were done as part of testcase or testsetup.
These functions are run mostly post execution of testcase or whole testsuite.
```
def cleanupconfig():
    pass

def powerofftestbed():
    pass

def cleanup_type1():
    pass

def cleanup_type2():
    pass
```
Create functiontemplate objects for cleanup after testcase that could be reused with multiple testcases. Functions in postfunctions will run after testcase function.
```
cleanup_ft1 = functiontemplate()
cleanup_ft1.postfunctions.add(cleanup_type1)

cleanup_ft1 = functiontemplate()
cleanup_ft1.postfunctions.add(cleanup_type2)
```

# Testsuite.py
This is the actual testsuite file that will combine all the functions written in above files to form a testsuite.
Start with importing required modules
```
import testcases
import suite_constants
import validations
import setup_tesbed
import setup_cleanup
from functiontemplates import functiongroup, functiontemplate
```

#### Create testsuite object 
You can initialize variables and objects which will be used in the testsuite by just passing them to the functiontemplate constructor. 
```
mytestsuite = functiontemplate(planb=False, plana=True)
```
#### Testbed or testsuite prepartion/initialization.
Theses functions will be executed before any testcase executes.
These should be added to the prefunctions of your testsuite.
```
mytestsuite.prefunctions.add(initsetup)
mytestsuite.prefunctions.add(configsetup)
```
#### Adding testcases refer link [add](https://github.com/dsushrut/functiontemplates/wiki#add-functions-1)

Your Testcases should be added to the tasks of your testsuite.
```
mytestsuite.tasks.add(tc1)
```
add testcase with a testcase initialize function that runs before and cleanup function runs after
```
mytestsuite.tasks.add(tc2, template=[init_ft1,cleanup_ft1], ignoreexception=True)
```
add testcase with a testcase initialize function that runs before and validation + cleanup functions runs after.
```
mytestsuite.tasks.add(tc3, template=[init_ft2,testvalidation2_ft,cleanup_ft2], ignoreexception=True)
```
add testcase which repeats it for 5 times
```
mytestsuite.tasks.add(tc4, template=[{'function':repeat_ft,'kwargs':{'count':5}}], ignoreexception=True)
```
#### If you want to run few set of functions in parallel.
Create a functiongroup as shown below and add these functions in it.
Add the parallel functiongroup with 'parallel=True' to the testsuite
```
parallelgroup = functiongroup()
parallelgroup.add(tc5)
parallelgroup.add(tc4)
parallelgroup.add(tc7)
mytestsuite.tasks.add(parallelgroup, parallel=True) // runs in parallel
```
#### If you want to run few set of functions in random sequence
Create a functiongroup as shown below and add these functions in it.
Add the random functiongroup with 'randomize=True' to the testsuite
```
randomgroup = functiongroup()
randomgroup.add(tc8)
randomgroup.add(tc9, ignoreexception=True, exceptionhandler=eventexcp)
randomgroup.add(tc10)
mytestsuite.tasks.add(randomgroup, randomize=True) // runs in sequence but random order
```

#### Modify testcase flow dynamically
```
def deciderfunction(state):
    if xyzcrashes():
        state.plana=True
    else:
        state.planb=True
mytestsuite.prefunctions.add(deciderfunction,  state="this.state")
mytestsuite.tasks.add(tc11, condition="this.state.plana")
mytestsuite.tasks.add(tc21, condition="this.state.planb")

```
#### Pass variables along with testcase flow modification
```
def deciderfunction(state):
    if xyzcrashes():
        state.plana=True
        state.tc11_data=55
    else:
        state.planb=True
        state.tc21_data=77
def tc11(data):
    print("tc11 = " + data)
def tc21(data):
    print("tc21 = " + data)
mytestsuite.prefunctions.add(deciderfunction,  state="this.state")
mytestsuite.tasks.add(tc11,"this.state.tc11_data", condition="this.state.plana")
mytestsuite.tasks.add(tc21,"this.state.tc21_data", condition="this.state.planb")

```

#### Cleanup.
These functions runs after all the testcases are done.
Thease should be added to the postfunctions of your testsuite
```
mytestsuite.postfunctions.add(cleanupconfig)
mytestsuite.postfunctions.add(powerofftestbed)
```

You can add a default exception handler
```
mytestsuite.defaultexceptionhandler = techsupportcollector
```

#### Finally execute your testsuite.
Shows 3 different ways you can execute the testsuite. 
You can choose one method to execute it as per your need.
1) This one runs all defined testcases in defined sequence in the file.
```
mytestsuite.run()
```
2) This one runs all defined testcases in sequence passed to run function.
```
mytestsuite.run(sequence=["tc2","tc1"])
```
3) This one runs testcases based on the passed variables to the run functions.
If plana is true then functions with plana condition are executed otherwise they are skipped.
If planb is true then functions with planb condition are executed otherwise they are skipped.
```
mytestsuite.run(plana=False,planb=True)

```






