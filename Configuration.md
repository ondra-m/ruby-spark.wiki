There are 3 way to configure ruby-spark and spark.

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
```

### During data uploading

```ruby
$sc.parallelize(1..10, 3, serializer: "oj")
```