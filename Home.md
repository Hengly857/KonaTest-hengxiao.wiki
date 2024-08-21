# KonaJDK开源课题实战
## 任务一
### 1.在linux系统部署jdk
![image](https://github.com/user-attachments/assets/8f24c953-fd79-4e0f-9994-5692ee778fdd)
### 2.创建测试用例：创建一个简单的 Java 测试用例，模拟内存分配并触发 GC
![image](https://github.com/user-attachments/assets/fafa733c-5368-47f9-83e1-4755a40d31a6)
```java
public class GCTest {
    public static void main(String[] args) {
        // 模拟内存分配
        for (int i = 0; i < 100; i++) {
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
### 3.使用不同GC方法并通过GC日志比较不同GC的差异


## 任务二

## 任务三

