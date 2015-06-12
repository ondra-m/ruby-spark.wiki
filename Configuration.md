There are several ways how to configure ruby-spark and spark. Configuration can be changed before creating context. After that config is read-only.

- [Default configuration](/ondra-m/ruby-spark/blob/master/lib/spark/config.rb)

### By environment variable

```bash
SPARK_RUBY_SERIALIZER="oj" ruby-spark shell
```

### By property file

Content of property file:
```
# This is just a comment
spark.ruby.serializer              oj
spark.ruby.serializer.batch_size   4096
spark.ruby.executor.options        -W1
```

```bash
# For shell
ruby-spark shell --properties-file conf.conf
```

```ruby
# In ruby
Spark.config.from_file(FILE_PATH)
```

#### Global property file

The **~/.ruby-spark.conf** contains default configuration which is always loaded. File is automatically created during the first run. There is for example path to target folder.

### Direct

This muts be done before starting.

```ruby
Spark.config do
  set_app_name 'RubySpark'
  set_master 'local[*]'
  set 'spark.ruby.serializer', 'oj'
  set 'spark.ruby.serializer.batch_size', 100
end

Spark.config.set('spark.ruby.serializer.batch_size', 100)
```

### During data uploading

```ruby
sc.parallelize(1..10, 3, serializer)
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
    <td>spark.ruby.serializer</td>
    <td>marshal</td>
    <td>
      Default serializer
      <br>
      <br>
      <b>marshal</b>: ruby's default (slowest but can serialize everything)<br>
      <b>oj</b>: faster than marshal but doesn't work on jruby<br>
      <b>message_pack</b>: fastest but cannot serialize large numbers and some objects
    </td>
  </tr>
  <tr>
    <td>spark.ruby.serializer.batch_size</td>
    <td>1024</td>
    <td>
      Number of items which will be serialized and send as one item.<br>
      If size should be calculated automatically use: <b><i>auto</i></b>
    </td>
  </tr>
  <tr>
    <td>spark.ruby.serializer.compress</td>
    <td><i>false</i></td>
    <td>Compress serilized bytes</td>
  </tr>
  <tr>
    <td>spark.ruby.worker.type</td>
    <td><i>process</i></td>
    <td>
      Type of workers.
      <br>
      <br>
      <b>process</b>: new workers are created by fork function<br>
      <b>thread</b>: worker is represented as thread<br>
    </td>
  </tr>
  <tr>
    <td>spark.ruby.executor.command</td>
    <td><i>%s</i></td>
    <td>
      Command template for ruby script execution.
      Can be useful if you are using some ruby version manager.
      <br>
      <br>
      <b>Rbenv:</b><br>
      <i>bash --norc -i -c "export HOME=/home/user; cd; source .bashrc; %s"</i>
      <br>
      <br>
      Template must contain '%s' which represent origin ruby command.
    </td>
  </tr>
  <tr>
    <td>spark.ruby.executor.options</td>
    <td><i></i></td>
    <td>Ruby options for scripts.</td>
  </tr>
  <tr>
    <td>spark.ruby.executor.env.[VARIABLE]</td>
    <td><i></i></td>
    <td>Environment variables for ruby scripts.</td>
  </tr>
</tbody>
</table>