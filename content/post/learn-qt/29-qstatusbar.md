+++
date = '2026-11-30T15:54:58+08:00'
draft = false
title = 'PySide6 QStatusBar 状态栏，消息提示'
categories = ['后端技术', 'PySide6']
tags = ['Python', 'PySide6', 'GUI', 'QStatusBar']
toc = true
+++

![](/imgs/learn-qt/cover29.png)

## 前言

使用桌面软件时，窗口底部那一行用来展示状态、提示文字、进度的区域，就是状态栏 `QStatusBar`。

本文带你从零使用 QStatusBar，包含**临时消息**、**清除消息**、**永久控件（状态文字、进度条）**，附带完整可直接运行代码，还有常见的左右布局区别说明。

## QStatusBar

`QStatusBar` 是 Qt 提供的状态栏组件，一般通过 `QMainWindow` 使用，支持：

- 临时消息：`showMessage()` 显示提示文字，超时自动消失
- 永久控件：在状态栏左右两侧放 `QLabel`、`QProgressBar` 等常驻控件
- 消息监听：`messageChanged` 信号追踪临时消息变化

## 示例一

**临时消息**、**立即清除**、**消息变化信号**：

```python
import sys

from PySide6.QtWidgets import (
    QApplication,
    QMainWindow,
    QPlainTextEdit,
    QPushButton,
    QVBoxLayout,
    QWidget,
)


class MyWindow(QMainWindow):
    def __init__(self):
        super().__init__()
        self.setWindowTitle("QStatusBar 临时消息演示")
        self.resize(560, 300)

        box = QVBoxLayout()
        box.addWidget(QPlainTextEdit("中央编辑区"))

        show = QPushButton("showMessage() 显示 3 秒提示")
        show.clicked.connect(
            lambda: self.statusBar().showMessage("文件已保存", 3000)
        )
        clear = QPushButton("clearMessage() 立即清除")
        clear.clicked.connect(self.statusBar().clearMessage)
        box.addWidget(show)
        box.addWidget(clear)

        wrapper = QWidget()
        wrapper.setLayout(box)
        self.setCentralWidget(wrapper)

        # statusBar() 首次调用会自动创建状态栏
        self.statusBar().showMessage("就绪")
        self.statusBar().messageChanged.connect(
            lambda text: print(f"messageChanged: {text!r}")
        )


app = QApplication(sys.argv)
window = MyWindow()
window.show()
sys.exit(app.exec())
```

示例说明：

* `self.statusBar()`：`QMainWindow` 自带状态栏，首次调用自动创建并挂在窗口底部，无需手动实例化
* `showMessage("文件已保存", 3000)`：显示临时消息，3000 毫秒后自动消失；不传超时则一直显示，直到被新消息覆盖或 `clearMessage()` 清除
* `clearMessage()`：立即清除当前临时消息
* `messageChanged(str)`：临时消息变化时触发，消息消失时参数为空字符串 `""`
* 状态栏不需要保存引用，需要时直接 `self.statusBar()` 取用即可

演示效果如下：

![](/imgs/learn-qt/img-117.png)

## 示例二

示例二演示**永久控件**——左侧状态文字、右侧进度条，以及临时消息与永久控件的共存规则：

```python
import sys

from PySide6.QtWidgets import (
    QApplication,
    QLabel,
    QMainWindow,
    QProgressBar,
    QPlainTextEdit,
    QPushButton,
    QVBoxLayout,
    QWidget,
)


class MyWindow(QMainWindow):
    def __init__(self):
        super().__init__()
        self.setWindowTitle("QStatusBar 永久控件演示")
        self.resize(560, 300)

        box = QVBoxLayout()
        box.addWidget(QPlainTextEdit("中央编辑区"))
        show = QPushButton("showMessage() 显示临时消息")
        show.clicked.connect(
            lambda: self.statusBar().showMessage("正在处理...", 2000)
        )
        box.addWidget(show)

        wrapper = QWidget()
        wrapper.setLayout(box)
        self.setCentralWidget(wrapper)

        bar = self.statusBar()

        # 左侧永久控件：addWidget，从左往右排列
        bar.addWidget(QLabel("就绪"))

        # 右侧永久控件：addPermanentWidget，从右往左排列
        progress = QProgressBar()
        progress.setFixedWidth(160)
        progress.setValue(60)
        bar.addPermanentWidget(progress)
        bar.addPermanentWidget(QLabel("进度 60%"))


app = QApplication(sys.argv)
window = MyWindow()
window.show()
sys.exit(app.exec())
```

示例说明：

* `bar.addWidget(QLabel("就绪"))`：添加到**左侧**，从左往右排列；点击按钮显示临时消息时，这部分会被临时消息顶掉
* `bar.addPermanentWidget(progress)`：添加到**右侧**，从右往左排列；无论临时消息怎么显示，这部分**永远可见**
* 临时消息与右侧永久控件可共存：`showMessage()` 只占用左半区，进度条、状态指示不受影响
* 使用口诀：**可能被顶掉的状态提示放 `addWidget`，必须常驻的信息（进度条、大小、模式指示）放 `addPermanentWidget`**
* 移除控件用 `bar.removeWidget(widget)`，多个控件间还可以用 `insertWidget()` 指定插入位置

演示效果如下：

![](/imgs/learn-qt/img-118.png)

## 小结

1. **临时消息**：`showMessage(text, timeout)` 显示、自动消失，`clearMessage()` 手动清除，`messageChanged` 信号追踪变化，适合操作反馈类提示。
2. **永久控件**：`addWidget` 左侧、`addPermanentWidget` 右侧，放状态文字、进度条等常驻信息，右侧控件不受临时消息影响。
