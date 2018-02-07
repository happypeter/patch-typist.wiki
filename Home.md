# SPEC

- 打字显示高亮
- 打字过程可以暂停

- todo: 
  - https://github.com/happypeter/patch-typist/issues/5
  - https://github.com/happypeter/patch-typist/issues/25

暂时的总体思路：

一个代码文件就是一个字符串数组
每一行就是一个字符串
所有的插入，删除操作都要在这个朴素的字符串数组上进行
操作完毕，再去解析各种格式，添加各种标签以实现换行或者高亮等功能
嗯，这样可以让操作不会太复杂。


### 关于修改一行的思考

- 其实有时候是不能通过 git 的 diff 输出来决定是否修改了一行的
  - https://github.com/happypeter/patch-typist/commit/7d33fb5e92792fb9418433f15ea28e6f78aafb3a
  - 这个 patch 中，显示我修改了一行，实际情况其实不是这样的，我只是把原来的一行移动到了下面
- 所以既然精确判断做不到，那就干脆不判断，直接删除一行，然后添加新行进来。语音中给出特别说明即可。

### 处理 hunk 的思路

https://github.com/happypeter/patch-typist/issues/10#issuecomment-360010429

### client 的 patch 如何提供

- 由后台通过 socket.io 发送给 client
- 一个 commit 中包含多个文件，一个文件中有多个 hunk ，到底哪个先播放，哪个后播放，应该在 markdown 文字稿中指明
- sokect.io 的架构思路：https://github.com/happypeter/patch-typist/issues/19#issuecomment-360707422