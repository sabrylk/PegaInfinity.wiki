Beginning in Pega Platform version 8.8, externalization is the preferred choice for third-party software, and embedded services are deprecated. The corresponding changes in this new deployment model are reflected in the following figure:


![cmc-overview-88-externalized](https://github.com/user-attachments/assets/e4e7bf51-7889-4996-839d-73e531317e7e)

| Service | Purpose/usage in Pega Infinity |
| -------- | -------- |
| Hazelcast | Hazelcast is designed for environments where the power of in-memory computing can be used to accelerate applications that require low latency, high throughput, horizontal scaling, and security. Hazelcast can run embedded in every node, but also supports a client-server topology. Pega Platform™ low-level features such as agents, Job Scheduler, and REST service rules use Hazelcast to cache or store the data. |
| Kafka | Apache Kafka has two use cases in Pega Platform. Kafka as a streaming service: An external Apache Kafka service is required in every Pega Platform deployment to support the streaming functionality. All Queue Processors and Job Schedulers in Pega Platform require Kafka as a backend to stream data. Without access to an external Apache Kafka service, Pega Platform is not fully functional. Additionally, the required external Apache Kafka service acts as a backend for a Stream Data Set, which you can optionally configure for your application. Kafka Data Sets: In deployments running Pega Customer Decision Hub or Pega Process AI™ applications, you can also use an additional external Apache Kafka service to create Kafka Data Sets in your application. This Kafka service is optional and must be different from your required external Kafka service for streaming. |
| March | $420 |

Sources:

[https://docs.pega.com/bundle/platform/page/platform/deployment/externalization-of-services/externalization-of-services.html](https://docs.pega.com/bundle/platform/page/platform/deployment/externalization-of-services/externalization-of-services.html)
[Hazelcast](https://academy.pega.com/module/pega-platform-enterprise/v4/print)
