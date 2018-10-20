To use the Mapbox styles you must be using the Leaflet API:
```PHP
$nagMapR_MapAPI = 1;
```

---

1. You must register and confirm your e-mail on the [Mapbox website](https://www.mapbox.com/signup/).

2. After confirming your email, access the [studio page](https://www.mapbox.com/studio/).

3. On the studio page, in the styles area you can create a new style based on an existing one.

    * Select the 'More options' option:

<kbd>
  <img src="https://i.imgur.com/XD634oI.png">
</kbd>

<sup>Mapbox Studio Page</sup>
 

4. In the panel that opens select the style you want to use as the base:

<kbd>
  <img src="https://i.imgur.com/Ui0JZdy.png">
</kbd>

<sup>Mapbox Studio Page</sup>

5. On the editing page:
    * Make the desired changes.
    * When you finish select pusbish.

<kbd>
  <img src="https://i.imgur.com/A4tjRjX.png">
</kbd>

<sup>Style editing page</sup>

6. In the panel that opens select the desired option:
    * I always recommend using 'Publish as new', because sometimes the changes end up having no effect on existing styles.
<kbd>
  <img src="https://i.imgur.com/1s24eeN.png">
</kbd>

<sup>Style editing page</sup>

7. In the panel that opens, select the following options:
    * Select the tab: Use;
    * Then the option: Third party;
    * Then select: CARTO;
    * Copy the generated link;
<kbd>
  <img src="https://i.imgur.com/cCn35OC.png">
</kbd>

<sup>Style editing page</sup>

8. The copied link must be informed in the style variable:
```PHP
$nagMapR_LeafletStyle = 'https://api.mapbox.com/styles/v1/***/***/tiles/256/{z}/{x}/{y}@2x?access_token=***'
```

***

_João Carlos._

[Veja aqui](https://github.com/jocafamaka/nagmapReborn/wiki/Como-usar-o-estilos-do-Mapbox-no-Leaflet%3F) em Português.