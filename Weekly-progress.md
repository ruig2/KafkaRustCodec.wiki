# Plan for the current week (2019/06/23 - 2019/06/29)
* Add one more Kafka request and response;
* Add tests;
* Polish error codes

# Past weeks
## 2019/06/19 - 2019/06/26
* Merged the codec design with enum;

## 2019/06/11 - 2019/06/18
* Read Rust tutorial about Box and the string parse part;
* Re-design the codec with the idea of Box and string parse to make it more dynamic and brief; the PR is still in progress, and I’ll try to send it ASAP.

## 2019/06/04 - 2019/06/10
* Continue on the Rust codec at https://github.com/ruig2/KafkaRustCodec/tree/rui/request_api_versions 
* Read the first 8 chapters of the Rust tutorial book.

Challenges and how I handled them:
* When decoding, it is not possible to control the lifetime of `str` or `&str` in Rust and we need to use it in the Kafka requests later. Instead, we can use `String`.
* Lifetimes in Rust is super confusing. In the beginning, I thought it was some kind of smart pointer and by claiming a variable `'a` we add one to the reference counter. Later, I learned that it was just a compile-time type check.
* `move` is a key concept in Rust about lifetimes management and details are given at https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html and the following webpages.

## 2019/05/27 - 2019/06/03
* GSoC 2019 officially starts!

* [Still in progress]: work on a simple codec to decode API Versions Request. The related branch is at https://github.com/ruig2/KafkaRustCodec/tree/rui/request_api_versions . Challenges I got: lifetimes and types (Self, traits, and structs) in Rust can be confusing, and I'm still reading tutorials.

* Make a very first decision about Kafka codec (which Kafka client to apply, or we need to implement our own codec) => we need to implement our own because existing ones are not super suitable to our situation.

* Sent a very first PR to the `linkerd-proxy` repo at https://github.com/linkerd/linkerd2-proxy/pull/260 . Very detailed comments are given. Let's summarize the general rules when contributing to `linkerd` repo: [sign-off the Git commits](https://probot.github.io/apps/dco/), [use Rustfmt to format the codes](https://github.com/rust-lang/rustfmt), and [create PR as a draft when not intending to merge](https://github.blog/2019-02-14-introducing-draft-pull-requests/).

## 2019/05/19 - 2019/05/26
* Reading `protocol.rs` and test cases in `transparency.rs`.

## 2019/05/12 - 2019/05/18
* Learning Linkerd code base.

## 2019/05/06 - 2019/05/11

* Community bonding. Talked about how to start the project on Slack with the mentors.

* Investigate the existing Rust-based Kafka codec if any. It should be *async* rather than using a blocking mechanism.
Related results are listed at [List of existing Kafka Rust codecs](https://github.com/ruig2/KafkaRustCodec/wiki/List-of-existing-Kafka-Rust-codecs).

