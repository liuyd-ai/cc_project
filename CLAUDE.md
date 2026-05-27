# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

贪吃蛇游戏 — 单文件 HTML 应用，包含内联 CSS 和 JavaScript。无依赖，浏览器直接打开即可运行。

## 运行方式

直接用浏览器打开 `snake_game.html`：
- Windows: `start snake_game.html`
- macOS: `open snake_game.html`
- Linux: `xdg-open snake_game.html`

## 代码结构

所有逻辑都在一个文件中：

- **HTML**: 游戏容器、控制按钮、覆盖层（game over）
- **CSS**: 深色主题 UI，渐变色蛇身，发光特效
- **JavaScript**: 完整游戏循环

## 架构要点

- **游戏循环**: `setInterval(tick, 150)` 驱动，每 150ms 更新一帧
- **网格系统**: 20×20 网格，每格 20px（共 400×400 canvas）
- **坐标系**: `{x, y}` 对象表示网格坐标，x 和 y 范围 0-19
- **蛇的数据结构**: 坐标对象数组，蛇头为 `snake[0]`，每次 tick 在头部 `unshift` 新坐标、尾部 `pop`
- **方向控制**: 用 `nextDirection` 缓冲输入，`tick` 开始时将其赋给 `direction`，防止同帧内多次转向导致自撞
- **碰撞检测**: 穿墙（坐标绕回）；撞自身（遍历 snake 检查坐标重复）
- **进食**: 蛇头与食物坐标匹配时得分 +10，不 `pop` 尾部（蛇身增长）
- **食物生成**: 从空闲格子中随机选取
- **输入支持**: 键盘（方向键 + WASD）、触屏按钮、触屏滑动

## 核心函数

| 函数 | 作用 |
|------|------|
| `init()` | 重置所有状态，开始新游戏 |
| `tick()` | 每帧更新：移动蛇头、碰撞检测、进食判断 |
| `draw()` | 绘制网格、食物、蛇身、蛇眼 |
| `spawnFood()` | 在空闲格子随机生成食物 |
| `gameOver()` | 停止游戏，显示覆盖层 |

## 视觉特性

- 蛇身颜色从蛇头到蛇尾渐变（青 → 绿）
- 蛇眼随移动方向变化位置
- 食物带发光阴影效果
- Game Over 时显示半透明覆盖层和最终得分
