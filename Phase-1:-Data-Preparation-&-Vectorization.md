# Prerequisites

Before starting the project, we need to insure **Python version >= 3.8** is installed. Once this is done, we need to install the next libraries:

    pip install osmnx numpy geopy qdrant-client pandas

Explanation:
* **osmnx** - Fetches OpenStreetMap data (roads/nodes)

* **numpy** - Handles vector math, array operations, and similarity calculations

* **geopy** - Accurately calculates real-world distances in kilometers using coordinates

* **qdrant-client** - Stores and queries vectors 

* **pandas** - Optional for data cleaning/export