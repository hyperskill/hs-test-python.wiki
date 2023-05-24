# Table of contents
1. [Python](#python)
1. [Other languages](#other-languages)
    1. [Initial setup](#initial-setup)
    1. [Go](#go)
        1. [Project structure](#go-project-structure)
        1. [File templates](#go-file-templates)
    1. [JavaScript](#javascript)
        1. [Project structure](#javascript-project-structure)
        1. [File templates](#javascript-file-templates)
    1. [Bash](#bash)
        1. [Project structure](#bash-project-structure)
        1. [File templates](#bash-file-templates)

The `hs-test-python` library supports testing solutions written in different languages. Let's discuss how to create them.

# Python

The main language for checking solutions with the `hs-test-python` library is Python.

In this case, the project structure and initial templates are described in [file templates](https://github.com/hyperskill/hs-test-python/wiki/Initial-setup#file-templates) section.

# Other languages

## Initial setup

When creating a project with a solution intended to be not in Python, you still need to create the project in JetBrains Academy using `Type: Hyperskill Python`. The contents of `Description` will not be shown anywhere, so don't worry about that.

<img src="https://sun9-27.userapi.com/impg/kvbxawdNJmemGUFGxzwKr7w66-3fQZOANJkddg/X9yu48cgJos.jpg?size=722x454&quality=96&sign=f9f596ad3d8c938b14c36f02cd7c851a&type=album" width="700">

The reason you have to choose `Type: Hyperskill Python` is that in this case JetBrains Academy plugin upon clicking `Check` will run Python tests locally (because it knows that it totally can check Python projects locally). The `hs-test-python` however, will see no files with extension `.py` and will run other files based on the file extension.

After creating a JetBrains Academy project, you need to create `requirements.txt` [file templates](https://github.com/hyperskill/hs-test-python/wiki/Initial-setup#file-templates) and following sections. This will ensure that Python tests will run correctly.

## Go

### Go project structure

In case of `Go`, you can just place `.go` files right in the root of the stage. It will be the initial template for the project.

After creating tests and Go solution, you can test it using the button `Check` in the `Task` section of JetBrains Academy plugin. Additionally, you can open the tests and click on the green triangle to run tests explicitly without JetBrains Academy plugin.

**Note**: To run tests properly, you need the command `go` to be executable in the command line (in your path). `hs-test-python` will run exactly this command to run the user's solution.

After that, you should end up with the following file structure:

<img src="https://sun9-88.userapi.com/impg/i1fKB0ITOkTywxtp51GABLWRHAy6zAv9z9Uy7w/OeFj964LNUE.jpg?size=706x287&quality=96&sign=efff02f1d158bb2b4a5af7ceaa85b063&type=album" width="700">

### Go file templates

You can create the initial file with the following content:

```go
package main

func main() {
    // write your code here
}
```

## JavaScript

### JavaScript project structure

In case of `JavaScript`,  you can just place one or multiple `.js` files right in the root of the stage. It will be the initial template for the project.

You should create dependencies file named `package.json` in the root of the project with the following content:
```json
{
  "devDependencies": {
    "sync-input": "https://github.com/hyperskill/sync-input/archive/release.tar.gz"
  }
}
```

The reason for this dependency is that `NodeJS` doesn't have `input()` command like Python or `System.in` like Java, so this dependency adds support for such functionality. There's [separate repository](https://github.com/hyperskill/sync-input/) for this dependency, it's tiny dependency.

You can add additional dependencies here if you want the users to be able to use them in their solution, just remember that with additional dependencies users will not be able to solve the project in a web-interface on Hyperskill since only `sync-input` is installed there. 

After creating this file, IDEA will suggest you to run `npm install`, you should do that.

<img src="https://sun9-49.userapi.com/impg/9Lku5eT9qCaFf66UIW_CtMXCoRcypsih1G9O2g/73Bxz3M4GW4.jpg?size=948x223&quality=96&sign=bce7bcc30bf75857e9c7296e27fb7e92&type=album" width="400">

After creating tests and JavaScrint solution, you can test it using the button `Check` in the `Task` section of JetBrains Academy plugin. Additionally, you can open the tests and click on the green triangle to run tests explicitly without JetBrains Academy plugin.

**Note**: To run tests properly, you need the command `node` to be executable in the command line (in your path). `hs-test-python` will run exactly this command to run the user's solution.

After all of that, you should end up with the following file structure:

<img src="https://sun9-28.userapi.com/impg/rJwO4mpuaToW0K10Dlsth7-uHoedQvJGGacryA/VIYv7Q9GUHs.jpg?size=840x346&quality=96&sign=d44069938eaec616337aaa84d0ecc5a0&type=album" width="700">

### JavaScript file templates

You can create the initial file with the following content. Since `sync-input` is an additional dependency, you can leave the comment explaining what it's doing and how to use it. You can remove the line `// You will need this in the following stages` if the user is required to input some data already in the first stage.

```js
// Use "input()" to input a line from the user
// Use "input(str)" to print some text before requesting input
// You will need this in the following stages
const input = require('sync-input')

console.log("Hello, World!")
```

## Bash

### Bash project structure

In case of `Bash`, you don't need `src` folder - you can just place `.sh` files right in the root of the stage. It will be the initial template for the project.

After creating tests and Bash solution, you can test it using the button `Check` in the `Task` section of JetBrains Academy plugin. Additionally, you can open the tests and click on the green triangle to run tests explicitly without JetBrains Academy plugin.

**Note**: To run tests properly, you need the command `bash` to be executable in the command line (in your path). `hs-test-python` will run exactly this command to run the user's solution. If you're on Windows, you need `WSL2` to be installed. However, users that will try to solve the project don't need to meet such requirements because when completing such Bash project on Hyperskill, JetBrains Academy will send the solution to be checked on Hyperskill side. But for development, you need to have `bash` locally.

After that, you should end up with the following file structure:

<img src="https://sun9-59.userapi.com/impg/aZBBASLMRVo8cpEbjwVgoXmrVL0t91F5rDoLkw/GfE53AAO1-c.jpg?size=681x289&quality=96&sign=beb5c5ff8c2948638fbdbe283e6a1a8a&type=album" width="700">

### Bash file templates

You can create the initial file with the following content:

```sh
echo Hello, World!
```