# setup_testbed.py
Write your functions that help you setup the testbed and setup things required before testcase executes.
These functions could be executed before any testcase executes or before a specific testcase.
```
def initsetup():
    pass

def configsetup():
    pass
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
def validation1(var1,var2):
    pass

def verifytraffic():
    pass

testvalidation1_ft=functiontemplate()
testvalidation1_ft.postfunctions.add(validation1)

testvalidation2_ft=functiontemplate()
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
```

# Testsuite.py
This is the actual testsuite file that will combine all the functions written in above files to form a testsuite
```
import Testcases
import suite_constants
import validations
import testsuitetemplate

## If you want to run few set of functions in parallel.
## Create a functiongroup as shown below and add these functions in it.
parallelgroup = functiongroup()
parallelgroup.add(tc5)
parallelgroup.add(tc4)
parallelgroup.add(tc7)

## If you want to run few set of functions in random sequence
## Create a functiongroup as shown below and add these functions in it.
randomgroup = functiongroup()
randomgroup.add(tc8)
randomgroup.add(tc9, ignoreexception=True, exceptionhandler=eventexcp)
randomgroup.add(tc10)

mytestsuite = functiontemplate(planb=False, plana=True)
mytestsuite.defaultexceptionhandler = techsupportcollector

## // Initialize testsuite
mytestsuite.prefunctions.add(initsetup)
mytestsuite.prefunctions.add(configsetup)

## // Adding testcases
mytestsuite.tasks.add(tc1, template=[{'function':repeat_ft,'kwargs':{'count':5}}], ignoreexception=True)
mytestsuite.tasks.add(parallelgroup, parallel=True) // runs in parallel
mytestsuite.tasks.add(randomgroup, randomize=True) // runs in sequence but random order
mytestsuite.tasks.add(tc2)

## // Move to additional example for mutation of testcase flow
mytestsuite.tasks.add(deciderfunction,  plana_data="getresult.data.plana",planb_data="getresult.data.planb")
mytestsuite.tasks.add(tc11, condition="getresult.data.plana")
mytestsuite.tasks.add(tc12, condition="getresult.data.plana")
mytestsuite.tasks.add(tc13, condition="getresult.data.plana")

mytestsuite.tasks.add(tc21, condition="getresult.data.planb")
mytestsuite.tasks.add(tc22, condition="getresult.data.planb")
mytestsuite.tasks.add(tc23, condition="getresult.data.planb")


## // cleanup
mytestsuite.postfunctions.add(cleanupconfig)
mytestsuite.postfunctions.add(powerofftestbed)

## Shows 3 different ways you can execute the testsuite. You can choose one method to execute it as per your need.
# This one runs all defined testcases in defined sequence in the file.
mytestsuite.run()

# This one runs all defined testcases in sequence passed to run function.
mytestsuite.run(sequence=["tc2","tc1"])

# This one runs testcases based on the passed variables to the run functions.
# If plana is true then functions with plana condition are executed otherwise they are skipped.
# If planb is true then functions with planb condition are executed otherwise they are skipped.
mytestsuite.run(plana=False,planb=True)

```






