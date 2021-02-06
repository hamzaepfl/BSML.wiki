
# [Building](https://github.com/hamzaepfl/BSML/tree/main/Historical%20buildings%20-%20Switzerland/Ritttergasse11Basel) characteristics

## 3D street view

**Geolocation**: 47°33'20.7"N, 7°35'36.5"E

[[https://github.com/hamzaepfl/BSML/blob/main/Historical%20buildings%20-%20Switzerland/Ritttergasse11Basel/Streetview.png|alt=StreetView]]

## [General characteristics*](https://github.com/hamzaepfl/BSML/tree/main/Historical%20buildings%20-%20Switzerland/Ritttergasse11Basel/SurveyData)

* Address: Rittergasse 11, Basel Switzerland
* Office building, commercial and administrative usage
* Year of construction: 1901
* Number of storeys: 3 without counting basement and attic
* Construction volume: 7098 m3
* Floor boundary area: 340  m2
* Floor average net area: 280 m2
* Assured value: 8 mio CHF

`*` Source: Kanton Basel-Stadt

## Structural characteristics

* Massive stone masonry shell (exterior and some interior walls)
* Timber floor
* Pitched roof 
* More massive stone masonry wall foundations 

## [BIM model](https://github.com/hamzaepfl/BSML/tree/main/Historical%20buildings%20-%20Switzerland/Ritttergasse11Basel/BIM)

[[https://github.com/hamzaepfl/BSML/blob/main/Historical%20buildings%20-%20Switzerland/Ritttergasse11Basel/BIM%7B3D%7D.jpg|alt=BIM]]

BIM model of the structure up to LOD 300 according to [BIM Forum](https://bimforum.org/lod/) specifications, and based on the survey 2D drawings. Stairs have not been included in the structural model. The roof is modeled as an architectural element (without dormers), its superstructure has not been modeled due to a lack of information on it. All openings have been approximated to be rectangular. Timber joists supporting the wood sheeting making the floor slabs were made spanning toward the shorter direction, their section and spacing have been hypothesized following woodwork standards (more info in the *report).

## [EFM model](https://github.com/hamzaepfl/BSML/tree/main/Historical%20buildings%20-%20Switzerland/Ritttergasse11Basel/FEM)

[[https://github.com/hamzaepfl/BSML/blob/main/Historical%20buildings%20-%20Switzerland/Ritttergasse11Basel/EFM-Isometric.png|alt=EFM]]

Equivalent frame model created by Ivana Bozulic, based on the state of the art [macro element](https://github.com/eesd-epfl/OpenSees/wiki) formulation*. The discretization of elements has been generated using Francesco Vanin's  tool (SAMUEL**) for analyzing the seismic behavior of unreinforced masonry structures.

`*` Source: Macro-element: Vanin F, Penna A, Beyer K (2019) "A three-dimensional macro-element for modelling of the in-plane and out-of-plane response of masonry walls,"  
`**` Structural Analysis of Masonry Under Earthquake Loading, the software in not yet publicly available.