<p align="center"><img src="images/ramvia.png" width="76" alt="" /></p>
<h1 align="center">Ramvia</h1>
<p align="center">A Git client for Apple Silicon Macs · Git-клиент для macOS</p>

<p align="center">
  <a href="https://github.com/Graev/ramvia-releases/releases">Releases / Выпуски</a> ·
  <a href="https://github.com/Graev/ramvia-releases/issues/new/choose">Feedback / Обратная связь</a> ·
  <a href="https://ramvia.app">ramvia.app</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/dark.png">
  <img src="images/light.png" alt="Ramvia with selected lines, a side-by-side diff and branch history in a sample repository">
</picture>

[English](#english) · [Русский](#русский) · [Light](images/light.png) · [Dark](images/dark.png)

## English

Pick individual lines for a commit, see how a change evolved with Blame and line history, and jump between pinned repositories and worktrees. Edit files, resolve conflicts and review pull or merge requests in the same window. The screenshots show a demo repository.

### Install

1. Use a Mac with Apple Silicon and Git. Run `git --version` in Terminal to check Git. Tested on macOS 26.5.1 with Apple Git 2.50.1. Earlier macOS versions have not been verified.
2. Open [Releases](https://github.com/Graev/ramvia-releases/releases). If there are no releases listed, no public download is available yet. The website is being prepared.
3. Download **Ramvia_…_aarch64.zip** from the release assets. Extract it, move **Ramvia.app** to Applications and open it. GitHub’s automatic source archives contain the files of this distribution repository.
4. Open a local repository you trust. Git uses your local configuration, credentials and hooks. For GitHub or GitLab reviews, set up `gh` or `glab` separately. Language servers are optional.

### Updates and feedback

Check for updates in **Settings → Application → Updates**. Daily checks are optional. Version 0.1.1 checks stable releases only. To try a pre-release, save your work, quit Ramvia and install the new ZIP. The tarball and manifest are for the updater. Compare your ZIP with `SHA256SUMS` using `shasum -a 256 Ramvia_*_aarch64.zip`.

[Report a bug or request a feature](https://github.com/Graev/ramvia-releases/issues/new/choose). Issues are public. Use sample data and remove private code, repository URLs, paths, credentials and personal details. Please do not post security-sensitive reports here.

## Русский

Отмечайте отдельные строки для коммита, изучайте историю изменений через Git Blame и переключайтесь между закреплёнными репозиториями и worktree. В том же окне можно редактировать файлы, разрешать конфликты и просматривать PR и MR. На снимках показан демонстрационный проект.

### Установка

1. Нужны Mac с Apple Silicon и Git. Проверьте Git командой `git --version` в Терминале. Приложение проверено на macOS 26.5.1 с Apple Git 2.50.1. Работа на более ранних версиях macOS пока не проверена.
2. Перейдите в [Выпуски](https://github.com/Graev/ramvia-releases/releases). Пустой список означает, что публичной сборки пока нет. Сайт готовится к запуску.
3. Скачайте **Ramvia_…_aarch64.zip** из вложений выпуска. Распакуйте архив, перенесите **Ramvia.app** в «Программы» и откройте приложение. Автоматические архивы исходников GitHub содержат файлы этого репозитория распространения.
4. Откройте знакомый локальный репозиторий. Git использует ваши настройки, учётные данные и хуки. Для ревью GitHub и GitLab отдельно настройте `gh` или `glab`. Языковые серверы устанавливаются по желанию.

### Обновления и обратная связь

Проверка доступна в разделе **Настройки → Приложение → Обновления**. Ежедневную проверку можно включить отдельно. Версия 0.1.1 ищет только стабильные выпуски. Для установки беты сохраните работу, закройте приложение и установите новый ZIP. Архив tar.gz и манифест предназначены для встроенного обновления. Для сверки ZIP с файлом `SHA256SUMS` выполните `shasum -a 256 Ramvia_*_aarch64.zip`.

[Сообщить об ошибке или предложить улучшение](https://github.com/Graev/ramvia-releases/issues/new/choose). Все обращения публичны. Используйте вымышленные данные. Уберите закрытый код, адреса репозиториев, пути, учётные данные и личные сведения. Не публикуйте здесь подробности проблем безопасности.
