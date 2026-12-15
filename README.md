# May Weber Theme

Pawtucket2 (CollectiveAccess v2) theme for the public site of the May Weber Ethnographic Study Collection. It started as a copy of Pawtucket2's `copyme` theme.

For the local environment, project documentation, and data migration, see [luc-libraries/mayweber](https://github.com/luc-libraries/mayweber).

## Install

From Pawtucket2's `themes/` folder, clone this repo as `mayweber`:

```bash
git clone git@github.com:luc-libraries/mayweber-theme.git mayweber
```

Then set the theme in Pawtucket2's `setup.php`:

```php
$_CA_THEMES_BY_DEVICE = [
	'_default_' => 'mayweber'
];
```

## Making changes

| Folder | Contents |
|--------|----------|
| `assets/pawtucket/css/` | Styles; start with `theme.css` |
| `assets/pawtucket/graphics/` | Images and logos |
| `conf/` | Configuration overrides |
| `views/` | Page templates |

To change a page, copy its template from `themes/default/views/` to the same path here, then edit the copy. Anything not in this theme falls back to `default`.
