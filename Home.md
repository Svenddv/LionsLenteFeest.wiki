Installatie gids voor de applicatie van Lions Lentefeest

Eerste stappen 
Als eerste moet je Virtualbox 5.1 en Vagrant geinstalleerd hebben op je computer. Vervolgens open je de command terminal en typ je in “vagrant box add laravel/homestead”. Hij zal dan vervolgens laravel/homestead toevoegen aan je vagrant installatie (dit kan eventjes duren, ligt aan de downloadsnelheid). 

Homestead configureren
In de folder van Homestead zul je een bestand vinden dat Homestead.yaml heet. Je wilt ervoor zorgen dat bij ‘provider’, ‘virtualbox’ staat. 




(uit homestead.yaml)
Vervolgens wil je de shared folders aangeven in dit document, dit zijn de folders waar de bestanden van de applicatie instaan. 







Ik heb voor het gemak de URL van de applicatie llf.app gemaakt, maar dit kan je aanpassen naar wat je zelf gemakkelijk vind. 

Hostfile
Nadat je de homestead.yaml heb gewijzigd is het tijd om de hostfile van je OS aan te passen. Op Mac en Linux is deze te vinden in ‘/etc/hosts’. Op Windows is het te vinden in  ‘C:\Windows\System32\drivers\etc\hosts’. Om deze bestanden aan te passen zul je administrator rechten op je computer nodig hebben.  

 
           (de hostfile, zorg ervoor dat het IP-adres klopt met wat er in de Homestead.yaml staat)

Vagrant up
Nadat je de Homestead.yaml en de hostfile hebt aangepast kun je de applicatie starten. Dit doe je door de folder te openen waar de Homestead.yaml staat in de command terminal en het commando ‘vagrant up –provision’ uit te voeren. 
Nu zal vagrant opstarten en de laravel applicatie in je lokale omgeving hosten. Je kunt de applicatie bezoeken door de url in te typen in jouw browser die je aangegeven hebt, in dit voorbeeld zou dat llf.app zijn. 
