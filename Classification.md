More informations:

- http://spark.apache.org/docs/latest/mllib-classification-regression.html

### Implemented methods

#### LogisticRegressionWithSGD
#### LogisticRegressionWithLBFGS

- [classification/logistic_regression.rb](/ondra-m/ruby-spark/blob/master/lib/spark/mllib/classification/logistic_regression.rb)

```ruby
data = [
  LabeledPoint.new(0.0, [0.0, 1.0]),
  LabeledPoint.new(1.0, [1.0, 0.0]),
]
lrm = LogisticRegressionWithSGD.train($sc.parallelize(data))

lrm.predict([1.0, 0.0])
# => 1
lrm.predict([0.0, 1.0])
# => 0

lrm.clear_threshold
lrm.predict([0.0, 1.0])
# => 0.123...
```

#### SVMWithSGD

- [classification/svm.rb](/ondra-m/ruby-spark/blob/master/lib/spark/mllib/classification/svm.rb)

```ruby
data = [
  LabeledPoint.new(0.0, [0.0]),
  LabeledPoint.new(1.0, [1.0]),
  LabeledPoint.new(1.0, [2.0]),
  LabeledPoint.new(1.0, [3.0])
]
svm = SVMWithSGD.train($sc.parallelize(data))

svm.predict([1.0])
# => 1
svm.clear_threshold
svm.predict([1.0])
# => 1.25...
```

#### NaiveBayes

- [classification/naive_bayes.rb](/ondra-m/ruby-spark/blob/master/lib/spark/mllib/classification/naive_bayes.rb)

```ruby
data = [
  LabeledPoint.new(0.0, [0.0, 0.0]),
  LabeledPoint.new(0.0, [0.0, 1.0]),
  LabeledPoint.new(1.0, [1.0, 0.0])
]
model = NaiveBayes.train($sc.parallelize(data))

model.predict([0.0, 1.0])
# => 0.0
model.predict([1.0, 0.0])
# => 1.0
```
