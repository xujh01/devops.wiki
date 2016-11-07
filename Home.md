# nginx 常用命令
## 启动
   nginx.exe
## 关闭
   nginx.exe -s stop
##重启
  nginx.exe -s reload

# nginx 配置
  worker_processes：  //工作的子进程数，太大无益，因为会争用cpu，一般设置为 CPU数*核数。

  Event：  一般是配置nginx连接的特性，如worker_connections可配置1个工作子进程同时允许多少个连接。
   
  http:   配置http服务器


  windows 查看进程命令
  tasklist /FI "imagename eq nginx.exe"

  linux 查看进程命令 
  ps -aux|grep nginx

# location 定位
  location可以把网站的不同部分,定位到不同的处理方式上。
  

# rewrite 重写
  Rewrite 正则表达式  定向后的位置 模式
  




  


  

 
