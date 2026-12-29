# django-install-recipes

Recipes for [django-install](https://github.com/adamghill/django-install), which installs a Django
package and configures your project for it.

> This is a copy for now. django-install doesn't read it yet, and recipes are changed and tested in
> `src/django_install/recipes/` there.

A recipe is `<package>/<version>.toml`. The version is the oldest one of the package that the recipe
works for, and it is used until the version of the next file. The keys are explained in the README of
django-install.

To use a checkout of this repository:

```bash
django-install whitenoise --recipes ../django-install-recipes
```

## License

MIT
