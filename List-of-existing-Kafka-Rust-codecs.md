To analyze Kafka traffic, we need an async Rust-based Kafka codec. This page lists a few existing Kafka Rust codecs and their pros and cons.

| Name         | Github Stars and last commit date | License | async or blocking | Supported Kafka Version | Example Code | Pros | Cons | Other notes |
|--------------|-----------------------------------|---------|-------------------|------|--------------|------|------|------|
| [kafka-rust](https://github.com/spicavigo/kafka-rust)   | 340, 2018/03/16 | MIT | ? Blocking   | >= 0.8.2，0.9 partially supported | [client::fetch::Message](https://docs.rs/kafka/0.7.0/kafka/client/fetch/struct.Message.html)     |      |             |
| [rust-rdkafka](https://github.com/fede1024/rust-rdkafka) | 255, 2019/04/28 | MIT | async    |       |   |  |      |             |