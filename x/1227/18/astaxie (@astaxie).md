---
author: "astaxie"
handle: "@astaxie"
source: "https://x.com/astaxie/status/2136671455832048020"
date: 2026-12-26T03:52:27.000Z
type: tweet
likes: 27
reposts: 5
replies: 11
bookmarks: 39
views: 6600
---
# astaxie (@astaxie)

最近项目组在改造老系统。一开始给 Agent 接的是 MCP，后来改成了 CLI，CLI 里面再结合本体。  
  
改完之后，token 省了，结果也更准。  
  
省 token 比较好理解。MCP 要把工具说明铺进上下文，老系统的接口一多，Agent 还没开始查，上下文先被占掉一截。CLI 只给它几条命令，需要的时候再去拿结果。  
  
更准这一层，是本体带来的。老系统里的对象、状态和叫法本来就不统一，Agent 就算调到了接口，也容易把相近的东西查混。CLI 里面结合本体之后，命令对应哪些对象、哪些关系，先被收住了，所以不只是省，结果也对得上。  
  
老系统做 Agent 改造，我现在更倾向走 CLI。我们为此还专门做了一个 CLI gateway。