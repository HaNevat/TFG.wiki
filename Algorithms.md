## Biclusering

Biclustering is a data mining technique which allows simultaneous clustering of the rows and columns of a matrix.
Given a set of m samples represent by n-dimensional feature vector, the entire dataset can be represented as  m rows in  n columns (i.e., an m x n matrix), the biclustering algorithm generates biclusters – a subset of rows which exhibit similar behavior across a subset of columns, or vice versa.

biclustering and cocustering
http://scikit-learn.org/stable/modules/biclustering.html

## PCA Principal Component Analysis
Given a matrix X = (X1,...,Xn) € Rmxn
If Cx is the covariance matrix of X
the eigentvecotrs of the eigentvalues of Cx will give the directions with the highest variance, and so "the most relevant data" components of X. 
Also, each vap accounts for a percentage of the total variance of X, and the point is to select only the most relevant vaps, that accounts for, say, 90% of the variance. 

## SVD Truncated Singular Value Decomposition 
Truncated Singular Value Decomposition (SVD) is a matrix factorization technique that factors a matrix M into the three matrices U, Σ, and V. This is very similar to PCA, excepting that the factorization for SVD is done on the data matrix, whereas for PCA, the factorization is done on the covariance matrix. Typically, SVD is used under the hood to find the principle components of a matrix.
Now, from the theory of linear algebra, there exists a decomposition of X such that U and V are orthogonal matrices and M  is a diagonal matrix. This is called a singular value decomposition (SVD)

## t-SNE t-Distributed Stochastic Neighbor Embedding
 The goal is to take a set of points in a high-dimensional space and find a faithful representation of those points in a lower-dimensional space, typically the 2D plane. The algorithm is non-linear and adapts to the underlying data, performing different transformations on different regions. A second feature of t-SNE is a tuneable parameter, “perplexity,” which says (loosely) how to balance attention between local and global aspects of your data. The parameter is, in a sense, a guess about the number of close neighbors each point has. 
 - the perplexity really should be smaller than the number of points
 - iterate until reaching a stable configuration.
 - Cluster sizes in a t-SNE plot mean nothing
 - Distances between clusters might not mean anything
https://distill.pub/2016/misread-tsne/

## SVD 

## NMF

## LDA Latent Dirichlet Allocation
Instead of running PCA, you could try Latent Dirichlet Allocation (LDA), which decomposes the document-word matrix into a document-topic and topic-word matrix

## Apriori

## LME
## Markov chain