Welcome to the LAB6 wiki!

Questions asked for 2 and 3:

-Did that improve the Silhouette score? If Yes, can you justify why.
---The score did not improve after scaling the data. Few reason this could happen is that the data is too small and not enough data points to accurately measure the randomness 
---Using the PCA the score decreased even further. The same reasoning can be applied that the data set is too small to generate a decent score, unless best and worst columns are eliminated. 

a. Description about the ICP
- For this ICP KMeans clustering and PCA were applied to the dataset.

b. objective 
- For the first question the null values were removed by the means for each column. Then KMeans algorithm was applied and elbow method was used to find good number of cluster. After applying the KMeans the silhouette score was calculated. For the second question the data was scaled using StandardScaler and KMeans algorithm applied to determine it increased or decreased the silhouette score. For the last question PCA method was applied to the dataset and then KMeans on the scaled features. Then the silhouette score was calculated and compared with question 1 and 2. 

c. Design/ implementation(include screenshots with explanations)

1. Downloaded the required packages. Then read the data file and looked at the data. The removed the letter C from the CUST_ID and converted into int.
 ![](https://github.com/irfancheemaa/LAB6/blob/main/screenshots/1.PNG)

2. checked if the data contained any null values. If the values were found they were removed and replaced with the mean.
![](https://github.com/irfancheemaa/LAB6/blob/main/screenshots/2.PNG)

3. Assigned two variables with x and y. Then the KMeans algorithm applied. Using the graph to determine the elbow point. 
![](https://github.com/irfancheemaa/LAB6/blob/main/screenshots/3.PNG)

4.  The silhouette score calculated. 
![](https://github.com/irfancheemaa/LAB6/blob/main/screenshots/4.PNG)

5. The data is scaled and then KMeans algorithm applied. After doing so the silhouette score is calculated. 
![](https://github.com/irfancheemaa/LAB6/blob/main/screenshots/5.PNG)

6.The PCA method applied on the scaled data and KMeans algorithm used to determine the silhouette score. 
![](https://github.com/irfancheemaa/LAB6/blob/main/screenshots/6.PNG)

7. Added visual and created scatter plot.
![](https://github.com/irfancheemaa/LAB6/blob/main/screenshots/7.PNG)

d. Video link 
https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=8bd7b6b0-3997-4f3a-a117-acdb017d3330
e. Conclusion 
i. What you have learned from the ICP
- For this ICP I learned how to apply the KMeans algorithm and using the elbow method to determine the number of cluster. Also, scaling the data and using PCA.
ii. What the challenge you have faced
-Graphing was a bit difficult and fully understand how the KMeans algorithm is utilized.  