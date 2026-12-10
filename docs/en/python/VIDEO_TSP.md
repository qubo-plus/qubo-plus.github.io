---
last_modified: 2026-12-10
layout: default
nav_exclude: true
title: "Video: The Traveling Salesman Problem"
description: "The chapters of the video \"QUBO++ Case Study: The Traveling Salesman Problem (Python)\", with the programs and outputs shown in it."
lang: en
hreflang_alt: "ja/python/VIDEO_TSP"
hreflang_lang: "ja"
video: tsp
---

# Video: The Traveling Salesman Problem (Python)

This is a guide to the video "QUBO++ Case Study: The Traveling Salesman Problem (Python)".
For each chapter, it summarizes the main points, the programs and outputs shown in the video, and links to the pages with detailed explanations.
Click "▶ Play the video from …" to play the video from that scene.

{% include video_embed.html slug="tsp" %}

In this video:

- A 0-1 variable $x_{i,j}$ for each move between two cities, with the tour length linear in $x$
- The tour condition as one term, the structural constraint `qbpp.cycle(x)` (no expressions are needed to prevent subtours)
- Finding the shortest tour of the 47 prefectural capitals of Japan with EasySolver
- Fixing one move with `qbpp.replace` to find the shortest path that starts in Tokyo and ends in Osaka
- Adding a dummy city at distance 0 to find the shortest path whose first and last cities are not fixed
- Getting a tour of the known optimum for pr1002, the 1002-city problem of TSPLIB

Back to the list of [videos (case studies)](../VIDEO_CASE_STUDIES)

## Introduction

{% include video_seek.html t="0:00" %}

- The traveling salesman problem asks for the shortest tour that visits every city once and returns to the start. It is also called the TSP, from its initials.
- In QUBO++, the tour condition is one term, `qbpp.cycle`.

## The Traveling Salesman Problem

{% include video_seek.html t="0:36" %}

- The example is the 47 prefectural capitals of Japan, from Sapporo to Naha. A salesman leaves a city, visits every city exactly once, and finally returns to the starting city. Such a round trip is called a tour.
- The distance between two cities is the shortest way along the surface of the Earth, rounded to an integer in km. For example, Tokyo and Osaka are 398 km apart.
- The length of a tour is the sum of the distances between consecutive cities. We look for a tour of minimum length. A tour is a loop, so its length is the same from any starting city.

## Variables and Objective

{% include video_seek.html t="1:20" %}

- Each move between two cities is a 0-1 variable: $x_{i,j}$ is 1 if the tour goes from city $i$ to city $j$, and 0 otherwise. With 47 cities, $x$ is a $47\times 47$ array (the diagonal variables, with $i=j$, are not used).
- In a tour, 47 of the $x$'s are 1: one in each row and one in each column. For example, if the tour goes from Sapporo (city 0) to Aomori (city 1), then $x_{0,1}=1$.
- With $d_{i,j}$ the distance between cities $i$ and $j$, the tour length is:

$$
\text{total} = \sum_{i\neq j} d_{i,j}\,x_{i,j}
$$

- Only the $x$'s equal to 1 add their distance, so total is the length of the tour. It is linear in $x$, and we minimize it as the objective function.

## Tour Conditions and Subtours

{% include video_seek.html t="2:09" %}

- One arrow comes into each city, and one goes out. In terms of $x$, each row and each column sums to 1.
- These conditions on the arrows are not enough. Minimizing the length with only them gives an assignment where every city has one arrow in and one out, but the arrows split into 9 loops (regional loops such as Hokkaido and north Tohoku, Kanto, and north Kyushu). A loop that covers only part of the cities is called a subtour.
- The 9 loops total 5230 km, shorter than the answer, 5668 km. With only the conditions on the arrows, an assignment with subtours wins.
- Several ways to prevent subtours are known, but conditions for subsets of cities need exponentially many subsets, and integer variables for the visiting order make the expression complicated.
- In QUBO++, it is one term, `qbpp.cycle(x)`: the arrows of $x$ form one tour that passes through every city.
- `cycle()` is a constraint without a weight, and the solver searches keeping the tour shape, for example reversing part of the tour or moving a city elsewhere.

