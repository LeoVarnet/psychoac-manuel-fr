
```{warning}
Page en cours de construction
```

# Intégration des indices acoustiques

La reconnaissance des phonèmes repose sur le mécanisme de perception catégorielle qui subdivise l'espace acoustique en régions correspondant aux différentes voyelles et consonnes. Néanmoins, si ces régions se superposent largement, le processus de classification est voué à l'échec. De fait, notre exploration des spectrogrammes de nombreux enregistrements de parole (phonétique acoustique) a mis en lumière un **manque d'invariance** flagrant, par exemple lorsque les voyelles sont représentées en fonction de leurs formants F1 et F2. Dès lors, une question se pose : qu'est-ce qui permet à notre cerveau de décoder sans effort des sons de parole pourtant si variables ?

On a vu au chapitre 3 que la perception d’attributs perceptifs simples repose sur l'intégration d'indices, c'est à dire la combinaison de différentes informations en un seul et même percept. Ainsi, la sonie d'un son complexe correspond à la somme des sonies mesurées indépendamment par chaque filtre auditif ; la hauteur d'un son dépend à la fois de sa fréquence fondamentale, de ses harmoniques, et de sa périodicité ; sa localisation spatiale, quant à elle, combine ITD, ILD, filtrage par le pavillon de l'oreille, etc... On peut donc légitimement se demander si la perception des phonèmes obéit au même principe.

## Approche par filtrage, II 

Nous avons rencontré un premier élément de réponse dans la partie précédente. Les expériences par filtrage passe-haut et passe-bas nous ont permis de montrer que la zone autour de 1500 Hz (correspondant au formant F2) joue un rôle essentiel dans la compréhension de "ba" car l'intelligibilité chute rapidement lorsque cette région fréquentielle est supprimée par filtrage passe-haut ou passe-bas. Néanmoins, un examen plus attentif de la ({numref}`LiMenonAllen1.png`) indique que l'intelligibilité ne suit pas un profil "tout ou rien" : la syllabe "ba" demeure identifiable avec des scores d'environ 20% (c'est-à-dire supérieurs au hasard) lorsque toutes les fréquences supérieures à 1100 Hz sont supprimées (filtrage passe-bas à 1100 Hz), ou lorsque toutes les fréquences inférieures à 2000 Hz sont supprimées (filtrage passe-haut à 2000 Hz). Or ces deux signaux filtrés passe-haut ou passe-bas ne partagent aucune fréquence commune. Ceci suggère qu'il existe au moins deux indices redondants permettant à notre cerveau de reconnaître la syllabe "ba", l'un en dessous de 1100 Hz, l'autre au dessus de 2000 Hz.

Fletcher poursuivit méthodiquement cette approche, montrant tout d'abord que le pourcentage d'erreurs d'identification *e* d'un enregistrement de syllabe pouvait être prédit simplement à partir du taux d'erreurs *e_PB* obtenu pour ce signal filtré en dessous d'une fréquence quelconque fc et du taux d'erreurs *e_PH* pour un filtrage au dessus de cette même fréquence fc : le taux d'erreur total est simplement le produit des taux d'erreurs pour les signaux basse-fréquence et haute fréquence, quel que soit la fréquence fc, soit

*e = e_PB x e_PH*

Il généralisa ensuite cette formule à des signaux filtrés dans 20 bandes de fréquence disjointes, b1 à b20 : 

*e = e_b1 x e_b2 x ... e_b20*

Ceci suggère que les bandes sont traitées de façon indépendantes par le système auditif, qui extrait en parallèle les indices acoustiques contenus dans chacune, puis les combine pour identifier la syllabe.

Finalement, Fletcher montra qu'il est possible de définir ces 20 bandes de fréquences de façon à ce qu'elles contribuent de façon égale à la compréhension (*e_b1 = e_b2 = ... e_b20*) en suivant l'échelle ERB (chapitre 3). Ainsi notre modèle du système périphérique n'est-il pas uniquement informatif pour la perception des attributs auditifs, mais également pour la compréhension des sons de parole. De la même façon que la sonie d'un son complexe est calculée comme la somme des sonies dans chaque bande critique, l'identification des phonèmes procède par intégration des indices acoustiques détectés dans chaque bande critique. Nous examinerons plus loin l'identité de ces indices.

## Approche par *gating*

Les indices acoustiques redondants se distribuent sur différentes bandes de frequence, mais également sur différents segments temporels. En 1987, Paul Warren et William Marslen-Wilson mirent en évidence ce phénomène au moyen d'une approche appelée *gating*. 

