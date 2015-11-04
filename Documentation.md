#The Stack
ಠ_ಠ is stack-based. If you're unfamiliar with stack-based programming, this language is a good place to start.

Imagine the stack as a list. In stack-based programming, the code depends on the stack for values to perform operations on. For example: instead of doing `5 + 6`, stack-based programming would do something like `push 5 to the stack, push 6 to the stack, and add the top two numbers in the stack` - or, more concisely, `5 6 +`.

#Line-Jumping
In addition to having a stack, ಠ_ಠ has a feature to jump to lines. This is done through conditional if-else statements. This feature is sort of like a `lbl-goto` feature in BASIC, but `lbl` is replaced by line numbers.

#Syntax
```
ಠasdfasdfasdfಠ # note how every line is wrapped with ಠ
ಠ_ಠ # newlines are added for every command
ಠ+ಠ # at the end of the program, the stack's last value is printed
# NOTE: there are no comments allowed - if you want to run this program properly, delete these comments!
```
Here are all reserved chars: ```ಠ+-*/%_|$~`"()=>[\?@^!```. Anything inside ಠ's that is not reserved will be