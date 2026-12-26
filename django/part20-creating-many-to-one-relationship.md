# Связь «многие к одному» (`ForeignKey`) в Django

## 1. Основная концепция
Класс `ForeignKey` используется для создания связи **«многие к одному»** (many-to-one) между таблицами БД.
* **Первичная модель (`Category`)** — сторона «один» (одна категория может содержать множество постов).
* **Вторичная модель (`Women`)** — сторона «многие» (каждый пост привязан только к одной категории).

> **Важно:** Django автоматически добавляет суффикс `_id` к имени поля в БД. Поле модели `cat` в таблице базы данных будет называться `cat_id`.

---

## 2. Обязательные аргументы `ForeignKey`

```python
cat = models.ForeignKey('Category', on_delete=models.PROTECT)
```

1. **`to`** — ссылка на класс первичной модели или её имя в виде строки (`'Category'`). 
   * *Примечание:* Строковый формат обязателен, если первичная модель объявлена в файле `models.py` ниже вторичной.
2. **`on_delete`** — определяет поведение при удалении записи из первичной таблицы (`Category`).

### Варианты параметра `on_delete`:
* `models.CASCADE` — каскадное удаление: вместе с категорией удаляются все связанные с ней посты.
* `models.PROTECT` — запрещает удаление категории, если к ней привязан хотя бы один пост (выбрасывает исключение `ProtectedError`).
* `models.SET_NULL` — устанавливает значение `NULL` в поле внешнего ключа у связанных постов (требует `null=True`).
* `models.SET_DEFAULT` — устанавливает значение по умолчанию (требует указания `default`).
* `models.SET(...)` — устанавливает пользовательское значение или результат вызова переданной функции.
* `models.DO_NOTHING` — ничего не делает на стороне Django (может вызвать ошибку целостности в БД).

---

## 3. Описание моделей (`women/models.py`)

```python
class Category(models.Model):
    name = models.CharField(max_length=100, db_index=True)  # db_index ускоряет поиск по полю
    slug = models.SlugField(max_length=255, unique=True, db_index=True)

    def __str__(self):
        return self.name
```

Во вторичной модели `Women` добавляется поле связи:
```python
cat = models.ForeignKey('Category', on_delete=models.PROTECT)
```

---

## 4. Пошаговое создание миграций при наличии данных в БД

Если в таблице `Women` уже есть записи, добавить обязательный внешний ключ напрямую нельзя — СУБД не знает, чем заполнить новое поле для старых строк.

**Алгоритм обхода:**
1. Временно разрешаем пустые значения в поле:
   ```python
   cat = models.ForeignKey('Category', on_delete=models.PROTECT, null=True)
   ```
2. Создаём и применяем миграцию:
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```
3. Запускаем интерактивную консоль (`python manage.py shell_plus`), создаём категории и заполняем `cat_id` у существующих записей:
   ```python
   Category.objects.create(name='Актрисы', slug='aktrisy')
   Category.objects.create(name='Певицы', slug='pevicy')

   w_list = Women.objects.all()
   w_list.update(cat_id=1)
   ```
4. Убираем `null=True` из модели `Women` и снова проводим миграции (`makemigrations` -> выбор пункта `2` -> `migrate`).

---

## 5. Проверка работы ограничений (`shell_plus`)

* **При `models.PROTECT`:**
  * Удаление используемой категории (`Category.objects.get(pk=1).delete()`) вызовет ошибку `ProtectedError`.
  * Удаление пустой категории (`Category.objects.get(pk=2).delete()`) пройдёт успешно.
* **При `models.CASCADE`:**
  * Удаление категории (`Category.objects.get(pk=1).delete()`) удалит как саму категорию, так и все посты из `Women`, которые к ней относились.

---

Ссылка на источник: https://stepik.org/lesson/1089303/step/2?unit=1099881
