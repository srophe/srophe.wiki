The Srophé Application is an open source TEI publishing framework. Originally developed as a digital publication platform for Syriaca.org [http://syriaca.org/] the Srophé software has been generalize for use with any TEI publications. 

The software features multilingual browse and search options, faceted search and browse, maps, RDF integration and more. 

## What works out of the box
* Multi-lingual Browse 
* Multi-lingual Search
* Faceted searching and browsing
* Maps (Google or Leafletjs) for records with coordinates. 
* Timelines (https://timeline.knightlab.com/)
* D3js visualizations for TEI relationships
* RDF and SPARQL integration and data conversion
* Multi-format publishing: HTML, TEI, geoJSON, KML, JSON-LD, RDF/XML, RDF/TTL, Plain text

## Configuration options. 
Many application settings can be set in the repo-config.xml file. Options to be configured: 
1. Set the application title
   `<title>Syriaca.org: The Syriac Reference Portal</title>`
2. Application description _[optional] _
   `<description>A collaborative research project publishing online reference works concerning the culture, history, and literature of Syriac communities from antiquity to the present.</description>`
3. Contact email  _[optional] _
   `<contact>info@syriaca.org</contact>`
4. Application Logo _[optional] _
   _Assumes path to logo is `$app-root/resources/images/`_
   `<logo>srophe.svg</logo>`
5. Web site URL _[optional] _
   `<url>http://syriaca.org/</url>`
6. Application navigation root
Used for building dynamic links from within the app. This can be useful if you want to set your application as root via Apache HTTP server or Nginx. Default value is ‘/exist/apps/srophe’ to set the Srophé app as your website root in Apache HTTP server or Nginx change the value to ‘/’ . To change the name of the 
`<nav-base>/exist/apps/srophe</nav-base>`
7. Application root 
Path to the eXist repository where the application was deployed to. To change the name of the application root you will also need to change the name in the build.xml, expath-pkg.xml and repo.xml files. 
`<app-root>srophe</app-root>`
8. Application data root
Path to the eXist repository holding the TEI records. 
`<data-root>srophe-data</data-root>`
9. Base URI used by TEI records _[optional] _
If not using URI’s you should configure the app to use document paths. See below.
`<base_uri>http://syriaca.org/</base_uri>`
10. Path to ODD file. _[optional] _
The ODD file can be used in XSLT or XQuery transformations to output controlled values. Path to the ODD file should be relative to app-root, or a full path including ‘http’ if the odd file is hosted elsewhere. 
`<odd>/documentation/syriaca-tei-main.odd</odd>`
11. Document ID 
How to retrieve TEI records.
`<document-ids type="idno">tei:teiHeader/tei:fileDesc/tei:publicationStmt/tei:idno[@type='URL']</document-ids>`
12. Map rendering for records with coordinates (coordinates in `tei:location/tei:geo`) 
Choose between Google or Leafletjs. By adding `@selected=’true’`. If using Google maps you will need to obtain a developer key. You can add your developer key to your access-config.xml file. See more about the access-config.xml
`<maps>`
       `<option>google</option>`
       `<option selected="true">leaflet</option>`
`</maps>`
13. Javascript Keyboard can be used to display keyboards in other languages. If adding additional keyboards you will need to add the link to the appropriate JavaScript file to the HTML header of  `[$app-root/templates/page.html](https://github.com/srophe/srophe/blob/master/templates/page.html#L28)` (see `[$app-root/resources/keyboard](https://github.com/srophe/srophe/tree/master/resources/keyboard)` for additional keyboard options)
`<keyboard-options>`
   `<option id="syriac-phonetic">Syriac Phonetic</option>`
   `<option id="syriac-standard">Syriac Standard</option>`
   `<option id="ms-Arabic (101)">Arabic Mod. Standard</option>`
   `<option id="qwerty">English QWERTY</option>`
   `<option id="ms-Greek">Greek Mod. Standard</option>`
   `<option id="ms-Russian">Russian Mod. Standard</option>`
`</keyboard-options>`
14. Configure sub-collections _[optional] _
* @name - Short name used in html pages to reference the collection/module name
* @collection-URI - Series id used in the TEI biblScope/idno
* @record-URI-pattern - URI for building links to the record views
* @app-root - Folder name for the sub-collection
* @data-root - Folder in the data application to use as a filter. 
   
`  <collections>            `
     `<collection name="places" title="The Syriac Gazetteer" app-root="geo" data-root="places" record-URI-pattern="http://syriaca.org/place/"/>`
  `</collections>`

