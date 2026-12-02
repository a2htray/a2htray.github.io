+++
date = '2026-12-02T22:51:32+08:00'
draft = false
title = 'PPySide6 QListView + QStringListModel 列表视图'
categories = ['后端技术', 'PySide6']
tags = ['Python', 'PySide6', 'GUI', 'QListView', 'QStringListModel']
toc = true
+++

![](/imgs/learn-qt/cover31.png)

## 前言

`QListWidget` 是一个将数据与视图耦合在一起的控件，与之对应的视图 `QListView`和模型 `QStringListModel`。

Qt 推荐的 Model/View（模型 - 视图）架构，把**数据层**和**展示层**拆开：

- **Model（模型）**：负责存储、管理数据；
- **View（视图）**：只负责渲染展示、交互；
- 数据改动，视图自动刷新，不需要手动 `clear`、`addItem` 重绘。

## 组件介绍

**QListView**

视图控件，只负责展示模型数据，不持有数据本身：

- `setModel(model)`：绑定模型
- 信号：`clicked`、`doubleClicked`、`selectionModel().selectionChanged`
- 可配置选择模式、是否允许编辑、图标大小、布局方向等

**QStringListModel**

只存一维字符串列表，单列结构，开箱支持编辑、增删行，接口简单：

- `setStringList(list)`：批量灌入字符串列表
- `stringList()`：取出当前全部字符串
- `index(row, col=0)`：获取行对应的 `QModelIndex`
- `setData(index, value)`：修改指定行文本
- `insertRows()` / `removeRows()`：插入、删除行

两者结合的示例：

```python
import sys

from PySide6.QtCore import QStringListModel
from PySide6.QtWidgets import (
    QAbstractItemView,
    QApplication,
    QHBoxLayout,
    QLabel,
    QListView,
    QPushButton,
    QVBoxLayout,
    QWidget,
)


class MyWindow(QWidget):
    def __init__(self):
        super().__init__()
        self.setWindowTitle("QListView 演示")
        self.resize(360, 300)

        self.model = QStringListModel(["苹果", "香蕉", "橙子", "葡萄"])

        self.view = QListView()
        self.view.setModel(self.model)
        self.view.setEditTriggers(QAbstractItemView.EditTrigger.DoubleClicked)
        # clicked 信号，触发 on_clicked 方法，参数为选中的索引
        self.view.clicked.connect(self.on_clicked)

        self.status = QLabel("单击选择，双击修改内容")
        self.model.dataChanged.connect(lambda: self.status.setText("内容已修改"))

        add_button = QPushButton("添加")
        add_button.clicked.connect(self.add_item)

        remove_button = QPushButton("删除")
        remove_button.clicked.connect(self.remove_item)

        buttons = QHBoxLayout()
        buttons.addWidget(add_button)
        buttons.addWidget(remove_button)

        root = QVBoxLayout(self)
        root.addWidget(self.view)
        root.addLayout(buttons)
        root.addWidget(self.status)

    def on_clicked(self, index):
        self.status.setText(f"当前选择：{index.data()}")

    def add_item(self):
        """向数据模型中添加新项目"""
        items = self.model.stringList()
        items.append(f"新项目 {len(items) + 1}")
        # 数据模型核心方法，设置字符串列表
        self.model.setStringList(items)
        # 同时，设置当前索引为新添加的项目
        self.view.setCurrentIndex(self.model.index(len(items) - 1))
        self.status.setText("已添加新项目")

    def remove_item(self):
        index = self.view.currentIndex()
        if index.isValid():
            items = self.model.stringList()
            items.pop(index.row())
            self.model.setStringList(items)
            self.status.setText("已删除当前项目")


app = QApplication(sys.argv)
window = MyWindow()
window.show()
sys.exit(app.exec())
```

* `QStringListModel(["苹果", "香蕉", "橙子", "葡萄"])`：实例化数据模型 QStringListModel，传递列表作为参数
* `self.view.setModel(self.model)`：视图核心方法，设置数据模型
* `self.view.setEditTriggers(QAbstractItemView.EditTrigger.DoubleClicked)`：视图核心方法，设置编辑触发方式；DoubleClicked 双击触发
* `self.model.setStringList(items)`：数据模型核心方法，设置字符串列表

演示效果如下：

![](/imgs/learn-qt/img-120.png)

## 常用配置项

**多选模式**

```python
from PySide6.QtWidgets import QAbstractItemView

self.view.setSelectionMode(QAbstractItemView.ExtendedSelection)
```

**双击自定义业务**

双击自定义业务，需要连接 `doubleClicked` 信号：

```python
self.view.doubleClicked.connect(self.on_double_click)

def on_double_click(self, idx:QModelIndex):
    content = self.model.data(idx)
    print("双击条目：", content)
```

**横向列表**

```python
self.view.setFlow(QListView.LeftToRight)
```

## 小结

`QListView` + `QStringListModel` 是 ModelView 架构的最小组合：

1. **分工**：`QStringListModel` 只存一维字符串列表，`QListView` 只管展示与交互，`setModel()` 一行完成绑定。
2. **改动只碰 Model**：增删改都操作 `stringList()` 再 `setStringList()` 回写，视图自动刷新，无需手动重绘。
