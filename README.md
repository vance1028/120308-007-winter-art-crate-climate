# 冰雕巡展的冷箱证据与展位移交

## 现场口径

parts 的 required 描述复拼需要的子件。cold 的 boot 对应箱端测温代次，slot-out 只有新终端提供。station 的 accepted 与 erected 为真实接件和安装；replacements 只是申请。exposure 的秒数均为模拟边界。

sealed 的合成体记录各箱与对应子件。没有安全温度阈值应用；时间界用 exposure。

## 本地终端

使用 Node.js 24 及 npm，现场资料为合成数据。启动时输出本地端口 port。每个终端可使用单独的 JSON 资料文件。第二个参数可指定本机端口。

    node tools/local-site.mjs inputs.json
    npm test

GET /observations 按 stream 指定资料中顶层数组，cursor 为已读取条数，size 为页长（1 至 100）。响应包含原 records、下一游标 next 与 complete。游标仅反映传输位置，同一游标重复读取不会推进任何设备动作。

POST /receipt 接收含 id、payload 的 JSON，先把收到的对象输出到终端，再以 HTTP 202 回同 id 的 received。该回执仅证明字节已收到，真实现场与业务进度分别由各端资料给出。

## 交付场景来件

handover-scenario.json 单独用来联调。prefix 按数组顺序到达，branches 中的两组后续只分别发生。下一跳只剩实际独立一个箱位，两个场地不能同时使用。替件只有现场同意和在位都能查到后才能给实际展点。两条路线要保留已到 X1 的物证，并分别追查现场搭建、暂缓及下一票能否实际接箱。
