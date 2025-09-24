## General

- Code and comments strictly written in English
- Locale-dependent strings must go in `resources/lang`

## Specific

### Controllers

- Use an associative array named `viewData` to pass data to the view.
- Using named routes to redirect instead of the route's relative path.
- Add type annotations to parameters and return type of controller methods.
  As professor Daniel says:
   > ‘Siempre que usted pueda tipar, tipe como un berraco.’
- Put imports at the top of the file. Never use absolute import.
- Controller methods that take in form data to modify a model should call a
  static method of the model that validates the form data instead of doing it
  themselves.
- Use getter to retrieve models' attributes.
- Use setter to change models' attributes.

### Views

- Don't hardcode locale-dependent strings. Instead, use `__('string.key.here')`
  and create the corresponding `.php` files in `resources/lang/` so that the
  application can be further translated into other languages.
- Extend from `layouts/app.blade.php` instead of writing your own header and
  footer.

### Models

- Don't create a `setId` method (even though professor Daniel himself [did
  it](https://github.com/PracticalBooks/Practical-Laravel/blob/f818e3c2e89aec252883c28342dff9d5d86f1ea2/Chapter28/onlineStore/app/Models/User.php#L67-L70),
  but oh well.)
- Define getters and setters for primitive attributes that do not entail any
  reasonably foreseeable security concern (_"well, actually, this is too
  ambiguous 🤓☝️_" NO IT ISN'T).

### Routes

- Associate routes with a name so that they may be referred to throughout the
  program in a simple way. E.g. `/` should be named `home.index`.
- If a controller handles several routes, group them together using a [route
  group](https://laravel.com/docs/12.x/routing#route-group-controllers). It's
  not necessary to use either route prefixes or route name prefixes. We can
  tolerate that kind of duplication.

### Authorship

Each file must have the author listed at the top in this format:

```
/**
 * @author Name
 */
```

Full name is not required, but consistency across files is encouraged.
