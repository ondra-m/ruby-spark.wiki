A statistical technique for estimating the relationships among variables.

Linear regression is an approach for modeling the relationship between a scalar dependent variable y and one or more explanatory variables (or independent variable) denoted X.

- http://spark.apache.org/docs/latest/mllib-classification-regression.html


#### Least squares

- **method:** [LinearRegressionWithSGD](http://www.rubydoc.info/github/ondra-m/ruby-spark/master/Spark/Mllib/LinearRegressionWithSGD)
- **model:** [LinearRegressionModel](http://www.rubydoc.info/github/ondra-m/ruby-spark/master/Spark/Mllib/LinearRegressionModel)
- **ruby:** [regression/linear.rb](/ondra-m/ruby-spark/blob/master/lib/spark/mllib/regression/linear.rb)

```ruby
data = [
  LabeledPoint.new(0.0, [0.0]),
  LabeledPoint.new(1.0, [1.0]),
  LabeledPoint.new(3.0, [2.0]),
  LabeledPoint.new(2.0, [3.0])
]
lrm = LinearRegressionWithSGD.train($sc.parallelize(data), initial_weights: [1.0])

lrm.intercept # => 0.0
lrm.weights   # => [0.9285714285714286]

lrm.predict([0.0]) < 0.5
# => true

lrm.predict([1.0]) - 1 < 0.5
# => true

lrm.predict(SparseVector.new(1, {0 => 1.0})) - 1 < 0.5
# => true
```

#### Lasso

An alternative regularized version of least squares

- **method:** [LassoWithSGD](http://www.rubydoc.info/github/ondra-m/ruby-spark/master/Spark/Mllib/LassoWithSGD)
- **model:** [LassoModel](http://www.rubydoc.info/github/ondra-m/ruby-spark/master/Spark/Mllib/LassoModel)
- **ruby:** [regression/lasso.rb](/ondra-m/ruby-spark/blob/master/lib/spark/mllib/regression/lasso.rb)

```ruby
data = [
  LabeledPoint.new(0.0, [0.0]),
  LabeledPoint.new(1.0, [1.0]),
  LabeledPoint.new(3.0, [2.0]),
  LabeledPoint.new(2.0, [3.0])
]
lrm = LassoWithSGD.train($sc.parallelize(data), initial_weights: [1.0])

lrm.predict([0.0]) - 0 < 0.5
# => true

lrm.predict([1.0]) - 1 < 0.5
# => true

lrm.predict(SparseVector.new(1, {0 => 1.0})) - 1 < 0.5
# => true
```

#### Ridge

For non-linear least-squares problems.

- **method:** [RidgeRegressionWithSGD](http://www.rubydoc.info/github/ondra-m/ruby-spark/master/Spark/Mllib/RidgeRegressionWithSGD)
- **model:** [RidgeRegressionModel](http://www.rubydoc.info/github/ondra-m/ruby-spark/master/Spark/Mllib/RidgeRegressionModel)
- **ruby:** [regression/ridge.rb](/ondra-m/ruby-spark/blob/master/lib/spark/mllib/regression/ridge.rb)

```ruby
data = [
    LabeledPoint.new(0.0, [0.0]),
    LabeledPoint.new(1.0, [1.0]),
    LabeledPoint.new(3.0, [2.0]),
    LabeledPoint.new(2.0, [3.0])
]
lrm = RidgeRegressionWithSGD.train($sc.parallelize(data), initial_weights: [1.0])

lrm.predict([0.0]) - 0 < 0.5
# => true

lrm.predict([1.0]) - 1 < 0.5
# => true

lrm.predict(SparseVector.new(1, {0 => 1.0})) - 1 < 0.5
# => true
```
