# 一、epoll背景

## 1. 核心定位

首先明确一点，**epoll 的核心定位：基于对多个 fd 等待的就绪事件通知机制**。它的本质依然是“等”加“通知”，目的和 select、poll 是一样的。

按照 man 手册的说法，epoll 是**为处理大批量句柄而作了改进的 poll。**

它是在 2.5.44 内核中被引进的（epoll(4) is a new API introduced in Linux kernel 2.5.44）。**它几乎具备了之前所说的一切优点，被公认为 Linux2.6 下性能最好的多路 I/O 就绪通知方法。**

但是，它在底层实现上迎来了翻天覆地的变化。

## 2. epoll产生原因

回顾一下我们上一节讲的 poll 的痛点：**poll 随着用户 fd 的增多，效率会发生一定程度的降低。**

但是高并发场景迫切需要一个不需要重复拷贝，且只返回就绪 fd 的机制。

需要特别提醒的是，**epoll 的实现原理、接口使用，和 select/poll 差别非常大！**

它不再使用一个巨大的数组去轮询，而是采用了事件驱动（Event-Driven）的红黑树加就绪链表结构。

# 二、epoll接口

## 1. epoll_create

要使用 epoll，第一步必须先创建一个 epoll 句柄。

```c
int epoll_create(int size);
```

这个接口的作用是创建一个 epoll 模型。

`size` 这个参数在过去（老版本内核）是用来告诉内核你需要监听的文件描述符上限，但是现在已经被忽略了。你随便传一个大于 0 的数字即可。

它成功时**返回一个文件描述符，代表着这个 epoll 实例**；失败则返回 -1。

## 2. epoll_ctl

创建完模型后，我们需要控制要监听的文件描述符，这时就要用到 `epoll_ctl`。

```c
int epoll_ctl(int epfd, int op, int fd, struct epoll_event *event);
```

这个接口的本质是：**用户告诉内核，你要帮我关心哪个 fd，上面的什么 event 事件。**它的参数含义如下：

- `epfd`：就是刚才 `epoll_create` 返回的句柄。
- `op`：操作类型，比如 `EPOLL_CTL_ADD`（添加）、`EPOLL_CTL_MOD`（修改）、`EPOLL_CTL_DEL`（删除）。
- `fd`：你要监听的目标文件描述符。
- `event`：告诉内核你要监听什么事件。

成功返回0，失败返回-1并设置`errorno`。

## 3. struct epoll_event结构体

```c
struct epoll_event {
    uint32_t     events;      /* Epoll events */
    epoll_data_t data;        /* User data variable */
};
```

`events` 成员表示事件类型，和 poll 基本一致。目前够用的核心事件有：

- `EPOLLIN`：表示对应的文件描述符可以读（包括对端 SOCKET 正常关闭）。
- `EPOLLOUT`：表示对应的文件描述符可以写。

`data`用于维护用户自己的数据，常见的是`fd`。

## 4. epoll_wait

```c
int epoll_wait(int epfd, struct epoll_event *events, int maxevents, int timeout);
```

最后，就是最核心的等待接口 `epoll_wait`。

这个接口的本质是：**内核通知用户，你让我关心的那些 fd 上面的哪些事件已经就绪。**参数拆解如下：

- `epfd`：依然是 epoll 句柄。
- `events`：这是一个由用户提供的内核已经就绪的文件描述符的数组，内核会把就绪的事件信息填入这个数组中。

- `maxevents`：告诉内核这个数组的长度。
- `timeout`：超时时间，单位是毫秒，同 poll 一致。

**它成功时返回就绪的 fd 个数，失败返回 -1。**

## 5. 总结

| 对比项           | select      | poll             | epoll                  |
| ---------------- | ----------- | ---------------- | ---------------------- |
| fd 存储方式      | 位图        | 数组             | 内核红黑树             |
| fd 数量限制      | 通常 1024   | 无固定上限       | 无固定上限             |
| 重复传递监听集合 | 每次需要    | 每次需要         | 不需要                 |
| 遍历方式         | 遍历全部 fd | 遍历全部 fd      | 直接获取就绪事件       |
| 就绪事件存储     | 无独立队列  | 无独立队列       | 内核就绪队列           |
| 时间复杂度       | O(n)        | O(n)             | 与就绪事件数量相关     |
| 性能特点         | fd 少时适用 | 比 select 更灵活 | 大量并发连接时更有优势 |

***

在刚开始，我们所学的`select`，接口只有一个：

```c
int select(int nfds, fd_set *readfds, fd_set *writefds, fd_set *exceptfds, struct timeval *timeout);
```

它的`fd`存储方式比较草率且可容纳`fd`数量非常有限，存储方式就是一个位图，并且输入输出不解耦，三个`fd_set*`都是输入输出型参数，设计十分臃肿。

