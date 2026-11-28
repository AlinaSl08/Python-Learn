# Отображение статей по слагу (Slug) и метод `get_absolute_url()`

## 1. Что такое Slug и зачем он нужен
**Slug** — уникальный фрагмент URL-адреса, связанный с конкретной записью. Обычно состоит из строчных латинских букв, цифр, дефисов и нижних подчеркиваний (например: `andzhelina-dzholi`).
* **Зачем использовать:** улучшает SEO-ранжирование страниц и делает ссылки понятными для пользователя (ЧПУ).

---

## 2. Функция `get_object_or_404()`
Используется во views для получения одной записи или автоматического выброса исключения `Http404`, если запись не найдена (при `DEBUG = False` отобразится страница 404).

```python
from django.shortcuts import render, get_object_or_404

def show_post(request, post_id):
    post = get_object_or_404(Women, pk=post_id)
    data = {
        'title': post.title,
        'menu': menu,
        'post': post,
        'cat_selected': 1,
    }
    return render(request, 'women/post.html', context=data)
```

### Шаблон отображения поста (`women/post.html`)
```html
{% extends 'base.html' %}

{% block content %}
<h1>{{ post.title }}</h1>

{% if post.photo %}
<p><img class="img-article-left" src="{{ post.photo.url }}"></p>
{% endif %}

{{ post.content|linebreaks }}
{% endblock %}
```

---

## 3. Добавление поля `slug` в существующую таблицу БД
Если в таблице уже есть записи, сразу добавить уникальное обязательное поле нельзя — возникнет ошибка миграции. Процесс выполняется в 3 этапа:

### Шаг 1. Временное поле без уникальности
В `models.py` добавляем поле с параметрами `blank=True` и `default=''`:
```python
class Women(models.Model):
    title = models.CharField(max_length=255, verbose_name="Заголовок")
    slug = models.SlugField(max_length=255, db_index=True, blank=True, default='')
```
Создаем и применяем миграции:
```bash
python manage.py makemigrations
python manage.py migrate
```

### Шаг 2. Заполнение существующих записей уникальными слагами
Через консоль `python manage.py shell_plus`:
```python
for w in Women.objects.all():
    w.slug = 'slug-' + str(w.pk)
    w.save()
```

### Шаг 3. Включение уникальности (`unique=True`)
Возвращаемся в `models.py`, убираем временные заглушки и делаем поле уникальным на уровне БД:
```python
slug = models.SlugField(max_length=255, unique=True, db_index=True, verbose_name="URL")
```
Снова выполняем `makemigrations` и `migrate`.

---

## 4. Настройка маршрута и представления под Slug
1. **Маршрут (`women/urls.py`):** используем конвертер `<slug:...>`:
   ```python
   path('post/<slug:post_slug>/', views.show_post, name='post'),
   ```
2. **Представление (`women/views.py`):** ищем запись по полю `slug`:
   ```python
   def show_post(request, post_slug):
       post = get_object_or_404(Women, slug=post_slug)
       # ...
   ```

---

## 5. Метод `get_absolute_url()` в модели
Используется для централизованного формирования URL-адресов конкретных объектов модели.

### Определение в `models.py`
```python
from django.urls import reverse

class Women(models.Model):
    # ...
    def get_absolute_url(self):
        return reverse('post', kwargs={'post_slug': self.slug})
```

### Вызов в шаблоне (`index.html`)
Указывается **без круглых скобок** (шаблонизатор вызовет метод сам):
```html
<a href="{{ p.get_absolute_url }}">Читать пост</a>
```

### Преимущества `get_absolute_url()` перед тегом `{% url %}`:
* **Единая точка изменения:** если структура URL поменяется (например, обратно на `id`), достаточно поправить код только внутри `get_absolute_url()`, а не во всех шаблонах проекта.
* **Интеграция с Django:** стандартная админ-панель и другие модули Django автоматически используют этот метод для генерации ссылок на записи (кнопка «Смотреть на сайте»).
* Тег `{% url %}` лучше оставить для статических страниц и маршрутов без привязки к конкретным объектам моделей.


---

Ссылка на источник: https://stepik.org/lesson/1089300/step/2?unit=1099878
