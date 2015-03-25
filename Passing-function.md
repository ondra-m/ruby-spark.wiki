Serializating method and passing them to other process is difficult on Ruby. For example you cannot do something like this.

```ruby
proc = Proc.new do |x|
 x * 2
end

Marshal.dump(proc)
```

Proc and Method are serialized as string using [Sourcify](https://github.com/ngty/sourcify) library. Other problem is that the library does not support closures. Howwver there is small workaround by using `.bind` method.

```
number = 3
proc = lambda{|x| x * number}

proc.to_source # => "proc { |x| (x * number) }"
```



### You can send a function to worker in 4 way

#### As String

```ruby
rdd.map('lambda{|x| x * 2}')
```

#### As Proc

The same as example above. However not all Proc can be transfered.

```ruby
rdd.map(lambda{|x| x * 2})

# This won't work
rdd.map(lambda{|x| x * 2}).map(lambda{|x| x * 2})
```

#### As Symbol

```ruby
rdd.map(:to_s)
```

#### As Method

```ruby
def multiple(x)
 x * 2
end

rdd.map(method(:multiple))
```
