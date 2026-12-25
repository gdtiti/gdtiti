<picture>
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="./profile-moon.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="./profile-sunset.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./profile-moon.png">
  <img width="100%" src="./profile-sunset.png" alt="gdtiti · 写了二十多年代码，还是喜欢造工具。山崖上的小猫正看着湖畔的灯火。">
</picture>

从 Flash 和 Unity 到今天的 AI 开发环境，我喜欢把工作里反复碰到的小麻烦，做成能直接用的工具。

### [ProcessGuard](https://github.com/gdtiti/ProcessGuard) · Windows 进程守护工具

编译时 CPU 突然飙高，和进程卡死是两回事。ProcessGuard 默认等到 CPU 占用持续 10 秒达到 80% 以上，才开始检查每个进程。

我喜欢让工具先演练，再动手。默认只记录命中的规则，不结束进程，也不释放内存。你可以先看日志，再决定要不要启用真实执行。

`C#`　`.NET 10`　`WinUI 3`
