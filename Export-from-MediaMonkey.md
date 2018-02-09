# Настройка экспорта в программе MediaMonkey

Для экспорта используется скрипт [OutputTextFile.vbs](https://github.com/SevaXXL/djShow/blob/master/scripts/OutputTextFile.vbs), который при старте новой композиции сохраняет информацию в текстовый файл. Перед использованием необходимо в скрипте указать путь к файлу и сохранить скрипт в папку `c:\\Program Files(...)\MediaMonkey\Scripts`. Там же в файле `Scripts.ini` нужно добавить строчки:

	[OutputTextFile]
	FileName=OutputTextFile.vbs
	ProcName=OutputTextFile
	Language=VBScript
	ScriptType=2