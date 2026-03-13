# 剪刀石头布 - 手势识别游戏 🎮

一个使用摄像头识别手势的剪刀石头布游戏。

## 功能特点

- 🎥 **摄像头手势识别**：使用设备摄像头实时识别用户手势
- 🎯 **回合制对战**：分回合进行对战，记录双方得分
- 🤖 **AI 对手**：与 AI 进行对战
- ⏱️ **倒计时系统**：3-2-1 倒计时引导出拳
- 📊 **积分系统**：记录玩家和 AI 的得分
- 🎨 **现代 UI**：简洁美观的用户界面

## 游戏规则

1. 点击"开始游戏"授权摄像头
2. 点击"开始游戏"按钮开始对战
3. 倒计时 3-2-1 后选择你的手势（石头、剪刀或布）
4. AI 会随机出拳，判定胜负
5. 胜利得 1 分，平局和失败不得分
6. 可以连续进行多轮对战

## 技术栈

- HTML5
- CSS3
- JavaScript (ES6+)
- MediaDevices API (摄像头)

## 在线体验

[点击这里体验游戏](https://clawd.github.io/rock-paper-scissors-game/)

## 本地运行

1. 克隆仓库
```bash
git clone https://github.com/clawd/rock-paper-scissors-game.git
cd rock-paper-scissors-game
```

2. 使用本地服务器运行
```bash
# 使用 Python
python -m http.server 8000

# 或使用 Node.js
npx serve
```

3. 打开浏览器访问 `http://localhost:8000`

## 浏览器支持

- Chrome (推荐)
- Firefox
- Safari
- Edge

需要支持摄像头访问的浏览器。

## 许可证

MIT License