L'expérience consiste à faire écouter seulement certains segments des sons de parole. Les deux chercheurs choisirent une paire de mots anglais différant uniquement par leur consonne finale : *scoop* et *scoot*. Puis ils supprimèrent la fin du son, segment par segment, jusqu'à ce qu'il ne reste plus que le début ("scoo...", "sc...").

[Warren & Marslen-Wilson, 1987]

Stimuli : paires de mots différant seulement par leur consonne finale (p.ex. « bagarre » et « bagage »), avec troncation de la fin du son
Méthode des stimuli constants sur la durée du son tronqué + paradigme yes/no + tâche de catégorisation


<audio controls>
  <source src="https://github.com/LeoVarnet/psychoac-manuel-fr/raw/refs/heads/main/lecture/phonetique_experimentale/ba_continuum_LP.wav" type="audio/wav">
</audio>

```{figure} Continua_7.png
---
name: Continua_7.png
alt: XXXXX
width: 100%
align: center
---
*Continuum de parole tronquée. Le dernier stimulus correspond au son complet "a?a" (avec "?" une consonne à identifier). Les autres stimuli sont composés en retirant un segment de plus en plus long de la fin du son, par pas de 25 ms.*
```



```{figure} Warren1987.png
---
name: Warren1987.png
alt: XXXXX
width: 100%
align: center
---
*.*
```

## Images de Classification Auditives

L’Image de Classification, une nouvelle méthode psychophysique développée à partir des années 2000 [Murray, 2011]
… et adaptée récemment à la modalité auditive [Varnet et al., 2013]
Un moyen de visualiser directement les 
indices acoustiques auxquels les 
participant·e·s prêtent attention pour 
catégoriser les phonèmes, au moyen de 
stimuli de parole naturelle présentés 
dans le bruit, au seuil de catégorisation
à 70%.

Application à une tâche de catégorisation /aba/-/ada/ (paradigme yes/no)
D’après ce que nous avons vu dans la partie précédente, la transition de F2 joue un rôle important pour cette tâche.


```{figure} ACI_1.png
---
name: ACI_1.png
alt: XXXXX
width: 100%
align: center
---
*.*
```

L’Image de Classification Auditive révèle les régions temps-fréquence utilisées pour réaliser la tâche (zones rouges et bleues)… c’est à dire la position des indices acoustiques.


```{figure} ACI_2.png
---
name: ACI_2.png
alt: XXXXX
width: 100%
align: center
---
*.*
```


Confirme que l’attaque du F2 est un indice pour catégoriser /b/-/d/.
Trois indices supplémentaires ! (notamment un indice de coarticulation sur la voyelle initiale)

Multiplicité des indices acoustiques

Le problème du manque d’invariance (partiellement) résolu : pour identifier les phonèmes de façon univoque, le système auditif se base sur de multiples indices acoustiques.
Du fait de la coarticulation, ces indices dépassent les frontières du phonème lui-même. 

(en fait, sans ce phénomène de tuilage de l’information il serait impossible d’obtenir un débit de parole naturel de 15 phonème/s)

## Perception multimodale
[McGurk & MacDonald, 1976]

Effet McGurk: influence de la vision sur l'audition lors de la perception de parole

<video width="620" controls>
  <source src="https://github.com/LeoVarnet/psychoac-manuel-fr/raw/refs/heads/main/lecture/phonetique_experimentale/McGurk.mp4" type="video/mp4">
</video>

<video width="620" controls>
  <source src="https://github.com/LeoVarnet/psychoac-manuel-fr/raw/refs/heads/main/lecture/phonetique_experimentale/McGurk2.mp4" type="video/mp4">
</video>


Stimulus : son /ba/ + vidéo /ga/ (et autres combinaisons)
Méthode : mesure de performance
Tâche : intelligibilité (ou catégorisation ba/da/ga)
Pas de dimension ni de paradigme

Although the consonant formant patterns exhibit massive context-dependence, the 3-D space shows three configurations that do not overlap. The point is this: If other dimensions were also considered (spectral dynamics, aspects of the burst spectra etc), we would expect even better separability. Owing to the large coarticulation effects there are no absolute invariants. However, the phonetic correlates of the three stop categories are nevertheless distinct. They meet the condition of "sufficient contrast". (Lidblom)

Stimulus : son /ba/ + vidéo /ga/ (et autres combinaisons)
Méthode : mesure de performance
Tâche : intelligibilité (ou catégorisation ba/da/ga)
Pas de dimension ni de paradigme
