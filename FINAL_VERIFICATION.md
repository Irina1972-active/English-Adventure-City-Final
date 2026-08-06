# FINAL VERIFICATION REPORT

## Исправлено

### Math Escape Lab
- Задача с яблоками: `3 + ? = 8`.
- Принимаются ответы `five` и `5`.
- Регистр, лишние пробелы и точка в конце не мешают проверке.

### Art Museum Mystery
- Ответ `The boy is reading a book.` теперь принимается.
- Проверка не зависит от регистра, точки в конце и лишних пробелов.
- После ошибки текст остаётся в поле и выделяется для удобного исправления.

### Eco Explorer
- Исправлено задание `The river is clean.`
- Теперь есть две отдельные области:
  1. доступные слова;
  2. собранное предложение.
- Слова добавляются нажатием в выбранном порядке.
- Кнопка Reset возвращает слова назад.
- Проверяется реальный порядок слов в области ответа.

## Автоматическая проверка JavaScript

- math-escape-lab.html: PASS
- art-museum-mystery.html: PASS
- eco-explorer.html: PASS

## Проверенные ответы Junior

### Math
- five
- three
- eight
- four
- fifteen

### Art
- поиск кликабельной улики;
- The boy is reading a book.
- The painting shows a young reader.
- The assistant with the golden thread.

### Eco
- сортировка четырёх предметов;
- The river is clean.
- fox
- water and sunlight
