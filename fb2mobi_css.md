# Настройка стилей и шрифтов

Перед настройкой стилей настоятельно рекомендуется изучить структуру файла [fb2](http://www.fictionbook.org/index.php/FictionBook) и основы [css](https://ru.wikipedia.org/wiki/CSS). 

Файлы стилей располагаются в подпапке profiles папки, где расположен файл конфигурации программы fb2mobi.config. Подробно о файле конфигурации читайте в разделе [[Настройка fb2mobi.config|fb2mobi_conf]].

Для создания нового файла стилей скопируйте файл `default.css` с новым именем и вносите правки в скопированный файл. Не забудьте указать ссылку на свой файл стилей в параметре `css` нужного профиля в файле `fb2mobi.config`. 
```xml
<css parse="True">profiles/имя_вашего_файла_стилей.css</css>
```
Значение параметр `parse` рекомендуется всегда выставлять в `True`. Обратите внимание, что ссылка на файл css указывается как относительный путь от папки в которой расположен файл `fb2mobi.config`.

Список поддерживаемых всех поддерживаемых стилей смотрите в файле `default.css`. Ниже приведены рекомендации по настройке стилей отдельных элементов книги.

## Настройка стилей отдельных элементов
### Заголовки и подзаголовки
Для управления стилями заголовков предназначены следующие стили:
.h0-.h6
p.title
.titleblock
.titleblock_nobreak

Подзаголовки
.subtitle
p.subtitle

### Аннотации
.annotation

### Основной текст
### Стихи
.poem
.poem p
.stanza

### Цитаты
.cite
### Эпиграфы
.epigraph
.text-author

### Сноски
.anchor
.linkanchor
.inlineanchor
.blockanchor

.inlinenote
.inlinenote::before
.inlinenote::after
.blocknote
.floatnote
.notenum

### Буквица
span.dropcaps
p.dropcaps

### Виньетки
.vignette_title_before
.vignette_title_after
.vignette_chapter_end

### Прочее
@page
.indent0-.indent6
.emphasis
.emptyline
.strong
.strike

## Настройка шрифтов
.titleblock, .text-author, p, p.title, .cite, .poem, .table th, .table td, .annotation, body
