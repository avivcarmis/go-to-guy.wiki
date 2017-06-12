# BakedMonitor - Live Monitoring Tools for Backend Applications
BakedMonitor is a web application aimed to provide dynamic tools for live status and monitoring statistics for web applications.

BakedMonitor connects to your servers via any endpoint providing JSON response which contains data you would like to expose. In turn, this consumed JSON data is used to determine whether the server is up or down, and to visualize monitoring using [histogram graphs](https://github.com/avivcarmis/baked-monitor/wiki#histogram-graph "histogram graphs"), [pie charts](https://github.com/avivcarmis/baked-monitor/wiki#pie-chart "pie charts"), [data tables](https://github.com/avivcarmis/baked-monitor/wiki#data-table "data tables") and [single value monitors](https://github.com/avivcarmis/baked-monitor/wiki#single-value-monitor "single value monitors").

---
## Introduction
BakedMonitor provides a simple hierarchy to monitor applications.
Each application you would like to monitor should have it's own registered [Monitoring Profile](https://github.com/avivcarmis/baked-monitor/wiki#monitoring-profile "Monitoring Profile").
Each monitoring profile has a list of [Servers](https://github.com/avivcarmis/baked-monitor/wiki#server "Servers"), each server has different [Meters](https://github.com/avivcarmis/baked-monitor/wiki#meters "Meters"). A meter can be, for example, a histogram graph, or a data table.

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


---
## Monitoring Profile
A Monitoring Profile represents an application you would like to monitor, and contains the entire stack of servers you would like to monitor.
To register a new Monitoring Profile navigate to login screen (new users should arrive at this screen when opening the app, existing users which already have an active profile should click the profile avatar on the top right corner and click `Sign Out` [[see image 1 below](https://github.com/avivcarmis/baked-monitor/wiki#image-1 "see image 1 below")]).

When in the login screen choose the `Create Profile` option. Then you'll be prompted to customize the profile avatar, and enter a profile name. When done, you'll be navigated to start customizing the profile servers and meters.

To edit or to remove an existing Monitoring profile, click the profile avatar on the top right corner and then click `Profile` [[see image 1 below](https://github.com/avivcarmis/baked-monitor/wiki#image-1 "see image 1 below")]).

<a name="image-1"/>

![](https://avivcarmis.github.io/baked-monitor/wiki/baked-monitor-log-out.jpg)

[Image 1 - Log out of BakedMonitor].


---
## Server
A Server entity represents a single machine in an application you would like to monitor. When editing application servers, you may add homogeneous and non-homogeneous servers. For example, you may add `Production 1`, `Production 2`, `Production 3` which run the same processes and are monitored the same way (have the same meters), but you may additionally add `DB Machine 1` which produces entirely different monitoring data.

Each server you would like to monitor should produce JSON via HTTP. This is the way BakedMonitor communicates with it. In this entire tutorial, let's consider the following as an example JSON structure produced from a server:
<a name="example-json"/>
```json
{
  "endpoints": {
    "getUserById": {
      "meanExecutionTime": 13.5,
      "meanRate": 0.3
    },
    "updateUser": {
      "meanExecutionTime": 5.8,
      "meanRate": 0.1
    }
  },
  "serverVersion": "4.5.23"
}
```

Additionally, let's consider we have a local server running, providing this JSON structure on `GET /metrics`. Now let's start monitoring this server!
First, let's navigate to the edit page. BakedMonitor's edit page is where you add new servers and meters, and where you modify and remove existing ones. To navigate to this page, simply click `New Server` on the left menu, or `Edit This Server` button at the top of your server monitor page.

Inside the editing page, managing of servers is done via context menu (right mouse click or long press on mobile devices) - there you're able to add, clone and remove servers to your profile [[see image 2 below](https://github.com/avivcarmis/baked-monitor/wiki#image-2 "see image 2 below")].

<a name="image-2"/>

![](https://avivcarmis.github.io/baked-monitor/wiki/baked-monitor-servers-context-menu.jpg)

[Image 2 - Servers context menu].

Editing a server is pretty straightforward - you should name the server, specify the full path to the HTTP endpoint which produces the JSON, and set the monitoring refresh rate.
The refresh rate determines the interval in which the monitor prompts the server for data update. The lower number your choose, the higher the interval is, the faster the monitoring data is updates, but also the more pressure you put on the server. This is up to you to decide. [[see image 3 below for a full example](https://github.com/avivcarmis/baked-monitor/wiki#image-3 "see image 3 below for a full example")].

<a name="image-3"/>

![](https://avivcarmis.github.io/baked-monitor/wiki/baked-monitor-server-edit-example.jpg)

[Image 3 - An example server configuration].

Don't forget to save the changes before moving on.

Once you've configured a server, it will be automatically monitored to determine whether it is up or down in any given moment. This test is simply done by sending an HTTP request to the specified server URL. If the server responds, BakedMonitor considers it to be up, otherwise it is down. This indication appears at all time near the server name on the left menu [[see image 4 below](https://github.com/avivcarmis/baked-monitor/wiki#image-4 "see image 4 below")]. When a server goes down or up, an additional message appears on the right top corner.

<a name="image-4"/>

![](https://avivcarmis.github.io/baked-monitor/wiki/baked-monitor-server-status-example.jpg)

[Image 4 - Server status indication, `Server 1` is up, `Server 2` is down].

Now let's move on to editing meters.


---
## Meters
A BakedMonitor meter is what actually shows the data your server expose. BakedMonitor provides a few types of meters, each suited for different analytical needs:
- **Histogram Graph** - accumulates numeric data into a histogram graph chart.
- **Pie Chart** - showing a latest consumed numeric data in a comparison pie chart.
- **Data Table** - showing any latest consumed data across multiple records.
- **Single Value Monitor** - showing any single value from the latest consumed data.

More on each below.

To add, modify or remove a meter from a server, navigate to the edit page by clicking `New Server` on the left menu, or `Edit This Server` button at the top of a server monitor page.

Inside the editing page, managing of meters is done via context menu (right mouse click or long press on mobile devices) - there you're able to add, clone and remove meters from a given server [[see image 2 above](https://github.com/avivcarmis/baked-monitor/wiki#image-2 "see image 2 above")].

Editing a meter enables you first to specify:
- A **title** for the meter
- The **width** in which meter should be displayed at (this only affects desktop and laptop screens, mobile devices will show any meter at 100% width of the screen anyway)
- The **type** of the meter
- **Prototype** configuration

Each type you choose, allow you to further configure the meter, depending on the meter type.

Before we move on to explaining the different meter types, let's discuss this `prototype` option mentioned above.

### Meter as a Prototype
A BakedMonitor meter can simply generate a single monitor (that is, a graph, a table, etc...), or alternatively, a monitor for each instance in a collection from your exposed JSON data. For example, you can generate a single graph showing the execution time of some endpoint, or alternatively you can generate such a graph for each of your exposed endpoints. This way, you don't have to manually define a new graph each time you add a new resource to your application (in our example, a new endpoint), but rather let BakedMonitor analyze the exposed JSON, look for the collection, and then generate a graph for each corresponding entry.

To generate a prototype meter instead of a simple meter, choose the `Is Prototype` option, and then define the following:
- The JSON path to the target collection
- The JSON path from a single entry to it's corresponding title
- Optional prefix to the resulted title
- Optional suffix to the resulted title

In our [example JSON above](https://github.com/avivcarmis/baked-monitor/wiki#example-json "example JSON above"), if we want to define a prototype meter to correspond to all of the server endpoints, we should choose:
- **Collection Path** - simply the `endpoints` collection [[see image 5 below](https://github.com/avivcarmis/baked-monitor/wiki#image-5 "see image 5 below")].
- **Title Path** - simply the key of the entry [[see image 6 below](https://github.com/avivcarmis/baked-monitor/wiki#image-6 "see image 6 below")].

<a name="image-5"/>

![](https://avivcarmis.github.io/baked-monitor/wiki/baked-monitor-choosing-json-endpoint-collection.jpg)

[Image 5 - Choosing the `endpoint` collection from the JSON].

<a name="image-6"/>

![](https://avivcarmis.github.io/baked-monitor/wiki/baked-monitor-choosing-json-entry-key.jpg)

[Image 6 - Choosing the entry key from the JSON].

That's it! Your prototype is good to go. Now let's finish configuring the meter.

### Meter Types
Let's further explain each type of meter below.

#### Histogram Graph
Histogram graph is probably the most popular meter when dealing with numeric values. It accumulates numeric values and generates a graph showing each values as a function of time.

<a name="image-7"/>

![](https://avivcarmis.github.io/baked-monitor/wiki/baked-monitor-graph-chart.jpg)

[Image 7 - BakedMonitor Histogram Graph].

When configuring a meter to be of type `Histogram Graph`, we first may choose the max history of the graph, meaning, what is the span of the X axis of the graph, which represents time. Then we further configure the participants of the graph. Each participant generates a single line or multiple lines in the graph, depending on the participant type. Let's show it by two examples:
- If we want to measure the execution time of our `getUserById` endpoint [[see example JSON above](https://github.com/avivcarmis/baked-monitor/wiki#example-json "see example JSON above")], then we add a new participant, set it's type to be `Single Line`, give it a name (e.g. `getUserById execution time`), and then set it's participant data to it's JSON path (i.e. `endpoints`.`getUserById`.`meanExecutionTime`).

This will generate a graph showing a single line - which represents the execution time of `getUserById` endpoint over time, and should look like that:

![](https://avivcarmis.github.io/baked-monitor/wiki/baked-monitor-graph-chart.jpg)

- If we want to measure the execution time of all the endpoints [[see example JSON above](https://github.com/avivcarmis/baked-monitor/wiki#example-json "see example JSON above")], then we add a new participant, set it's type to be `Multiple Lines`, then we configure the following:
	- Participant Collection Path - a JSON path to the collection of entries that we want to represent in the graph. In our case, simply the `endpoints` collection [[see image 5 above](https://github.com/avivcarmis/baked-monitor/wiki#image-5 "see image 5 above")].
	- Participant Title Path - a JSON path from a single entry to it's corresponding title. In our case, simply the key of the entry [[see image 6 above](https://github.com/avivcarmis/baked-monitor/wiki#image-6 "see image 6 above")].
	- Optional prefix to the resulted title
	- Optional suffix to the resulted title. In our case we may want to set it to `execution time`, so it will result in `getUserById execution time`, `updateUser execution time`, etc...
	- Participant Data - a JSON path from a single entry to it's corresponding graph value. In our case, simply the `meanExecutionTime` key.

The whole process should resemble the prototyping process discussed above.

This will generate a graph showing a 2 lines - each represents the execution time it's corresponding endpoint, over time. The result should look like this:

![](https://avivcarmis.github.io/baked-monitor/wiki/example-multiple-line-graph-participant.jpg)

You may add as many participants as you like.
Note the difference between adding multiple participants vs. adding a multiple line participant vs. prototyping this whole meter:
- Adding multiple participants - generates a graph with multiple lines, where each single line participant is "hard-coded" into the graph. If we define a graph with two participants, each being a single line, and corresponds to a single endpoint, if we are to add a new endpoint in the future, it will *not* appear in the graph automatically.
- Adding a multiple line participant - generates a graph with lines, each corresponds to a single endpoint, if we are to add a new endpoint in the future, it *will* appear in the graph automatically.
- Prototyping the whole meter - if we are to prototype the meter, set it's prototype collection to be the `endpoints` collection, and add one participant of type `Single Line` which represents the execution time of the endpoint, it will result in multiple *meters*, each being a graph with one line, representing the execution time of the meter endpoint.

Note that a graph may inhabit both single line and multiple line participants at the same time.

#### Pie Chart
Pie chart is a simple and intuitive way to visually compare numeric values in your stack.

<a name="image-8"/>

![](https://avivcarmis.github.io/baked-monitor/wiki/baked-monitor-pie-chart.jpg)

[Image 8 - BakedMonitor Pie Chart].

When configuring a meter to be of type `Pie Chart`, we should further configure the participants of the chart. Like with `Histogram Graph` participants, a pie chart participant may either be of type `Single Line` or `Multiple Lines`. More info on the [Histogram Graph section](https://github.com/avivcarmis/baked-monitor/wiki#histogram-graph "Histogram Graph section").

#### Data Table
Data table is BakedMonitor most dynamic meter. It allows all data types (not only numeric), additionally it allows multiple entries (as the table rows), and monitoring of multiple data pieces for each entry (as the table columns).

<a name="image-9"/>

![](https://avivcarmis.github.io/baked-monitor/wiki/baked-monitor-data-table.jpg)

[Image 9 - BakedMonitor Data Table].

Let's show an example of spreading our whole endpoint data from the [above JSON example](https://github.com/avivcarmis/baked-monitor/wiki#example-json "above JSON example").
After creating a new meter, set it's type to `Data Table`. Then you should configure the following:
- Table Collection Path - a JSON path to the collection of entries that we want each to be represented as a table row. In our case, simply the `endpoints` collection [[see image 5 above](https://github.com/avivcarmis/baked-monitor/wiki#image-5 "see image 5 above")].
- Row Title Path - a JSON path from a single entry to it's corresponding title. In our case, simply the key of the entry [[see image 6 above](https://github.com/avivcarmis/baked-monitor/wiki#image-6 "see image 6 above")].
- Row Title Prefix - an optional prefix to the resulted title.
- Row Title Suffix - an optional suffix to the resulted title.
- Columns - now we may configure the columns of the table. Let's add a new column by clicking `Add Column`. Then name our first column `Execution Time`, and choose `Column Cell Data` to simply be `meanExecutionTime` so it would show the execution time of each row. Then, let's another column, name it `Rate` and choose the path to be `meanRate`.
The result should look like [image 9 above](https://github.com/avivcarmis/baked-monitor/wiki#image-9 "image 9 above").

#### Single Value Monitor
The simplest meter of BakedMonitor, Single Value Monitor simply shows some value from the server response. For example, let's create a meter showing the current server version. To that end, create a new meter, set it's type to `Single Value Monitor`, and set it's data path to simply be `serverVersion` [[see example JSON above](https://github.com/avivcarmis/baked-monitor/wiki#example-json "see example JSON above")]. 
The result should look like this:

<a name="image-10"/>

![](https://avivcarmis.github.io/baked-monitor/wiki/baked-monitor-single-value-monitor.jpg)

[Image 10 - BakedMonitor Single Value Monitor].

Note that you may add an optional prefix or suffix to the resulted value. This allows you to specify various measuring units, correncies, etc...

---
## Managing BakedMonitor Data
BakedMonitor is a client side application. This means that no data is stored on any server. Your monitoring profiles and their configuration are stored locally using [HTML5 Web Storage](https://www.google.co.il/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0ahUKEwiJh7rLsKzUAhVB1RoKHRIXDWMQFggmMAA&url=https%3A%2F%2Fwww.w3schools.com%2Fhtml%2Fhtml5_webstorage.asp&usg=AFQjCNEZkSNg7SD0ortJ3k-9y2RmD82lHA&sig2=OKk-0DLJKAXH0Vm6eqlrYA "HTML5 Web Storage"). That means that you cannot access your profiles from another machine, unless you've explicitly created them. To help with that, BakedMonitor allows you to import and export your data to be saved as a file or as plain text. BakedMonitor exported data is represented as JSON and it's really straightforward.

#### Export BakedMonitor Data
To export BakedMonitor data, either click the export button on the login screen or on the bottom of the left menu on any other screen.
BakedMonitor allows you to export data either as a downloaded file, or to copy the data as text. The latter may be used when sending via mail for example.

#### Import BakedMonitor Data
To import data on BakedMonitor, either click the import button on the login screen or on the bottom of the left menu on any other screen.
Then either use your exported data file, or paste your exported data text to import all profiles to the BakedMonitor app on your local machine.