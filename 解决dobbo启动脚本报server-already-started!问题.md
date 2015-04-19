> PIDS=`ps -f | grep java | grep -v "$CONF_DIR" |awk '{print $2}'`  
> 这个里面会将grep进程号打印出来，造成PIDS永远不为空字符串  
> 解决方法：忽略grep行  
> PIDS = `ps -f | grep -v grep | grep java | grep -v "$CONF_DIR" | awk '{print $2}'`  