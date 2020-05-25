
write a function that will take a string with 1-4 characters. ASCII encode them, pad the result to 4 bytes, and then scrambles the resulting bits in the following format. you may not treat any of the binary numbers as strings.

Encoding:

ABCDEFGH IJKLMNOP QRSTUVWX YZABCDEF

## Solution

* Set up testing environment for testing small chunks of the code as we go
```
npm init -y
npm i jest eslint
```
* jest is a testing framework, eslint is for cleaning up our code
* editing package.json as follows so that the tests are run when code changes:
```
{
  "name": "hard_code_challenge_kyle",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "directories": {
    "test": "test"
  },
  "dependencies": {
    "eslint": "^7.1.0",
    "jest": "^26.0.1"
  },
  "devDependencies": {},
  "scripts": {
    "test": "jest - --watchAll"
  },
  "repository": {
    "type": "git",
    "url": "git+https://github.com/evantk91/cs-code-challenge-kyle.git"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "bugs": {
    "url": "https://github.com/evantk91/cs-code-challenge-kyle/issues"
  },
  "homepage": "https://github.com/evantk91/cs-code-challenge-kyle#readme"
}
```