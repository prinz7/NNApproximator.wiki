Files with comma separated values (csv) are used to input and output values with the program. If the neural network shall use 3 input values to approximate 2 output values, the file with the training data (`data.csv`) could look like the following (whitespaces are ignored):

```cpp
input1, input2, input3, output1, fancy_column_name
1     , 0.01  , 3     , 10.1   , 11
1.5   , 0.02  , 3     , 10.2   , 12
2     , 0.03  , 5     , 11.1   , 15
```

**Note:** the data should contain at least two different values for each column. Otherwise the normalization fails.

***

##### Ex.1: Train the data for exactly 1500 epochs and save the resulting weights of the neural network to a file (`myWeights`) and print the behaviour of the training to the console:

```cpp
NNApproximator -i data.csv -ni 3 -no 2 -e 1500 --outWeights myWeights --printBehaviour
```

***

##### Ex.2: Save the output (`inferred_values.csv`) of the neural network for the training data with pre-trained weights and no new training:

```cpp
NNApproximator -i data.csv -ni 3 -no 2 --inWeights myWeights --validate --validatePercentage 100 --outValues inferred_values.csv
```

***

##### Ex.3: Save the min/max values (`minMax.csv`) of the training data with activated logarithmic scaling of the output values:

```cpp
NNApproximator -i data.csv -ni 3 -no 2 --logScaling --outMinMax minMaxLog.csv --validate --validatePercentage 100
```

***

##### Ex.4: Train a network with 4 layers with 177 nodes each for 2 days while the mean squared error improves at least by 0.0000000001:

```cpp
NNApproximator -i data.csv -ni 3 -no 2 --layers 4 --nodes 177 --timeoutInHours 48 --epsilon 0.0000000001
```


If on a pre-trained network other values than the training data are inputted for e.g. the validation, it is important to input the min/max values of the training data, so the normalization works correctly. Any scaling which is active during the training has to be active too when outputting the min/max values. The last two parameters in this example are only set to prevent a training.