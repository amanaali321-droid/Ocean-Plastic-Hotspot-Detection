🌊 Ocean Plastic Pollution Hotspots Detection
A geospatial data science project that uses DBSCAN clustering to detect hotspots of ocean plastic pollution from recorded marine debris observations.





📌 Overview
Marine plastic pollution is not evenly spread across the world's oceans. This project analyses a dataset of geo-referenced plastic debris counts and applies density-based clustering to find where pollution concentrates, while separating real hotspots from sparse, isolated sightings.

DBSCAN is a strong fit here because it:

Discovers clusters of arbitrary shape without needing a preset number of clusters.

Explicitly flags low-density points as noise, which matters for scattered ocean observations.

Works directly on geographic coordinates using the haversine metric.

📊 Dataset
The notebook loads ADVENTURE_MICRO_FROM_SCIENTIST.csv, containing 1,393 observations with these columns:

Column	Description
Date	Date of the observation
Latitude	Latitude of the sampled location
Longitude	Longitude of the sampled location
Total_Pieces_L	Count of plastic pieces recorded
Normalized	Normalized debris concentration
🔍 Methodology
Load and inspect the dataset with pandas.

Plot a k-distance graph to see the distance to the 5th nearest neighbour and gauge data density.

Convert coordinates to radians and use the haversine metric so clustering respects the Earth's curvature.

Run DBSCAN with eps = 50 km and min_samples = 5, labelling each point as core, border, or noise.

Detect the optimal epsilon automatically with the kneed library on the sorted k-distance curve.

Visualise clusters on a longitude–latitude map with distinct colours per cluster.

📈 Results
With a fixed eps of 50 km, the model produced:

Metric	Count
Core points	456
Border points	83
Noise points	854
Clusters	56
The automatic elbow detection selected an optimal epsilon of roughly 2,774.9 km, which merged the data into a single cluster with 1,391 core points and 2 border points. This highlights how sensitive DBSCAN is to the eps parameter when observations are geographically sparse.

🛠️ Tech Stack
Language: Python 3

Data handling: NumPy, pandas

Visualisation: Matplotlib, Seaborn

Machine learning: scikit-learn (DBSCAN, NearestNeighbors, StandardScaler)

Parameter tuning: kneed

🚀 Getting Started
Clone the repository:

bash
git clone https://github.com/<your-username>/Ocean-Plastic-Pollution-Hotspots-Detection.git
cd Ocean-Plastic-Pollution-Hotspots-Detection
Install the dependencies:

bash
pip install numpy pandas matplotlib seaborn scikit-learn kneed
Place ADVENTURE_MICRO_FROM_SCIENTIST.csv in the project directory.

Launch the notebook:

bash
jupyter notebook oceanproject-2.ipynb
Or open it directly in Google Colab.

📁 Project Structure
text
Ocean-Plastic-Pollution-Hotspots-Detection/
├── oceanproject-2.ipynb               # Main analysis notebook
├── ADVENTURE_MICRO_FROM_SCIENTIST.csv # Input dataset
└── README.md
🔮 Future Improvements
Compare DBSCAN with HDBSCAN and OPTICS for better density handling.

Weight clusters by debris concentration, not just point count.

Add temporal analysis to track how hotspots shift over time.

Build interactive maps with Plotly or Folium.

Tune eps per region instead of using one global value.

🤝 Contributing
Contributions, issues, and feature requests are welcome. Feel free to open an issue or submit a pull request.

📄 License
This project is open source and available under the MIT License.
 
