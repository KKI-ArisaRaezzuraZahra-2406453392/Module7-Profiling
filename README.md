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