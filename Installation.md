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

Create a link in `taiga-front/dist` to the `front/` folder of the plugin:

```bash
cd taiga-front/dist
ln -s ../../taiga-contrib-unrated/front unrated
```

In the header of `taiga-front/dist/index.html`, include the script `script-joinProject.js`, just like this:

```html
(...)
<head>
    (...)
    <script src="/unrated/script-joinProject.js"></script>
</head>
(...)