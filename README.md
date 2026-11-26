# Stapsgewijze inleiding tot het webframework [Laravel]

**De cursus is hier online beschikbaar: [https://stahe.github.io/nl-laravel-sept-2026/](https://stahe.github.io/nl-laravel-sept-2026/)**

## Auteur

De cursus en al zijn code zijn geschreven door **Claude**, de AI van Anthropic, de **enige auteur**, in opdracht van **Serge Tahé** (september 2026).

## Overzicht

Deze cursus is een stapsgewijze gids voor het bouwen van een MVC-webapplicatie met het framework **Laravel 13** en de taal **PHP 8.4**. De HTML-pagina's worden door de server gegenereerd met **Blade**-views, zonder JavaScript-framework in de browser.

Hij is een bewerking van de cursus [Stapsgewijze inleiding tot het webframework [Flask](https://stahe.github.io/nl-flask-sept-2026/)], die zelf gebaseerd is op de cursussen [Spring MVC](https://stahe.github.io/nl-springmvc-sept-2026/), [ASP.NET Core MVC](https://stahe.github.io/nl-aspnetcoremvc-sept-2026/) en [NestJS](https://stahe.github.io/nl-nestjs-html-sept-2026/). De voorbeelden hebben dezelfde nummers en behandelen dezelfde onderwerpen: u kunt de frameworks voorbeeld voor voorbeeld vergelijken.

## Inhoud

| Hoofdstuk | Onderwerpen | Voorbeelden |
|---|---|---|
| Acties, routing, antwoorden | routes, controllers, antwoorden, omleidingen, service container | 01–06 |
| Het actiemodel | aanvraagparameters, binding, validatie, POST-aanvragen | 07–12 |
| De view en zijn template | Blade, template, componenten, formulieren, validatie, Post/Redirect/Get, CSRF-beveiliging | 13–21 |
| Internationalisering | Een applicatie in het Frans en het Engels | 22 |
| Gegevensbereiken | Aanvraag, sessie, cache, cookies | 23 |
| De levenscyclus van een aanvraag | middleware, parameterbinding, exception handlers | 24 |
| Authenticatie en autorisatie | JWT in een cookie, guards, rollen, CAPTCHA, rate limiting | 25–27 |
| Gelaagde architectuur | web / bedrijfslogica / DAO met Eloquent en MySQL | 28 |
| Casus | **RdvMedecins**, een applicatie voor het plannen van medische afspraken, bestand voor bestand toegelicht | - |

De casus `rdvmedecins2-laravel` beheert drie rollen (beheerder, artsen, patiënten): agenda's, reserveringen, beheer van artsen en cliënten, het aanmaken van accounts met CAPTCHA-beveiliging en een Franstalige/Engelstalige interface. Hij gebruikt dezelfde database `dbrdvmedecins2` als de andere versies van de applicatie.

## Vereisten

- PHP 8.4 of nieuwer (extensies `intl`, `mbstring`, `openssl`, `pdo_mysql`);
- Composer 2;
- MySQL 8 of MariaDB (Laragon onder Windows);
- Visual Studio Code met de extensies PHP Intelense en Laravel;
- curl.

De code kan worden gedownload van de website van de cursus. De mappen `vendor` zijn daar niet bijgevoegd: `composer install` maakt ze aan, één in de map `exemples` en één in de map `rdvmedecins2-laravel`.
