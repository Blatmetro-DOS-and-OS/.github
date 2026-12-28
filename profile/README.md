# Blatmetro

**Blatmetro — независимая экосистема программных проектов и операционных систем.**

Мы экспериментируем с архитектурой операционных систем, системным программированием и созданием собственного программного обеспечения.

## 🚀 Проекты

### Браузеры

| Проект | Описание | Доступность | Версия | Статус |
|---|---|---|---|---|
| [Blatmetro Browser Chromium](https://github.com/Blatmetro-DOS-and-OS/Blatmetro-Browser-Chromium) | Браузер на базе Chromium | 🌐 Открытый | [0.4.8](https://github.com/Blatmetro-DOS-and-OS/Blatmetro-Browser-Chromium/releases/tag/0.4.8) | ✅ Обновлён |
| [Blatmetro Browser Gecko](https://github.com/Blatmetro-DOS-and-OS/Blatmetro-Browser-Gecko) | Браузер на движке Gecko с собственным интерфейсом Blatmetro | 🌐 Открытый | [0.2.2 Alpha](https://github.com/Blatmetro-DOS-and-OS/Blatmetro-Browser-Gecko/tree/v0.2.2-alpha) | 🚧 В активной разработке |
| [Blatmetro Browser](https://github.com/Blatmetro-DOS-and-OS/Blatmetro-Browser) | Браузер на собственном движке BlatNET Engine | 🔒 Закрытый | Не определена | Пока не планируется |
| [BlatNET Engine](https://github.com/Blatmetro-DOS-and-OS/BlatNET_Engine) | Собственный браузерный движок на Rust | 🔒 Закрытый | Не определена | Пока не планируется |

### Другие проекты

| Проект | Описание | Доступность | Версия | Статус |
|---|---|---|---|---|
| [Blatmetro DOS](https://github.com/Blatmetro-DOS-and-OS/Blatmetro-DOS) | DOS-подобная операционная система на Rust | 🔒 Закрытый | Не определена | Пока не планируется |
| [BlatmetroOS](https://github.com/Blatmetro-DOS-and-OS/BlatmetroOS) | Экспериментальная собственная ОС | 🔒 Закрытый | Не определена | Пока не планируется |
| [BlatFS](https://github.com/Blatmetro-DOS-and-OS/BlatFS) | Разработка собственной файловой системы | 🔒 Закрытый | Не определена | Пока не планируется |
| [МИ Linux](https://github.com/Blatmetro-DOS-and-OS/MI_Linux) | Linux-проект | 🔒 Закрытый | Не определена | Пока не планируется |
| [Blatmetro Linux](https://github.com/Blatmetro-DOS-and-OS/Blatmetro_Linux) | Сборка Linux | 🔒 Закрытый | Не определена | Пока не планируется |
| [Blatmetro Linux DEB](https://github.com/Blatmetro-DOS-and-OS/Blatmetro_Linux_DEB) | DEB-сборка | 🔒 Закрытый | Не определена | Пока не планируется |
| [Blatmetro Linux RPM](https://github.com/Blatmetro-DOS-and-OS/Blatmetro_Linux_RPM) | RPM-сборка | 🔒 Закрытый | Не определена | Пока не планируется |
| [Blatmetro Linux AUR](https://github.com/Blatmetro-DOS-and-OS/Blatmetro_Linux_AUR) | Рецепты сборки пакетов для AUR | 🔒 Закрытый | Не определена | Пока не планируется |
| [Blatmetro NextBot Framework](https://github.com/Blatmetro-DOS-and-OS/Nextbot_gmod) | Модульный фреймворк на GLua для создания NextBot в Garry's Mod | 🌐 Открытый | 1.0 | ✅ Вышел |

> Доступность указана по текущим настройкам видимости репозиториев GitHub. Закрытые репозитории доступны только пользователям с разрешением.

## 🌐 Архитектура Blatmetro Browser на BlatNET Engine

| Компонент | Репозиторий | Назначение |
|---|---|---|
| Браузер | [Blatmetro Browser](https://github.com/Blatmetro-DOS-and-OS/Blatmetro-Browser) | Интерфейс, управление вкладками и навигация |
| Движок | [BlatNET Engine](https://github.com/Blatmetro-DOS-and-OS/BlatNET_Engine) | Разбор HTML и CSS, расчёт расположения элементов и отрисовка страниц |

## 🧱 Архитектура Blatmetro DOS

Blatmetro DOS разделён на отдельные компоненты, каждый из которых разрабатывается в собственном репозитории:

| Компонент | Репозиторий | Назначение |
|---|---|---|
| Операционная система | [Blatmetro-DOS](https://github.com/Blatmetro-DOS-and-OS/Blatmetro-DOS) | Основной проект DOS |
| Загрузчик | [BlatLoaderDOS](https://github.com/Blatmetro-DOS-and-OS/BlatLoaderDOS) | Загрузка и начальный запуск Blatmetro DOS |
| Ядро | [BlatKernelDOS](https://github.com/Blatmetro-DOS-and-OS/BlatKernelDOS) | Ядро операционной системы Blatmetro DOS |
| Файловая система | [BlatFS](https://github.com/Blatmetro-DOS-and-OS/BlatFS) | Собственная файловая система |

## 🖥️ Архитектура BlatmetroOS

BlatmetroOS — отдельный проект полноценной операционной системы. Его компоненты находятся в самостоятельных репозиториях:

| Компонент | Репозиторий | Назначение |
|---|---|---|
| Операционная система | [BlatmetroOS](https://github.com/Blatmetro-DOS-and-OS/BlatmetroOS) | Основной проект ОС |
| Загрузчик | [BlatLoader](https://github.com/Blatmetro-DOS-and-OS/BlatLoader) | Загрузчик BlatmetroOS |
| Ядро | [BlatKernel](https://github.com/Blatmetro-DOS-and-OS/-BlatKernel) | Ядро BlatmetroOS |
| Файловая система | [BlatFS](https://github.com/Blatmetro-DOS-and-OS/BlatFS) | Собственная файловая система BlatmetroOS |

## 🤖 Искусственный интеллект в разработке

Все проекты экосистемы Blatmetro создаются при участии ИИ-помощников **ChatGPT** и **OpenAI Codex**. Они используются для помощи с проектированием, программированием, анализом кода и решением технических задач.

## 🧩 Направления разработки

- Операционные системы и загрузчики
- Ядра операционных систем
- Файловые системы
- Браузерные технологии
- Игровые технологии и модификации Garry's Mod
- Linux-сборки и программные инструменты

## 🛠️ Технологии

Rust · Assembly · C · C++ · C# · GLua · Linux · Go · JavaScript · XHTML · CSS · SVG · Python · Gecko · XPCOM

## 🤝 Участие

Изучайте открытые репозитории, сообщайте об ошибках через **Issues** и следите за обновлениями проектов.

---

*Blatmetro — независимая разработка и постоянные эксперименты.*
