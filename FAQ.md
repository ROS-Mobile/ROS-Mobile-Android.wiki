_How can I use mobile data together with a WLAN connection, for usage of the GPS map?_ <br/>
Go to developer options and activate "Mobile data always active" <br/>
<br/>
_I can connect with the Master and send messages to the system but can not receive any?_ <br/>
Make sure you set the ROS environmental variables on the host system properly:
```
export ROS_IP=SYSTEM_IP
export ROS_MASTER_URI=http://$ROS_IP:11311
export ROS_HOSTNAME=$ROS_IP
```
<br/>