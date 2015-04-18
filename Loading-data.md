Data can be upload as single file.

```ruby
$sc.text_file(FILE, workers_num, custom_options)
```

All files on directory.

```ruby
$sc.whole_text_files(DIRECTORY, workers_num, custom_options)
```

Direct. **Data** must be iterable.

```ruby
$sc.parallelize(data, workers_num, custom_options)
$sc.parallelize([1,2,3,4,5], workers_num, custom_options)
$sc.parallelize(1..5, workers_num, custom_options)
```

### Options

<dl>
  <dt>workers_num</dt>
  <dd>
    Min count of works computing this task.<br>
    <i>(This value can be overwriten by spark)</i>
  </dd>

  <dt>custom_options</dt>
  <dd>
    <b>serializer</b>: name of serializator used for this RDD<br>
    <b>batch_size</b>: see configuration<br>
    <br>
    <i>(Available only for parallelize)</i><br>
    <b>use</b>: <i>direct (upload direct to java)</i>, <i>file (upload throught a file)</i>
  </dd>
</dl>
