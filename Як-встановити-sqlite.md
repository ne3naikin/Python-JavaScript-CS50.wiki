Спробував працювати з sqlite у python, але нічого не вийшло. З'являлось таке сповіщення:
```
sqlite3 : The term 'sqlite3' is not recognized as the name of a cmdlet, function, script file, or operable program. Check the spell
ing of the name, or if a path was included, verify that the path is correct and try again.
At line:1 char:1
+ sqlite3 flights
+ ~~~~~~~
    + CategoryInfo          : ObjectNotFound: (sqlite3:String) [], CommandNotFoundException
    + FullyQualifiedErrorId : CommandNotFoundException
```
Щоб цього не було треба пити за посиланням на сайт - https://www.sqlite.org/download.html, та звантажити з розділу, або як его там правильно назвати, "**`Precompiled Binaries for Windows`**" такі файли '_`sqlite-dll-win64-x64-3360000.zip`_' (для 64 битної версії, інакше для 32), та звантажити ще такий файл '_`sqlite-tools-win32-x86-3360000.zip`_' (підозрюю що потрібен тільки файл sqlite3.exe, інші теж не помішають, як що чесно не знаю, може вони теж потрібні). Потім це розпаковуймо у одну теку з назвою латинськими літерами. Я розпакував у таку теку 'sqlite-dll-win64-x64-3360000' та переніс сюди '`C:\Program Files\sqlite-dll-win64-x64-3360000`'. 

Дали потрібно у системі прописати так званий `PATH`. Для цього заходимо у `Система` (права кнопка миші по значу віндовс на панелі завдань), там шукаємо надпис '_`Додаткові налаштування системи`_', клацаємо й знаходимо таку надпис на вкладці '_`Додатково`_', там шукаємо надпис '_`Змінити оточення`_'. Вискоче вікно де шукаємо (в другій половині) таке слово як 'path' зліва, виділяємо його, та нажимаємо '_`Редагувати`_'. Вискоче ще одне вікно там нажимаємо кнопку '_`Створити`_' та вставляємо шлях (теку) куди був встановлений '_`sqlite`_', в моєму випадку це був такий шлях '`C:\Program Files\sqlite-dll-win64-x64-3360000`'. Дали три рази по '**`OK`**'

Перевірив. Все працює.

```concole
PS D:\Мои документы\Вебпрограмування з Python та JavaScript CS50> sqlite3
SQLite version 3.36.0 2021-06-18 18:36:39
Enter ".help" for usage hints.
Connected to a transient in-memory database.
Use ".open FILENAME" to reopen on a persistent database.
sqlite>
sqlite> 
sqlite> 
PS D:\Мои документы\Вебпрограмування з Python та JavaScript CS50> 
```

YouTube ресурс де це все описується, але англійською - https://www.youtube.com/watch?v=9Mo8jjS-FMQ (SOLVED: Sqlite3 Is not recognizes as internal or external command.)