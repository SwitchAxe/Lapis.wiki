# Context and information
All the functions must be put in a `procedures.rb` file in `~/.config/lapis/`, the Lapis shell prompt must be put in `~/.config/lapis/config.rb`.  
All the following functions, both prompts and the rest, can be written using Lapis features such as program calls and program pipes.
# prompts
## Sofia's first Lapis prompt
```ruby
def prompt ()
  user = ENV['USER']
  host = ENV['HOSTNAME']
  "#{user}@#{host} => "
end
```

# Directory navigation/listing functions and more
## cd
This procedure implements the common `cd` shell builtin, with the extra feature of being able to pass an optional block to it, in which case the directory change will only affect the block.
```ruby
def cd(str)
  if block_given? then
    result = ""
    Dir.chdir(str) { result = yield }
    return result
  end
  Dir.chdir(str)
  nil
end
```
### Example usage
![immagine](https://github.com/SwitchAxe/Lapis/assets/75943257/5715ea34-d769-43f2-95f3-48a2a7928d33)

## rbfind
this is just a `ls` decoration that automatically creates a Ruby array ready to be processed.
```ruby
# finds all files matching 'str' recursively or,
# when 'str' is missing, finds *all* files, recursively.
def rbfind (str = nil)
  files = Dir.glob("**/*", File::FNM_DOTMATCH)
  if str != nil then
    return files.filter {|s| /#{Regexp.quote(str)}/.match? s}
  end
  files
end
```
### Example usage
![immagine](https://github.com/SwitchAxe/Lapis/assets/75943257/ea22c531-e609-4e28-9a11-bd605ca74a8f)


# Program execution functions
## lfg
Lapis by default doesn't allow foreground processes ever. A simple Ruby function comes to the rescue:
```ruby
# lfg = Lapis ForeGround.
def lfg(pname, *pargs)
  pid = spawn(pname, *pargs)
  Process.wait pid
  nil
end
```
### Example usage
![immagine](https://github.com/SwitchAxe/Lapis/assets/75943257/53dc24c3-d06f-4fcb-b59c-e73c125ecf17)

