# First time

You are not limited to using the JetBrains Academy plugin when creating tests for a project (you can just create a regular PyCharm project), but with the JetBrains Academy plugin, it may be more convenient.

To create a project with the JetBrains Academy plugin, you need to [download PyCharm](https://www.jetbrains.com/education/download/#section=pycharm-edu). This version already contains the installed version of the JetBrains Academy plugin. If you already have a regular installation of PyCharm installed, you can download the plugin from Marketplace.

<img src="https://github.com/hyperskill/hs-test-python/assets/15626004/f551f2e1-a703-4c03-83c8-c4d4b01b8012" width="700">

After that, make sure you have enabled JetBrains Academy' project creating features:
1. Click `Help -> Enable Course Creator Features`
2. Click `Ctrl + Shift + A -> Experimental features`, check the box next to `edu.course.hyperskill`

# Every time

## Create project in JetBrains Academy

To create a project, you need to click `File -> Learn and Teach -> Create Hyperskill Course`

<img src="https://github.com/hyperskill/hs-test-python/assets/15626004/2e5045a5-bce0-4ba1-a817-0c8afab47f38" width="500">

Set the title and click `Create`

<img src="https://sun9-41.userapi.com/zPTuS2OGMqod5OaJ3gzSpD5fwgp7T4hVfjvPhQ/xG8PfhwRQn4.jpg" width="700">

This is how your project should look like for now.

<img src="https://sun9-53.userapi.com/tmhVvAVL0EHrW7GZiTTb-j3RvPMKFMTlLtECFQ/YRp_uxbBBjk.jpg" width="700">

Next, you need to delete `lesson1` and `test_helper.py`. You should end up with an empty project. Please, don't touch `.yaml` files - they are internal for the JetBrains Academy plugin.

## Create stages

Then, you should create a so-called `Framework Lesson` and give it a name like a project name. For this, you need to create a new `Lesson` and choose `Framework lesson` in the dialog.

<img src="https://sun9-39.userapi.com/EZ_5m0Bs5NNzAZpb2cr1c6l5tccCoTxMzCWf2g/sTBsuyotwOQ.jpg" width="700">

<img src="https://sun9-16.userapi.com/12XBAktQQMZvc7Bh71uLxEq28Fg0FatcjrHjiw/G1AmNf1OkB8.jpg" width="700">

Then, you should create a new `Task` inside this `Framework Lesson` and give it the name `stage1`.

<img src="https://sun9-63.userapi.com/ZyVmESP8QdpaW98by_uBE3Kb4xzoCdofBz3o8w/gFr3DdmR_Z4.jpg" width="700">

The task type should be `Edu`.

<img src="https://sun9-69.userapi.com/VEZQzdvK_EnyeP3XyYi1cg_VbRmA5YPjP7sqcQ/md6VEDPdjHU.jpg" width="400">

You should end up with the following:

<img src="https://sun9-34.userapi.com/fboVFmsz3zL376hGFk3mk8Id5PfXfuvpHhZiaw/edea0qQr008.jpg" width="400">

Then remove `task.py` and remove folder `hstest`. Create `test` package and `tests.py` file inside this package (this file will contain the tests for the stage) and also another file `tests.py` file inside this stage (in this file you need to call the method `.run_tests()` from the class into the `test/tests.py`). Create a `game.py` file - this file will contain the user's solution. Notice, that you need to name the file and file appropriately your project theme, don't stick to `game.py`. This is just an example. You should end up with the following configuration:

<img src="https://github.com/hyperskill/hs-test-python/assets/15626004/33c1751e-6497-4861-bb4b-29863eabdcb3" width="400">

Paste into `test/tests.py` the initial example from below (in the `File templates` section). Then press `Check` button. You can see that your solution in `game.py` passes tests. Also in the file `tests.py` you need to add the next code:

```
from test.tests import TicTacToeTest

if __name__ == '__main__':
    TicTacToeTest().run_tests()
```

To create tests for the second stage, click on `Framework Lesson` named `Tic-Tac-Toe` and add new `Task`. Name it `stage2`. Your result should look like the following. You may need to add or delete several files, like in `stage1`.

<img src="https://github.com/hyperskill/hs-test-python/assets/15626004/4fa62eb9-2ffb-4014-8d5e-b596876835e4" width="400">

## Excluded and hidden files

If you see `(excluded)` near your files, please right-click on this file and click `Course Creator` -> `Include into Task` to include this file into the project.

<img src="https://sun9-12.userapi.com/impg/WcfkFp-8sdfyPkUym2nZC-TolmpSnH4XLSU0vA/e-tDKpSv8Kw.jpg?size=1675x398&quality=96&sign=ea485189b3c9be53dabece68d1d7d832&type=album" width="600">

Also, if you don't want some files to be seen by a user, you can hide them. It is especially useful when you're including tests into the project, and they are added as visible files by default, so you should hide them as well. In JetBrains Academy, hidden files are displayed in gray, and visible files are displayed in black.

<img src="https://sun9-32.userapi.com/impg/wsA3el1bhIR5DmC-pNlToIqNnLMoFybCm0qgNg/IEhskeQOwk8.jpg?size=1727x357&quality=96&sign=3d279f7d1ae28b8647123c0228f09ef5&type=album" width="600">

## Install hs-test-python

Also, you need to create `requirements.txt` file for dependencies. For this, you need to click on green-gray root icon with project name, then `New` -> `File`. 

<img src="https://sun9-14.userapi.com/impg/WKv3KSNLQtVDi_3wFbT1U_aBsor4MLnFXulM0Q/Uk92MEZWGq8.jpg?size=1558x667&quality=96&sign=5393026931e6caad9526a472462d1c55&type=album" width="600">

In the pop-up window, write `requirements.txt` and press `Enter`.

<img src="https://sun9-80.userapi.com/impg/QWeL9jumSaubuogN8OB6T6YS1T4fPmb2jqiB2Q/UG-tpA_79aQ.jpg?size=929x232&quality=96&sign=8d70fddc4f0d1e065cae47a28d43ae5a&type=album" width="600">

Then paste `hs-test-python` dependency into this file. You should also write all the necessary dependencies required to complete the project. It can be `numpy` or `requests` or other dependencies. Please, don't add additional dependencies only for the testing purposes.
```
https://github.com/hyperskill/hs-test-python/archive/release.tar.gz
```

After that, you should press `Install requirement` button in the IDE.

<img src="https://sun9-61.userapi.com/impg/zhPBBkZxTfY9Oq-hWPgJ1Ioe7OVKw5V8_nZ3sQ/bGh78Plfm8I.jpg?size=2544x761&quality=96&sign=7da8339e33ca788ba3cdc3fd87e2fb81&type=album" width="600">

You created an initial setup and ready to write tests!

## Publish the project

This is an optional step. Instead of publishing on Cogniterra, you can send the archive with the project to the Hyperskill team directly.

After you finished creating your project, you need to upload it to Cogniterra. To do this, please click on a project name (the one with 4 squares, not to the one with a book), and click `Course Creator` -> `Upload Hyperskill Lesson to Cogniterra`.

<img src="https://sun9-7.userapi.com/impg/eNjsDgcGFKMc6aKc-hHu-OmGQM6iOVnID8Zvyw/iYQ9gBTOfZo.jpg?size=1471x855&quality=96&sign=77b316d02c92482251a098460582fde4&type=album" width="700">

# File templates

You can install the latest version using command `pip install https://github.com/hyperskill/hs-test-python/archive/release.tar.gz`. Another way to install this library is to use `requirements.txt` with the following line (don't be confused, it works for every platform, macOS, Linux, and Windows since `pip` uses its inner tools to unzip `.tar.gz` files):
```
https://github.com/hyperskill/hs-test-python/archive/release.tar.gz
```
This dependency points to the latest commit of the `release` branch so the JetBrains Academy plugin will download relevant version of the library every time a user starts a project. Please, use virtual environment rather than install the library right into the interpreter, since the library is updated frequently.

If your project requires the installation of additional libraries (`requests`, `numpy`, etc) you should add them to the `requirements.txt` file.

A typical project with several stages with Python tests looks like this:

```
PyCharm_project_folder
    .idea
        --PyCharm internal files--
    Project_name
    |   stage1
    |   |   --user files--
    |   |   test
    |   |   |  tests.py 
    |   |   tests.py
    |   stage2
    |   |   --user files--
    |   |   test
    |   |   |  tests.py 
    |   |   tests.py
    |   ...
    |   stageN
    |   |   --user files--
    |   |   test
    |   |   |  tests.py 
    |   |   tests.py
    requirements.txt
```

As you can see, the project is divided into stages. Each stage is a separate module and does not overlap with other stages in any way. The `module_name` folder is intended for the user to write his code to the project. The `tests.py` file is intended for writing tests to the project stage.

So, the initial setup for writing tests for a Python project is as follows (let's say you're writing tests for the Tic-Tac-Toe project):

```
PyCharm_project
    Tic-Tac-Toe
    |   stage1
    |   |   game.py
    |   |   test
    |   |   |   tests.py 
    |   |   tests.py
    requirements.txt
```

The file `game.py` can contain some initial code for the student. They'll see it the first time they open the project. Usually, this file looks like this for a student when opening a project for the first time:

Or like this:
```python
print('Hello World!')
```

You **shall implement** the project stage in this file. Since you will have to check whether your tests work or not.

Below is an initial example of the `tests.py` file. Noice, that you don't need the user's file location at all - the library will find the main file across all user's files automatically.

```python
from hstest import CheckResult, StageTest, dynamic_test


class TicTacToeTest(StageTest):
    @dynamic_test
    def test(self):
        return CheckResult.correct()


if __name__ == '__main__':
    TicTacToeTest().run_tests()
```

As you can see, there's a class here inherited from the `StageTest` class. You need to implement two methods marked with `@dynamic_test`. We will discuss how to do this in the following sections. The tests are started by creating an instance of the class and calling the `run_tests` method. If you run the `tests.py` file, the library will test your `game.py` file on the written tests.