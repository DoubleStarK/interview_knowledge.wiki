## Kafka架构图
- 生产与消费：不同group下的consumer不会相互影响；相同group下的consumer构成一个整体，不会重复消费，最好与topic的partition数量一致。
![image](https://github.com/1130646208/interview_knowledge/assets/20124029/29d7c6a8-789a-43eb-af9b-c40aeced6c0e)
[#](https://javabetter.cn/interview/kafka-40.html#_23%E3%80%81%E5%88%86%E5%8C%BA%E5%89%AF%E6%9C%AC%E4%BB%80%E4%B9%88%E6%83%85%E5%86%B5%E4%B8%8B%E4%BC%9A%E4%BB%8E-isr-%E4%B8%AD%E5%89%94%E5%87%BA)

- AR、ISR、OSR 三者的概念
    * AR：分区中所有副本称为 AR
    * ISR：所有与主副本保持一定程度同步的副本（包括主副本）称为 ISR
    * OSR：与主副本滞后过多的副本组成 OSR

- Kafka 中消费者与消费者组的关系与负载均衡实现：一个组内可以有多个Consumer，它们共享一个全局唯一的Group ID。组内的所有Consumer协调在一起来消费订阅主题（Topic）内的所有分区（Partition）。当然，每个Partition只能由同一个Consumer Group内的一个Consumer 来消费。消费组内的消费者可以使用多线程的方式实现，消费者的数量通常不超过分区的数量，且二者最好保持整数倍的关系，这样不会造成有空闲的消费者。
> Consumer 订阅的是Topic的Partition，而不是Message。所以在同一时间点上，订阅到同一个分区的Consumer必然属于不同的Consumer Group

## Kafka的ack机制
* 0：相当于异步操作，Producer 不需要Leader给予回复，发送完就认为成功，继续发送下一条（批）Message。
* 1：Kafka 默认的设置。表示 Producer 要 Leader 确认已成功接收数据才发送下一条（批）Message。
* -1：Leader 接收到消息之后，还必须要求ISR列表里跟Leader保持同步的那些Follower都确认消息已同步，Producer 才发送下一条（批）Message。

## LEO与HW
> LEO：指的是每个副本最大的 offset。
> HW：指的是消费者能见到的最大的 offset，ISR 队列中最小的 LEO。
![image](https://github.com/1130646208/interview_knowledge/assets/20124029/924926cf-d06c-4bd0-841d-fde6af6d28ad)

## Kafka快的原因
- 文件结构保证顺序IO
- Page cache内存映射文件,直接操作内存
- 文件分段和.index索引文件
- 零拷贝技术，linux中的sendfile
> 无零拷贝和有零拷贝技术对比（不用经过application buffer）
![image](https://github.com/1130646208/interview_knowledge/assets/20124029/88546c8a-8317-496c-b93c-87dd628e65a4)
![image](https://github.com/1130646208/interview_knowledge/assets/20124029/1b792f23-a2a1-4071-8f84-3ce2bb59faf3)


