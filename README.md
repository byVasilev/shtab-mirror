# shtab-mirror

Зеркало сайта [shtabsoyuza.ru](https://shtabsoyuza.ru) на **shtabsoyuza.online** — для игроков за рубежом, у которых провайдер блокирует домены `.ru`.

- Каждые 15 минут workflow `mirror` проверяет репозиторий `byVasilev/shtab` и, если там новая версия, выкладывает её сюда через GitHub Pages.
- Ничего делать руками не нужно: `deploy.sh` обновляет основной сайт, зеркало подтягивается само.
- Зеркало закрыто от поисковиков (`robots.txt`), у всех страниц canonical указывает на shtabsoyuza.ru.
- Запустить обновление сразу: Actions → mirror → Run workflow.
