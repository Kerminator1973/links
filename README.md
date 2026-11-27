# Ссылки на наиболее важные технологии

Исторически сложилось, что описание различных технологий выполнялись в разных репозитариях, что со временем потребовало либо объединения разных репозитарией, либо создание отдельного рубрикатора. По зравому размышлению было принято решение использовать рубрикатор.

## ИИ, машинное обучение

- [Базовый репозитарий](https://github.com/Kerminator1973/MLQuickRef) по машинному обучению
- Общая информация об использовании ИИ для разработки кода: [агенты](https://github.com/Kerminator1973/WebDevelopment/blob/master/agent_llm.md) и [влияние ИИ](https://github.com/Kerminator1973/WebDevelopment/blob/master/ai_impact.md)
- Отличный [промпт](https://github.com/Kerminator1973/AndroidUsbCDC/blob/main/ai-prompt.md) для рефакторинга кода. Оригинал промпта доступен [здесь](https://github.com/Kerminator1973/MLQuickRef/blob/main/ollama.md), см. "Пример структуры промпта"
- Опыт использования ИИ для разработки [кода встраиваемых систем](https://github.com/Kerminator1973/RPIDev/blob/main/ai_tests.md)
- Секретный репозитарий [AccessToLLM](https://gitverse.ru/Kerminator1973/AccessToLLM)

## CMake

- [Базовая инструкция по CMake](https://github.com/Kerminator1973/GTestProject/blob/main/cmake.md)
- [Подготовка рабочего места программиста](https://github.com/Kerminator1973/RPIDev/blob/main/developerworkplace.md)
- [Разработка CMakeLists.txt](https://github.com/Kerminator1973/RPIDev/blob/main/extrasRPi.md)
- [Использование кросс-компиляторов](https://github.com/Kerminator1973/RPIDev/blob/main/linaro.md)
- [Интеграция с Ninja](https://github.com/Kerminator1973/RPIDev/blob/main/ninja_bs.md)
- [CMake и микроконтроллеры](https://github.com/Kerminator1973/RPIDev/blob/main/microcontrollers/pico2040cpp.md)
- [Применение CMake в ProATMEmbedded](https://github.com/Kerminator1973/RPIDev/blob/main/proatmEmb/proAtmBuilding.md)
- [CMake и Google Benchmark](https://github.com/Kerminator1973/GTestProject/blob/main/benchmark.md)
- [CMake и Google Test](https://github.com/Kerminator1973/GTestProject/blob/main/CMake_GoogleTest.md)
- [Локализация приложений с использованием ICU](https://github.com/Kerminator1973/RPIDev/blob/main/cpp/imbue.md)
- Описание скрипта [Fetch](https://github.com/Kerminator1973/RPIDev/blob/main/cpp/cmakeFetch.md)
- Пример использования [Fetch](https://github.com/Kerminator1973/GTestProject/blob/main/CMakeExamples/PortableCCNET/unittest/CMakeLists.txt) для загрузки Google Test скриптом CMake
- Приложение WEB API для ЭСКД ProIDC - репозитарий SVN КБ ДОРС (SberWebAPI)
- Интеграция с ГДАСУЦ - репозитарий SVN КБ ДОРС (BVSDesktop/BPSConverter)

## Boost.asio

- [Конспект официальной документации Asio](https://github.com/Kerminator1973/TlsProxy/blob/master/asio.md)
- [Пример синхронного режима Asio/TCP](https://github.com/Kerminator1973/curlhttps/tree/master/BoostAsioTcpSyncExample)
- [Асинхронный режим Asio/TCP](https://github.com/Kerminator1973/curlhttps/blob/master/boost_asio_tcp_async_example.md)
- Асинхронное использование Asio/TCP для ЭСКД ProIDC - репозитарий SVN КБ ДОРС (SberWebAPI)
- Асинхронное использование boost::beast с ограничением операции по тайм-ауту - репозитарий SVN КБ ДОРС (BVSDesktop, утилита dors2json)
- [Boost.Beast и WebSockets](https://github.com/Kerminator1973/TlsProxy/blob/master/websockets.md)
- Динамическая библиотека в которой используется [Boost.Beast](https://github.com/Kerminator1973/TlsProxy/tree/master/TlsProxyDll)
- Библиотека Portable DSlip, использующая Asio для работы через USB CDC - репозитарий SVN КБ ДОРС (DSlipPortable)
- Упрощённая реализация протокола CCNET, использующая [Asio Serial](https://github.com/Kerminator1973/GTestProject/tree/main/CMakeExamples/PortableCCNET)
- [Что под капотом boost::asio](https://github.com/Kerminator1973/TlsProxy/blob/master/asio_impl_windows.md) в Windows? Как используется Windows API в Asio
- [Реализация web-сервера с использованием Boost.Asio](https://github.com/Kerminator1973/TlsProxy/blob/master/make_shared.md)
- WEB API для ЭСКД ProIDC с использованием Boost.Asio - репозитарий SVN КБ ДОРС (SberWebAPI)

## Сертификаты/OpenSSL

- [Проверка сертификата сервера](https://github.com/Kerminator1973/curlhttps/blob/master/pem.md) посредством curl, boost.beast, Android/Java, C#
- [Настройка web-приложения в IIS](https://github.com/Kerminator1973/WebDevelopment/blob/master/iis.md) с использованием сертификатов. Более подробная [инструкция настройки клиентских сертификатов в IIS](https://github.com/Kerminator1973/curlhttps/blob/master/configureIIS.md)
- [Проверка сертификатов в Node.js](https://github.com/Kerminator1973/WebDevelopment/blob/master/express.md) и [дополнительно](https://github.com/Kerminator1973/WebDevelopment/blob/master/http2.md)
- [Проверка сертификатов в приложениях .NET на C#](https://github.com/Kerminator1973/curlhttps/tree/master/ClientCertificate)
- [Пример скрипта генерации сертификатов](https://github.com/Kerminator1973/curlhttps/tree/master/MakeCertificates)
- [Использование клиентских сертификатов в C# и C++/curl](https://github.com/Kerminator1973/curlhttps/blob/master/clientCert.md)
- [Загрузка сертификатов из хранилища Windows](https://github.com/Kerminator1973/TlsProxy/blob/master/example.md)
- настройка сертификатов в nginx - репозитарий SVN КБ ДОРС (SberWebAPI)

## Avalonia

- [Пример использования DataGrid](https://github.com/Kerminator1973/Avalonia.DataGridExample) - описание на английском языке
- Приложение [подтверждающее возможность использования Avalonia в Linux](https://github.com/Kerminator1973/BvsDesktopLinux)
- Приложение для тестирования узлов АДМ под Debian/Ubuntu - репозитарий SVN КБ ДОРС (ADMCheck)
- Особенности [верстки XAML в Avalonia](https://github.com/Kerminator1973/BVSDesktopSupport/blob/main/avalonia.md)
- Приложение с переключением страниц - [Switch Pages](https://github.com/Kerminator1973/SwitchPages). Навигационная панель с использованием DataTemplates для создания View по активному ViewModel
- Приложение [Count by Request](https://github.com/Kerminator1973/CountByRequest). Встраивание web-сервера внутрь приложения Avalonia

## React

- [Теневой SPCD](https://gitverse.ru/Kerminator1973/ReactSPCD) с Backend и Tailwind
- Использованием [DataTables.net совместно с React](https://github.com/Kerminator1973/ReactDataTables). Также используется модальный диалог
- Большой [обзорный документ по React](https://github.com/Kerminator1973/RUFServerLite/blob/main/docs/react.md), включающий MobX, Axios, CORS и хуки
- Ревизия React-проекта [через два года](https://github.com/Kerminator1973/RUFServerLite/blob/main/docs/react_after_two_years.md) - что стухло и/или изменилось
- [Встраивание React-приложения в MPA](https://github.com/Kerminator1973/RUFServerLite/blob/main/docs/react_embed.md)
- SPA [Электронный журнал](https://github.com/Kerminator1973/RUFServerLite/tree/main/journal) на React встроенный в MPA RUFServerLite
- Инструкция по разработке [React-приложения с Redux](https://github.com/Kerminator1973/WebDevelopment/blob/master/reactappsample.md)
- Учебное приложение [Meal recipe](https://github.com/Kerminator1973/MealsRecipes) (курс) на **React Native** от 2020 года
- [Учебные приложения](https://github.com/Kerminator1973/WebDevelopment/tree/master/react_examples) из разных курсов по React

## ASP.NET Core/Blazor

- ЭСКД ProIDC 3 (Цинна) - репозитарий SVN КБ ДОРС (...\ProIDC3\...). Наиболее важные части: аутентификация/авторизация, SignalR и DataTables.NET
- [Основа Blazor](https://github.com/Kerminator1973/WebDevelopment/blob/master/blazor.md)
- Сервер мониторинга Garmr/ProXIMA - репозитарий SVN КБ ДОРС (.../Garmr/...). Также в проекте активно используется SignalR
- [Minimal API](https://github.com/Kerminator1973/RUFServerLite/blob/main/docs/aspnetcore6.md)
- Использование [MudBlazor и Blazor](https://github.com/Kerminator1973/ReactDataTables). Также используется модальный диалог

## Entity Framework

- [Инструкция по настройке EF](https://github.com/Kerminator1973/WebDevelopment/blob/master/blazorserver.md) в приложении Blazor Server

Использование Entity Framework в проектах КБ ДОРС описывается вот здесь:

- [EF в BVSDesktopSupport](https://github.com/Kerminator1973/BVSDesktopSupport/blob/main/ef.md)
- RUFObjs использует модель Database First - репозитарий SVN КБ ДОРС (...\RUF1\...\RUFObjs)
- Интеграционный сервер "Открытие" - репозитарий SVN КБ ДОРС (...\OpenADM\...\ISO2020\doc\migration.md)
- ЭСКД ProIDC 3 (Цинна) - репозитарий SVN КБ ДОРС (...\ProIDC3\...\server\EntityFramework.md)

Обслуживание Postgres (pg_dump/pg_restore):

- ЭСКД ProIDC 3 (Цинна) - репозитарий SVN КБ ДОРС (...\ProIDC3\...\server\Postgres.md)

## Qt

- [Установка Qt в России в 2024 году](https://github.com/Kerminator1973/RPIDev/blob/main/qt_install2024.md)
- [Настройка кросс-компилятора](https://github.com/Kerminator1973/RPIDev/blob/main/proatmEmb/extrasQt.md) и remote-отладка
- [Разработка мобильных приложений на Qt](https://github.com/Kerminator1973/MobileDevelopment/blob/master/qtinstall.md)
- эксперименты с мобильным приложением на QML (криптовалютная биржа)

## BVSUpdate/AgentRUF/DSlip.dll/BVS

- Подключение приборов BVS по USB, обмен данными [BVSUpdate и AgentRUF](https://github.com/Kerminator1973/BVSDesktopSupport/blob/main/agent_ruf.md)
- Протокол взаимодействия между [BVSUpdate и AgentRUF](https://github.com/Kerminator1973/BVSDesktopSupport/blob/main/protocol.md)
- [Протоколы взаимодействия](https://github.com/Kerminator1973/RPIDev/blob/main/dslip.md) с приборами BVS
- [Эмуляция прибора BVS](https://github.com/Kerminator1973/RPIDev/blob/main/microcontrollers/pico2040emulateBVS.md) на Raspberry Pi Pico
- PortableDSlip - репозитарий SVN КБ ДОРС. См.: .../PortableDSlip/CODE/trunk

## Разработка на C++ для ARM

- [Создание стенда, настройка средств разработки](https://github.com/Kerminator1973/RPIDev)
- Интеграция с InterOS - репозитарий SVN КБ ДОРС (BVSDesktop/Utilities). Проекте D820 с Orange Pi R1/4 LTS
- Настройка [Qemu](https://github.com/Kerminator1973/RPIDev/blob/main/qemu.md)
- Использование [vcpkg](https://github.com/Kerminator1973/GTestProject/blob/main/vcpkg.md) для сборки зависимостей (используемых библиотек)
- [Сборка сложных C++ приложений](https://github.com/Kerminator1973/RPIDev/blob/main/cmake_vcpkg.md) с использованием CMake, vcpkg и кросс-компиляторов

## Unit-тестирование

- [Тесты с Jest](https://github.com/Kerminator1973/WebDevelopment/blob/master/unittesting.md), в том числе, для FrontEnd на Vanilla JavaScript
- [Тесты для C#](https://github.com/Kerminator1973/BVSDesktopSupport/blob/main/unittesting.md), в том числе, для Backend на ASP.NET Core 8. Рассматривается Mocking и использование библиотеки Moq
- ЭСКД ProIDC 3 (Цинна) - репозитарий SVN КБ ДОРС (...\ProIDC3\...\CinnaPages\coverage.md). Запуск тестов для Frontend и Backend. Определение покрытия кода тестами

## Jenkins/DevOps

- [Разработка скриптов](https://github.com/Kerminator1973/RUFServerLite/blob/main/docs/jenkins.md) для сборки приложений (в частности, RUFServerLite) на серверах сборки в КБ ДОРС, под управлением Jenkins
- ЭСКД ProIDC 3 (Цинна) - разработка скриптов сборки и публикации на тестовом сервере описана в репозитарии КБ ДОРС (...\ProIDC3\...\server\Jenkins.md)
- SPCD (портал сервис-партнёров Департамента Сервиса) - продвинутые скрипты сборки архива с NuGet и публикации на сервере с IIS

## Node.js с кластеризацией

- Использование [PM2](https://github.com/Kerminator1973/RUFServerLite/blob/main/docs/nginx.md) в проекте D820 с Orange Pi
- Что под капотом PM2 - как [работает cluster](https://github.com/Kerminator1973/WebDevelopment/blob/master/nodejs-cluster.md) в Node.js

## Docker / Kebernetes / Load balansing

- Базовые команды и развертывание [Taiga](https://github.com/Kerminator1973/WebDevelopment/blob/master/docker.md)
- Развертывание приложения [ASP.NET Core 8 в Docker](https://github.com/Kerminator1973/WebDevelopment/blob/master/docker_example.md)
- [Установка WSL](https://github.com/Kerminator1973/MLQuickRef/tree/main/cats_and_dogs) с Ubuntu
- [Динамическое горизонтальное масштабирование](https://github.com/Kerminator1973/WebDevelopment/blob/master/nodejs-cluster.md)

## Автоматизированная обработка логов RedLabel

- [Поиск шаблонов сообщений](https://gitverse.ru/Kerminator1973/Ideas) с помощью **drain**
- [Автоматизация обработки логов](https://github.com/Kerminator1973/AutomateLogsAnalysis) с помощью больших языковых моделей

### Дополнительно

- [Kotlin-приложение, управляющее внешним устройством через USB CDC](https://github.com/Kerminator1973/AndroidUsbCDC)
- [Эмуляция CCNET/DSlip на Raspberry Pi Pico](https://github.com/Kerminator1973/RPIDev/blob/main/microcontrollers/pico2040emulateBVS.md)
- [Подключение к Pico посредством WinUSB API из браузера Chrome](https://github.com/Kerminator1973/RPIDev/blob/main/microcontrollers/webusb_api_pico.md)
- [Консоль ADB](https://github.com/Kerminator1973/AndroidUsbCDC/blob/main/android.md): запуск нативных приложений, собранных для ARM
