+++
date = '2026-12-02T09:36:27+08:00'
draft = false
title = 'PySide6 ModelView 理论：Model、View、Delegate 三者职责，和普通控件区别'
categories = ['后端技术', 'PySide6']
tags = ['Python', 'PySide6', 'GUI', 'ModelView']
toc = true
+++

![](/imgs/learn-qt/cover30.png)

## 前言

ModelView 不是某个控件，而是一套**数据与显示分离**的设计范式，即解耦，是 Qt 核心架构之一。

- 传统控件：**数据存在控件内部**，控件自己管存储、自己管绘制、自己管编辑。
- ModelView：**数据单独放在 Model 里**，View 只负责展示，不存数据；同一个 Model 可以挂载多个 View，多视图自动同步。

简单地说，Model、View、Delegate 三者职责如下：

- **Model：管数据，数据从哪里来、怎么读、怎么改**
- **View：管布局展示，以表格、列表、树形哪种形式呈现**
- **Delegate：管单元格渲染与编辑器，每一个条目长什么样、点进去怎么编辑**

## 职责

Model 是数据层，唯一数据源，负责存储、检索、修改数据，内置的 `QAbstractItemModel`、`QStandardItemModel`、`QSqlTableModel`、`QFileSystemModel` 等，分别对应不同的数据类型和场景。

1. 持有、管理原始数据，可以是内存列表、数据库、文件、接口返回数据等。
2. 对外提供统一访问接口：`data()`、`setData()`、`rowCount()`、`columnCount()`、`headerData()`
3. 维护数据索引 `QModelIndex`：定位某一行某一列节点
4. 数据变更时发射信号（`dataChanged`、`rowsInserted`），通知所有绑定的 View 刷新
5. 不关心数据长什么样、怎么画、怎么编辑，**完全和 UI 无关**

View 是视图层，负责展示数据，内置的 `QTableView`、`QListView`、`QTreeWidget` 等，分别对应不同的布局形式，本身不存储任何业务数据。

1. 接收 Model 发来的 `QModelIndex`，按自身布局规则排列单元格
2. 处理基础交互：选中、滚动、鼠标点击、键盘导航、表头控制
3. 请求 Delegate 绘制 / 创建编辑器
4. 转发用户操作给 Delegate，再回写给 Model
5. 决定整体外观：行高、列宽、是否显示网格、选择模式等

Delegate 是执行层，负责根据 Model 提供的数据，绘制单元格、创建编辑器、处理用户操作等。

1. `paint()`：绘制单元格静态内容，包括文字、颜色、进度条、图片、按钮等。
2. `createEditor()`：创建编辑控件，如 QLineEdit、QComboBox、QSpinBox、日期选择器等。
3. `setEditorData()`：把 Model 的数据塞进编辑器
4. `setModelData()`：编辑器确认后，把新值回写到 Model
5. `editorEvent()`：捕获单元格内鼠标事件

与传统控件的对比：

|维度|Item Widget|ModelView|
|--|--|--|
|数据存储|数据存在控件内部 Item 中|数据在独立 Model，View 不存数据|
|数据复用|一份数据只能给当前控件|一个 Model 挂载多个 View，自动同步|
|大数据|不友好，Item 预创建，容易卡顿|支持自定义 Model 懒加载，适合十万 + 行|
|自定义单元格|支持，但写法别扭，耦合重|Delegate 单独封装，干净好维护|
|数据源|只能从 Item 读写|任意数据源：内存、数据库、接口、文件|
|上手难度|低，开箱即用|偏高，需要理解 QModelIndex 协议|
|适用场景|小工具、少量静态展示数据|业务主表格、数据中台、多视图、大数据|

## 示例

