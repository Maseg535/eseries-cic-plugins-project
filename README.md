# E-Series CIC Plugins

Bluetooth music with covers, phone calls, split screen widgets, map styles and Android Auto for the BMW CIC HIGH of the E series, **inside the stock interface and without a Combox**.

> **Beta.** It changes files on your head unit. In the worst case the head unit stops working. You do it at your own risk.
>
> **The interface is partly in Russian.** The page "Extras", the widgets and the Android Auto page speak English, Russian, Turkish, German and Spanish. Some messages, among them those of the diagnosis stick, are in Russian only.

**[Page of the project with pictures](https://maseg535.github.io/eseries-cic-plugins-project/)** · **[Страничка с картинками](https://maseg535.github.io/eseries-cic-plugins-project/)**

[Русская версия ниже](#по-русски)

![Board computer in the split screen of the CIC in our test car](img/car.jpg)

## Download

One package = one empty FAT32 stick.

**[0.9.9 beta](https://github.com/Maseg535/eseries-cic-plugins-project/releases/tag/v0.9.9-beta)**: driven in our test car. Android Auto no longer loses its picture, the voice key of the steering wheel calls the assistant. Take this one if you are not sure.

**[0.9.10 beta](https://github.com/Maseg535/eseries-cic-plugins-project/releases/tag/v0.9.10-beta)**: the newest, **not tested in a car yet**. It is 0.9.9 with one repair: Android Auto no longer draws its picture anew during the drive.

| Package | What it does | Driven in a car | Not tested in a car |
|---|---|---|---|
| `1-all` | Everything. Android Auto only with your own certificate, see below | [0.9.9](https://github.com/Maseg535/eseries-cic-plugins-project/releases/download/v0.9.9-beta/CIC-Plugins-0.9.9-beta-1-all.zip) | [0.9.10](https://github.com/Maseg535/eseries-cic-plugins-project/releases/download/v0.9.10-beta/CIC-Plugins-0.9.10-beta-1-all.zip) |
| `2-without-android-auto` | Bluetooth, widgets, map styles, page "Extras" | [0.9.9](https://github.com/Maseg535/eseries-cic-plugins-project/releases/download/v0.9.9-beta/CIC-Plugins-0.9.9-beta-2-without-android-auto.zip) | [0.9.10](https://github.com/Maseg535/eseries-cic-plugins-project/releases/download/v0.9.10-beta/CIC-Plugins-0.9.10-beta-2-without-android-auto.zip) |
| `3-android-auto-only` | Adds Android Auto. Needs 1 or 2 in the CIC first | [0.9.9](https://github.com/Maseg535/eseries-cic-plugins-project/releases/download/v0.9.9-beta/CIC-Plugins-0.9.9-beta-3-android-auto-only.zip) | [0.9.10](https://github.com/Maseg535/eseries-cic-plugins-project/releases/download/v0.9.10-beta/CIC-Plugins-0.9.10-beta-3-android-auto-only.zip) |
| `4-diagnosis` | Reads units and faults of the car, installs nothing | [0.9.9](https://github.com/Maseg535/eseries-cic-plugins-project/releases/download/v0.9.9-beta/CIC-Plugins-0.9.9-beta-4-diagnosis.zip) | [0.9.10](https://github.com/Maseg535/eseries-cic-plugins-project/releases/download/v0.9.10-beta/CIC-Plugins-0.9.10-beta-4-diagnosis.zip) |
| `5-uninstall` | Takes out what you choose in a list | [0.9.9](https://github.com/Maseg535/eseries-cic-plugins-project/releases/download/v0.9.9-beta/CIC-Plugins-0.9.9-beta-5-uninstall.zip) | [0.9.10](https://github.com/Maseg535/eseries-cic-plugins-project/releases/download/v0.9.10-beta/CIC-Plugins-0.9.10-beta-5-uninstall.zip) |

Most people need 1 or 2, and 5 on a second stick just in case. Checksums are attached to [each version](https://github.com/Maseg535/eseries-cic-plugins-project/releases/).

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

The voice key of the steering wheel calls the assistant, and it hears you through the microphone of the car. Without Android Auto the key calls the assistant of the phone over Bluetooth; its answer can be very quiet, then try the volume keys of the phone while it speaks. If your car has the voice control of BMW, the key starts both.

## Update

Put package 1 or 2 of the new version over the old one, in the same way as the first time.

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

"In a car" was seen with 0.9.9 and earlier. 0.9.10 itself has not been in a car yet.

| What | Where |
|---|---|
| Bluetooth music (AAC), track names, covers, next and previous | In a car |
| Player with cover and board computer in the split screen | In a car |
| Page Extras, volume bar, values of the car | In a car |
| Map styles, written into the file on the disk | In a car |
| Android Auto by cable: picture, knob, music by cable without compression, next and previous (Samsung S24+) | In a car |
| Android Auto installed on the disk of the CIC, speed told to the phone | In a car |
| Voice key and assistant in Android Auto, with the microphone of the car | In a car |
| Voice key without Android Auto: the assistant answers, but very quietly | In a car |
| Diagnosis: reading of units and faults | In a car |
| Music from a USB stick, random order that is remembered | Test setup only |
| Calls: partly, sound has faults | Test setup only |
| Title and cover of the music of Android Auto in our player | Test programs only, never on a CIC |
| First installation with one stick, installer of the public packages; uninstall stick with its list | Test programs only, never on a CIC |
| Player and board computer come by themselves, without a change of the screen | Test programs only, never on a CIC |
| Radio station in the player | Test programs only, never on a CIC |
| Installation on a firmware that is not in the list | Test programs only, never on a CIC |
| Clearing of faults | Test programs only, never on a CIC |
| 0.9.10: Android Auto no longer draws the whole picture anew during a drive | Test programs only, never on a CIC |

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

This is a hobby project. It is not made, approved or supported by BMW, Google, Yandex or any other company named here; all names belong to their owners. Free for personal, non-commercial use; please link to this project instead of uploading the packages elsewhere. Full terms: [LICENSE](LICENSE). The licences of the parts of others are in the folder `LICENCES` of each package.

The packages hold no BMW firmware, no map data, no activation codes and no Android Auto certificate, and we will not help to get them.

**Origin.** Our Android Auto was written separately. It is not a version or a modification of [AAPlugin](https://github.com/josemalm32/bmw-cic-androidauto) by josemalm32, and the packages contain none of its code. We studied that project and learnt facts about the CIC from it, such as key numbers and the order in which the decoder is set up. Thanks to its author. AAPlugin has its own licence, PolyForm Noncommercial. The projects are not connected.

## Other builds and the limits of the CIC

We have not tested our packages together with other builds or plugins for the CIC, and we do not plan to: we do not have the means for it. We cannot say whether our package works beside another one, or the other one beside ours. Two builds can change the same files and spoil each other.

- **Use one build at a time.** Take the other one out first, in the way its author describes. Our uninstall stick removes only our own parts.
- On its own, our package should work on the firmware named above. Any other firmware is not tested.
- If you report a fault, tell us what else is installed.

**The CIC is an old head unit, not a tablet.** It was not made for heavy moving graphics or for programs that work with a lot of data all the time, and not for a processor under full load for hours. That goes for our Android Auto as well. Our programs do not see how hot the hardware gets and cannot slow down because of it.

The CIC runs on QNX, a real-time system: its own programs must answer in time. If a plugin takes too much of the processor, the stock functions become slow, sound and picture can break off, and the CIC can restart by itself.

**What we do about it.** Our pages and the programs started with the CIC count failed starts. After several in a row the part concerned stays off, so that the CIC does not restart again and again. This is no protection against heat, load or every fault.

If the CIC becomes slow, restarts or gets unusually hot, stop using the plugins and take them out. Be sensible and careful: software that is not from the maker can put the head unit out of order, for a time or for good.

---

# По-русски

Музыка по Bluetooth с обложками, звонки, виджеты полиэкрана, стили карты и Android Auto для BMW CIC HIGH E-серии. **В штатном интерфейсе и без Combox.**

> **Бета.** Она меняет файлы на головном устройстве. В худшем случае оно перестанет работать. Всё на свой страх и риск.
>
> **Интерфейс частично русскоязычный.** Страница «Дополнения», виджеты и страница Android Auto есть на русском, английском, турецком, немецком и испанском. Часть сообщений, в том числе надписи диагностики, только на русском.

## Скачать

Одна сборка = одна пустая флешка FAT32.

**[0.9.9 бета](https://github.com/Maseg535/eseries-cic-plugins-project/releases/tag/v0.9.9-beta)**: ездила в нашей тестовой машине. Android Auto больше не теряет картинку, кнопка голоса на руле вызывает ассистента. Если сомневаешься, бери её.

**[0.9.10 бета](https://github.com/Maseg535/eseries-cic-plugins-project/releases/tag/v0.9.10-beta)**: самая новая, **в машине ещё не проверена**. Это 0.9.9 с одним исправлением: Android Auto больше не перерисовывает картинку в поездке.

| Сборка | Что делает | Ездила в машине | В машине не проверена |
|---|---|---|---|
| `1-all` | Всё сразу. Android Auto только со своим сертификатом, об этом ниже | [0.9.9](https://github.com/Maseg535/eseries-cic-plugins-project/releases/download/v0.9.9-beta/CIC-Plugins-0.9.9-beta-1-all.zip) | [0.9.10](https://github.com/Maseg535/eseries-cic-plugins-project/releases/download/v0.9.10-beta/CIC-Plugins-0.9.10-beta-1-all.zip) |
| `2-without-android-auto` | Bluetooth, виджеты, стили карты, страница «Дополнения» | [0.9.9](https://github.com/Maseg535/eseries-cic-plugins-project/releases/download/v0.9.9-beta/CIC-Plugins-0.9.9-beta-2-without-android-auto.zip) | [0.9.10](https://github.com/Maseg535/eseries-cic-plugins-project/releases/download/v0.9.10-beta/CIC-Plugins-0.9.10-beta-2-without-android-auto.zip) |
| `3-android-auto-only` | Добавляет Android Auto. Сначала в CIC должна стоять 1 или 2 | [0.9.9](https://github.com/Maseg535/eseries-cic-plugins-project/releases/download/v0.9.9-beta/CIC-Plugins-0.9.9-beta-3-android-auto-only.zip) | [0.9.10](https://github.com/Maseg535/eseries-cic-plugins-project/releases/download/v0.9.10-beta/CIC-Plugins-0.9.10-beta-3-android-auto-only.zip) |
| `4-diagnosis` | Читает блоки и ошибки машины, ничего не устанавливает | [0.9.9](https://github.com/Maseg535/eseries-cic-plugins-project/releases/download/v0.9.9-beta/CIC-Plugins-0.9.9-beta-4-diagnosis.zip) | [0.9.10](https://github.com/Maseg535/eseries-cic-plugins-project/releases/download/v0.9.10-beta/CIC-Plugins-0.9.10-beta-4-diagnosis.zip) |
| `5-uninstall` | Удаляет то, что выбрано в списке | [0.9.9](https://github.com/Maseg535/eseries-cic-plugins-project/releases/download/v0.9.9-beta/CIC-Plugins-0.9.9-beta-5-uninstall.zip) | [0.9.10](https://github.com/Maseg535/eseries-cic-plugins-project/releases/download/v0.9.10-beta/CIC-Plugins-0.9.10-beta-5-uninstall.zip) |

Обычно нужна 1 или 2, и ещё 5 на второй флешке, на всякий случай. Контрольные суммы лежат у [каждой версии](https://github.com/Maseg535/eseries-cic-plugins-project/releases/).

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

Кнопка голоса на руле вызывает ассистента, он слышит тебя через микрофон машины. Без Android Auto кнопка вызывает ассистента телефона по Bluetooth; ответ может быть очень тихим, тогда попробуй кнопки громкости телефона, пока он говорит. Если в машине есть штатное голосовое управление BMW, кнопка включит оба.

## Обновление

Поставить сборку 1 или 2 новой версии поверх старой, так же, как в первый раз.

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

«В машине» относится к 0.9.9 и более ранним. Сама 0.9.10 в машине ещё не была.

| Что | Где |
|---|---|
| Музыка по Bluetooth (AAC), названия, обложки, вперёд и назад | В машине |
| Плеер с обложкой и бортовой компьютер в полиэкране | В машине |
| Страница "Дополнения", полоска громкости, значения машины | В машине |
| Стили карты, запись в файл на диске | В машине |
| Android Auto по кабелю: картинка, ручка, музыка по кабелю без сжатия, вперёд и назад (Samsung S24+) | В машине |
| Android Auto, установленный на диск CIC, передача скорости телефону | В машине |
| Кнопка голоса и ассистент в Android Auto, с микрофоном машины | В машине |
| Кнопка голоса без Android Auto: ассистент отвечает, но очень тихо | В машине |
| Диагностика: чтение блоков и ошибок | В машине |
| Музыка с флешки, запоминание случайного порядка | Только на стенде |
| Звонки: частично, со звуком есть проблемы | Только на стенде |
| Название и обложка музыки из Android Auto в нашем плеере | Только тестовыми программами, на CIC не запускалось |
| Первая установка одной флешкой, установщик публичных сборок; флешка удаления со списком | Только тестовыми программами, на CIC не запускалось |
| Плеер и бортовой компьютер появляются сами, без смены экрана | Только тестовыми программами, на CIC не запускалось |
| Радиостанция в плеере | Только тестовыми программами, на CIC не запускалось |
| Установка на прошивку не из списка | Только тестовыми программами, на CIC не запускалось |
| Стирание ошибок | Только тестовыми программами, на CIC не запускалось |
| 0.9.10: Android Auto больше не перерисовывает всю картинку в поездке | Только тестовыми программами, на CIC не запускалось |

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

Это любительский проект. Он не создан, не одобрен и не поддерживается BMW, Google, Яндексом и другими упомянутыми компаниями; все названия принадлежат их владельцам. Бесплатно для личного некоммерческого использования; сборки не перевыкладывайте, давайте ссылку на проект. Полные условия: [LICENSE](LICENSE). Лицензии чужих частей лежат в папке `LICENCES` каждой сборки.

В сборках нет прошивок BMW, данных карт, кодов активации и сертификата Android Auto, и с их получением мы не помогаем.

**Происхождение.** Наш Android Auto написан отдельно. Это не версия и не переделка [AAPlugin](https://github.com/josemalm32/bmw-cic-androidauto) (josemalm32), и кода из него в сборках нет. Мы изучали этот проект и взяли из него факты о работе CIC, например номера клавиш и порядок настройки декодера. Спасибо автору. AAPlugin распространяется по своей лицензии, PolyForm Noncommercial, проекты между собой не связаны.

## Другие сборки и возможности CIC

Мы не проверяли наши сборки вместе с другими сборками и плагинами для CIC и не планируем: у нас нет для этого ресурсов. Мы не можем сказать, будет ли наша сборка работать рядом с чужой, а чужая рядом с нашей. Две сборки могут менять одни и те же файлы и испортить друг друга.

- **Ставь только одну сборку.** Другую сначала удали так, как описал её автор. Наша флешка удаления убирает только наши части.
- Сама по себе наша сборка должна работать на прошивках, названных выше. Остальные прошивки не проверены.
- Если сообщаешь о проблеме, напиши, что ещё установлено.

**CIC — старое головное устройство, а не планшет.** Он не рассчитан на тяжёлую динамичную графику, на программы, которые постоянно обрабатывают много данных, и на часы работы с полностью загруженным процессором. К нашему Android Auto это тоже относится. Наши программы не видят, насколько нагрелось устройство, и не могут из-за этого снизить нагрузку.

CIC работает на QNX, это система реального времени: её собственные программы должны отвечать вовремя. Если плагин забирает слишком много процессора, штатные функции тормозят, звук и картинка могут прерываться, а CIC может сам перезагрузиться.

**Что делаем мы.** Наши страницы и программы, которые запускаются вместе с CIC, считают неудачные запуски. После нескольких подряд сбойная часть больше не включается, чтобы CIC не перезагружался снова и снова. От перегрева, высокой нагрузки и любых других сбоев это не защищает.

Если CIC стал тормозить, перезагружаться или необычно сильно греться, перестань пользоваться плагинами и удали их. Будь рассудителен и осторожен: стороннее ПО может вывести головное устройство из строя, на время или навсегда.
