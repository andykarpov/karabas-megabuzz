## Karabas-MegaBuzz How-to

[English](HOWTO.en.md) | Русский

### Прозвонка спартана

Запаивание компонентов на плату желательно начать со спартана. 
После запаивания спартана, желательно прозвонить плату.
Для этого мультиметр в режиме прозвонки (диодов), красным щупом становимся на землю. 
А черным щупом тыкаем в пятаки, отмеченные красным цветом на карте прозвонки [верх revA](docs/karabas-megabuzz_revA_top_map.png) и [низ revA](docs/karabas-megabuzz_revA_bottom_map.png).
Для остальных ревизий также имеются карты прозвонки:
[верх revA1](docs/karabas-megabuzz_revA1_top_map.png) и [низ revA1](docs/karabas-megabuzz_revA1_bottom_map.png), [верх revA2](docs/karabas-megabuzz_revA2_top_map.png) и [низ revA2](docs/karabas-megabuzz_revA2_bottom_map.png), [верх revA3](docs/karabas-megabuzz_revA3_top_map.png) и [низ revA3](docs/karabas-megabuzz_revA3_bottom_map.png).
Эти же пятаки подсвечены в интерактивных BOM, ссылки есть в [README](README.ru.md#инструкции-и-документация).
Все отмеченные пятаки должны показывать примеро одинаковые показания.
Если звонится в 0 - значит, вероятно, шар имеет КЗ с землей.
Если не звонится - значит, вероятно, шар не сел. Нужно еще раз подогреть плату, подуть феном, качнуть камень.

### Прошивка

Чтобы запустить плату, ее необходимо прошить.
Для удешевления конструкции, на плате JTAG header разведен для подключения Altera USB Blaster.

Соответственно, шить SPI флешку можно несколькими путями:

1) засунуть в программатор и прошить BIN-файл прошивки, ПЗУ для GS и конфигурационную ПЗУ (битстрим с 0 адреса, ПЗУ для GS с адреса 0x100000, конфиг с адреса 0x1F0000), или готовый полный образ флешки (см. ниже)
2) подключить Xilinx Platform USB Cable программатор и прошить с помощью iMPACT (битстрим с 0 адреса, ПЗУ для GS с адреса 0x100000, конфиг с адреса 0x1F0000)
3) взять сторонний опен-сорсный проект openFPGALoader и прошить любым JTAG-совместимым программатором, включая Altera USB Blaster
4) то же самое, но через openOCD
5) то же самое, но через urJTAG

Первые 2 пункта нет смысла описывать.

#### Полный образ флешки для программатора

Для пункта 1 Makefile собирает готовый raw-образ всей флешки с той же раскладкой, что и цели `make flash*` (битстрим с 0, ПЗУ GS с 0x100000, прошивка neorv32 с 0x180000 для XC6SLX25, конфиг с 0x1F0000), пустое место заполнено 0xFF.

