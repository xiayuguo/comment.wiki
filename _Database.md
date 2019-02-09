* 用户表 `user`

|字段	|类型	|描述	|备注|
|:-|:-|:-|:-|
|id	|string	|用户 |id|	
|avatar	|string	|头像	|图片链接|
|username	|string	|用户名|	

* 评论表 `comment`

|字段	|类型	|描述	|备注|
|:-|:-|:-|:-|
|id	|string	|评论 id	|uuid 生成|
|reply_id	|string	|被评论 id	|表 comment 的 id|
|user_id	|string	|用户 id	|表 user 的 id|
|content	|string	|评论内容	||
|create_time	|int	|创建时间	|时间戳|
|update_time	|int	|更新时间	|时间戳|

* 喜欢表 `like`

|字段	|类型	|描述	|备注|
|:-|:-|:-|:-|
|id	|string	|评论 id	|uuid 生成|
|user_id	|string	|用户 id	|表 user 的 id|
|is_like	|bool	|是否点赞|	|

