##ruby
```
x=0
loop do
  x+=1
  next if x % 2 != 0
  puts(x)
  break if x > 25
end

x=0
y=0
times=0
while times < 15
  times+=1
  y = rand(300)
  x += 1 if y % 2 == 0
  next if y % 2 != 0
  break if x > 5
  puts(y)
end

until times > 14
  times+=1
  y = rand(300)
  x += 1 if y % 2 == 0
  next if y % 2 != 0
  break if x > 5
  puts(y)
end

(0..14).each do |times|  //can't escape with next/break, can be (0..14).each {
                         // .. .... ... } , instead of do/end
  y = rand(300)
  x += 1 if y % 2 == 0
  puts(y)
end

for times in 0..14
  y = rand(300)
  x +=1 if y % 2 == 0
  puts y
end
```