We will be using Laravel's opinionated code style fixer _Laravel Pint_.
Pint is a developer tool that formats our code to a certain standard so that it
has a consistent style across our codebase.

By default, this tool uses the Laravel preset (a predefined group of rules) that
should be good enough for our project. If the need arises, unlikely as it is, we
can always create a custom `pint.json` config file.

## Running Laravel Pint

Pint is already included in Laravel 12 and can be easily run with this command:

```shell
./vendor/bin/pint
```

> [!CAUTION]
> You _must_ run this command _before_ every commit at the project _root_.

> [!NOTE]
> One could argue that directly calling the executable at the dependencies folder
is ugly. However, this approach prevents consistency errors among Pint versions:
using a single executable across many Laravel projects might lead to
inconsistencies because of the different versions and/or preset support.)

For more options (parallel mode, multithreading, etc.) see
[Laravel Pint § Running Pint](https://laravel.com/docs/12.x/pint#running-pint).

## Continuous Integration

An example GitHub Action that automatically fixes pushed code is provided in
[§ Continuous Integration](https://laravel.com/docs/12.x/pint#continuous-integration).
If we have time, _and find it useful_, we could add this workflow to our repo.

To avoid upsetting the CI pipeline overlords, consider installing a
[git pre-commit hook](https://github.com/muffycompo/laravel-pint-pre-commit-hook)
to run it automatically for you.