Готовые образы для всех ревизий лежат в репозитории, ссылки на них есть и в таблице в [README](README.ru.md#прошивки-и-пзу-для-spi-флешки):

| Ревизия | XC6SLX16 | XC6SLX25 |
| :--- | :--- | :--- |
| revA | [karabas_megabuzz_full.bin](firmware/src/syn/work16/karabas_megabuzz_full.bin) | [karabas_megabuzz_full.bin](firmware/src/syn/work25/karabas_megabuzz_full.bin) |
| revA1 | [karabas_megabuzz_a1_full.bin](firmware/src/syn/work16/karabas_megabuzz_a1_full.bin) | [karabas_megabuzz_a1_full.bin](firmware/src/syn/work25/karabas_megabuzz_a1_full.bin) |
| revA2 | [karabas_megabuzz_a2_full.bin](firmware/src/syn/work16/karabas_megabuzz_a2_full.bin) | [karabas_megabuzz_a2_full.bin](firmware/src/syn/work25/karabas_megabuzz_a2_full.bin) |
| revA2, без DivMMC | [karabas_megabuzz_a2_nommc_full.bin](firmware/src/syn/work16/karabas_megabuzz_a2_nommc_full.bin) | [karabas_megabuzz_a2_nommc_full.bin](firmware/src/syn/work25/karabas_megabuzz_a2_nommc_full.bin) |
| revA3 | [karabas_megabuzz_a3_full.bin](firmware/src/syn/work16/karabas_megabuzz_a3_full.bin) | [karabas_megabuzz_a3_full.bin](firmware/src/syn/work25/karabas_megabuzz_a3_full.bin) |

Собрать их самому можно из каталога `firmware/src/syn`:

`make image16_a3` → `work16/karabas_megabuzz_a3_full.bin`

Цели называются так же, как цели прошивки: `image{16,25}`, `image{16,25}_a1`, `image{16,25}_a2`, `image{16,25}_a2_nommc`, `image{16,25}_a3`; `make images` собирает все. Нужен уже собранный `.bin` битстрима.

Образ занимает 2 МБ (объем 25Q16) и подходит и для 25Q16, и для 25Q128: на большей флешке он шьется так же, с адреса 0. Программы вроде NeoProgrammer/AsProgrammer или XGecu пишут файл меньше чипа без вопросов. flashrom требует образ размером с чип, для него собираем 16 МБ: `make images IMG_SIZE=0x1000000`.
Остановимся подробнее на пунктах 3 и 4 - openFPGALoader (годится пока только для камней xc6slx16, под xc6slx25 в openFpgaLoader'е есть какие-то косяки, флешку он через jtag-spi мост не видит) и openocd.

#### Прошивка с помощью openFPGALoader

1) Ставим openFPGALoader (в современных linux-дистрибутивах он есть из коробки, но версия древняя, поэтому лучше собрать из сырцов согласно мануалу с сайта производителя). Также имеются сборки под windows и mac os.
2) Подключаем USB Blaster
3) Подаем питание 5В на плату (можно через специальный разъем prg на плате)

Готовых make-целей под openFPGALoader в Makefile нет, шьем руками. Все команды выполняются из каталога `firmware/src/syn`.

4) Прошиваем битстрим под нужную ревизию (имя файла: `karabas_megabuzz.bit` для revA, `karabas_megabuzz_a1.bit`, `karabas_megabuzz_a2.bit`, `karabas_megabuzz_a3.bit` для revA1/A2/A3), пример для revA3:

`openFPGALoader -c usb-blaster --fpga-part xc6slx16ftg256 -f work16/karabas_megabuzz_a3.bit`

5) Прошиваем 32kB образ ПЗУ GS по адресу 0x100000 (актуально для revA1 и новее, опционально для revA):

`openFPGALoader -c usb-blaster --fpga-part xc6slx16ftg256 -f -o 0x100000 ../rtl/sound/gs105b.rom`

6) Прошиваем 256 байт конфига по адресу 0x1F0000 (`cfg1.rom`, или `cfg2.rom` - без DivMMC; актуально для revA2 и новее, опционально для revA и revA1):

`openFPGALoader -c usb-blaster --fpga-part xc6slx16ftg256 -f -o 0x1F0000 cfg1.rom`

После программирования плата запустится.
Покажет индикацию уровня сигнала от максимума до минимума.
Кнопкой RESET также покажет индикацию. Это верный признак, что FPGA-часть платы запустилась.


#### Прошивка с помощью openocd

1) Ставим openocd (в современных linux-дистрибутивах он есть из коробки). Также имеются сборки под windows и mac os.
2) Подключаем USB Blaster
3) Подаем питание 5В на плату (можно через специальный разъем prg на плате)
4) Из каталога `firmware/src/syn` запускаем нужную цель. Каждая цель за один проход шьет битстрим (с адреса 0), ПЗУ GS (с адреса 0x100000) и конфиг (с адреса 0x1F0000):

| Цель | Камень | Ревизия | Конфиг |
| :--- | :--- | :--- | :--- |
| `make flash16` | XC6SLX16 | revA | cfg1 |
| `make flash16_a1` | XC6SLX16 | revA1 | cfg1 |
| `make flash16_a2` | XC6SLX16 | revA2 | cfg1 |
| `make flash16_a2_nommc` | XC6SLX16 | revA2 | cfg2 |
| `make flash16_a3` | XC6SLX16 | revA3 | cfg1 |
| `make flash25` | XC6SLX25 | revA | cfg1 |
| `make flash25_a1` | XC6SLX25 | revA1 | cfg1 |
| `make flash25_a2` | XC6SLX25 | revA2 | cfg1_a2_rv32 (cfg1 с включённой опцией MP3) |
| `make flash25_a2_nommc` | XC6SLX25 | revA2 | cfg2_a2_rv32 (cfg2 с включённой опцией MP3) |
| `make flash25_a3` | XC6SLX25 | revA3 | cfg1 |

