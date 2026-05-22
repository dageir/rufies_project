# 🐍 PyQt5 Developer Cheat Sheet 

> Справочник для разработки интерфейсов на **PyQt5** с использованием **Layout-менеджеров**.  


## 📑 Оглавление
1. 🏗 Архитектура приложения
2. 📐 Система Layouts (Верстка)
3. 🧩 Основные виджеты и их API
4. 🔌 Сигналы, слоты и события
5. 🔄 Работа с данными и состоянием
6. ✨ Полезные утилиты и фичи
7. 🎨 Стилизация (QSS) — Опционально

---

## 1. 🏗 Архитектура приложения

Базовый шаблон любого приложения на `QWidget`.

### Минимальный рабочий код
```python
import sys
from PyQt5.QtWidgets import QApplication, QWidget, QVBoxLayout, QLabel
from PyQt5.QtCore import Qt

class AppWindow(QWidget):
    def __init__(self):
        super().__init__()
        self.init_ui()

    def init_ui(self):
        # 1. Настройки окна
        self.setWindowTitle("Мое приложение")
        self.resize(600, 400)
        
        # 2. Создание Layout (корневой контейнер)
        # Передача self в конструктор автоматически устанавливает layout окну
        main_layout = QVBoxLayout(self)
        
        # 3. Наполнение
        label = QLabel("Привет, мир!", alignment=Qt.AlignCenter)
        main_layout.addWidget(label)

if __name__ == "__main__":
    # Важно для HiDPI экранов (ноутбуки, 4K мониторы)
    QApplication.setAttribute(Qt.AA_EnableHighDpiScaling)
    
    app = QApplication(sys.argv)
    window = AppWindow()
    window.show()
    sys.exit(app.exec_())

```
### Жизненный цикл виджета

- `__init__`: Инициализация переменных, создание виджетов.
- `init_ui` (кастомный метод): Сборка интерфейса, подключение сигналов.
- `show()`: Отображение окна на экране.
- `closeEvent(event)`: Перехват закрытия окна (например, чтобы спросить "Сохранить?").

```python
def closeEvent(self, event):
    reply = QMessageBox.question(self, 'Выход', 'Сохранить данные?', 
                                 QMessageBox.Yes | QMessageBox.No, QMessageBox.No)
    if reply == QMessageBox.Yes:
        self.save_data()
        event.accept()
    else:
        event.ignore()

```
## 2. 📐 Система Layouts (Верстка)

В PyQt5 мы не указываем координаты. Мы вкладываем виджеты в контейнеры.

### Основные типы Layouts

|Класс|Описание|Когда использовать|
|---|---|---|
|`QVBoxLayout`|Вертикальный стек|Списки, формы ввода, колонки|
|`QHBoxLayout`|Горизонтальный ряд|Кнопки в ряд, строки таблицы, хедеры|
|`QGridLayout`|Сетка (строки/столбцы)|Калькуляторы, сложные формы, плитки|
|`QFormLayout`|Форма "Лейбл - Поле"|Настройки, профили пользователей|

### Пример сложной вложенности

Задача: Заголовок сверху, посередине две колонки, снизу кнопка.
``` python
from PyQt5.QtWidgets import (QWidget, QVBoxLayout, QHBoxLayout, 
                             QGridLayout, QPushButton, QLabel)

class ComplexLayout(QWidget):
    def __init__(self):
        super().__init__()
        
        # Корневой вертикальный layout
        root_layout = QVBoxLayout(self)
        
        # 1. Верхняя часть (Заголовок)
        header = QLabel("Главное меню")
        root_layout.addWidget(header)
        
        # 2. Средняя часть (Две колонки)
        middle_container = QWidget() # Промежуточный контейнер
        middle_layout = QHBoxLayout(middle_container)
        
        left_col = QVBoxLayout()
        left_col.addWidget(QLabel("Левая панель"))
        left_col.addWidget(QPushButton("Кнопка 1"))
        
        right_col = QVBoxLayout()
        right_col.addWidget(QLabel("Правая панель"))
        right_col.addWidget(QPushButton("Кнопка 2"))
        
        middle_layout.addLayout(left_col)
        middle_layout.addLayout(right_col)
        
        root_layout.addWidget(middle_container)
        
        # 3. Нижняя часть (Кнопка во всю ширину)
        btn_footer = QPushButton("Закрыть")
        root_layout.addWidget(btn_footer)
        
        # Растягиваем среднюю часть, чтобы она заняла всё свободное место
        root_layout.setStretch(1, 1) 
```
### Управление размерами (Size Policy)

По умолчанию виджеты стремятся занять минимум места. Чтобы заставить их растягиваться:

