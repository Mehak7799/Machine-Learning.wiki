### ## **PROBLEM STATEMENT**
Document Clustering is an application of Machine Learning. It simply means lets say we are given some 100 PDFs & we don’t know which category they belong to. Some might be Machine Learning docs, some may be Physics docs, etc. Now we want to categorize into various categories is Document Clustering. Now to separate them into various clusters is the problem.But another problem is if we apply Unsupervised ML tech like K-means on the term-document matrix of docs, we don’t know the optimal value of K.

### **PROPOSED SOLUTION**
We will use Elbow technique to find the optimum number of clusters for the set of PDF documents. In Elbow technique the clustering is done for k=1 to k=n where n is defined by the programmer.Then a metric is calculated for each ‘k’ (variance, distortion, or inertia) and a graph is plotted of metric vs ‘k’. From the shape of the graph the value of ‘k’ is picked that forms the elbow in the graph.

### **PROCESS FLOW**
1. Read the PDF’s as input & convert to text, for this we used a library called PDFminer
2. Now remove the stop words from the read PDF’s
3. Now create the Boolean term-document matrix.
4. finally create the IDF vector.
5. Now apply k-means in parallel for multiple values of k’s & calculate the Euclidian metric for evaluation the clustering’s efficiency.
6. Make a graph for finding the optimal value of k
7. Input the optimal value of k.
8. Finally the code will do k-means clustering for this value of k chosen by the user.



