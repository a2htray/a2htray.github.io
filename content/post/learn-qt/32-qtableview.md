+++
date = '2026-12-06T09:51:14+08:00'
draft = false
title = 'PySide6 QTableView + QStandardItemModel 表格视图，增删改查'
categories = ['后端技术', 'PySide6']
tags = ['Python', 'PySide6', 'GUI', 'QTableView', 'QStandardItemModel']
toc = true
+++

![](/imgs/learn-qt/cover32.png)

## 前言

在 PySide6 中，不使用 `QTableWidget` 控件，而使用 `Model/View` 的数据交互形式，即：

- `QTableView` 负责数据的展示
- `QStandardItemModel` 负责数据的存储和管理，天然支持增、删、改、查
- `QStandardItem` 负责数据的单元格，可以是文本、数字、日期等

该交互形式的优势在于：

- **数据和界面分离**，数据可以独立于界面进行操作
- **数据同步**，修改模型数据，界面会自动更新
- **可展示更大数据规模**，后续可替换成自定义模型

## 数据同步：增、删、改、查

步骤：

1. 实例化数据模型 `QStandardItemModel`，接受传参 - 初始记录数、表头长度

```python
self.model = QStandardItemModel(0, len(self.HEADERS))
```

2. 设置表头的显示值

```python
self.model.setHorizontalHeaderLabels(self.HEADERS)
```

3. 使用 `appendRow` 方法添加新行 - **增**

```python
self.model.appendRow([QStandardItem("张三"), QStandardItem("20"), QStandardItem("北京")])
```

> `QStandardItem` 代表一个单元格。

4. 实例化视图并设置模型

```python
self.view = QTableView()
self.view.setModel(self.model)
```

5. 设置表格交互形式

```python
# 选择行为 - 选择行、选择列、选择单元格
# QAbstractItemView.SelectionBehavior.SelectRows
# QAbstractItemView.SelectionBehavior.SelectColumns
# QAbstractItemView.SelectionBehavior.SelectItems
self.view.setSelectionBehavior(QAbstractItemView.SelectionBehavior.SelectItems)
# 选择模式 - 单选、多选、扩展选择
self.view.setSelectionMode(QAbstractItemView.SelectionMode.ContiguousSelection)
```

6. 删除记录行 - **删**

```python
# 获取当前行的索引
def current_row(self):
    return self.view.currentIndex().row()


# 调用模型的 removeRow 方法删除当前行
def remove_row(self):
    self.model.removeRow(self.current_row())
```

7. 修改记录行 - **改**

```python
# 连接数据模型的 dataChanged 信号，实现数据同步
# 视图中展示的数据变化会自动更新
self.model.dataChanged.connect(self.on_data_changed)
```

完整代码如下：

