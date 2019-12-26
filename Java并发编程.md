# 1.线程基础、线程之间的共享协作
##  1.基础概念
 *    CPU核心数和线程数的关系  核心数：线程数 1:1；超线程技术-1:2
 *    CPU时间片轮转机制 RR调度-每个进程分配时间段 进程没跑完剥夺 时间内跑完CPU进行切换；上下文切换
 *    什么事进程和线程 进程：程序运行进行资源分配的最小单位，一个进程内部可能有多个线程，进程与进程之间相互独立；线程：CPU调度的最小单位，依附于进程，共享进程资源
 * 并行和并发 并行：同一时刻处理事情的能力 并发：与单位时间相关，单位时间内处理事情的能力
 * 高并发编程的意义、好处和注意事项 充分利用CPU的资源、加快响应时间、代码模块化异步化  线程共享资源可能存在冲突、死锁；线程数太多可能搞垮机器
* JAVA里的程序天生是多线程的
* * public class Test01 {
* * 	public static void main(String[] args) {
* * 		ThreadMXBean threadMXBean = ManagementFactory.getThreadMXBean();
* * 		ThreadInfo[] threadInfos = threadMXBean.dumpAllThreads(false, false);
* * 		for (ThreadInfo info : threadInfos) {
* * 			System.out.println("id:" + info.getThreadId() + " name:" + info.getThreadName());
* * 		}
* * 	}
* * }

* id:5 name:Attach Listener
* id:4 name:Signal Dispatcher
* id:3 name:Finalizer
* id:2 name:Reference Handler
* id:1 name:main

# 2.线程的并发工具类
# 3.线程原子操作CAS
# 4.显示锁和AQS
# 5.并发容器
# 6.线程池和Exetor框架
# 7.线程安全
# 8.JMM和底层原理
# 9.实战项目-并发任务执行框架
# 10.实战项目-性能优化实践
