一： 块设备驱动注册与注销

  块设备驱动中的第1个工作通常是注册它们自己到内核，完成这个任务的函数是register_blkdev()，其原型为:
  
  
```
int register_blkdev(unsigned int major, const char *name);
```

  与register_blkdev()对应的注销函数是unregister_blkdev()，其原型为：

  ```
  int unregister_blkdev(unsigned int major, const char *name);`
  ```

  这里，传递给register_blkdev()的参数必须与传递给register_blkdev()的参数匹配，否则这个函数返回-EINVAL
