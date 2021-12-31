# Steps
To generate the gantt chart using your own input file, the column names need to be defined, and there are customisations for the charts to be configured. Follow these steps:
1. Download the files from my repository: https://github.com/wilsonleong/Gantt
* sample input `XLSX` file (sample issues2.xlsx)
* sample config `JSON` file (config.json)
* source code `PY` files (gantt.py, data.py, chart.py)
2. Enter parameters in the config file (see section below)
3. Run gantt.py to generate the output image file (your gantt chart)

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
### Filter1, Filter2, Filter3
* **IsActive**: Configures whether this filter is active or not. Enter `true` or `false`.
* **ColName**: Configures which column to apply the filter on. E.g. `"Status"`
* **Type**: Defines whether to include or exclude. Enter `"Include"` or "`Exclude"`.
* **Values**: Enter values to include/exclude. E.g. `["Completed","Not Started"]`

### Aggregation
This subsection configures how to aggregate the data, if applicable. The `Start Date`, `End Date`, and `Percentage Completed` columns will be aggregated, and the task name will be taken from the field to be aggregated by.

**Before aggregation**
![](https://github.com/wilsonleong/Gantt/blob/main/output/SampleIssue1_Roadmap.png)

**Aggregated**
![](https://github.com/wilsonleong/Gantt/blob/main/output/output_roadmap.png)

* **IsActive**: Configures whether to aggregate or not to aggregate. Enter `true` or `false`.
* **AggregateBy**: Defines the data field(s) to aggregate by. E.g. `[]` or `["Epic","Theme"]`

## Chart
This section configures the output chart.
* **ChartStartDate**: When you don't want the chart to display older dates and yet do not wish to have the data filtered out (e.g. initiatives that have been ongoing for a long time), you can use this parameter to define when the chart should start. Enter the date in the format `"YYYY-MM-DD"`, e.g. `"2021-01-01"`.
* **ChartTitle**: Enter the title of the chart, e.g. `"Product Roadmap"`.
* **ChartLegendBy**: Enter the column name to display in different colours. E.g. `"Category"`.
* **XAxisMajor_NoOfDays**: The number of days where a subtle vertical line is drawn. Default value is `7`.
* **YAxisDisplayText**: This parameter defines whether to display task name in the Y axis. Enter `true` or `false`.

### RowRef1, RowRef2
This subsection configures the display of Reference Date 1, or the `Ref1_Date` column as defined in the InputFile section above.
* **IsActive**: This parameter configures whether to use this Reference Date or not.
* **MarkerStyle**: Enter the marker style, e.g. `"o"`. See https://matplotlib.org/stable/api/markers_api.html for the full list.
* **MarkerColour**: Enter the colour of the marker, e.g. `"red"`. See https://matplotlib.org/stable/tutorials/colors/colors.html for the full list.
* **MarkerEdgeWidth**: Enter the marker edge width, e.g. `1`.
* **MarkerSize**: Enter the size of the marker, e.g. `4`.

### ChartRef1, ChartRef2, ChartRef3, ChartRef4, ChartRef5
This subsection configures the vertical reference lines at the chart level (independent of rows).
* **IsActive**: This parameter configures whether to use this Reference Line or not.
* **Date**: Enter the date in `"YYYY-MM-DD"` format, e.g. `"2021-12-01"`.
* **Comment**: Enter the text to be displayed at this date, e.g. `"Wilson joined the team"`.
* **LineStyle**: Enter the line style, e.g. `":"`. See https://matplotlib.org/stable/gallery/lines_bars_and_markers/linestyles.html for the full list.
* **Colour**: Enter the colour of the line, e.g. `"black"`. See https://matplotlib.org/stable/tutorials/colors/colors.html for the full list.
* **LineWidth**: Enter the line width, e.g. `0.5`.
* **Alpha**: Enter the transparency ratio between `0` to `1`, e.g. `0.5` for 50% transparency.

### ChartRefLine
This subsection applies configurations for the reference line display text across all reference lines 1-5 above.
* **Position**: Enter the shift in vertical position from the default position `0` right above the x-axis. Note that the chart is inverted, so a negative number will shift the text upwards, and a positive number will shift the text downwards.
* **FontSize**: Enter the font size, e.g. `6`.
* **VerticalAlignment**: Enter the vertical alignment `"top"` / `"center"` / `"bottom"`. Note that the chart is inverted, so `"top"` will actually place the text to align at the bottom.

### GreyOutPeriod1, GreyOutPeriod2, GreyOutPeriod3
This subsection configures any shaded area to grey out notable periods such as Christmas, Chinese New Year, long period of absence / thin resources, change freezes, etc.
* IsActive
* DateFrom
* DateTo
* Colour
* Colour
* Alpha
* DisplayText
* DisplayTextFontSize
* DisplayTextColour


