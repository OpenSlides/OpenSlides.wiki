# This is a page to define our corporate design

## Our used default fonts:
_Still missing data_

## Our used default colors:
_Still missing data_

## From our Editorused styles on Text

(Exceptions on PDF are described below)

### H1: 

- font-color:  black/greyish like the rest of the text (color: inherit;)
- font-weight: 400;
- font-size: 1.8em;
- padding-bottom: 10px;
- line-height: 1.2;
- margin: 0;

### H2:

- line-height: 40px;
- font-weight: 700/bold !important;
- display: block;
- font-size: 1.5em;

### H3:

- font-weight: 600
- margin-bottom: 0;    
- display: block;
- font-size: 1.17em;

### H4:

- font-weight: 600 
- font size: 1 em
- margin: 10px 10px 15px 0;
- display: block;


### H5:

- font-style: italic;
- font-size: 1 em
- margin: 15px 10px 10px 0;
- display: block;
- font-weight: 500;

 
### H6:

- font-size: 1 em
- font-style: normal;
- font-weight: normal; (not kursive)
-  display: block;

###  PDF:
PDf is not able to export "font-weight: number" and "font-size: xx em".

PDF needs to export "font-weight: normal/bold" and "font-size:xx"

these are the values for the headings: 
- (defined in ```meeting.constants.ts```)
- h1: `font-size:18` `font-weight:bold`
- h2: `font-size:15` `font-weight:bold`
- h3: `font-size:11` `font-weight:bold`
- h4: `font-size:10` `font-weight:bold`
- h5: `font-size:10` `font-style:italic`
- h6: `font-size:10`