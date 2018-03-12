Сборка Вангеров под Debian/Ubuntu.


Зависмости (?уточнить):
```
sudo apt-get install libsdl2-2.0-0 libsdl2-dev libsdl2-net-2.0-0 libsdl2-net-dev libsdl2-image-2.0-0 libsdl2-image-dev libvorbis0a libvorbis-dev ffmpeg libavcodec-dev libavformat-dev libavutil-dev zlib1g zlib1g-dev git checkinstall
```


***



Сборка clunk:

```
git clone https://github.com/stalkerg/clunk
cd clunk
mkdir build
cd build
cmake ..
make -j2
checkinstall
```
```
sudo dpkg -i _package_name_.deb
```


***

Сборка, собственно, игры:

``` 
git clone https://github.com/KranX/Vangers.git
cd Vangers 
```

Выбираем нужную ветку, например **hd** или **master**: 

```
git checkout hd
```
```
mkdir build
cd build
cmake .. 
```
(из **hd** собираем с флагом: ```cmake .. -DBINARY_SCRIPT=OFF```)
```
make -j2
```

***


Запуск: 

перво-навперво нужно достать ресурсы, например, из steam: 
```
cp -r ~/.steam/steam/SteamApps/common/Vangers/data ~/safe_place
```

Далее содержимое `.../Vangers/data` из git копируем в `~/safe_place` с заменой файлов. _Помните, что в разных ветках git-репозитория содержимое /data может различаться._

Собранный бинарник из `.../Vangers/build/src` тоже помещаем в `~/safe_place`

Запускаем
```
cd ~/safe_place
./vangers
```

HD запускаем с ключами разрешения:
```
./vangers --screen-width 1280 --screen-height 720
``` 

PROFIT (или нет).