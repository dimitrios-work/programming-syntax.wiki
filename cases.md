##ruby
```
case mah_case
when "1", "one"
  puts "one"
when "2", "two"
  puts "two"
else
  puts "huh?"
end
```

##scala
```
val two ="2"
val result = switchable match {
  case "1" | "one" => "one"
  case `two` => "two" //back-ticked variables get compared. First non 
                      //back-ticked var is used as the catch-all case 
  case three => { "3"
    println("three: " + three)
  }   //case three => "3" will just assign "3" to three and result 
      //will be empty
  case _ => "zomg" //catch-all case, in this scenario we'll get: 
                   //warning: unreachable code due to variable pattern 
                   //'three' on line xx
}
println("result: " + result)


for lols:
def getClassAsString(x: Any):String = x match {
  case s: String => s + " is a String"
  case i: Int => "Int"
  case f: Float => "Float"
  case l: List[_] => "List"
  case p: Person => "Person"
  case _ => "Unknown"
}
```

##java
```
        switch (month.toLowerCase()) {
            case "january":
                monthNumber = 1;
                break;
            case "february":
                monthNumber = 2;
                break;
            default: 
                monthNumber = 0;
                break;
        }
```