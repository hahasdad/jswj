# 家书万金｜1992—2008 · Windows 98 版
Windows 98 第二版静态交互原型。解压后打开 index.html；也可在目录运行 python -m http.server 8000，再访问 http://localhost:8000。

## 上线
将本目录内容上传到 GitHub 仓库根目录（确保 index.html 位于根目录）。Settings → Pages → Deploy from a branch → main / root → Save。取得实际网址后测试以下锚点：#home #history #exhibition #game #computer #mailbox。将完整网址分别制作二维码（浏览器分享/创建二维码功能或学校认可工具），NFC 使用支持 NDEF 的标签，以 NFC 写入工具选择 URL 记录，写入完整 HTTPS 链接；用 iOS/Android 实机验证。标签贴于展区外卡片，不贴原件。

## 素材
assets/images/room.jpg（首页和展区）、era0.jpg 至 era3.jpg、item0.jpg 至 item9.jpg（顺序见 script.js items）、album.jpg。未提供时自动显示占位提示；真实素材到位后更新相应文案和热点布局，删除实拍待补字样。桌面采用青绿色背景与原创像素风 SVG 图标。assets/audio 两首 WAV 为程序原创合成旋律，不是历史录音；可替换同名文件或调整 tracks 数组。历史介绍与展品数据在 script.js 的 eras 和 items 数组；核实出处、品牌、年份、原件属性后再发布。

## 功能状态
已编写：六页面、锚点导航、桌面/开始菜单、时间轴与今昔对比、示意热点及分类、五场景游戏和预算、纪念卡、模拟聊天/电脑/相册/播放器、信件封存与PNG明信片、默认静音。信件不上传，刷新后不保留。未完成：真实照片、精确热点定位、逐条历史史料核查、真实留言后台、真实二维码和NFC写入、真实设备与学校网络测试。游戏反馈为简化版，邮戳动画为简化缩放。没有使用真实QQ或Windows资源。手机端为三列桌面图标、双列功能卡片及宽窗口布局，电脑端为左侧桌面图标与右侧窗口。

## 展前测试
- 用手机及电脑检查布局、触屏操作、返回和所有锚点。
- 验证购物预算上限、退出和重开、纪念卡及明信片保存（iOS可能需长按或截图）。
- 验证声音默认关闭、播放切歌、音量、跨页面播放。
- 检查展品真实性及照片、音频授权、逐条史料出处。
- 用学校网络测试已部署网站；分别扫描二维码和读取NFC标签。
- 本次仅做 JavaScript 语法检查，未进行真实浏览器交互测试。

## V2.1 三维展厅
数字展厅新增「进入3D展厅」按钮。原始 Polycam GLB 位于 assets/models/exhibition.glb。查看器为本地 WebGL 实现，不依赖 CDN，专门适配当前单网格、JPEG 纹理的模型；更换其他结构的 GLB 可能需调整解析器。单指拖动、双指缩放、鼠标滚轮、重置与全屏按钮。模型仅在点击入口后请求。请通过 GitHub Pages 或本地 HTTP 服务访问（不要使用 file:// 预览三维功能）：在目录运行 `python -m http.server 8000`，打开 http://localhost:8000/。本版尚未在实际浏览器/手机进行渲染测试。部署时将压缩包内容覆盖仓库同名文件并保留 .git 及已有照片，然后 git add . / git commit / git push。公开部署前确认组长及展区扫描素材允许公开。
