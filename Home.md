Welcome to the learn-Prometheus-the-hard-way wiki!



Prometheus


Prometheus is an open-source monitoring and alerting tool. It collects data about applications and systems and allows you to visualize the data and issue alerts based on the data.

BASIC TERMINOLOGY

High-level use cases of Prometheus

- Metric collection
   => Collects the important metrics about your system and application and stores them in one place and that place is called a time-series database.
 
- Visualization
  => Build a dashboard that provides an overview of the health of your systems.

- Alerting
    => Recieve an email if something goes on wrong.


Prometheus Architecture

It consists of two basic components,

- Prometheus Server: A central server that gathers metrics and makes them available.

- Exporters:  These are agents that expose data about systems and applications Prometheus server to collect.

Basically, Prometheus uses a pull model to collect metrics from the applications where the agents have been installed.


Prometheus is not great at collecting non time series type of data. For ex:- System logs.



