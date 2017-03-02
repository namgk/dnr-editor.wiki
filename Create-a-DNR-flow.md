# DNR Flow
A DNR flow is different from a normal Node-RED flow only in that DNR flow has the notion of deployment constraints, or requirements. There are node requirements and link requirements.

In a distributed environment, node requirements specify where and when a node should be running and generating data in an instance of Node-RED. 

Also in a distributed environment, there are multiple instances of a node running on different devices. Link requirement specifies the relationship between these node instances. There are 4 types of link requirements: 1-1, 1-N, N-1, N-N.

DNR Editor allows to specify these requirements on a Node-RED flow.

# Node requirement
To create a node requirement, click on Node Requirements. To edit existing node requirements or applying a requirement to a node, use the drop down menu next to the "Node Requirements" button. If a node on the canvas is selected, the selected requirement will be applied to that node. If no node is selected, a dialog will open allowing edit the existing requirement.

![](https://snag.gy/dzvbOg.jpg)

A node requirement currently supports the specification of location, available memory, available CPU cores and device name. While memory and cpu status are read from the system automatically, location and device name can be set manually. At runtime, the system will assess 

![](https://snag.gy/aUMkdA.jpg)

Once a requirement is created, it is added to the drop down list and can be applied to one or more nodes at the same time by selecting all the nodes and click on the requirement from the drop down list.