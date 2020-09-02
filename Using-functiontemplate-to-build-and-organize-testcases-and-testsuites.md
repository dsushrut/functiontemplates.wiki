
# Testcases.py

```
def testcase1(var1,var2):
    pass
```
# validations.py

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
```
var1=value1
```
# Testsuite.py
```
import Testcases
import suite_constants
import validations
import testsuitetemplate

## // tc4,tc5,tc7
parallelgroup = functiongroup()
parallelgroup.add(tc5)
parallelgroup.add(tc4)
parallelgroup.add(tc7)

## // tc8,tc9,tc10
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

## // to do get command line options and run the testsuite
mytestsuite.run()
mytestsuite.run(sequence=["tc2","tc1"])
mytestsuite.run(plana=False,planb=True)

```






