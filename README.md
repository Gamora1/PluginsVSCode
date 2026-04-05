# ПЛАГИНЫ для VSCode в формате .vsix (для РЕД ОС)

СПИСОК (архив):

Для сервера и настолки API&WPF (C#):
  1. C# (ms-dotnettools.csharp-2.133.5@linux-x64) - базовое расширение от Microsoft для поддержки C#: подсветка, IntelliSense, отладка, работа с проектами .csproj/.sln;
  2. C# Dev Kit (ms-dotnettools.csdevkit-3.10.14@linux-x64) - добавляет обозреватель решений, встроенное тестирование, управление NuGet и рефакторинг как в Visual Studio;
  3. C# Extensions (kreativ-software.csharpextensions-1.7.3) - набор из 170+ сниппетов, генерация конструкторов, быстрая реализация интерфейсов и создание файлов классов;
  4. .NET Install Tool (ms-dotnettools.vscode-dotnet-runtime-3.0.0) - автоматически проверяет и устанавливает нужную версию .NET SDK/runtime при открытии проекта;
  5. .NET Extension Pack (ms-dotnettools.vscode-dotnet-pack-1.0.13) - пакет расширений Microsoft (C#, C# Dev Kit, .NET Install Tool) для быстрой установки всей среды .NET;
  6. NuGet Package Manager (jmrog.vscode-nuget-package-manager-1.1.6) - позволяет искать, добавлять, обновлять и удалять NuGet-пакеты через графический интерфейс;
  7. Avalonia for VSCode (AvaloniaTeam.vscode-avalonia-1.0.5) - поддержка фреймворка Avalonia: подсветка XAML, автодополнение, навигация по стилям и предпросмотр;
  8. Avalonia Templates (установка через терминал dotnet new install Avalonia.Templates) - шаблоны проектов Avalonia (dotnet new avalonia.app, avalonia.mvvm и др.) для быстрого старта;
  9. Xml Complete (rogalmic.vscode-xml-complete-0.3.0) -  улучшенная работа с XML: автозакрытие тегов, дополнение атрибутов, валидация по XSD и форматирование.
      
Для тестирования Selenium (Python):
  1. Python (ms-python.python-2026.5.2026032701@linux-x64) - база для всей работы с Python-кодом;
  2. Python Debugger (ms-python.debugpy-2026.3.2026032701) - отладка тестов, пошаговое выполнение и проверка состояния элементов;
  ! Можно дополнительно установить:
  1. Python Test Explorer (LittleFoxTeam.vscode-python-test-adapter-0.8.2) — запуск и отладка тестов через удобный интерфейс, интеграция с unittest/pytest;
  2. Python Path (mgesbert.python-path-0.0.14) — автодополнение путей к файлам (например, при указании путей к драйверам или тестовым данным);
  
Для веб-разработки Vue (JS):
  1. Vue.js (Vue.volar-3.2.6) - это официальное языковое расширение для Vue 3 (и частично Vue 2), обеспечивающее автодополнение, проверку типов, навигацию по компонентам и отладку шаблонов внутри .vue файлов.
  ЛИБО (НА ВЫБОР)
  1. Vue.js Extension Pack (mubaidr.vuejs-extension-pack-3.0.0) — ээто сборник расширений для VS Code, предназначенный для быстрого старта разработки на Vue.js. Он избавляет от необходимости искать и устанавливать инструменты по отдельности (включает Volar, Vite, Vitest, ESLint, Prettier, Tailwind CSS IntelliSense и др.).
  
УСТАНОВКА:
1. Открыть VSCode -> Расширения -> ... -> Установить Vsix -> Выбрать файл и дождаться установки.

! Если необходимого плагина нет в архиве, то все плагины можно найти по адресу: https://marketplace.visualstudio.com/vscode, а установить: https://vsix.2i.gs/
