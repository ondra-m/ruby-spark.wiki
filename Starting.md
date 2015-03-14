You can use Ruby Spark via interactive shell

```
$ ruby-spark pry
```

Or on existing project

```ruby
require 'ruby-spark'
Spark.start

Spark.sc # => context
```

If you want configure Spark first. See [configurations](#configuration) for more details.


```ruby
require 'ruby-spark'

Spark.load_lib(spark_home)
Spark.config do
  set_app_name "RubySpark"
  set 'spark.ruby.batch_size', 100
  set 'spark.ruby.serializer', 'oj'
end
Spark.start

Spark.sc # => context
```
