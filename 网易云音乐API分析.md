## [网易云 登录参考wiki](https://github.com/darknessomi/musicbox/wiki/%E7%BD%91%E6%98%93%E4%BA%91%E9%9F%B3%E4%B9%90%E6%96%B0%E7%99%BB%E5%BD%95API%E5%88%86%E6%9E%90)

## [参考接口wiki 这里主要进行整理](https://github.com/darknessomi/musicbox/wiki/%E7%BD%91%E6%98%93%E4%BA%91%E9%9F%B3%E4%B9%90%E6%96%B0%E7%89%88WebAPI%E5%88%86%E6%9E%90%E3%80%82)

###获取歌曲URL：

**URL:http://music.163.com/weapi/song/enhance/player/url?csrf_token=**

内容：

```
            req = {
                "ids": [song['song_id']],
                "br": music['br'],
                "csrf_token": csrf
            }
```

ids 为歌曲id的列表。br为数字，即为比特率。

返回的结果中包含url。可能会有url的过期时间，不过具体测试时间>1h，即不为返回参数中的expr。

## 获取详情信息
** http://music.163.com/api/v3/song/detail**

```
[{\"id\":\"" + id + "\"}]

```

###获取用户歌单

**URL:http://music.163.com/weapi/user/playlist?csrf_token=**

内容如下。uid为用户id。其他参数未测试。
```
            req = {
                "offset": 0,
                "uid": uid,
                "limit": limit,
                "csrf_token": csrf
            }
```

###获取歌单详情

**URL:http://music.163.com/weapi/v3/playlist/detail?csrf_token=**

内容如下：
```
            req = {
                "id": playlist_id,
                "offset": 0,
                "total": True,
                "limit": 1000,
                "n": 1000,
                "csrf_token": csrf
            }
```
这个api的返回结果和以前的不一样。包含的不是歌曲的所有信息，而且歌曲的结构也有所改变。同时可以获取网络云盘的曲子。

