#### Docker 容器 相关命令
- 1、获取镜像的命令：docker pull ubuntu:18.04 
- 2、新建并运行容器的命令：docker run -t -i ubuntu:18.04 /bin/bash
- 3、退出容器的命令：exit 
- 4、列出已经下载下来的镜像：docker image ls 
- 5、删除本地镜像：docker image rm 镜像ID的前3个字符/镜像名/镜像摘要
-  6、启动已终止容器：docker container start 容器ID
- 7、进入容器：docker attach 容器ID
- 8、删除容器：docker container rm 容器ID
- 9、把主机目录中的文件复制到docker容器中的对应目录中：cp /Users/huangchang/Downloads/xx.appimage 3ba8a08ab731:./huangchang

##### 参考链接：https://yeasy.gitbook.io/docker_practice/image/commit