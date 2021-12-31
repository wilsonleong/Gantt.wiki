# Steps
To generate the gantt chart using your own input file and configurations, follow these steps:
1. Download the sample input xlsx file (sample issues2.xlsx)
2. Download the sample config json file (config.json)
3. Download the source code PY files (gantt.py, data.py, chart.py)
4. Enter parameters in the config file (see section below)
5. Run gantt.py to generate the output image file (your gantt chart)

# Parameters in config.json
* This page explains the parameters in the config.json file
* **Bold** = required field
* _Italic_ = optional

## InputFile
This section configures the source file.
* FilePath: Enter the file name of the input file, e.g. `"sample issues2.xlsx"`
* NoOfRowsToSkip: Number of rows to skip at the beginning of the file. If the first row is column header, enter `0`.
### ColumnNameMapping
This section maps the data fields on your input file to the standard data fields required for the gantt chart. Simply enter the corresponding column names on your input file.
* **Start**: Start date of the horizontal bar on the gantt chart
* **End**: End date of the horizontal bar on the gantt chart. It can be left blank.
* **ShortDescription**: Short description of a task. The display of this field will be trimmed to 50 characters.
* _Completion_: Percentage completed. This will be displayed on the horizontal bar on the gantt chart.
* _Comment_: Comment on the task. This will be displayed on the horizontal bar on the gantt chart.
* _Ref1_Date_: Reference date 1, e.g. deadline or milestone. Enter `null` if not applicable
* _Ref2_Date_: Reference date 2, e.g. deadline or milestone. Enter `null` if not applicable

## OutputFile
This section configures the output file (image) for the gantt chart.
* **FileName**: enter the file name for the output to be saved, e.g. `"roadmap.png"`
* **WidthInInch**: enter the width in inches, e.g. `12`
* **HeightInInch**: enter the height in inches, e.g. `10`
* **DotsPerInch**: enter the DPI number, .e.g. `150`

## DataSelection
This section configures the filtering of rows in the input file, if applicable.
### Filter1
* **IsActive**: Defines whether this filter is active or not. Enter `true` or `false`.
* **ColName**: Defines which column to apply the filter on. E.g. `"Status"`
* **Type**: Defines whether to include or exclude. Enter `"Include"` or "`Exclude"`.
* **Values**: Enter values to include/exclude. E.g. `["Completed","Not Started"]`

### Filter 2
(same as above)

### Filter 3
(same as above)

### Aggregation
This subsection configures how to aggregate the data, if applicable. The `Start Date`, `End Date`, and `Percentage Completed` columns will be aggregated, and the task name will be taken from the field to be aggregated by.

**Before aggregation**
![](https://github.com/wilsonleong/Gantt/blob/main/output/SampleIssue1_Roadmap.png)

**Aggregated**
![](https://github.com/wilsonleong/Gantt/blob/main/output/output_roadmap.png)

* **IsActive**: Defines whether to aggregate or not to aggregate. Enter `true` or `false`.
* **AggregateBy**: Defines the data field(s) to aggregate by. E.g. `[]` or `["Epic","Theme"]`

## Chart
This section configures the output chart.
* **ChartStartDate**: When you don't want to the chart to display older dates but do not wish to have the data filtered out, you can use this parameter to define when the chart should start. Enter the date in the format `"YYYY-MM-DD"`, e.g. `"2021-01-01"`.
* **ChartTitle**: Enter the title of the chart, e.g. `"Product Roadmap"`.
* **ChartLegendBy**: Enter the column name to display in different colours. E.g. `"Category"`.
* **XAxisMajor_NoOfDays**: The number of days where a subtle vertical line is drawn. Default value is `7`.





