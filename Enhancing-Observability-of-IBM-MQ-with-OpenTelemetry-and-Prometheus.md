## Overview

IBM MQ is the long-established messaging middleware supported by IBM, and OpenTelemetry is the open standard for observability, of which the OpenMetrics protocol used by Prometheus is a means of outputting metrics, and which has been a de facto standard for metrics since before OpenTelemetry. OJR provides a convenient way to use Prometheus to output OpenTelemetry Metrics (without having to convert them through the OpenTelemetry Collector). Using OpenTelemetry and the Prometheus protocol simply and efficiently enhances the observability of IBM MQ middleware because IBM MQ provides a rich API to support querying of metrics.

This document uses a simple and effective tool called OCR (OpenTelemetry Receives by Java), which is a simple encapsulation of OpenTelemetry's Java SDK, but does greatly simplify the logic of implementing OpenTelemetry and provides end users with a number of directly usable agents. OJR provides a variety of OpenTelemetry signals (Traces, Metrics, Logs) support, but the main implementation of the Agent are basically Metrics-related.

If you want to use the IBM MQ Agent provided by OJR, you need to install Java 8 or later. OJR Agent is equivalent to an OpenTelemetry Receiver plus an OTLP exporter, which can get the data and send it to a big number of back-end systems and applications that support the OpenTelemetry protocol (for example, OpenTelemetry Collector). OpenTelemetry Collector). Currently OJR IBM MQ Agent only supports metrics.

IBM MQ Java applications have two ways of connecting IBM MQ Managers, one called the Java Binding way and one called the Java Client way.

- The MQ Java Binding approach (also known as local binding approach) uses JNI (Java Native Interface) similar to the MQ Server application. The fastest way to connect to MQSeries Java Client Server is the MQ Java Binding approach, which requires the MQ Java application and MQ Server to be on the same machine. The fastest way to connect MQSeries Java clients and servers is the MQ Java Binding method, which requires that the MQ Java application and the MQ Server are on the same machine. Using the MQ Java Binding approach avoids the overhead of establishing a network connection, so it should be used when connectivity is critical to performance.

- The MQ Java Client method connects through a server connection channel defined on the Server side, and the Server side needs to start a listening program. The MQ Java Client method is used to connect when the Java client program and the server are not on the same machine, and there is no need to install the MQ Client or the Server.

If you use the MQ Java Binding method, you need to configure the following environment variables to specify the location of the JNI shared libraries (e.g. libmqjbnd.so), for example:

```script
export LD_LIBRARY_PATH=/opt/mqm/java/lib64
```

Refer to the IBM MQ documentation for details on setting up security.


## Installation and Configuration

The following briefly describes the steps to make IBM MQ support Prometheus or OpenTelemetry via OJR.
Then you have to download the IBM MQ Agent for OJR. e.g. Use the following command to download the IBM MQ Agent provided with OJR release v0.6.1:

```script
wget https://github.com/liurui-software/ojr/releases/download/v0.6.1/ojr-ibmmq-0.1.2.tar
```

Expand the Agent using the following command:

```script
tar vxf ojr-ibmmq-0.1.2.tar
cd ojr-ibmmq-0.1.2
```

The next step is to configure the IBM MQ connection. Let's assume that the user has two IBM MQ managers, one called VENUS and one called SATURN. We use local-binding to connect to VENUS and Java Client to connect to SATURN. Here is an example of the configuration file config/config.yaml:

```script
instances:
  - queueManager: VENUS
    isLocal: true
    queuesMonitored: Q*
 
    ## Data collector properties:
    otel.poll.interval: 25
    otel.callback.interval: 30
    #otel.backend.url: http://localhost:4318
    otel.transport: prometheus
    prometheus.port: 16543
 
  - queueManager: SATURN
    isLocal: false
    #user: liurui
#password: xxxxxxxx
host: 192.168.1.1
    port: 1414
    queuesMonitored: Q*
    #customEventQueues:
    #keystore:
    #keystorePassword:
    #cipherSuite: TLS_RSA_WITH_AES_256_CBC_SHA256
 
    ## Data collector properties:
    otel.poll.interval: 25
    otel.callback.interval: 30
    #otel.backend.url: http://localhost:4318
    otel.transport: prometheus
    prometheus.port: 16543
```

As you can see from this configuration file, we have filtered the monitored queues (using the filter pattern string “Q*” for the “queuesMonitored” value). This is because IBM MQ has a lot of internal queues whose status is generally not of concern to the user. Please refer to the IBM MQ documentation for information on how to write filter pattern strings. Another point is that the “otel.transport” value is only set to “prometheus”. so only the Prometheus endpoint is presented and no OpenTelemetry data is sent out.

Now it's time to start the OJR MQ Agent. If you use synchronization, you can use the following command:

```script
./bin/ojr-ibmmq
```

So we can see log message similar to the following:

