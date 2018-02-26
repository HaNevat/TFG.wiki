## Biclusering

Biclustering is a data mining technique which allows simultaneous clustering of the rows and columns of a matrix.
Given a set of m samples represent by n-dimensional feature vector, the entire dataset can be represented as  m rows in  n columns (i.e., an m x n matrix), the biclustering algorithm generates biclusters – a subset of rows which exhibit similar behavior across a subset of columns, or vice versa.

biclustering and cocustering
http://scikit-learn.org/stable/modules/biclustering.html

## PCA
Given a matrix X = (X1,...,Xn) € Rmxn
If Cx is the covariance matrix of X
the eigentvecotrs of the eigentvalues of Cx will give the directions with the highest variance, and so "the most relevant data" components of X. 
Also, each vap accounts for a percentage of the total variance of X, and the point is to select only the most relevant vaps, that accounts for, say, 90% of the variance. 