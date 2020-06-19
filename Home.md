Stap 1: var checkSpelerGeraakt = function() {

Dit is de functie die aangeroepen wordt in de drawfunctie onder aan de code.

Stap 2:   for (var i = 0; i < vijandX.length; i++) {

Stap 3:       if(( abs((spelerX - 30) - vijandX[i]) < 60) && ((spelerY - 15) < vijandY[i]) || (abs(vijandY[i]) > 720))

Hier zie je de hitbox, dat als de spelerX, spelerY en vijandX, vijandY, binnen 60 pixels en als de vijand zich onder de speler bevindt er een leven afgaat, ook als de vijand onder 720 Y gaat, gaat er een leven af.

Stap 4:           levens = levens - 1;

Dit is de code voor een leven eraf.

Stap 5:            vijandX[i] = random(30, 1200);
                   
                   vijandY[i] = random(-10, -500);

Dit is de code om dan een nieuwe vijand te maken.

             }

         }

       return false;

       };

var checkSpelerGeraakt = function() {
    console.log("checkSpelerGeraakt: levens =",levens);
    for (var i = 0; i < vijandX.length; i++) {
        if(( abs((spelerX - 30) - vijandX[i]) < 60) && ((spelerY - 15) < vijandY[i]) || (abs(vijandY[i]) > 720)) {
            levens = levens - 1;
            vijandX[i] = random(30, 1200);
            vijandY[i] = random(-10, -500);
        }
    }
  return false;
};