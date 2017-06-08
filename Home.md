# BlurMonitor - Live Monitoring Tools for Backend Applications
BlurMonitor is a web application aimed to provide dynamic tools for live status and monitoring statistics for web applications.

BlurMonitor connects to your servers via any endpoint providing JSON response which contains data you would like to expose. In turn, this consumed JSON data is used to determine whether the server is up or down, and to build histogram graphs, pie charts, data tables and static monitoring values.

### Introduction
BlurMonitor provides a simple hierarchy to monitor applications.
Each application you would like to monitor should have it's own registered monitoring profile.
Each monitoring profile has a list of servers, each server has different meters. A meter can be a histogram graph, or a data table.

An example hierarchy looks like this:
```
+ Profile - 'A Cool Application I Own'
      + Server - 'Staging'
            + Meter - 'Read Users From DB Execution Time Graph'
            + Meter - 'Endpoint Execution Time Comparison Table'
      + Server - 'Production 1'
            + Meter - 'Endpoint Execution Time Comparison Table'
      + Server - 'Production 2'
            + Meter - 'Endpoint Execution Time Comparison Table'
+ Profile - 'Another Application I Own'
      + Server - 'Dev'
            + Meter - 'Endpoint Execution Time Pie Chart'
      + Server - 'Production'
            + Meter - 'Endpoint Execution Time Pie Chart'
```

### Monitoring Profile

### Server

### Meters

##### Histogram Graph

##### Pie Chart

##### Data Table

##### Single Value Monitor

### Managing BlurMonitor Data