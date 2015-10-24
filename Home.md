#ifs and butts:

##ruby:
    if a > 5
        puts "1"
        puts "2"
    elsif
        puts "3"
        puts "4"
    else
        puts "5"
        puts "6"
    end

    ternary:
        print “The variable is ” + (var == 10 ? “10” : “Not 10”)
        a="trolley"; puts (a =~ /.*ll.*/ ? "ahem" : "blah")

##java (curly braces not needed for 1liners):
    if (a>5) {
        println("yolo")
    } else {
        println("yala")
    };

    ternary:
        System.out.println( a==0 ? "yolo" : "yala");       
        String b="trolley";   System.out.println(Pattern.matches(".*ll.*", b) ? "yey!" : "nay!");


##scala (curly braces not needed for 1liners):
    if (true) {
        println("yolo")
    } else {
        println("blah")
    }

    ternary (.. kind of):
        println (if (i > 4) "yey!" else "nay!")
        val regexer = """.*ll.*""".r ; b match { case regexer => s"yay!"}
              
