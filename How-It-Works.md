* [Process Model](Process-Model)
* [Labor](Labor)
  - [Manager](Manager)
  - [Worker](Worker)
* [Actor](Actor)
  - [Cmd](Cmd)
  - [Module](Module)
  - [Step](Step)
  - [Session](Session)
* [Channel](Channel)
* [Codec](Codec)

![nebula process](image/nebula_process.png)
&nbsp;&nbsp;&nbsp;&nbsp;Nebula's process model is shown above and consists of manage processes and worker processes. When booting, the boot program first creates the manage process, the manage process reads the configuration file, and then binds the host, listens on the port, and fork worker processes.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;The manage process is responsible for monitoring and managing the worker process, communicating with the registration center to report current node information, receiving other node information, configuring delivery, receiving a new connection, and transmitting the connection file descriptor to the worker process.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;The work process is responsible for data transmission and processing.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;Two (control flow and data flow) UnixSocket communication between the management process and the work process.<br/>