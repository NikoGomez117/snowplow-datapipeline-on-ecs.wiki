## The Python Test Suite

In addition to our dev and prod pipelines we also have a entire testing suite written in python. Using pytest, pexpect, and the snowplow library our app runs a mock collector and enricher to pass an event package between files. This page goes through the process of setting up the environment and executing a basic pulse test.

1. [Setup](#setup)
2. [Send Pulse Test](#send-pulse-test)
3. [What Really Happens](#what-really-happens)
4. [How to Redirect To Alternate Pipelines](#how-to-redirect-to-alternate-pipelines)

### Setup

Before doing anything, you want to install virtualenv in order to keep your development environment clean from dependencies. You will also need to install pip if you have not already done so. Then clone this repo, and navigate to the directory __./datapileline/local_test_suite/__. Here you will create a new virtual environment __env__ and run __pip install -r requirements.txt__ to install the necessary dependencies. For a more comprehensive documentation on the process follow the link [here](https://packaging.python.org/guides/installing-using-pip-and-virtualenv/).

Congrats, you've got your environment setup and are ready to start testing!

### Send Pulse Test

The pipeline reads input from the __test_data__ file in the __local_test_suite__ directory. Each event read consists of three lines: event name, iglu schema, and the event json. To add an event just add your 3 lines, making sure to keep them consistent with the examples provided. Then from within the __local_test_suite__ directory execute the test runner with the command __python testrunner.py__ and it should test all the events provided in __test_data__.

### What Really Happens
### How to Redirect To Alternate Pipelines