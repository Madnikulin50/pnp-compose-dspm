# pnp-compose-dspm

Пакет провижининга DSPM платформы Lowcode: модули/страницы/цепочки через `compose/apply.mjs`. Кода агента нет (compose-only пакет); helper-скрипты: `discover.mjs`, `minio.mjs`, `smb.mjs`.

## Применение

```bash
API_BASE=http://<платформа>/api node compose/apply.mjs
```

Повторный прогон идемпотентен; состояние применения — `compose/applied.json`.

## Проверки

CI: `node --check` по всем `*.mjs` + наличие `compose/applied.json`.