Цели берут уже собранный `.bin` из `work16/` или `work25/`. Если его нет, сначала соберите битстрим (`make all16_a3`, `make all25_a2` и т.п.) или используйте готовый из репозитория.

Если влом юзать makefile, можно руками, пример прошивки битстрима для SLX25:

`sudo openocd -f ocd.cfg -c "init; jtagspi_init 0 bscan_spi_xc6slx25.bit; jtagspi_program work25/karabas_megabuzz_a2.bin 0; jtagspi_program ../rtl/sound/gs105b.rom 0x100000; jtagspi_program cfg1.rom 0x1F0000; xc6s_program xc6s.tap; exit"`

После программирования плата запустится.
Покажет индикацию уровня сигнала от максимума до минимума.
Кнопкой RESET также покажет индикацию. Это верный признак, что FPGA-часть платы запустилась.

Для XC6SLX16 команда та же, но с мостом `bscan_spi_xc6slx16.bit` и файлом из `work16/`.

#### Декодер MP3 на neorv32 (XC6SLX25, revA, revA1, revA2 и revA3)

В сборках для XC6SLX25 ревизий revA, revA1, revA2 и revA3 MP3 может декодировать софт-процессор neorv32 внутри FPGA. Управление с хоста то же, что и у VS1053 (порты `#F5`/`#F6`/`#FB`, см. `PORTS.md`). Поддерживается только громкость, бас/треб (`#FC`) принимаются и игнорируются. Поток — MPEG Layer III до 320 кбит/с стерео, режим free format не поддерживается.

Отдельных целей для этого нет: `make all25`-сборки этих ревизий и цели `make flash25`, `make flash25_a1`, `make flash25_a2`, `make flash25_a2_nommc`, `make flash25_a3` уже включают neorv32 и дополнительно шьют его прошивку `syn/mp3dec.bin` с адреса 0x180000. Загрузчик читает её из флешки при старте, поэтому прошивку можно обновлять без пересинтеза:

`openocd -f ocd.cfg -c "init; jtagspi_init 0 bscan_spi_xc6slx25.bit; jtagspi_program mp3dec.bin 0x180000; xc6s_program xc6s.tap; exit"`

Какой декодер работает:

- revA, revA1 и revA2: своего чипа VS1053 нет, декодером всегда работает neorv32.
- revA3: декодер выбирается в конфигураторе, опция `MP3 on RV32`: выключена — набортный чип VS1053, включена — neorv32. Настройка сохраняется во флешке.

На XC6SLX16 ресурсов для neorv32 не хватает, эти сборки работают как раньше.

#### Память DivMMC на revA1

На revA1 нет отдельной SRAM для DivMMC, и теперь её память лежит в верхних 512 КБ той же SRAM, что и у General Sound. Поэтому при включённом DivMMC объём памяти GS равен 1.5 МБ (плееры показывают около 1488 КБ), при выключенном — полные 2 МБ.

### DIP-переключатели

На плате revA и revA1 имеется 5 дип-переключателей.
Если его не запаивать, все девайсы на плате будут работать.

#### Назначение переключателей для revA:

1) SW1 - Soundrive + Covox + Beeper
2) SW2 - SAA1099
3) SW3 - General Sound
4) SW4 - TurbosoundFM + Midi
5) SW5 - OPL3

#### Назначение переключателей для revA1:

1) SW1 - DivMMC
2) SW2 - Soundrive + Covox + Beeper + SAA1099
3) SW3 - General Sound
4) SW4 - TurbosoundFM + Midi
5) SW5 - OPL3

#### Назначение переключателей для revA2 и revA3:

на плате отсутствуют дип-переключатели.
вместо этого в первом байте конфигурационной ПЗУ (cfg1.rom или cfg2.rom) это все переключается битами (1 - включено, 0 - выключено. например байт 0xFF означает, что все оборудование включечно):

- бит 0 - DivMMC
- бит 1 - ZC
- бит 2 - Soundrive + Covox
- бит 3 - Beeper
- бит 4 - SAA1099
- бит 5 - General Sound
- бит 6 - Turbosound + FM + Midi
- бит 7 - OPL3

