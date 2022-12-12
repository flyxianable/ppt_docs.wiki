Welcome to the patent wiki!

# 一、pdf文件：

[PDF下载地址](https://github.com/flyxianable/patent/blob/main/%E4%B8%93%E5%88%A9%E6%8C%96%E6%8E%98%E5%92%8C%E6%92%B0%E5%86%99-%E5%85%AC%E5%BC%80%E7%89%88lyb.pdf)

# 二、mp4与HLS格式

1、播放体验对比

https://support.huaweicloud.com/vod_faq/vod080002.html

![image](https://user-images.githubusercontent.com/2321886/207002702-6b93ad61-580e-46b6-aeb5-d7503f75d47c.png)

## 2、mp4格式

https://zhuanlan.zhihu.com/p/158525554

![image](https://user-images.githubusercontent.com/2321886/207003070-a488f35f-a662-469f-96e7-04209598db86.png)

ree：Free Space Box，预留字段、可省略，常被忽略。

mdat：Media Data Box，媒体数据内容，是实际的视频的内容存储区域。该区域通常占整个文件99%+大小的（音视频）。

moov：Movie Box，视频文件的必要区域

moov可以比如成是整个视频的目录，想要播放视频的话，必须要先加载moov区域拿到视频文件目录才能播放视频内容。

所以，moov应该放在mdat的前面，如果放在最后，整个文件下载完才能播放

3、HLS格式



