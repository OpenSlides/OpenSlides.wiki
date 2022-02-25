Mediafiles werden unterteilt in `physical_mediafile` und `mediafile` ("virtuelle" Mediafiles) wie folgt:

```yml
mediafile:
  id:
    type: number
    restriction_mode: A
  title:
    type: string
    description: Title and parent_id must be unique.
    restriction_mode: A
  is_directory:
    type: boolean
    restriction_mode: A
  is_public:
    type: boolean
    description: "Calculated field. inherited_access_group_ids == [] can have two causes: cancelling access groups (=> is_public := false) or no access groups at all (=> is_public := true)"
    read_only: true
    restriction_mode: A

  inherited_access_group_ids:
    type: relation-list
    to: group/mediafile_inherited_access_group_ids
    description: Calculated field.
    read_only: true
    restriction_mode: A
  access_group_ids:
    type: relation-list
    to: group/mediafile_access_group_ids
    equal_fields: meeting_id
    restriction_mode: A
  parent_id:
    type: relation
    to: mediafile/child_ids
    equal_fields: meeting_id
    restriction_mode: A
  child_ids:
    type: relation-list
    to: mediafile/parent_id
    equal_fields: meeting_id
    restriction_mode: A
  # + alle anderen bisherigen Relationen

  owner_id:
    type: generic-relation
    to:
      - meeting/mediafile_ids
      - organization/mediafile_ids
    restriction_mode: A
    required: true
  physical_mediafile_id:
  	type: relation
  	to: physical_mediafile/mediafile_ids
    restriction_mode: A
    required: true

physical_mediafile:
  filesize:
    type: number
    description: In bytes, not the human readable format anymore.
    read_only: true
    restriction_mode: A
  filename:
    type: string
    description: The uploaded filename. Will be used for downloading. Only writeable on create.
    restriction_mode: A
  mimetype:
    type: string
    restriction_mode: A
  pdf_information:
    type: JSON
    restriction_mode: A
  create_timestamp:
    type: timestamp
    restriction_mode: A
  token:
  	type: string
    restriction_mode: A

  mediafile_ids:
  	type: relation-list
  	to: mediafile/physical_mediafile_id
    restriction_mode: A
```

Dies verfolgt 2 Ziele: Zum einen vermeidet es Doppelungen von physikalischen Dateien, da jede potentiell mehreren "virtuellen" Dateien zugeordnet sein kann. Zum anderen ermöglicht es die Vermischung von Orga- und Meeting-Mediafiles: Jede virtuelle Mediafile ist exakt einem Owner zugeordnet (aktuell entweder `organization` oder `meeting`). Beides hat komplett unabhängige Baum- bzw. Ordnerstrukturen. Im Client gibt es einen Dialog, welcher es innerhalb eines Meetings ermöglicht, Dateien von der Organisation einzufügen. Dabei navigiert man dann durch die Ordner der Organisation bis zur gewünschten Datei und wählt diese aus. Backendseitig wird daraufhin eine Kopie der virtuellen Datei angelegt, die auf die gleiche physische Datei verweist. Danach bzw. dabei können für die neue virtuelle Datei im Meeting eigene Berechtigungen etc. vergeben werden, welche natürlich auch individuell pro Meeting sein können, falls die Datei in mehreren Meetings vorhanden ist.

Die physische Datei enthält alle Attribute, die spezifisch für die tatsächliche Datei sind, also Name, Größe, Typ etc. Zudem wandert der `token` von den ursprünglichen Ressourcen auch hierhin. In der Organization kann man über die virtuelle Datei direkt das Token der dazugehörigen physischen Datei setzen/updaten, sodass diese dann als Logo/Font genutzt werden kann.

Mit dieser Aufteilung wäre auch potentiell ein Update der physikalischen Datei möglich, da alle virtuellen Dateien auf die gleiche physische verweisen. Ändert sich also der Inhalt dieser im media-service, updatet er sich gleichzeitig für alle verlinkten virtuellen Dateien. Zudem erledigt sich damit auch die Notwendigkeit, dieses Feature über Hash-Vergleiche im Mediaservice durchzuführen (natürlich kann es immer noch passieren, dass Dateien mehrmals hochgeladen werden, aber es passiert deutlich seltener und somit ist das Feature umso weniger notwendig. Damit muss sich mit dem Thema "Migrationen im Mediaservice erstmal nicht mehr auseinander gesetzt werden.

Auch Verlinkungen (Symlinks) innerhalb der Ordnerstruktur eines Meetings sind potentiell möglich, auch wenn dieses Feature wohl eher in die Kategore "4.x" gehört.
