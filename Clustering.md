More informations:

- http://spark.apache.org/docs/latest/mllib-clustering.html

### Implemented methods

#### KMeans

- [clustering/kmeans.rb](/ondra-m/ruby-spark/blob/master/lib/spark/mllib/clustering/kmeans.rb)

```ruby
data = [
  DenseVector.new([0.0,0.0]),
  DenseVector.new([1.0,1.0]),
  DenseVector.new([9.0,8.0]),
  DenseVector.new([8.0,9.0])
]

model = KMeans.train($sc.parallelize(data), 2, max_iterations: 10,
                     runs: 30, initialization_mode: "random")

model.predict([0.0, 0.0]) == model.predict([1.0, 1.0])
# => true
model.predict([8.0, 9.0]) == model.predict([9.0, 8.0])
# => true
```

#### GaussianMixture

- [clustering/gaussian_mixture.rb](/ondra-m/ruby-spark/blob/master/lib/spark/mllib/clustering/gaussian_mixture.rb)

```ruby
data = [
  DenseVector.new([-0.1, -0.05]),
  DenseVector.new([-0.01, -0.1]),
  DenseVector.new([0.9, 0.8]),
  DenseVector.new([0.75, 0.935]),
  DenseVector.new([-0.83, -0.68]),
  DenseVector.new([-0.91, -0.76])
]

model = GaussianMixture.train($sc.parallelize(data), 3, convergence_tol: 0.0001, max_iterations: 50, seed: 10)

labels = model.predict($sc.parallelize(data)).collect
```