See [Structural Constraints](STRUCTURAL) for details.

## QUBO-Only Formulation

{% include video_seek.html t="3:23" %}

- `cycle()` is a constraint handled directly by the QUBO++ solvers. To make the whole expression a quadratic polynomial (QUBO), a 0-1 variable tells which city is visited at each step, and the conditions of one city per step and one step per city are added to the expression.
- Each distance is a product of the variables of two consecutive steps, a quadratic term. With 47 cities, the objective has about 100 thousand terms.
- The program of this formulation is in "QUBO formulation of the TSP" on the page [Traveling Salesman Problem](TSP). The video continues with the formulation with `cycle()`.

## The Program

{% include video_seek.html t="3:55" %}

```python
import math
import pyqbpp as qbpp

cities = [("Sapporo", 43.0621, 141.3544), ("Aomori", 40.8220, 140.7472),
          ("Morioka", 39.7020, 141.1544), ("Sendai", 38.2681, 140.8693),
          ("Akita", 39.7198, 140.1022), ("Yamagata", 38.2554, 140.3395),
          ("Fukushima", 37.7609, 140.4734), ("Mito", 36.3658, 140.4711),
          ("Utsunomiya", 36.5550, 139.8828), ("Maebashi", 36.3894, 139.0633),
          ("Saitama", 35.8616, 139.6453), ("Chiba", 35.6073, 140.1063),
          ("Tokyo", 35.6938, 139.7033), ("Yokohama", 35.4437, 139.6381),
          ("Niigata", 37.9161, 139.0365), ("Toyama", 36.6959, 137.2136),
          ("Kanazawa", 36.5610, 136.6566), ("Fukui", 36.0640, 136.2196),
          ("Kofu", 35.6621, 138.5683), ("Nagano", 36.6485, 138.1942),
          ("Gifu", 35.4233, 136.7606), ("Shizuoka", 34.9756, 138.3826),
          ("Nagoya", 35.1814, 136.9063), ("Tsu", 34.7186, 136.5055),
          ("Otsu", 35.0178, 135.8548), ("Kyoto", 35.0116, 135.7681),
          ("Osaka", 34.6937, 135.5024), ("Kobe", 34.6894, 135.1958),
          ("Nara", 34.6852, 135.8048), ("Wakayama", 34.2305, 135.1709),
          ("Tottori", 35.5010, 134.2352), ("Matsue", 35.4681, 133.0487),
          ("Okayama", 34.6553, 133.9198), ("Hiroshima", 34.3852, 132.4552),
          ("Yamaguchi", 34.1781, 131.4737), ("Tokushima", 34.0703, 134.5549),
          ("Takamatsu", 34.3428, 134.0464), ("Matsuyama", 33.8392, 132.7655),
          ("Kochi", 33.5588, 133.5311), ("Fukuoka", 33.5901, 130.4016),
          ("Saga", 33.2635, 130.3008), ("Nagasaki", 32.7503, 129.8778),
          ("Kumamoto", 32.8031, 130.7078), ("Oita", 33.2395, 131.6092),
          ("Miyazaki", 31.9077, 131.4203), ("Kagoshima", 31.5967, 130.5573),
          ("Naha", 26.2124, 127.6791)]

n = len(cities)


def km(a, b):   # the distance along the surface of the earth
    la1, lo1, la2, lo2 = map(math.radians, a[1:] + b[1:])
    h = (math.sin((la2 - la1) / 2) ** 2
         + math.cos(la1) * math.cos(la2) * math.sin((lo2 - lo1) / 2) ** 2)
    return round(2 * 6371 * math.asin(math.sqrt(h)))


x = qbpp.var("x", shape=(n, n))
total = 0
for i in range(n):
    for j in range(n):
        if i != j:
            total += km(cities[i], cities[j]) * x[i][j]

f = total + qbpp.cycle(x)
f.simplify_as_binary()

sol = qbpp.EasySolver(f).search(time_limit=10.0)
print(f"violated = {f.cons(sol)}, total = {sol(total)}")
tour = [0]
while True:
    i = tour[-1]
    tour.append(next(j for j in range(n) if sol(x[i][j]) == 1))
    if tour[-1] == 0:
        break
print(" -> ".join(cities[i][0] for i in tour))
```

