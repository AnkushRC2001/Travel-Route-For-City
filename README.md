# Kolkata Multimodal Route Planner

A Python-based multimodal route planning system for Kolkata that integrates Bus and Metro networks to find the fastest commute options.

## 🚀 Features

- **Multimodal Routing**: Seamlessly combines Bus and Metro networks.
- **Smart Transfers**: Automatically identifies walking connections between bus stops and metro stations using spatial indexing (`BallTree`).
- **Graph-Based Pathfinding**: Uses `NetworkX` to calculate the shortest path based on travel time.
- **Data Cleaning & Interpolation**: Includes scripts to clean raw route data and fill missing geospatial coordinates.
- **Interactive Route Guide**: Provides a step-by-step itinerary with distance and time estimates.

## 🛠️ Dependencies

The project requires the following Python libraries:

- `pandas`
- `numpy`
- `networkx`
- `scikit-learn`
- `sentence-transformers` (for advanced text matching, if enabled)

Install them via pip:

```bash
pip install pandas numpy networkx scikit-learn sentence-transformers
```

## 📂 Project Structure

- **`Untitled.ipynb`**: The main application notebook containing the routing logic, graph construction, and query interface.
- **`Creating-Cleaned-CSV-File.ipynb`**: Data preprocessing notebook used to clean route data and interpolate missing GPS coordinates.
- **`kolkata_bus_routes_filled.csv`**: Processed bus network data.
- **`kolkata_metro_filled.csv`**: Processed metro network data.
- **`Pseudo-Code.txt`**: High-level logic outline for the routing algorithm.

## 🚦 Usage

1. **Data Preparation**:
   Ensure `kolkata_bus_routes_filled.csv` and `kolkata_metro_filled.csv` are present. If not, run `Creating-Cleaned-CSV-File.ipynb` to generate them.

2. **Run the Planner**:
   Open `Untitled.ipynb` and run all cells. The script will build the graph and execute a sample query:

   ```python
   src_query = "Kolkata Station"
   tgt_query = "Salt Lake Sector V"
   ```

   You can modify the `src_query` and `tgt_query` variables in the final cell to search for different routes.

## 🧩 How It Works

1. **Graph Construction**: Builds separate graphs for Bus and Metro networks.
2. **Integration**: Merges them into a single multimodal graph.
3. **Walking Edges**: Adds walking connections between nearby stops (default < 300m) and transfers (default < 500m).
4. **Pathfinding**: Uses Dijkstra's algorithm (via NetworkX) to find the route with the minimum total travel time.
