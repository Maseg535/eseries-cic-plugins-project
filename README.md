# E-Series CIC Plugins

Bluetooth music, phone calls, cover art and new map colours for the BMW CIC HIGH of the E series, **inside the stock interface and without a Combox**.

> **Deep alpha. There is nothing to download yet.** Test builds will appear here when they are ready. This repository holds no source code.

[Русская версия ниже](#по-русски)

## The idea

Many E-series cars with CIC left the factory without the Combox, so they have no Bluetooth music and no USB audio with covers. Our software runs on the CIC itself and speaks to it the way a Combox would. The CIC then shows its own menus, lists and buttons, and you use them with the iDrive controller as usual.

A small USB Bluetooth adapter does the radio part.

## What we are building

| Feature | State |
|---|---|
| Bluetooth music (AAC, SBC) as a stock source, with track, time, next and previous | Works in a car |
| Widget in the split screen with cover, title and progress, also for the CIC's own music collection | Works in a car |
| Volume bar on the screen | Works in our test setup |
| Map colours: two looks in the spirit of modern map apps, plus the stock look | Night look seen in a car; day look only in our test setup |
| "Map look" page in the navigation menu | Works in a car, needs one coding change |
| Phone: network, signal, calls | Partly works; call sound still has problems |
| Music from a USB stick with folders, covers, search and random order | Works in our test setup |
| Driving widget instead of the trip computer: large speed, gear and mode, temperatures, range | In development |
| Contacts, messages | Planned |

"Test setup" means a CIC running on a PC. It is useful, but it is not a car.

## What you will need

- An E-series BMW with **CIC HIGH** (the one with a hard disk and navigation). Tested firmware is listed below. Others may not work.
- A USB Bluetooth 5 adapter with a Realtek RTL8761B chip. We work with the TP-Link UB500 Plus and the ASUS USB-BT540.
- For some functions, a coding change on the CIC.

### Tested CIC firmware

| Version | Where |
|---|---|
| K10482A | In a car |
| M11431A (ECE, assembly number 9283417A) | Test setup on a PC only |

CCC, CIC MID (Business), CHAMP and NBT are not supported.

## How we go about it

- The stock interface stays. No foreign launcher over it.
- No soldering and no home-made hardware.
- Map files and the firmware's own programs are not replaced. Colours are changed only in memory.
- Every test build will come with a way back to stock, checksums, and a plain list of what was tested in a car and what was not.

## Please note

This is a hobby project. It is not made, approved or supported by BMW or by any other company named here; all names belong to their owners. Changing the software of a head unit can leave it unusable. You do it at your own risk. Set everything up while parked.

Builds will not contain BMW firmware, map data or activation codes, and we will not help to get them.

---

# По-русски

Музыка по Bluetooth, звонки, обложки и новые цвета карты для BMW CIC HIGH E-серии. **В штатном интерфейсе и без Combox.**

> **Глубокая альфа. Скачивать пока нечего.** Тестовые сборки появятся здесь, когда будут готовы. Исходного кода в этом репозитории нет.

## Идея

Многие машины E-серии с CIC вышли с завода без Combox, поэтому в них нет музыки по Bluetooth и USB-музыки с обложками. Наша программа работает на самом CIC и общается с ним так, как это делал бы Combox. CIC показывает свои обычные меню, списки и кнопки, управление остаётся на iDrive.

За радиочасть отвечает маленький USB-адаптер Bluetooth.

## Что делаем

| Функция | Состояние |
|---|---|
| Музыка по Bluetooth (AAC, SBC) как штатный источник: трек, время, вперёд и назад | Работает в машине |
| Виджет на разделённом экране: обложка, название, ход трека. Также для музыкальной коллекции самого CIC | Работает в машине |
| Полоска громкости на экране | Работает на стенде |
| Цвета карты: два вида в духе современных карт и штатный | Ночной вид проверен в машине, дневной только на стенде |
| Страница «Вид карты» в меню навигации | Работает в машине, нужна одна правка кодировки |
| Телефон: сеть, сигнал, звонки | Работает частично, со звуком звонка ещё есть проблемы |
| Музыка с флешки: папки, обложки, поиск, случайный порядок | Работает на стенде |
| Виджет езды вместо бортового компьютера: крупная скорость, передача и режим, температуры, запас хода | В разработке |
| Контакты, сообщения | В планах |

«Стенд» — это CIC, запущенный на ПК. Он полезен, но машину не заменяет.

## Что понадобится

- BMW E-серии с **CIC HIGH** (с жёстким диском и навигацией). Проверенные прошивки указаны ниже. На других может не заработать.
- USB-адаптер Bluetooth 5 на чипе Realtek RTL8761B. Мы работаем с TP-Link UB500 Plus и ASUS USB-BT540.
- Для части функций — правка кодировки CIC.

### Проверенные прошивки CIC

| Версия | Где |
|---|---|
| K10482A | В машине |
| M11431A (ECE, номер сборки 9283417A) | Только на стенде |

CCC, CIC MID (Business), CHAMP и NBT не поддерживаются.

## Как мы это делаем

- Штатный интерфейс остаётся, чужой оболочки поверх него нет.
- Без пайки и самодельного железа.
- Файлы карт и штатные программы прошивки не заменяются. Цвета меняются только в памяти.
- К каждой тестовой сборке будут откат к штатному состоянию, контрольные суммы и честный список: что проверено в машине, а что нет.

## Важно

Это любительский проект. Он не создан, не одобрен и не поддерживается BMW или другими упомянутыми компаниями; все названия принадлежат их владельцам. Вмешательство в программы головного устройства может вывести его из строя, всё делается на свой риск. Настраивайте только на стоянке.

В сборках не будет прошивок BMW, данных карт и кодов активации, и с их получением мы не помогаем.
