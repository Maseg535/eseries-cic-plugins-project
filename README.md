# E-Series CIC Plugins

Bluetooth music with covers, phone calls, split screen widgets, map styles and Android Auto for the BMW CIC HIGH of the E series, **inside the stock interface and without a Combox**.

> **Version 0.9.8, beta.** It changes files on your head unit. In the worst case the head unit stops working. You do it at your own risk.
>
> **The interface is partly in Russian.** The page "Extras", the widgets and the Android Auto page speak English, Russian, Turkish, German and Spanish. Some messages, among them those of the diagnosis stick, are in Russian only.

**[Page of the project with pictures](https://maseg535.github.io/eseries-cic-plugins-project/)** · **[Страничка с картинками](https://maseg535.github.io/eseries-cic-plugins-project/)**

[Русская версия ниже](#по-русски)

![Board computer in the split screen of the CIC in our test car](img/car.jpg)

## Download

One package = one empty FAT32 stick.

| Package | What it does |
|---|---|
| [1-all](https://github.com/Maseg535/eseries-cic-plugins-project/releases/download/v0.9.8-beta/CIC-Plugins-0.9.8-beta-1-all.zip) | Everything. Android Auto only with your own certificate, see below |
| [2-without-android-auto](https://github.com/Maseg535/eseries-cic-plugins-project/releases/download/v0.9.8-beta/CIC-Plugins-0.9.8-beta-2-without-android-auto.zip) | Bluetooth, widgets, map styles, page "Extras" |
| [3-android-auto-only](https://github.com/Maseg535/eseries-cic-plugins-project/releases/download/v0.9.8-beta/CIC-Plugins-0.9.8-beta-3-android-auto-only.zip) | Adds Android Auto. Needs 1 or 2 in the CIC first |
| [4-diagnosis](https://github.com/Maseg535/eseries-cic-plugins-project/releases/download/v0.9.8-beta/CIC-Plugins-0.9.8-beta-4-diagnosis.zip) | Reads units and faults of the car, installs nothing |
| [5-uninstall](https://github.com/Maseg535/eseries-cic-plugins-project/releases/download/v0.9.8-beta/CIC-Plugins-0.9.8-beta-5-uninstall.zip) | Takes out what you choose in a list |

Most people need 1 or 2, and 5 on a second stick just in case. Checksums: [SHA256SUMS.txt](https://github.com/Maseg535/eseries-cic-plugins-project/releases/download/v0.9.8-beta/SHA256SUMS.txt).

## What you need

- An E-series BMW with **CIC HIGH** (hard disk and navigation). CCC, CIC MID, CHAMP and NBT are not supported.
- Supported firmware: **K10482A** (our test car) and **M11431A** (Europe, only in our test setup on a PC). **Any other firmware is not tested and at your own risk:** the installer says so on the screen and waits 30 seconds. Take the stick out and nothing is changed, leave it in and it goes on. The split screen views and the map styles check the firmware themselves and stay off if they do not know it.
- The car's USB socket connected to the CIC.
- A USB Bluetooth 5 adapter with a Realtek RTL8761B chip. We use the TP-Link UB500 Plus and the ASUS USB-BT540.
- For Android Auto: a cable. Adapter and phone at the same time need a USB hub. [The hub we recommend](https://ty.gl/a1dk966kgervt) (Trendyol, a shop in Turkey): small, 3 ports, no cable, no power supply of its own. Similar ones are sold under many names, for example Alfais 4422. [One on Amazon](https://www.amazon.co.uk/dp/B0CJ2K8SWZ). The USB socket of the CIC gives only about 500 mA for everything in the hub.

  <img src="img/usb-hub.jpg" width="520" alt="Small USB hub with three ports">

- Coding of the CIC: telephone type Combox, Bluetooth audio, USB audio, REMOTE_HMI. The exact names are in the `README_EN.txt` of each package. Save your old coding first.

## Install

Parked, engine running or a charger connected, in the open air. **Read `README_EN.txt` in the package to the end first.**

1. Unpack the zip onto the empty stick, so that `copie_scr.sh` lies directly on the stick.
2. Switch the CIC on **without** the stick and wait until the menu answers and the map is there.
3. Put the stick in only now. Wait for **DONE** on the screen, usually 3 to 5 minutes, 10 at the most. Do not remove it before.
4. Take the stick out, plug the Bluetooth adapter in, restart the CIC.
5. Pair the phone with "BMW CIC".

## Android Auto

A phone talks only to a head unit that has a certificate. You need your own certificate and key as `HU.CRT` and `HU.KEY` on the stick, beside `copie_scr.sh`. **They are not in the package, and we do not help to get them.** Without them package 1 installs all the rest.

The picture covers the parking distance display and a camera shown by the CIC. Try it only while parked.

## Uninstall

1. Unpack package 5 onto an empty stick.
2. Open `UNINSTALL.TXT`. Every line without `#` is taken out. Put `#` in front of what you want to **keep**. If you change nothing, everything goes.
3. Put the stick into the started CIC, wait for **REMOVED**, restart the CIC.

```
ANDROID_AUTO
BLUETOOTH
#WIDGETS          <- stays
MAP_STYLE
```

## What was tested

| What | Where |
|---|---|
| Bluetooth music (AAC), track names, covers, next and previous | In a car |
| Player with cover and board computer in the split screen | In a car |
| Page Extras, volume bar, values of the car | In a car |
| Map styles, written into the file on the disk | In a car |
| Android Auto by cable, started from a stick: picture, knob, music by cable without compression (Samsung S24+) | In a car |
| Diagnosis: reading of units and faults | In a car |
| Music from a USB stick, random order that is remembered | Test setup only |
| Calls: partly, sound has faults | Test setup only |
| Android Auto installed on the disk of the CIC, speed told to the phone | Test programs only, never on a CIC |
| First installation with one stick; uninstall stick with its list | Test programs only, never on a CIC |
| Player and board computer come by themselves, without a change of the screen | Test programs only, never on a CIC |
| Radio station in the player | Test programs only, never on a CIC |
| Installation on a firmware that is not in the list | Test programs only, never on a CIC |
| Clearing of faults | Test programs only, never on a CIC |

"Test setup" means a CIC running on a PC. It is useful, but it is not a car. We have one test car.

## Work with us

We are open to cooperation. We do not publish the source code, but if you would like to join in with code, write to us: open an [issue](../../issues) and say what you would like to do. Reports from other cars help just as much: car and year, adapter, phone, what you did, what you saw. Look through logs before you post them, they can hold names and addresses of your devices.

## Reference

[iDrive generations](https://maseg535.github.io/eseries-cic-plugins-project/idrive-versions/): which BMW head unit has which interface, ID1 to ID9, from the E65 to Panoramic iDrive, with a drawing of each menu.

[Audio pages of the CIC](https://maseg535.github.io/eseries-cic-plugins-project/cic-audio-pages/): tree of the 301 radio and multimedia pages, what each is for and which coding belongs to it, with search.

[Coding of the CIC](https://maseg535.github.io/eseries-cic-plugins-project/cic-coding/): all 590 coding items in plain words, with search, and what a retrofit needs.

[The CIC and the CAN bus](https://maseg535.github.io/eseries-cic-plugins-project/cic-can/): which 120 CAN messages the CIC reads from the car and which 53 it can send.

## Our other public projects

- [S3-based-ethernet-adapter-for-Harman-mmis](https://github.com/Maseg535/S3-based-ethernet-adapter-for-Harman-mmis): USB network adapter for the CIC on an ESP32-S3, with Wi-Fi and a console over Bluetooth LE. Firmware files, experimental
- [E90-and-e8x-DBC-mega-merge-project](https://github.com/Maseg535/E90-and-e8x-DBC-mega-merge-project): DBC file with the CAN messages of E90, E8x and E9x, and a [table to search in](https://maseg535.github.io/E90-and-e8x-DBC-mega-merge-project/can_ids_reference.html)
- [c64x-emu](https://github.com/Maseg535/c64x-emu): simulator of the Texas Instruments C64x signal processor in C, with a model of the DM642
- [pico2w-btstack-spp-notes](https://github.com/Maseg535/pico2w-btstack-spp-notes): practical notes on Bluetooth Classic SPP with the Raspberry Pi Pico 2 W

## Please note

This is a hobby project. It is not made, approved or supported by BMW, Google, Yandex or any other company named here; all names belong to their owners. Free for personal, non-commercial use. The licences of the parts of others are in the folder `LICENCES` of each package.

The packages hold no BMW firmware, no map data, no activation codes and no Android Auto certificate, and we will not help to get them.

Our Android Auto is not a version or a modification of [AAPlugin](https://github.com/josemalm32/bmw-cic-androidauto) by josemalm32. We studied that project, thanks to its author. The two projects are not connected.

---

# По-русски

Музыка по Bluetooth с обложками, звонки, виджеты полиэкрана, стили карты и Android Auto для BMW CIC HIGH E-серии. **В штатном интерфейсе и без Combox.**

> **Версия 0.9.8, бета.** Она меняет файлы на головном устройстве. В худшем случае оно перестанет работать. Всё на свой страх и риск.
>
> **Интерфейс частично русскоязычный.** Страница «Дополнения», виджеты и страница Android Auto есть на русском, английском, турецком, немецком и испанском. Часть сообщений, в том числе надписи диагностики, только на русском.

## Скачать

Одна сборка = одна пустая флешка FAT32.

| Сборка | Что делает |
|---|---|
| [1-all](https://github.com/Maseg535/eseries-cic-plugins-project/releases/download/v0.9.8-beta/CIC-Plugins-0.9.8-beta-1-all.zip) | Всё сразу. Android Auto только со своим сертификатом, об этом ниже |
| [2-without-android-auto](https://github.com/Maseg535/eseries-cic-plugins-project/releases/download/v0.9.8-beta/CIC-Plugins-0.9.8-beta-2-without-android-auto.zip) | Bluetooth, виджеты, стили карты, страница «Дополнения» |
| [3-android-auto-only](https://github.com/Maseg535/eseries-cic-plugins-project/releases/download/v0.9.8-beta/CIC-Plugins-0.9.8-beta-3-android-auto-only.zip) | Добавляет Android Auto. Сначала в CIC должна стоять 1 или 2 |
| [4-diagnosis](https://github.com/Maseg535/eseries-cic-plugins-project/releases/download/v0.9.8-beta/CIC-Plugins-0.9.8-beta-4-diagnosis.zip) | Читает блоки и ошибки машины, ничего не устанавливает |
| [5-uninstall](https://github.com/Maseg535/eseries-cic-plugins-project/releases/download/v0.9.8-beta/CIC-Plugins-0.9.8-beta-5-uninstall.zip) | Удаляет то, что выбрано в списке |

Обычно нужна 1 или 2, и ещё 5 на второй флешке, на всякий случай. Контрольные суммы: [SHA256SUMS.txt](https://github.com/Maseg535/eseries-cic-plugins-project/releases/download/v0.9.8-beta/SHA256SUMS.txt).

## Что понадобится

- BMW E-серии с **CIC HIGH** (жёсткий диск и навигация). CCC, CIC MID, CHAMP и NBT не поддерживаются.
- Поддерживаются прошивки **K10482A** (наша тестовая машина) и **M11431A** (Европа, только на стенде). **Любая другая не проверена, всё на свой страх и риск:** установщик напишет об этом на экране и подождёт 30 секунд. Вынешь флешку, и ничего не изменится, оставишь, и установка пойдёт. Виды полиэкрана и стили карты сами проверяют прошивку и не включаются, если её не знают.
- USB-разъём машины, подключённый к CIC.
- USB-адаптер Bluetooth 5 на чипе Realtek RTL8761B. У нас TP-Link UB500 Plus и ASUS USB-BT540.
- Для Android Auto: кабель. Чтобы адаптер и телефон работали вместе, нужен USB-хаб. [Хаб, который мы рекомендуем](https://ty.gl/a1dk966kgervt) (Trendyol, магазин в Турции): маленький, 3 порта, без кабеля и без своего питания. Похожие продаются под разными именами, например Alfais 4422. [Такой на Amazon](https://www.amazon.co.uk/dp/B0CJ2K8SWZ). USB-разъём CIC даёт только около 500 мА на всё, что вставлено в хаб.

  <img src="img/usb-hub.jpg" width="520" alt="Маленький USB-хаб на три порта">

- Кодировка CIC: тип телефона Combox, звук Bluetooth, звук USB, REMOTE_HMI. Точные названия есть в `README_RU.txt` каждой сборки. Сначала сохрани старую кодировку.

## Установка

Стоя на месте, с работающим мотором или зарядкой, на открытом воздухе. **Сначала прочитай до конца `README_RU.txt` из сборки.**

1. Распаковать архив на пустую флешку так, чтобы `copie_scr.sh` лежал прямо на ней.
2. Включить CIC **без** флешки и дождаться, пока меню отвечает и видна карта.
3. Только теперь вставить флешку. Ждать на экране **ГОТОВО**, обычно 3–5 минут, самое большее 10. До этого не вынимать.
4. Вынуть флешку, вставить адаптер Bluetooth, перезапустить CIC.
5. Подключить телефон к «BMW CIC».

## Android Auto

Телефон работает только с магнитолой, у которой есть сертификат. Нужны свои сертификат и ключ: файлы `HU.CRT` и `HU.KEY` на флешке рядом с `copie_scr.sh`. **В сборке их нет, и с получением мы не помогаем.** Без них сборка 1 поставит всё остальное.

Картинка закрывает парктроник и камеру, если её показывает CIC. Пробуйте только стоя.

## Удаление

1. Распаковать сборку 5 на пустую флешку.
2. Открыть `UNINSTALL.TXT`. Каждая строка без `#` будет удалена. Перед тем, что хочешь **оставить**, поставь `#`. Если ничего не менять, удалится всё.
3. Вставить флешку в загруженный CIC, дождаться **УДАЛЕНО**, перезапустить CIC.

```
ANDROID_AUTO
BLUETOOTH
#WIDGETS          <- останется
MAP_STYLE
```

## Что проверено

| Что | Где |
|---|---|
| Музыка по Bluetooth (AAC), названия, обложки, вперёд и назад | В машине |
| Плеер с обложкой и бортовой компьютер в полиэкране | В машине |
| Страница "Дополнения", полоска громкости, значения машины | В машине |
| Стили карты, запись в файл на диске | В машине |
| Android Auto по кабелю, запуск с флешки: картинка, ручка, музыка по кабелю без сжатия (Samsung S24+) | В машине |
| Диагностика: чтение блоков и ошибок | В машине |
| Музыка с флешки, запоминание случайного порядка | Только на стенде |
| Звонки: частично, со звуком есть проблемы | Только на стенде |
| Android Auto, установленный на диск CIC, передача скорости телефону | Только тестовыми программами, на CIC не запускалось |
| Первая установка одной флешкой; флешка удаления со списком | Только тестовыми программами, на CIC не запускалось |
| Плеер и бортовой компьютер появляются сами, без смены экрана | Только тестовыми программами, на CIC не запускалось |
| Радиостанция в плеере | Только тестовыми программами, на CIC не запускалось |
| Установка на прошивку не из списка | Только тестовыми программами, на CIC не запускалось |
| Стирание ошибок | Только тестовыми программами, на CIC не запускалось |

«Стенд» — это CIC, запущенный на ПК. Он полезен, но машину не заменяет. Тестовая машина у нас одна.

## Сотрудничество

Мы открыты для сотрудничества. Исходный код не публикуем, но если хочешь дружить с нами кодом, пиши: открой [issue](../../issues) и расскажи, чем хочешь заняться. Отчёты с других машин помогают не меньше: машина и год, адаптер, телефон, что делал, что увидел. Прежде чем выкладывать логи, просмотри их: там могут быть имена и адреса твоих устройств.

## Справка

[Поколения iDrive](https://maseg535.github.io/eseries-cic-plugins-project/idrive-versions/): у какого головного устройства BMW какой интерфейс, ID1–ID9, от E65 до Panoramic iDrive, со схемой каждого меню.

[Аудиостраницы CIC](https://maseg535.github.io/eseries-cic-plugins-project/cic-audio-pages/): дерево из 301 страницы радио и мультимедиа, для чего каждая и какая кодировка к ней относится, с поиском.

[Кодирование CIC](https://maseg535.github.io/eseries-cic-plugins-project/cic-coding/): все 590 пунктов простыми словами, с поиском, и что менять при дооснащении.

[CIC и шина CAN](https://maseg535.github.io/eseries-cic-plugins-project/cic-can/): какие 120 сообщений CAN блок CIC читает из машины и какие 53 умеет посылать.

## Другие наши открытые проекты

- [S3-based-ethernet-adapter-for-Harman-mmis](https://github.com/Maseg535/S3-based-ethernet-adapter-for-Harman-mmis): USB-адаптер сети для CIC на ESP32-S3, с Wi-Fi и консолью по Bluetooth LE. Готовые прошивки, эксперимент
- [E90-and-e8x-DBC-mega-merge-project](https://github.com/Maseg535/E90-and-e8x-DBC-mega-merge-project): DBC-файл с сообщениями CAN для E90, E8x и E9x и [таблица с поиском](https://maseg535.github.io/E90-and-e8x-DBC-mega-merge-project/can_ids_reference.html)
- [c64x-emu](https://github.com/Maseg535/c64x-emu): симулятор сигнального процессора Texas Instruments C64x на C, с моделью DM642
- [pico2w-btstack-spp-notes](https://github.com/Maseg535/pico2w-btstack-spp-notes): практические заметки о Bluetooth Classic SPP на Raspberry Pi Pico 2 W

## Важно

Это любительский проект. Он не создан, не одобрен и не поддерживается BMW, Google, Яндексом и другими упомянутыми компаниями; все названия принадлежат их владельцам. Бесплатно для личного некоммерческого использования. Лицензии чужих частей лежат в папке `LICENCES` каждой сборки.

В сборках нет прошивок BMW, данных карт, кодов активации и сертификата Android Auto, и с их получением мы не помогаем.

Наш Android Auto не версия и не переделка [AAPlugin](https://github.com/josemalm32/bmw-cic-androidauto) (josemalm32). Этот проект мы изучали, спасибо автору. Проекты между собой не связаны.
