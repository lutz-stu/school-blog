---
layout: page
title: Mathe
permalink: /Mathe
---

# Mathe

## Algebra 🔢
- 💯 [[Prozente]]
- 🌱 [[Wurzeln]] – Wurzelgesetze, Wurzelgleichungen, etc.
- 💶 [[Zinsen]]
- 🧮 [[Potenzen]] – Potenzgesetze, Potenzgleichungen, etc.
- 🧩 [[Binomische Formeln]]
- ✏️ [[Lineare Gleichungen und Gleichungssysteme]] – Gleichungen lösen, Variablen bestimmen, Gleichungssysteme mit zwei Unbekannten
- 🟦 [[Quadratische Gleichungen]] – lösen durch Umstellen, Ausklammern, Vieta, pq-Formel

## Geometrie 📏
- 📐 [[Größeneneinheiten]] – Längen, Flächen, Volumen, Masse
- ⬛ [[Flächeninhalt und Umfang von Vielecken]] – Kreis, Dreieck, Quadrat, Rechteck, Trapez, Parallelogramm
- 📦 [[Flächeninhalt und Volumen von Körpern]] – Würfel, Quader, Prisma, Pyramide, Kegel, Zylinder, Kugel
- 📏 [[Zentrische Steckung und Ähnlichkeit]] – Streckfaktor, Strahlensatz, Ähnlichkeit
- 🔺 [[Geometrie und Trigonometrie im Dreieck]] – Rechtwinklige Dreiecke, Satz d. Pythagoras, Kosinussatz, AK/GK/HY

## [[Funktionen]] 📈
- ➖ [[Lineare Funktionen]] – $ f(x) = mx + b $
- ⬜ [[Quadratische Funktionen]] – $ f(x) = a(x - d)^2 + e $ oder $ f(x) = ax^2 + bx + c $
- 📈 [[Exponentialfunktionen]] – $ f(x) = \pm c \cdot a^x+b + d $
- 🌊 [[Trigonometrische Funktionen]] – $ f(x) = a \cdot \sin(b \cdot (x - c)) + d $
- #️⃣ [[Potenzfunktionen]] – (mit natürlichen oder negativen Exponenten) $ f(x) = a \cdot x^n + b $
- 📊 [[Ganzrationale Funktionen]] – $ f(x) = a_n \cdot x^n + a_{n-1} \cdot x^{n-1} + ... + a_1 \cdot x + a_0 $

## Stochastik 🎲
- 🎲 [[Statistische Daten und Darstellungen]] – Spannweite, Mittelwert, Boxplot, etc.
- 🌳 [[Baumdiagramme]] – Pfadregeln, etc.
- 🎯 [[Bedingte Wahrscheinlichkeit]] – Stochastische Unabhängigkeit, Vierfeldertafel, umgekehrtes Bamdiagramm

<!--
<strong>Zuletzt aktualisierte Notizen</strong>
<ul>
  {% assign recent_notes = site.notes 
    | where_exp: "note", "note.path contains '/Mathe/'"
    | sort: "last_modified_at_timestamp" 
    | reverse %}
  {% for note in recent_notes %}
    <li>
      {{ note.last_modified_at | date: "%d.%m.%Y" }} — 
      <a class="internal-link" href="{{ site.baseurl }}{{ note.url }}">{{ note.title }}</a>
    </li>
  {% endfor %}
</ul>
-->