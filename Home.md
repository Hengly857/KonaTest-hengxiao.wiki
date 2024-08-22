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
* Serial GC
* java -XX:+UseSerialGC -XX:+PrintGC -XX:+PrintGCDetails -Xloggc:gc_serial.log GCTest
* Parallel Scavenge
* java -XX:+UseParallelGC -XX:+PrintGC -XX:+PrintGCDetails -Xloggc:gc_parallel.log GCTest
* G1GC
* java -XX:+UseG1GC -XX:+PrintGC -XX:+PrintGCDetails -Xloggc:gc_g1.log GCTest
* ZGC
* java -XX:+UseZGC -XX:+PrintGC -XX:+PrintGCDetails -Xloggc:gc_z.log GCTest
* Shenandoah GC
* java -XX:+UseShenandoahGC -XX:+PrintGC -XX:+PrintGCDetails -Xloggc:gc_shenandoah.log GCTest
### 4.查看 GC 日志:运行完每个命令后，查看生成的 GC 日志文件，了解不同 GC 的各个阶段和暂停时间的差异
* cat gc_serial.log
* cat gc_parallel.log
* cat gc_g1.log
* cat gc_z.log
* cat gc_shenandoah.log

### 5. 分析 GC 日志
在 GC 日志中，可以看到GC事件的时间戳:
* GC 类型：如 Minor GC 或 Full GC。
* 内存使用情况：GC 前后的内存使用情况。
* 暂停时间：GC 过程中应用程序的暂停时间。
### 6. 比较各个 GC 的特点
* 通过分析生成的日志，比较各个 GC 的特点：
* Serial GC：适合小型应用，简单易用，但在大堆内存下可能导致较长的停顿时间。
* Parallel Scavenge：适合多核处理器，能有效利用 CPU 资源，适合吞吐量优先的场景。
* G1GC：适合大内存应用，能够控制停顿时间，适合需要低延迟的应用。
* ZGC：低延迟的垃圾收集器，适合需要大内存和低停顿时间的应用。
* Shenandoah GC：与 ZGC 类似，提供低停顿时间，适合大规模应用。
## 任务二

## 任务三

