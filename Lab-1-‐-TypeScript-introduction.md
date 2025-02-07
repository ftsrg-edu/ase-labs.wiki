TODO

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