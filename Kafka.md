## Kafka架构图
- 生产与消费：不同group下的consumer不会相互影响；相同group下的consumer构成一个整体，不会重复消费，最好与topic的partition数量一致。
![image](https://github.com/1130646208/interview_knowledge/assets/20124029/29d7c6a8-789a-43eb-af9b-c40aeced6c0e)
