# 3
import tkinter as tk
from tkinter import ttk
from datetime import datetime

def add_training():
    date = entry_date.get()
    tr_type = entry_type.get()
    duration = entry_duration.get()
    # Проверка корректности ввода (см. п.5)
    tree.insert("", "end", values=(date, tr_type, duration))

root = tk.Tk()
tree = ttk.Treeview(root, columns=("Дата", "Тип", "Длительность"), show="headings")
tree.heading("Дата", text="Дата")
tree.heading("Тип", text="Тип")
tree.heading("Длительность", text="Длительность")
tree.pack()

entry_date = tk.Entry(root)
entry_date.pack()
entry_type = tk.Entry(root)
entry_type.pack()
entry_duration = tk.Entry(root)
entry_duration.pack()
btn_add = tk.Button(root, text="Добавить тренировку", command=add_training)
btn_add.pack()

root.mainloop()
def filter_trainings():
    filter_type = entry_filter_type.get()
    filter_date = entry_filter_date.get()
    for item in tree.get_children():
        values = tree.item(item, "values")
        if (not filter_type or filter_type in values[1]) and (not filter_date or filter_date in values[0]):
            tree.item(item, tags=("show",))
        else:
            tree.item(item, tags=("hide",))
    tree.tag_configure("show", foreground="black")
    tree.tag_configure("hide", foreground="gray")
    import json

def save_to_json():
    data = [tree.item(i)["values"] for i in tree.get_children()]
    with open("trainings.json", "w") as f:
        json.dump(data, f)

def load_from_json():
    try:
        with open("trainings.json", "r") as f:
            data = json.load(f)
        for row in data:
            tree.insert("", "end", values=row)
    except FileNotFoundError:
        pass
def validate_input(date, duration):
    try:
        datetime.strptime(date, "%Y-%m-%d")
    except ValueError:
        return False, "Неверный формат даты"
    try:
        dur = float(duration)
        if dur <= 0:
# Training Planner

## Автор: Иван Иванов

Описание: Приложение для планирования тренировок с фильтрацией и сохранением данных в JSON.

## Использование
1. Запустите `main.py`.
2. Введите дату (ГГГГ-ММ-ДД), тип тренировки и длительность.
3. Нажмите «Добавить тренировку».
4. Используйте фильтры по типу и дате.
5. Данные сохраняются в `trainings.json`.

## Примеры тестов
- Добавьте несколько тренировок с разными типами и датами.
- Проверьте фильтрацию по типу и дате.
- Закройте и откройте приложение — данные должны загрузиться из JSON.
            return False, "Длительность должна быть положительной"
    except ValueError:
        return False, "Длительность — не число"
    return True, ""
