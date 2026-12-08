# FavoriteFilmsWebAPI

![C#](https://img.shields.io/badge/C%23-.NET-512BD4?style=flat-square&logo=csharp&logoColor=white)
![Web API](https://img.shields.io/badge/ASP.NET%20Core-Web%20API-512BD4?style=flat-square&logo=.net&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-UI-85EA2D?style=flat-square&logo=swagger&logoColor=black)

REST API на **ASP.NET Core Web API** для домена «любимые фильмы»: полный CRUD по сущности `Movie`, автоматически генерируемая документация Swagger и CORS-политика, открытая для внешних клиентов.

## Возможности

- Полноценный REST CRUD по фильмам
- Swagger UI прямо на корневом маршруте (`/`)
- CORS-политика `AllowAll` — API готов к работе со SPA-фронтендом
- EF Core с InMemory-провайдером для быстрого старта без внешней БД

## Эндпоинты

| Метод | Маршрут | Описание |
| --- | --- | --- |
| `GET` | `/api/movies` | Список всех фильмов |
| `GET` | `/api/movies/{id}` | Фильм по идентификатору |
| `POST` | `/api/movies` | Создать фильм |
| `PUT` | `/api/movies/{id}` | Обновить фильм |
| `DELETE` | `/api/movies/{id}` | Удалить фильм |

## Запуск

```bash
git clone https://github.com/ZemNyux/FavoriteFilmsWebAPI.git
cd FavoriteFilmsWebAPI
dotnet run
```

После запуска Swagger UI откроется на корне приложения (адрес см. в выводе `dotnet run`, обычно `https://localhost:<порт>/`).

## Связанные проекты

- [FavoriteFilmsMVC](https://github.com/ZemNyux/FavoriteFilmsMVC) — MVC-версия с SQL Server и миграциями
- [favorite-films-frontend](https://github.com/ZemNyux/favorite-films-frontend) — React-клиент, который потребляет этот API
