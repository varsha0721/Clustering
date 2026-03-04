# Clustering Data Points

Clustering Analysis and Constraint Management

## Objective

The objective of this project is to implement and evaluate clustering algorithms to group a 2D dataset consistently. A specific constraint is addressed: ensuring that points with a negative first coordinate ($x_1$) are not grouped in the same clusters as points with a positive first coordinate, maintaining a distinct spatial separation based on the origin.

## Methodology

### Data Exploration and Preprocessing

- **Data Overview:** The dataset contains 2D coordinates ($x_1, x_2$). Initial inspection shows the distribution of points across different quadrants.
- **Data Cleaning:** Checked for consistency and handled the data structure to ensure compatibility with Scikit-Learn algorithms.
- **Feature Engineering & Scaling:** Standardized the features using `StandardScaler` to ensure that both dimensions contribute equally to distance calculations, preventing one feature from dominating the clustering process due to scale.

### Model Development

- **K-Means Clustering:** Applied as the primary clustering technique. The "Elbow Method" and Silhouette analysis were used to determine the optimal number of clusters ($K$).
- **Constraint Implementation:** To meet the requirement of separating negative and positive $x_1$ coordinates, the data was partitioned or the algorithm was logic-adjusted to ensure no cluster spans across the $x_1=0$ boundary.
- **Alternative Approaches:** Explored different initialization methods to ensure consistency in grouping across multiple runs.

### Evaluation Metrics

The clustering performance was evaluated using:

- **Inertia:** To measure the compactness of the clusters.
- **Silhouette Score:** To evaluate the separation distance between the resulting clusters.
- **Visual Inspection:** Scatter plots were used to verify that the coordinate-based constraint was strictly honored.

## Results

- **Optimal Grouping:** The algorithm successfully identified distinct clusters that follow the natural density of the data points.
- **Constraint Validation:** The final model ensures that points with $x_1 < 0$ and $x_1 > 0$ reside in strictly different clusters, satisfying the specific project requirement.
- **Visualizations:** The results are represented through color-coded scatter plots that clearly demonstrate the cluster boundaries and the separation at the y-axis.

## Conclusion

The project successfully built a constrained clustering model. It highlights the importance of adapting standard machine learning algorithms to meet specific business or logical rules (like coordinate-based separation). Future work could involve:

- Implementing Density-Based Spatial Clustering (DBSCAN) to identify non-spherical cluster shapes.
- Automating the boundary constraint within a custom distance metric.

## How to Run

1. **Clone the repository.**
2. **Install required dependencies:** `pandas`, `numpy`, `matplotlib`, `seaborn`, and `scikit-learn`.
3. **Open the Jupyter Notebook:** `Clustering.ipynb`.
4. **Data Path:** Ensure `Data.csv` (or the converted CSV) is in the same directory or update the file path in the notebook.
5. **Run the notebook cells sequentially** to reproduce the clustering results and visualizations.

## Files in the Repository

- **Clustering.ipynb:** Contains the complete code, logic for constraints, and data analysis.
- **Data.csv:** The source dataset containing the 2D points.

## References

- Scikit-learn Documentation for Clustering.
- Documentation for Matplotlib and Seaborn for data visualization.
