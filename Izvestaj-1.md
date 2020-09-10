**Ideja i specifikacija:**

Dogovorili smo se oko tehnologija koje cemo koristiti i izvrsili raspodelu poslova za svaki korak. Planiramo da se vodimo Domain Driven Design-om.

Odlucili smo se za Blazor Server-side framework zato sto je nova i zanimljiva tehnologija a savrseno se uklapa u nas projekat za koji je bitna real-time komunikacija izmedju klijenta i server (posto se blazor zasniva na SignalR komunikaciji).

Baza podataka ce biti Sql.

Glavni deo aplikacije je game-loop koji se izvrsava na zasebnom niti na serveru i koji azurira stanja svih aktivnih igara odredjeni broj puta u sekundi. Nakon toga preko SignalR komunikacije salje novo stanje na klijente kako bi oni prikazali azurirano stanje igara. 

**Prvi korak:**

U prvoj iteraciji smo implementirali domenske entitete RegularUser, Text i RoomAggregate (Room, RoomType i RoomPlayer) i interfejse ka repozitorijumima za odgovarajuce entitete.

**Planovi:**

Sledeca korak je implementiranje metoda tj. ponasanja entiteta, interfejsa za aplikativne servise, aplikativne servise i repozitorijume za entitete.
