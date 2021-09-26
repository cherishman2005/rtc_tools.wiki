
# bos上传下载

以linux为示例，下载bcecmd

- [linux-bcecmd-0.3.0.zip](https://sdk.bce.baidu.com/console-sdk/linux-bcecmd-0.3.0.zip)

## 配置bos

（1）解压linux-bcecmd-0.3.0.zip，将bcecmd执行文件拷贝到/usr/bin

（2）执行指令`bcecmd -c`

```
# export LANG=en_US.UTF-8
# bcecmd -c
Your Access Key ID [none]: xxxxx
Your Secret Access Key ID [none]: xxxxxx
Your Security Token []: 
Default Region Name [bj]: bd
Default Domain [bj.bcebos.com]: bd.bcebos.com
Default use auto switch domain [yes]yes
Default breakpoint_file_expiration [7] days: 30
Default use https protocol [no]no
Default multi upload thread num [10]: 20
Default sync processing num [10]: 50
Default multi upload part size [10] MB (Must be positive integer and equal or greater than 1) : 100
```

| Name      |        | Description                 |
| --------- | ------ | --------------------------- |
| Your Access Key ID [none]|  | Id（让bos申请人提供）        |
| Your Secret Access Key ID|  | 秘钥（让bos申请人提供）      |
| Default Region Name| Region  | region跟bos申请人员确认     |
| Default Domain| Domain | region跟bos申请人员确认           |
| Default multi upload thread num|  | 建议填20               |
| Default sync processing num|  | 建议填50（性能较好）        |
| Default multi upload part size|  | 建议填100               |


## bos上传

- [bos上传参数说明](https://cloud.baidu.com/doc/BOS/s/hjwvyqds3#object%E4%B8%8A%E4%BC%A0)

同步上传示例
```
bcecmd bos sync trainset bos:/yydataset/zhangbiwu
```

| Name      |        | Description                 |
| --------- | ------ | --------------------------- |
| trainset |  | 本地路径      |
| bos:/yydataset/zhangbiwu |  | bos路径（参看bos bucket控制台页面）        |


## bos下载
- [bos下载参数说明](https://cloud.baidu.com/doc/BOS/s/hjwvyqds3#object%E4%B8%8B%E8%BD%BD)

同步下载示例
```
bcecmd bos sync bos:/seaweedfs/third_party/  third_party
```

| Name      |        | Description                 |
| --------- | ------ | --------------------------- |
| bos:/seaweedfs/third_party/|  | bos路径（参看bos bucket控制台页面）        |
| third_party|  | 本地路径      |


# 参考连接

bos安装

- [https://cloud.baidu.com/doc/BOS/s/hjwvyqds3](https://cloud.baidu.com/doc/BOS/s/hjwvyqds3)
