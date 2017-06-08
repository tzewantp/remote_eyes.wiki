This is the software design for the Gateway.

Rationale:
At the BeagleBone gateway, let’s visualise two tasks running – one that listens to Xbee messages from the sending ZigBee node, and another that publish the received messages to the MQTT broker. We can foresee that it will be inefficient to run both tasks in a continuous loop. This is because the second task can stall if network connectivity is not stable.  This will then hold up the first task. Anticipating this issue, we can think of using threads in Python. 

A simple example has been written to test out this approach. This example consists of a listening thread for the XBee and another thread for inserting MQTT messages. Both threads access a common queue. 

Refer to this block diagram:

![https://github.com/tzewantp/remote_eyes/blob/master/software_design_for_gateway.jpg](Software Design)