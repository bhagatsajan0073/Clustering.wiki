# Introduction to Clustering 
* A Cluster is Defined by the **Center** and **Shape/Spread**.
* An **unsupervised learning** task
* Cluster the objects/topics by calculating distance from the center.
* Different from **Supervised Learning** multi-class classification as true label are not known in this while clustering the objects to different clusters.
* Input Document as a Vector X<sub>i</sub>.
* Output will be Cluster Label Z<sub>i</sub>

# Other Challenging Cluster to Discover
* Cluster inside the cluster.
* Two Spirals.
* Corners.
* Half Kernels.
* Crescent and Full Moon.
* Outlier.

# Clustering via K-Means 
*  Assumption - Score is defined as the distance from the cluster center(Smaller the Distance between the cluster center and the document higher is the preference for assigning that document to that cluster).

## K-Means Algorithm
1. Initialize cluster centers **u<sub>j</sub>**.
2. Assign observations(x<sub>i</sub>) to closest cluster center.<br>
   z<sub>i</sub> <- argmin<sub>j</sub> ||u<sub>j</sub> - x<sub>i</sub>||<sup>2</sup><sub>2</sub><br>
   z<sub>i</sub> inferred labels and y<sub>i</sub> supervised learning labels.
3. Revise cluster centers as mean of assigned observations.<br>
   u<sub>j</sub> <- 1/n<sub>j</sub> &Sigma;x<sub>i</sub><br>
   n<sub>j</sub> is number of observations in cluster j and summation is over distance between points in j<sup>th</sup> clusters.
4. Repeat 1 + 2 until convergence.
   
## K-Means as coordinate descent
1. Assign observations to closest cluster center<br>
   z<sub>i</sub> <- arg min<sub>j</sub> ||u<sub>j</sub> - x<sub>i</sub>||<sup>2</sup><sub>2</sub><br>
   z<sub>i</sub> inferred labels and y<sub>i</sub> supervised learning labels.
2. Revise cluster centers as mean of assigned observations<br>
   u<sub>j</sub> <- arg min<sub>u</sub> &Sigma; ||u - x<sub>i</sub>||<sup>2</sup><sub>2</sub>