```python
import sys

from PySide6.QtCore import Qt
from PySide6.QtGui import QColor, QPalette, QStandardItem, QStandardItemModel
from PySide6.QtWidgets import (
    QApplication,
    QLabel,
    QSpinBox,
    QStyledItemDelegate,
    QTableView,
    QVBoxLayout,
    QWidget,
)


class ScoreDelegate(QStyledItemDelegate):
    """Delegate：负责第 2 列的显示和编辑方式"""

    def paint(self, painter, option, index):
        value = index.data(Qt.ItemDataRole.EditRole)
        if index.column() == 1 and isinstance(value, (int, float)) and value < 60:
            option.palette.setColor(QPalette.ColorRole.Text, QColor("#d32f2f"))
        super().paint(painter, option, index)

    def createEditor(self, parent, option, index):
        if index.column() == 1:
            editor = QSpinBox(parent)
            editor.setRange(0, 100)
            return editor
        return super().createEditor(parent, option, index)


class MyWindow(QWidget):
    def __init__(self):
        super().__init__()
        self.setWindowTitle("Model / View / Delegate 演示")
        self.resize(520, 320)

        # Model：只保存数据，不负责显示
        model = QStandardItemModel()
        model.setHorizontalHeaderLabels(["姓名", "成绩"])
        for row, (name, score) in enumerate([
            ("张三", 85), ("李四", 58), ("王五", 72), ("赵六", 45)
        ]):
            model.setItem(row, 0, QStandardItem(name))
            item = QStandardItem(str(score))
            item.setData(score, Qt.ItemDataRole.EditRole)
            model.setItem(row, 1, item)

        # View：只负责展示 Model 中的数据
        view = QTableView()
        view.setModel(model)
        view.setAlternatingRowColors(True)

        # Delegate：插入 View 中，定制指定列的显示/编辑
        view.setItemDelegateForColumn(1, ScoreDelegate())

        tip = QLabel("Model = QStandardItemModel；View = QTableView；Delegate = ScoreDelegate\n"
                     "低于 60 分的成绩显示为红色，双击成绩单元格可用 QSpinBox 编辑。")

        root = QVBoxLayout(self)
        root.addWidget(tip)
        root.addWidget(view)


app = QApplication(sys.argv)
window = MyWindow()
window.show()
sys.exit(app.exec())
```

演示效果如下：

![](/imgs/learn-qt/img-119.png)

* `QStandardItemModel`：Model 层，示例的数据源。`setHorizontalHeaderLabels()` 设表头，`setItem()` 逐格填数据，View 的所有内容都来自它
* `item.setData(score, EditRole)`：同一个单元格的数据分角色存储——`EditRole` 存原始值（整数 85）、`DisplayRole` 存显示文本。Delegate 读原始值做判断，View 读显示值做展示，这就是「数据与显示分离」的直接体现
* `QTableView` + `setModel(model)`：View 层，一行代码完成绑定，之后自动响应 Model 的数据变化；`setAlternatingRowColors()` 只调整外观，不碰数据
* `view.setItemDelegateForColumn(1, ScoreDelegate())`：把 Delegate 只挂到第 2 列（成绩），其他列仍走默认绘制
* `paint()`：绘制前从 Model 读 `EditRole` 原始值，低于 60 分把文字颜色改为红色再交给父类绘制，Model 数据不变、只有显示变红
* `createEditor()`：双击成绩单元格时触发，返回 `QSpinBox(0~100)` 替代默认的文本框，天然限制了输入范围

一次完整的编辑流程把三者串起来：**双击 → View 请求 Delegate 创建编辑器 → `setEditorData()` 把 Model 值塞进 QSpinBox → 用户确认 → `setModelData()` 回写 Model → Model 发出 `dataChanged` → View 刷新**。整个过程 View 始终不持有数据。

## 小结

1. **Model 管数据**：唯一数据源，提供 `data()` / `setData()` / `rowCount()` 等统一接口，数据可以来自内存、数据库、接口；变更时发信号通知视图刷新。
2. **View 管布局**：`QTableView` / `QListView` / `QTreeView` 只决定「以什么形式展示」，本身不存数据，所以同一个 Model 可以挂多个 View，一处修改处处同步。
3. **Delegate 管单元格**：`paint()` 定制显示（颜色、进度条、按钮），`createEditor()` + `setModelData()` 定制编辑，只影响渲染与交互，不动数据本身。
