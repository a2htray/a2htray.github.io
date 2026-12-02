+++
date = '2026-11-30T15:25:21+08:00'
draft = false
title = 'PySide6 QToolBar 工具栏，添加图标按钮'
categories = ['后端技术', 'PySide6']
tags = ['Python', 'PySide6', 'GUI', 'QToolBar']
toc = true
+++

![](/imgs/learn-qt/cover28.png)

## 前言

做桌面客户端的时候，工具栏（QToolBar）是标配。顶部放一排快捷按钮，搭配图标，比菜单栏更直观。

本文带你从零搭建 QToolBar，包含**图标按钮**、**文字按钮**、**分割线**、**下拉菜单按钮**，附带完整可直接运行代码，还有常见踩坑说明。

## QToolBar

`QToolBar` 是 Qt 提供的工具栏组件，一般放在主窗口 `QMainWindow` 上，支持：

- 图标按钮、文字、图标 + 文字、分割线、下拉菜单、可拖动悬浮
- 可以停靠在窗口上、下、左、右四个方向
- 可以自定义按钮样式，如图标大小、文字大小、背景颜色等（通过 `QStyle`）

## 示例一

**图标按钮**、**文字按钮**、**分割线**、**下拉菜单按钮**

```python
import sys

from PySide6.QtCore import Qt
from PySide6.QtWidgets import (
    QApplication,
    QLabel,
    QMainWindow,
    QMenu,
    QStyle,
    QToolBar,
    QToolButton,
)


class MyWindow(QMainWindow):
    def __init__(self):
        super().__init__()
        self.setWindowTitle("QToolBar 演示")
        self.resize(600, 300)

        self.status = QLabel("点击工具栏按钮查看效果")
        self.setCentralWidget(self.status)

        toolbar = QToolBar("工具栏")
        self.addToolBar(toolbar)

        style = QApplication.style()

        icon_button = QToolButton()
        icon_button.setIcon(style.standardIcon(QStyle.StandardPixmap.SP_FileIcon))
        icon_button.setToolTip("图标按钮：打开")
        icon_button.setToolButtonStyle(Qt.ToolButtonStyle.ToolButtonIconOnly)
        icon_button.clicked.connect(lambda: self.status.setText("点击了图标按钮"))
        toolbar.addWidget(icon_button)

        text_button = QToolButton()
        text_button.setText("保存")
        text_button.setToolButtonStyle(Qt.ToolButtonStyle.ToolButtonTextOnly)
        text_button.clicked.connect(lambda: self.status.setText("点击了文字按钮"))
        toolbar.addWidget(text_button)

        toolbar.addSeparator()

        menu = QMenu(self)
        menu.addAction("复制").triggered.connect(lambda: self.status.setText("菜单：复制"))
        menu.addAction("粘贴").triggered.connect(lambda: self.status.setText("菜单：粘贴"))

        menu_button = QToolButton()
        menu_button.setText("编辑")
        menu_button.setIcon(style.standardIcon(QStyle.StandardPixmap.SP_ArrowDown))
        menu_button.setToolButtonStyle(Qt.ToolButtonStyle.ToolButtonTextBesideIcon)
        menu_button.setPopupMode(QToolButton.ToolButtonPopupMode.InstantPopup)
        menu_button.setMenu(menu)
        toolbar.addWidget(menu_button)


app = QApplication(sys.argv)
window = MyWindow()
window.show()
sys.exit(app.exec())
```

示例说明：

* `self.addToolBar(toolbar)`：把工具栏挂到 `QMainWindow`，默认停靠在顶部，也可用 `addToolBar(Qt.ToolBarArea, toolbar)` 指定方向
* `QApplication.style().standardIcon(...)`：取 Qt 内置标准图标（如文件、箭头），示例中无需自带图片资源
* `QToolButton` + `setToolButtonStyle()`：控制按钮外观，`ToolButtonIconOnly` 只显示图标、`ToolButtonTextOnly` 只显示文字、`ToolButtonTextBesideIcon` 图标在文字旁
* `setToolTip()`：图标按钮没有文字，悬浮提示必不可少
* `toolbar.addSeparator()`：添加分割线，把不同分组的按钮隔开
* `setPopupMode(QToolButton.ToolButtonPopupMode.InstantPopup)` + `setMenu()`：把按钮变成下拉菜单按钮，点击直接弹出菜单；`MenuButtonPopup` 模式则是主按钮触发动作、带小箭头的部分弹出菜单

