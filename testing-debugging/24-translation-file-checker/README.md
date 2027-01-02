# 24. Translation File Checker

Build a command that compares translated message files with the English one. It finds broken translations before users see an empty button or a missing name.

**Time:** about 7–10 hours

Before you start, you should know file reading, text scanning, maps and sets.

## What to build

- Read `key = text` lines. Split at the first `=` and trim outer spaces. Skip empty lines and lines starting with `#`. A repeated key is `duplicate`; keep its first text.
- A placeholder is lowercase letters in braces, such as `{name}`. `{{` and `}}` mean real braces. Any other brace is `bad_braces`.
- Keys ending `.one`, `.few`, `.many`, `.other` are plural forms (wording that depends on a number). This tool uses `one`, `other` for English and French (leaving out French `many`, used for millions); Polish has `one`, `few`, `many`, `other`.
- Each language needs every ordinary English key and its own plural forms: else `missing`. Any further key is `extra`.
- Empty text is `blank`; check nothing else. `bad_braces` also ends the checks for that key.
- Otherwise check all three: `placeholder` (names or their counts differ from English; order is free), `untranslated` (same as English, except `brand`), and `too_long` (`btn.save` over 10 characters, `btn.cancel` over 8).
- Compare plural forms with English `.other`. A `.one` form may leave out `{count}`.
- Print `language key code`, sorted by language, key, code. Exit with 1 if anything is found, else 0.

## Sample files

`en`:

```text
title = My Library
greeting = Hello, {name}!
btn.save = Save
btn.cancel = Cancel
brand = Shelfy
code.help = Type {{id}} to search
range = {from} to {to}
intro = {name}, this is {name}'s shelf
files.one = {count} file
files.other = {count} files
status = Ready
```

`fr`:

```text
title = Ma bibliothèque
greeting = Bonjour, {nom} !
btn.save = Enregistrer
btn.cancel = Annuler
brand = Shelfy
code.help = Tapez {{id}} pour chercher
range = de {to} à {from}
intro = Voici l'étagère de {name}
files.one = Un fichier
files.other = {count} fichiers
status = Ready
status = Prêt
old.key = Ancien
```

`pl`:

```text
title = Moja biblioteka
greeting = Cześć, {name}!
btn.save = Zapisz
btn.cancel = Anuluj
brand = Shelfy
code.help = Wpisz {id}, aby szukać
range = od {from} do {to
intro = {name}, to półka {name}
files.one = {count} plik
files.few = {count} pliki
files.many =
status = Gotowe
```

## Build and check

1. Parse the files. `en` has 11 keys. The only duplicate is `fr status`.
2. Add key and blank checks. Output: `fr old.key extra`, `fr status duplicate`, `pl files.many blank`, `pl files.other missing`.
3. Add the rest. `fr` also has `btn.save too_long`, `greeting placeholder`, `intro placeholder`, `status untranslated`. `pl` also has `code.help placeholder` and `range bad_braces`. Total: 10 lines, 6 French and 4 Polish.
4. Correct copies of the files until nothing is printed and the exit code is 0. Write one test per code, each with its own tiny files.

## Hints

- Read braces from left to right, one step at a time.
- A set of names loses how often each one appears.

## Extra challenge

Create a pseudo-language: add marks around every English text and lengthen it by a third, keeping placeholders intact.

## Check your findings

| Shortcut | Wrong result |
| :--- | ---: |
| Let the last duplicate win | `status untranslated` is lost |
| Compare name sets only | `fr intro` passes |
| Ignore `{{` | `code.help` is misread |
| Require English plural forms everywhere | `pl files.few` is extra |
