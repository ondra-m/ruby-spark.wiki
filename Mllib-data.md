### LabelPoint

The features and labels of a data point.

- [label_point.rb](/ondra-m/ruby-spark/blob/master/lib/spark/mllib/regression/labeled_point.rb)

```
# LabelPoint.new(label, features)

LabelPoint.new(5.0, [1, 2, 3])
LabelPoint.new(5.0, DenseVector.new([1, 2, 3, 4, 5]))
LabelPoint.new(5.0, SparseVector.new(5, {1 => 1.0, 3 => 5.5}))
```

### Vector

- [vector.rb](/ondra-m/ruby-spark/blob/master/lib/spark/mllib/vector.rb)

#### DenseVector

Dense vector is a vector in which most of the elements are non-zero.

```
DenseVector.new([1,2,3,4,5]).values
# => [1, 2, 3, 4, 5]

DenseVector.new(1..5).values
# => [1, 2, 3, 4, 5]
```

#### SparseVector

Dense vector is a vector in which most of the elements are non-zero.

```
SparseVector.new(4, {1 => 1.0, 3 => 5.5}).values
# => [0, 1.0, 0, 5.5]

SparseVector.new(4, [[1, 3], [1.0, 5.5]]).values
# => [0, 1.0, 0, 5.5]

SparseVector.new(4, [1, 3], [1.0, 5.5]).values
# => [0, 1.0, 0, 5.5]
```

### Matrix

- [matrix.rb](/ondra-m/ruby-spark/blob/master/lib/spark/mllib/matrix.rb)

#### DenseMatrix

```
DenseMatrix.new(2, 3, [[1,2,3], [4,5,6]]).values
# => [[1.0, 2.0, 3.0], [4.0, 5.0, 6.0]]
```

#### SparseMatrix

```
SparseMatrix.new(3, 3, [0, 2, 3, 6], [0, 2, 1, 0, 1, 2], [1.0, 2.0, 3.0, 4.0, 5.0, 6.0]).values

# => [
#      [1.0, 0.0, 4.0],
#      [0.0, 3.0, 5.0],
#      [2.0, 0.0, 6.0]
#    ]
```
