To analyze Kafka traffic, we need an async Rust-based Kafka codec. This page lists a few existing Kafka Rust codecs and their pros and cons.

| Name         | Github Stars and last commit date | License | async or blocking | Supported Kafka Version | Example Code | Pros | Cons | Other notes |
|--------------|-----------------------------------|---------|-------------------|------|--------------|------|------|------|
| [kafka-rust](https://github.com/spicavigo/kafka-rust)   | 340, 2018/03/16 | MIT | Blocking, using [TcpStream](https://doc.rust-lang.org/std/net/struct.TcpStream.html) internally at [network.rs](https://github.com/spicavigo/kafka-rust/blob/master/src/client/network.rs#L11)   | >= 0.8.2，0.9 partially supported | [kafka::client::KafkaClient](https://docs.rs/kafka/0.7.0/kafka/consumer/index.html)     |      | Using a blocking mechanism            |
| [rust-rdkafka](https://github.com/fede1024/rust-rdkafka) | 255, 2019/04/28 | MIT | Async, based on tokio-rs | >= 0.8     | [producer](https://github.com/fede1024/rust-rdkafka/blob/master/examples/simple_producer.rs), [customer](https://github.com/fede1024/rust-rdkafka/blob/master/examples/simple_consumer.rs)    |  |      |             |

At a very first glimpse, `rust-rdkafka` may meet our requirement. It implements a Kafka codec in Rust internally and utilizes async TCP channel with `tokio-rs`.

Questions:
* Is it fine to use `rust-rdkafka` as a dependency of Linkerd? Users of Linkerd may need to download `rust-rdkafka` when building Linkerd.