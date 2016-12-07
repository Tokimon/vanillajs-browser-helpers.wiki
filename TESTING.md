Testing is performed on multiple browsers via [Mocha](https://mochajs.org/)/[Chai](http://chaijs.com/)
and [Karma](https://karma-runner.github.io/1.0/)

## Prepare project for testing

To test the project download via GIT:

```
git pull https://github.com/Tokimon/vanillajs-browser-helpers.git
```

Run the install:

```
npm install
```

Build the polyfills needed:

```
npm run polyfills
```

## Running the tests

Run the test:

```
npm test
```

Since there are a lot of files to test on several different browser platforms the
tests can be customized via CLI parameters:

- `--test/-t`: The name of the file(s) you want to execute (eg.`-t append` => 'tests/append.spec.js')
- `--browser/-b`: The name of the browser (in lowercase) you want to execute tests in
(eg. `-b firefox`) - currenty limited to: `chrome`, `firefox`, (ie) `edge`, `ie` (ie 11), `ie10`, `ie9`
- `--root/-r`: The root path from where to find the 'tests' directory - choices limited
to `.` (project root) and `cjs` (ie. 'cjs' => 'cjs/tests')
- `--simple/-s`: Use the 'progress' reporter instead of the default 'spec'
- `--coverage/-c`: Activate coverage report (Istanbul)
- `--help/-h`: Show this description

**Note**

Due to the way Karma reads the CLI arguments, unfortunately it is necessary to define
multiple value as separate parameters instead of one list:

*Won't work*
```
npm test -- -t append addClass -b firefox chrome
```

*Has to be written like this*
```
npm test -- -t append -t addClass -b firefox -b chrome
```

### Test examples

*Running all tests in all browsers*
```
npm test
```

*Running all tests in a specific browser*
```
npm test -- -b firefox
```

*Running a specific tests in a specific browser*
```
npm test -- -b firefox -t append
```

*Running a specific tests in multiple browsers*
```
npm test -- -b firefox -b chrome -t append
```

*Running multiple tests in multiple browsers*
```
npm test -- -b firefox -b chrome -t append -t prepend
```

*Running with coverage report*
```
npm test -- -c

# With specific browser and test
npm test -- -cb firefox -t append
```

*Running with the simple progress report*
```
npm test -- -s

# With specific browser and test and coverage
npm test -- -scb firefox -t append
```

## Debugging

As the files are prebuild (and transpiled on IE browsers) debugging can be a tad hard,
so the `spec` task has been included which compiles all the test files into the 'specs' folder.
In that way you can inspect the files as they are actually built at the time of testing:

```
npm run spec
```

**CLI parameters**

- `--modern/-m`: Don't transpile the files with Babel (files are just combined) - Files are not transpiled in test phase when no IE browser has been chosen (aka only modern browsers).
- `--instrument/-i`: Instrument the code with Istanbul.
- `--root/-r`: Same as in [test](#running-the-tests) and it builds the CJS tests in the 'spec/cjs' directory.
- `--help/-h`: Show this description

### SPEC build examples

*Transpiled**
```
npm run spec
```

*Transpiled with instrumentation*
```
npm run spec -- -i
```

*Non transpiled*
```
npm run spec -- -m
```

*Non transpiled with instrumentation*
```
npm run spec -- -mi
```

*CJS spec files*
```
npm run spec -- -r cjs
```

*CJS spec files not transpiled with instrumentation*
```
npm run spec -- -mir cjs
```
