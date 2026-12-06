+++
date = '2026-12-06T14:00:07+08:00'
draft = false
title = 'PySide6 自定义 Model：继承 QAbstractTableModel，对接 Pandas 数据'
categories = ['后端技术', 'PySide6']
tags = ['Python', 'PySide6', 'GUI', 'QAbstractTableModel', 'Pandas']
toc = true
+++

![](/imgs/learn-qt/cover34.png)

## 前言

`QStandardItemModel`，上手简单，但有短板：

- 数据存放在一个个 `QStandardItem` 里面，和业务数据分离；
- 大批量数据时，内存开销更大；
- 数据本来就是 Pandas DataFrame，重复拷贝一份到 Item 里很冗余。

`QAbstractTableModel` 是抽象基类，只需要实现少量接口，直接把视图 “挂到” DataFrame 上：

- 数据源就是 DataFrame，不复制；
- 视图向模型索要数据，模型实时从 DataFrame 返回；
- 修改走模型，同步回 DataFrame；
- 可以自由实现排序、校验、只读控制。


区分：

- `QTableWidget`：控件自带存储，耦合高
- `QStandardItemModel`：标准模型，快速开发
- `QAbstractTableModel`：自定义模型，高性能、灵活

## 4 个要实现的抽象方法

`QAbstractTableModel` 有 4 个抽象方法需要由自定义模型实现：

- `rowCount(parent)` - 返回行数
- `columnCount(parent)` - 返回列数
- `data(index, role)` - 返回指定索引的单元格数据
- `headerData(section, orientation, role)` - 返回表头数据

在编辑时还要实现 `setData` 方法，将用户输入同步回 DataFrame。

## 示例：用 Pandas DataFrame 实现自定义模型

```python
import sys

import pandas as pd
from PySide6.QtWidgets import (
    QApplication, QMainWindow, QTableView, QVBoxLayout, QWidget
)
from PySide6.QtCore import Qt, QAbstractTableModel


class PandasTableModel(QAbstractTableModel):
    def __init__(self, df: pd.DataFrame):
        super().__init__()
        self.df = df

    def rowCount(self, parent=None):
        return len(self.df)

    def columnCount(self, parent=None):
        return self.df.columns.size

    def data(self, index, role=Qt.DisplayRole):
        if not index.isValid():
            return None
        row = index.row()
        col = index.column()
        if role == Qt.DisplayRole:
            val = self.df.iloc[row, col]
            return str(val)
        return None

    def headerData(self, section, orientation, role=Qt.DisplayRole):
        if role != Qt.DisplayRole:
            return None
        if orientation == Qt.Horizontal:
            return str(self.df.columns[section])
        return str(section)

    def flags(self, index):
        if not index.isValid():
            return Qt.NoItemFlags
        return super().flags(index) | Qt.ItemIsEditable

    def setData(self, index, value, role=Qt.EditRole):
        if not index.isValid() or role != Qt.EditRole:
            return False
        row = index.row()
        col = index.column()
        self.df.iloc[row, col] = value
        self.dataChanged.emit(index, index, [Qt.DisplayRole])
        return True


class MyWindow(QMainWindow):
    def __init__(self):
        super().__init__()
        self.setWindowTitle("自定义 QAbstractTableModel + Pandas")
        self.resize(700, 400)

        df = pd.DataFrame([
            {"id": 1, "name": "张三", "age": 24, "city": "武汉"},
            {"id": 2, "name": "李四", "age": 28, "city": "杭州"},
            {"id": 3, "name": "王五", "age": 31, "city": "深圳"},
        ])

        self.model = PandasTableModel(df)
        self.table = QTableView()
        self.table.setModel(self.model)
        self.table.horizontalHeader().setStretchLastSection(True)

        layout = QVBoxLayout()
        layout.addWidget(self.table)
        central = QWidget()
        central.setLayout(layout)
        self.setCentralWidget(central)


app = QApplication(sys.argv)
window = MyWindow()
window.show()
sys.exit(app.exec())
```

演示效果如下：

![](/imgs/learn-qt/img-125.png)

- 自定义模型 `PandasTableModel` 的构造方法接受一个 Pandas DataFrame 作为参数
- 实现了所需要的 4 个抽象方法，返回数据、列数、行数、表头数据
- 在 `setData` 方法中，将用户输入同步回 DataFrame

> self.table.horizontalHeader().setStretchLastSection(True) - 自动调整最后一列宽度，占用表格控件水平剩余空间。


## 小结

- 介绍如何创建自定义的数据模型并对接 Pandas DataFrame 数据
- 实现了所需要的 4 个抽象方法，返回数据、列数、行数、表头数据
- 在 `setData` 方法中，将用户输入同步回 DataFrame