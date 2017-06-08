# BlurMonitor - Live Monitoring Tools for Backend Applications
BlurMonitor is a web application aimed to provide dynamic tools for live status and monitoring statistics for web applications.

BlurMonitor connects to your servers via any endpoint providing JSON response which contains data you would like to expose. In turn, this consumed JSON data is used to determine whether the server is up or down, and to build [histogram graphs](https://github.com/avivcarmis/blur-monitor/wiki#histogram-graph "histogram graphs"), [pie charts](https://github.com/avivcarmis/blur-monitor/wiki#pie-chart "pie charts"), [data tables](https://github.com/avivcarmis/blur-monitor/wiki#data-table "data tables") and [single value monitors](https://github.com/avivcarmis/blur-monitor/wiki#single-value-monitor "single value monitors").

### Introduction
BlurMonitor provides a simple hierarchy to monitor applications.
Each application you would like to monitor should have it's own registered [Monitoring Profile](https://github.com/avivcarmis/blur-monitor/wiki#monitoring-profile "Monitoring Profile").
Each monitoring profile has a list of [Servers](https://github.com/avivcarmis/blur-monitor/wiki#server "Servers"), each server has different [Meters](https://github.com/avivcarmis/blur-monitor/wiki#meters "Meters"). A meter can be, for example, a histogram graph, or a data table.

An example hierarchy looks like this:
```
+ Profile - (e.g. 'A Cool Application I Own')
   + Server - (e.g. 'Staging')
      + Meter - (e.g. 'Read Users From DB Execution Time Graph')
      + Meter - (e.g. 'Endpoint Execution Time Comparison Table')
   + Server - (e.g. 'Production 1')
      + Meter - (e.g. 'Endpoint Execution Time Comparison Table')
   + Server - (e.g. 'Production 2')
      + Meter - (e.g. 'Endpoint Execution Time Comparison Table')
+ Profile - (e.g. 'Another Application I Own')
   + Server - (e.g. 'Dev')
      + Meter - (e.g. 'Endpoint Execution Time Pie Chart')
   + Server - (e.g. 'Production')
      + Meter - (e.g. 'Endpoint Execution Time Pie Chart')
```

### Monitoring Profile

### Server

### Meters

##### Histogram Graph

##### Pie Chart

##### Data Table

##### Single Value Monitor

### Managing BlurMonitor Data