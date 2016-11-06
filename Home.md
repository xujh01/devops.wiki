# nginx 常用命令
## 启动
   nginx.exe
## 关闭
   nginx.exe -s stop
##重启
  nginx.exe -s reload

# nginx 配置
 ** worker_processes  1**;  //工作的子进程数，可修改，太大无益，因为会争用cpu，一般设置为 CPU数*核数

  windows 查看进程命令
  tasklist /FI "imagename eq nginx.exe"
  


  

 
