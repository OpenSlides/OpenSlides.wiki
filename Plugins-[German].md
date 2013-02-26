# Plugins

OpenSlides besitzt eine Schnittstelle für externe Plugins. Plugins für OpenSlides sind in Python geschriebene Django-Applikationen. Sie können durch spezielle Funktionen in OpenSlides integriert werden. 


## Plugin aktivieren
Um ein OpenSlides-Plugin zu aktivieren, muss zunächst das vollständige Pluginverzeichnis in das Verzeichnis `openslides` verschoben werden. Anschließend muss in der `settings.py` unter `INSTALLED_PLUGINS` der Pluginname (= Pluginverzeichnis) eingetragen werden. Hierdurch wird es von OpenSlides als Plugin erkannt. Weitere Anpassungen an OpenSlides sind nicht nötig.

Beispiel:
```
INSTALLED_PLUGINS = (
    'votecollector',
)
```


## URLs
Die globale `urls.py` von OpenSlides muss nicht angepasst werden. Die URLs des Plugins werden im Pluginverzeichnis unter `/PLUGIN_NAME/urls.py` definiert. Wenn beispielsweise durch das Plugin mit dem Namen _foo_ die URL `bar/` definiert wird, kann die URL unter `/foo/bar/` aufgerufen werden.


## Tab
Damit das Plugin einen eigenen Reiter in OpenSlides bekommt, kann es in der Datei `views.py` die Function `register_tab(request)` definieren. Die Funktion muss ein Tab-Objekt zurückgeben.

Beispiel:
```python
from openslides.utils.template import Tab
def register_tab(request):
    return Tab(
        title=_('BeispielPlugin'), # der Titel des Tabs
        url=reverse('plugin_overview'), # Die Url des Tabs
        permission=request.user.has_perm('votecollector.can_manage_votecollector'), # Bedingung, ob der Benutzer das Recht hat den Tab zu sehen
        selected=request.path.startswith('/beispielplugin/'), # Bedingung, ob der Tab ausgewählt ist
    )
```


## Submenü
Submenüeinträge können in der Datei `views.py` über die Template-Variable `menu_links` eingefügt werden. Hierfür kann das Signal `template_manipulation` abgefangen werden.

Beispiel:
```python
@receiver(template_manipulation, dispatch_uid='beispiel_plugin_submenu')
def set_submenu(sender, request, context, **kwargs):
    if not request.path.startswith('/beispiel_plugin/'):
        return None
    menu_links = [
        (
            reverse('beispiel_plugin_overview'), # URL des Menü-Eintrags
            _('Overview'), # Titel des Menü Eintrags
            request.path == reverse('votecollector_overview'), # Bedingung, ob der Menü-Eintrag ausgewählt ist
        ),
    ]
    context.update({
        'menu_links': menu_links,
    })
```


## Konfiguration
OpenSlides bietet ein Konfigurationsdictionary an, welches automatisch in die Datenbank gespeichert wird. Werte können mit `config['foo'] = "bar"` gesetzt, und mit `config['foo']` ausgelesen werden.

Default-Werte können über eine Funktion definiert werden, die das [[Signal]] `default_config_value` abfängt.

Beispiel:
```python
@receiver(default_config_value, dispatch_uid="beispiesl_plugin_default_config")
def default_config(sender, key, **kwargs):
    return {
        'beispiel_plugin_foo': 'foo',
        'beispiel_plugin_bar': 'bar',
    }.get(key)
```

Um einen Eintrag in der OpenSlides-Konfigurationsseite zu erhalten, kann das Plugin eine Klasse `Config` in der Datei `views.py` definieren. Hierbei muss es sich um eine [[Class-Based-View]] handeln.

Beispiel:
```python
from openslides.utils.views import FormView

class Config(FormView):
    permission_required = 'beispiel_plugin.can_manage_beispiel_plugin'
    form_class = ConfigForm
    template_name = 'beispiel_plugin/config.html'

    def get_initial(self):
        return {
            'foo': config['beispiel_plugin_foo'],
            'bar': config['beispiel_plugin_bar'],
        }

    def form_valid(self, form):
        config['beispiel_plugin_foo'] = form.cleaned_data['foo']
        config['beispiel_plugin_bar'] = form.cleaned_data['bar']
        messages.success(self.request, _('BeispielPlugin settings successfully saved.'))
        return super(Config, self).form_valid(form)
```