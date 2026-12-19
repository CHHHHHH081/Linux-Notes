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

