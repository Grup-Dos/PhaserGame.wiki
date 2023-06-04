# COMANDES BÀSIQUES + OBJECTIU DEL JOC
En aquest joc anomenat, _Tales of the Trawler _ es juga amb les fletxes. Altres controls bàsics són: la "P", en prèmer aquesta tecla, es mostra el menú de "pause", i si tens els punts que es requereixen, pots millorar la vida i el multiplicador de punts.

L'objectiu principal del joc és arribar a la màxima profunditat permesa, simulant així, que ens pesquem a nosaltres mateixos.

Per a aconseguir aquesta meta, hem d'evitar col·lisionar amb els objectes que hi ha pel camí ressaltats i/o bordejats en color vermell, ja que en mantenir contacte amb aquests elements, perdrem vides, i òbviament, en quan la vida arribi a 0, el joc finalitza.

Per altra banda, aconseguirem punts en pescar elements, sempre i quan que no siguin els anteriorment anomenats.

***

# INTRODUCCIÓ, LOGO I CSS
Per a crear aquesta pràctica, vam començar reunint-nos per a tractar la idea bàsica i el disseny primari del joc. Un cop vam fer la pluja d'idees i ja teníem diverses propostes consensuades i realistes sobre la taula, vam exposar els pros i contres de cadascuna, i ho vam sotmetre a votació, resultant així la proposta guanyadora, el joc finalment creat.

Un cop ja vam tenir en ment l'estil i el disseny, va ser el torn de crear el menú i el CSS d'aquest. Volíem que fos una interfície simple i neta, principalment composta per colors i tonalitats clares, amb els objectes estrictament necessaris, i que el protagonisme se'l endús el fons de la imatge.

Amb el CSS ja complet, va ser el torn de crear el logo del joc en SVG, que havia de veure's representat en el menú principal. Vam decidir fer un logo que representés un vaixell simple de pesca, de color marró, per a intentar recordar a la fusta, i d'aquesta manera, encara fer que el vaixell fos més humil. A més a més, a bord del vaixell vam situar una persona llençant una canya, simulant óbviament l'acció de pescar. 

Un cop ja va estar conclòs, el vam situar en la part superior-central de la pantalla, just entre el títol del joc i el primer botó de la interfície, amb una mida certament reduïda; ja que com he comentat amb anterioritat, volíem que fos una interfície el més neta possible i amb els menys elements implementats. En passar per sobre amb el mouse, el logo canvia de color a una tonalitat blavosa, elimina a la persona pescadora, i redueix una mica, encara més, el seu tamany

***
# Sprites i Guardat de partides 
Alguns dels sprites estan fets amb inkscape i altres són png d'internet escalats amb la mida adequada a l'inkscape.

El sistema de guardat serveix per continuar l'última partida que el jugador ha jugat i ha deixat a mitges clicant el botó "Exit and Save" del menú de pausa. Per guardar-ho hem modificat el codi game.js penjant els valors de la partida al localStorage modificant la funció del exitButton.

![asfsf1](https://github.com/Grup-Dos/PhaserGame/assets/118139608/59dab5fc-1d69-46ce-bc99-c1886a5587ee)

Després per continuar la partida el jugador ha de clicar el botó "Load Game" del menú principal. Si el jugador no tenia cap partida guardada sortirà un alerta avisant-lo.

![hjf3](https://github.com/Grup-Dos/PhaserGame/assets/118139608/02066271-aa09-4eac-a8a0-2fc2bd325bd6)

Si ja tenia una partida guardada es crea una Item al localStorage que es diu "c_partida" i després es carrega l'html de joc principal. L'item "c_partida" serveix per comprovar si s'ha de carregar la partida carregada o una de nova en el codi de game.js. Un cop comprovat es carreguen els valors per defecte o els de la partida guardada.
![kgjffyj2](https://github.com/Grup-Dos/PhaserGame/assets/118139608/79e4d901-3d3a-4dfc-8d6c-039a7f8afbcc)


***


# Programació
Per a la implementació original de la pràctica es va treballar amb 'Place Holders' que no és res més que imatges o objectes agafats d'internet per simular i fer proves abans de tindre les imatges reals que s'han acabat utilitzant.
El joc s'ha implementat en Phaser i s'han usat funcionalitats pròpies de Phaser com ara `this.cameras.main, this.cameras.main.scrollY,etc` entre altres coses com també botones.

El joc al ser un scroll no automàtic en vertical va haver-hi problemes amb la càmera i els límits de fins on podia arribar el jugador.
Es va solucionar amb el següent:
`this.camera.setBounds(0, 0, this.scale.width, this.scale.height*3.7);`
`this.physics.world.setBounds(0, 0, this.scale.width, this.scale.height*3.7);`
D'aquesta manera el jugador i la càmera a l'estar igualats permet que pugui baixar més del que nosaltres hem configurat en el "config" del joc.
![imagen](https://github.com/Grup-Dos/PhaserGame/assets/125894782/26d0f1dc-0e98-48dc-92b2-7422c7fcf27e)

Una de les majors dificultats ha sigut el fet de crear enemics i que es moguin per pantalla constantment, al principi s'havia utilitzat un array on anaves posant els enemics, però el problema és que si després tu volies que cada nou enemic tingues físiques havies d'anar fent un "overlap" o collider per a tots els nous que es creessin.
Al final es va optar per fer un grup pels obstacles i peixos:

![imagen](https://github.com/Grup-Dos/PhaserGame/assets/125894782/2de0c4c3-2e2f-4da3-810b-287103379fb4)
![imagen](https://github.com/Grup-Dos/PhaserGame/assets/125894782/7a3e18b1-804d-4b8b-8d89-d1050f815ec8)

Ara per crear els enemics és més senzill, cada vegada que creés al mètode, passes l'array del tipus d'enemics que vols crear, la quantitat , la posició en la Y1 i Y2 per a què es creein en un interval entre aquestes dues posicions i un escalat, per el tamany de l'imatge.

![imagen](https://github.com/Grup-Dos/PhaserGame/assets/125894782/91e64dfb-3eab-4ab8-a85d-f540e142f2af)

També es fa "setData" i més endavant un "getData" per aconseguir les propietats del peix (enemic), ja que el que et guardes és només l'Sprite en el grup.
Ho de més ha sigut més fàcil, aquests han sigut els punts més complicats de la pràctica juntament amb el "pauseMenu", ja que no funcionava correctament i es va solucionar posant-ho a visible o invisible aquest menú juntament amb un `if ` per a tot el codi de l'update que executa funcions de joc (moviment del jugador, enemic, etc) que comprova si està pausat o no el joc.

`if(!this.paused){`
`//resto codigo`
Per acabar, ressaltar una cosa curiosa del funcionament dels textos que es veuen per pantalla i del menú de pause.
Quan el jugador baixa, el text no baixa, ja que només segueix al jugador la càmera, llavors cada vegada que vulguis activar el menú Pause o estiguis baixant, has d'actualitzar la posició en la Y de tots els textos que es veuen per pantalla sumant-li `"this.cameras.main.scrollY"`

![imagen](https://github.com/Grup-Dos/PhaserGame/assets/125894782/5574287d-d6fa-45dc-8053-09a921f6f308)





