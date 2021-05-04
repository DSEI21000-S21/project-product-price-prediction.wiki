Text Features
## **- Data Cleaning**

## **- Text Vectorization**

## **- Dimension Reduction**
### 1. Linear Discriminant Analysis
* LDA uses both X and y for prediction. For X, I used the vectorized item_description column with 10,000 features. For y, I used the category (c1)
* Originally, I want to use LDA to reduce the dimensions from 10,000 columns to 10 features in 50,000 samples. However, the algorithm is computationally intensive. It didn't finish computing after waiting for 45 mins. 
* Decided to skip LDA for dimension reduction and try other techniques. 

### 2. Isomap
* Tried using Isomap for dimension reduction in 50,000 samples from 10,000 features to 10 features.
* Experienced the same computation problem as the one with Linear Discriminant Analysis. 
* Decided to try other dim red techniques

### 3. PCA
* Able to use PCA to reduce the dimensionality from 10,000 features to 10 features in 50,000 samples
* The computation time is ~10-15 mins




## **- Visualization**