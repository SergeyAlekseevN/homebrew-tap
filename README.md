# Homebrew tap

Для macOS на Apple Silicon выполни `brew install SergeyAlekseevN/tap/transcribe`. Проверка через `transcribe --doctor`, обновление через `brew upgrade transcribe`. Веса загружаются при первом использовании. [Инструкции](https://github.com/SergeyAlekseevN/transcribe).

Ежедневная проверка готовит ветку для нового стабильного релиза. Ссылка для создания PR появится в сводке запуска Check stable releases. Чтобы открывать черновики PR автоматически, можно добавить секрет TAP_UPDATE_TOKEN с правом записывать код и создавать PR только в этом репозитории. Перед слиянием проверьте установку и обновление в CI.
