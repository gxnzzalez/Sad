# Defensa · Variante 1
## Paso 1 · La avería
- Pruebas que se pusieron en rojo: Tanto A5 al completo como A6 y A6b.
- Qué miré para encontrarla (orden y lo que vi): Al ser de la parte A sabia que era el cortafuegos, asi que mire las reglas forward.
- Qué estaba mal y por qué rompía esas pruebas: Estaba mal una regla: iifname "dmz" oifname "lan" drop, significa todo lo que vaya de la dmz donde esta la tienda a la lan donde esta erp no pasa, por eso la regla A5 no iba y las demas dependian de ella. Tambien modifique la regla A5 (iifname $DMZ oifname $LAN ip saddr $TIENDA ip daddr $ERP tcp dport 5432 accept  comment "A5: la tienda consulta stock").
- Cómo lo arreglé: Eliminando la regla y modificando la regla A5.
## Paso 2 · El cambio
- La regla que he puesto o cambiado (cópiala):  iifname $VPN ip saddr $ENOLOGA oifname $DMZ tcp dport 80 accept comment "Enologa administra tienda por el puerto 80"
- En qué tabla y cadena, y por qué ahí:   En el forward, ya que es una regla que se tiene que hacer una vez el cortafuegos ya ha confiado en la vpn por el puerto 51820
- Lo que sale en la comprobación: Tienda online de Bodegas Atlantico · producto 
- Pruebas del comprobador que cambian, y por qué: No cambian ninguna, todas estan bien.