- `cities` lists the name, latitude, and longitude of each city.
- `km` gives the distance along the surface of the Earth from the latitudes and longitudes of two cities, rounded to an integer in km.
- `qbpp.var` creates `x`, an $n\times n$ array of variables. `total` is the expression for the tour length.
- A double loop goes over all pairs of cities. When $i$ and $j$ differ, it adds the distance times `x[i][j]` to `total`.
- `f` is `total` plus `qbpp.cycle(x)`. `f.simplify_as_binary()` simplifies the expression, and EasySolver, which runs on the CPU, searches for 10 seconds.
- The program prints the number of violated constraints and the tour length. The tour starts at city 0, Sapporo, and follows the `x`'s with value 1; when it returns to Sapporo, the tour is complete, and the city names are printed joined by arrows.

## Results

{% include video_seek.html t="4:59" %}

The output of the run in the video:

```
violated = 0, total = 5668
Sapporo -> Aomori -> Akita -> Niigata -> Nagano -> Toyama -> Kanazawa -> Fukui -> Tottori -> Matsue -> Hiroshima -> Yamaguchi -> Fukuoka -> Saga -> Nagasaki -> Naha -> Kagoshima -> Miyazaki -> Kumamoto -> Oita -> Matsuyama -> Kochi -> Okayama -> Takamatsu -> Tokushima -> Wakayama -> Kobe -> Osaka -> Nara -> Kyoto -> Otsu -> Tsu -> Gifu -> Nagoya -> Shizuoka -> Kofu -> Maebashi -> Saitama -> Tokyo -> Yokohama -> Chiba -> Mito -> Utsunomiya -> Fukushima -> Yamagata -> Sendai -> Morioka -> Sapporo
```

- The number of violated constraints is 0, and the tour length is 5668 km.
- From Sapporo, the tour goes south along the Sea of Japan side to Kyushu. From Nagasaki it goes to Naha and back to Kagoshima, then via Shikoku and Kinki it returns north along the Pacific side.
- Going around the tour in reverse gives the same length, so a reversed tour may be printed.
- We confirmed by another method that 5668 km is the minimum.

## Making a Path

{% include video_seek.html t="5:29" %}

We look for a path that starts in Tokyo, visits every city exactly once, and ends in Osaka, without returning to Tokyo.
We keep the tour condition and require the arrow from Osaka to Tokyo. Removing that arrow leaves a path from Tokyo to Osaka.
In the part that builds the expression, only 2 lines change (`tokyo, osaka = 12, 26` and the line with `qbpp.replace`):

