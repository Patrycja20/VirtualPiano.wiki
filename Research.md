## Przykład:
* https://www.felipefialho.com/piano/
* https://pianinokeyboard.online/
* https://www.onlinepianist.com/virtual-piano
* https://hackernoon.com/create-a-piano-app-with-javascript-97dbad1ff28c
* https://mrcoles.com/piano/ - fajne falki tam są po naciśnięciu klawisza


## Mały pomysł na to, jak odgrywać dźwięki
Odgrywanie dźwięków przez znacznika audio ma poważną wadę - opóźnienie. Po kliknięciu przycisku start (albo klawisza, gdy podepniemy onMouseDown, itp) dźwięk jest odgrywany po pewnej malutkiej przerwie. Pianino ma to do siebie, że musi być "responsywne" - naciskasz i gra, od razu, bez nawet najmniejszej przerwy. Na szczęście **jest na to sposób**!. Mianowicie - musimy użyć JavaScriptowego obiektu `Audio`. Po załadowaniu do niego dźwięku, odgrywany jest natychmiastowo. A więc poniżej wszystko to, co wymyśliłem.

Przycisk pianina pozostaje bez zmian. Możemy wywalić z niego nawet znacznik `<audio></audio>`
```javascript
       <li id="f3" className="white" onMouseDown={(e) => this.play(e)} onMouseUp={(e) => this.stop(e)}>
          <audio></audio>
        </li>
```
Jak widać, dodane zostały eventy `onMouseDown` oraz `onMouseUp`. Dlaczego nie `onClick`? Ano dlatego, że dźwięk musi być grany tak długo, jak jest wciśnięty klawisz myszki (`onMouseDown`). Na razie zrobione tylko pod myszkę, jak wszystko zadziała, to dorobimy tak, by działało pod naciśnięcie klawisza na klawiaturze. 

Powstaje zasadnicze pytanie - jak mogą wyglądać funkcje `this.play()` oraz `this.stop()`? Już pokazuję.

Pierwsza z nich
