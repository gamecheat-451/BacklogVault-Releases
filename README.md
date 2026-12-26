<div align="center">

<img src="assets/nebula.png" width="92" alt="Логотип BacklogVault">

# BacklogVault

**Твоя игровая история — в одной коллекции.**

Личная библиотека видеоигр для Windows и Android.

[**v1.5.0-beta.1**](https://github.com/gamecheat-451/BacklogVault-Releases/releases/tag/v1.5.0-beta.1) · Публичная бета · 26 декабря 2026

[Скачать](#скачать) · [Возможности](#возможности) · [Темы](#три-темы--одна-библиотека) · [История версий](https://github.com/gamecheat-451/BacklogVault-Releases/releases)

<img src="assets/banner.jpg" width="100%" alt="NEBULA — сумеречный пейзаж с аркой-хранилищем BacklogVault">

</div>

## Скачать

**Актуальная версия — 1.5.0-beta.1.** Windows и Android выходят одновременно.

| Платформа | Скачать | Размер |
| :--- | :--- | ---: |
| **Windows x64** · рекомендуемый вариант | [**Установщик EXE**](https://github.com/gamecheat-451/BacklogVault-Releases/releases/download/v1.5.0-beta.1/BacklogVault-Setup-v1.5.0-beta.1.exe) | 71,3 МБ |
| Windows x64 · portable | [ZIP-архив](https://github.com/gamecheat-451/BacklogVault-Releases/releases/download/v1.5.0-beta.1/BacklogVault-Windows-v1.5.0-beta.1.zip) | 72,5 МБ |
| **Android** · Android 8.0 и новее | [**APK**](https://github.com/gamecheat-451/BacklogVault-Releases/releases/download/v1.5.0-beta.1/BacklogVault-Android-v1.5.0-beta.1.apk) | 4,0 МБ |

[Что нового в версии 1.5.0-beta.1](https://github.com/gamecheat-451/BacklogVault-Releases/releases/tag/v1.5.0-beta.1) · [Контрольные суммы SHA-256](https://github.com/gamecheat-451/BacklogVault-Releases/releases/download/v1.5.0-beta.1/SHA256SUMS-v1.5.0-beta.1.txt) · [Все релизы](https://github.com/gamecheat-451/BacklogVault-Releases/releases)

## Возможности

Независимо от того, где находится игра, BacklogVault помогает собрать её в личную библиотеку, не потерять прогресс и решить, во что играть дальше.

| | |
| :--- | :--- |
| **Игровая коллекция**<br>Игры с разных платформ, карточки, списки, поиск, сортировка, фильтры и массовое изменение статуса. | **История прохождения**<br>Оценки, заметки и статусы — возвращайтесь к отложенным играм и храните историю завершённых. |
| **Steam и сторонние игры**<br>Импорт библиотеки Steam, доступное игровое время и достижения. В Windows — привязка EXE и учёт времени сторонних игр. | **Синхронизация**<br>Одна библиотека на компьютере и телефоне через Google Drive. Можно пользоваться приложением без аккаунта и хранить данные локально. |
| **Во что поиграть?**<br>Подбор случайной игры из коллекции с учётом статусов и фильтров. | **Обложки и сведения**<br>Поиск доступных метаданных и обложек в каталогах, добавление и редактирование игр вручную. |

> Для импорта данных Steam может потребоваться личный ключ Steam Web API. Доступность статистики зависит от настроек приватности профиля и работы внешних сервисов.

### Твой игровой путь

| Играю | Беклог | Прошёл | Отложено | Брошено |
| :---: | :---: | :---: | :---: | :---: |
| Сейчас | В планах | Завершено | На потом | Не продолжу |

## Три темы — одна библиотека

<table>
  <tr>
    <td align="center" width="33%">
      <img src="assets/nebula.png" alt="NEBULA" width="76"><br>
      <b>NEBULA</b><br>
      Фиолетово-бирюзовая<br>Тема по умолчанию
    </td>
    <td align="center" width="33%">
      <img src="assets/signal.png" alt="SIGNAL" width="76"><br>
      <b>SIGNAL</b><br>
      Графит и лайм<br>Компактный интерфейс
    </td>
    <td align="center" width="33%">
      <img src="assets/cinema.png" alt="CINEMA" width="76"><br>
      <b>CINEMA</b><br>
      Тёплая янтарная палитра<br>Кинематографичный стиль
    </td>
  </tr>
</table>

Меняйте оформление в настройках — выбранная тема сохраняется на каждом устройстве.

## Что нового в 1.5

- Новый визуальный стиль, логотип, навигация, карточки и три переключаемые темы.
- Нативное приложение Windows с улучшенным отображением элементов интерфейса.
- Установщик для Windows x64, а также переносная версия.
- Улучшенные фильтры и резервная загрузка обложек.
- В Windows сохранены настройки автозапуска, системного трея и учёт времени запущенных игр.

## Установка и обновление

<details open>
<summary><b>Windows x64</b></summary>

1. Перед обновлением полностью закройте BacklogVault, включая значок в трее.
2. Скачайте [установщик EXE](https://github.com/gamecheat-451/BacklogVault-Releases/releases/download/v1.5.0-beta.1/BacklogVault-Setup-v1.5.0-beta.1.exe) и запустите его. Права администратора и отдельная установка .NET не требуются.
3. Или распакуйте весь [portable ZIP](https://github.com/gamecheat-451/BacklogVault-Releases/releases/download/v1.5.0-beta.1/BacklogVault-Windows-v1.5.0-beta.1.zip) в отдельную папку и запустите `BacklogVault.exe`.

Приложение устанавливается в `%LOCALAPPDATA%\Programs\BacklogVault`, а локальные данные и настройки нативной версии находятся в `%LOCALAPPDATA%\BacklogVault.Native`. Не удаляйте папку данных при обновлении.

Обновление нативной Windows-версии пока выполняется вручную. Установщик ещё не подписан Authenticode, поэтому Windows может показать предупреждение. Файлы скачивайте только из этого репозитория.

</details>

<details open>
<summary><b>Android</b></summary>

1. Скачайте [APK](https://github.com/gamecheat-451/BacklogVault-Releases/releases/download/v1.5.0-beta.1/BacklogVault-Android-v1.5.0-beta.1.apk).
2. Откройте скачанный файл на устройстве и установите приложение поверх предыдущей версии, не удаляя её.

APK подписан тем же ключом, что и предыдущие беты. Минимальная версия системы — Android 8.0.

</details>

Перед обновлением рекомендуется сохранить резервную копию коллекции или выполнить синхронизацию Google Drive. При переходе со старых версий Windows используйте тот же Google-аккаунт для восстановления облачной библиотеки.

> **Статус разработки:** публичная бета. Возможны ошибки; работа на реальных устройствах требует дополнительного тестирования. Это не финальный релиз 1.0.

## Обратная связь

Нашли ошибку или хотите предложить функцию? [Создайте обращение в Issues](https://github.com/gamecheat-451/BacklogVault-Releases/issues). Укажите версию, платформу, описание проблемы и, если возможно, шаги для её повторения.

---

<div align="center">

**BacklogVault** · Ваша коллекция. Ваши правила.

Репозиторий готовых сборок, истории обновлений и обратной связи.

</div>
