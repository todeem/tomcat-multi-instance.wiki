修改脚本内的tomcat安装目录即可   
赋予可执行权限，并拷贝到/var/spool/cron/下（或自行修改路径）   

```shell
#将checkTomcatService.cron任务脚本增加到crond任务内
echo  '*/1 * * * * /bin/bash /var/spool/cron/checkTomcatService.cron > /dev/null 2>&1' >> /var/spool/cron/root

#重启crond服务
service  crond restart
```