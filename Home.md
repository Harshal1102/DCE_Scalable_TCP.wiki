Welcome to the DCE_Scalable_TCP wiki!

### 5/10 to 12/10 

Harshal -

1. Installed DCE.

2. As instructed by Apoorva ma'am, created a 3 node topology.

3. Ran the DCE-iperf code using the scalable TCP on both Linux and ns-3 stack.

### 12/10 to 20/10
1. Dusshera holidays

### 12/10 to 19/10
1. Installation of DCE completed.

### 19/10 to 26/10 

1. Meeting with Mohit sir on 19th and we got instructions to use a dumbbell topology.

2. Understood what was expected from us in the project.

### 26/10 to 2/11

Khanak and Sravani-

1. On 30/10, we Attempted to execute the plotshell.sh to plot individual graphs of cwnd data of both Linux and ns-3 stack.

2. On 31/10, we met Apoorva ma'am and ran the dumbbell topology to plot individual graphs of cwnd data of both Linux and ns-3 stack and cleared their doubts.

3. On 1/11, created a GitHub Repository.

### 2/11 to 9/11

Khanak, Harshal, Sravani-

1. On 2/11, during lab hours we ran the dumbbell topology on scalable TCP on both Linux and ns-3 stack using a different python parsing code.
 
2. On 2/11, we plotted the overlapping graphs cwnd data of both Linux and ns-3 stack and pushed into GitHub.(overlap 1)

3. On 4/11, we plotted the overlapping graphs of Queue Occupancy and pushed into GitHub.(overlap 1)

4. On 4/11, started populating the wiki.

5. On 5/11, we met Apoorva ma'am to inquire about the shape of our graphs.

6. On 5/11, we met Shikha ma'am to clear doubts regarding the research paper on Scalable TCP.

7. On 7/11, we plotted the overlapping graphs for cwnd data and Queue of both Linux and ns-3 stack, by changing the data rate value to 10 Mbps from node to router and 1 Mbps from router to router in dce-gfc-dumbbell.cc file.

8. On.7/11, significant improvement was observed in the plot as we started to achieve overlapping graphs.

9. On 7/11, we pushed those graphs into GitHub.(overlap 2)

10. On 8/11, we ran the topology by disabling fsack and dsack in Linux stack as it is not yet implemented in ns-3.

11. On.7/11, significant improvement was observed in the plot as we started to achieve more overlapping graphs.

12. On 7/11, we pushed those graphs into GitHub.(overlap 3)

13.On 8/11, we ran the topology by disabling the sack and reduced the queue buffer size to 100p from 666p to create more congestion and observe packet drops.
            
14. On 8/11, significant improvement was observed in the plot as we noticed that a previously increasing graph also started to show decreasing behavior which indicated that packet losses were occurring and congestion was being formed.

15. On 8/11, we pushed those graphs into GitHub.(overlap 4)

16. On 8/11, we also ran the simulation for longer duration, i.e. 60 sec instead of 20 sec, as we were not able to observe and analyse packet drops in just 20 sec of simulation.
            
17. On 8/11, Significant improvement was observed in the plot as we were able to analyse the data in a better manner.


### 9/11 to 16/11

Khanak, Harshal, Sravani-

1. On 9/11, we pushed those graphs into GitHub.(overlap 5)

2. On 9/11 we ran the topology again with a bandwidth of 150 Mbps between the routers and the node-router links keeping the queue size as 100p.

3. On 9/11, significant improvement was observed in the plot as we started to notice a lot of activity happening during the simulation. This is because the Scalable TCP is a high-bandwidth Protocol, hence it works best and is highly effective for high bandwidth values. 

4. On 9/11, we observed that the Queue Buffer was starting to saturate and and drop packets, and also recover from the congestion.

5. On 9/11, we pushed those graphs into GitHub.(overlap 6)

6. On 9/11 we ran the topology again with a bandwidth of 100 Mbps between the routers and the node-router links keeping the queue size as 100p.

7. On 9/11, significant improvement was observed in the plot as we started to notice a lot of activity happening during the simulation. However these graphs were more regular than previous graphs. 

8. On 9/11, we pushed those graphs into GitHub.(overlap 7)

9. While trying to simulate for higher bandwidth and queue size we faced memory constraint and hence were unable to run the topology for some parameter values.

10. On 10/11, we started to write a google doc on our project mentioning every detail of our entire process.

11. On 11/11, we ran the topology with higher data rates of 1Gbps between node and router and 2.47 Gbps between routers and observed the graphs. We altered with different Q sizes and saw if the plots had any significant changes in patterns.