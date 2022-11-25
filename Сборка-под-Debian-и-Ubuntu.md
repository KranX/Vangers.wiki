## Сборка Вангеров под Debian/Ubuntu

Зависмости:

```
sudo apt-get install cmake libsdl2-dev libsdl2-net-dev libogg-dev libvorbis-dev libavcodec-dev libavformat-dev libavutil-dev git
```

Сборка clunk:

```bash
git clone https://github.com/stalkerg/clunk
cmake -DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_C_COMPILER=/usr/bin/gcc-9 -DCMAKE_CXX_COMPILER=/usr/bin/g++-9 . && make && sudo make install
```

Сборка, собственно, игры:

```bash
git clone https://github.com/KranX/Vangers.git
cd Vangers 
mkdir build && cd build && cmake -DCMAKE_C_COMPILER=/usr/bin/gcc-9 -DCMAKE_CXX_COMPILER=/usr/bin/g++-9 -DBINARY_SCRIPT=OFF ..
make
```

## Запуск

Перво-наперво нужно достать ресурсы, например, из Steam:

```bash
cp -r ~/.steam/steam/SteamApps/common/Vangers/data ~/safe_place
```

Далее содержимое `.../Vangers/data` из git копируем в `~/safe_place` с заменой файлов. _Помните, что в разных ветках git-репозитория содержимое /data может различаться._

Собранный бинарник из `.../Vangers/build/src` тоже помещаем в `~/safe_place`.

Запускаем:

```bash
cd ~/safe_place
./vangers
```