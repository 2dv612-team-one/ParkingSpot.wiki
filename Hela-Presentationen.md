[num] - slide

Talmanus.

Presentationen finns [här](https://docs.google.com/presentation/d/1AClyxICX-xjTcunW7r7QVSawVyGjqg4_gng2ZKlSjSU/edit?usp=sharing).


## [1] Presentationen börjar
Välkomna. I denna presentation ska vi i team 1 gå igenom vår utvecklade tjänst vid namnet ParkingZpot som vi har arbetat med under projektets gång.
## [2] Bakgrund
Vi är team 1, vi består av 7 medlemmar varav alla studerar på distans och har olika bakgrund inom IT. En del har tidigare erfarenhet av att jobba i team med SCRUM liknande metoder medan andra inte har det. Inom teamet har vi uppfyllt olika roller beroende på det man som individ känner sig bekväm med. Vi har inte haft satta roller som t.ex. “back-end developer” utan man har fått ta tasks som man känner sig bekväm med på Redmine. Större delar av projektet som autentisering, messaging och location tracking löstes dock av mer erfarna back-end utvecklare för att säkerhetsställa en robust implementation.

Projektet grundar sig i att lösa en efterfrågan av ett intuitiv och användarvänligt gränssnitt där både bilägare och parkeringsägare kan parkera, respektive erbjuda parkeringsplatser. En uthyrare kan vara en person eller ett företag. En person som har en uppfart utanför sitt hus ska t.ex. kunna hyra ut denna för valfri taxa. Man kan äga flera parkeringsplatser och stora företag kan erbjuda platser på stora områden.

En konsument kan vara privatperson eller ett företag och kan hyra en plats per timme eller per minut. Det ska finnas möjlighet att hyra en plats per månad eller per år.

Projektet ska utvecklas som en webapp som går att använda både på datorer och mobiler.

Autentisering krävs för att använda systemet, detta då tjänster som erbjuds måste kopplas till en person. En användare kan fylla olika roller, bland dessa en vanlig ägare, parkeringsägare, parkeringsvakt och admin. Admin har även möjlighet att öka listan med roller i fall denne finner det nödvändigt.

Användare ska kunna mata in sina bilar i systemet och parkera dessa på tillgängliga parkeringsplatser runt om i världen. En parkeringsägare ska ha möjligheten att lägga till parkeringsområden och modifiera dess taxa och göra löpande ändringar allt eftersom förutsättningar förändras. Parkeringsplats ska läggas till genom att markera ett geografiskt område på en karta.

Systemet ska kontrolleras så att endast verifierade användare har möjlighet att använda det, denna verifiering sker via mail. Detta då systemet ska hålla högre säkerhet och vara fritt från spam.

Administrator ska även kunna ha direkt kontakt med kundbasen genom systemet för att kunna hålla kunderna uppdaterade med viktig information.

En användare ska inte ha möjlighet att parkera på en parkeringsplats som dem inte befinner sig på, alltså ska en användare inte kunna parkera i Ryssland om dem befinner sig i Sverige. Användaren bör även uppmärksammas i fall de lämnar parkeringszoner och på så sätt få möjlighet att avbryta deras parkering.

## [4] Demo
Alex demar - byt skärmdelare

DEMO

Byt tillbaka till Gastons skärmdelning med Powerpointen
## [5] Fortsättning och rekommendationer
Vi har tre punkter som  är relevanta för vidare utveckling: lösning av buggar, utveckling av de funktioner som redan implementerats, samt ytterligare funktionalitet som vi rekommenderar att lägga till.
### 1. Buggar
Några buggar och förbättringsmöjligheter kvarstår efter den sista iterationen. Det första som bör göras vid vidare utveckling av projektet är att överväga att lägga in en iteration för att åtgärda dessa.
* Meddelanden om att en bil befinner sig utanför sin parkeringsplats
Meddelandena dyker inte upp förrän vid uppdatering av sidan. Mätandet av avståndet från parkeringsplatsen bör förbättras: undersök om det för tillfället mäts från polygonens center istället för dess kanter, samt utvärdera hur långt avståndet är.
* Taxa för parkeringsplatser.
Taxan som sätts delas just nu mellan alla parkeringsplatser. Utöver detta bör användargränssnittet förbättras så att taxan sätts successivt framåt i tiden med start från timme 00:00.
* Filtrering av parkeringsplatser
Parkeringsplatser delas för närvarande med alla användare, och bör istället filtreras på ägare.

### 2. Utveckling av funktioner
* Begränsat antal parkeringsplatser på varje parkeringsutrymme
Funktionalitet för parkeringsägaren att specificera hur många bilar som får plats att parkera på varje parkeringsutrymme bör implementeras, både på server- och klientsidan. I relation till detta bör det kontrolleras att en bilägare inte kan välja att parkera på ett utrymme som är fullt.
* Design
Designen av sidan bör utvecklas, både för att göra den mer användarvänlig och potentiellt för att göra en genomgång av designprofilen och göra fler aktiva val angående utseende i samråd med produktägaren, samt för att göra den responsiv och mobilvänlig, eftersom funktionaliteten särskilt i relation till GPS:en i hög grad förutsätter att sidan används från en mobiltelefon.
* PWA
I samma anda bör det övervägas att gå hela vägen till att göra applikationens klient helt till en Progressive Web App - en service worker finns redan på plats, och det skulle underlätta för kundens användande av applikationen som vore den en native-app utan att behöva gå hela vägen och anställa dedikerade app-utvecklare.
### 3. Ytterligare funktionalitet
* Mockup för betalningssystem
Det första steget som bör tas aär att utveckla en mockup för hur ett betalningssystem skulle kunna implementeras, som bygger på funktionaliteten som redan finns där, att kunna parkera sin bil på en parkeringsplats.
* Betalningssystem
Nästa steg är att gå hela vägen att implementera betalningssystemet, vilket ställer större krav på säkerhet och integrering med tredjepartsapplikationer som BankID eller Swish.
* Parkeringsvakter i systemet
Lägga till rollen parkeringsvakt i systemet, och ge vakten tillgång till en lista över vilka registreringsnummer på bilar som betalat för att stå parkerade på vissa platser under vilka tider.
d Prenumerera på parkeringsplats under särskild tid
Funktionalitet för att kunna automatiskt dra pengar för att parkera sin bil på en plats under en särskild tid. Se ovan angående tredjepartsapplikationer och säkerhet.

## [7] SCRUM
### [8] Upplägg
Vi satte tidigt upp direktiv på hur vi skulle lägga upp SCRUM-processen, och följde dessa direktiv relativt bra. Vi hade dagliga stand-ups på max 15 minuter, och valde sen att slå ihop sprint review, sprint retrospective och sprint planning till ett längre möte i slutet på en sprint.

Under de dagliga stand-upsen gick vi igenom vad varje teammedlem gjorde igår, vad de skulle göra idag och om det var något som stoppade dem. Dessa var vanligtvis korta möten, och gav oss en bra överblick om hur vi låg till under den dåvarande sprinten.

På slutet av sprinten hade vi ett möte med produktägaren, där produktägaren själv fick testa nya implementationer på en test-server, och avgöra om User Stories för sprinten var uppfyllda. Därefter gick vi igenom de nya User Stories som hade lagts fram av dels produktägaren och dels av teamet, och kom överens om vad som skulle implementeras för kommande sprint.

Vidare hade vi sedan en kort reflektion kring den gångna sprinten, vad som gått bra respektive dåligt, och vad vi kan förbättra nästa sprint.

Vi hade efter det ett planeringsmöte för kommande sprint med teamet, där vi gemensamt satte story-points för alla user stories tillhörande den kommande sprinten, och skapade tasks för dessa stories. Vi delade först ut olika övergripande ansvarsområden exempelvis servern eller UX, där personerna som var ansvariga för ett visst område också skrev tasks för detta område och la in under Sprint Backlog.
### [9] Framgångar
#### Daily Stand-ups

De dagliga mötena bidrog mycket till utvecklingsprocessen och hur projektet artade sig. Vi kunde snabbt diskutera och samarbeta för olika lösningar, och kunde effektivt snappa upp om en teammedlem hade en bättre eller sämre bild om vad som skulle implementeras. Det gjorde helt enkelt att processen blev väldigt smidig, och vi alla i teamet fick en viss känsla av kontroll och bekräftelse på om man var på rätt bana, men också kanske framförallt så var det en väldigt bra hjälp för att be om hjälp, vilket gjorde att vi kunde samarbeta och hjälpas åt mer effektivt.
Engagerad produktägare och team

Även om vi skulle vara några av världens främsta utvecklare, så skulle vi inte kunna åstadkomma någonting om vi inte hade ett engagerat team och en engagerad produktägare. Produktägare var lyhörd för förslag, men hade även en tydlig vision om slutresultatet utan att gå till överdrift med olika features. Vi i teamet hade också ett bra engagemang, där vi vid flera tillfällen kunde ge bra och konstruktiva förslag till produktägaren, och hade verkligen ambitionen att resultatet efter varje sprint skulle bli så bra som möjligt. Vi i teamet ville verkligen ge värde till produktägaren, och det var även något som blev ömsesidigt.
Den agila utvecklingsprocessen

Den agila utvecklingsprocessen blev till en början ett stresspåslag. Förvirringen var stor när visionen för projektet var vagt, och vi hade svårt att få ett helhetsgrepp. Teamet präglades av en inneboende osäkerhet kring vad vi är kapabla att hinna med under en sprint, och en oro för eventuella tvär-vändningar eller påbyggnader av produktägaren. Under utvecklingens gång förändras dock vår mentalitet till en mer öppen syn på utvecklingsprocessen, där det inte gjorde så mycket om vi inte hade full koll på slutprodukten, eller om produktägaren önskade en stor förändring eller påbyggnad. Vi lärde oss dels att se till att utveckla på ett sätt som enkelt möjliggjorde förändring, men även en mentalitet som inte såg förändring som ett hinder.

#### [10] Estimering

I början fanns, som nämnt, en viss osäkerhet kring hur vi skulle estimera User Stories och Tasks. “Tänk om vi överskattar denna user story?” eller “Tänk om denna task är mycket större än vad vi först trott?”. Det fanns en osäkerhet kring estimeringen av tid och komplexitet som var svår att skaka bort. Vi förstod sakta men säkert att det handlade inte så mycket om våra gissningar var bra eller dåliga, eftersom de antagligen i majoriteten av fallen var ganska dåliga, utan snarare att det handlade om ett helhetstänk där vi snarare kunde uppskatta om den önskade funktionaliteten var görbart för sprinten, vilket vi kom att bli ganska duktiga på.

Sprint 1
![alt text](https://i.imgur.com/C26KdE8.png)

Sprint 4
![alt text](https://i.imgur.com/nFGZtOS.png)

Som man kan se på graferna här, så hade vi lite svårt att estimera tiden den första sprinten. Det var ganska hoppigt, och vi blev klara med alla tasks innan sprinten var klar. Men så småningom blev vi bättre på att estimera tiden, som man kan se i Sprint 4. Även om det såklart är svårt att säga vad dessa grafer innebär, så kan vi i alla fall få ett litet mått på att vi blev bättre på att klarar av de uppgifter som var satta för sprinten, och vi kunde på ett bra sätt uppskatta vad vi hann med. Och det tror vi hade dels med att vi fick ett större helhetstänk och dels att vi fick tidigare sprintar att jämföra med såklart, men generellt ledde det till att underlätta arbetet och framförallt föbättra kommunikationen mot produktägaren.
### [11] Fallgropar
#### Konsensus

En viktig aspekt i ett projekt är att alla är i konsensus över vad som behöver göras, och på vilket sätt detta ska göras. Vi låg på lite olika nivåer i erfarenhet och tankebanor om vad projektet innebar, vad ett agilt arbetssätt är och vilken roll respektive team-medlemmar skulle anta. Det hände även flera gånger att vi råkade applicera egna önskningar till applikationen som inte infann sig i kraven, och hade svårt att avskärma oss till just kraven, vilket såklart kan vara en risk om man råkar exempelvis råkar snöra in sig på någon funktionalitet som produktägaren kanske inte slutändan inte ens vill ha. 

Vi tror att ett misstag vi gjorde var att när vi skulle ställa de svåra frågorna, dvs. hur mycket erfarenhet har alla, vem bestämmer etc. så missade vi några väsentliga frågor. Bland annat en tydligt definierad “Att-inte-göra-lista” som troligtvis hade varit betydelsefullt för att snabbare få in hela teamet på samma bana och tankesätt. Men även om en sådan lista hade underlättat, så var nog en stor bidragande faktor till denna fallgrop att vi inte tidigare kände till varandras tekniska kunskaper och erfarenheter.
#### För långa möten

Tanken kring att slå ihop sprint review, sprint retrospective och sprint planning var god i grunden, då detta minimerade antal tillfällen vi behövde hålla möten. Dock blev mötena i många fall alldeles för långa. Sprint Review och att gå igenom de nya User Stories för sprinten var i sig inte särskilt långrandigt, men när man sedan la på lagret av att vi ofta diskuterade mycket annat såsom erfarenheter och frågor om SCRUM-processen och efter detta hade ett Sprint retrospective möte så blev ju den processen ganska lång. Och dessutom direkt efter detta hålla vårt planeringsmöte för den kommande sprinten, som även den, åtminstone till en början, blev en långsam process. Eftersom alla i teamet inte hade full koll på allt i vår stack, så blev det ofta en osäkerhet kring vilka tasks som skulle skapas för vad. Det tog helt enkelt för lång tid, vilket tyvärr visade sig ibland på att vissa tasks blev utelämnade eller glömda, och vissa i teamet var tvungna att lämna mötet innan det var klart.
#### Sprint Retrospective

Reflektionen över den gångna sprinten blev till viss mån överflödig. Vi hade en väldigt god kommunikation i slack, som gjorde att vi i princip gav konstruktiv feedback löpande under hela sprintens gång. Även om vi alla ansåg att det fanns ett bra syfte till retrospective-mötena, så kanske det hade varit mer gynnsamt att hålla retrospektiven mer sällan, särskilt kanske eftersom sprinterna var så pass korta. Men det kan också ha att göra med att vi inte var helt bekväma med att lägga alla korten på bordet, och då menar vi kanske framförallt de negativa korten, men det kanske hade varit något som hade utvecklats på sikt om man jobbat med varandra längre.
#### Testning

Även om vi skapade en del grundläggande tester för systemet, så saknade vi ett tydligt tillvägagångssätt för testning. Vi skulle nog exempelvis gynnats av en visuell task board för vad som behövde testas och hur detta kunde konfirmeras, och vi saknade en tydlig regressionstestning för varje sprint. Istället skedde någon slags manuell testning då vi gick igenom leveransen inför varje sprint-review-möte. Konsekvenserna blev att vår definition av done eller färdigt blev relativt vag, och en del buggar upptäcktes i många fall för sent, där vi i vissa fall inte presentera de implementationer som vi hade specificerat att vi gjort klart. Även om några enhetstester skapades för server-sidan, så hade vi kanske behövt någon i teamet som var mer dedikerad till testning.
## [12] Tekniskt
### [13] Arkitektur
Vi valde en traditionell client server arkitektur när vi startade vårt projekt. Med tanke på hur uppgiften beskrevs och med de krav som initialt presenterades så tyckte vi att det var en lämplig lösning. 
För att undvika ett allt för monolitiskt approach till arkitekturen valde vi att köra produktionssättning med hjälp av Docker för att bryta isär de olika tjänsterna och använda oss av lite microservices tänk. En annan stor fördel som docker har är att det blir lättare att sitta och utveckla samma sak i olika miljöer. Vi har människor som sitter på linux, windows och mac i vårt team så detta var en nödvändighet för att vi skulle kunna utveckla tillsammans.


* Front end
* React.js with Redux
* Backend
* Spring Boot with Maven as build tool.
* Database
* Postgresql
#### Utilities
* Maven for building backend
* Tomcat as backend server
* Junit for unit tests in the backend
* Nginx as a front facing web server
* VCS (Version Control System)
* Github (Git)

### Deployment
#### Openstack
Våran applikation körs på openstack som är en molntjänst som tillhandahålls av skolan.
Docker is used to run the application
Vi använde git post commit hooks för att skicka koden till vår produktionsserver. Vad det innebär är att när vi gör en push till en specifik remote så har vi sagt åt git att köra ett shellscript på den maskinen när alla ändringar är flyttade till servern. Detta script tar då hand om att uppdatera docker containrarna åt oss så det är inget manuellt steg för att uppdatera på servern. 
### [14] Fallgropar
#### Kod-integration
För stora git merges ställde till det vid flera tillfällen. Borde haft en mer regelbunden merge.
De största problemen vi egentligen haft har nog varit med git att göra. Det är inte problem med git i sig utan snarare ovana av oss som använt det. Har man inte jobbar med git i ett team förr så är det lite att sätta sig in i när man ska börja jobba med det.
#### Ny teknik
När man börjar ett projekt med nya människor som har olika erfarenheter är det alltid svårt att hitta tekniker som passar för alla. Här skulle vi ha kunnat lägga lite mer tid från början på att synka in oss med ramverk osv som skulle användas i projektet för att vara lite effektivare initialt. I ett verkligt är detta inte alltid ett problem när man kan få tid att sätta sig in i teknikerna. I vårt fall när projektet är väldigt intensivt och det inte är någon mjukstart hade det varit fördelaktigt att ha det tänket från början.
#### Byte av teknik
Vi började med ett java ramverk som heter JHipster får våran backend men vi skrotade det och använde oss av det vi har idag istället. Vi bytte eftersom det tog för lång tid för oss att få igång och då bestämde vi oss för att byta.
Det blev väldigt tidigt under projektet som vi skrotade den idén och bytte så det påverkade inte så mycket egentligen men det är ändå läskigt att behöva byta teknik under ett pågående projekt.

### [15] Framgångar
#### Git
Användande av ett VCS system gjorde att arbetet i ett team gick väldigt smidigt. Ifall det blir något fel går det alltid att återställa och historiken för vad som har gjorts finns kvar. Kodbasen som vi jobbar med är centralizerad och tillgänglig för alla i teamet.
#### Docker
Detta underlättar väldigt mycket när man ska utveckla mot samma projekt men sitter i olika utvecklingsmiljöer. Utan docker hade inte vi kunnat göra det projekt som vi har gjort utan att använda någon typ av virtualisering mest troligt.
#### Spring:Boot
Detta är ett ramverk som gjort att vi kunnat komma igång med serverdelen av applikationen väldigt snabbt. Det finns många saker redan inbyggda i ramverket såsdom stöd för ACL, autentisering och modellering för databas entiteter. Detta är saker som är väldigt bra att få hjälp med när ett nytt projekt ska dras igång och det inte finns hur mycke tid som helst.
#### React
Vi sparar väldigt mycket tid i utveckling på att använda react som front end ramverk. Den största fördelen är att react kommer med färdiga komponeneter som går att använda i applikationen. Såsom modaler, knappar, inputs etc. Det är sådana saker som kan ta extremt mycket utvecklingstid och då är det väldigt skönt att ha de färdiga redan.
## [16] Reflektion
Slutligen har vi sammanställt en liten reflektion om hur vi skulle göra det här projekt om vi fick göra det igen:


### På SCRUM-sidan så hade vi:
#### Kortat ner möten
sett till att mötena i slutet på sprinten, dvs. sprint review, sprint retrospective och sprint planning fick en maxtid, exempelvis att det sammanlagt fick ta max 1 timme. Vi hade kunnat göra det tydligt under sprint-reviewen med produktägaren att vi hade en tidsbegränsning, och kanske demat sprint-resultatet själva, snarare än att guida produktägaren i systemet. Och vi hade också kunnat vid sprint-planning göra fler större tasks till backloggen initialt, och istället bryta ner uppgifterna till mindre delar under sprintens gång. 

Kanske en ännu bättre lösning hade varit att göra varje sprint längre exempelvis 2 veckor. På så sätt hade det kanske inte gjort lika mycket om möten tog lång tid, och kanske hade Sprint Retrospective varit mer givande om det var mer tid mellan mötena.

#### Att-inte-göra-lista
Vi hade även sett en tydlig att-inte-göra-lista
En sådan lista hade kunnat underlätta för att inte teammedlemmar gick utanför ramen för projektet. Kanske tydligt avskärma implementationer till kraven, och inte dra över på möten. Man skulle även kunna nämna tekniska aspekter såsom att inte göra för stora merges med git.

#### Rekryterat en testare
Vi hade gärna rekryterat en till teammedlem som är mer dedikerad till testning,
och på så sätt förbättra vår definition av “done” eller “färdigt” till en mer rustik definition, där nya implementationer applicerades på ett standardiserat och mer säkert sätt
Vi tror även generellt att det hade varit lättare att skapa konsensus i gruppen tidigare, nu när vi mer känner varandra och varandras kunskaper.


### På tekniksidan
#### VCS Strategi
skulle vi med fördel ha kommit överens om en strategi för hur vi skulle hanterat VCS. Och det är inte bara för att det skulle blivit lättare att jobba utan även för att de som kanske kände sig lite osäkra skulle få en konkret startpunkt till vad som ska göras och framförallt hur det ska göras. När man jobbar i ett team är det viktigt att alla är på samma sida, med hur arbetsflödet skall se ut och hur arbetet ska läggas upp. 

Exempel på bra upplägg för VCS kunde ha varit något som kallas feature/story branching, vilket hade underlättat vårt arbetsflöde.

#### Teknik
Vi hade även lagt mer tid på teknikval.
Då vi inte kände varandra sen innan så hade vi ingen aning vad alla egentligen kunde/ville eller kände sig trygga med. Här hade det nog underlättat med lite luft från början i projektet för att ge sig själv lite tid att sätta sig in i någon ny teknik utan att behöva känna sig allt för pressad av att göra tasks i sprinten.

Exakt hur det skulle ha fungerat vet vi inte men kanske ifall vi hade stått på oss lite från början att produktägaren hade kunnat ge oss en klump med tid att distribuera för kompetensutveckling.
[17] Frågor?
