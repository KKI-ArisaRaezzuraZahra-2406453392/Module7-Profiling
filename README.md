# Module 7 - Profiling

## JMeter Performance Testing
1. all-student request
    ![Result in Table](assets/test-plan-1.png)
    ![Result in Log File](assets/results-1.png)

2. highest-gpa request
   ![Result in Table](assets/test-plan-2.png)
   ![Result in Log File](assets/results-2.png)

3. all-student-name request
   ![Result in Table](assets/test-plan-3.png)
   ![Result in Log File](assets/results-3.png)


## After Optimize Comparison
> The refactored code effectively optimized the data retrieval and processing, resulting in a much faster response time for all requests. It can be seen in the profiler screenshot below that each request call has met the required 20% performance improvement. In addition, the significant decrease in sample time in JMeter confirms the improvement of the code. 

1. all-student request
   ![Profiler Comparison](assets/compare-all-student.png)
   ![JMeter Result](assets/optimized-jmeter-all-student.png)

2. highest-gpa request
   ![Profiler Comparison](assets/compare-highest-gpa.png)
   ![JMeter Result](assets/optimized-jmeter-highest-gpa.png)

3. all-student-name request
   ![Profiler Comparison](assets/compare-all-student-name.png)
   ![JMeter Result](assets/optimized-jmeter-all-student-name.png)


## Reflection

1. What is the difference between the approach of performance testing with JMeter and profiling with IntelliJ Profiler in the context of optimizing application performance?
> The primary difference between performance testing with JMeter and profiling with IntelliJ Profiler lies in the perspective of the analysis. JMeter operates as a black-box testing tool that simulates real-world usage by sending multiple concurrent requests to the application. Its primary goal is to measure external performance metrics such as throughput, response latency, and error rates, basically checking the performance issue exists when the system is under load. On the other hand, profiling with the IntelliJ Profiler is a white-box analysis that looks inside the Java Virtual Machine (JVM) while the code executes. It tracks the method execution times, thread states, and memory allocations, basically telling which line or call that cause the slowness. So while JMeter identifies the symptoms of slowness from a user's perspective, the profiler identifies the specific lines of code that are responsible for those symptoms.

2. How does the profiling process help you in identifying and understanding the weak points in your application?
> The profiling process helps identify weak points by providing observation data that removes guesswork from the debugging process. By using features like the Flame Graph and Method List, we can see which methods consume a lot of CPU time relative to the rest of the application. It made the refactoring process easier since we know which part of the code need improvement. Without a profiler, these issues might remain hidden behind a generic slow response, without knowing the exact call stack that leads to the bottleneck.

3. Do you think IntelliJ Profiler is effective in assisting you to analyze and identify bottlenecks in your application code?
> IntelliJ Profiler is highly effective for bottleneck analysis because it integrates seamlessly into the development environment, providing accurate data without significantly slowing down the app during testing. The Comparison View allows to overlay baseline and optimized snapshots to verify improvements quantitatively. This is particularly useful for checking whether the 20% performance threshold required has been reached.

4. What are the main challenges you face when conducting performance testing and profiling, and how do you overcome these challenges?
> Outside the refactoring part, I finish doing the testing relatively fast with little to no challenge. But one of the challenges I can think of in performance testing is the environmental inconsistency. Background processes on different computers can make the results vary. One of a way to overcome this is by running JMeter in non-GUI (command line) mode to save local resources and conducting multiple test runs to find a consistent average.

5. What are the main benefits you gain from using IntelliJ Profiler for profiling your application code?
> The primary benefit of using the IntelliJ Profiler is its ability to provide internal visibility into the application's runtime behavior. It allows us to pinpoint exactly which methods are consuming the most CPU cycles or memory by using visualization tools like Flame Graphs and Method Lists. This is especially useful for identifying hidden issues like query problem or inefficient object allocations that may not be obvious from the source code alone. 

6. How do you handle situations where the results from profiling with IntelliJ Profiler are not entirely consistent with findings from performance testing using JMeter?
> When JMeter and IntelliJ Profiler provide inconsistent results, the first step is to analyze the source of the discrepancy. This usually because of the difference between external latency and internal execution time. To handle the inconsistency, I would try to investigate whether the bottleneck is external to the JVM, such as slow network conditions or database locking issues, since those wouldn't appear as heavy CPU usage in a Java profiler.

7. What strategies do you implement in optimizing application code after analyzing results from performance testing and profiling? How do you ensure the changes you make do not affect the application's functionality? 
> Most of my strategies are rooted in the data call retrieval. After identifying a bottleneck, I implement changes such as replacing nested loops with bulk data retrieval (JOIN FETCH) and shifting computational work to the database layer (SQL sorting and limiting). To ensure that these performance optimizations do not break the application's functionality, I rerun the application and make sure the output remains identical from the original baseline data.