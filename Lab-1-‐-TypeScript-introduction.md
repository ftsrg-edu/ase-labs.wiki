TODO

### Check the environment

First, let us verify that a Node 20 compatible environment and NPM 11 is installed.

While the latest long-term support version of Node is Node 22, we'll stick to Node 20, because this is the version used by VSCode for executing extension. In the next lab, we'll develop a VSCode extension ourselves, so it is important to use a compatible Node version and avoid using APIs not available in the VSCode runtime.

<pre>
$ <b>node --version</b>
v20.18.1
$ <b>npm --version</b>
11.1.0
</pre>

<details>
<summary>Instructions for installing Node and NPM (not needed in the VM)</summary>

If you're working on your own computer without the course virtual machine, you may use [nvm](https://github.com/nvm-sh/nvm) to install Node 20.18.1. Afterwards, you can upgrade NPM to the latest version with the command

```sh
npm install -g npm
```

The `-g` flag signifies that `npm` should be upgraded _globally_ and not just for a particular project.

</details>

### Creating an NPM package

You'll need to create a `package.json` file to manage the dependencies and development dependencies of your project. NPM can help you if you issue the `npm init` command in the directory where you want your new package.

The example below creates a new directory called `ase-example` and creates a `package.json` for an NPM package with the same name inside. Take a look at the information NPM asks for (user input is highlighted in **bold**) and the resulting `package.json` file.

To enable the use of ES modules, we set `"type": "module"`. This will make Node interpret plain `.js` files as EM modules instead of CommonJS scripts.

<pre>
$ <b>mkdir ase-example</b>
$ <b>cd ase-example</b>
$ <b>npm init</b>
This utility will walk you through creating a package.json file.
It only covers the most common items, and tries to guess sensible defaults.

See `npm help init` for definitive documentation on these fields
and exactly what they do.

Use `npm install <pkg>` afterwards to install a package and
save it as a dependency in the package.json file.

Press ^C at any time to quit.
package name: (meres) <b>ase-example</b>
version: (1.0.0) 
description: <b>An example package</b>
entry point: (index.js) 
test command: 
git repository: 
keywords: 
author: 
license: (ISC) <b>UNLICENSED</b>
type: (commonjs) <b>module</b>
About to write to /home/meres/ase-example/package.json:

{
  "name": "ase-example",
  "version": "1.0.0",
  "description": "An example package",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "",
  "license": "UNLICENSED",
  "type": "module"
}


Is this OK? (yes) <b>yes</b>
</pre>

> [!WARNING]
> NPM uses `"license": "UNLICENSED"` in `package.json` to denote packages that are [_not_ available under an open-source license](https://docs.npmjs.com/cli/v11/configuring-npm/package-json#license). Do not confuse this with the [The Unlicense](https://spdx.org/licenses/Unlicense.html), which dedicates all code to the public domain.