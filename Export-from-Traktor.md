# Настройка экспорта в программе Traktor

Для вывода названия исполняемого трека используется icecast-трансляция. Настройки сервера - Address: `localhost` Port: `8000` Format: наименьшее качество. Такие же должны быть в скрипте icecast.js. При запуске необходимо указать дополнительный скрипт:

	node server.js scripts/icecast.js
В Traktor в режиме Extended на вкладке Audio recorder включить трансляцию.

[Увеличить изображение](https://lh3.googleusercontent.com/-688PzRuD9Pk/VrzSTCstZ3I/AAAAAAAAbhI/Aq7m84PiDe4/s1440-Ic42/screen-traktor.png)
![Traktor](https://lh3.googleusercontent.com/-688PzRuD9Pk/VrzSTCstZ3I/AAAAAAAAbhI/Aq7m84PiDe4/s800-Ic42/screen-traktor.png)