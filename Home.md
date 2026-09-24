# MaliLang 🇲🇱 - Langage de programmation en Bambara

**Premier langage de programmation malien avec des mots-clés en Bamanankan** (`faleden`, `sebeni`, `ni`...)
Créé par **Massire Kamara**.

![npm version](https://img.shields.io/npm/v/malilang1)
![GitHub stars](https://img.shields.io/github/stars/Massire17/malilang)

---

## Documentation Officielle — MaliLang

Un langage simple, expressif et culturel, basé sur des mots bambara et conçu pour apprendre à programmer facilement.

## Introduction

MaliLang est un langage interprété basé sur JavaScript, utilisant des mots-clés inspirés des langues du Mali. Il vise à rendre la programmation plus accessible, expressive et culturelle.

## Installation

### Installation globale (NPM)

```bash
npm install -g malilang1
```

Puis, dans VS Code, vous pouvez installer l'extension **MaliLang**.

### Lancer un programme MaliLang

Créer un fichier :

```
script.mli
```

Exécuter :

```bash
malilang run script.mli
```

## Structure du projet

```
malilang/
├── lexer.js
├── parser.js
├── interpreter.js
├── keywords.json
└── malilang.js
```

## Mots-clés MaliLang

| Bambara     | Description        | JS            |
|-------------|---------------------|---------------|
| faleden     | variable             | let           |
| sebeni      | afficher             | console.log   |
| ni          | si                   | if            |
| noteni      | sinon si             | else if       |
| note        | sinon                | else          |
| kamasoro    | tant que             | while         |
| koson       | boucle for           | for           |
| fole        | foreach              | foreach       |
| kono        | dans                 | in            |
| barakunda   | fonction             | function      |
| segini      | retourner            | return        |
| kilasi      | classe               | class         |
| bora        | héritage             | extends       |
| jolikaila   | constructeur         | constructor   |
| nin         | ceci                 | this          |
| ba          | parent               | super         |
| sugandi     | switch               | switch        |
| gnenata     | cas                  | case          |
| folo        | défaut               | default       |
| karali      | break                | break         |
| kura        | nouveau              | new           |
| fu          | null                 | null          |
| sebe        | vrai                 | true          |
| nkalo       | faux                 | false         |
| kalani      | entrée utilisateur   | input         |
| na          | importer             | import        |
| kake        | afficher             | console.log   |
| korobo      | try                  | try           |
| fili        | catch                | catch         |
| kunkurun    | interface            | interface     |
| tara        | implements           | implements    |
| benka       | interface            | interface     |

## Variables

```
faleden x = 10
faleden nom = "Papin"
```

## Affichage

```
sebeni "Bonjour"
sebeni 10 + 20
```

## Entrée utilisateur

```
faleden nom = kalani("Votre nom : ")
sebeni "Bienvenue " + nom
```

## Conditions

```
ni age >= 18 {
    sebeni "Adulte"
} noteni age >= 13 {
    sebeni "Ado"
} note {
    sebeni "Enfant"
}
```

## Boucles

### While

```
faleden i = 0

kamasoro i < 5 {
    sebeni i
    i = i + 1
}
```

### For

```
faleden i = 0
koson i = 0; i < 5; i = i + 1 : {
    sebeni i
}
```

### Foreach

```
faleden lisi = [10, 20, 30]

fole item kono lisi {
    sebeni item
}
```

## Fonctions

```
barakunda somme(a, b) {
    segini a + b
}

sebeni somme(4, 5)
```

## Tableaux

```
faleden l = [1, 2, 3]
sebeni l[0]
```

## Classes

```
kilasi Person {
    jolikaila(nom, age) {
        nin.nom = nom
        nin.age = age
    }

    saluer() {
        sebeni "Bonjour, je suis " + nin.nom
    }
}
```

## Héritage

```
kilasi Animal {
    parler() {
        sebeni "L'animal fait un son"
    }
}

kilasi Chien bora Animal {
    parler() {
        ba.parler()
        sebeni "Wouf!"
    }
}
```

## Interface

```
benka AnimalActions {
    parler()
    info()
}
```

## Implémentation d'interface

```
kunkurun kilasi Animal tara AnimalActions {

    jolikaila(nom) {
        nin.nom = nom
    }

    parler() {
        sebeni "Wouf!"
    }

    info() {
        sebeni "Animal : " + nin.nom
    }
}
```

## Importation

```
na "utils.mli"
```

## Try/catch

```
korobo {
    sebeni "=== Test adoption ==="

    faleden c = kura Chien("Rex")
    c.parler()
    c.info()

    faleden m = kura Chat("Mimi")
    m.parler()

    // adoption invalide
    faleden x = kura Chien("")

} fili(err) {
    sebeni "Erreur détectée : " + err
}
```

## Exemple complet

```
sebeni "=== Programme MaliLang ==="

faleden nom = kalani("Ton nom : ")
sebeni "Bonjour " + nom

faleden age = kalani("Ton âge : ")

ni age >= 18 {
    sebeni "Tu es adulte"
} note {
    sebeni "Tu es mineur"
}

faleden nums = [1, 2, 3, 4]

fole n kono nums {
    sebeni "Numéro : " + n
}

benka AnimalActions {
    parler()
    info()
}

kunkurun kilasi Animal tara AnimalActions {

    jolikaila(nom) {
        ni (nom == "") {
            kake "Nom invalide pour l'animal"
        }
        nin.nom = nom
    }

    parler() {
        sebeni "Animal : Parle"
    }
    info() {
        sebeni "Animal : " + nin.nom
    }
}

kilasi Chien bora Animal {
    parler() {
        sebeni nin.nom + " dit : Wouf !"
    }
}

kilasi Chat bora Animal {
    parler() {
        sebeni nin.nom + " dit : Miaou !"
    }
}

korobo {
    sebeni "=== Test adoption ==="

    faleden c = kura Chien("Rex")
    c.parler()
    c.info()

    faleden m = kura Chat("Mimi")
    m.parler()

    // adoption invalide
    faleden x = kura Chien("")

} fili(err) {
    sebeni "Erreur détectée : " + err
}
```

