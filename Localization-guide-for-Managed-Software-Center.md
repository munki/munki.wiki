This guide helps contributors verify and complete translations ("localizations") for Managed Software Center.

## Overview

Managed Software Center is localized into multiple languages. Each language has its own `.lproj` directory containing several files:
- `InfoPlist.strings`: Used primarily to translate the displayed name of the Managed Software Center application.
- `MainMenu.xib`: Used primarily to translate menu and menu item text.
- `Localizable.strings`: This file contains translated text for all text displayed to the user from code. This is where most of the localization work occurs.

### Currently supported languages

- Danish (da)
- German (de)
- English (en) - base language
- Spanish (es)
- Finnish (fi)
- French (fr)
- Italian (it)
- Japanese (ja)
- Norwegian Bokmål (nb)
- Dutch (nl)
- Russian (ru)
- Swedish (sv)

Regional variants:
- English (Australian) - en_AU
- English (Canadian) - en_CA
- English (British) - en_GB

These English variants generally exist to cause the name of the application to be displayed as "Managed Software Centre".

### Other languages

If you'd like to add a localization for a language not listed here, please start by [opening an issue on GitHub](https://github.com/munki/munki/issues).

## File structure

Localization files are organized as follows:

```
Managed Software Center/
├── en.lproj/
│   └── Localizable.strings  (English - base language)
├── da.lproj/
│   └── Localizable.strings  (Danish)
├── de.lproj/
│   └── Localizable.strings  (German)
└── [other language].lproj/
    └── Localizable.strings
```

## Localizable.strings format

Each string entry has three components:

```
/* Comment describing context */
"Source English text" = "Translated text";
```

Example:
```
/* Cancel button title/short action text */
"Cancel" = "Cancelar";
```

The comment provides context about where and how the string is used, which is crucial for accurate translation.

## Translation tags

Strings that need attention are marked with special tags in comments:

### `TODO: TRANSLATE:`
The string is **not translated** and uses English text. These require translation.

Example:
```
/* TODO: TRANSLATE: Sidebar Size label */
"Size:" = "Size:";
```

**Action needed**: Translate the right-hand side to the target language.

### `TODO: VERIFY:`
A translation exists but should be **reviewed for accuracy**. This may indicate:
- Recent changes to the source English text
- Uncertainty about the translation quality
- Context that may affect the translation

Example:
```
/* TODO: VERIFY: Force Quit confirmation message */
"Are you sure you want to force quit \"%@\"? Any unsaved changes may be lost." = "Er du sikker på, at du vil tvinge \"%@\" til at afslutte ? Eventuelle ikke-gemte ændringer kan gå tabt.";
```

**Action needed**: Review the translation for accuracy, naturalness, and proper handling of format specifiers.

## How to verify and complete translations

### Step 1: Find strings needing attention

Use grep to find tagged strings in a specific language:

```bash
cd "<path_to_local_clone_of_munki_repo>"
cd "code/apps/Managed Software Center/Managed Software Center"

# Find untranslated strings
grep -n -A1 "TODO: TRANSLATE" da.lproj/Localizable.strings

# Find strings needing verification
grep -n -A1 "TODO: VERIFY" da.lproj/Localizable.strings
```
Or open the file in Xcode and find the "TODO: TRANSLATE" and "TODO: VERIFY" strings.

### Step 2: Review context

When translating or verifying:

1. **Read the comment** to understand where the string appears
2. **Check for format specifiers** like `%@`, `%d`, `\n` and preserve them exactly
3. **Maintain consistent terminology** with other translations in the file
4. **Consider the UI space** - some translations may be longer than English

### Step 3: Important translation guidelines

#### Format specifiers
Format specifiers must be preserved exactly:
- `%@` - string placeholder
- `%d` - integer placeholder
- `\n` - newline character
- `\"` - escaped quotation mark

Example:
```
"A logout will be forced in less than %@ minutes." = "En tvungen log ud vil ske om mindre end %@ minutter."
```

#### Quotation marks
Use proper quotation marks for the target language:
- English: "text"
- German: „text"
- French: « text »
- etc.

#### Consistency
Check how similar terms are translated elsewhere in the file:
```bash
# Find how "update" is translated
grep -i "update" da.lproj/Localizable.strings
```

### Step 4: Make your changes

Edit the `Localizable.strings` file in your language's `.lproj` directory:

```bash
# Use your preferred text editor
vim da.lproj/Localizable.strings
# or
code da.lproj/Localizable.strings
```

**Important**:
- Ensure the file is saved with UTF-8 encoding
- Preserve the exact structure: `"key" = "value";`
- Include the semicolon at the end of each line
- Keep comments intact

### Step 5: Remove TODO tags

After translating or verifying a string, **remove the TODO tag** from the comment:

Before:
```
/* TODO: TRANSLATE: Sidebar Size label */
"Size:" = "Size:";
```

After translation:
```
/* Sidebar Size label */
"Size:" = "Størrelse:";
```

### Step 6: Test your changes

If possible, build and run Managed Software Center to see your translations in context:

1. Build the app in Xcode
2. Change your system language to the target language
3. Launch Managed Software Center
4. Verify that translations appear correctly in the UI
5. Check for:
   - Text that is cut off or too long
   - Proper formatting
   - Natural language flow

## Submitting your translations

### Via Pull Request

1. Fork the Munki repository
2. Create a branch for your translations:
   ```bash
   git checkout -b update-danish-localization
   ```

3. Commit your changes with a descriptive message:
   ```bash
   git add "Managed Software Center/da.lproj/Localizable.strings"
   git commit -m "Update Danish localization: translate remaining strings"
   ```

4. Push and create a pull request on GitHub  
   See https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request  
   and https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork

### What to include

In your pull request description:
- Specify which language you've updated
- Indicate whether you've completed translations or verified existing ones
- Note any questions or uncertainties about specific strings
- Mention if you're a native speaker or have native speaker review

## Tips for contributors

### Native speakers preferred
Native speakers or those with professional translation experience are best suited to contribute translations.

### Cultural adaptation
Some phrases may need cultural adaptation rather than literal translation. Consider:
- Local conventions for date/time
- Appropriate formality level
- Common software terminology in that locale

### Ask for help
If you're unsure about a translation:
- Check Apple's standard translations in System Preferences/Settings
- Look for similar phrases in other macOS apps
- Ask for review from other native speakers
- Comment in your pull request about specific uncertainties

### Focus areas
Priority items to translate:
1. Strings tagged with `TODO: TRANSLATE:`
2. Strings tagged with `TODO: VERIFY:`

Feel free to review any other translated strings.

## Getting help

- **Issues**: Report translation problems or ask questions at https://github.com/munki/munki/issues
- **Discussions**: Join the #munki channel on the MacAdmins Slack
- **Pull Requests**: See existing PRs for translation examples

## Thank you!

Your contribution helps make Managed Software Center accessible to users worldwide. Quality localization is essential for a great user experience, and we appreciate your time and expertise!
