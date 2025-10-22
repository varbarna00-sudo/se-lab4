# SE Spaceship

This is a sample application for the [Software Engineering](http://www.mit.bme.hu/oktatas/targyak/vimiab04) course at BME MIT.

The application is simplified and deliberately contains bugs.

## Getting started

- The project is implemented in Java 11.
- The project can be built using [Maven](https://maven.apache.org/).
- [JUnit](https://junit.org/junit5/) is used for tests, and [Mockito](https://site.mockito.org/) for isolating dependencies.

Clone the repository and execute Maven to build the application:

```
mvn compile
```

To compile and run tests also execute:

```
mvn test
```

(That will be enough to know for the current exercises. If you are more interested, see [this](https://github.com/ftsrg-edu/swsv-labs/wiki/0b-Build-tools) short guide about Maven.)

As this is a really simple project, you can use the command-line build tools or a light-weight IDE like [Visual Studio Code](https://code.visualstudio.com/).

## Overview

The project represents an alpha version of a spaceship.

- The ship (`SpaceShip` interface) can fire one or more lasers or torpedos.
- We have only one spaceship as of now (`GT4500`).
- Currently two firing modes (`FiringMode`) are supported: firing only one or all instances of a given weapon type.
- Lasers are not yet implemented, but the code for torpedo stores are ready (`TorpedoStore`).
- For the GT4500 ship the rules for firing torpedoes can be found in the Javadoc comment of method `fireTorpedos`. They are already partially implemented.
- There are currently two tests (`GT4500Test`), but be aware that they are not proper unit tests, as they do not isolate the dependencies of the tested class.

Tesztek:
1/- For the first time the primary store is fired.
Tesztelt követelmény: a GT4500 elsődleges raktárában van torpedó
Előfeltételek (kiindulási állapot): Van legalább 1 torpedó az elsődleges raktárban.
A teszt lépései: Létrehozunk egy hajót aminek az elsődleges raktárban legalább 1 torpedó van (mondjuk 0%-os hibával) a másik raktár pedig 100%-os hibával (1) vannak torpedók. (GT4500,3,0,1,1)
Majd lövünk 2-szer (TORPEDO,SINGLE)
A 2. lövés FAIL lesz.
Elvárt kimenet/eredmény: Mivel FAIL a 2. lövés, így az elsővel kezdte a lövést, mivel ha másodlagossal kezdene, azonnal fail lenne!

2/- To give some cooling time to the torpedo stores, torpedo stores are fired alternating.
Tesztelt követelmény: a GT4500 felvátlva lövi a torpedókat!
Előfeltételek (kiindulási állapot): Van legalább 1 torpedó mind2 raktárban.
A teszt lépései: Hasonlóan mint az első tesztben - az elsődlegesbe több rakétát helyezünk el, mint a 2.-ba, és még a hibarátát és 0-nál nagyobbra válasszuk, ugyanis ha előbb elhibásodik a második raktár, mint ahogy kifogyna az első, az azt jelenti, hogy felváltva lövi ki őket! Legyenek ugyanazok a paraméterek! (GT4500,3,0,1,1)
Lőjjünk 2-szer! (TORPEDO,SINGLE)
A 2. lövés FAIL lesz.
Elvárt kimenet/eredmény: Mivel FAIL a 2. lövés, így az elsővel kezdte a lövést, majd a másodlagossal folytatta, tehát felvátlva lő!

3/- But if the store next in line is empty, the ship tries to fire the other store
Tesztelt követelmény: Ha üres az egyik, akkor a másikkal próbál lőni!
Előfeltételek (kiindulási állapot): Van legalább 1 torpedó a hajóban
A teszt lépései: Válasszunk egy olyan hajót, aminek az elsőben nincs, és csak a 2.-ban van torpedója! Mivel az 1. teszt miatt tudjuk, hogy az elsővel kezdené, de ott nincs torpedó, így csak a másodlagossal fog tudni lőni! Legyen: (GT4500,0,0,1,0)
Majd lőjjünk! (TORPEDO,SINGLE)
Az első lövés SUCCESS lesz!
Elvárt kimenet/eredmény: Az első lövésnél SUCCESS lesz azeredmény

4/- If the fired store reports a failure, the ship does not try to fire the other one.
Tesztelt követelmény: Ha nem sikerül az adott raktárból lőni, akkor nem próbál meg a másikkal!
Előfeltételek (kiindulási állapot)...


The code can be built, but due to missing features one of the tests fails. The first exercise will be to fix this.
