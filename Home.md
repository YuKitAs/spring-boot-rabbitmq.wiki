This app followed the official [RabbitMQ tutorials](https://www.rabbitmq.com/tutorials/tutorial-one-spring-amqp.html) to implement a sender and a receiver with Spring Profiles.

# Tut1 - Getting Started

![](https://www.rabbitmq.com/img/tutorials/python-one.png)

Simply accepting and forwarding messages.

# Tut2 - Work Queues

![](https://www.rabbitmq.com/img/tutorials/python-two.png)

Distribute time-consuming tasks among multiple workers. A worker process running in the background will pop the tasks and eventually execute the job.

# Tut3 - Publish/Subscribe

![](https://www.rabbitmq.com/img/tutorials/bindings.png)

Sending messages to many consumers at once with the help of an exchange, which receives messages from producers and pushes them to queues. In this tutorial, the *fanout* exchange is used to broadcast messages to all the queues.

# Tut4 - Routing

![](https://www.rabbitmq.com/img/tutorials/python-four.png)

Directing messages to certain receivers using the *direct* exchange based on routing keys.

# Tut5 - Remote Procedure Call (RPC)

![](https://www.rabbitmq.com/img/tutorials/python-six.png)

A client sends a request message (using the *direct* exchange based on routing key `rpc`) to a RPC server which returns Fibonacci numbers.