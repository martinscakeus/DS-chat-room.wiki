# Grupas nosaukums- Melnstrādnieki.
Šis ir mūsu github Wiki, ja esi šeit ienācis, tad sveiks.
Grupas sastāvs un darba lomas.
1. Grats Grāvelsins - Projekta vadītājs un izdarītā prezentētājs. 
2. Mārtiņš Cakeus - Tīkla operators.
3. Ansis Skadiņš - Galvenais programmetājs.
4. Edgars Voicišs - Interfeisa programmētājs.
5. Ģirts Čebakovs - Ideju papildinātājs.
## **Projekta apraksts**
Projekts "Chatroom" ir saziņas applikācija veciem cilvēkiem.
Aplikācijas ideja ir, lai tā būtu OS(Open source) un maksimāli vienkārša, lai veciem cilvēkiem ir viegli saprast. Programmēšanas valoda, kurā tā tiks realizēta - python. Tiks izmantota arī datu bāze, kurā 24h jeb 1 dienu glabāsies tā saucamais "history" jeb vecās ziņas, kas aizsūtītas vai saņemtas pēdējo 24 stundu laikā. Ņemot vērā, ka netiks saglabātas visas ziņas (kuras senākas par 24h), tad nebūs nepieciešams milzīgs atmiņas daudzums(nebūs nepieciešami vairāki terabaiti atmiņas) datubāzei. 
# **Primārā shēma**
![Primārā shēma](https://github.com/martinscakeus/DS-chat-room/blob/master/Pictures/Prim%C4%81r%C4%81Sh%C4%93ma.png)
# **Advancētā shēma**
![Shēma1](https://github.com/martinscakeus/DS-chat-room/blob/master/Pictures/Klienta%26Servera%20Modelis.png)
# **Shēma Nr. 3!**
![Shēma](https://github.com/ansiiis/RTU/blob/master/Datorm%C4%81c%C4%ABbas/distributive_systems/27_02_19.png)
# **Sarunas shēma** 
Klienta un sarunas attiecības.
![Sarunas shēma](https://github.com/martinscakeus/DS-chat-room/blob/master/Pictures/SarunasShema.jpg)
# **Projekta kodi**
Links uz python kodu priekš klienta - https://github.com/ansiiis/RTU/blob/master/Datorm%C4%81c%C4%ABbas/distributive_systems/client.py
Links uz python kodu priekš servera - https://github.com/ansiiis/RTU/blob/master/Datorm%C4%81c%C4%ABbas/distributive_systems/server.py

# **Kā palaist?**

1) Pārliecinieties, ka jūsu sistēmā ir python.

`ls /usr/bin/python*`

2) Iedarbiniet serveri!

`./server.py`

3) Iedarbiniet klientu!

`./client.py`

4) Klienta terminālā ievadiet sevis izvēlēto host adresi un portu. Noklusējuma iestatījumu tiek palaisti, divreiz nospiežot ENTER.

![](https://raw.githubusercontent.com/martinscakeus/DS-chat-room/master/Pictures/2019-04-02-221004_441x147_escrotum.png)



# **18.02.2019 - Novērtējums.**

1)Koncepts. 4 no 5. Ideja ir izstrādāta un skaidra. Tā jau ir eksistējoša ideja, kuru mēs cenšāmies pāŗveidot un uzlabot specifiskam lietotāju lokam.

2)Dizains. 2 no 5, jo pie dizaina nav vēl strādāts, tas ir primitīvs, nepārāk skaists. 5 no 5 būtu facebook messenger paraugs. Mūsu mērķis ir tiektos uz to.

3)Attīstība - 2 no 5, jo jau ir izveidots kods, kas strādā, ideja ir skaidri noformulēta un saplānota. 5 no 5 jau ir gatavs, strādājošs projekts, ko var palaists no sava datora.

4)Implementācija -  2 no 5, jo lenām notiek projekta īstenošana. 5 no 5 - gatavs projekts, kas atbilsts sākotnējam plānam.

5)Evalūcija - 1 no 5, ir pamatkods. Vēl nepieciešami tādi soļi kā dizaina uzlabošana, palaišana tiklā, diagrammu izveide, pārbaudīšana vai strādā, kad viss būs tad būs 5 no 5.

# **Projekta reālais  izskats 27.02.2019**
![Bilde1](https://github.com/ansiiis/RTU/blob/master/Datorm%C4%81c%C4%ABbas/distributive_systems/image.png)

# **Biznesa plāna modelis**
![Shēma 4](https://github.com/martinscakeus/DS-chat-room/blob/master/Pictures/Business.png)
          1. Demo versija - Tiks izstrādāts demo jeb pirmā versija, kā viss izskatīsies.
          2. Investoru piesaiste - Ir nepieciešami līdzekļi, lai aplikāciju padarītu populāru un piesaistītu klientus, tāpēc mēs piesaistīsim investorus, kuri iegūldīts idejā. Gan mums būs labums, gan investoriem.
          3.un 4. Palaista beta versija, lai cilvēki to var izmēģīnāt un ziņot par kļūdām, eroriem un visu pārējo, kas nestrādā un visas šīs kļūdas tik novērstas un produkts tieksies uz gala rezultātu.
         5. Tiks noteiks gala produkta izlaišanas datums.
         6. Kad būs zināms izlaišanas datums, tiks aplikācija aktīvi reklamēta, lai tā kļūtu populāra.
         7. Gatavs produkts.
         8. Peļņa tiks gūta no reklāmām, ko redzēs cilvēki izmantojot šo aplikāciju.