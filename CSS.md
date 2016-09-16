# Cascading Style Sheets

```css
selecteur, ..., selecteur {
  attribut: valeur;
}
```

## sigles rares

`b ~ a`
: a est précédé de b

`b + a`
: a est juste après b

## Pseudo elements

- `::first-letter`
- `::before`
- `::after`

## Pseudo classes

`a:last-child`
: a **est** le dernier fils

## types

em
: taille de la police

ex
: taille du x de la police

px
: pixel

pt, in
: taille absolue (point, inch..)


## Specificité

**La spécificité prime toujours, avant l’ordre. À spécificité égale, le dernier élément ajouté prime.**

Elle se note ABCD, avec :
- A -> 1 si inline / 0 sinon
- B -> nombre d’identicateurs (id) dans le selecteur
- C -> nombre de classes, attributs et pseudo-classes apparaissant dans le sélecteur
- D ->  nombre d’éléments et pseudo-éléments apparaissant dans
le sélecteur
