Installation
------------

In the directory where you've got youre `taiga-back` and `taiga-front` folders:

```bash
git clone "https://github.com/UnratedFilmIndustries/taiga-contrib-unrated.git"
```

### Taiga Back

In your Taiga back python virtualenv install the pip package `taiga-contrib-unrated` with:

```bash
cd taiga-contrib-unrated/back
workon taiga
pip install -e .
```

Then modify your `taiga-back/settings/local.py` to include these lines:

```python
INSTALLED_APPS += ["taiga_contrib_unrated"]
MIDDLEWARE_CLASSES += ["taiga_contrib_unrated.middleware.RequireAuthEverywhereMiddleware"]

# Case-insensitive name (not slug) of the role that should be assigned to joined users
UNRATED_PROJECT_JOIN_ROLE="MemberRoleName"
```

### Taiga Front

Create a `plugins` directory in `taiga-front/dist` and link the cloned frontend code into it:

```bash
cd taiga-front/dist
mkdir -p plugins
cd plugins
ln -s ../../../taiga-contrib-unrated/front/dist unrated
```

Include in your `taiga-front/dist/conf.json` in the `contribPlugins` list the value `"/plugins/unrated/unrated.json"`:

```json
...
    "contribPlugins": [
        (...)
        "/plugins/unrated/unrated.json"
    ]
...
```

In the plugin source dir `taiga-contrib-unrated` run

```bash
npm install
```

and use

```
gulp build
```

to regenerate the source.