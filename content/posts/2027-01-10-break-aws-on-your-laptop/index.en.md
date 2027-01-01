---
title: "Break AWS on your laptop before it breaks in production"
date: 2027-01-10T12:00:00-03:00
draft: false
tags: ["AWS", "Floci", "Quarkus", "Java", "SQS", "DynamoDB", "Kinesis", "AWS FIS", "Testing", "Resilience"]
author: "Matheus Oliveira"
slug: "break-aws-on-your-laptop"
summary: "Most tests only know the days when the cloud works. I used Quarkus and Floci to rehearse the other days on my laptop: a queue that delivers the same order three times, 50 sales of which 3 are counted, an iterator that expires and retries that hide the errors."
description: "Hands-on guide to testing AWS failures locally with Quarkus and Floci 2.8.0: SQS redelivery and idempotent consumers, lost updates in DynamoDB, expired Kinesis iterators with AWS FIS experiments, and what the new default retry strategy of the AWS SDK for Java 2.58 changes."
translationKey: "break-aws-on-your-laptop"
cover:
  image: "cover-en.png"
  alt: "The title \"Break it on your laptop before it breaks in production\" beside a cloud that lost its orange dot. The dot falls in three copies into a mug with a surprised face"
  relative: true
---

Picture the Friday of a big sale. A small shop sells mugs, every test is green, and the worker that handles the orders dies right after it takes a mug from the stock. The queue does what it promises: it hands the order to another worker, and then to another. On Monday the system says there are 7 mugs left, and the shelf has 9. Nobody can explain it. The code did nothing that a test had forbidden, because no test had asked what happens when the same order arrives twice.

I made up the shop. What the queue did is real, and I can repeat it whenever I want.

A test that calls a healthy service proves that the code works on a good day. The days that wake us up are the others: the message that arrives twice, the call that is refused, the reader that loses its place. They are hard to produce on purpose in an AWS account, so we usually meet them in production.

