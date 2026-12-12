# 26F-CST8915-Lab7-HusseinDawod-040971906

## YouTube Demo Link
https://youtu.be/juIAxp9bgrU

## Whether RabbitMQ is a stateless or stateful application

RabbitMQ is a stateful application because it needs to be able to hold the information to direct to the queue that requires it, also so messages are not lost even if the consumer is down.

## The implications of running RabbitMQ without persistent storage

The implications are that the messages would be discarded during recovery after an unexpected event, like a crash or a restart. Non-persistent storage would not survive a node restart. As well, transient or non-persistent queues are deprecated.

## What happens when the RabbitMQ pod is deleted or restarted

When the RabbitMQ pod is deleted, all the information is lost, nothing is present anymore, and it's unrecoverable. This would be the case during deletion, whether the storage was temporary or persistent. If it is restarted, the message broking system still exists but the information is not there anymore since, in this lab, it does not have persistent storage according to the YAML file.

## Potential solutions to this problem (research-based)
The potential solution for this problem is to use Persistent Volumes (PVs), so that any data, such as messages in the queue or in different queues, would still be present and would not be lost.


## Does using Azure Service Bus solve the issues identified with RabbitMQ Configuration in this Lab?
Yes because Azure Service Bus is a fully managed service for message broking that provides reliable messaging capabilities. It has something called namespaces that involves multiple message brokers and within each broker are multiple messaging stores that store any message needed. Namespaces help with maintaining memory so then the fact that RabbitMQ in this lab doesn't involve persistent storage isn't going to be a problem when using Azure Service Bus.
