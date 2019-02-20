# Java NIO前世今生

Java NIO是由Java 1.4引进的异步IO

Java NIO由以下几个核心部分组成

- Channel
- Buffer
- Selector

IO 与 NIO 的区别主要体现在三个方面

- IO 基于流（Stream oriented）,而NIO是基于Buffer（Buffer oriented）
- IO 操作是阻塞的，而NIO操作是非阻塞的
- IO 没有Selector概念，而NIO有Selector概念



### Stream 与 Buffer的区别

传统的IO是面向字节流或字符流的，而在NIO中，抛弃了传统的IO流，引入了`Channel`与`Buffer`的概念。在NIO中，我们只能从`Channel`中读取数据到`Buffer`中，或将数据从`Buffer`中写入到`Channel`.

`流操作`是指我们在一般的IO操作中，我们以流的方式顺序从一个Stream中读取一个或多个字节，因此我们也就不能随意改变读取指针的位置。

`Buffer`操作明显与IO不同，我们首先需要从Channel中读取数据到Buffer中，当Buffer中有数据后，我们就可以对这些数据进行操作了，不像IO那样是顺序操作，NIO中我们可以随意的读取任意位置的数据。

### 阻塞与非阻塞

我们都知道IO是阻塞的，当我们调用read方法时，那么这个调用线程会一直阻塞到读取完成。而NIO是非阻塞的，当我们调用read方法时，如果有数据，则read读取并返回。如果没有数据，则read直接返回，而不会阻塞当前线程。

### Selector

Selector是NIO种才有的概念，也是NIO可以按照非阻塞方式执行IO的关键。通过Selector，一个线程可以监听多个Channel的IO事件，当我们向一个Selector中注册了Channel后，Selector内部的机制就可以自动地为我们不断地查询这些注册的Channel是否有已经就绪的IO事件，通过Selector机制，我们就可以简单地使用一个线程搞笑地管理多个Channel了。