``` python
from PyQt5.QtWidgets import QSizePolicy

# Виджет будет растягиваться по горизонтали, но не по вертикали
widget.setSizePolicy(QSizePolicy.Expanding, QSizePolicy.Fixed)

# Виджет игнорирует layout и имеет фиксированный размер
widget.setFixedSize(100, 50)

# Минимальный размер (layout не может сжать виджет меньше этого)
widget.setMinimumWidth(200)
```

### Отступы и интервалы

``` python
layout.setSpacing(10)          # Расстояние между элементами внутри
layout.setContentsMargins(20, 20, 20, 20) # Отступы от краев контейнера (Left, Top, Right, Bottom)
```

## 3. 🧩 Основные виджеты и их API

### Текстовые поля ввода

``` python
# QLineEdit (одна строка)
line = QLineEdit()
line.setPlaceholderText("Введите email...")
line.setText("user@example.com")
text = line.text()             # Получить текст
line.setReadOnly(True)         # Только чтение
line.clear()                   # Очистить
line.returnPressed.connect(lambda: print("Enter нажат"))

# QTextEdit (многострочный редактор)
editor = QTextEdit()
editor.setPlainText("Много\nстрок\nтекста")
html_content = editor.toHtml() # Получить как HTML
editor.append("Новая строка")  # Добавить в конец
```

### Кнопки и переключатели

``` python
# QPushButton
btn = QPushButton("Нажми меня")
btn.clicked.connect(self.on_click)
btn.setEnabled(False)          # Сделать неактивной (серой)
btn.setDefault(True)           # Активируется по Enter, если окно в фокусе

# QCheckBox
check = QCheckBox("Согласен с условиями")
check.setChecked(True)
is_checked = check.isChecked() # True/False
check.toggled.connect(lambda state: print(f"State: {state}"))

# QRadioButton (группировка обязательна через QButtonGroup или общий родитель)
radio1 = QRadioButton("Вариант А")
radio2 = QRadioButton("Вариант Б")
radio1.setChecked(True)
```

### Выпадающие списки и списки

``` python
# QComboBox
combo = QComboBox()
combo.addItems(["Яблоко", "Банан", "Апельсин"])
combo.addItem("Груша", userData=123) # Можно прикрепить скрытые данные
current_text = combo.currentText()
current_data = combo.currentData()   # Вернет 123 для Груши
combo.currentIndex()                 # Индекс выбранного элемента

# QListWidget (простой список)
list_w = QListWidget()
list_w.addItem("Элемент 1")
item = QListWidgetItem("Элемент 2")
list_w.addItem(item)
list_w.currentItem().text()      # Текст текущего элемента
list_w.takeItem(index)           # Удалить элемент по индексу
```

### Таблицы (QTableWidget)

Самый простой способ показать табличные данные без сложных моделей.

``` python
table = QTableWidget(3, 2) # 3 строки, 2 столбца
table.setHorizontalHeaderLabels(["Имя", "Возраст"])

# Установка данных
item_name = QTableWidgetItem("Иван")
item_age = QTableWidgetItem("25")
table.setItem(0, 0, item_name)
table.setItem(0, 1, item_age)

# Чтение данных
val = table.item(0, 0).text()

# Запрет редактирования
table.setEditTriggers(QAbstractItemView.NoEditTriggers)

# Растягивание колонок по содержимому или равномерно
header = table.horizontalHeader()
header.setSectionResizeMode(QHeaderView.Stretch)
```

## 4. 🔌 Сигналы, слоты и события

### Подключение сигналов

``` python
# Стандартное подключение
btn.clicked.connect(self.handle_click)

# Подключение с аргументами (через lambda или partial)
from functools import partial
btn.clicked.connect(partial(self.handle_id, user_id=42))

# Или lambda (осторожно с замыканиями в циклах!)
for i in range(5):
    btn = QPushButton(str(i))
    # Правильно: передаем i как аргумент по умолчанию
    btn.clicked.connect(lambda checked, x=i: self.on_btn(x)) 
```

### Кастомные сигналы

Позволяют вашим классам общаться друг с другом.

``` python
from PyQt5.QtCore import pyqtSignal, QObject

class Worker(QObject):
    # Объявляем сигналы
    finished = pyqtSignal()
    data_ready = pyqtSignal(str, int)

    def run(self):
        # ... долгая работа ...
        self.data_ready.emit("Результат", 100)
        self.finished.emit()

# Использование
worker = Worker()
worker.data_ready.connect(lambda text, num: print(text, num))
worker.finished.connect(app.quit)
```
### Переопределение событий (Events)

Если стандартных сигналов мало, перехватываем события мыши/клавиатуры.

