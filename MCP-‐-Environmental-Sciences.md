
<img src="https://images.unsplash.com/photo-1457530378978-8bac673b8062?ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&q=80&w=1170" width=800>

(Image credit: [Francesco Gallarotti](https://unsplash.com/@gallarotti) , Unsplash)

***

### Field Data Collection and Management

**Immediate Applications**:

- Real-time access to sensor networks and dataloggers
- Automated quality checks during field campaigns
- Georeferencing and metadata generation for observations
- Consolidation of multi-site, multi-temporal datasets

**Example Workflow**:
A graduate student conducting stream health assessments can use MCP file system connectors to automatically organize field data sheets, validate coordinate precision, flag missing measurements, and generate preliminary summary statistics—all through conversational queries instead of manual scripting.

### Spatial Data Analysis

**GIS Operations Through Natural Language**:
GIS MCP servers connect LLMs to geospatial libraries, enabling spatial autocorrelation, clustering, and neighborhood analysis [[GitHub](https://github.com/mahdin75/gis-mcp)](https://github.com/mahdin75/gis-mcp). Researchers can:

- Perform habitat suitability modeling without extensive GIS expertise
- Conduct landscape connectivity analyses for conservation planning
- Generate publication-quality maps through iterative refinement
- Execute complex spatial queries across multiple vector and raster layers

**Productivity Enhancement**:
Tasks that traditionally require navigating complex GIS software menus and remembering specific parameters become accessible through natural language, reducing the learning curve for spatial analysis.

### Environmental Monitoring and Time Series Analysis

**Database Integration**:

- Query long-term ecological research (LTER) databases using natural language
- Extract and analyze climate station data with temporal filtering
- Join environmental measurements with spatial boundaries
- Generate automated monitoring reports for regulatory compliance

**Example Application**:
A researcher analyzing water quality trends can query a PostgreSQL database with PostGIS extensions to identify monitoring stations within specific watersheds, extract chemical concentration time series, perform Mann-Kendall trend tests, and generate visualizations—all without writing SQL code.

### Literature-Informed Methodology

**Research Support**:

- Access current protocols from ecological research networks
- Compare methodological approaches across similar studies
- Identify standard operating procedures for specific measurements
- Extract statistical approaches from published papers

**Time Savings**:
Instead of manually searching multiple sources for standardized sampling protocols, students can query MCP-connected web search tools to retrieve, compare, and synthesize methodology across institutions.

### Computational Modeling

**Python Environment Integration**:

- Execute ecosystem models with varying parameter sets
- Perform sensitivity analyses through iterative experiments
- Generate prediction scenarios under different climate conditions
- Automate model calibration against observational data

**Enhanced Productivity**:
Researchers can describe modeling objectives conversationally instead of writing extensive Python scripts, allowing them to focus on scientific interpretation rather than coding syntax.

### Daily Productivity Improvements

**Routine Task Automation**:

1. **Morning Research Brief**: Query literature databases for new publications matching research interests
2. **Data Backup and Organization**: Automated file management following established naming conventions
3. **Progress Documentation**: Generate lab notebook entries summarizing daily analyses
4. **Collaboration Support**: Extract and share specific dataset subsets with collaborators
5. **Report Generation**: Create formatted summaries of weekly analytical results

**Time Allocation Benefits**:
By offloading routine computational and information retrieval tasks to MCP-augmented AI assistants, graduate students can allocate more time to:

- Experimental design and hypothesis refinement
- Critical interpretation of results
- Scientific writing and communication
- Fieldwork and data collection

***

## Key Advantages for Environmental Sciences Research
These MCP servers enable researchers to:

* Streamline data workflows from field collection to analysis and publication
* Integrate heterogeneous data sources (spatial, temporal, tabular, unstructured)
* Automate repetitive analytical tasks while maintaining reproducibility
* Access domain-specific computational tools through natural language interfaces
* Bridge data management, statistical analysis, and GIS operations in unified workflows

****

## Essential MCP Servers for Environmental Sciences Research

### 1. GIS-MCP Server
Probability of Use: 95%

**Description:** A comprehensive Model Context Protocol server that connects Large Language Models to advanced GIS operations using _GeoPandas, Rasterio, PySAL_, and other geospatial libraries. Provides vector and raster analysis, spatial statistics, coordinate transformations, and zonal statistics.

**GitHub:** [https://github.com/mahdin75/gis-mcp](https://github.com/mahdin75/gis-mcp)

Documentation: [https://gis-mcp.com/getting-started/](https://gis-mcp.com/getting-started/)

**Installation:**
```bash
pip install gis-mcp --break-system-packages
```

**Claude Desktop configuration:**
```json
{
  "mcpServers": {
    "gis-mcp": {
    "command": "python",
    "args": ["-m", "gis_mcp"]
    }
  }
}
```

**Prompt Examples:**

1. "Analyze the spatial autocorrelation of my soil sampling data using Moran's I statistic. The shapefile is located at `/data/soil_samples.shp` with the attribute 'organic_carbon'."
1. "Calculate zonal statistics for precipitation values from the raster `/climate/precip_annual.tif` within the watershed polygons in `/watersheds/basins.shp`."
1. "Perform a buffer analysis of 500 meters around all weather station points in `/stations/locations.shp` and clip this buffer with the study area polygon."
1. "Reproject my vegetation survey coordinates from WGS84 to UTM Zone 12N and calculate the area of each polygon in square meters."
1. "Create a Getis-Ord G hot spot analysis for the temperature measurements in my `field_temps.shp` file to identify statistically significant clusters."


### 2. National Weather Service MCP Server
Probability of Use: 90%

**Description:** Integrates with NOAA's National Weather Service API to provide real-time weather alerts, detailed forecasts, and historical weather data for U.S. locations using coordinates or state codes.

**GitHub:** [https://github.com/akaramanapp/weather-mcp-server](https://github.com/akaramanapp/weather-mcp-server)

**Documentation:** See repository README

**Installation:**
```bash
pip install weather-mcp-server --break-system-packages
```

**Claude Desktop configuration:**
```json
json{
  "weather-nws": {
    "command": "npx",
    "args": ["-y", "weather-mcp-server"]
  }
}
```

**Prompt Examples:**

1. "Get the current weather forecast for my field site at latitude 32.2217 and longitude -110.9265 (Tucson, Arizona) for the next 7 days."
1. "Check for any active weather alerts in Arizona that might affect my scheduled field sampling tomorrow."
1. "Compare the forecast precipitation for my three study sites: Site A (35.1, -106.6), Site B (36.8, -108.2), and Site C (34.5, -111.9)."
1. "Retrieve hourly temperature and wind speed data for the next 48 hours at my weather station location (31.7, -106.3)."
1. "Summarize severe weather warnings in New Mexico and determine if field work should be postponed this week."


### 3. PostgreSQL MCP Server with PostGIS
Probability of Use: 85%

**Description:** Provides comprehensive PostgreSQL database access with PostGIS spatial extension support, enabling SQL query execution, schema inspection, and spatial database operations for environmental datasets.

**GitHub:** [https://github.com/HenkDz/postgresql-mcp-server](https://github.com/HenkDz/postgresql-mcp-server)

**Documentation:** Github README file

**Installation:**
```bash
npx @henkey/postgres-mcp-server --connection-string "postgresql://user:pass@localhost:5432/envdb"
```

**Claude Desktop configuration:**
```json
{
  "mcpServers": {
    "postgresql-mcp": {
      "command": "npx",
      "args": [
        "@henkey/postgres-mcp-server",
        "--connection-string", "postgresql://user:password@localhost:5432/your_database"
      ]
    }
  }
}
```
**Prompt Examples:**

1. "Query my species_observations table to find all records within 10 km of point (32.22, -110.92) collected after January 2024."
1. "Create a spatial index on the 'geom' column of my water_quality_sites table and analyze query performance improvements."
1. "Join my vegetation plots table with the climate zones layer based on spatial intersection and calculate average species richness per climate zone."
1. "Generate a view that calculates the distance from each sampling point to the nearest stream using PostGIS ST_Distance function."
1. "Export the results of a spatial query finding all protected areas overlapping with detected fire perimeters as a GeoJSON file."


### 4. Excel Data Analysis MCP Server
Probability of Use: 85%

**Description:** Comprehensive Excel file management enabling natural language interaction with spreadsheets. Supports reading, writing, analyzing, and visualizing data from XLSX, XLS, CSV, and other formats.

**GitHub:** [https://github.com/yzfly/mcp-excel-server](https://github.com/yzfly/mcp-excel-server)

**Documentation:** Repository README with examples

**Installation:**
```bash
uvx mcp-excel-server
```
**Claude Desktop configuration:**
```json
{
  "mcpServers": {
      "command": "uvx",
      "args": [
        "mcp-excel-server"
      ],
      "env": {
        "PYTHONPATH": "/path/to/your/python"
      }
  }
}
```

**Prompt Examples:**

1. "Read my field_data_2024.xlsx file and generate summary statistics (mean, median, standard deviation) for the columns 'temperature', 'humidity', and 'soil_moisture'."
1. "Create a pivot table from my species_counts.xlsx showing total abundance by species and habitat type, then export as CSV."
"Analyze the water_quality.xlsx file for missing values and outliers in pH, dissolved_oxygen, and turbidity columns. Generate a data quality report."
1. "Import my three CSV files (plot1.csv, plot2.csv, plot3.csv) into separate sheets of analysis.xlsx and create comparison charts for biomass measurements."
1. "Filter my sensor_data.xlsx to include only records where temperature > 30°C and timestamp is between May-August 2024, then calculate monthly averages."


### 5. Data Exploration MCP Server
Probability of Use: 80%

**Description:** A specialized MCP server for autonomous data exploration on CSV-based datasets, providing intelligent insights with minimal effort through automated exploratory data analysis.

**GitHub:** [https://github.com/reading-plus-ai/mcp-server-data-exploration](https://github.com/reading-plus-ai/mcp-server-data-exploration)

**Documentation:** Repository README

**Installation:**
_Installation not needed_

**Claude Desktop Configuration:**
```json
"mcpServers": {
  "mcp-server-ds": {
    "command": "uvx",
    "args": [
      "mcp-server-ds"
    ]
  }
}
```

**Prompt Examples:**

1. "Perform exploratory data analysis on my `climate_measurements.csv` dataset with the topic 'temperature and precipitation patterns in semi-arid regions'."
1. "Analyze the `biodiversity_survey.csv` file focusing on species distribution patterns across different elevation gradients."
1. "Generate 10 relevant research questions from my `soil_chemistry.csv` dataset and provide initial analytical insights for each."
1. "Explore temporal trends in my `continuous_monitoring.csv` data spanning 2020-2024 and identify any significant seasonal patterns or anomalies."
1. "Conduct correlation analysis on my `ecosystem_variables.csv` to identify key environmental drivers of primary productivity."


### 6. Jupyter Notebook MCP Server
Probability of Use: 90%

**Description:** Enables real-time interaction with Jupyter notebooks, allowing AI to edit, execute, and document code for data analysis, statistical modeling, and scientific visualization.

**GitHub:** [https://github.com/datalayer/jupyter-mcp-server](https://github.com/datalayer/jupyter-mcp-server)
**Documentation:** [https://jupyter-mcp-server.datalayer.tech/](https://jupyter-mcp-server.datalayer.tech/)

**Installation:**
```bash
pip install jupyter-mcp-server
```
**Claude Desktop configuration:*
```json
{
  "mcpServers": {
    "jupyter": {
      "command": "uvx",
      "args": ["jupyter-mcp-server@latest"],
      "env": {
        "JUPYTER_URL": "http://localhost:8888",
        "JUPYTER_TOKEN": "MY_TOKEN",
        "ALLOW_IMG_OUTPUT": "true"
      }
    }
  }
}
```

**Prompt Examples:**

1. "Create a new Jupyter notebook and perform a complete time series analysis on my temperature data including trend decomposition, autocorrelation, and SARIMA forecasting."
1. "Execute the data cleaning cells in my analysis.ipynb notebook, then add new cells to create publication-quality plots of species abundance using matplotlib and seaborn."
1. "In my remote_sensing.ipynb notebook, calculate NDVI from Landsat bands and create a false-color composite visualization with proper legends and scale bars."
1. "Set up a complete machine learning workflow in a new notebook: load my habitat_classification.csv, perform feature engineering, train a Random Forest classifier, and evaluate with cross-validation."
1. "Debug and optimize the slow-running cell in my spatial_analysis.ipynb that processes large raster datasets, then document the optimization steps in markdown cells."


### 7. OpenStreetMap MCP Server
Probability of Use: 75%

**Description:** Comprehensive geospatial intelligence through OSM data including geocoding, reverse geocoding, POI search, routing, and spatial analysis without API keys.

**GitHub:** C[https://github.com/jagan-shanmugam/open-streetmap-mcp](https://github.com/jagan-shanmugam/open-streetmap-mcp)

**Documentation:** Github README

**Installation:**
```bash
# Installation varies by implementation
```
**Configuration for Claude Desktop**
```json
"mcpServers": {
  "osm-mcp-server": {
    "command": "uvx",
    "args": [
      "osm-mcp-server"
    ]
  }
}
```
**Prompt Examples:**

1. "Find all water bodies and streams within 5 km of my research station coordinates (32.22°N, 110.93°W) and export as a GeoJSON."
1. "Calculate optimal hiking routes between my five field sampling points, avoiding steep terrain > 15% grade, and estimate travel time."
1. "Geocode the list of field site addresses in my locations.txt file and return coordinates with accuracy assessments."
1. "Search for all hospitals, fire stations, and emergency services within my study area boundary polygon and analyze accessibility."
1. "Generate a comprehensive land use classification map for my watershed by querying OSM building, road, water, and vegetation features."


### 8. GitHub Repository MCP Server
Probability of Use: 80%

**Description:** Official GitHub MCP server enabling repository management, code analysis, issue tracking, and collaborative development workflows through natural language.

**GitHub:** [https://github.com/github/github-mcp-server](https://github.com/github/github-mcp-server)

**Documentation:** Repository README and GitHub Docs

**Installation:** [Documentation](https://github.com/github/github-mcp-server/blob/main/docs/installation-guides/install-claude.md#claude-desktop)

**Claude Desktop configuration:**
```json
{
  "mcpServers": {
    "github": {
      "command": "docker",
      "args": [
        "run",
        "-i",
        "--rm",
        "-e",
        "GITHUB_PERSONAL_ACCESS_TOKEN",
        "ghcr.io/github/github-mcp-server"
      ],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "YOUR_GITHUB_PAT"
      }
    }
  }
}
```
**Prompt Examples:**

1. "Clone the USGS streamflow analysis repository and examine their data processing pipeline for implementing in my watershed study."
1. "Search GitHub for recent repositories implementing random forest algorithms for species distribution modeling with Python and scikit-learn."
1. "Create a new issue in my research-analysis repository documenting the bug in the climate data preprocessing script with code examples."
1. "Compare the implementation approaches for calculating landscape metrics in the three top-starred fragstats-python repositories."
1. "Fork the biodiversity-indices repository, create a new branch called 'shannon-diversity-update', and prepare a pull request template."


### 9. NASA Earth Data (CMR) MCP Server
Probability of Use: 70%

**Description:** Provides access to NASA's Common Metadata Repository for discovering and accessing Earth observation datasets including MODIS, Landsat, and climate data products.

**GitHub:** [https://github.com/ProgramComputer/NASA-MCP-server](https://github.com/ProgramComputer/NASA-MCP-server)

**Documentation:** NASA CMR API documentation

**Installation:**
```bash
# Configuration specific to implementation
```
**Claude Desktop configuration:**
```json
{
  "mcpServers": {
    "nasa-mcp": {
      "command": "npx",
      "args": ["-y", "@programcomputer/nasa-mcp-server@latest"],
      "env": {
        "NASA_API_KEY": "your-api-key"
      }
    }
  }
}
```
where `you-api-key` is obtained from [https://api.nasa.gov/](https://api.nasa.gov/).

**Prompt Examples:**

1. "Search NASA's Common Metadata Repository for all MODIS land surface temperature products covering Arizona from January-December 2023."
1. "Find Landsat 8 scenes with < 10% cloud cover for my study area (32.0-33.0°N, 110.0-111.0°W) during the 2024 growing season."
1. "Query available SMAP soil moisture datasets at 9km resolution for North American monsoon analysis covering June-September 2020-2024."
1. "Identify all GPM precipitation products with daily temporal resolution available for my watershed coordinates with data access URLs."
1. "Search for ASTER digital elevation models covering my mountain research sites and check data availability and quality flags."

***

### 10. EPA Envirofacts MCP Server
Probability of Use: 85%

**Description:** Provides structured access to U.S. EPA environmental data including regulated facilities, chemical releases (TRI), water violations, hazardous waste sites (RCRA), air quality monitoring, and Superfund sites through the Envirofacts API.

**GitHub:** [https://github.com/zachegner/envirofacts-mcp](https://github.com/zachegner/envirofacts-mcp)

**Documentation:** EPA Envirofacts API Documentation

**Installation:**
```bash
git clone https://github.com/zachegner/envirofacts-mcp
cd envirofacts-mcp
uv sync
```
**Claude Desktop configuration:**
```json
{
  "mcpServers": {
    "epa-envirofacts": {
      "command": "uv",
      "args": [
        "--directory",
        "/Users/yourusername/path/to/envirofacts-mcp",
        "run",
        "python",
        "server.py"
      ]
    }
  }
}
```
**Prompt Examples:**

1. "Get a comprehensive environmental summary for ZIP code 85721 in Tucson, AZ within a 5-mile radius, including all TRI facilities, water quality violations, and hazardous waste sites."
1. "Query the Toxics Release Inventory for all facilities in Arizona that reported mercury releases above 100 pounds in 2023, sorted by total releases."
1. "Find all EPA-regulated facilities within 10 km of coordinates (32.22, -110.93) and categorize them by environmental program (RCRA, NPDES, TRI)."
1. "Retrieve Safe Drinking Water Information System (SDWIS) violations for Pima County water systems over the past 5 years and analyze violation types."
1. "Generate a report on air quality non-attainment areas in the southwestern United States and correlate with major emission sources."


### 11. National Park Service MCP Server
Probability of Use: 70%

**Description:** Provides real-time access to National Park Service data including park information, alerts, visitor centers, campgrounds, events, and activities through the NPS API.

**GitHub:** [https://github.com/KyrieTangSheng/mcp-server-nationalparks](https://github.com/KyrieTangSheng/mcp-server-nationalparks)

**Documentation:** NPS API Documentation

**Installation:**
```bash
npx -y mcp-server-nationalparks
```
Requires NPS API key from [https://www.nps.gov/subjects/developer/get-started.htm](https://www.nps.gov/subjects/developer/get-started.htm)

**Claude Desktop configuration:**
```json
{
  "mcpServers": {
    "nationalparks": {
      "command": "npx",
      "args": ["-y", "mcp-server-nationalparks"],
      "env": {
        "NPS_API_KEY": "YOUR_NPS_API_KEY"
      }
    }
  }
}
```

**Prompt Examples:**

1. "List all national parks within 200 miles of Tucson, Arizona with current fire danger ratings and visitor alerts."
1. "Retrieve detailed ecological information about Saguaro National Park including threatened and endangered species lists and habitat descriptions."
1. "Find all NPS units in the Sonoran Desert bioregion with research permits available for graduate student field work."
1. "Query current and historical visitor statistics for Grand Canyon National Park and correlate with seasonal climate patterns."
1. "Get all available campground information within Olympic National Park including elevation, accessibility, and seasonal closures for field campaign planning."


****


### 12. Python Environment MCP Server
**Purpose:** Execute statistical analyses, run environmental models, and perform data science workflows using Python scientific stack.

Python Environment MCP servers provide persistent REPL environments through MCP protocol, allowing code execution, variable management, and package installation ([Glama](https://glama.ai/mcp/servers?query=Creating+a+Postgres+MCP+server+in+Python)).

**Installation:**

```
# Install Python REPL MCP server
uvx python-repl-mcp
```

**Five Interaction Prompts**:

1. **Time Series Decomposition Analysis**:
```
   "Load the 30-year monthly stream discharge dataset from `discharge_data.csv` using pandas. 
    Perform seasonal decomposition using statsmodels STL (Seasonal-Trend decomposition using LOESS) 
    to separate the trend, seasonal, and residual components. Test for stationarity using the 
    Augmented Dickey-Fuller test, and if non-stationary, apply appropriate differencing. 
    Generate diagnostic plots showing the original series, decomposed components, and 
    autocorrelation/partial autocorrelation functions."
```

2. **Biodiversity Indices Calculation**:
```
   "Using the species abundance matrix in `community_data.csv` (rows = sites, columns = species), 
    calculate alpha diversity metrics including Shannon-Wiener diversity index, Simpson's diversity, 
    species richness, and Pielou's evenness for each site. Perform a rarefaction analysis to account 
    for different sampling efforts, and create interpolation curves to estimate expected species 
    richness at standardized sample sizes. Use scipy and scikit-bio libraries for calculations."
```

3. **Multivariate Environmental Ordination**:
```
   "Load environmental variables (`soil_chemistry.csv`) and species composition data (`species_matrix.csv`) 
   from a vegetation survey. Perform detrended correspondence analysis (DCA) to assess gradient length, 
   then apply redundancy analysis (RDA) to relate species composition to environmental variables. 
   Conduct Monte Carlo permutation tests (999 permutations) to assess significance of environmental 
   constraints. Generate ordination biplots with species scores and environmental vectors using matplotlib."
```

4. **Spatial Interpolation of Climate Variables**:
```
   "I have point measurements of annual precipitation from 200 weather stations (`stations.csv` 
    with lat, lon, precipitation_mm columns). Perform spatial interpolation using multiple methods: 
   inverse distance weighting (IDW), ordinary kriging, and regression-kriging with elevation as a covariate. 
   Compare methods using leave-one-out cross-validation, reporting RMSE and R² for each. 
   Generate continuous precipitation surfaces at 1km resolution and export as GeoTIFF format using rasterio."
```

5. **Remote Sensing Vegetation Index Processing**:
```
   "Load multispectral satellite imagery bands (`red.tif` and `NIR.tif`) using rasterio. 
    Calculate NDVI (Normalized Difference Vegetation Index) for the entire scene, 
    apply cloud masking using the QA band, and perform temporal smoothing using 
    Savitzky-Golay filter to reduce noise. Classify the NDVI image into vegetation 
    density classes (bare soil, sparse vegetation, moderate, dense) using natural 
    breaks (Jenks) classification. Compute zonal statistics for NDVI within land 
    management units defined in management_zones.shp using rasterstats library."
```

## General Configuration Instructions
To configure these servers in Claude Desktop, navigate to:
**Settings → Developer → Edit Config**

Add entries to your `claude_desktop_config.json` file following this template structure:
``` json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/research/data"]
    },
    "database": {
      "command": "uvx",
      "args": ["database-mcp"],
      "env": {
        "DB_CONFIGS": "[{\"id\":\"enviro_db\",\"db_type\":\"pg\",\"configuration\":{\"host\":\"localhost\",\"port\":5432,\"user\":\"researcher\",\"password\":\"password\",\"dbname\":\"environmental_data\"}}]"
      }
    },
    "gis-mcp": {
      "command": "npx",
      "args": ["-y", "@smithery/cli", "install", "@mahdin75/gis-mcp"]
    },
    "fetch": {
      "command": "uvx",
      "args": ["mcp-server-fetch"]
    },
    "python-env": {
      "command": "uvx",
      "args": ["python-repl-mcp"]
    }
  }
}
```

***

## Troubleshooting & Best Practices

**Verification Checklist:**
After configuring Claude Desktop, verify your setup:

1. **Restart Claude Desktop** completely
1. **Check the tools icon** (hammer/wrench) in the bottom-left of chat window
1. **Click tools icon** to see list of available MCP servers
1. **Test with simple prompt:** "What MCP tools do you have available?"

### Common Issues & Solutions:
**Issue: Server not appearing in tools list**
```bash
# Check Claude Desktop logs
# macOS:
tail -f ~/Library/Logs/Claude/mcp*.log

# Windows:
# Check %APPDATA%\Claude\logs\

# Linux:
tail -f ~/.config/Claude/logs/mcp*.log
```
**Issue: Python module not found**
```bash
# Ensure correct Python path
which python3
# Use full path in config:
"command": "/usr/local/bin/python3"
```
**Issue: Node/npm command not found**
```bash
# Check Node.js installation
which node
which npx

# Install Node.js if needed
# macOS: brew install node
# Linux: apt install nodejs npm
```
**Issue: Permission denied**
```bash
# Fix file permissions
chmod +x /path/to/script.py

# Check directory permissions
ls -la /path/to/research/data
```
**Performance Optimization:**

1. **Load only needed servers:** Comment out unused servers in config
1. **Use specific paths:** Don't give filesystem access to entire home directory
1. **Limit database connections:** Use read-only database users when possible
1. **Monitor resource usage:** MCP servers run as separate processes

**Security Best Practices:**

1. **Never commit credentials to Git**
1. **Use environment variables** for all API keys
1. **Restrict filesystem access** to specific research directories
1. **Use read-only database connections** unless write access is required
1. **Regularly rotate API tokens**



***

Created: 10/29/2025. C. Lizárraga <br>
Updated: 10/29/2025. C. Lizárraga 

 



