The end link present position node is made to be able to send encoder data to the main program. This is used to create the 3D model in Rviz which simulates the actual position of the arm.
import rospy
from dynamixel_workbench_msgs.msg import DynamixelStateList, DynamixelState
from std_msgs.msg import Float64
from math import pi
class EndLinkCurrentPosition():

    def __init__(self):
        rospy.init_node('end_link_current_position')
        self.pub = rospy.Publisher('/move_group/fake_controller_joint_states', Float64, queue_size=10)
        rospy.Subscriber("/dynamixel_workbench/dynamixel_state", DynamixelStateList, self.callback)
        rospy.spin()

    def callback(self, msg):
        present_pos = msg.dynamixel_state[0].present_position
        present_pos_rad = (float(present_pos)/4095)*(2*pi)-pi
        rospy.loginfo('present_position: {}'.format (present_pos))
        rospy.loginfo('present_position: {}'.format (present_pos_rad))
        self.pub.publish(present_pos_rad)


if __name__ == "__main__":
        EndLinkCurrentPosition()
Initialize the node 
    def __init__(self):
        rospy.init_node('end_link_current_position')

Initialize the publisher which publishes the encoder data to '/move_group/fake_controller_joint_states'.
        self.pub = rospy.Publisher('/move_group/fake_controller_joint_states', Float64, queue_size=10)

initialize the subscriber which subscribes to "/dynamixel_workbench/dynamixel_state"  to read the encoder data.
        rospy.Subscriber("/dynamixel_workbench/dynamixel_state", DynamixelStateList, self.callback)

Define what the present position is.
        present_pos = msg.dynamixel_state[0].present_position

Translate this value from setpoint to radians which the main program can use.
        present_pos_rad = (float(present_pos)/4095)*(2*pi)-pi

Publish the value to '/move_group/fake_controller_joint_states'.
        self.pub.publish(present_pos_rad)