***

到了`poll`，接口是：

```c
int poll(struct pollfd *fds, nfds_t nfds, int timeout);
```

它把`fd`用`struct pollfd fds[]`数组存储起来，大大增加了`fd`数量上限，而且它为单个`fd`设计的`struct pollfd`结构体：

```c
struct pollfd {
    int   fd;       /* file descriptor */
    short events;   /* requested events */
    short revents;  /* returned events */
};
```

设计非常巧妙，将输入与输出解耦，`events`用作输入，`revents`用作输出。

***

到了`epoll`，它存储`fd`的方式变为红黑树，并将控制`fd`的方法解耦出来，用内核维护监听集合，通过就绪队列直接获取就绪事件，减少无效遍历。

# 三、epoll原理

## 1. epoll 模型

![image-20261220165339932](./assets/image-20261220165339932.png)

**`epoll`模型包括三要素：红黑树、就绪队列与回调机制。**

- 红黑树的`key`为`fd`，用于存储对应`fd`的相关信息。
- 就绪队列：本质是内核告诉用户，哪一个`fd`上的哪些事件已经就绪了。
- 回调机制：底层特定`fd`上有数据就绪，就会自动进行回调，**所谓回调，就是激活红黑树节点到就绪队列中**。内核中一个数据结构对象并不只能属于一种数据结构，因此，**所谓激活节点，就是把节点链入到就绪队列中。**

## 2. 关联接口

我们将接口对应上内核：

- `epoll_create`：就是创建`epoll`三要素：红黑树、就绪队列、回调机制。在创建回调机制时，内核会为每个`fd`都创建一个回调机制，因此省去了`OS`查找对应节点并激活的时间，不需要去遍历红黑树。
- `epoll_ctl`：对红黑树节点进行操作，增删改，激活对应`fd`的回调机制。只有这一步是需要遍历（部分）红黑树的。
- `epoll_wait`：检测`fd`就绪，回调激活节点，这些操作都是`OS`自己完成的，这整套`epoll`机制本质是`OS`自动检测`fd`就绪的机制。**而`epoll_wait`的任务只需要关心就绪队列即可。如果有对应`fd`的节点，直接拿就行；如果没有就等待`timeout`。因此，它检测是否有`fd`就绪的时间复杂度是O( 1 )。**

## 3. 关联内核

**问题一：**怎么看待就绪队列？

- **内核向就绪队列激活节点，用户向就绪队列获取节点，就绪队列本质就是一个基于事件就绪的生产者消费者模型。因此，`epoll`接口是线程安全的，`epoll`接口操作时不需要加锁。**

**问题二：**获取就绪事件，如果缓冲区大小不够了怎么办？

- 不影响！**因为就绪队列本质是生产者消费者模型，一次拿不完所有的，内核会默认保留着，等着下次拿。**
- 细节：内核在处理就绪事件时，会严格按照0下标开始，依次拷贝保存就绪事件和`fd`，因此应用层处理就绪事件时，处理的全是就绪的，基本不需要非法检测。

<img src="./assets/image-20261220215024972.png" alt="image-20261220215024972" style="zoom: 200%;" />

## 4. 回调机制

我们知道，回调机制主要是在`epoll_ctl`注册，它的大致流程如下：

内核大致执行以下操作：

1. 创建一个 `epitem`，记录被监听的文件及事件。
2. 将 `epitem` 插入 `eventpoll` 的红黑树 `rbr`。
3. 调用目标文件的 `f_op->poll()`。
4. 通过 `poll_table` 将 epoll 的等待队列回调注册到目标文件的等待队列中。

这里最关键的是第 3、4 步。

![image-20261221135247621](./assets/image-20261221135247621.png)

## 5. 总结

1. 调用`epoll_create`时会创建`struct eventpoll`（`epoll`结构体），其中包含两个字段：`rb_root`和`rd_list`。
2. `rb_root`是红黑树，节点是`epitem`，**每次添加事件调用`epoll_ctl`都会创建这个结构体`epitem`**（红黑树增删改方便高效）；`rd_list`是一个链表，用来存放就绪事件的`epitem`，是**就绪队列**。
3. 所有添加到`epoll`的事件都会和设备驱动建立回调关系，回调关系链在`struct sock`的等待队列中，就绪时就会调用回调函数添加到`rd_list`。
4. 当用户调用`epoll_wait`时，会将`rd_list`中的就绪事件拷贝到前面的输出型参数中。

***

个人理解：

调用`epoll_create`会创建`struct eventpoll`，并用`rb_root`创建红黑树，调用`epoll_ctl`会创建`struct epitem`结构体，并将对应`fd`回调函数注册到`struct sock`的等待队列中，一旦有事件就绪就会去遍历等待队列，调用回调函数进入就绪队列。

