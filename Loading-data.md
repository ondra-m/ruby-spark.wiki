Data can be upload as single file.

```ruby
sc.text_file(FILE, workers_num, serializer=nil)
```

All files on directory.

```ruby
sc.whole_text_files(DIRECTORY, workers_num, serializer=nil)
```

Direct. **Data** must be iterable.

```ruby
sc.parallelize(data, workers_num, serializer=nil)
sc.parallelize([1,2,3,4,5], workers_num, serializer=nil)
sc.parallelize(1..5, workers_num, serializer=nil)
```

### Options

<dl>
  <dt>workers_num</dt>
  <dd>
    Min count of works computing this task.<br>
    <i>(This value can be overwriten by spark)</i>
  </dd>

  <dt>serializer</dt>
  <dd>
    ```
    wefwef
    ```
  </dd>
</dl>
