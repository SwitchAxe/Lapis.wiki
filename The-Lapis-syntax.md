# Introduction
The Lapis syntax tries to be as much compatible with Ruby as possible. Lapis code feels almost exactly like Ruby, since programs are visually just functions chained as if they were methods (this is actually the exact way pipes are implemented in Lapis).  
Despite my best effort, as of now Lapis differs from Ruby in a few more or less major ways. This page attempts to document all known problems with the current Lapis syntax.  
Not all of these can/will be fixed, but most of these are here just because the project is in a very alpha stage.

# Program pipes
Lapis program pipes require the method call operator (the `.`) to be separated from the first element of the pipe to work.
This is only for programs. Functions are unaffected, including user-defined functions.  
The aforementioned problem is a bug and will be fixed.
## Examples (working behavior)
![immagine](https://github.com/SwitchAxe/Lapis/assets/75943257/108ca01b-1cb5-4cdc-91f8-5fae8005a202)

## Examples (broken behavior)
![immagine](https://github.com/SwitchAxe/Lapis/assets/75943257/31eef4ff-4a75-4525-b107-d011cd304955)
![immagine](https://github.com/SwitchAxe/Lapis/assets/75943257/7c23a8d8-da22-4b7a-a1e4-fef9265a0188)

# Unary minus
Since most UNIX-style programs use `-` and `--` as program argument prefixes, in Lapis the unary `-` operator, which normally negates an integer, has a different semantics, illustrated in the following example.
![immagine](https://github.com/SwitchAxe/Lapis/assets/75943257/bad2e6a8-5ca7-497a-86f3-f69279d1f036)  
### Note
The unary minus semantics will not be adjusted.

# Is it a variable or a flag?
In Lapis, anything that looks like a variable is checked internally to see if it's defined as such. If it's not, it's treated like a program argument, i.e. a bareword.
## Example (using a defined variable)
![immagine](https://github.com/SwitchAxe/Lapis/assets/75943257/ec0f04e6-2c72-4623-b92a-5d5950ec37bf)

## Example (using a function parameter)
![immagine](https://github.com/SwitchAxe/Lapis/assets/75943257/eb48dd0c-a9e1-4166-a26d-dface04ed0e8)

## Example (broken behavior)
However, trying to pass a variable to `grep_fn` as defined above fails. This is an bug and will be fixed.
![immagine](https://github.com/SwitchAxe/Lapis/assets/75943257/b657452b-874a-4d45-99ba-452b1ad282f3)
