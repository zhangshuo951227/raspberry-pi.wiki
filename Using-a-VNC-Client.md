Again, there are many VNC clients, of which “VNCViewer” (http://www.realvnc.com) is available for most platforms.
When you first run VNCViewer, you will see the following：![](https://user-images.githubusercontent.com/27657544/27080784-5ef7e206-5078-11e7-8bd7-049d51ea2a8c.png)
You may need the information as following:
IP: 10.80.89.132
subnet: 255.255.255.0
gateway: 10.80.89.254

DNS: 164.124.101.2
117.16.191.6

Enter the IP address of your Raspberry Pi, append :1 (to indicate the port) and click on “Connect”. You will then get a warning message. Just click 'Continue'.

The following window will then popup for you to enter your password (“raspberry”).
Next, you have a choice to make your own group, like this: ![](https://user-images.githubusercontent.com/27657544/27080785-5efd010a-5078-11e7-9f70-cdd6f74cb5b4.png)
Finally, the VNC window itself should appear. You will be able to use the mouse and do everything as if you were using the Pi's keyboard mouse and monitor, except through your other computer.
As with SSH, since this is working over your network, your Pi could be situated anywhere, as long as it is connected to your network.
Different from the old version, you don’t have to install VNC server in your raspberry pi.