Важно: Если после старта платы зажать на ней кнопки reset + nmi, то плата провалится в конфигурационную ПЗУ, с помощью которой можно настроить все эти биты конфигурации и применить их (сохранить в байт конфигурации на флеш). 

Из бонусов, кроме звуковых устройств, также можно настраивать тип светодиодного индикатора и менять его направление. Можно вообще отключить, чтоб не мозолил глаза :)

### Тест-поинты на обратной стороне платы

#### revA

- TP1 - выход /OPL3_RST - для доработки rev.A (сброс OPL3 при старте платы - нужно оторвать ногу 8 RST от платы и завести проводком на TP1)
- TP2 - если засоплить на землю, меняет направление индикаторов
- TP3 - если засоплить на землю, не будет показывать столбик VU
- TP4 - если засоплить на землю, не будет показывать точку VU
- TP5-TP8 - пока свободны
- Остальные - связаны с соотв сигналами конфигурации спартана.

#### revA1

- TP1 - TP4 - зарезервировано
- TP5 - TP8 - системные

#### revA2, revA3

- TP1 - TP4 - зарезервировано
- TP5 - TP8 - системные
- I2S - выход звука i2s

### Воспроизведение MP3

MP3 декодирует микросхема VS1053 / VS1063 на ревизии A3 или программный декодер neorv32 в сборках для XC6SLX25 (см. [выше](#декодер-mp3-на-neorv32-xc6slx25-reva-reva1-reva2-и-reva3)). Для плееров они работают одинаково.

#### esxDOS: NMI browser

Для NMI browser от Bob Fossil имеется плагин mp3, который нужно положить в bin/bplugins/ на SD-карте.
Умеет воспроизводить MP3 файлы, в том числе подряд в директории.

Управление:

    - Space - следующий трек
    - Q - выход

#### TSConf: Wild Commander

Для Wild Commander на хостах с TSConf (ZX Evolution, Karabas Mini и другие) есть плагин [MEGABUZZ.WMF](firmware/src/wcplugin/MEGABUZZ.WMF) (исходники в `firmware/src/wcplugin/`). Он показывает теги ID3v2, формат потока, прогрессбар со временем и заполнение FIFO, а когда трек кончается, переходит к следующему файлу панели.

1. Положите `MEGABUZZ.WMF` в папку `WC` загрузочного устройства.
2. Добавьте его в секцию `[PLUGINS]` файла `WC/wc.ini` перед `GSPLAYER.WMF`, который тоже открывает MP3:

   ```ini
   [PLUGINS]
   MEGABUZZ.WMF
   GSPLAYER.WMF -midi_chip=2
   ```

   Если Megabuzz нет или на нём нет MP3-декодера, плагин показывает окно с ответом платы и причиной, а WC затем открывает меню Shift+Enter. GS Player файл при этом не получает: WC отдаёт файл только первому плагину с этим расширением. Пункт плагина в меню F10 показывает ответ платы без файла.
3. Выключите Z-Controller и DivMMC на Megabuzz (в конфигураторе на A2/A3, DIP-переключателями на A1): у TSConf свой Z-Controller на тех же портах, и они будут мешать SD-карте хоста.

Нужны WC 1.09 или новее и битстрим с MP3-декодером (revA3 или любая ревизия на XC6SLX25).

Управление:

| Клавиша | Действие |
|---|---|
| `Space`, `Enter` | следующий трек |
| `P`, `Backspace` | предыдущий трек |
| `←` / `→` | перемотка на 10 с назад / вперёд |
| `S` | пауза |
| `+` / `-`, `↑` / `↓` | громкость, шаг 2 дБ |
| `B` / `T` | бас / треб, 0..7 (только чип VS1053) |
| `Esc` | назад в WC |

[MEGABUZZ_EMU.WMF](firmware/src/wcplugin/MEGABUZZ_EMU.WMF) — сборка, которая не трогает порты Megabuzz и не издаёт звука: поставьте её в `wc.ini` вместо `MEGABUZZ.WMF`, чтобы посмотреть интерфейс на любом хосте с TSConf. Ограничения и сборка — в [README плагина](firmware/src/wcplugin/README.md).


