# Terminologie
- Ein _Templatefeld_ ist ein Feld mit genau einem `$`. Dieses muss von einem `_` gefolgt sein oder das `$` steht am Ende, ansonsten ist der Feldname invalide (z.B. mehrere `$`) oder kein Templatefeld. Als Wert enthält das Templatefeld eine Liste an _Ersetzungen_ (alles Zeichenketten).
- _strukturierte Felder_ sind vom Templatefeld abgeleitete Felder, bei denen eine Ersetzung hinter dem `$` eingefügt wurde.

# Eigenschaften
1. Der Prefix eines Templatefeldes muss eindeutig sein.

2. Im Template-Feld muss nach dem `$` ein `_` stehen oder das Feld muss
zuende sein.

3. Beim Ableiten eines Template-Feldes wird der Wert hinter das `$` geschrieben. Dieser darf nicht mit einem Unterstrich beginnen.

# Beispiele:
- ```
  group_$_ids = ["2", "4"]
  group_$2_ids = [6]
  group_$4_ids = []
  ```
- ```
  group_$_ids = []
  ```
- ```
  group_$ = ["2", "4"]
  group_$2 = [6]
  group_$4 = []
  ```
- ```
  group_$ = []
  ```
- ```
  logo_$_id = ["web_header"]
  logo_$web_header_id = [3]
  ```
- Invalide
  ```
  group_$_user_$_ids = ["4"]
  ```
- Invalide
  ```
  group_$ = ["_2"]
  group_$_2 = [6]
  ```
- Invalide
  ```
  group_$ids = ["2"]
  group_$2ids = [6]
  ```
# Folgerungen:

- Ob ein Feld ein structured- oder Templatefeld ist kann dadurch geprüft
werden, ob `$` im Feld enthalten ist.
- Um welches Feld es sich handelt kann durch den Prefix sofort bestimmt
werden.
- Ob ein Feld ein Templatefeld ist kann
    * durch die Länge des Feldes bestimmt werden, oder
    * dadurch bestimmt werden, ob `$_` im Feld enthalten ist oder das letzte zeichen ein `$` ist.
- Der zusätzliche Teil eines strukturierten Feldes kann durch einen
Substring `([len(prefix):len(structuredField)-len(suffix)])` extrahiert werden