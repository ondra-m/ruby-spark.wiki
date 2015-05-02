## Mesos

First make sure that Spark works on Mesos by this guide http://spark.apache.org/docs/latest/running-on-mesos.html.

If everythink is working you need to set `spark.executor.extraClassPath`. The value must include path to RubySpark java classes and must be accessible on every computing node. By default is set to local filesystem. You can get path with

```bash
$ ruby-spark ruby_spark_jar
```

or

```ruby
Spark.ruby_spark_jar
```

Configuration can look like this:

```ruby
Spark.config do
  set 'spark.master', 'mesos://localhost:5050'
  set 'spark.executor.uri', 'http://localhost/spark.tgz'
  set 'spark.executor.extraClassPath', 'http://localhost/ruby-spark.jar'
end
```

Also take a look on [configuration](https://github.com/ondra-m/ruby-spark/wiki/Configuration) to key `spark.ruby.executor.command` if you are using rbenv or rvm. In that case you should add:

```ruby
Spark.config.set(
  'spark.ruby.executor.command',
  %{bash --norc -i -c "export HOME=/home/user; cd; source .bashrc; %s"}
)
```