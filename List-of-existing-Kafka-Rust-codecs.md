# Update on May 30, 2019

* kafka-rust doesn't implement all Kafka request/responses: [details on the internal implementation](https://github.com/spicavigo/kafka-rust/blob/c58cf5f30b35fad6ab163416d51d2b99a30da9c2/src/protocol/mod.rs#L37)

To analyze Kafka traffic, we need an async Rust-based Kafka codec. This page lists a few existing Kafka Rust codecs and their pros and cons.

| Name         | Github Stars and last commit date | License | async or blocking | Supported Kafka Version | Example Code | Pros | Cons | Other notes |
|--------------|-----------------------------------|---------|-------------------|------|--------------|------|------|------|
| [kafka-rust](https://github.com/spicavigo/kafka-rust)   | 340, 2018/03/16 | MIT | Blocking, using [TcpStream](https://doc.rust-lang.org/std/net/struct.TcpStream.html) internally at [network.rs](https://github.com/spicavigo/kafka-rust/blob/master/src/client/network.rs#L11)   | >= 0.8.2，0.9 partially supported | [kafka::client::KafkaClient](https://docs.rs/kafka/0.7.0/kafka/consumer/index.html)     |      | Using a blocking mechanism            |
| [rust-rdkafka](https://github.com/fede1024/rust-rdkafka) | 255, 2019/04/28 | MIT | Async, based on tokio-rs | >= 0.8     | [producer](https://github.com/fede1024/rust-rdkafka/blob/master/examples/simple_producer.rs), [customer](https://github.com/fede1024/rust-rdkafka/blob/master/examples/simple_consumer.rs)    |  |      |             |

At a very first glimpse, `rust-rdkafka` may meet our requirement. It implements a Kafka codec in Rust internally and utilizes async TCP channel with `tokio-rs`.

Discussion on Slack (Slack link: https://linkerd.slack.com/archives/CGR48L815/p1557784174019000):

Using `rust-rdkafka` as a dependency of Linkerd may bring us some trouble:
* It is wrapping of the C library `librdkafka`, so the Linkerd users need to have C compiler such as `gcc` and thus have compatibility issues. A pure Rust implementation would be preferred instead of C.
* Our scenario is proxying, that means we need a **Kafka wire protocol** instead of a full Kafka client. That means we would receive TCP traffic and then decode it rather than sending new Kafka requests/responses. And a full Kafka client can be overkill here.
* A pure codec rather than a full client would be nicer for us. We may refer to parts of the client code, and it is likely that we need to implement our own codec in the end.