```python
import sys

from PySide6.QtGui import QStandardItem, QStandardItemModel
from PySide6.QtWidgets import (
    QAbstractItemView,
    QApplication,
    QHBoxLayout,
    QLabel,
    QLineEdit,
    QPushButton,
    QSpinBox,
    QTableView,
    QVBoxLayout,
    QWidget,
)


class MyWindow(QWidget):
    HEADERS = ("姓名", "年龄", "城市")

    def __init__(self):
        super().__init__()
        self.setWindowTitle("QTableView 增删改查演示")
        self.resize(520, 380)

        self.model = QStandardItemModel(0, len(self.HEADERS))
        self.model.setHorizontalHeaderLabels(self.HEADERS)
        self.model.appendRow([QStandardItem("张三"), QStandardItem("20"), QStandardItem("北京")])
        self.model.appendRow([QStandardItem("李四"), QStandardItem("25"), QStandardItem("上海")])

        self.view = QTableView()
        self.view.setModel(self.model)
        self.view.setSelectionBehavior(QAbstractItemView.SelectionBehavior.SelectRows)
        self.view.setSelectionMode(QAbstractItemView.SelectionMode.ContiguousSelection)
        # 双击单元格可直接修改，dataChanged 信号会同步更新状态
        self.view.setEditTriggers(QAbstractItemView.EditTrigger.DoubleClicked)
        self.view.horizontalHeader().setStretchLastSection(True)
        self.view.clicked.connect(self.on_clicked)
        self.model.dataChanged.connect(self.on_data_changed)

        self.name_edit = QLineEdit()
        self.name_edit.setPlaceholderText("姓名")
        self.age_spin = QSpinBox()
        self.age_spin.setRange(1, 120)
        self.city_edit = QLineEdit()
        self.city_edit.setPlaceholderText("城市")

        form = QHBoxLayout()
        form.addWidget(QLabel("姓名"))
        form.addWidget(self.name_edit)
        form.addWidget(QLabel("年龄"))
        form.addWidget(self.age_spin)
        form.addWidget(QLabel("城市"))
        form.addWidget(self.city_edit)

        add_button = QPushButton("新增")
        add_button.clicked.connect(self.add_row)
        update_button = QPushButton("修改")
        update_button.clicked.connect(self.update_row)
        remove_button = QPushButton("删除")
        remove_button.clicked.connect(self.remove_row)

        buttons = QHBoxLayout()
        buttons.addWidget(add_button)
        buttons.addWidget(update_button)
        buttons.addWidget(remove_button)

        self.search_edit = QLineEdit()
        self.search_edit.setPlaceholderText("输入姓名 / 年龄 / 城市进行查询")
        self.search_edit.textChanged.connect(self.on_search)

        self.status = QLabel("单击行可载入表单，双击单元格可直接修改")

        root = QVBoxLayout(self)
        root.addLayout(form)
        root.addLayout(buttons)
        root.addWidget(self.search_edit)
        root.addWidget(self.view)
        root.addWidget(self.status)

    def current_row(self):
        return self.view.currentIndex().row()

    def clear_form(self):
        self.name_edit.clear()
        self.age_spin.setValue(1)
        self.city_edit.clear()

    def add_row(self):
        """增：把表单内容作为一行追加到模型中。"""
        name = self.name_edit.text().strip()
        if not name:
            self.status.setText("请先填写姓名")
            return

        self.model.appendRow([
            QStandardItem(name),
            QStandardItem(str(self.age_spin.value())),
            QStandardItem(self.city_edit.text().strip()),
        ])
        self.clear_form()
        self.apply_filter(update_status=False)
        self.status.setText("已新增 1 条记录")

    def update_row(self):
        """改：用表单内容覆盖当前选中行。"""
        row = self.current_row()
        if row < 0:
            self.status.setText("请先选择要修改的行")
            return

        name = self.name_edit.text().strip()
        if not name:
            self.status.setText("请先填写姓名")
            return

        values = (name, str(self.age_spin.value()), self.city_edit.text().strip())
        for column, value in enumerate(values):
            self.model.setItem(row, column, QStandardItem(value))

        self.apply_filter(update_status=False)
        self.status.setText(f"已修改第 {row + 1} 行")

    def remove_row(self):
        """删：删除当前选中行。"""
        row = self.current_row()
        if row < 0:
            self.status.setText("请先选择要删除的行")
            return

        self.model.removeRow(row)
        self.clear_form()
        self.apply_filter(update_status=False)
        self.status.setText("已删除 1 条记录")

    def on_clicked(self, index):
        """查：单击行时把该行内容载入表单。"""
        row = index.row()
        self.name_edit.setText(self.model.item(row, 0).text())
        try:
            self.age_spin.setValue(int(self.model.item(row, 1).text()))
        except ValueError:
            self.age_spin.setValue(1)
        self.city_edit.setText(self.model.item(row, 2).text())
        self.status.setText(f"当前选择：第 {row + 1} 行")

    def on_search(self, _text):
        """查：按关键字过滤包含匹配内容的行。"""
        self.apply_filter()
        keyword = self.search_edit.text().strip()
        count = sum(not self.view.isRowHidden(row) for row in range(self.model.rowCount()))
        self.status.setText(f"{'查询到' if keyword else '共'} {count} 条记录")

    def on_data_changed(self, *_args):
        self.apply_filter(update_status=False)
        self.status.setText("单元格已修改")

    def apply_filter(self, update_status=True):
        keyword = self.search_edit.text().strip().lower()
        count = 0

        for row in range(self.model.rowCount()):
            texts = [self.model.item(row, column).text().lower() for column in range(len(self.HEADERS))]
            matched = not keyword or any(keyword in text for text in texts)
            self.view.setRowHidden(row, not matched)
            count += matched

        if update_status:
            self.status.setText(f"匹配 {count} 条记录")


app = QApplication(sys.argv)
window = MyWindow()
window.show()
sys.exit(app.exec())
```

