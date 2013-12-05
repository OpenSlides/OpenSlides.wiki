# Plugins

OpenSlides 1.4 besitzt eine Schnittstelle für externe Plugins. Plugins für OpenSlides sind in Python geschriebene Django-Applikationen. Sie können durch spezielle Funktionen in OpenSlides integriert werden. 


## Plugin aktivieren

Um ein OpenSlides-Plugin zu aktivieren, muss es zunächst im Pythonpath installiert sein. Wird eine virtuelle Arbeitsumgebung verwendet, können OpenSlides und das Plugin mit pip installiert werden.

Beispiel Installation von OpenSlides und dem CSV Export Plugin:
```bash
$ mkdir MyOpenSlides
$ cd MyOpenSlides
$ virtualenv .venv
$ source .venv/bin/activate
$ pip install openslides openslides-csv-export
```

Anschließend muss in der `settings.py` unter `INSTALLED_PLUGINS` der Pluginname in der richtigen Schreibweise eingetragen werden. Hierdurch wird es von OpenSlides als Plugin erkannt. Weitere Anpassungen an OpenSlides sind nicht nötig. Da die settings.py nach einer Installtion noch nicht vorliegt, muss OpenSlides mindestens einmal gestartet werden.

Beispiel:
```bash
$ openslides
CTRL+C
$ vim ~/.config/openslides/settings.py
```

```python
# Add OpenSlides plugins to this list (see example entry in comment)
INSTALLED_PLUGINS = (
    # 'pluginname',
    'openslides_csv_export',
)
```

Gegebenenfalls muss danach noch einmal die Datenbank synchronisiert werden.

Beispiel
```bash
$ openslides --syncdb
```

## Namensschema

Es wird empfohlen, sowohl im Namen des Python Packages als auch im Modulenamen des Plugins die Zeichenkette `openslides` zu verwenden um zu kennzeichnen, dass es sich um ein unselbstständiges OpenSlides Plugin handelt. Beispiel: `openslides-csv-export-x.x.tar.gz` als Name des Python Packages und `openslides_csv_export` als Modulname.

## URLs

Die globale `urls.py` von OpenSlides muss nicht angepasst werden. Die URLs des Plugins werden im Pluginverzeichnis unter `/PLUGIN_NAME/urls.py` definiert. Wenn beispielsweise durch das Plugin mit dem Namen _foo_ die URL `bar/` definiert wird, kann die URL unter `/foo/bar/` aufgerufen werden.


## Menüeintrag

Damit das Plugin einen eigenen Menüeintrag in OpenSlides bekommt, kann es in der Datei `views.py` die Function `register_tab(request)` definieren. Die Funktion muss ein Tab-Objekt zurückgeben.

Beispiel:
```python
from django.core.urlresolvers import reverse 
from openslides.utils.template import Tab

def register_tab(request):
    return Tab(
        title='CSV Export',  # Titel des Tabs
        app='openslides_csv_export',
        stylefile='styles/openslides_csv_export.css',  # Extra CSS Styles
        url=reverse('openslides_csv_export_overview'),  # URL Name des Tabs
        permission=request.user.has_perm('agenda.can_manage_agenda'),  # Bedingung, ob der Benutzer das Recht hat den Tab zu sehen
        selected=request.path.startswith('/openslides_csv_export/'),  # Bedingung, ob der Tab ausgewählt ist
    )
```


## Konfiguration

OpenSlides bietet ein Konfigurationsobjekt an, welches automatisch in die Datenbank gespeichert wird. Werte können mit `config['foo'] = 'bar'` gesetzt, und mit `config['foo']` ausgelesen werden.

Beispiel:
```python
from openslides.config.api import config
config['foo'] = 'bar'
del config
from openslides.config.api import config
print config['foo']  # Returns bar
```

Default-Werte können über eine Funktion definiert werden, die das [[Signal]] `config_signal` abfängt. Damit wird gleichzeitig eine Seite im Konfigurationsmenü erzeugt

```python
from django import forms
from django.dispatch import receiver
from openslides.config.api import ConfigVariable, ConfigPage
from openslides.config.signals import config_signal

@receiver(config_signal, dispatch_uid='setup_my_config_page')
def setup_my_config_page(sender, **kwargs):
    my_config_variable = ConfigVariable(
        name='my_config_variable',
        default_value=False,
        form_field=forms.BooleanField(
            label='Some label here',
            required=False))
    return ConfigPage(title='My config',
                      url='my_config',
                      required_permission='config.can_manage',
                      weight=200,
                      variables=(my_config_variable,),
                      extra_context={'extra_stylefiles': [],
                                     'extra_javascript': []})
```

Möglich sind auch gruppierte Seiten im Konfigurationsmenü. Dazu können die Klassen `ConfigGroupedPage` und `ConfigGroup` genutzt werden. Sollen einzelne Variablen auf der Konfigurationsseite nicht angezeigt werden, ist `form_field=None` zu setzen.
