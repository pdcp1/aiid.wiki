## Adding a new language support to the site

This [PR #2439 "Support JA locale"](https://github.com/responsible-ai-collaborative/aiid/pull/2439/files) works as an example.

Follow these steps in order to add a new language to the site:

- Add the new language code to the available languages `.env` variable `GATSBY_AVAILABLE_LANGUAGES`.

E.g.: 
```
GATSBY_AVAILABLE_LANGUAGES=en,es,fr,ja
```

- Add language configuration to the i18n config file `site/gatsby-site/i18n/config.json`
E.g.: 
```
  {
    "code": "ja",
    "hrefLang": "ja",
    "name": "Japanese",
    "localName": "日本語",
    "langDir": "ltr",
    "dateFormat": "YYYY/MM/DD"
  }
```

- Add all JSON files with the translations under the folder `site/gatsby-site/i18n/locales/[language code]`
E.g: `site/gatsby-site/i18n/locales/ja/account.json`

- Change `site/gatsby-site/src/components/i18n/LanguageSwitcher.js` code adding the new language to this statement:
```
const isBetaLocale = ({ code }) => code === 'fr' || code === 'ja';
```

- Add the Atlas rules file for the `translations/reports_[language code]` collection. Take a look at this [example file](https://github.com/responsible-ai-collaborative/aiid/blob/master/site/realm/data_sources/mongodb-atlas/translations/reports_en/rules.json).

E.g.:
```
site/realm/data_sources/mongodb-atlas/translations/reports_ja/rules.json
```

- Add Gatsby type definition to this file: `site/gatsby-site/typeDefs.js`

E.g.:
```
  type mongodbTranslationsReportsJa implements Node {
    title: String
    text: String
    report_number: Int
  }
```