They can be rehearsed on a laptop. I built that shop in Quarkus on Amazon SQS, DynamoDB and Kinesis and broke it in four ways, with no AWS account. The code is in the [`cloud/rainy-day` demo](https://github.com/omatheusmesmo/demos/tree/main/cloud/rainy-day), and every number below comes from a real run.

> **Tested with**
> Floci 2.8.0 · Quarkus 4.0.2.1 · quarkus-amazon-services 4.2.1 · AWS SDK for Java 2.60.1 · Java 25

[Floci](https://floci.io) is a free, open source AWS emulator. I am one of its maintainers, so read my enthusiasm with that in mind. This is my own work, not an official Floci or AWS publication.

---

## 1. The setup is one dependency per service

The [Quarkus extensions for AWS](https://docs.quarkiverse.io/quarkus-amazon-services/dev/index.html) start Floci by themselves in dev mode and in tests, and point the clients at it. The only line I wrote pins the version, so a new release does not change my results:

```properties
quarkus.aws.devservices.floci.image-name=floci/floci:2.8.0
```

There is no endpoint, no credential and no compose file. `make test` runs everything.

---

## 2. One order, three deliveries

The worker receives an order from SQS, takes one unit from the stock and deletes the message. What if it dies between the last two steps?

SQS cannot know that the work was done. After the visibility timeout, the message [becomes visible again](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html) and is delivered to the next worker. In my test the queue gives up after three deliveries, and by then **the stock went from 10 to 7 for one order**. The message ended in the dead-letter queue, so the dashboard shows a failed order that left the stock three times.

A slow worker gets there without any crash: if the work takes longer than the visibility timeout, two workers hold the same order.

A longer timeout makes this rarer. What solves it is a worker that can receive the same order twice, so I record the order and take the unit in one transaction:

```java
dynamoDb.transactWriteItems(request -> request.transactItems(record(order), takeOneUnit(order)));
```

`record` only writes if the order id is not there yet (`attribute_not_exists(id)`). On the second delivery the whole transaction is refused, the worker sees that the order was handled, and it deletes the message. Same three deliveries, stock from 10 to 9.

The two writes have to be in the same transaction. With one after the other, a crash between them brings the problem back.

---

## 3. 50 sales, 3 counted

This one needs no failure at all, only customers at the same time:

```java
int quantity = table.quantityOf(product);
table.setQuantity(product, quantity - 1);
```

With 50 sales in sequence, the stock goes from 200 to 150 and the test is green. With 50 sales at the same time, it went from 200 to 197. In ten runs, **only 2 or 3 of the 50 sales were counted**. Almost everybody read the same number and wrote the same answer.

DynamoDB applies the updates of one item one at a time, so the subtraction belongs there:

```java
dynamoDb.updateItem(request -> request.tableName(StockTable.NAME)
        .key(StockTable.keyOf(product))
        .updateExpression("SET quantity = quantity - :one")
        .conditionExpression("quantity >= :one")
        .expressionAttributeValues(Map.of(":one", StockTable.number(1))));
```

All 50 are counted, and the condition refuses to sell what is not there.

---

## 4. Where was I?

For the next two I need AWS to misbehave on command. That is the job of [AWS Fault Injection Service](https://docs.aws.amazon.com/fis/latest/userguide/fis-actions-reference.html) (FIS): you describe an experiment, and it injects the fault. Floci runs the two FIS actions for Kinesis, so the experiment I run here is the one I would run in an account. In the tests it is a resource, and the stream is repaired when the block ends:

```java
try (Fault _ = faults.expireIterators(stream.arn())) {
    assertThatExceptionOfType(ExpiredIteratorException.class).isThrownBy(() -> reader.read(10));
}
```

A Kinesis reader walks a shard with an iterator, and [an iterator expires after 5 minutes](https://docs.aws.amazon.com/kinesis/latest/APIReference/API_GetShardIterator.html). A slow batch is enough. The code has to ask for a new one, and there are three tempting answers. With 10 records in the stream and the iterator lost after the first four:

| Restart at | What happened |
|---|---|
| `LATEST` | records 4 to 9 were never read |
| `TRIM_HORIZON` | all 10 were read again |
| `AFTER_SEQUENCE_NUMBER`, with the last one read | continued at record 4 |

`LATEST` is the dangerous one: nothing fails and nothing is logged. Keep the last sequence number, and keep it outside the process if the reader can restart. The Kinesis Client Library does this for you with a table in DynamoDB.

---

## 5. The retry that hides the problem

Last experiment: 30% of the calls to the stream are refused with `ProvisionedThroughputExceededException`. 1,200 calls for each setting, in five runs:

| Retries | Calls that failed | p95 of a call |
|---|---|---|
| None | 30.1% | 21 to 68 ms |
| Default of the SDK today (3 attempts) | 2.4% | 1.0 to 1.6 s |
| Old default of the SDK (4 attempts) | 1.3% | 1.0 to 1.3 s |

The next day I repeated the five runs: 29%, 3.2% and 0.4% of the calls failed, with about the same times. The numbers move from run to run, the direction does not.

Retries did their job: 30% became 2.4%. The price is in the other column. A dashboard with only the error rate shows a small bump, while one call in twenty takes about a second or more. If a request makes several of those calls in a row, the user feels it long before the alarm does. So measure the time too, and count the attempts.

**Check your defaults.** The AWS SDK for Java 2.58.0 [changed its default retry strategy](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/retry-strategy.html). Most clients went from 4 attempts to 3, and DynamoDB from 9 to 4, so errors that the retries used to hide can now reach your code. In Quarkus the version depends on where the extension comes from: the platform 4.0.2.1 still brings the SDK 2.57.12, and `quarkus-amazon-services` 4.2.1 brings the 2.60.1. You can choose instead of inheriting:

```properties
quarkus.kinesis.retry.mode=standard
quarkus.kinesis.retry.max-attempts=5
```

---

## 6. What my laptop cannot prove

An emulator has no real latency, no limits of your account, no production permissions and no zone that goes down. Floci also does not run every FIS action: many are only recorded, so check the documentation of the version you use. And the 50 sales are a race, so your number will not be mine.

What these tests prove is narrower, and it is the part we usually skip: **when the error arrives, the code knows what to do**. The 14 tests take about 45 seconds on my laptop, so they can run on every commit. After that, take the same FIS experiments to an AWS account that you can afford to break.

If you try only one thing, take the consumer you trust most and deliver the same message to it twice.
