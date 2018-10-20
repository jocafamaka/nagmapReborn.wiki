Para utilizar os estilos do Mapbox você deve estar utilizando a API do Leaflet:
```PHP
$nagMapR_MapAPI = 1;
```
---

1. Você deve se cadastrar e confirmar o seu e-mail no site do [Mapbox](https://www.mapbox.com/signup/).

2. Depois de confirmar seu e-mail, acesse a página do [studio](https://www.mapbox.com/studio/).

3. Na página do estúdio, na área de estilos você pode criar um novo estilo baseado em um existente.

    * Selecione a opção 'More options':
<kbd>
  <img src="https://i.imgur.com/XD634oI.png">
</kbd>

<sup>Mapbox Studio</sup>

4. No painel que se abre selecione o estilo que deseja usar de base:
<kbd>
  <img src="https://i.imgur.com/Ui0JZdy.png">
</kbd>

<sup>Mapbox Studio</sup>

5. Na página de edição:
    * Faça as alterações desejadas.
    * Ao finalizar selecione pusbish.
<kbd>
  <img src="https://i.imgur.com/A4tjRjX.png">
</kbd>

<sup>Página de edição de estilo</sup>

6. No painel que se abre selecione a opção desejada:
    * Recomendo sempre usar a 'Publish as new', pois, as vezes as alterações acabam não fazendo efeito em estilos existentes.

<kbd>
  <img src="https://i.imgur.com/1s24eeN.png">
</kbd>

<sup>Página de edição de estilo</sup>

7. No painel que se abre selecione as seguintes opções:
    * Selecione a tab: Use;
    * Depois a opção: Third party;
    * Então selecione: CARTO; 
    * Copie o link gerado;
<kbd>
  <img src="https://i.imgur.com/cCn35OC.png">
</kbd>

<sup>Página de edição de estilo</sup>

8. O link copiado deve ser informado na variavél de estilos:
```PHP
$nagMapR_LeafletStyle = 'https://api.mapbox.com/styles/v1/***/***/tiles/256/{z}/{x}/{y}@2x?access_token=***'
```

***

_João Carlos._

[See here](https://github.com/jocafamaka/nagmapReborn/wiki/How-to-use-the-Mapbox-styles-on-Leaflet%3F) in English.