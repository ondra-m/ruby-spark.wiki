There are 3 way to configure ruby-spark and spark. Configuration can be changed before creating context. After that config is read-only.

- [Default configuration](/ondra-m/ruby-spark/blob/master/lib/spark/config.rb)

### By environment variable

```bash
SPARK_RUBY_SERIALIZER="oj" bin/ruby-spark pry
```

### By configuration

This muts be done before starting.

```ruby
Spark.config do
  set_app_name "RubySpark"
  set_master "local[*]"
  set 'spark.ruby.batch_size', 100
  set 'spark.ruby.serializer', 'oj'
end

Spark.config.set('spark.ruby.batch_size', 100)
```

### During data uploading

```ruby
$sc.parallelize(1..10, 3, serializer: "oj")
```

### Ruby configuration in Spark

<table>
<thead>
  <tr>
    <th>Key</th>
    <th>Default value</th>
    <th>Description</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>spark.ruby.worker_type</td>
    <td><i>depend on system</i></td>
    <td>
      Type of workers.
      <br>
      <b>process</b>: new workers are created by fork function<br>
      <b>thread</b>: worker is represented as thread<br>
      <b>simple</b>: new workers are created by opening new script
    </td>
  </tr>
  <tr>
    <td>spark.ruby.worker_arguments</td>
    <td><i>depend on system</i></td>
    <td>Arguments which will be passed to ruby command</td>
  </tr>
  <tr>
    <td>spark.ruby.parallelize_strategy</td>
    <td>inplace</td>
    <td>
      What happen with Array during parallelize method
      <br>
      <b>inplace</b>: an array is converted using choosen serializer<br>
      <b>deep_copy</b>: and array is cloned first to prevent changin the original data
    </td>
  </tr>
  <tr>
    <td>spark.ruby.serializer</td>
    <td>marshal</td>
    <td>
      Default serializer
      <br>
      <b>marshal</b>: ruby's default (slowest)
      <b>oj</b>: faster than marshal but doesn't work on jruby<br>
      <b>message_pack</b>: fastest but cannot serialize large numbers and some objects
    </td>
  </tr>
  <tr>
    <td>spark.ruby.batch_size</td>
    <td>1024</td>
    <td>Number of items which will be serialized and send as one item</td>
  </tr>
</tbody>
</table>
