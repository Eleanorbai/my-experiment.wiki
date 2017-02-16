这段代码的目的是**遍历文件**，然后把遍历出的子目录的名字写入新的文件中。
目录结构如下：

![目录结构](http://a3.qpic.cn/psb?/V10wBJxx3vorHI/CgU47hMXV0JfILUubTONmfVbd91kvP3eUFVwA*kf1Tw!/b/dLIAAAAAAAAA&ek=1&kp=1&pt=0&bo=VQSAAgAAAAADJ9E!&tm=1487260800&sce=60-1-1&rf=viewer_4)

```python
    import os
    # coding:utf8 

    # 写入中英文字符串到文件的方法
    import codecs

    import sys
    reload(sys) 
    sys.setdefaultencoding('utf-8')

    basedir = raw_input("Please input the directory:") 
    basedir = unicode(basedir , "utf8")  

    f = codecs.open('filelist.txt', 'w')
    # os.walk 中 
    # dirpath 是一个string，代表目录的路径；
    # dirnames 是一个 list，包含了dirpath下所有子目录的名字；
    # filenames是一个list，包含了非目录文件的名字
    for dirpath, dirnames, filenames in os.walk(basedir):
    #写入每一个子目录的名字
        f.writelines(dirnames)
        f.writelines("\n")

    f.close() 
```

**运行**

`baiyudeMacBook-Pro:Documents eleanor$ python experiment.py `

`Please input the directory:/Users/eleanor/陈立前老师题库/陈立前老师提供的题库--20170208/全部试题765/程序设计299(全部试题765)`

**结果**
![run](http://a2.qpic.cn/psb?/V10wBJxx3vorHI/23iwQYNifAA7oq*YI7rfe9zB2Oo16vHMqpFS*P3g9PY!/b/dH4BAAAAAAAA&bo=.gReAgAAAAADB4A!&rf=viewer_4)
![run]
(http://a2.qpic.cn/psb?/V10wBJxx3vorHI/OckJ3UYkav1Ja4iZywB00NYmwKlWCfEOt0XQQO2Tgr8!/b/dLIAAAAAAAAA&bo=BgUWAgAAAAADADI!&rf=viewer_4)


