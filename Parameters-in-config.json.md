* This page explains the parameters in the config.json file
* **Bold** = required field
* _Italic_ = optional

# InputFile
* FilePath: enter the file name, e.g. "sample issues2.xlsx"
* NoOfRowsToSkip: number of rows to skip at the beginning of the file. If the first row is column header, enter 0.
## ColumnNameMapping
This section maps the data fields on your input file to the standard data fields required for the gantt chart.
* **Start**: Start date of the horizontal bar on the gantt chart
* **End**: End date of the horizontal bar on the gantt chart. It can be left blank.
* **ShortDescription**: Short description of a task. The display of this field will be trimmed to 50 characters.
* _Completion_: Percentage completed. This will be displayed on the horizontal bar on the gantt chart.
* _Comment_: Comment on the task. This will be displayed on the horizontal bar on the gantt chart.
* _Ref1_Date_: Reference date 1, e.g. deadline or milestone
* _Ref2_Date_: Reference date 2, e.g. deadline or milestone

# OutputFile
* **FileName**: enter the file name for the output to be saved 