```python
import math
import pyqbpp as qbpp

cities = [("Sapporo", 43.0621, 141.3544), ("Aomori", 40.8220, 140.7472),
          ("Morioka", 39.7020, 141.1544), ("Sendai", 38.2681, 140.8693),
          ("Akita", 39.7198, 140.1022), ("Yamagata", 38.2554, 140.3395),
          ("Fukushima", 37.7609, 140.4734), ("Mito", 36.3658, 140.4711),
          ("Utsunomiya", 36.5550, 139.8828), ("Maebashi", 36.3894, 139.0633),
          ("Saitama", 35.8616, 139.6453), ("Chiba", 35.6073, 140.1063),
          ("Tokyo", 35.6938, 139.7033), ("Yokohama", 35.4437, 139.6381),
          ("Niigata", 37.9161, 139.0365), ("Toyama", 36.6959, 137.2136),
          ("Kanazawa", 36.5610, 136.6566), ("Fukui", 36.0640, 136.2196),
          ("Kofu", 35.6621, 138.5683), ("Nagano", 36.6485, 138.1942),
          ("Gifu", 35.4233, 136.7606), ("Shizuoka", 34.9756, 138.3826),
          ("Nagoya", 35.1814, 136.9063), ("Tsu", 34.7186, 136.5055),
          ("Otsu", 35.0178, 135.8548), ("Kyoto", 35.0116, 135.7681),
          ("Osaka", 34.6937, 135.5024), ("Kobe", 34.6894, 135.1958),
          ("Nara", 34.6852, 135.8048), ("Wakayama", 34.2305, 135.1709),
          ("Tottori", 35.5010, 134.2352), ("Matsue", 35.4681, 133.0487),
          ("Okayama", 34.6553, 133.9198), ("Hiroshima", 34.3852, 132.4552),
          ("Yamaguchi", 34.1781, 131.4737), ("Tokushima", 34.0703, 134.5549),
          ("Takamatsu", 34.3428, 134.0464), ("Matsuyama", 33.8392, 132.7655),
          ("Kochi", 33.5588, 133.5311), ("Fukuoka", 33.5901, 130.4016),
          ("Saga", 33.2635, 130.3008), ("Nagasaki", 32.7503, 129.8778),
          ("Kumamoto", 32.8031, 130.7078), ("Oita", 33.2395, 131.6092),
          ("Miyazaki", 31.9077, 131.4203), ("Kagoshima", 31.5967, 130.5573),
          ("Naha", 26.2124, 127.6791)]

n = len(cities)


def km(a, b):   # the distance along the surface of the earth
    la1, lo1, la2, lo2 = map(math.radians, a[1:] + b[1:])
    h = (math.sin((la2 - la1) / 2) ** 2
         + math.cos(la1) * math.cos(la2) * math.sin((lo2 - lo1) / 2) ** 2)
    return round(2 * 6371 * math.asin(math.sqrt(h)))


x = qbpp.var("x", shape=(n, n))
total = 0
for i in range(n):
    for j in range(n):
        if i != j:
            total += km(cities[i], cities[j]) * x[i][j]

f = total + qbpp.cycle(x)
tokyo, osaka = 12, 26
f = qbpp.replace(f, {x[osaka][tokyo]: 1})
f.simplify_as_binary()

sol = qbpp.EasySolver(f).search(time_limit=10.0)
length = sol(total) - km(cities[osaka], cities[tokyo])
print(f"violated = {f.cons(sol)}, length = {length}")
path = [tokyo]
while path[-1] != osaka:
    i = path[-1]
    path.append(next(j for j in range(n) if sol(x[i][j]) == 1))
print(" -> ".join(cities[i][0] for i in path))
```

```
violated = 0, length = 5591
Tokyo -> Saitama -> Chiba -> Yokohama -> Shizuoka -> Kofu -> Maebashi -> Utsunomiya -> Mito -> Fukushima -> Yamagata -> Sendai -> Morioka -> Sapporo -> Aomori -> Akita -> Niigata -> Nagano -> Toyama -> Kanazawa -> Fukui -> Gifu -> Nagoya -> Tsu -> Nara -> Otsu -> Kyoto -> Tottori -> Matsue -> Hiroshima -> Yamaguchi -> Fukuoka -> Saga -> Nagasaki -> Naha -> Kagoshima -> Miyazaki -> Kumamoto -> Oita -> Matsuyama -> Kochi -> Okayama -> Takamatsu -> Tokushima -> Wakayama -> Kobe -> Osaka
```

- `qbpp.replace` replaces `x[osaka][tokyo]` with 1. The distance of the fixed arrow becomes a constant, so the best path is the same.
- The path length is the tour length minus the distance from Osaka to Tokyo.
- The number of violated constraints is 0, and the path length is 5591 km. From Tokyo, the path goes through Kanto and Tohoku to Hokkaido, then west along the Sea of Japan side. After Kyushu and Okinawa, it passes Shikoku and ends in Osaka.
- We also confirmed by another method that 5591 km is the minimum.

