## Overview

IBM MQ is the long-established messaging middleware supported by IBM, and OpenTelemetry is the open standard for observability, of which the OpenMetrics protocol used by Prometheus is a means of outputting metrics, and which has been a de facto standard for metrics since before OpenTelemetry. OJR provides a convenient way to use Prometheus to output OpenTelemetry Metrics (without having to convert them through the OpenTelemetry Collector). Using OpenTelemetry and the Prometheus protocol simply and efficiently enhances the observability of IBM MQ middleware because IBM MQ provides a rich API to support querying of metrics.

This document uses a simple and effective tool called OCR (OpenTelemetry Receives by Java), which is a simple encapsulation of OpenTelemetry's Java SDK, but does greatly simplify the logic of implementing OpenTelemetry and provides end users with a number of directly usable agents. OJR provides a variety of OpenTelemetry signals (Traces, Metrics, Logs) support, but the main implementation of the Agent are basically Metrics-related.

If you want to use the IBM MQ Agent provided by OJR, you need to install Java 8 or later. OJR Agent is equivalent to an OpenTelemetry Receiver plus an OTLP exporter, which can get the data and send it to a big number of back-end systems and applications that support the OpenTelemetry protocol (for example, OpenTelemetry Collector). OpenTelemetry Collector). Currently OJR IBM MQ Agent only supports metrics.

IBM MQ Java applications have two ways of connecting IBM MQ Managers, one called the Java Binding way and one called the Java Client way.

- The MQ Java Binding approach (also known as local binding approach) uses JNI (Java Native Interface) similar to the MQ Server application. The fastest way to connect to MQSeries Java Client Server is the MQ Java Binding approach, which requires the MQ Java application and MQ Server to be on the same machine. The fastest way to connect MQSeries Java clients and servers is the MQ Java Binding method, which requires that the MQ Java application and the MQ Server are on the same machine. Using the MQ Java Binding approach avoids the overhead of establishing a network connection, so it should be used when connectivity is critical to performance.

- The MQ Java Client method connects through a server connection channel defined on the Server side, and the Server side needs to start a listening program. The MQ Java Client method is used to connect when the Java client program and the server are not on the same machine, and there is no need to install the MQ Client or the Server.

If you use the MQ Java Binding method, you need to configure the following environment variables to specify the location of the JNI shared libraries (e.g. libmqjbnd.so), for example:
`export LD_LIBRARY_PATH=/opt/mqm/java/lib64`
Refer to the IBM MQ documentation for details on setting up security.


