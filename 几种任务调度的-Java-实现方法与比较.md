Timer
相信大家都已经非常熟悉 java.util.Timer 了，它是最简单的一种实现任务调度的方法，下面给出一个具体的例子：
`
package com.ibm.scheduler; 
 import java.util.Timer; 
 import java.util.TimerTask; 

 public class TimerTest extends TimerTask { 

 private String jobName = ""; 

 public TimerTest(String jobName) { 
 super(); 
 this.jobName = jobName; 
 } 

 @Override 
 public void run() { 
 System.out.println("execute " + jobName); 
 } 

 public static void main(String[] args) { 

 Timer timer = new Timer(); 

 long delay1 = 1 * 1000; 

 long period1 = 1000; 

 // 从现在开始 1 秒钟之后，每隔 1 秒钟执行一次 job1 

 timer.schedule(new TimerTest("job1"), delay1, period1); 

 long delay2 = 2 * 1000; 

 long period2 = 2000; 

 // 从现在开始 2 秒钟之后，每隔 2 秒钟执行一次 job2

 timer.schedule(new TimerTest("job2"), delay2, period2); 

 } 
 } 
 Output: 
 execute job1 
 execute job1 
 execute job2 
 execute job1 
 execute job1 
 execute job2 

`