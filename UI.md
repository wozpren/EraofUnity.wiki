# UI
UI 使用 UI Toolkit 开发。使用类似 MVC 框架开发。
UI分为 Page 和 View。

Page 规定了 UI 的基本样式，一个 Page 可以为多个 View 使用
View 为实际开发的界面，根据 Era 游戏的特性，View 使用纯文字开发。

### 基本结构
使用单例类 UI Manager 统一管理 Page 和 View。
每个 Page 直接绑定对应 UI 的组件，并提供对应 API。
View 继承 BaseView 开发。BaseView 将提供基础的接口。

### API