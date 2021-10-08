# seaweedfs开发

## 查询volume逻辑卷的副本

```
curl "http://10.26.133.23:9533/dir/lookup?volumeId=5116&pretty=y"
{
  "volumeId": "5116",
  "locations": [
    {
      "url": "10.26.133.26:9626",
      "publicUrl": "10.26.133.26"
    }
  ]
}
```