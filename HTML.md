# Chapitre 2 : HTML

## Historique

Création en 1991 de l’HTML 1.0 par.
HTML 3.2 est la première version standardisée par W3C
L’HTML 4.01 (1997) est la plus connue, elle est la première à implémenter des feuilles de styles CSS. HTML 5 à été développé par des companies influentes, et non par le W3C, qui à abandonné suite à XHTML 2.0.

## html 5

Voir le tableau periodique des élements[^tableauPeriodique].

HTML 5.0 apporte de nombreuses modifications :
- Nouveaux élément (balises) sémantiques
>    - Élimination de certains éléments
>    - Adaptation de certains éléments
>    - Enrichissement des éléments de formulaires
>    - Spécification des algorithmes pour parser les documents HTML
>    - Intégration des contenus audio et vidéo
>    - Définition des règles pour la structure schématique d’un document (outline)

- définitions de nouvelles API
    - **web sockets**
    - cache d’application
    - persistance coté client :  `localStorage()`[^localStorage], `sessionStorage()`[^sessionStorage]
    - weblGL -> liens avec openGL

Beaucoup d’élements on été éliminés :

- des elements de style (même strike ?)
- des balises redondantes comme `<applet>` ou `<acronym>` (remplacée par `abbr`)

D’autres ont été adaptés :

- `<small>` veut dire « small print »
- ...

Pour une balise ne contenant pas de texte, les 3 écritures suivantes sont possible

```html5
<br>
<br></br>
<br/>
```

Il existe differents types de balises, comme les balises de métadonnées, etc...
> - Métadonnées (données sur le document qui ne sont pas du contenu informatif)
> -  Flux normal (contient du texte ou d’autres éléments)
> -  Balise « sectionnante » (déclenche une nouvelle section)
> -  Balise d’en-tête
> -  Balise intraphrastique (utilisée à l’intérieur d’un paragraphe) – On utilisera aussi le terme en-ligne, puisqu’elle sont disposées en ligne
> -  Contenu incorporé (utilisant un autre langage)
> -  Contenu interactif (pour les formulaires)

Certaines balises n’acceptent pas d’autres balises à l’interieur. `p>p` est interdit par exemple.

Un élement peut contenir une multitude d’attributs[^aideMemoire].

## Élements sémantiques

La structure d’un document est accessible avec
- `<section>`
- `<nav>`
- `<article>` — **indépendant du reste**, peut être facilement transferé dans une autre page
- `<aside>` — à coté, comme la pub ou les infos sur l’auteur..
- `<header>`
- `<footer>`

Pour choisir l’élément courant de navigation à utiliser, on peut se référer à [ce tableau](http://html5doctor.com/downloads/h5d-sectioning-flowchart.pdf).

L’élement output à été ajouté, et beaucoup de **validations syntaxiques** sont integrées directement à l’html.

Difference entre `<meter>` et `<progress>` : le premier est fixé et ne peut pas évoluer.

### balises sectionnantes

Les balises `<section>`, `<aside>`, .. , sont des balises sectionnantes. Deux balises `<hi>` de même hauteur à la suite créent une nouvelle section. Lorsqu’on crée une section, celle-ci est une sous-section du parent. Il est possible d’**avoir une section sans titre**, elle sera quand même prise en compte dans le sectionnement.

#### Exemple

```html
<!doctype html>
<title>Allo!</title>
<body>
  <h1>Section principale</h1>
  <article>
    <h2>Un article</h2>
    <h1>Bonjour</h1>
    <section>
      <p>Vous allez bien?<p>
      </section>
      <section>
        <h4>Une sous-section</h4>
      </section>
    </article>
    <h5>Une autre sous-section!</h5>
</body>
```

> 1. Section principale
>     1. Un article
>     2. Bonjour
>         1. _sans titre_
>         2. Une sous-section
>     3. Une autre sous-section!

### Élements `<div>` et `<span>`

div est affiché en bloc et span est affiché inline. Ces balises **ne sont pas sectionnantes**

### Formulaires

Les éléments les plus importants :

balise | attribut | description
------ | -------- | -------------
form   | method   | permet de specifier la méthode HTTP
input  | type     | type du contenu, peut aussi être `submit`
input  | name     | nom du champ
input  | required |
input  | pattern  | Validation syntaxique, _ex:_ `pattern="\([0-9]{3}\)[0-9]{3}-[0-9]{4}"`
input  | oninput  | permet une validation syntaxique par exemple.

HTML5 permet une validation automatique, personnalisable.

## Conclusion

[^aideMemoire]: Un aide-mémoire très complet est disponible sur [moodle](https://moodle.polymtl.ca/pluginfile.php/248294/mod_resource/content/3/aidememoire.pdf)

[^localStorage]: Voir l’[exemple de vuejs](https://github.com/vuejs/vue/blob/dev/examples/todomvc/js/store.js).

[^sessionStorage]: Stockage en session, voir [documentation mdn](https://developer.mozilla.org/en-US/docs/Web/API/Window/sessionStorage).

[^tableauPeriodique]: Le tableau periodique des élements html 5 est disponible [ici](https://madebymike.com.au/html5-periodic-table/)
