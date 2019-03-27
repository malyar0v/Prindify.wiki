# Funktsionaalsed nõuet
1) kasutaja saab näha kaup, mida soovid osta
2) kasutaja saab lisada kaupa ostukorvi
3) kasutaja saab detaalset kauba vaadata
4) kasutaja saab pärast üle vaadata kõik kaubad, mida panid "Ostukorvi" 
5) kasutaja saab "Ostukorvist" kauba kustutada
6) kasutaja saab valida kauba detaalid (suurus, kogus, materjal)

# Testjuhtumid (test cases)

1) kasutaja on "HOME" lehel
2) kasutaja vajutab nuppu "VAATA"
3) kasutaja näeb detaalset infot kauba kohta
4) kasutaja vajutab nuppu "LISA KORVI"
5) kasutaja läheb "SHOPPING CART" lehele
6) kasutaja näeb kõik kaubad mida tema lisas
7) kasutaja vajutab "Kustuta" nuppu 
8) kasutaja ei näe kauba "SHOPPING CART" lehel

# Mittefunktsionaalsed nõuet
1) USABILITY. kodulehel on arusaadav struktuur, mida lihtne ja mugav kasutada
2) SECURITY. koduleht on turvaline kuna XSS ja SQL injections ei tööta
3) PERFOMANCE. koduleht laadib kiiresti
4) RELIABILITY. pole vahet mitu kasutajat kasutavad kodulehte, see ei mõju koduelehe kiirusele ja vastutusele