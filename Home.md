 **欢迎来到gravity的小博客。**

第一次自己尝试搭建博客，看到这一页算是有些欣慰，毕竟耗时四个多小时的成果（还是自己太菜了）。

在这里总结一下学习CTF的小心得。

#  **密码学**
密码学是ctf题的一种，需要能辨识出密码的类型（如MD5，RSA，rul编码，base64加密，html实体编码等等）。
##  **一、考察知识点：摩斯密码，替换密码。**
![](C:\Users\lenovo\Desktop\博客图片\2.jpg)
![](C:\Users\lenovo\Desktop\博客图片\1.jpg)
解题思路：
先判断密码类型：可能为培根密码或摩斯密码；
判断后对密文进行替换操作，按照摩斯密码标准替换。（将。替换为&nbsp将o替换成.将0替换为-）；
最后使用解码工具解出答案；
注：某些工具可能不会区分大小写，若答案错误手动查找大小写问题。
## **二、RSA密钥生成：**
算法来历：
![](C:\Users\lenovo\Desktop\博客图片\3.jpg)
![](C:\Users\lenovo\Desktop\博客图片\4.jpg)
![](C:\Users\lenovo\Desktop\博客图片\5.jpg)
![](C:\Users\lenovo\Desktop\博客图片\6.jpg)
![](C:\Users\lenovo\Desktop\博客图片\7.jpg)
![](C:\Users\lenovo\Desktop\博客图片\8.jpg)
注意：工具中的进制转换。e值不受number base控制默认为16进制，自己判断q，p进制调整number  base。
本日目的初步了解rsa算法。学会使用解码工具。