演示效果如下：

![](/imgs/learn-qt/img-121.png)

## 自定义模型

自定义模型要实现 `QAbstractTableModel` 类，重写 `rowCount`, `columnCount`, `data`, `setData`, `flags` 方法，并添加“添加数据”和“删除数据”的方法。

自定义模型如下：

```python
class PersonModel(QAbstractTableModel):
    """自定义表格模型：数据保存在 Python 列表中，通过模型接口暴露给 QTableView。"""

    HEADERS = ("姓名", "年龄", "城市")

    def __init__(self):
        super().__init__()
        self._rows = [
            ["张三", 20, "北京"],
            ["李四", 25, "上海"],
            ["王五", 30, "广州"],
        ]

    def rowCount(self, parent=QModelIndex()):
        if parent.isValid():
            return 0
        return len(self._rows)

    def columnCount(self, parent=QModelIndex()):
        if parent.isValid():
            return 0
        return len(self.HEADERS)

    def data(self, index, role=Qt.ItemDataRole.DisplayRole):
        if not index.isValid():
            return None

        value = self._rows[index.row()][index.column()]
        if role == Qt.ItemDataRole.DisplayRole:
            return str(value)
        if role == Qt.ItemDataRole.EditRole:
            return value
        return None

    def headerData(self, section, orientation, role=Qt.ItemDataRole.DisplayRole):
        if role != Qt.ItemDataRole.DisplayRole:
            return None
        if orientation == Qt.Orientation.Horizontal:
            return self.HEADERS[section] if 0 <= section < len(self.HEADERS) else None
        return str(section + 1)

    def flags(self, index):
        if not index.isValid():
            return Qt.ItemFlag.NoItemFlags
        return (
            Qt.ItemFlag.ItemIsEnabled
            | Qt.ItemFlag.ItemIsSelectable
            | Qt.ItemFlag.ItemIsEditable
        )

    def setData(self, index, value, role=Qt.ItemDataRole.EditRole):
        if not index.isValid() or role != Qt.ItemDataRole.EditRole:
            return False

        value = str(value).strip()
        if index.column() == 1:
            try:
                value = int(value)
            except ValueError:
                return False

        self._rows[index.row()][index.column()] = value
        self.dataChanged.emit(index, index, [role])
        return True

    def add_row(self, row_data):
        row = len(self._rows)
        # 通知视图即将插入行，视图会同步更新
        self.beginInsertRows(QModelIndex(), row, row)
        self._rows.append(list(row_data))
        self.endInsertRows()

    def remove_row(self, row):
        if not 0 <= row < len(self._rows):
            return False
        self.beginRemoveRows(QModelIndex(), row, row)
        del self._rows[row]
        self.endRemoveRows()
        return True
```

- `flags` 方法：返回单元格的标志位，用于设置单元格的可编辑性、可选择性等属性，告诉视图单元格允许哪些操作

完整的代码如下：

