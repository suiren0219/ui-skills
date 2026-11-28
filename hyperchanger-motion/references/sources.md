# HyperChanger 源码证据

固定基准：[ColdP/HyperChanger commit `9c9597ef1a021a0cb7ced1460d109b8f7b88835b`](https://github.com/ColdP/HyperChanger/commit/9c9597ef1a021a0cb7ced1460d109b8f7b88835b)（2026-11-28）。以下实现证据固定在该 commit；本次为只读静态源码审查，没有构建、实机性能或流畅度验证。

## 应用内一镜到底

源码目录为 `app/src/main/java/btm/m/os4/systemuihook/`。

| 文件与位置 | 关键事实 |
| --- | --- |
| [SharedViewTransitions.kt:51](https://github.com/ColdP/HyperChanger/blob/9c9597ef1a021a0cb7ced1460d109b8f7b88835b/app/src/main/java/btm/m/os4/systemuihook/SharedViewTransitions.kt#L51-L240) | spring 常量；`SeamlessSource` 持有层级、未缩放边界、背景缩放、绘制层与卡片几何；`SeamlessEntry` 唯一持有 `Animatable` 进度、手势偏移、速度、任务和关闭状态；`SeamlessNavigationState` 管根坐标、各层缩放、条目、目标和待消费源视图。 |
| [SharedViewTransitions.kt:247](https://github.com/ColdP/HyperChanger/blob/9c9597ef1a021a0cb7ced1460d109b8f7b88835b/app/src/main/java/btm/m/os4/systemuihook/SharedViewTransitions.kt#L247-L383) | `SeamlessPageFrame` 用统一进度计算页面形变、圆角、内容交接和倾斜；数值记录见 [motion.md](motion.md)。 |
| [SharedViewTransitions.kt:392](https://github.com/ColdP/HyperChanger/blob/9c9597ef1a021a0cb7ced1460d109b8f7b88835b/app/src/main/java/btm/m/os4/systemuihook/SharedViewTransitions.kt#L392-L539) | `SeamlessPredictiveBack` 接管同一条目的进度；`SharedViewArrowPreference` 记录行的 `GraphicsLayer`，点击时同步设置 `pendingSource`，调用导航后在 `finally` 清除。 |
| [SeamlessCard.kt:27](https://github.com/ColdP/HyperChanger/blob/9c9597ef1a021a0cb7ced1460d109b8f7b88835b/app/src/main/java/btm/m/os4/systemuihook/SeamlessCard.kt#L27-L79) | 包装 Miuix/COUI 卡片，通过 `LocalSeamlessCard` 提供真实坐标、圆角、颜色和 squircle 等几何信息。 |
| [MainActivity.kt:1895](https://github.com/ColdP/HyperChanger/blob/9c9597ef1a021a0cb7ced1460d109b8f7b88835b/app/src/main/java/btm/m/os4/systemuihook/MainActivity.kt#L1895-L2063) | 根/嵌套导航同步创建并启动条目；关闭中重开可复用条目及当前进度速度；关闭时逻辑出栈，底页同步缩放、模糊和压暗。 |
| [MainActivity.kt:2241](https://github.com/ColdP/HyperChanger/blob/9c9597ef1a021a0cb7ced1460d109b8f7b88835b/app/src/main/java/btm/m/os4/systemuihook/MainActivity.kt#L2241-L2375) | 栈中页面保留组合实例，维持滚动状态；离开页面与条目保存在 `closingOverlays`，退出动画完成才清除。 |
| [SharedViewAnimationSettings.kt:12](https://github.com/ColdP/HyperChanger/blob/9c9597ef1a021a0cb7ced1460d109b8f7b88835b/app/src/main/java/btm/m/os4/systemuihook/SharedViewAnimationSettings.kt#L12-L55) | `app_shared_view_animation_enabled` 默认 `false`；本地观察、离线修改优先同步及旧预设补值。 |
| [MainActivity.kt:3866](https://github.com/ColdP/HyperChanger/blob/9c9597ef1a021a0cb7ced1460d109b8f7b88835b/app/src/main/java/btm/m/os4/systemuihook/MainActivity.kt#L3866-L3886) | SettingsHome 外观分区提供「一镜到底的无缝动画」开关，邻接预测性返回设置。spring、模糊与倾斜数值为源码常量。 |

返回速度有一处应单独检查：[手势处理](https://github.com/ColdP/HyperChanger/blob/9c9597ef1a021a0cb7ced1460d109b8f7b88835b/app/src/main/java/btm/m/os4/systemuihook/SharedViewTransitions.kt#L392-L445) 在调用 `currentBack()` 前设置 `gesturing=false`，而 [导航退出](https://github.com/ColdP/HyperChanger/blob/9c9597ef1a021a0cb7ced1460d109b8f7b88835b/app/src/main/java/btm/m/os4/systemuihook/MainActivity.kt#L1963-L1977) 根据该标记选择是否传入 `releaseVelocity`。这不能证明每次提交返回都继承了手势释放速度；本 skill 将其列为需要运行验证的目标。

## 其他动画与系统边界

[AppNavigationPage.kt:233](https://github.com/ColdP/HyperChanger/blob/9c9597ef1a021a0cb7ced1460d109b8f7b88835b/app/src/main/java/btm/m/os4/systemuihook/AppNavigationPage.kt#L233-L265) 创建 `IosAppLaunchSession`，[553 行起的覆盖层](https://github.com/ColdP/HyperChanger/blob/9c9597ef1a021a0cb7ced1460d109b8f7b88835b/app/src/main/java/btm/m/os4/systemuihook/AppNavigationPage.kt#L553-L575) 将目标内容设为 `AppNavigationSettings`。渲染器是 [IosAppLaunchTransition.kt](https://github.com/ColdP/HyperChanger/blob/9c9597ef1a021a0cb7ced1460d109b8f7b88835b/app/src/main/java/btm/m/os4/systemuihook/IosAppLaunchTransition.kt#L286-L408)。这是应用内导航入口展开；该调用处没有读取共享视图开关，不应声称由上述开关统一控制。

系统通知中心有独立的手势状态与壁纸动画，例如 [IosShadeWallpaperReveal.java:37](https://github.com/ColdP/HyperChanger/blob/9c9597ef1a021a0cb7ced1460d109b8f7b88835b/app/src/main/java/btm/m/os4/systemuihook/newnotificationcenter/IosShadeWallpaperReveal.java#L37-L117)。本次已审查证据不足以认定存在统一负责“锁屏 → 桌面 → 控制中心 → 外部应用”的转场引擎；普通应用接入不依赖这些系统 Hook。

## 许可证和归属

- 根 [LICENSE](https://github.com/ColdP/HyperChanger/blob/9c9597ef1a021a0cb7ced1460d109b8f7b88835b/LICENSE) 为 GNU AGPL v3 正文。
- [NOTICE:1](https://github.com/ColdP/HyperChanger/blob/9c9597ef1a021a0cb7ced1460d109b8f7b88835b/NOTICE#L1-L24) 声明 `Copyright 2026 btm_m`：组合分发采用 AGPL-3.0，原创文件保留 AGPL-3.0-or-later。部分导入组件限制为第 3 版；不能用历史 MIT/Apache 发布授权替代当前文件许可。MIUIX 0.9.4 为 Apache-2.0，各组件原有声明分别保留。
- [NOTICE:26](https://github.com/ColdP/HyperChanger/blob/9c9597ef1a021a0cb7ced1460d109b8f7b88835b/NOTICE#L26-L59) 区分不同来源与版本的 HyperMusicCover/通知中心代码，并说明修改后组合分发所需的对应源码不能仅用上游 URL 替代。
- 本 skill 独立撰写方法说明、参数记录、接入与验收建议，未附带 HyperChanger 实现、资源或截图。项目名、作者与固定提交链接用于说明来源，不代表获得额外许可。
- 后续若直接复制或改编代码，先核对具体文件头、LICENSE 与 NOTICE，再处理适用的声明、源码提供及分发义务；本仓库规范文本的 MIT 声明不替代上游代码许可。
