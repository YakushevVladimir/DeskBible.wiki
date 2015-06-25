`http://ph4.ru/x.php?[book=val1]&[group=val2]&[format=val3]`

где:

- `book` - один из доступных форматов модулей: mybible, mac, softprojector, zefania. Если параметр не указан, то возвращается список модулей Цитаты из Библии.
- `group` - фильтр по группам модулей:
    * bibles - Синодальная Библия
    * dictionary - Словари    
    * subheadings - Подзаголовки
    * plan - Планы чтения
    * devotions - Ежедневные чтения
    * crossreferences - Перекрестные ссылки
    * commentaries - Комментарии
- `format` - формат возвращаемого файла с данными: json, xml, csv. Если не указан, то возвращает в формате JSON 
    
### Примеры ###
    
`
http://ph4.ru/x.php?group=dictionary&format=xml
`
- только модули со словарями для Цитаты из Библии в формате XML

`
http://ph4.ru/x.php?group=bibles
`
- только модули с текстами Библии для Цитаты из Библии в формате JSON
