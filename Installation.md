Add this line to your application's Gemfile:

```ruby
gem 'ruby-spark'
```

And then execute:

```
$ bundle
```

Or install it yourself as:

```
$ gem install ruby-spark
```

### Install Apache Spark

To install latest supported Spark. Project is build by [SBT](/ondra-m/ruby-spark/blob/master/ext/spark/build.sbt).

```
$ ruby-spark build
```

More options ([default versions here](/ondra-m/ruby-spark/blob/master/lib/spark/build.rb)).

```
$ ruby-spark build --hadoop-version HADOOP_VERSION \
                   --spark-home TARGET_DIRECTORY \
                   --spark-core CORE_VERSION \
                   --spark-version SPARK_VERSION \
                   --scala-version SCALA_VERSION
```