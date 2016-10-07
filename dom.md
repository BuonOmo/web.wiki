# DOM

## Elements

Script chargé en differé
: `defer` ou `async`

arbre DOM
: représentation des elements du DOM sous leur arborescence (page 5)

`.childNode` vs `.children`
: children renvoi les **elements enfants** alors que childNode renvoi les **nœuds enfants**, il est donc plus global que le premier, et renvoi en plus par exemple les elements de texte
  ```js
  document.getElementById('test').childNodes
  /*
  [
    "Les sites Moodle et MoodleQuiz risquent d'être fermés ",
    <strong>​un dimanche par mois​</strong>​,
    " pour des raisons de maintenance ", <br>​, <strong>​(2 h à 6   h)​</strong>​,
    "."
  ]
  */
  document.getElementById('test').children
  /*
  [
    <strong>​un dimanche par mois​</strong>​,
    <br>​,
    <strong>​(2 h à 6 h)​</strong>​
  ]
  */
  ```

dataset
: tous les elements contenus dans les balises `data-*`
  ```html
  <div id="test" data-bonjour="hello" data-bonjour-foo="bar"></div>
  ```

  ```js
  document.getElementById('test').dataset
  // => DOMStringMap {bonjour: "hello", bonjourFoo: "bar"}
  ```

## Evenements

Propriéts :
- bubbles (indique la propagation)
- target (l’elements en lui même)
- type (nom de l’event)

`event.preventDefault`
