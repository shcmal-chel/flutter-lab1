# Лабораторная работа №1. Быстрое погружение в язык Dart

## Цель работы:

Изучить основы языка **Dart**, сравнивая синтаксис и концепции с ранее изученными языками Kotlin и C#. Создать консольное приложение **ToDo**.

## Необходимые инструменты:
- Dart SDK 3.0+
- VS Code (рекомендуется для лабораторной работы), либо IntelliJ IDEA /Android Studio с установленным плагином Dart
- Git

___

## Теоретическая часть. Что такое Dart?

**Dart** — объектно-ориентированный язык программирования, разработанный **Google**.

Основные характеристики:

* **Статическая типизация** с выводом типов (type inference)
* **Sound Null Safety** — контроль nullable/nonnull значений на этапе компиляции
* **Встроенная асинхронность** (Future, async/await, Stream)
* Возможность компиляции:
    * в нативный код (AOT)
    * в JIT (для разработки)
    * в JavaScript (для Web)
* Основной язык фреймворка Flutter

___

## Примеры кода

```dart
class Todo {
  final int id;
  String title;
  bool isDone;
  Todo({required this.id, required this.title, this.isDone = false});
  Todo.empty() : id = 0, title = '', isDone = false;
  @override
  String toString() => '${isDone ? '+' : '-'} [$id] $title';
}

```
## Автор
Шмаль Иван Максимович
## Группа
ИСП-232
## Лицензия
Проект создан в учебных целях.
