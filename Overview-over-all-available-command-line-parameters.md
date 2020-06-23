Output of running the program with "-h":

```
--help | -h                        : Output this text message.
--input <filepath> | -i <filepath> : Use content of <filepath> for the input data.
--numberIn X | -ni X               : Sets the number of input variables to X. Default: 1
--numberOut X | -no X              : Sets the number of output variables to X. Default: 1
--epochs X | -e X                  : Sets the minimum number of epochs (how many times the data is used for training). Default: 10
--showProgress <bool>              : Activate or deactivate display of progress and eta of the training. Default: true
--inWeights <filepath>             : If set, loads the weights in the file for the network in the initialization phase.
--outWeights <filepath>            : If set, saves the weights of the network to the specified file after the training phase.
--interactive                      : If set, activated the interactive mode after the training to test user input on the neural network.
--epsilon <double>                 : If set, continues training after the last epoch until the improvement of the mean squarred error is less than the set epsilon. Default: 1.000000
--logScaling                       : If set, scales the output values logarithmic for the neural network. Does not work together with other scaling options.
--sqrtScaling                      : If set, scales the output values with the square root function for the neural network. Does not work together with other scaling options.
--logLinScaling X <double>         : If set, scales the output logarithmic if input X [1, ..] is below or equal the given value and no scaling above it. Does not work together with other scaling options.
--logSqrtScaling X <double>        : If set, scales the output logarithmic if input X [1, ..] is below or equal the given value and sqrt scaling above it. Does not work together with other scaling options.
--validate                         : If set, splits the data set in a training and validation set. After the training the network is tested with the validation set.
--validatePercentage <double>      : Sets the percentage of the data, which is only used for validation and not for training. Value should be between 0 and 100. Default: 30.000000
--outValues <filepath>             : If set, saves the output of the neural network for all input values to the specified file.
--outDiff <filepath>               : If set, saves the difference of the output of the neural network and given input values to the specified file.
--outRelativeDiff <filepath>       : If set, saves the relative difference of the output of the neural network and given input values to the specified file.
--printBehaviour                   : If set, outputs the behaviour of the neural network to the console for the given input values.
--threads X | -t X                 : Sets the number of used threads to X. Default value depends on the given system. Default value of the current system: 4
--inMinMax <filepath>              : If set, uses the data in the given file to use as min/max values for normalization.
--outMinMax <filepath>             : If set, saves the used min/max values to the given file.
--learnRate <double>               : Sets the learning rate of the statistical gradient descent. Default: 0.001000
--timeoutInMinutes X               : Sets the timeout of the program to X minutes. Default: 1 week.
--timeoutInHours X                 : Sets the timeout of the program to X hours. Default: 1 week.
--numberOfDeteriorations X         : Sets the number of epochs in a row in which the improvement can be worse than the set epsilon without stopping. Default: 0
--saveProgress <filepath>          : If set, saves the progress in a CSV file at the specified path.
--seed <uint64>                    : Sets the seed of the random number generator, which is used for initializing the network parameters.
--layers X                         : Sets the number of layers of the NN to X. Default: 2
--nodes X                          : Sets the number of nodes per layer of the NN to X. Default: 500
--batchVariable X                  : If set, concatenates training data around input variable X [1, ..] to batches.
--debugOutput                      : If set, some debug information gets outputted to the console.

```