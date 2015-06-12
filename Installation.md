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

If you are installing gem from filesystem run also `rake build`.

### Install Apache Spark

To install latest supported Spark. Project is build by [SBT](/ondra-m/ruby-spark/blob/master/ext/spark/build.sbt).

```
$ ruby-spark build
```

##### Options

<table>
  <tr>
    <td>--hadoop-version</td>
    <td>Version of hadoop which will assembled with the Spark</td>
  </tr>
  <tr>
    <td>--spark-core-version</td>
    <td>Version of Spark core</td>
  </tr>
  <tr>
    <td>--spark-version</td>
    <td>Version of Spark</td>
  </tr>
  <tr>
    <td>--scala-version</td>
    <td>Version of Scala</td>
  </tr>
  <tr>
    <td>--target</td>
    <td>
      Directory where Spark will be stored.<br>
      This directory is not saved.<br>
      <br>
      For shell use option <b>--target</b><br>
      Or on ruby: <code>Spark.load_lib(TARGET)</code>
    </td>
  </tr>
  <tr>
    <td>--only-ext</td>
    <td>Build only extension for RubySpark</td>
  </tr>
</table>

[Default versions is saved on build.rb](/ondra-m/ruby-spark/blob/master/lib/spark/build.rb).