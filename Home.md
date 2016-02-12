# Настройка djShow

Программа djShow представляет собой мини-сайт на NodeJS, состоящий из скрипта сервера server.js; файлов для браузера: index.html, djshow.js, background.jpg, favicon.ico; обновляемого файла с данными NowPlaying.txt и вспомогательных скриптов, которые при необходимости можно дополнительно использовать.

Изменяя файл index.html, можно изменить отображение и расширить возможности программы. Внутри файла находится пустой элемент-контейнер:

	<div id="container"></div>
Идентификатор этого контейнера указывается при старте:

	<script>
		djShow('container');
	</script>
![Копия экрана](https://lh3.googleusercontent.com/-BB8hv6AoqJg/VryyVKxq5tI/AAAAAAAAbgw/CLWFYmTkJF0/s800-Ic42/screen.png)

Программа добавляет информацию в контейнер с такими тегами:

	<div id="container">
		<h2>Nada</h2>
		<p>Исполнитель:</p>
		<h1>Carlos di Sarli</h1>
		<h3>(Alberto Podestá)</h3>
		<p class="previous">Предыдущая: “La capilla blanca” Carlos di Sarli</p>
	</div>

Это стандартный режим работы. Также при запуске можно передать дополнительные параметры, значительно расширив возможности программы:

	<script>
		djShow('container', {
			sunset: function(data) {},
			sunrise: function(param) {},
			latency: 3000,
			preload: [],
			remark: {}
		});
	</script>
## sunset
Функция `sunset` выполняется в самом начале смены кадра. Функция может принимать объект `data` - сообщение от сервера с текущим и предыдущим содержимым файла NowPlaying.txt:

	{
		current: '<title>...',
		previous: '<title>...'
	}
## sunrise
Результат выполнения функции `sunset` передается в функцию `sunrise`, которая выполняется в момент появления нового кадра. Пример:

	djShow('container', {
		sunset: function(data) {
			alert('Предыдущее содержимое файла NowPlaying.txt: ' + data.previous);
			return data.current;
		},
		sunrise: function(current) {
			alert('Новое содержимое файла NowPlaying.txt: ' + current);
		}
	});

Больше примеров смотрите в папке `samples`.
## latency
Задержка перед началом отображения нового текста, задается в миллисекундах. По умолчанию 3000 (3 сек.). Необходима для того, чтобы прежний текст успел полностью плавно исчезнуть.

## preload
Массив изображений, которые следует предварительно загрузить. Например:

	preload: ['image1.jpg', 'image2.jpg']
Используется при дополнительном оформлении страницы, как смена фона и т.п. В данном случае предзагрузка нужна для плавной работы вообще и для корректной работы на iOS в частности.

## remark
Поясняющие надписи `Исполнитель:` и `Предыдущая:`. По умолчанию на русском языке. Можно их изменить:

	remark: { artist: 'Выканаўца:', previous: 'Папярэдняя:' }
или

	remark: { artist: 'Виконавець:', previous: 'Попередня:' }
или

	remark: {
		artist: '<span lang="zh">演员</span>',
		previous: '<span lang="zh">前</span>'
	}