# API. Возможности djShow в браузере

Программа djShow представляет собой мини-сайт, состоящий из файла index.html, скрипта djshow.js и нескольких вспомогательных файлов. Внитри index.html при старте элемент-контейнер пустой.

	<div id="container"></div>
При запуске скрипта в него передается идентификатор элемента, в котором будет отображаться информация о треке:

	djShow('container');
![Копия экрана](https://lh3.googleusercontent.com/-BB8hv6AoqJg/VryyVKxq5tI/AAAAAAAAbgw/CLWFYmTkJF0/s800-Ic42/screen.png)

Информация в контейнер добавляется программой в таком виде (пример):

	<div id="container">
		<h2>Nada</h2>
		<p>Исполнитель:</p>
		<h1>Carlos di Sarli</h1>
		<h3>(Alberto Podestá)</h3>
		<p class="previous">Предыдущая: “La capilla blanca” Carlos di Sarli</p>
	</div>
Также при запуске можно передать дополнительные параметры, значительно расширив возможности программы:

	djShow('container', {
		sunset: function(data) {},
		sunrise: function(param) {},
		latency: 3000,
		preload: [],
		remark: {}
	});
##sunset
Функция `sunset` выполняется в самом начале смены кадра. Функция может принимать объект `data` - сообщение от сервера с текущим и предыдущим содержимым файла NowPlaying.txt:

	{
		current: '<title>...',
		previous: '<title>...'
	}
##sunrise
Результат выполнения функции `sunset` передается в функцию `sunrise`, которая выполняется в момент появления нового кадра. Пример:

	djShow('container', {
		sunset: function(data) {
			alert('Предыдущее содержимое файла NowPlaying.txt:\n' + data.previous);
			return data.current;
		},
		sunrise: function(current) {
			alert('Новое содержимое файла NowPlaying.txt:\n' + current);
		}
	});
##latency
Задержка перед началом отображения нового текста, задается в милисекундах. По умолчанию 3000 (3 сек.). Необходима для того, чтобы прежний текст успел полностью плавно исчезнуть.

##preload
Массив изображений, которые следует предварительно загрузить. Например:

	preload: ['image1.jpg', 'image2.jpg']
Используется при дополнительном оформлении страницы, как смена фона и т.п. В данном случае предзагрузка нужна для плавной работы вообще и для корректной работы на iOS в часности.

##remark
Поясняющие надписи. По умолчанию на русском языке: 

	remark: { artist: 'Исполнитель', previous: 'Предыдущая' }
Можно изменить на любые другие на любом языке:

	remark: { artist: 'Выканаўца', previous: 'Папярэдняя' }
или

	remark: { artist: 'Виконавець', previous: 'Попередня' }
или

	remark: { artist: '<span lang="zh">演员</span>', previous: '<span lang="zh">前</span>' }