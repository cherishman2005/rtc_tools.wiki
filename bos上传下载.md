
# bos上传下载

以linux为示例，下载bcecmd

- [linux-bcecmd-0.3.0.zip](https://sdk.bce.baidu.com/console-sdk/linux-bcecmd-0.3.0.zip)

下载指令
```
wget https://sdk.bce.baidu.com/console-sdk/linux-bcecmd-0.3.0.zip
```

## 配置bos

（1）解压linux-bcecmd-0.3.0.zip，将bcecmd执行文件拷贝到/usr/bin

（2）执行指令`bcecmd -c`

```
# export LANG=en_US.UTF-8
# bcecmd -c
Your Access Key ID [none]: xxxxx
Your Secret Access Key ID [none]: xxxxxx
Your Security Token []: 
Default Region Name [bj]: bj
Default Domain [bj.bcebos.com]: bj.bcebos.com
Default use auto switch domain [yes]yes
Default breakpoint_file_expiration [7] days: 30
Default use https protocol [no]no
Default multi upload thread num [10]: 20
Default sync processing num [10]: 100
Default multi upload part size [10] MB (Must be positive integer and equal or greater than 1) : 100
```

| Name      |        | Description                 |
| --------- | ------ | --------------------------- |
| Your Access Key ID [none]|  | ID（让bos申请人提供）        |
| Your Secret Access Key ID|  | 秘钥（让bos申请人提供）      |
| Default Region Name| Region  | region跟bos申请人员确认     |
| Default Domain| Domain | region跟bos申请人员确认           |
| Default multi upload thread num|  | 建议填20               |
| Default sync processing num|  | 建议填100（性能较好）       |
| Default multi upload part size|  | 建议填100               |


## bos上传

- [bos上传参数说明](https://cloud.baidu.com/doc/BOS/s/hjwvyqds3#object%E4%B8%8A%E4%BC%A0)

### 同步批量上传示例
```
bcecmd bos sync trainset bos:/yydataset/zhangbiwu
```

| Name      |        | Description                 |
| --------- | ------ | --------------------------- |
| trainset |  | 本地文件夹路径      |
| bos:/yydataset/zhangbiwu |  | bos路径（参看bos bucket控制台页面）        |


### 上传单个文件示例

```
bcecmd bos cp 2314776959-1280x720.yuv bos:/seaweedfs
```

| Name      |        | Description                 |
| --------- | ------ | --------------------------- |
| 2314776959-1280x720.yuv|  | 本地文件路径      |
| bos:/seaweedfs |  | bos路径（参看bos bucket控制台页面）        |


## bos下载
- [bos下载参数说明](https://cloud.baidu.com/doc/BOS/s/hjwvyqds3#object%E4%B8%8B%E8%BD%BD)

### 同步批量下载操作示例
```
bcecmd bos sync bos:/seaweedfs/third_party/  third_party
```

| Name      |        | Description                 |
| --------- | ------ | --------------------------- |
| bos:/seaweedfs/third_party/|  | bos路径（参看bos bucket控制台页面）        |
| third_party|  | 本地文件夹路径      |

### 下载单个文件操作示例

```
bcecmd bos cp bos:/seaweedfs/2314776959-1280x720.yuv  2314776959-1280x720.yuv
```

| Name      |        | Description                 |
| --------- | ------ | --------------------------- |
| bos:/seaweedfs/2314776959-1280x720.yuv |  | bos文件路径（参看bos bucket控制台页面）        |
| 2314776959-1280x720.yuv|  | 本地文件路径      |


# 批量上传bos性能比较

并发线程数：20，并发处理数据：50

|样本集		                   | 上传耗时	| 传输平均速率	 | 带宽峰值 |
| --------- | ------ | --------------------------- | ----------- |
|mfcc_for_AInative_TEST	       | 未压缩：398G	2.5小时	| 159GB/小时	| 470Mb |
|shopline.tar	               | 压缩：51G 	20分钟	    | 153GB/小时	| 974Mb |
|imgnet.tar	                   | 压缩：145G 	30分钟	| 290GB/小时	| 974Mb |
|videos-20210801_0815-smallvids|	压缩：1.9G	10分钟	| 11.4GB/小时	| 51Mb  |

## 结论
* 上传数据容量较大时，采用压缩包传输性能是非压缩包的2倍；

  缺点：压缩成本，解压成本；容量成本（先解压，后再重新上传到bos？）

* 上传数据容量较小时，采用非压缩方式上传，不用做压缩解压操作。-- 简单方便。

# bos支持go/php/python/C++ sdk/api开发

需要集成sdk到程序时参考接口文档。

- [sdk](https://cloud.baidu.com/doc/BOS/s/ukca9bn9w)

# FAQ

## cp -r

执行bcecmd bos cp /tmp/dir/ bos:/bucket/prefix[/] -r命令时，本地为目录时bos路径结尾不论是否有”/”都会以prefix为目录名在bos端新建目录； 并将dir中Object全部拷贝到prefix目录下。

## bos删除object

![image](https://user-images.githubusercontent.com/17688273/155296769-953ead70-46e4-4c96-8e72-6a40d0977a1e.png)


## bos计费

![image](https://user-images.githubusercontent.com/17688273/148002942-2f60a314-afb2-4913-8ada-14693f7b7a42.png)

# 附注

![image](https://user-images.githubusercontent.com/17688273/136653896-8c90ca22-bd35-47b5-9ebb-c56bf366d2cd.png)

- [https://cloud.baidu.com/doc/BOS/s/hjwvyqds3](https://cloud.baidu.com/doc/BOS/s/hjwvyqds3)

# 参考连接

bos安装

- [https://cloud.baidu.com/doc/BOS/s/hjwvyqds3](https://cloud.baidu.com/doc/BOS/s/hjwvyqds3)

- [阿里云oss同步上传工具](https://help.aliyun.com/document_detail/193394.html?spm=5176.21213303.J_6704733920.14.49a73edax8CARd&scm=20140722.S_help%40%40%E6%96%87%E6%A1%A3%40%40193394.S_0%2Bos0.ID_193394-RL_obs%20sync%E5%90%8C%E6%AD%A5-OR_helpmain-V_2-P0_1)
