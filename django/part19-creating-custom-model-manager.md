# Пользовательские менеджеры моделей и перечисления в Django

## 1. Пользовательские менеджеры моделей (`models.Manager`)

Менеджер — это интерфейс, через который выполняются запросы к базе данных. По умолчанию в каждой модели Django автоматически создаётся менеджер `objects`.

### Создание собственного менеджера
Чтобы создать менеджер с предустановленной фильтрацией, нужно унаследоваться от `models.Manager` и переопределить метод `get_queryset()`:

```python
class PublishedModel(models.Manager):
    def get_queryset(self):
        return super().get_queryset().filter(is_published=Women.Status.PUBLISHED)
```

### Подключение к модели
Менеджеры объявляются как атрибуты класса модели:

```python
class Women(models.Model):
    # ... поля модели ...
    objects = models.Manager()  # Обязательно прописать явно!
    published = PublishedModel()
```

> **Важно:** Как только в модели появляется хотя бы один пользовательский менеджер, стандартный менеджер `objects` перестаёт создаваться автоматически. Если он нужен, его необходимо объявить вручную.

### Использование во `views.py`
Вместо громоздкой фильтрации `Women.objects.filter(is_published=1)` теперь используется короткий вызов нового менеджера:

```python
def index(request):
    posts = Women.published.all()
    # ...
```

---

## 2. Перечисляемые поля (`IntegerChoices` и `TextChoices`)

Перечисления позволяют заменить непонятные числа (`0`, `1`) или строки на осмысленные именованные константы.

* `models.IntegerChoices` — для числовых наборов значений.
* `models.TextChoices` — для строковых наборов значений.

### Объявление в модели
Класс перечисления обычно создаётся внутри класса модели:

```python
class Women(models.Model):
    class Status(models.IntegerChoices):
        DRAFT = 0, 'Черновик'
        PUBLISHED = 1, 'Опубликовано'

    is_published = models.BooleanField(
        choices=Status.choices, 
        default=Status.DRAFT
    )
```

* **Первый элемент кортежа** (`0`, `1`) — значение, которое сохраняется в БД.
* **Второй элемент кортежа** (`'Черновик'`, `'Опубликовано'`) — человекочитаемая метка для форм и админ-панели.

### Полезные свойства класса перечисления
* `Women.Status.choices` → `[(0, 'Черновик'), (1, 'Опубликовано')]` (передаётся в параметр поля `choices`).
* `Women.Status.values` → `[0, 1]` (список значений для БД).
* `Women.Status.labels` → `['Черновик', 'Опубликовано']` (список читаемых меток).
* `Women.Status.DRAFT` / `Women.Status.PUBLISHED` → обращение к конкретным значениям (`0` и `1`) в коде.
* `post.get_is_published_display()` → встроенный метод экземпляра модели, возвращающий читаемую метку текущего значения.

> **Технический нюанс:** В уроке `IntegerChoices` передаётся в `BooleanField`. На уровне БД это работает, но в формах и админ-панели Django возможен конфликт типов (`int` против `bool`). На практике для `IntegerChoices` надёжнее использовать `models.IntegerField` или `models.SmallIntegerField`.

---

## 3. Применение изменений и работа в консоли

1. **Создание и применение миграций** (обязательно после добавления `choices`):
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```

2. **Обновление записей через `shell_plus`**:
   ```bash
   python manage.py shell_plus --print-sql
   ```
   ```python
   w = Women.objects.all()
   w.update(is_published=Women.Status.PUBLISHED)
   ```

---

Ссылка на источник: https://stepik.org/lesson/1089301/step/2?unit=1099879