```script
Dec 31, 2024 1:02:19 PM com.ojr.core.BasicDcAgent start
INFO: DC No.1 is collecting data...
Dec 31, 2024 1:02:19 PM com.ojr.core.BasicDcAgent start
INFO: DC No.2 is collecting data...
Dec 31, 2024 1:02:20 PM com.ojr.ibmmq.MQDc collectData
INFO: Start to collect metrics
Dec 31, 2024 1:02:20 PM com.ojr.ibmmq.mqclient.MQClient connect
INFO: Connecting to VENUS in local binding mode...
Dec 31, 2024 1:02:20 PM com.ojr.ibmmq.MQDc collectData
INFO: Start to collect metrics
Dec 31, 2024 1:02:20 PM com.ojr.ibmmq.mqclient.MQClient connect
INFO: Connecting to SATURN in client mode...
Dec 31, 2024 1:02:21 PM com.ojr.core.metric.RawMetric$DataPoint setValue
INFO: New metric value: ibmmq.qmgr.metadata/default=1
Dec 31, 2024 1:02:21 PM com.ojr.core.metric.RawMetric$DataPoint setValue
INFO: New metric value: ibmmq.qmgr.cmd.level/default=941
Dec 31, 2024 1:02:21 PM com.ojr.core.metric.RawMetric$DataPoint setValue
INFO: New metric value: ibmmq.qmgr.max.handles/default=256
Dec 31, 2024 1:02:21 PM com.ojr.core.metric.RawMetric$DataPoint setValue
INFO: New metric value: ibmmq.qmgr.metadata/default=1
… …

```

Now OJR IBM MQ Agent presents the IBM MQ metrics as Prometheus endpoint. This can be done by visiting "http://localhost:16543/metrics" to read those metrics. Below is a screenshot of a portion of the metrics:

```script
# HELP ibmmq_channel_buffers_received_total The number of buffers received by the channel
# TYPE ibmmq_channel_buffers_received_total counter
ibmmq_channel_buffers_received_total{channel="TO.SATURN",host_name="LRPC",ojr="ibmmq",queueManager="VENUS"} 2.0
ibmmq_channel_buffers_received_total{channel="TO.SATURN",ojr="ibmmq",queueManager="SATURN"} 2.0
# HELP ibmmq_channel_buffers_sent_total The number of buffers sent by the channel
# TYPE ibmmq_channel_buffers_sent_total counter
ibmmq_channel_buffers_sent_total{channel="TO.SATURN",host_name="LRPC",ojr="ibmmq",queueManager="VENUS"} 2.0
ibmmq_channel_buffers_sent_total{channel="TO.SATURN",ojr="ibmmq",queueManager="SATURN"} 2.0
# HELP ibmmq_channel_bytes_received_total The number of bytes received by the channel
# TYPE ibmmq_channel_bytes_received_total counter
ibmmq_channel_bytes_received_total{channel="TO.SATURN",host_name="LRPC",ojr="ibmmq",queueManager="VENUS"} 296.0
ibmmq_channel_bytes_received_total{channel="TO.SATURN",ojr="ibmmq",queueManager="SATURN"} 296.0
# HELP ibmmq_channel_bytes_sent_total The number of bytes sent by the channel
# TYPE ibmmq_channel_bytes_sent_total counter
ibmmq_channel_bytes_sent_total{channel="TO.SATURN",host_name="LRPC",ojr="ibmmq",queueManager="VENUS"} 296.0
ibmmq_channel_bytes_sent_total{channel="TO.SATURN",ojr="ibmmq",queueManager="SATURN"} 296.0
# HELP ibmmq_channel_indoubt_status The in-doubt status of the channel (0: No, 1: Yes)
# TYPE ibmmq_channel_indoubt_status gauge
ibmmq_channel_indoubt_status{channel="TO.SATURN",host_name="LRPC",ojr="ibmmq",queueManager="VENUS"} 0.0
ibmmq_channel_indoubt_status{channel="TO.SATURN",ojr="ibmmq",queueManager="SATURN"} 0.0
# HELP ibmmq_channel_status The status of the channel (0: Inactive, 1: Binding, 2: Quiescing, 3: Running, 4: Stopping, 5: Retrying, 6: Stopped, 7: Requesting, 8: Paused, 13: Initializing, 14: Switching)
# TYPE ibmmq_channel_status gauge
ibmmq_channel_status{channel="TO.SATURN",host_name="LRPC",ojr="ibmmq",queueManager="VENUS"} 3.0
ibmmq_channel_status{channel="TO.SATURN",ojr="ibmmq",queueManager="SATURN"} 3.0
# HELP ibmmq_channel_type The type of the channel (1: Sender, 2: Server, 3: Receiver, 4: Requester, 5: All, 6: Client connection, 7: Server connection, 8: Cluster receiver, 9: Cluster sender, 10: Telemetry channel, 11: AMQP)
# TYPE ibmmq_channel_type gauge
ibmmq_channel_type{channel="TO.SATURN",host_name="LRPC",ojr="ibmmq",queueManager="VENUS"} 1.0
ibmmq_channel_type{channel="TO.SATURN",ojr="ibmmq",queueManager="SATURN"} 3.0
… …
```

## Prometheus support

So, we can access the new IBM MQ data source by adding the following to the Prometheus configuration file:

```script
scrape_configs:
  - job_name: 'ibmmq'
    scrape_interval: 60s
    static_configs:
      - targets: ['monitor-host:16543']
```

This way, we can use the Grafana Dashboard to browse IBM MQ metrics. Here is a snippet of the dashboard:

- [Grafana dashboard](https://github.com/liurui-software/doc-resources/blob/main/ojr-ibmmq/grafana-dashboard-20241231.jpg?raw=true)

