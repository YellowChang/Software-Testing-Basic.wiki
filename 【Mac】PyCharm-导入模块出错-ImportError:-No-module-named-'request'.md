#### **问题描述：** 
在MacOS系统下，通过 PyCharm 运行Python文件时，会报错 导入模块出错 ImportError: No module named 'request'
#### **解决方案：**
1. 在 PyCharm 中运行终端，输入命令： curl https://bootstrap.pypa.io/get-pip.py | python
2. 1 中命令完成并成功后，再输入命令：pip install requests
3. 2 中命令完成并成功后，通过 PyCharm 运行Python文件时就不会再报错。
#### **备注：**
其他模块导入失败也可以用此方法，只需要2中的命令requests替换成出错的模块即可。不过有些时候需要重启下PyCharm才能生效


