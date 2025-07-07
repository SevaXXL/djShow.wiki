# Настройка экспорта в программе Winamp

UPD Для Winamp необходим плагин [WinampNowPlayingToFile](https://github.com/Aldaviva/WinampNowPlayingToFile)

Для Winamp необходим плагин [Now Playing](http://ru.winamp.com/en/node/2261) Для начала необходимо создать файл-шаблон с расширением html в папке `Winamp\np_templates\NowPlaying.html`. В этом файле разместить строчки:

	<artist>[np:Artist1]</artist>
	<title>[np:Title1]</title>
	<genre>[np:Genre1]</genre>
	<year>[np:Year1]</year>
Включить в настройках Winamp работу плагина:
![Now Playing plugin](https://lh3.googleusercontent.com/-8wxq4_vKfF0/Vr4BEU5_BUI/AAAAAAAAbhs/ixkU4goeB6A/s800-Ic42/winamp1.png)

Указать поля, которые необходимо экспортировать:
![Now Playing plugin](https://lh3.googleusercontent.com/-US0ec6V7-FE/Vr4BEUSjikI/AAAAAAAAbhw/R-6jAE3Di08/s800-Ic42/winamp3.png)

Указать созданный ранее файл шаблона:
![Now Playing plugin](https://lh3.googleusercontent.com/--QCGJDD58x8/Vr4BEy9ZBAI/AAAAAAAAbhw/kihNzmzqTE8/s800-Ic42/winamp4.png)

Включить запись во внешний файл. Его нужно предварительно создать - это должен быть новый файл с уникальным именем:
![Now Playing plugin](https://lh3.googleusercontent.com/-_RlhlthV_cI/Vr4BEdDJeTI/AAAAAAAAbhw/grZ3hemoC4Y/s800-Ic42/winamp2.png)

При проблемах с кодировкой свяжитесь с автором программы djShow.