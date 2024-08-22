# KonaJDK开源课题实战
## 任务一
### 1.在linux系统部署jdk
![image](https://github.com/user-attachments/assets/8f24c953-fd79-4e0f-9994-5692ee778fdd)
### 2.创建测试用例：创建一个简单的 Java 测试用例，模拟内存分配并触发 GC
```java
public class GCTest {
    public static void main(String[] args) {
        // 模拟内存分配
        for (int i = 0; i < 300; i++) {
            byte[] allocation = new byte[1_000_000]; // 分配 1MB 的内存
            System.out.println("Allocated " + (i + 1) + " MB");
            try {
                Thread.sleep(100); // 暂停一会儿以便观察 GC
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        }
    }
}
```
### 3.使用不同的 GC 参数运行测试用例
* Serial GC:java -XX:+UseSerialGC -XX:+PrintGC -XX:+PrintGCDetails -Xloggc:gc_serial.log GCTest
* Parallel Scavenge:java -XX:+UseParallelGC -XX:+PrintGC -XX:+PrintGCDetails -Xloggc:gc_parallel.log GCTest
* G1GC:java -XX:+UseG1GC -XX:+PrintGC -XX:+PrintGCDetails -Xloggc:gc_g1.log GCTest
* ZGC:java -XX:+UseZGC -XX:+PrintGC -XX:+PrintGCDetails -Xloggc:gc_z.log GCTest
* Shenandoah GC:java -XX:+UseShenandoahGC -XX:+PrintGC -XX:+PrintGCDetails -Xloggc:gc_shenandoah.log GCTest
### 4.查看 GC 日志:运行完每个命令后，查看生成的 GC 日志文件，了解不同 GC 的各个阶段和暂停时间的差异
* cat gc_serial.log
* cat gc_parallel.log
* cat gc_g1.log
![image](https://github.com/user-attachments/assets/cde5d800-19d2-4d65-b821-3b5256a1f1b2)
 ** GC开始信息：
[29.776s][info][gc,start    ] GC(54) Pause Young (Concurrent Start) (G1 Humongous Allocation)
* 时间戳: 29.776s 表示GC事件开始时的时间。
* GC编号: GC(54) 表示这是第54次GC事件。
* GC类型: Pause Young (Concurrent Start) 表示这是一次年轻代的GC，且是并发开始。
* 原因: (G1 Humongous Allocation) 表示此次GC是由于G1垃圾回收器检测到大对象的分配。
<br>
GC任务信息：
[29.776s][info][gc,task     ] GC(54) Using 2 workers of 2 for evacuation
* 工作线程: 使用了2个工作线程来进行对象的搬迁（evacuation）。
<br>
** GC阶段信息
[29.777s][info][gc,phases   ] GC(54)   Pre Evacuate Collection Set: 0.1ms
[29.777s][info][gc,phases   ] GC(54)   Merge Heap Roots: 0.0ms
[29.777s][info][gc,phases   ] GC(54)   Evacuate Collection Set: 0.2ms
[29.777s][info][gc,phases   ] GC(54)   Post Evacuate Collection Set: 0.2ms
[29.777s][info][gc,phases   ] GC(54)   Other: 0.1ms
各阶段耗时:
Pre Evacuate Collection Set: 预搬迁集合的时间为0.1毫秒。
Merge Heap Roots: 合并堆根的时间为0.0毫秒。
Evacuate Collection Set: 搬迁集合的时间为0.2毫秒。
Post Evacuate Collection Set: 后搬迁集合的时间为0.2毫秒。
Other: 其他操作的时间为0.1毫秒。
<br>
** 堆状态信息
[29.777s][info][gc,heap     ] GC(54) Eden regions: 1->0(18)
[29.777s][info][gc,heap     ] GC(54) Survivor regions: 0->0(3)
[29.777s][info][gc,heap     ] GC(54) Old regions: 1->1
[29.777s][info][gc,heap     ] GC(54) Archive regions: 2->2
[29.777s][info][gc,heap     ] GC(54) Humongous regions: 10->0
Eden regions: 从1个Eden区减少到0个，表明所有对象都已搬迁。
Survivor regions: Survivor区保持不变，均为0。
Old regions: 老年代区域保持不变，均为1。
Archive regions: 存档区域保持不变，均为2。
Humongous regions: 从10个大对象区域减少到0个，表明大对象已成功处理。
<br>
** Metaspace信息
[29.777s][info][gc,metaspace] GC(54) Metaspace: 204K(384K)->204K(384K) NonClass: 197K(256K)->197K(256K) Class: 7K(128K)->7K(128K)
Metaspace: 表示元空间的使用情况，未发生变化。
NonClass: 非类的元空间使用情况。
Class: 类的元空间使用情况。
<br>
** GC总结信息
 [29.777s][info][gc          ] GC(54) Pause Young (Concurrent Start) (G1 Humongous Allocation) 11M->1M(32M) 0.688ms
. 内存变化: 堆内存从11MB减少到1MB，当前堆大小为32MB。
 总耗时: 此次GC的总耗时为0.688毫秒。
 CPU使用信息
 [29.777s][info][gc,cpu      ] GC(54) User=0.00s Sys=0.00s Real=0.00s
 CPU时间: 用户态和系统态的CPU时间均为0.00秒，表明此次GC几乎没有CPU开销。
<br>
* cat gc_z.log
* cat gc_shenandoah.log

### 5. 分析 GC 日志
在 GC 日志中，可以看到：
* GC事件的时间戳。
* GC 类型：如 Minor GC 或 Full GC。
* 内存使用情况：GC 前后的内存使用情况。
* 暂停时间：GC 过程中应用程序的暂停时间。
### 6. 比较各个 GC 的特点
通过分析生成的日志，比较各个 GC 的特点：
* Serial GC：适合小型应用，简单易用，但在大堆内存下可能导致较长的停顿时间。
* Parallel Scavenge：适合多核处理器，能有效利用 CPU 资源，适合吞吐量优先的场景。
* G1GC：适合大内存应用，能够控制停顿时间，适合需要低延迟的应用。
* ZGC：低延迟的垃圾收集器，适合需要大内存和低停顿时间的应用。
* Shenandoah GC：与 ZGC 类似，提供低停顿时间，适合大规模应用。
## 任务二

## 任务三

