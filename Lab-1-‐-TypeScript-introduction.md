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

## Task 1: Simple TypeScript application

### Creating an NPM package

You'll need to create a `package.json` file to manage the dependencies and development dependencies of your project. NPM can help you if you issue the `npm init` command in the directory where you want your new package.

The example below creates a new package in the directory called `lab-1` and creates a `package.json` for an NPM package with the same name inside. Take a look at the information NPM asks for (user input is highlighted in **bold**) and the resulting `package.json` file.

To enable the use of ES modules, we set `"type": "module"`. This will make Node interpret plain `.js` files as EM modules instead of CommonJS scripts.

<pre>
$ <b>cd lab-1</b>
$ <b>npm init</b>
This utility will walk you through creating a package.json file.
It only covers the most common items, and tries to guess sensible defaults.

See `npm help init` for definitive documentation on these fields
and exactly what they do.

Use `npm install <pkg>` afterwards to install a package and
save it as a dependency in the package.json file.

Press ^C at any time to quit.
package name: (meres) <b>lab-1</b>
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
  "name": "lab-1",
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
> NPM uses `"license": "UNLICENSED"` in `package.json` to denote packages that are [_not_ available under an open-source license](https://docs.npmjs.com/cli/v11/configuring-npm/package-json#license). Do not confuse this with [The Unlicense](https://spdx.org/licenses/Unlicense.html), which dedicates all code to the public domain.

### Setting up TypeScript

First, we'll need to install `typescript` as a [development dependency](https://docs.npmjs.com/cli/v11/configuring-npm/package-json#devdependencies). We also install the type information for the NodeJS 20 runtime, which lets TypeScript typecheck our use of built-in functions.

```sh
npm add -D typescript @types/node@20
```

Use the command `npx tsc --init` to create a new `tsconfig.json` file in your repository.

By default, the `tsconfig.json` file will compile your TypeScript to ECMAScript 2016 and CommonJS.
Since we're running on Node 20, we can update `tsconfig.json` to compile to ECMAScript 2023 and ES modules according to the [recommendations from TypeScript](https://github.com/microsoft/TypeScript/wiki/Node-Target-Mapping). We also enable emitting `.d.ts` [declaration files](https://www.typescriptlang.org/tsconfig/#declaration) and set the output directory to `"./dist"`.

```json
{
  "compilerOptions": {
    "target": "ES2023",
    "module": "Node16",
    "declaration": true,
    "outDir": "./dist/"
  }
}
```

### Writing type definitions

Take a look at the files `computer-engineering.json` and `electrical-engineering.json`, which contain synthetic data for testing an educational data management system.

In a new TypeScript module (e.g., `Student.ts`), create an interface or type declaration named `Student` to describe the data about students. Create additional types or interfaces as needed.

Some further information about the data:
* The overall JSON files describe JSON arrays of type `Student[]`.
* Each `Student` in the array has a name, student ID, and an array of grades.
* The grades array describes the courses taken by the student, including the semester, the name of the course, the number of credits, whether the student has earned a signature, and the grade (if any).
* The semester is described by a two-element array. The first element is the year, while the second element is always one of `"Spring"` and `"Fall"`.
* Students with no signatures will receive no grade.
* Students with a signature will receive an _integer_ grade between 1 and 5 (inclusive), or no grade at all if they don't attend any exams.

Try to incorporate as many of these requirements into the type definitions as possible! Which types should be exported from this module?

**CHECK:** Add the `Students.ts` file with the type declarations into the repository.

### Implementing pseudonymiziation

To complete this task, you'll need to install the [`nanoid` library](https://www.npmjs.com/package/nanoid) into your project for the generation of random identifiers.
It should be installed as a normal (not development) dependency, since we'll use it in the application itself:

```sh
npm install nanoid
```

Create a new file named `pseudonymize.ts` and implement a function to protect Personally Identifiable Information (PII) in the educational data. 
The file should export the following function:

```typescript
export default function pseudonymize<
  T extends { name: string; studentId: string },
>(data: readonly T[]): Omit<T, 'name'>[];
```

What is the meaning of this function signature?

**CHECK:** Implement this function and add it to your repository.

You may add new helper function to `pseudonymize.ts`, but you shouldn't export them.

### Implementing a CLI application

Create a new file called `index.ts` and implement a simple command-line application.

* The application should take 2 command-line arguments: the name of an _input JSON file_, and the name of the _output JSON file_.
* It should
  * read data from the _input JSON file_ (compliant with the types you defined in `Student.ts`),
  * pseudonymize them (using the function you defined in `pseudonymize.ts`), then
  * write the results to the _output JSON file_, overwriting it if it already exists.
* Use asynchronous I/O and `await` whenever possible (see the functions defined in [`node:fs/promises`](https://nodejs.org/docs/latest-v20.x/api/fs.html#promises-api)).
* Make sure to format the output JSON to be human-readable.

To aid you, here is a skeleton for the application:

```typescript
import { readFile, writeFile } from 'node:fs/promises';

import type { Student } from './Student.js';
import pseudonymize from './pseudonymize.js';

if (process.argv.length !== 4) {
  console.error('Usage: node dist/index.js <INPUT-FILE> <OUTPUT-FILE>');
  process.exit(1);
}

// TODO Implement asynchonous I/O and pseudonymiziation.
```

Why do we require `process.argv.length === 4` to take 2 arguments?

Why do the imports have a `.js` suffix instead of `.ts`?

**CHECK:** Implement the rest of the application and add it to your repository.

### Running TypeScript

In order to make our application runnable, we have to use TypeScript to transpile our `.ts` files to `.js`. 

Let's add a command to the `"scripts"` section of your `package.json`:

```json
{
  "scripts": {
    "typecheck": "tsc"
  }
}
```

Now you can run the command `npm run typecheck` to let TypeScript process your source files.

Take a look at the contents of the `dist/` directory. What is the role of `.d.ts` and `.js` files?

**CHECK:** Run your application with `node dist/index.js computer-engineering.json computer-engineering-pseudo.json` to pseudonymize the data of the Computer Engineering students and add the output JSON file to your repository.

### Bundling the application

The output of TypeScript contains an explicit import of the dependency `nanoid` in `dist/pseudonymize.js`. This means your application can only be run after installing the dependencies with to the `node_modules` directory by issuing the command `npm install` or `npm install --production`.

To avoid having to install dependencies separately, we can use a _bundler_ to merge source files and dependencies into a single `.js` file. In this course, we'll use [ESBuild](https://esbuild.github.io/) as a bundler.

To start, let's install ESBuild as an NPM development dependency:

```sh
npm install -D esbuild
```

Save the following script as `esbuild.mjs`. It is based on the ESBuild setup for the [Langium](https://langium.org/) DSL engineering framework that we'll use on the next lab.


```javascript
//@ts-check
import * as esbuild from 'esbuild';

const watch = process.argv.includes('--watch');
const minify = process.argv.includes('--minify');

const ctx = await esbuild.context({
  entryPoints: ['index.ts'],
  outdir: 'dist',
  bundle: true,
  target: 'ES2023',
  format: 'esm',
  loader: { '.ts': 'ts' },
  platform: 'node',
  sourcemap: !minify,
  minify,
});

if (watch) {
  await ctx.watch();
} else {
  await ctx.rebuild();
  ctx.dispose();
}
```

We define a single _entry point_ for the application, `main.ts`. ESBuild will compile

Also modify `tsconfig.js` to prevent TypeScript from outputting JavaScript code, since from now on, this will be ESBuild's job,
We'll still keep `.d.ts` files to preserve type information.

```json
{
  "compilerOptions": {
    "emitDeclarationOnly": true
  }
}
```

Let us add a new script to `package.json` to invoke ESBuild:

```json
{
  "scripts": {
    "build": "node esbuild.mjs"
  }
}
```

To try out the new workflow, remove all the files in `dist/` and run `npm run build`.

**CHECK:** Write your observations to your documentation about the following questions:
* What can you see in the `dist/index.js` file?
* What could be the role of `dist/index.js.map`?
* Try passing the `--minimize` argument (i.e., `npm run build -- --minify`). How does `dist/index.js` change?
* What happens if you run `npm run build -- --watch` in the background, then edit your source files?
* How did the behavior of `npm run typecheck` change?

### Static analysis

Since JavaScript may have lots of surprising behaviors (e.g., `==` vs `===`), it is often useful to use static analysis to ensure that our code is of high quality.

In this task, we'll use ESLint for static analysis. Your may install it as

```sh
npm install -D eslint
```

Now you may run

```sh
npx eslint --init
```

to create a new ESLint configuration. Select the following options:

<pre>
✔ How would you like to use ESLint? · <b>problems</b>
✔ What type of modules does your project use? · <b>esm</b>
✔ Which framework does your project use? · <b>none</b>
✔ Does your project use TypeScript? · <b>typescript</b>
✔ Where does your code run? · <b>node</b>
✔ Would you like to install them now? · No / <b>Yes</b>
✔ Which package manager do you want to use? · <b>npm</b>
</pre>

Now go ahead and follow the instructions for enabling [Linting with Type Information](https://typescript-eslint.io/getting-started/typed-linting/) from the ESLint documentation.

You will replace your ESLint configuration in `eslint.config.js` with something like this:

```javascript
import path from 'node:path';
import { fileURLToPath } from 'node:url';

import globals from 'globals';
import pluginJs from '@eslint/js';
import tseslint from 'typescript-eslint';

export default tseslint.config(
  { files: ['**/*.{js,mjs,cjs,ts}'] },
  { ignores: ['dist/', 'node_modules/'] },
  { languageOptions: { globals: globals.node } },
  pluginJs.configs.recommended,
  tseslint.configs.recommendedTypeChecked,
  {
    languageOptions: {
      parserOptions: {
        projectService: true,
        tsconfigRootDir: path.dirname(fileURLToPath(import.meta.url)),
      },
    },
  },
);
```

Let us add a new script to `package.json` to invoke ESLint:

```json
{
  "scripts": {
    "lint": "eslint"
  }
}
```

If you run `npm run lint` now, ESLint will complain about some files in your project not being covered by `tsconfig.json`. We can adjust `tsconfig.json` to get rid of these warning as follows:

```json
{
  "compilerOptions": {
    "allowJs": true,
    "checkJs": true,
  },
  "include": ["**/*.ts", "**/*.js", "**/*.cjs", "**/*.mjs"],
  "exclude": ["./dist", "./node_modules"]
}
```

Run `npm run lint` to analyze your project. You can also select the _ESLint: Restart ESLint Server_ from the VSCode command palette (Ctrl+Shift+P) to display warnings and errors in your editor.

**CHECK:** Fix all the warnings and errors in your project and commit the changes to your repository. What was the reason for the errors?
