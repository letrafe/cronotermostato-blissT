# cronotermostato-blissT
Usare un microcontrollore (mcu) lo Xiao nrf 52840 sense per aggiungere la parte di cronoprogramma ione al termostato finder con scheda blissT

L' mcu deve:
- attivare il termostato finder
- verificare lo stato giorno o notte  - modificare tra setup giorno o notte in funzione dell'orario. 

Utilizzare le interazioni tattili e luminosi disponibili, senza effettuare collegare collegamenti diretti alla scheda del finder. 

SIMULAZIONE TOCCO

Per simulare un tocco usiamo un GPIO dello Xiao. Lo colleghiamo a un pezzo di nastro di rame adesivo e lo impostiamo come OpenDrain poi switchaimo tra OpenDrain e massa. perche funzioni le masse di alimentazione devono essere le stesse 




 LEGGERE LO STATO
 uso un GPIO dello xiao lo imposto in lettura gli collego un led e leggo il led sotto a sole e Luna per stabilire se siamo in modalità giorno o notte

 LA SEQUENZA OPERATIVA
 Simulo il tocco sul simbolo finder, e poi leggo il led sotto a sole e Luna per stabire se siamo in modalità giorno o notte e in funzione di queste attivo meno il tocco per switchare tra giorno e notte
