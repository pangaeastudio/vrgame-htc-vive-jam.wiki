
### 基础框架

* 游戏流程驱动：采用Director-Stage模式进行，由GameMain（Bootstrap）引导启动。
* Container：采用GameObject常驻单例GameContainer方式统一提供通用游戏服务或管理器，尽量通过接口方式提供（第三方不好修改的可以通过Wrapper、Facade模式提供，也可以直接通过对象类直接提供）。
* Director：GameDirector自身预定义一些游戏状态UnityEvent，通过事件驱动游戏状态改变。
* Stage：每个游戏Stage用Unity Scene实现和编辑
  * 包含机甲仓库、要塞、游戏关卡、生存副本、对战战场等。