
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