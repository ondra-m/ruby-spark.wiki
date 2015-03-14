MLlib is Spark’s scalable machine learning library consisting of common learning algorithms and utilities, including classification, regression, clustering, collaborative filtering, dimensionality reduction, as well as underlying optimization primitives.

All methods can be found at [mllib.rb](/ondra-m/ruby-spark/blob/master/lib/spark/mllib.rb).

#### Importing

For example you can use

```ruby
Spark::Mllib::LinearRegressionWithSGD.train(...)
```

or import all classes to specific class

```ruby
Spark:Mllib.import(CLASS) # default CLASS is Object

LinearRegressionWithSGD.train(...)
```
