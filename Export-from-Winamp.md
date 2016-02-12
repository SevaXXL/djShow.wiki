# Настройка экспорта в программе Winamp
Для работы необходим бесплатный плагин [Now Playing](http://ru.winamp.com/en/node/2261) или платный ($5) плагин [Now Playing Winamp Plugin](http://brandon.fuller.name/archives/2007/01/21/17.15.20/).

В платном настроить нужно только XML, указав экспорт в файл NowPlaying.txt в папке проекта и кодировку UTF-8.

В бесплатном плагине настроек чуть больше. Для начала необходимо создать файл-шаблон с расширением html в папке Winamp\np_templates\NowPlaying.html. В этом файе разместить строчки:

	Artist: [np:Artist1]
	Title: [np:Title1]
Теперь включаем в настройках Winamp работу плагина и задержку в 4 секунды:
![Now Playing plugin](https://lh3.googleusercontent.com/-8wxq4_vKfF0/Vr4BEU5_BUI/AAAAAAAAbhs/ixkU4goeB6A/s800-Ic42/winamp1.png)

Указываем поля, которые будем экспортировать:
![Now Playing plugin](https://lh3.googleusercontent.com/-US0ec6V7-FE/Vr4BEUSjikI/AAAAAAAAbhw/R-6jAE3Di08/s800-Ic42/winamp3.png)

Указываем созданный файл шаблона:
![Now Playing plugin](https://lh3.googleusercontent.com/--QCGJDD58x8/Vr4BEy9ZBAI/AAAAAAAAbhw/kihNzmzqTE8/s800-Ic42/winamp4.png)

Включаем запись во внешний файл. Указываем путь к папке проекта djShow и имя файла - это должен быть новый фал с уникальным именем:
![Now Playing plugin](https://lh3.googleusercontent.com/-_RlhlthV_cI/Vr4BEdDJeTI/AAAAAAAAbhw/grZ3hemoC4Y/s800-Ic42/winamp2.png)

Так как Winamp работает в кодировке отличной от используемой в djShow, при старте сервера нужно указать имя дополнительного модуля:

	node.exe server.js decode