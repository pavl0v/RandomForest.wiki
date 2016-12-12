## Decision tree
[Random Forest](https://en.wikipedia.org/wiki/Random_forest) is a method for classification, regression and some kind of prediction. The method is based on [decision tree](https://en.wikipedia.org/wiki/Decision_tree) definition as a binary tree-like graph of decisions and possible consequences.

![decision tree](https://github.com/pavl0v/RandomForest/blob/master/Images/decision-tree.png)

The image above shows a possible decision tree for a training set of items with three features X, Y and Z. Z is the resolution feature to classify items by. Usually resolution feature contain categorical values; for numerical version of algorithm categorical values should be replaced by numeric codes. A training set is a number of items with known values of Z. Each terminal node contains a number of items from training set after the decision tree has been generated, and average value of Z feature can be calculated as an arithmetic mean and may be considered as a predicted value. For example, there is an item {X=9, Y=3, Z=?} and prediction of a value of Z feature is required. After the descent according to the tree graph and conditions, we could say Z is equal to arithmetic mean of Z values for training items from terminal node #4.

## Generation of decision tree
The algorithm to generate a decision tree is recursive. Every iteration finds the best way to split a current training subset into two parts and get a dividing condition. Which division is the best? There are some criteria. [Gini coefficient](https://en.wikipedia.org/wiki/Gini_coefficient) is more suitable for the case of categorical values (classification). Since example values are numerical (regression), [RSS](https://en.wikipedia.org/wiki/Residual_sum_of_squares) (residual sum of squares) criteria will be applied, but Gini coefficient is an option as well.

The following steps describe splitting algorithm in general. For each feature (except resolution feature, Z in the example above):

1. calculate RSS for current subset;
2. sort items by feature value;
3. for each possible division on two subsets calculate RSS for left (L) and right (R) subset;
4. find the division with min(RSS(L)+RSS(R)) and return feature name and value.

Criteria to stop recursion:

1. RSS for current subset is equal to 0;
2. items count in current subset is less or equal to acceptable max number of items in a terminal node.

Decision tree will be generated and training set will be divided on a number of categories (terminal nodes) as a result.

## Random forest
A forest is a number of trees. And what is a "random" forest? It is a number of decision trees generated based on a random subset of initial training set. Important thing is that any random subset to generate decision tree can contain duplicate training items. Each tree of a forest makes its prediction; a prediction of a forest is an arithmetic mean of all trees predictions.

## Library
First prepare Microsoft Excel file with training data in a format like below:

X | Y | Z
--- | --- | ---
4.49519 | 4.972543 | 1
3.050089 | 2.18187 | 2
0.943726 | 1.617163 | 1
3.886888 | 4.365553 | 1
... | ... | ...

where X, Y, Z – feature names of training item (values for each feature are known, Z is a resolution feature and contain numeric codes for a categorical description of classes). Please mind the current version of library does not validate the data file.

[Library](https://github.com/pavl0v/RandomForest) usage:
```c#
using RandomForest.Lib.Numerical.Interfaces;

// Parameters to "grow" the forest
ForestGrowParameters p = new ForestGrowParameters
{
	ExportDirectoryPath = [folder to save json tree files],
	ExportToJson = true,
	ResolutionFeatureName = [name of the feature to classify training items by],
	ItemSubsetCountRatio = [ratio to get a number of training items to form subset and generate tree],
	TrainigDataPath = [path to training data MS Excel file],
	MaxItemCountInCategory = [max number of items in a terminal node],
	TreeCount = [number of trees to generate],
	SplitMode = [RSS or Gini]
};

// Method to "grow" the forest
IForest forest = ForestFactory.Create();
forest.GrowAsync(p);

// Method to make a prediction for an item
IItemNumerical item = forest.CreateItem();
item.SetValue("X", 1.23);
item.SetValue("Y", 2.05);
double z = forest.Resolve(item);
```
## Application

![application](https://github.com/pavl0v/RandomForest/blob/master/Images/application.png)

1. Select Microsoft Excel file with trainig set data
2. Select folder to save Json files
3. Input name of resolution feature (Z in training-data-sample.xlsx)
4. Set number of trees
5. Set max number of items in category/leaf (recommended 5-10)
6. Set training subset count ratio (affects on algorithm duration, depends on training set count)
7. Click "Generate" button and wait until progress reach 100%
8. After generation complete, list of item feature names appear (X, Y in training-data-sample.xlsx). Input corresponded values and click "Resolve" button to get a prediction for resolution feature (Z)

Example trainig set:

![training set diagram](https://github.com/pavl0v/RandomForest/blob/master/Images/training-set-diagram.png)

Here are some resolution hits. Note that any resolution has a random component and any fractional value should be rounded to nearest integer (for the given example training set):

1. X = 2.5, Y = 1.75, Z => 1
2. X = 3, Y = 3, Z => 0
3. X = 4, Y = 5, Z => 1.992 (2)
4. X = 5, Y = 5, Z => 2
5. X = 3.8, Y = 4, Z => 1.54804761904762 (2)
