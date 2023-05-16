## Adaptable.io

Ik wil deze opdracht resultaat online gaan zetten op adaptable. Daar heb ik een uitnodigingscode voor nodig waar ik mij voor heb aangemeld. Het duurt een lange tijd voordat ik die opgestuur krijg dus ik moet nu nog even wachten.


### Service unavailable

Ik heb nu inmiddels de code gekregen om in te loggen op adaptable.io. Dit heb ik gedaan en ik ben gelijk begonnen om mijn repository te laten bouwen.
Ik moest een deploy template kiezen, hier heb ik node.js app template gekozen.
Bij het kiezen van een database had ik none gekozen, want ik begreep het niet goed en dacht dat het met api te maken had die ik volgens mij niet nodig heb.
Het bouwen was allemaal succesvol, maar helaas doet de app het niet:

![image](https://github.com/r20222/connecting-people-my-first-chatroom/assets/101579892/4f8ac17b-8913-485c-a1b8-7ad0b21b27bf)

Dit is te zien in de link:

![image](https://github.com/r20222/connecting-people-my-first-chatroom/assets/101579892/8bb3ec2a-d11e-4a77-816a-7ff2c6411c94)


Hierna heb ik de app verwijderd en nog eens op deploy gedrukt, maar heb toen wel een database gekozen, mongodb, helaas helpt dit niet en krijg ik nog steeds service unavailable te zien.

### 3e keer deployen

Dit keer koos ik de express template om het te deployen, helaas heeft dit ook niet geholpen en krijg ik weer service unavailable:

![image](https://github.com/r20222/connecting-people-my-first-chatroom/assets/101579892/8e092545-071e-4b5c-b7c4-c9e428efa0aa)



## Railway

Omdat ik er niks van snapte ben ik het gaan proberen te deployen met Railway. Ik heb daar ingelogd met mijn github account en heb daar mijn repository aangeklikt die ik wil deployen. Helaas lukt dit ook weer niet. Ik krijg de volgende error:

![image](https://github.com/r20222/connecting-people-my-first-chatroom/assets/101579892/66acf6db-dab2-4c6e-84f3-36f2f759bac5)


Gelukkig heeft Zenit een tutorial gemaakt over hoe ze haar app heeft gedeployed, ik heb haar instructies opgevolgd waardoor ik een stuk verder kwam:

![image](https://github.com/r20222/connecting-people-my-first-chatroom/assets/101579892/1b701348-dcad-4d9c-b735-9faee873c629)

![image](https://github.com/r20222/connecting-people-my-first-chatroom/assets/101579892/14a15333-5518-4ae5-ba76-6088b7d113a8)

Maar helaas is het weer niet gelukt, dus heb alles weer gewist.

### Oplossing

Uiteindelijk bleek het probleem te komen omdat ik ejs in de views map had staan, ik moest html gebruiken en in de public map zetten. Nu is het opgelost en staat mijn chatroom op deze link:

* [my-first-chatroom](https://chatroom1.adaptable.app/)
