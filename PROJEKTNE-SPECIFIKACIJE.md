V okviru projekta smo se odločili implementirati tri funkcionalnosti, ki voznikom olajšajo vožnjo. Funkcionalnosti so opisane spodaj, naša ciljna skupina pa so vsi aktivni vozniki, saj jim bo naša rešitev pomagala, da ne zgrešijo kakšnega znaka, jih bo opozorila na gradbišča in delavce, ter jih obvestila o prekomerni glasnosti v kabini v upanju, da bo voznik ukrepal in se posvetil vožnji.

# Prepoznava nevarnosti na cestišču

Naša rešitev bo imela implementirano nevronsko mrežo za zaznavanje stranskih ovir in delovnih jopičev. Podatke bo zajemala s kamero in ob zaznavi stranskih ovir oz. delavnih jopičev obvestila voznika naj vozi počasneje in bolj previdno.

# Prepoznava prometnih znakov

Z nevronsko mrežo in podatki zajetimi s kamero bomo zaznavali tudi prometne znake. Namen tega dela je, da zaznamo zank, ga prepoznamo in znak prikažemo na zaslonu. Če voznik kak znak spregleda, lahko pogleda na zaslon in si osveži spomin.

# Detekcija prekomerne glasnosti in drugih zvokov

Z mikrofonom bomo zajemali zvoke znotraj kabine in preverjali morebitno prekomerno glasnost zvokov v kabini. V primeru prekomerne glasnosti (prepir, glasba, …), bomo preverili ali gre slučajno za avtomobilsko hupo ali sireno, saj v tem primeru ne bomo posebej obvestili voznika o prekomerni glasnosti. V primeru zaznane sirene mu bomo le sporočili, da naj bo pozoren če se mora umakniti vozilu na nujni poti. V primeru da zvok ni sirena ali hupa, bomo voznika opozarjali o prekomerni glasnosti, dokler npr. ne stiša glasbe ali umiri ostalih potnikov.

# Sistemske zahteve

Za uporabo funkcionalnosti potrebujemo vsaj 32 GB delovnega spomina in procesor z 6 jedri ter 12 nitmi npr. i5


