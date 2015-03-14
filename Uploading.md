Single file

```ruby
$sc.text_file("spec/inputs/numbers_1_100.txt", workers_num, custom_options)
```

All files on directory

```ruby
$sc.whole_text_files("spec/inputs", workers_num, custom_options)
```

Direct

```ruby
$sc.parallelize([1,2,3,4,5], workers_num, custom_options)
$sc.parallelize(1..5, workers_num, custom_options)
```