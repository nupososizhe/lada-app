# LADA Garage Android

Мобильное Android-приложение на базе WebView для веб-приложения **LADA Garage**. Проект открывается в Android Studio и запускает локальный HTML-интерфейс без отдельного сервера.

Приложение помогает владельцу LADA вести базовый учет автомобиля: считать остаточный ресурс узлов, фиксировать заметки по обслуживанию, смотреть рекомендации по ТО и общаться в локальном чате.

## Скриншоты

![Главный экран приложения](docs/images/app-preview-main.png)

![Экран с калькулятором и карточками](docs/images/app-preview-configurator.png)

![Мобильный интерфейс приложения](docs/images/app-preview-mobile.png)

## Возможности

- Калькулятор остаточного ресурса автомобиля по модели, узлу, пробегу и условиям эксплуатации.
- Галерея моделей LADA с изображениями автомобилей.
- Расчет расхода топлива.
- Рекомендации по техническому обслуживанию.
- Личные заметки по ремонту и обслуживанию.
- Локальные аккаунты пользователей.
- Общий чат внутри приложения.
- Переключение светлой и темной темы.
- Экспорт отчета по автомобилю.
- Работа как Android-приложение через локальный WebView.

## Технологии

- Java
- Android SDK
- Android WebView
- HTML, CSS, JavaScript
- Gradle

## Структура проекта

```text
.
+-- app/
|   +-- src/main/
|       +-- java/com/lada/webapp/MainActivity.java
|       +-- assets/web/
|       |   +-- index.html
|       |   +-- granta.png
|       |   +-- kalina.png
|       |   +-- niva.png
|       |   +-- vesta.png
|       +-- AndroidManifest.xml
+-- docs/images/
|   +-- app-preview-main.png
|   +-- app-preview-configurator.png
|   +-- app-preview-mobile.png
+-- build.gradle
+-- settings.gradle
+-- README.md
```

## Как открыть в Android Studio

1. Скачайте или клонируйте репозиторий.
2. Откройте папку проекта в Android Studio.
3. Дождитесь завершения Gradle Sync.
4. Выберите конфигурацию `app`.
5. Запустите проект на эмуляторе или подключенном Android-устройстве.

## Сборка APK

Debug APK можно собрать командой:

```bash
./gradlew assembleDebug
```

На Windows:

```bat
gradlew.bat assembleDebug
```

После сборки APK появится здесь:

```text
app/build/outputs/apk/debug/app-debug.apk
```

## Где лежит веб-приложение

Основной интерфейс находится в папке:

```text
app/src/main/assets/web
```

Android-приложение загружает файл:

```text
file:///android_asset/web/index.html
```

Это значит, что HTML, CSS, JavaScript и изображения работают локально внутри APK.

## Требования

- Android Studio
- Android SDK 35 или новее
- JDK 17 или JBR из Android Studio
- Android 6.0 или новее на устройстве

## Автор

Проект создан как Android-версия веб-приложения **LADA Garage**.
