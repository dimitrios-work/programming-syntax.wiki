#ruby
```
class Test1

@@class_var1
@@class_var2

attr_reader :instance_var2, :instance_var3
attr_writer :instance_var3
attr_accessor :instance_var4

  def initialize(var=9)
    @instance_var2=var
    puts "constructor"
    puts "@instance_var2 = " + @instance_var2.to_s
  end

  def method1
    puts "method1"
  end

  def setter1(var)
    @instance_var1=var
  end

  def getter1()
    return(@instance_var1)
  end

  def var=(var)
    @instance_var1=var
  end

  def set_class_var1=(var)
    @@class_var1=var
  end

  def get_class_var1
    return @@class_var1
  end
end


class Test2 < Test1

  def initialize(var=19)
    @instance_var2=var
    puts "constructor for Test2"
    puts "@instance_var2 = " + @instance_var2.to_s
  end

end
```