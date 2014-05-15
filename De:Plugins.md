*Achtung: Diese Anleitung gilt für das noch nicht veröffentlichte OpenSlides 1.6.*

# Plugins

OpenSlides 1.6 besitzt eine Schnittstelle für externe Plugins. Plugins für
OpenSlides sind in Python geschriebene Django-Applikationen. Sie können
durch spezielle Funktionen in OpenSlides integriert werden.

## Plugin aktivieren

Um ein OpenSlides-Plugin zu aktivieren, muss es zunächst im Pythonpath
installiert sein. Wird eine virtuelle Arbeitsumgebung verwendet, können
OpenSlides und das Plugin mit pip installiert werden.

Beispiel: Installation von OpenSlides und dem CSV Export Plugin
```bash
$ mkdir MyOpenSlides
$ cd MyOpenSlides
$ virtualenv .venv
$ source .venv/bin/activate
$ pip install openslides openslides-csv-export
```

Wenn das Plugin per `pip` installiert wurde, braucht man nichts weiter tun.
Es wird automatisch erkannt und initialisiert.

Verwendet man die Windows Portable Version, genügt es, das Plugin in den
Ordner `plugins` zu kopieren.

In anderen Fällen muss in der `settings.py` unter `INSTALLED_PLUGINS` der
Pluginname in der richtigen Schreibweise eingetragen werden. Da die
settings.py nach einer Installtion noch nicht vorliegt, muss OpenSlides
mindestens einmal gestartet werden.

```bash
$ openslides
CTRL+C
$ vim ~/.config/openslides/settings.py
```

```python
# Add OpenSlides plugins to this list (see example entry in comment)
INSTALLED_PLUGINS += (
    # 'pluginname',
    'openslides_csv_export',
)
```

## Plugin entwickeln