Fixing variables with `replace` is also explained on the page [Structural Constraints](STRUCTURAL).

## A Path with Free Ends

{% include video_seek.html t="6:32" %}

Now we find the shortest path without fixing its first or last city.
We add one dummy city whose distance to every city is 0, and find the shortest tour of the 48 cities, including the dummy city.
Removing the 2 arrows into and out of the dummy city leaves a path. The removed arrows have length 0, so the path is as long as the tour, and the shortest tour gives the shortest path.

```python
import math
import pyqbpp as qbpp

cities = [("Sapporo", 43.0621, 141.3544), ("Aomori", 40.8220, 140.7472),
          ("Morioka", 39.7020, 141.1544), ("Sendai", 38.2681, 140.8693),
          ("Akita", 39.7198, 140.1022), ("Yamagata", 38.2554, 140.3395),
          ("Fukushima", 37.7609, 140.4734), ("Mito", 36.3658, 140.4711),
          ("Utsunomiya", 36.5550, 139.8828), ("Maebashi", 36.3894, 139.0633),
          ("Saitama", 35.8616, 139.6453), ("Chiba", 35.6073, 140.1063),
          ("Tokyo", 35.6938, 139.7033), ("Yokohama", 35.4437, 139.6381),
          ("Niigata", 37.9161, 139.0365), ("Toyama", 36.6959, 137.2136),
          ("Kanazawa", 36.5610, 136.6566), ("Fukui", 36.0640, 136.2196),
          ("Kofu", 35.6621, 138.5683), ("Nagano", 36.6485, 138.1942),
          ("Gifu", 35.4233, 136.7606), ("Shizuoka", 34.9756, 138.3826),
          ("Nagoya", 35.1814, 136.9063), ("Tsu", 34.7186, 136.5055),
          ("Otsu", 35.0178, 135.8548), ("Kyoto", 35.0116, 135.7681),
          ("Osaka", 34.6937, 135.5024), ("Kobe", 34.6894, 135.1958),
          ("Nara", 34.6852, 135.8048), ("Wakayama", 34.2305, 135.1709),
          ("Tottori", 35.5010, 134.2352), ("Matsue", 35.4681, 133.0487),
          ("Okayama", 34.6553, 133.9198), ("Hiroshima", 34.3852, 132.4552),
          ("Yamaguchi", 34.1781, 131.4737), ("Tokushima", 34.0703, 134.5549),
          ("Takamatsu", 34.3428, 134.0464), ("Matsuyama", 33.8392, 132.7655),
          ("Kochi", 33.5588, 133.5311), ("Fukuoka", 33.5901, 130.4016),
          ("Saga", 33.2635, 130.3008), ("Nagasaki", 32.7503, 129.8778),
          ("Kumamoto", 32.8031, 130.7078), ("Oita", 33.2395, 131.6092),
          ("Miyazaki", 31.9077, 131.4203), ("Kagoshima", 31.5967, 130.5573),
          ("Naha", 26.2124, 127.6791)]

n = len(cities)


def km(a, b):   # the distance along the surface of the earth
    la1, lo1, la2, lo2 = map(math.radians, a[1:] + b[1:])
    h = (math.sin((la2 - la1) / 2) ** 2
         + math.cos(la1) * math.cos(la2) * math.sin((lo2 - lo1) / 2) ** 2)
    return round(2 * 6371 * math.asin(math.sqrt(h)))


x = qbpp.var("x", shape=(n + 1, n + 1))   # city n: a dummy city, 0 km from every city
total = 0
for i in range(n):
    for j in range(n):
        if i != j:
            total += km(cities[i], cities[j]) * x[i][j]

f = total + qbpp.cycle(x)
f.simplify_as_binary()

sol = qbpp.EasySolver(f).search(time_limit=10.0)
print(f"violated = {f.cons(sol)}, length = {sol(total)}")
path = [next(j for j in range(n) if sol(x[n][j]) == 1)]
while sol(x[path[-1]][n]) == 0:
    i = path[-1]
    path.append(next(j for j in range(n) if sol(x[i][j]) == 1))
print(" -> ".join(cities[i][0] for i in path))
```

