## gantt.py
This module runs the main application. The process goes like this:
1. Load configurations
2. Load project data (based on configurations defined)
3. Pre-process the project data
4. Filter and aggregate the project data, if applicable
5. Generate the gantt chart based on the processed project data

## data.py
This module handles the following:
* loading configuration data
* pre-processing the input data
* filtering & aggregating the input data

<br>
<br>`get_cfg(cfg_file_path)`
<br>This function reads the configurations from the `JSON` file.
<br>
<br>`get_data(cfg)`
<br>This function loads the project data from the input file based on the config JSON file.



## chart.py
x