Wer ein Plugin entwickeln möchte, orientiert sich am besten an
[openslides-csv-export](https://github.com/OpenSlides/openslides-csv-export).

### Namensschema

Es wird empfohlen, sowohl im Namen des Python Packages als auch im
Modulenamen des Plugins die Zeichenkette `openslides` zu verwenden um zu
kennzeichnen, dass es sich um ein unselbstständiges OpenSlides-Plugin
handelt. Beispiel: `openslides-csv-export-x.x.tar.gz` als Name des Python
Packages und `openslides_csv_export` als Modulname.

Es empfiehlt sich, in der `__init__.py` noch folgende Objekte zu definieren:
`__verbose_name__`. `__description__`, `__version__`.

Vgl. [openslides/utils/plugins.py](https://github.com/OpenSlides/OpenSlides/blob/master/openslides/utils/plugins.py).

### URLs

Die globale `urls.py` von OpenSlides muss nicht angepasst werden. Die URLs
des Plugins können im Pluginverzeichnis unter `urls.py`
definiert werden. Wichtig ist die Einbindung in die `__init__.py` des
Moduls. Dort muss das Objekt `urlpatterns`  verfügbar sein, beispielsweise
durch einen Import.

```python
from .urls import urlpatterns
```

Mit Plugins kann man auch vorhandene URLs von OpenSlides überschreiben.

### Konfiguration

OpenSlides bietet ein Konfigurationsobjekt an, welches automatisch in die
Datenbank gespeichert wird. Werte können mit `config['foo'] = 'bar'`
gesetzt, und mit `config['foo']` ausgelesen werden.

```python
from openslides.config.api import config
config['foo'] = 'bar'
del config
from openslides.config.api import config
print config['foo']  # Gibt 'bar' zurück
```

Default-Werte können über eine Funktion definiert werden, die das
Signal `config_signal` abfängt. Damit wird gleichzeitig eine Seite im
Konfigurationsmenü erzeugt. Der Code muss beim Import geladen werden.

```python
from django import forms
from django.dispatch import receiver
from openslides.config.api import ConfigCollection, ConfigVariable
from openslides.config.signals import config_signal

@receiver(config_signal, dispatch_uid='setup_my_config_page')
def setup_my_config_page(sender, **kwargs):
    my_config_variable = ConfigVariable(
        name='my_config_variable',
        default_value=False,
        form_field=forms.BooleanField(
            label='Some label here',
            required=False))
    return ConfigCollection(title='My config',
                            url='my_config',
                            required_permission='config.can_manage',
                            weight=200,
                            variables=(my_config_variable,),
                            extra_context={'extra_stylefiles': [],
                                           'extra_javascript': []})
```

Möglich sind auch gruppierte Seiten im Konfigurationsmenü. Dazu können die
Klassen `ConfigGroupedCollection` und `ConfigGroup` genutzt werden. Sollen
einzelne Variablen auf der Konfigurationsseite nicht angezeigt werden, ist
`form_field=None` zu setzen. Näheres siehe
[openslides/config/api.py](https://github.com/OpenSlides/OpenSlides/blob/master/openslides/config/api.py#L93).

Wenn der Code in eine eigene Datei `config.py` oder `signals.py`
ausgelagert wird, muss dieses Modul in der `__init__.py` importiert werden.

### Menüeintrag

Damit das Plugin einen eigenen Menüeintrag in OpenSlides bekommt, muss eine
entsprechende Klasse definiert und beim Import des Plugins geladen werden.

```python
from openslides.utils.main_menu import MainMenuEntry

class MyPluginMainMenuEntry(MainMenuEntry):
    verbose_name = 'My App'
    required_permission = 'myapp.my_special_permission'  # Oder required_permission = None
    default_weight = 130  # Oder eine andere Sortierungszahl
    pattern_name = 'url_pattern_name'
    icon_css_class = 'icon-plus'
    stylesheets = 'myapp/my_stylesheet.css'
```

Wenn der Code in eine eigene Datei `main_menu.py` ausgelagert wird, muss
dieses Modul in der `__init__.py` importiert werden.

Näheres siehe
[openslides/utils/main_menu.py](https://github.com/OpenSlides/OpenSlides/blob/master/openslides/utils/main_menu.py).

### Widgets

Damit das Plugin ein eigenes Widget auf dem Dashboard von OpenSlides bekommt, muss eine
entsprechende Klasse definiert und beim Import des Plugins geladen werden.

```python
from openslides.utils.widgets import Widget

class MyWidget(Widget):
    name = 'mywidget'
    verbose_name = 'My App'
    required_permission = 'myapp.my_special_permission'  # Oder required_permission = None
    default_column = 1
    default_weight = 35  # Oder eine andere Sortierungszahl
    template_name = 'myplugin/widget.html'
```

Wenn der Code in eine eigene Datei `widgets.py` ausgelagert wird, muss
dieses Modul in der `__init__.py` importiert werden.

Näheres siehe
[openslides/utils/widgets.py](https://github.com/OpenSlides/OpenSlides/blob/master/openslides/utils/widgets.py).

### Personal Info

Damit das Plugin eigene Angaben in das Personal Info Widget einbringen kann, muss eine
entsprechende Klasse definiert und beim Import des Plugins geladen werden.

Näheres siehe
[openslides/utils/personal_info.py](https://github.com/OpenSlides/OpenSlides/blob/master/openslides/utils/personal_info.py).

### Zugriff auf die Berechtigungen der Standardgruppen

Über das Signal `post_database_setup` können Plugins zusätzliche
Berechtigungen zu den Standardgruppen (zum Beispiel Mitarbeiter/in oder
Registrierte/r hinzufügen. Der Code muss beim Import des Plugins geladen
werden.

```python
from django.contrib.auth.models import Permission
from django.contrib.contenttypes.models import ContentType
from django.dispatch import receiver

from openslides.core.signals import post_database_setup
from openslides.participant.api import get_registered_group
from openslides.participant.models import Group

@receiver(post_database_setup, dispatch_uid='myplugin_add_permissions_to_builtin_groups')
def add_permissions_to_builtin_groups(sender, **kwargs):
    try:
        registered = get_registered_group()
    except Group.DoesNotExist:
        pass
    else:
        content_type = 
        perm = Permission.objects.get(
            content_type=ContentType.objects.get(
                app_label='myplugin',
                model='mymodel'),
            codename='my_permission')
        registered.permissions.add(perm)
```

Wenn der Code in eine eigene Datei `signals.py` ausgelagert wird, muss
dieses Modul in der `__init__.py` importiert werden.