```python
import sys

from PySide6.QtCore import QAbstractTableModel, QModelIndex, Qt
from PySide6.QtWidgets import (
    QAbstractItemView,
    QApplication,
    QHBoxLayout,
    QLabel,
    QPushButton,
    QTableView,
    QVBoxLayout,
    QWidget,
)


class PersonModel(QAbstractTableModel):
    """自定义表格模型：数据保存在 Python 列表中，通过模型接口暴露给 QTableView。"""

    HEADERS = ("姓名", "年龄", "城市")

    def __init__(self):
        super().__init__()
        self._rows = [
            ["张三", 20, "北京"],
            ["李四", 25, "上海"],
            ["王五", 30, "广州"],
        ]

    def rowCount(self, parent=QModelIndex()):
        if parent.isValid():
            return 0
        return len(self._rows)

    def columnCount(self, parent=QModelIndex()):
        if parent.isValid():
            return 0
        return len(self.HEADERS)

    def data(self, index, role=Qt.ItemDataRole.DisplayRole):
        if not index.isValid():
            return None

        value = self._rows[index.row()][index.column()]
        if role == Qt.ItemDataRole.DisplayRole:
            return str(value)
        if role == Qt.ItemDataRole.EditRole:
            return value
        return None

    def headerData(self, section, orientation, role=Qt.ItemDataRole.DisplayRole):
        if role != Qt.ItemDataRole.DisplayRole:
            return None
        if orientation == Qt.Orientation.Horizontal:
            return self.HEADERS[section] if 0 <= section < len(self.HEADERS) else None
        return str(section + 1)

    def flags(self, index):
        if not index.isValid():
            return Qt.ItemFlag.NoItemFlags
        return (
            Qt.ItemFlag.ItemIsEnabled
            | Qt.ItemFlag.ItemIsSelectable
            | Qt.ItemFlag.ItemIsEditable
        )

    def setData(self, index, value, role=Qt.ItemDataRole.EditRole):
        if not index.isValid() or role != Qt.ItemDataRole.EditRole:
            return False

        value = str(value).strip()
        if index.column() == 1:
            try:
                value = int(value)
            except ValueError:
                return False

        self._rows[index.row()][index.column()] = value
        self.dataChanged.emit(index, index, [role])
        return True

    def add_row(self, row_data):
        row = len(self._rows)
        # 通知视图即将插入行，视图会同步更新
        self.beginInsertRows(QModelIndex(), row, row)
        self._rows.append(list(row_data))
        self.endInsertRows()

    def remove_row(self, row):
        if not 0 <= row < len(self._rows):
            return False
        self.beginRemoveRows(QModelIndex(), row, row)
        del self._rows[row]
        self.endRemoveRows()
        return True


class MyWindow(QWidget):
    def __init__(self):
        super().__init__()
        self.setWindowTitle("QTableView 自定义模型演示")
        self.resize(400, 300)

        self.model = PersonModel()

        self.view = QTableView()
        # 视图核心方法：设置自定义模型
        self.view.setModel(self.model)
        self.view.setSelectionBehavior(QAbstractItemView.SelectionBehavior.SelectRows)
        self.view.setEditTriggers(QAbstractItemView.EditTrigger.DoubleClicked)
        self.view.horizontalHeader().setStretchLastSection(True)
        self.model.dataChanged.connect(self.on_data_changed)

        add_button = QPushButton("新增")
        add_button.clicked.connect(self.add_row)
        remove_button = QPushButton("删除")
        remove_button.clicked.connect(self.remove_row)

        buttons = QHBoxLayout()
        buttons.addWidget(add_button)
        buttons.addWidget(remove_button)

        self.status = QLabel("双击单元格可修改数据")

        root = QVBoxLayout(self)
        root.addWidget(self.view)
        root.addLayout(buttons)
        root.addWidget(self.status)

    def add_row(self):
        index = self.model.rowCount() + 1
        self.model.add_row([f"新用户 {index}", 18, "未知"])
        self.status.setText("已新增一行，双击单元格可修改内容")

    def remove_row(self):
        row = self.view.currentIndex().row()
        if self.model.remove_row(row):
            self.status.setText("已删除当前行")
        else:
            self.status.setText("请先选择要删除的行")

    def on_data_changed(self, *_args):
        self.status.setText("单元格已修改")


app = QApplication(sys.argv)
window = MyWindow()
window.show()
sys.exit(app.exec())
```

演示效果如下：

![](/imgs/learn-qt/img-122.png)

## 小结

- 学习和介绍了表格展示、数据交互方式
- 记录的增删改查的方法
- 自定义数据模型的实现，包括数据的获取、设置、标志位、信号等
