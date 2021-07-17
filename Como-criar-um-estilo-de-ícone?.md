Pensando em facilitar a customização do projeto foi desenvolvida a funcionalidade que permite a criação de ícones personalizados de forma mais fácil e sem integração direta com o código do projeto.

Toda a funcionalidade está concentrada no arquivo <code>icons.json</code> localizado em <code>./resources/icons/</code>.

Veja mais detalhes sobre a estrutura de JSON [aqui](https://www.w3schools.com/js/js_json_syntax.asp).

O arquivo contém 3 nós principais, sendo eles **names**, **hostgroups** e **styles**, nesse momento iremos focar no nó chamado **styles**, é esse nó que contém a definição dos estilos, todas as chaves contidas nesse nó representam o nome de um estilo, por padrão esses são os estilos que já vem definidos: 
marker_retro, marker_shadow, marker_border, wifi_border_dark, wifi_border_light, router_border_dark, router_border_light.

Todos eles seguem um mesmo **padrão de definição**, para que sejam válidos.

## Básico

### Definição
Para criar um novo estilo é necessário que seja criado um novo nó dentro de 'styles' seguindo esse formato:

```js
"NOVO_ESTILO": {
    "grey": {
        "iconUrl": "URL_DA_IMAGEM",
        "iconSize": [LARGURA, ALTURA]
    },
    "green": {
        "iconUrl": "URL_DA_IMAGEM",
        "iconSize": [LARGURA, ALTURA]
    },
    "yellow": {
        "iconUrl": "URL_DA_IMAGEM",
        "iconSize": [LARGURA, ALTURA]
    },
    "orange": {
        "iconUrl": "URL_DA_IMAGEM",
        "iconSize": [LARGURA, ALTURA]
    },
    "red": {
        "iconUrl": "URL_DA_IMAGEM",
        "iconSize": [LARGURA, ALTURA]
    }
},
```

Sempre deve iniciar pelo nome do estilo (é encorajado o uso do padrão [snake case](https://en.wikipedia.org/wiki/Snake_case)) e em seguida a definição de todas as cores, cada cor representa um status:
* Cinza = Desconhecido;
* Verde = Up;
* Amarelo = Aviso;
* Laranja = Critico;
* Vermelho = Down;

Todas as cores devem ser definidas, para que o estilo funcione corretamente.

### URL da imagem
Por padrão o projeto assume que as imagens estão contidas em uma pasta dentro de <code>./resources/icons/styles/</code>, é recomendado que dentro dessa pasta seja criada uma nova pasta com o nome do estilo e que seus ícones sejam agrupados dentro dela, dessa forma a URL a ser informada no JSON deve ser o caminho relativo a partir da pasta <code>./resources/icons/styles/</code>, sendo assim quando:
```
"iconURL": "new_style/Grey.png",
```
Então a URL completa gerada será: **./resources/icons/styles/new_style/Grey.png**

### Uso

Uma vez essa definição tendo sido concluída com sucesso* basta informar o nome do novo estilo no arquivo de configuração.

```PHP
'default_icon_style' => "NOVO_ESTILO",
```

<sup>* Nesse site [jsonformatter](https://jsonformatter.curiousconcept.com/) você pode verificar se o arquivo permanece um JSON válido após as modificações!</sup>

## Avançado
### Parâmetros adicionais 
Por padrão tendo a largura e comprimento (iconSize) o projeto automaticamente calculara as informações relativas ao alinhamento do ícone (iconAnchor) e posição do pop-up (popupAnchor) seguindo essas regras:
* Alinhamento do ícone (iconAnchor): **[LARGURA/2, (ALTURA-1)]**, dessa forma o ícone se posiciona acima do ponto definido no mapa;
* Posição do pop-up (popupAnchor): **[0, -(ALTURA-1)]**, esse parâmetro parte do ponto definido no alinhamento do ícone, dessa forma o pop-up se posiciona acima do ícone;

Mas se necessário você pode sobrescrever essas definições, bastando somente adicionar os parâmetros dentro da definição de cada cor.

Enquanto os valores padrões gerados para quando somente definido iconSize:
```
"NOVO_ESTILO": {
    "grey": {
        "iconUrl": "new_style/Green.png",
        "iconSize": [29, 43]
    },
    ...
```
Seriam, para **iconAnchor** = [14, 44] e **popupAnchor** = [0, -44];

Para sobrescrever bastaria definir esses parâmetros dentro do no da cor, dessa forma:
```
"NOVO_ESTILO": {
    "grey": {
        "iconUrl": "new_style/Green.png",
        "iconSize": [29, 43],
        "iconAnchor": [20, 40],
        "popupAnchor": [0, -5]
    },
    ...
```

Isso levaria a sobrescrita dos valores padrões pré-calculados e os informados seriam utilizados!

### Os outros nós

Atualmente dentro de <code>icons.js</code> além de **styles** existem outros dois nós principais, chamados **names** e **hostgroups** esses nós ainda não possuem a funcionalidade desenvolvida e foram mantidos para preservar a estrutura do arquivo, mas o uso dos mesmos se dará no futuro, para criação de pré definições de ícones dinâmicos baseados no nome e hostgroup dos hosts, viabilizando uma forma centralizada e facilitada de usar vários estilos de ícones ao mesmo tempo!

A previsão é que essa funcionalidade esteja disponível na versão 2.0.1.

***

_João Carlos._

[See here](https://github.com/jocafamaka/nagmapReborn/wiki/How-to-create-an-icon-style%3F) in English.