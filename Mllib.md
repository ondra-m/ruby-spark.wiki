MLlib is Spark’s scalable machine learning library consisting of common learning algorithms and utilities, including classification, regression, clustering, collaborative filtering, dimensionality reduction, as well as underlying optimization primitives.

Currently implemented methods can be found at [mllib.rb](/ondra-m/ruby-spark/blob/master/lib/spark/mllib.rb).

All models are train in Scala Spark so first make sure that mllib works. Detail doc can be found at http://spark.apache.org/docs/latest/mllib-guide.html.

#### Importing

Normally all methods are accessible via

```ruby
Spark::Mllib::LinearRegressionWithSGD.train(...)
```

or import all classes to specific class

```ruby
Spark:Mllib.import(CLASS) # default CLASS is Object

LinearRegressionWithSGD.train(...)
```
