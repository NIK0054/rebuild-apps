# ReBuild для MGU Store

Переключение 4 карт (Map 1–4) из iDrive через Live Adjustments (UDS 2F 01 n).
Сделано на основе Engine Config из [idrive7-apps](https://github.com/cauliflowermossgrape/idrive7-apps) (MIT, см. LICENSE).

- id приложения: `rebuild_maps`. Ставится рядом с Engine Config и не заменяет его.
- В настройках: Tuning software → «ReBuild · 4 карты».

## Как выложить
1. На GitHub создай пустой репозиторий, например `rebuild-apps`.
2. Залей в него содержимое этой папки целиком: `mgu-repo.json` должен лежать в корне.
3. В машине откройте MGU Store → Settings → Add source и введите `<твой-логин>/rebuild-apps`, тип — branch `main`.
4. ReBuild появится в списке приложений, ставится кнопкой Install.

Рендер и controller gate (`idrive7-renderd`, `mgu-inputgate`) берутся из стандартного источника idrive7-apps,
он в магазине есть по умолчанию. Если магазин при установке скажет, что их не хватает, сначала поставь их оттуда.

## Обновление
Подними `version` в `apps/rebuild_maps/app.json` и залей изменения. Магазин предложит обновление,
но сам ничего не ставит.
