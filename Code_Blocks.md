## Code_Blocks
Markdown wraps code blocks in pre-formatted tags to preserve indentation in your code blocks. To create a code block, indent the entire block by at least 4 spaces or one tab. Markdown will strip the extra indentation you’ve added to the code block.

### Example
To create inline spans of code, simply wrap the code in backticks ( \` code\` ).  
Markdown will turn \` var a = 1\`  into `var a = 1`.

***
Indented 4 spaces

    array = {"Lua", "Tutorial"}
    
    for key,value in ipairs(array) 
    do
    print(key, value)
    end

***
3 back ticks ```
```
array = {"Lua", "Tutorial"}
    
for key,value in ipairs(array) 
do
print(key, value)
end 
```

***
3 back ticks ``` and Indented 4 spaces
```
    array = {"Lua", "Tutorial"}
    
    for key,value in ipairs(array) 
    do
    print(key, value)
    end 
```
[back](https://github.com/klanphear/Edit-wiki/wiki/Learn)