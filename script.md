# 游戏脚本基础
开发者脚本以 lua 为基础，结合迷你世界，它提供了 API 借口，高级游戏机制和玩法需要依靠脚本为基础。  
触发器则是开发者脚本的可视化应用，其目的是降低开发门槛，但是由于它采用严格且复杂的调用机制，它的效率相比纯脚本极低。  

脚本解释器版本为 [lua51](https://www.lua.org/manual/5.1/) ，开发过程中必须注意不能使用比 lua51 更高版本的 lua 语法，例如位运算。  
这部分的 wiki 中的内容主要来源于 [MiniExtend](https://github.com/0-0000/MiniExtend/) 和其中的 *core.lua* ，建议阅读完文档后去理解 *core.lua* 。  

## 使用脚本
如果你还没有使用过迷你世界脚本的话，参见[假 wiki](https://developers.mini1.cn/wiki/)，这里不再赘述。  

## [脚本与标准 lua 的差异](./script-difference/)
## [脚本环境](./script-environment/)
## [优化脚本环境](./script-optimizeEnvironment/)

***

最后更新: `2022/12/20`
