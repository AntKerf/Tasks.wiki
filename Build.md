## Требования
 CMake 3.15 и больше

Опционально: OpenCV(c QT), Boost(filesystem, algorithm, date_time, property_tree)
# Сборка двух проектов с помощью CMake
Для сборки сразу двух проектов есть CMakeLists.txt в корневой папке репозитория 'Tasks'
Запускаем CMake-Gui и настраиваем пути к репозиторию и папке для сборки, жмем Configure

В моем случае это так:
 
![1](https://i.ibb.co/NrZ177Z/Screenshot-35.png)

После необходимо выбрать необходимый вариант сборки, debug или release. А так же если у вас есть Boost и OpenCV то вы можете это указать и тогда CMake сам добавить необходимые .lib файлы в зависимости проектов.

![2](https://i.ibb.co/MV28MkT/Screenshot-36.png)

Жмем Generate, если вы выбрали Have Boost или Have OpenCV появится ошибка, тут необходимо будет ввести пути к библиотекам.

В моем случае для Boost это: "D:\Libraries\Boost\boost_1_73_0_msvc_142_32\include"

Для OpenCV: "D:\Libraries\Opencv-451\msvc-v142\with_qt\x86\vc16\lib"

Жмем Generate:

 ![3](https://i.ibb.co/ZcygFrY/Screenshot-34.png)

Далее необходимо открыть проект, либо через кнопку CMake 'Open project' либо в папке build Tasks.sln

Если библиотека Boost не находит путь к .lib файлам то необходимо в свойствах проектов это указать(Для двух проектов сразу, для всех конфигураций сборки)

![4](https://i.ibb.co/0X0Mmr1/Screenshot-37.png)

Далее можно запускать отладчик. Чтобы запустить определённый проект необходимо найти его в обозревателе решений нажать по нем ПКМ -> назначить запускаемым проектом.

Для запуска необходимы dll файлы библиотеки OpenCV, их необходимо разместить в директории с .exe проекта

например:(D:\Users\Documents\GitHub\Tasks\build\Clusterizer\Debug)

![5](https://i.ibb.co/LgphyLP/Screenshot-32.png)

Необходимые dll можно взять в папке с OpenCV. Папку platforms можно взять в папке Qt. Для меня это (D:\Qt\5.15.1\msvc2019\plugins)

После размещения dll и папки platforms проект готов к запуску.