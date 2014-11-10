Hi 

We are now supporting the simulation of multiple workflows. We have changed the dax path from a string to be a list of a string. The WorkflowParser would look into all the string path and parse each file. The task id is cumulative and all the tasks share the same namespace. 
To see an example, please try org.workflowsim.examples/WorkflowSimMultipleWorkflowsExample1.java 
You may use it to develop multiple-workflow scheduling algorithms.
Please let me know if you have any feedback. 

Thanks, 

Weiwei 