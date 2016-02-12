# Настройка экспорта в программе Traktor

Для вывода названия исполняемого трека используется icecast-трансляция. В настройках сервера указывается адрес, порт и минимальное качество потока. Этот же адрес и порт должны быть указаны в скрипте icecast.js. При запуске необходимо указать дополнительный скрипт:

	node server.js icecast
В Traktor в режиме Extended на вкладке Audio recorder включить трансляцию (правый верхний угол).

[Увеличить изображение](https://lh3.googleusercontent.com/-688PzRuD9Pk/VrzSTCstZ3I/AAAAAAAAbhI/Aq7m84PiDe4/s1440-Ic42/screen-traktor.png)
![Traktor](https://lh3.googleusercontent.com/-688PzRuD9Pk/VrzSTCstZ3I/AAAAAAAAbhI/Aq7m84PiDe4/s800-Ic42/screen-traktor.png)