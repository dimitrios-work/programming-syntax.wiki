##ruby
```
x=0
y=0
times=0
loop do
  x+=1
  x % 2 != 0 ? next : puts(x)
  break if x > 25
end

x=0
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

##scala (no breaks(*) or continues, use methods, comprehensions with guards etc
             *: actually there is a break since 2.8? Implemented using exceptions)
```
val rand = scala.util.Random
var y = 0
var x = 0
var times = 0

while (x<15) {
  println(x)
  x+=1
}

do {
  println(x)
  x+=1
} while (x<15)

for (times <- 0 until 15) {
  y = rand.nextInt(300)
  x = if (y % 2 == 0) x+1 
  println(y)
}

for (x <- 1 to 10
  if (x%2 == 0) 
) yield x*4

```