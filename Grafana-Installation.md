Open-source interactive analytics and interactive visualization web application that provides charts, graphs, and alerts when connected to data sources. World’s most popular technology.

**Features:**
* _Visualize:_ Visualization options to help you understand your data. 
* _Alert:_ Define thresholds visually and get notified by slack. 
* _Unify:_ Support many databases that can be mixed in the same dashboard. 
* _Open source:_ Backed constantly.
 * _Extend:_ Many of dashboards and plugins available. 
* _Collaboration:_ Share options available.

First I installed GRAFANA following this [link](https://grafana.com/docs/grafana/latest/setup-grafana/installation/mac/): 

Now, open a terminal and run the following commands (for Mac):

```bash
brew update
brew install grafana
```

With this, we can run the following command to start Grafana:

```bash
brew services start grafana
```

Then, just go to your browser and use port 3000 to access to the login page:

<img width="300" alt="image" src="https://github.com/rvizarreta/PhD_HEP_Repo/assets/34606228/6fa13383-f870-4299-b364-83967bf942f5">

Grafana uses _admin_ as default username and password.

Now, in order to start using all the tools from Grafana, we need to have a datasource such as InfluxDB or Prometheus.