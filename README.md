# Microcks Custom

Core Microcks application - кастомный форк с изменениями для локальной разработки.

## Структура

- `microcks/` - Submodule с оригинальным Microcks (синхронизация с upstream)
- `patches/` - Кастомные патчи (если нужно)
- `docs/` - Документация изменений

## Установка и разработка

### Клонирование с submodule

```bash
git clone --recurse-submodules https://github.com/sergeimeshe2-spec/microcks-custom.git
cd microcks-custom
```

### Обновление из upstream

```bash
cd microcks
git fetch upstream
git rebase upstream/main
```

## Связанные репозитории

- **Helm charts**: https://github.com/sergeimeshe2-spec/microcks-helm
- **Docker**: https://github.com/sergeimeshe2-spec/microcks-docker
- **CI/CD**: https://github.com/sergeimeshe2-spec/microcks-ci
- **Specs**: https://github.com/sergeimeshe2-spec/microcks-specs
