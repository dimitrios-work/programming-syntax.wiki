##ruby
```
begin
  1/0
rescue ZeroDivisionError => e
  puts("back to school for you")
  puts(e)
end

def excepter(val)
  begin
    raise ArgumentError, "do not enter 1" unless val != 1
    puts 10/val
  rescue ArgumentError => e
    puts "don't use 1 !!"
    puts e
  rescue ZeroDivisionError => e
    puts "back to school for you"
    puts e
  end
end

> excepter 3
  3

> excepter 2
  5
> excepter 1
  don't use 1 !!
  do not enter 1
> excepter 0
  back to school for you
  divided by 0

```