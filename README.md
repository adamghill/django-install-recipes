# django-install-recipes

Recipes for `django-install`, which installs a Django package and configures your project for it.
`django-install` isn't public yet. When it is, it uses the recipes on `main` here.

A recipe is `<package>/<version>.toml`. The version is the oldest one of the package that the recipe
works for, and it is used until the version of the next file.

```toml
docs = "https://whitenoise.readthedocs.io/"

[[INSTALLED_APPS]]
value = "whitenoise.runserver_nostatic"
before = ["django.contrib.staticfiles"]
```

A recipe is data, and can't contain code.

## License

MIT
