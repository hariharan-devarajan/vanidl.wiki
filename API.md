# Application Programming Interface

The VaniDL library reads Darshan and Tensorflow Logs and produces High-Level I/O insights on the application using various drill-up and drill-down analysis of the I/O traces.

## Initialization of Analyzer

```python
from src.vanidl import VaniDL
analyzer = VaniDL()
status = analyzer.Load(darshan_file, preprocessed_dir, data_paths_include)
```

## Darshan raw records as Dataframe
```python
# Darshan basic trace records 
darshan_normal_df = analyzer.GetDXTAsDF()

# Darshan extended trace records 
darshan_dxt_df = analyzer.GetTraceAsDF()
```

## Summarization Calls
```python
# I/O summarization for the given trace.
summary = analyzer.GetSummary()

# File summary 
file_summary = analyzer.GetFileSummary(filename)
```

## I/O Analysis
```python
# Get the I/O time along with filters of filename (optional) and rank (optional)
io_time = analyzer.GetIOTime(filename,rank)
```
