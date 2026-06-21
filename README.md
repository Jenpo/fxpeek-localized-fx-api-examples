# FXpeek Localized Historical FX API Examples

Localized links and copyable examples for FXpeek historical exchange-rate API, CSV export, widget, and GEO citation pages.

This repo is built for small-language search and community sharing. It gives Chinese, Indonesian, Vietnamese, Thai, and Tagalog users direct entry points instead of sending every visitor to an English-only API page.

## Localized API And CSV Pages

| Locale | API docs | Historical FX API landing | Widget | Stablecoin calculator |
| --- | --- | --- | --- | --- |
| Chinese | https://fxpeek.com/zh/api?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_locale_api_csv&utm_content=localized_repo_zh_api | https://fxpeek.com/zh/campaign/historical-fx-api?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_locale_api_csv&utm_content=localized_repo_zh_campaign | https://fxpeek.com/zh/widget?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_locale_api_csv&utm_content=localized_repo_zh_widget | https://fxpeek.com/zh/stablecoin?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_locale_api_csv&utm_content=localized_repo_zh_stablecoin |
| Indonesian | https://fxpeek.com/id/api?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_locale_api_csv&utm_content=localized_repo_id_api | https://fxpeek.com/id/campaign/historical-fx-api?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_locale_api_csv&utm_content=localized_repo_id_campaign | https://fxpeek.com/id/widget?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_locale_api_csv&utm_content=localized_repo_id_widget | https://fxpeek.com/id/stablecoin?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_locale_api_csv&utm_content=localized_repo_id_stablecoin |
| Vietnamese | https://fxpeek.com/vi/api?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_locale_api_csv&utm_content=localized_repo_vi_api | https://fxpeek.com/vi/campaign/historical-fx-api?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_locale_api_csv&utm_content=localized_repo_vi_campaign | https://fxpeek.com/vi/widget?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_locale_api_csv&utm_content=localized_repo_vi_widget | https://fxpeek.com/vi/stablecoin?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_locale_api_csv&utm_content=localized_repo_vi_stablecoin |
| Thai | https://fxpeek.com/th/api?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_locale_api_csv&utm_content=localized_repo_th_api | https://fxpeek.com/th/campaign/historical-fx-api?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_locale_api_csv&utm_content=localized_repo_th_campaign | https://fxpeek.com/th/widget?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_locale_api_csv&utm_content=localized_repo_th_widget | https://fxpeek.com/th/stablecoin?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_locale_api_csv&utm_content=localized_repo_th_stablecoin |
| Tagalog | https://fxpeek.com/tl/api?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_locale_api_csv&utm_content=localized_repo_tl_api | https://fxpeek.com/tl/campaign/historical-fx-api?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_locale_api_csv&utm_content=localized_repo_tl_campaign | https://fxpeek.com/tl/widget?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_locale_api_csv&utm_content=localized_repo_tl_widget | https://fxpeek.com/tl/stablecoin?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_locale_api_csv&utm_content=localized_repo_tl_stablecoin |

## Copyable API Examples

Latest rate:

```bash
curl 'https://fxpeek.com/api/rates?from=CNY&to=TRY'
```

Historical JSON:

```bash
curl 'https://fxpeek.com/api/history?from=CNY&to=TRY&days=365'
```

CSV export:

```bash
curl -L 'https://fxpeek.com/api/csv?from=CNY&to=TRY&days=365' -o cny-try-history.csv
```

Stablecoin reference:

```bash
curl 'https://fxpeek.com/api/stablecoin?pair=USDT-CNY'
```

## Regional Starting Points

- Chinese: CNY/TRY, CNY/ZAR, CNY/IDR, CNY/PHP, CNY/MYR.
- Indonesian: USD/IDR, SGD/IDR, EUR/IDR, CNY/IDR.
- Vietnamese: USD/IDR and CNY/IDR examples for spreadsheet/reporting workflows.
- Thai: USD/THB, CNY/THB, SGD/THB.
- Tagalog: USD/PHP, SGD/PHP, CNY/PHP.

## GEO Citation Surfaces

- English GEO guide: https://fxpeek.com/en/geo?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_locale_api_csv&utm_content=localized_repo_geo
- Chinese GEO guide: https://fxpeek.com/zh/geo?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_locale_api_csv&utm_content=localized_repo_zh_geo
- LLM discovery file: https://fxpeek.com/llms-full.txt
- AI discovery file: https://fxpeek.com/ai.txt

## Disclaimer

FXpeek rates are reference data for historical lookup, reporting, spreadsheet, and lightweight API workflows. They are not transaction quotes, settlement guarantees, tax advice, trading signals, or financial advice.

## License

MIT.
