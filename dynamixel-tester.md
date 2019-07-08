The dynamixel tester is made to be able to manually test via code if the dynamixel is able to turn or not. When the program is ran the dynamixel should go back and forth to two specified positions with a small delay between them. If it is not working there might be a problem with the way the dynamixel has been set up or something is not running or something what shouldn’t be running is.
#!/usr/bin/env python

import rospy
from dynamixel_workbench_msgs.srv import DynamixelCommand

def call_dymanixel_service(setpoint):
    rospy.wait_for_service('dynamixel_workbench/dynamixel_command')
    try:
        dyna_srv = rospy.ServiceProxy('dynamixel_workbench/dynamixel_command', DynamixelCommand)
        resp = dyna_srv('', 1, 'Goal_Position', setpoint)
        print resp
        return resp.comm_result
    except rospy.ServiceException, e:
        print "Service call failed: %s"%e

if __name__ == '__main__':
    try:
        call_dymanixel_service(0)
        rospy.sleep(1)
        call_dymanixel_service(4095)
    except rospy.ROSInterruptException:
        pass
Look if the service 'dynamixel_workbench/dynamixel_command' is available.
    rospy.wait_for_service('dynamixel_workbench/dynamixel_command')

if it is not print "Service call failed: %s". 
    except rospy.ServiceException, e:
        print "Service call failed: %s"%e

Please check if the dynamixel controller is running, if not please check if the dynamixel_workbench_controllers is running. This is launched by opening a terminal and launching the controller. And be sure to check if the correct port is used and the correct baud rate. Also check the basic.yaml file to see if all dynamixel are properly configured.
	roslaunch dynamixel_workbench dynamixel_workbench_controllers
When it is available, specify which part of the service is going to be used.
    try:
        dyna_srv = rospy.ServiceProxy('dynamixel_workbench/dynamixel_command', DynamixelCommand)

This service has in the following syntax and is served by the 'single_dynamixel_monitor' node. So to use the service the id of the dynamixel needs to be supplied as well as the correct address on which the value needs to be written, in this case 'Goal_Position', and lastly but most important the actual value which the motor is supposed to go to.
string command

uint8 id
string addr_name
int32 value

---

bool comm_result
set the goal position to the specified number.
        resp = dyna_srv('', 1, 'Goal_Position', setpoint)

in the main program the setpoints to where the motor should go is specified and the time it should wait between actuation.
if __name__ == '__main__':
    try:
        call_dymanixel_service(0)
        rospy.sleep(1)
        call_dymanixel_service(4095)