演示效果如下：

![](/imgs/learn-qt/img-115.png)

## 示例二

示例二演示**多工具栏 + QAction 按钮 + 勾选按钮 + 停靠约束** —— 这也是编辑器类应用（如加粗、斜体）的典型做法：

```python
import sys

from PySide6.QtCore import Qt
from PySide6.QtGui import QAction
from PySide6.QtWidgets import (
    QApplication,
    QLabel,
    QMainWindow,
    QToolBar,
)


class MyWindow(QMainWindow):
    def __init__(self):
        super().__init__()
        self.setWindowTitle("QToolBar 多工具栏演示")
        self.resize(620, 300)

        self.status = QLabel("顶部为文件工具栏，底部为格式工具栏")
        self.setCentralWidget(self.status)

        # 工具栏一：文件操作，用 QAction 添加按钮
        file_toolbar = QToolBar("文件工具栏")
        file_toolbar.setMovable(True)  # 允许拖动整个工具栏
        self.addToolBar(Qt.ToolBarArea.TopToolBarArea, file_toolbar)

        open_action = QAction("打开", self)
        open_action.setShortcut("Ctrl+O")
        open_action.triggered.connect(
            lambda: self.status.setText("打开文件")
        )
        file_toolbar.addAction(open_action)

        save_action = QAction("保存", self)
        save_action.triggered.connect(
            lambda: self.status.setText("保存文件")
        )
        file_toolbar.addAction(save_action)

        # 工具栏二：格式切换，用勾选按钮（编辑器加粗/斜体的典型做法）
        format_toolbar = QToolBar("格式工具栏")
        self.addToolBar(Qt.ToolBarArea.BottomToolBarArea, format_toolbar)

        bold_action = QAction("加粗", self)
        bold_action.setCheckable(True)
        bold_action.toggled.connect(
            lambda checked: self.status.setText(f"加粗: {checked}")
        )
        format_toolbar.addAction(bold_action)

        italic_action = QAction("斜体", self)
        italic_action.setCheckable(True)
        italic_action.toggled.connect(
            lambda checked: self.status.setText(f"斜体: {checked}")
        )
        format_toolbar.addAction(italic_action)

        # 限制文件工具栏只能停靠在上下两侧，不可浮动
        file_toolbar.setAllowedAreas(
            Qt.ToolBarArea.TopToolBarArea | Qt.ToolBarArea.BottomToolBarArea
        )
        file_toolbar.setFloatable(False)


app = QApplication(sys.argv)
window = MyWindow()
window.show()
sys.exit(app.exec())
```

示例说明：

* `addToolBar(Qt.ToolBarArea.TopToolBarArea, toolbar)`：把不同工具栏分别停靠到顶部、底部，一个 `QMainWindow` 可以同时挂多个工具栏
* `toolbar.addAction(QAction)`：工具栏最常用的加按钮方式，直接添加 `QAction`，与菜单栏共用同一动作（`QAction` 是菜单的原子单位）
* `QAction.setCheckable(True)` + `toggled` 信号：勾选按钮，适合「状态开关」类功能（加粗、斜体、自动换行），与 `triggered` 的瞬时点击语义不同
* `setMovable(True)`：整个工具栏可以拖拽换位置（默认即可拖动）
* `setAllowedAreas(...)`：限制工具栏只能停靠在指定区域，拖到其他边缘不吸附
* `setFloatable(False)`：禁止拖出主窗口变成悬浮工具栏

演示效果如下：

![](/imgs/learn-qt/img-116.png)

## 小结


1. **按钮样式**：`QToolButton` + `setToolButtonStyle()` 自由控制图标、文字、图标 + 文字三种形态，配合 `setPopupMode()` + `setMenu()` 还能做成下拉菜单按钮。
2. **工具栏行为**：`addAction(QAction)` 加按钮（可与菜单共用动作），`setCheckable(True)` 做状态开关；`setMovable` / `setAllowedAreas` / `setFloatable` 约束工具栏的停靠与拖拽。