```
violated = 0, length = 4356
Naha -> Kagoshima -> Miyazaki -> Kumamoto -> Nagasaki -> Saga -> Fukuoka -> Oita -> Yamaguchi -> Hiroshima -> Matsuyama -> Kochi -> Matsue -> Tottori -> Okayama -> Takamatsu -> Tokushima -> Wakayama -> Kobe -> Osaka -> Nara -> Kyoto -> Otsu -> Tsu -> Nagoya -> Gifu -> Fukui -> Kanazawa -> Toyama -> Nagano -> Maebashi -> Kofu -> Shizuoka -> Yokohama -> Tokyo -> Saitama -> Chiba -> Mito -> Utsunomiya -> Niigata -> Fukushima -> Yamagata -> Sendai -> Morioka -> Akita -> Aomori -> Sapporo
```

- The array `x` becomes $48\times 48$. City 47 is the dummy city.
- The distances of the dummy city are 0, so the expression `total` stays as for 47 cities.
- The neighbors of the dummy city are the first and the last cities of the path. The path is followed from the city after the dummy city until it returns to the dummy city.
- The number of violated constraints is 0, and the path length is 4356 km. The path runs from Naha to Sapporo, the south and north ends of Japan. It is 1235 km shorter than the path with the ends Tokyo and Osaka.
- We also confirmed by another method that 4356 km is the minimum.

## A Larger Problem

{% include video_seek.html t="7:41" %}

We solve pr1002, the 1002-city problem in [TSPLIB](http://comopt.ifi.uni-heidelberg.de/software/TSPLIB95/), a library of TSP instances. Its minimum length is known to be 259,045.
The city coordinates are read from the TSPLIB file `pr1002.tsp` (download it from the TSPLIB site, extract it, and put it in the directory of the program).

```python
import math
import pyqbpp as qbpp

cities = []
for line in open("pr1002.tsp"):
    t = line.split()
    if len(t) == 3 and t[0].isdigit():
        cities.append((float(t[1]), float(t[2])))
n = len(cities)

x = qbpp.var("x", shape=(n, n))
total = 0
for i in range(n):
    for j in range(n):
        if i != j:
            total += round(math.dist(cities[i], cities[j])) * x[i][j]

f = total + qbpp.cycle(x)
f.simplify_as_binary()

sol = qbpp.EasySolver(f).search(time_limit=10.0)
print(f"cities = {n}, violated = {f.cons(sol)}, total = {sol(total)}")
```

```
cities = 1002, violated = 0, total = 259045
```

- The distances are rounded integers, following the TSPLIB rule. The part that builds the expression is the same as for 47 cities.
- There are $1002\times 1002$ variables, about one million.
- The number of violated constraints is 0, and the tour length is 259,045: an optimal solution.
- The answer may change depending on the environment.

## Summary

{% include video_seek.html t="8:30" %}

- With the moves between cities as variables, the tour length is linear.
- The tour condition is one term, `qbpp.cycle`. No complicated expressions are needed to prevent subtours.
- To fix the first and last cities, `qbpp.replace` fixes an arrow to 1. For free ends, add one dummy city at distance 0.
- Even for more than 1000 cities, we got an optimal solution.

Related pages:

- [Traveling Salesman Problem](TSP): the program with `cycle()`, and the QUBO program with variables for the visiting order
- [Structural Constraints](STRUCTURAL): `distinct()`, `cycle()` and `cycles()`
- [Video: The Vehicle Routing Problem](VIDEO_CVRP): routes of several vehicles with `cycles()`
