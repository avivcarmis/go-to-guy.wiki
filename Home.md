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
A Monitoring Profile representns an application you would like to monitor, and contains the entire stack of servers you would like to monitor.
To register a new Monitoring Profile navigate to login screen (new users should arrive at this screen when opening the app, existing users which already have an active profile should click the profile avatar on the top right corner and click `Sign Out` [Image 1 below]).

When in the login screen choose the `Create Profile` option. Then you'll be prompted to customize the profile avatar, and enter a profile name. When done, you'll be navigated to start customizing the profile servers and meters.

To edit or to remove an existing Monitoring profile, click the profile avatar on the top right corner and then click `Profile` [Image 1 below]).

![](https://avivcarmis.github.io/blur-monitor/wiki/blur-monitor-log-out.jpg)
[Image 1 - Log out of BlurMonitor]

### Server
A Server entity represents a single machine in an application you would like to monitor. When editing application servers, you may add homogeneous and non-homogeneous servers. For example, you may add `Production 1`, `Production 2`, `Production 3` which run the same processes and are monitored the same way (have the same meters), but you may additionally add `DB Machine 1` which produces entirely different monitoring data.

Each server you would like to monitor should initialy have endpoint...

### Meters

##### Histogram Graph

##### Pie Chart

##### Data Table

##### Single Value Monitor

### Managing BlurMonitor Data