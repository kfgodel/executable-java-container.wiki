This page describes how to install and run the container as a service on windows an linux platforms

# Service on linux
The `bin/wrapper.sh` script file already works as a service script.  

To be ubuntu compliant in my linux machine I create a little script

> sudo vim /etc/init.d/servicename  

```bash
#! /bin/sh
### BEGIN INIT INFO
# Provides:          servicename
# Required-Start:    $remote_fs $syslog
# Required-Stop:     $remote_fs $syslog
# Should-Start:      $portmap
# Should-Stop:       $portmap
# X-Start-Before:    nis
# X-Stop-After:      nis
# Default-Start:     2 3 4 5
# Default-Stop:      0 1 6
# X-Interactive:     false
# Short-Description: A java application made service
# Description:       This script declares the java service and its relation with other services
### END INIT INFO


# Some things that run always
touch /var/lock/servicename

# Carry out specific functions when asked to by the system
case "$1" in
  start)
    echo "Starting servicename"
    /usr/local/myapp/bin/wrapper.sh start
    ;;
  stop)
    echo "Stopping servicename"
    /usr/local/myapp/bin/wrapper.sh stop
    ;;
  *)
    echo "Usage: /etc/init.d/servicename {start|stop}"
    exit 1
    ;;
esac

exit 0
```

> sudo chmod a+r,a+x /etc/init.d/servicename  

(Make it executable)

> sudo update-rc.d servicename start 99 2 3 4 5 . stop 00 0 1 6 .  

(add the service to runlevels 2 3 4 5 with priority 99)

Then to start or stop the service
> sudo service servicename start  
or  
> sudo /etc/init.d/servicename start


# Services on windows

# Multiple instances