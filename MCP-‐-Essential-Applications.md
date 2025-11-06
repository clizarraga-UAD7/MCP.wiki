## Basic must have MCP

<img src="https://images.unsplash.com/photo-1532072918578-b5583b5b585e?ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&q=80&w=687" width=600>

(Image credit: [Estée Janssens](https://unsplash.com/@esteejanssens). Unsplash.com)


***

### 1. Sequential Thinking MCP Server
Probability of Use: 70%

**Description:** Dynamic and reflective problem-solving framework enabling AI to break down complex environmental research problems into structured, iterative analysis steps.

**GitHub:** [https://github.com/modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) (sequential-thinking)

**Documentation:** MCP documentation

**Installation:**

_No installation needed_

**Configuration of Claude Desktop:**

```json
{
  "sequential-thinking": {
    "command": "npx",
    "args": [
      "-y",
      "@modelcontextprotocol/server-sequential-thinking"
    ]
  }
}
```

**Prompt Examples:**

1. "Design a comprehensive workflow for analyzing the relationship between land use change and stream water quality across my 15-year dataset."
1. "Break down the process of creating a species distribution model from occurrence data: data cleaning, environmental variable selection, model training, validation, and projection."
1. "Develop a step-by-step methodology for detecting and quantifying deforestation from time-series Landsat imagery in my tropical study region."
1. "Plan a systematic approach to identify the primary drivers of invasive species establishment using multiple linear regression with interaction terms."
1. "Structure a workflow for validating remote sensing-derived vegetation indices against ground-truth measurements including uncertainty quantification."


### 2. Memory Graph MCP Server
Probability of Use: 65%

**Description:** Knowledge graph-based persistent memory system maintaining context across research sessions, tracking experimental protocols, literature references, and analysis decisions.

**GitHub:** [https://github.com/modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) (memory)
Documentation: MCP documentation

**Installation:**

_No installation needed_

**Configuration for Claude Desktop:**

```json
{
  "memory": {
    "command": "npx",
    "args": [
      "-y",
      "@modelcontextprotocol/server-memory"
    ]
  }
}

```

**Prompt Examples:**

1. "Store my field sampling protocol: transect length 100m, quadrat size 1m², vegetation cover estimated in 5% increments, repeat monthly April-October."
1. "Remember that my study site classification uses: riparian (< 50m from stream), upland (50-200m), mesa-top (> 200m elevation above stream)."
1. "Save the complete parameter set for my calibrated hydrological model including soil hydraulic properties and Manning's n values."
1. "Record that I'm using the Jaccard similarity index for comparing species composition, not Bray-Curtis, based on my advisor's recommendation."
1. "Keep track of which data files have been processed through quality control and which still need manual validation for sensor errors."




### 3. Filesystem Operations MCP Server

Probability of Use: 90%

**Description:** Secure file system operations with configurable access controls for reading, writing, searching, and managing research data files and directories.

**GitHub:** [https://github.com/modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) (filesystem)

**Documentation:** [https://modelcontextprotocol.io/examples](https://modelcontextprotocol.io/examples)

**Installation:**

_No installation needed_

**Configuration for Claude Desktop:**

```json
{
  "filesystem": {
    "command": "npx",
    "args": [
      "-y",
      "@modelcontextprotocol/server-filesystem",
      "/path/to/your/research/data",
      "/path/to/your/analysis/scripts"
    ]
  }
}
```
**Security Note:** Only include directories you want Claude to access.
 

**Prompt Examples:**


1. "Search my /research-data directory recursively for all CSV files containing 'temperature' or 'precipitation' in the filename from 2023-2024."
1. "Create a standardized directory structure for my new field study: /study-2025/{raw-data, processed-data, scripts, figures, manuscripts}."
1. "List all files in /sensor-data modified in the last 7 days and check which haven't been backed up to the archive folder."
1. "Read the metadata from all shapefile (.shp) companion files in /gis-layers and create an inventory spreadsheet with projection information."
1. "Organize my scattered R scripts in /analysis into categorical subdirectories (data-cleaning, statistical-models, visualization) based on script content."

### 4. Web Search & Fetch MCP Server
**Purpose:** Retrieve scientific literature, access online environmental databases, and gather current research findings.

The Fetch MCP server provides web content fetching and conversion capabilities optimized for LLM usage ([Apidog](https://apidog.com/blog/top-10-mcp-servers/), [Model Context Protocol](https://modelcontextprotocol.io/examples)).

**Github:** [https://github.com/modelcontextprotocol/servers/tree/main/src/fetch](https://github.com/modelcontextprotocol/servers/tree/main/src/fetch)


**Installation:**

_No installation needed_

**Configuration for Claude Desktop:**

```json
{
  "mcp": {
    "servers": {
      "fetch": {
        "command": "uvx",
        "args": ["mcp-server-fetch"]
      }
    }
  }
}
```

**Five Interaction Prompts**:

1. **Literature Review on Emerging Topics**:
```
   "Search for recent peer-reviewed articles (2023-2025) on 'microplastic accumulation in
    freshwater ecosystems' focusing on detection methodologies and ecological impacts. 
    Retrieve and summarize the key findings from the top 5 most-cited papers, extract their
    reported concentration ranges, and identify consensus methodological approaches and 
    remaining research gaps."
```

2. **Climate Data Repository Access**:
```
   "Access the NOAA National Centers for Environmental Information website and retrieve
    information about available climate datasets for the Pacific Northwest region covering 
    1990-2024. Identify datasets with daily temporal resolution that include temperature,
    precipitation, and extreme weather event indices. Provide download links and metadata
    specifications for the most comprehensive datasets."
```

3. **Regulatory Standards Research**:
```
   "Search EPA and European Environment Agency websites for current regulatory standards on
    surface water quality parameters including dissolved oxygen, nitrogen compounds, and heavy
    metals. Create a comparison table showing threshold values across different jurisdictions
    and summarize recent updates or proposed changes to these standards in the past 2 years."
```

4. **Species Conservation Status Updates**:
```
   "Query the IUCN Red List database for the current conservation status of all amphibian
   species found in tropical montane ecosystems of Central America. Retrieve population trend
   information, primary threat classifications, and conservation action recommendations. 
   Identify species that have experienced status changes in the past 5 years."
```

5. **Methodological Protocol Retrieval**:
```
   "Search for and retrieve detailed protocols from the LTER Network and similar ecological
    research networks for standardized vegetation sampling in temperate forests. Locate
    protocols that specify quadrat sizes, sampling intensity recommendations, and quality
    assurance procedures. Compile these into a comparative summary highlighting similarities 
    and differences across networks."
```



### 5. Context7 Documentation MCP Server
Probability of Use: 75%

**Description:** Provides up-to-date package documentation for scientific Python libraries, enabling accurate code generation and reducing hallucinations when using specialized tools.

**GitHub:** Context7 integration

**Documentation:** [https://docs.context7.ai/](https://docs.context7.ai/)

**Installation:**

Installation through MCP client configuration

**Prompt Examples:**

1. "Get the latest GeoPandas documentation for performing spatial joins between my point observations and polygon study areas."
1. "Look up current best practices for rasterio window reading when processing large satellite imagery datasets in chunks."
1. "Find xarray documentation examples for computing climate anomalies from multi-dimensional NetCDF temperature datasets."
1. "Retrieve scikit-learn RandomForestClassifier parameter documentation with examples for tuning my habitat classification model."
1. "Access the latest PySAL spatial weights documentation to understand distance band specifications for spatial autocorrelation analysis."


***

Created: 11/05/2025. C. Lizárraga <br>
Updated: 11/05/2025. C. Lizárraga 

 




