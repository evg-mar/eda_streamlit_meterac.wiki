### Tools and Methodology
The correlation matrix is achieved using [Seaborn](https://seaborn.pydata.org/) and [Matplotlib](https://matplotlib.org/) ([Pyplot](https://matplotlib.org/stable/tutorials/pyplot.html)). [Seaborn](https://seaborn.pydata.org/) is used to calculate and visualize the correlation matrix with a heatmap, where Pearson correlation coefficients are displayed and color-coded to indicate the strength and direction of relationships between variables. [Matplotlib](https://matplotlib.org/) is used for fine-tuning the layout and presentation, such as setting figure size and displaying the plot.


### Visual Example
[[images/screenshot_06.png]]
_Correlation matrix showing relationships among air quality parameters, with color-coded correlation coefficients._


### Overview of Each Element in the Correlation Matrix
**1. Diagonal Elements:**
* The diagonal elements of the plot show the distribution of each variable.

**2. Off-Diagonal Scatterplots:**
* The scatterplots below the diagonal represent the pairwise relationships between two variables;
* Patterns like clusters, trends, or dispersion in the scatterplots can indicate the type of relationship (positive, negative, or no correlation).

**3. Numeric Correlation Coefficients:**
* The values in the upper-right triangle are Pearson correlation coefficients, which quantify the strength and direction of the linear relationship between two variables;
* Positive values indicate a positive relationship: as one variable increases, the other tends to increase;
* Negative values indicate a negative relationship: as one variable increases, the other tends to decrease;
* Values closer to 1 or -1 indicate stronger relationships, while values closer to 0 indicate weaker relationships.

**4. Color-Coding of Correlation Coefficients:**
* Red/Orange tones indicate positive correlations;
* Blue tones indicate negative correlations.

**5. Circles Around Correlation Coefficients:**
* The size of the circles around correlation coefficients gives an additional visual cue for the magnitude of the correlation:
  * Larger circles represent stronger correlations;
  * Smaller circles represent weaker correlations.

[[images/screenshot_07.png]]