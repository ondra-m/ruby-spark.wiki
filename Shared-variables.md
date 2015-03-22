## Broadcast

Broadcast a read-only variable

```ruby
# New broadcast with ID=1
broadcast1 = $sc.broadcast('a', 1)

# New broadcast with ID=2
broadcast2 = $sc.broadcast('b', 2)

# New broadcast
broadcast3 = $sc.broadcast([1,2,3])
broadcast3.id # => 3

func = Proc.new do |part, index|
  [
    Broadcast[1] * index,
    Broadcast[2] * index,
    Broadcast.get(3).reduce(:+)
  ]
end

rdd = $sc.parallelize(0..5, 4)
rdd = rdd.broadcast(broadcast1, broadcast2).broadcast(broadcast3)
rdd = rdd.map_partitions_with_index(func)
rdd.collect
```

## Accumulator

A shared variable that can be accumulated, i.e., has a commutative and associative "add"
operation. Worker tasks on a Spark cluster can add values to an Accumulator with the `+=`
operator, but only the driver program is allowed to access its value, using value.
Updates from the workers get propagated automatically to the driver program.

There can be a little delay of synchronization (stage is done but accumulator is not yet updated) because of this problem http://stackoverflow.com/questions/28560133/ruby-server-java-scala-client-deadlock.

```ruby
accum1 = $sc.accumulator(1)
accum2 = $sc.accumulator(2, :*, 1)
accum3 = $sc.accumulator(3, lambda{|max, val| val > max ? val : max})

accum1 += 1

accum2.add(2)
accum2.add(2)
accum2.add(2)

accum3.add(9)
accum3.add(6)
accum3.add(7)

accum1.value # => 2
accum2.value # => 16
accum3.value # => 9

func = Proc.new do |_, index|
  accum1.add(1)
  accum2.add(2)
  accum3.add(index * 10)
end

rdd = $sc.parallelize(0..4, 4)
rdd = rdd.bind(accum1: accum1, accum2: accum2, accum3: accum3)
rdd = rdd.map_partitions_with_index(func)
rdd.collect

accum1.value # => 6
accum2.value # => 256
accum3.value # => 30
```
