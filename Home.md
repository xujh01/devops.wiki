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
  
  语法： location [=|~|~*|^~] patt {}， 中括号中啥也不写，表示一般匹配。
  因此,大类型可以分为4种：

  location = patt {} [精准匹配]

  location ^~patt{}  [非正则匹配]

  location ~ patt{} [正则匹配]

  location patt{}  [一般匹配]

  优先级：精确匹配>非正则匹配>正则匹配>一般匹配

  location定位流程：

  1.精确匹配

  2.非正则匹配

  3.正则匹配（按正则匹配设置的顺序）

  4.一般匹配（uri最大匹配）
  

# rewrite 重写
  Rewrite 正则表达式  重写后的位置 模式

  模式取值：last,break,redirect,permanent
 
  last:表示完成rewrite,不终止重写后的url匹配，即新的url会再走一遍匹配流程.

  break:终止重写后的匹配

  redirect:返回302临时重定向，地址栏会显示跳转后的地址

  permanent:返回301永久重定向，地址栏会显示跳转后的地址


  
  




  


  

 
