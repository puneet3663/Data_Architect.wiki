Feature engineering: Automatically discover and create new features from existing data, potentially improving the performance of machine learning models.

from sklearn.preprocessing import OrdinalEncoder is an import statement from the scikit-learn library, specifically used for encoding categorical features into numerical values.

**What is OrdinalEncoder?**
OrdinalEncoder is a transformer in scikit-learn that converts categorical data (strings or integers) into a numerical format by assigning unique integer values to each category.

Machine learning models typically require numerical input, so categorical variables must be converted into numbers.

https://github.com/puneet3663/AcgMsRepo/tree/main/featureengineering/example_1

What is OneHotEncoder?
OneHotEncoder is a transformer in scikit-learn that converts categorical variables into a binary matrix representation. Each unique category is assigned a binary vector, ensuring no ordinal relationships are implied (unlike OrdinalEncoder).
Prevents ordinal misinterpretation: Unlike OrdinalEncoder, one-hot encoding does not assume any order between categories.
Useful for nominal categorical features: Best suited when categories do not have a meaningful order (e.g., red, blue, green colors).

https://github.com/puneet3663/AcgMsRepo/tree/main/featureengineering/example_1


from sklearn.preprocessing import LabelEncoder is an import statement from scikit-learn that allows you to convert categorical labels into numerical values.
LabelEncoder is a transformer that assigns a unique integer to each category in a single categorical feature (target variable).