``` python
def keyPressEvent(self, event):
    if event.key() == Qt.Key_Escape:
        self.close()
    else:
        super().keyPressEvent(event) # Важно вызывать родительский метод

def mousePressEvent(self, event):
    if event.button() == Qt.LeftButton:
        print("Клик в координатах:", event.pos())
    super().mousePressEvent(event)
```

## 5. 🔄 Работа с данными и состоянием

### QTimer (Таймеры и задержки)

``` python
from PyQt5.QtCore import QTimer

# 1. Одноразовая задержка (аналог setTimeout)
QTimer.singleShot(2000, self.do_later)

# 2. Периодическое выполнение (аналог setInterval)
self.timer = QTimer(self)
self.timer.timeout.connect(self.update_clock)
self.timer.start(1000) # Каждую секунду

# Остановка
self.timer.stop()
```

### QSettings (Сохранение настроек)

Автоматически сохраняет данные в реестр (Win) или plist/conf (Mac/Linux).

``` python
from PyQt5.QtCore import QSettings

settings = QSettings("MyCompany", "MyApp")

# Сохранение
settings.setValue("geometry", self.saveGeometry())
settings.setValue("theme", "dark")

# Чтение
theme = settings.value("theme", "light") # "light" - значение по умолчанию
```

### Диалоги (Файлы, Сообщения)

``` python
from PyQt5.QtWidgets import QFileDialog, QMessageBox

# Открытие файла
path, _ = QFileDialog.getOpenFileName(self, "Открыть файл", "", "Images (*.png *.jpg)")
if path:
    print(f"Выбран: {path}")

# Сообщение об ошибке
QMessageBox.critical(self, "Ошибка", "Не удалось подключиться к базе данных")

# Подтверждение
reply = QMessageBox.question(self, "Вопрос", "Удалить запись?", 
                             QMessageBox.Yes | QMessageBox.No)
if reply == QMessageBox.Yes:
    self.delete_record()
```

## 6. ✨ Полезные утилиты и фичи

### 1. Поиск виджета по имени

Удобно, если вы загружаете UI из `.ui` файла или хотите быстро найти элемент в дереве.

``` python
label = self.findChild(QLabel, "my_label_name")
if label:
    label.setText("Нашел!")
```

_Для работы нужно предварительно задать имя:_ `label.setObjectName("my_label_name")`

### 2. Курсоры загрузки

Покажите пользователю, что программа занята.

``` python
from PyQt5.QtCore import Qt
from PyQt5.QtGui import QCursor

QApplication.setOverrideCursor(Qt.WaitCursor) # Песочные часы/спиннер
try:
    heavy_operation()
finally:
    QApplication.restoreOverrideCursor() # Вернуть обычный курсор
```

### 3. Буфер обмена

``` python 
clipboard = QApplication.clipboard()
clipboard.setText("Копировать этот текст")
text = clipboard.text()
```

### 4. Tooltips (Подсказки)

``` python
btn.setToolTip("Нажмите, чтобы сохранить изменения<br><b>Ctrl+S</b>")
# Поддерживает простой HTML
```

### 5. Скрытие/Показ групп виджетов

Вместо удаления виджетов, лучше скрывать их. Layout сам пересчитает геометрию.

``` python 
widget.setVisible(False) # Исчезнет, место схлопнется
widget.setVisible(True)  # Появится
```

## 7. 🎨 Стилизация (QSS) — Опционально

Qt Style Sheets (QSS) похожи на CSS. Применяются через `setStyleSheet`.

### Глобальная стилизация окна## 7. 🎨 Стилизация (QSS) — Опционально

Qt Style Sheets (QSS) похожи на CSS. Применяются через `setStyleSheet`.

### Глобальная стилизация окна

``` python
self.setStyleSheet("""
    QWidget {
        background-color: #f0f0f0;
        font-family: Arial;
        font-size: 14px;
    }
    QPushButton {
        background-color: #0078d7;
        color: white;
        border-radius: 4px;
        padding: 5px 15px;
    }
    QPushButton:hover {
        background-color: #005a9e;
    }
    QPushButton:pressed {
        background-color: #004578;
    }
    QLineEdit {
        border: 1px solid #ccc;
        padding: 4px;
        border-radius: 3px;
    }
""")
```

### Точечная стилизация (через ObjectName)

``` python
btn_special = QPushButton("Важная кнопка")
btn_special.setObjectName("SpecialBtn")

# В stylesheet:
# #SpecialBtn { background-color: red; color: white; }
```

⚠️ **Важно:** QSS не поддерживает все свойства CSS. Например, `margin` работает не везде (лучше использовать `contentsMargins` в layout или `padding` в QSS).