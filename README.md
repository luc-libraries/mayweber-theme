# May Weber Theme

Pawtucket2 (CollectiveAccess v2) theme for the public site of the May Weber Ethnographic Study Collection. It started as a copy of Pawtucket2's `copyme` theme.

For the local environment, project documentation, and data migration, see [luc-libraries/mayweber](https://github.com/luc-libraries/mayweber).

## Install

From Pawtucket2's `themes/` folder, clone this repo as `mayweber`:

```bash
git clone https://github.com/luc-libraries/mayweber-theme.git mayweber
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
| `conf/` | Settings, copied from `themes/default/conf/` |
| `views/` | Page templates |

To change a page, copy its template from `themes/default/views/` to the same path here, then edit the copy.

If a file is missing from `views/` or `assets/`, CA uses the one from the `default` theme. This doesn't apply to `conf/`, so keep all of those files here. Without `assets.conf`, for example, the theme's styles don't load.

## Publishing changes

1. On your Mac, check the change at <https://ca.ddev.site/pawtucket2/>. Then, from this folder:

   ```bash
   git add .
   git commit -m "Describe the change"
   git push
   ```

2. On the production server, pull it down. **This updates the live site right away.**

   ```bash
   cd /var/www/html/providence/pawtucket2
   sudo -u apache git -C themes/mayweber pull
   ```

3. Check the live site. If the change doesn't show, do a hard refresh (Cmd-Shift-R).

## More help

See CA's guide, [Defining Your Own Theme](https://pawtucket2.readthedocs.io/en/latest/pawtucket/themes/defining.html) (written for v1.8).
