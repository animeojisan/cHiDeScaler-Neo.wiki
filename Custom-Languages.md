# Adding Custom Languages

[English](Home) | [日本語](ja-Custom-Languages)

cHiDeScaler-Neo is designed so users can add languages that are not bundled with Neo.

No source-code modification or rebuild is required. Place a translated JSON file in Neo's `locales/` folder, restart Neo, and the language is automatically added to the **Language** menu.

---

## Built-in languages

Neo includes the following languages:

| Language | File |
|---|---|
| 日本語 | `ja-JP.json` |
| English | `en-US.json` |
| 简体中文 | `zh-CN.json` |
| 繁體中文（台灣） | `zh-TW.json` |
| 한국어 | `ko-KR.json` |
| Português (Brasil) | `pt-BR.json` |
| Español | `es.json` |
| Français | `fr-FR.json` |
| Deutsch | `de-DE.json` |

> `es.json` intentionally uses the generic Spanish locale tag `es`.  
> Do not simply rename it to `es-ES.json`.

---

## Adding a new language

### 1. Open the `locales` folder

Custom locale files go directly under:

```text
cHiDeScaler-Neo/
└─ locales/
```

---

### 2. Copy `en-US.json`

Use the bundled English catalog as the translation template:

```text
locales/en-US.json
```

Reference files:

- [en-US.json](https://github.com/animeojisan/cHiDeScaler-Neo/blob/main/locales/en-US.json)
- [TRANSLATION_KEYS.md](https://github.com/animeojisan/cHiDeScaler-Neo/blob/main/locales/TRANSLATION_KEYS.md)

---

### 3. Rename the file using a BCP 47 language tag

Example for Italian:

```text
en-US.json
↓
it-IT.json
```

Final layout:

```text
cHiDeScaler-Neo/
└─ locales/
   ├─ en-US.json
   ├─ ja-JP.json
   ├─ ...
   └─ it-IT.json
```

References:

- [Neo LANGUAGE_CODES.md](https://github.com/animeojisan/cHiDeScaler-Neo/blob/main/locales/LANGUAGE_CODES.md)
- [IANA Language Subtag Registry](https://www.iana.org/assignments/language-subtag-registry/language-subtag-registry)

---

## 4. Edit the three metadata fields

Change the first three metadata entries.

Italian example:

```json
{
  "_language_name": "Italiano",
  "_language_code": "IT",
  "_language_tag": "it-IT"
}
```

### `_language_name`

The language name shown in Neo's Language menu.

Using the language's own native name is recommended.

### `_language_code`

A short code shown on Neo's Language button.

A short **2–4 character** code is recommended for GUI layout.

### `_language_tag`

The BCP 47 locale tag.

Normally this should match the JSON filename.

---

## 5. Translate values only

For example:

```json
"capture.start": "▶ Start"
```

can become:

```json
"capture.start": "▶ Avvia"
```

Do **not** rename the key on the left.

---

## Do not change placeholders

Placeholders such as:

```text
{name}
```

must remain unchanged.

For example:

```json
"preset.delete_confirm": "Delete preset '{name}'?"
```

may be translated as:

```json
"preset.delete_confirm": "Eliminare il preset '{name}'?"
```

but `{name}` must remain present.

---

## Partial translations are supported

Missing custom translation keys automatically **fall back to English**.

This means a custom locale can be tested before every string has been translated.

For example:

```json
{
  "_language_name": "Italiano",
  "_language_code": "IT",
  "_language_tag": "it-IT",

  "capture.start": "▶ Avvia",
  "capture.stop": "Ferma"
}
```

will use Italian for those entries and English for missing entries.

A custom locale must contain at least:

```text
capture.start
```

to be accepted as a locale file.

For a translation intended for public use, copying the complete current `en-US.json` and translating as many values as possible is recommended.

---

## 6. Restart Neo

Save the JSON, close Neo, and start it again.

At startup Neo scans:

```text
locales/*.json
```

for custom locale files.

A successfully detected language appears in the **Language** menu, for example:

```text
Italiano [IT]
```

Select it to activate the custom translation.

---

## Troubleshooting

### The language does not appear

Check that:

- the JSON syntax is valid;
- `capture.start` exists;
- the file is directly under `locales/`;
- the file does not use the same filename as a built-in locale.

Built-in filenames reserved by Neo:

```text
ja-JP.json
en-US.json
zh-CN.json
zh-TW.json
ko-KR.json
pt-BR.json
es.json
fr-FR.json
de-DE.json
```

For example, use:

```text
it-IT.json
```

for Italian.

---

## Some status/statistics text may remain English

Some internal status and statistics text intentionally uses Neo's bundled catalog for diagnostic consistency.

For ordinary GUI strings, missing entries in a custom locale fall back to English.

---

## Updating a translation

Neo updates may add new GUI translation keys.

After updating Neo, compare your locale with the latest:

- [en-US.json](https://github.com/animeojisan/cHiDeScaler-Neo/blob/main/locales/en-US.json)
- [TRANSLATION_KEYS.md](https://github.com/animeojisan/cHiDeScaler-Neo/blob/main/locales/TRANSLATION_KEYS.md)

and translate any newly added keys.

Older custom locale files remain usable because missing keys fall back to English.

---

## Sharing a translation

A custom translation can be distributed as a single:

```text
<BCP 47 tag>.json
```

file.

Users only need to copy it to:

```text
cHiDeScaler-Neo/locales/
```

and restart Neo.

No modified executable or custom build is required.
