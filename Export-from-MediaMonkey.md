Данный скрипт при старте новой композиции сохраняет информацию в текстовый файл. Перед использованием необходимо в скрипте указать путь к файлу и сохранить скрипт в папку `c:\\Program Files(...)\MediaMonkey\Scripts`. Там же в файл `Scripts.ini` нужно добавить строчки:

	[OutputTextFile]
	FileName=OutputTextFile.vbs
	ProcName=OutputTextFile
	Language=VBScript
	ScriptType=2