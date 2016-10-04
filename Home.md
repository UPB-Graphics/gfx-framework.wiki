
### Framework

Framework-ul utilizat ofera toate functionalitatile de baza ale unui mini Engine grafic precum:
  * Fereastra de desenare avand la baza un context **OpenGL 3.3+**
  * Suport pentru incarcarea de meshe 3D
  * Suport pentru incarcarea de texturi 2D pentru texturarea meshelor 3D
  * Suport pentru definirea si incarcarea de shadere OpenGL

De asemenea pe langa functionalitatile de baza framework-ul implementeaza un model generic pentru scrierea de aplicatii OpenGL. Astfel sunt oferite urmatoarele aspecte:

  * Control avansat pentru fereastra de afisare
  * Management avansat pentru input de la tastatura si mouse
  * Camera de vizualizare cu input predefinit pentru a usura deplasarea si visualizarea scenei
  * Model arhitectural a unuei aplicatii simple OpenGL bazat pe toate aspectele prezentate

Functionalitatea framework-ului este oferita prin intermediul mai multor biblioteci (libraries):
  * **GLFW** - http://www.glfw.org/ 
      * oferta supportul de baza pentru API OpenGL precum context, fereastra, input, etc
  * **GLEW** - http://glew.sourceforge.net/
    * Asigura suportul pentru extensiile de OpenGL suportate de placa video
  * **GLM** - http://glm.g-truc.net
    * Functionalitati matematice bazate pe specificatiile limbajului GLSL (shadere OpenGL)
    * Asigura interoperabilitate simpla cu API OpenGL
  * **ASSIMP** - http://www.assimp.org/
    * Open Asset Import Library
    * Ofera suport avansat pentru incarcarea de meshe si scene 3D 
    * Supporta majoritatea formatele de stocarea 3D utilizate in industrie
  * **STB** - https://github.com/nothings/stb
    * Ofera support pentru incarcare/decodare de imagini JPG, PNG, TGA, BMP, PSD,  etc.
  * **EGC-Components** – closed source
    * Ofera o serie de functionalitati ce vor fi utilizate incepand din primul laborator dar care vor fi implementate si de catre studenti pe parcursul laboratoarelor

### Structura proiectului

  * **/libs**
    * Bibliotecile utilizate in cadrul framework-ului
  * **/Visual Studio**
    * Proiect Visual Studio 2013/2015 preconfigurat
  * **/Resources**
    * Resurse necesare rularii proiecutului
    * **/Textures**
      * diverse imagini ce pot fi incarcate si utilizate ca texturi
    * **/Shaders**
      * exemple de programe shader, Vertex Shader si Fragment Shader
    * **/Models**
      * meshe 3D ce pot fi incarcate in cadrul framework-ului
  * **/Source**
    * Surse C++
    * **/include**
      * o serie de headere predefinite pentru facilitarea acesului la librarii
      * __gl.h__
        * adauga supportul pentru API-ul OpenGL
      * __glm.h__
        * adauga majoritatea headerelor glm ce vor fi utilizate
        * printare usoara pentru ''glm::vec2, glm::vec3, glm::vec4'' prin intermediul operatorului C++ supraincarcat: ''operator<<''
      * __math.h__
        * simple definitii preprocesor  pentru MIN, MAX, conversie radiani ? grade
      * __utils.h__
        * simple definitii preprocesor pentru lucrul cu memoria si pe biti
    * **/Components**
      * diverse implementari ce facilitareaza lucrul in cadrul laboratoarelor
      * __SimpleScene.cpp__
        * model de baza al unei scene 3D utilizata ca baza a tuturor laboratoarelor
      * __CameraInput.cpp__
        * Imlpementare unul model simplu de control FPS al camerei de vizualizare oferite de libraria EGC-Components
    * **/Core**
      * API-ul de baza al framwork-ul EGC
      * **/GPU**
        * __GPU.cpp__
          * Asigura supportul pentru incarcarea de date (tip mesh) pe GPU
        * __Mesh.cpp__
          * Loader de meshe 3D atat din fisier cat si din memorie
        * __Shader.cpp__
          * Loader de programe Shader pentru placa video
        * __Texture2D.cpp__
          * Loader de texturi 2D pe GPU
      * **/Managers**
        * __ResourcePath.h__
          * Locatii predefinite pentru utilizarea la incarcarea resurselor
        * __TextureManager.cpp__
          * Asigura incarcare si management pentru texturile Textures2D
          * Incarca o serie de texturi simple predefinite 
      * **/Window**
        * __WindowCallbacks.cpp__
          * Asigura implementarea functiilor de callback necesare de GLFW pentru un context OpenGL oarecare
          * Evenimentele GLFW sunt redirectionate catre fereastra definita de Engine
        * __WindowObject.cpp__
          * Ofera implementarea de fereastra de lucru, support predefinite definire pentru callbacks, dar si un model avansat de buffering pentru evenimente pentru input tastatura si mouse
        * __InputController.cpp__
          * Prin mostenire ofera support pentru implementarea callback-urilor de input/tastatura. O data instantiat obiectul se va atasa automat pe ferestara de lucru (pe care o obtine de la Engine) si va primi automat evenimentele de input pe care le va executa conform implementarii
          * In cadrul unui program pot exista oricate astefel de obiecte. Toate vor fi apelate in ordinea atasarii lor dar si a producerii evenimentelor
        * __Engine.cpp__
          * Asigura initializarea contextului OpenGL si a ferestrei de lucru
        * __World.cpp__
          * Asigura implementarea modelul de functionare al unei aplicatii OpenGL pe baza API-ului oferit de Framework
      * **/Laboratoare**
        * Implementarile pentru fiecare laborator EGC
        * Fiecare laborator va pleca de la baza oferita de SimpleScene

### Functionarea unei aplicatii grafice (OpenGL)

Orice aplicatie trebuie sa asigure functionalitatea pe o anumita perioada de timp. In functie de cerinte aceasta perioada poate fi :
  * determinista, programul va executa un anumit task iar apoi se va inchide (majoritatea programelor create in cadrul facultatii pana in acest moment respecta acest model)
  * ruleaza o serie de task-uri pe o perioada indefinita (sau cel putin pana in momentul in care utilizatorul sau un eveniment extern inchide aplicatia)

Aplicatiile grafice cu suport de vizualizare real-time (de exemplu jocuri, sau ce vom face noi la EGC) se regasesc in cel de-al doilea model si au la baza functionarea pe baza unui loop de procesare.\\ 
In cadrul framework-ulu EGC acest loop arata astfel (vezi World::LoopUpdate())
  1. Se interogheaza evenimentele ferestrei OpenGL (input, resize, etc.)
  2. Se estimeaza timpul de executie pentru iteratia actuala (timpul de executie al interatiei precedente)  
  3. Se proceseaza evenimentele salvate anterior
  4. Se proceseaza frame-ul actual (este indicat se ia in considerare timpul de executie in cadrul modificarilor pentru a oferi actualizare independenta de timp)
  5. __Optinal__: In cazul double sau triple buffering se interschimba bufferele de imagine
  6. Se trece la urmatorul frame (se revine la pasul 1)

### Multi-buffering
In general aplicatiile grafice folosesc mai multe buffere de imagini separate pentru a evita aparitia artefactelor grafice prin modificarea directa a imaginii randate pe ecran. Astfel imaginea afisata la momentul T a fost procesata la momentul T-1, sau T-2 in functie de dimensiuena bufferului)\\ 

Informatii aditionale despre aceasta tehnica multi-buffering pot fi obtiunute de pe wiki:
  * https://en.wikipedia.org/wiki/Multiple_buffering
  * https://en.wikipedia.org/wiki/Multiple_buffering#Double_buffering_in_computer_graphics
  * https://en.wikipedia.org/wiki/Multiple_buffering#Triple_buffering

### Descriere generala laborator

In cadrul unui laborator modelul aplicatiei grafice prezentat mai sus este implementat de catre clasa ''World''. Pasul 2 este tratat de catre instantele InputController in timp ce pasul 4 este asigurat de functiile ''FrameStart()'', ''Update(float deltaTime)'', si ''FrameEnd()'' mostenite de la clasa ''World''. Clasa World extinde deja ''InputController'' pentru a usura munca in cadrul laboratorului.\\ 
Toate laboratoarele EGC vor fi implementate pe baza ''SimpleScene'' ce ofera urmatoarele facilitati:
  * scena 3D cu randarea sistem de referinta in coodronate OpenGL
    * plan orizontal XOZ
    * evidentiarea spatiului pozitiv OX, OY, OZ)
  * camera predefinita pentru explorarea scenei
  * shadere predefinite pentru lucrul in primele laboratoare
  * management penstru stocarea shaderelor si meshele nou create prin nume

### Modelul de functionare al aplicatiei

  1. Se definesc proprietatile pentru fereastra de lucru (Main.cpp)
  2. Se intializeaza Engine-ul astfel - ''Engine::Init()''
    1. Se initializeaza API-ul OpenGL (''glfwInit()'')
    2. Se creaza fereastra de lucru cu un context OpenGL 3.3+ ()
      1. Se ataseaza evenimentele de fereastra prin intermediul __WindowsCallbacks.cpp__
    3. Se initializeaza managerul de texturi
  3. Se creaza si initializeaza o noua scena 3D de lucru avand la baza modelul de update prezentat anterior (__Main.cpp__)
  4. Se porneste rularea applicatiei (''LoopUpdate()'')

 
### Standardul OpenGL

OpenGL este un standard(API) pe care il putem folosi pentru a crea aplicatii grafice real-time. Este aproape identic cu Direct3D, ambele avand o influenta reciproca de-a lungul anilor.
  * Mai multe informatii despre istoricul OpenGL gasi la adresa: https://en.wikipedia.org/wiki/OpenGL
  * Explicatii complete prinvind API-ul OpenGL cat si utilizarea acestuia se pot gasi pe pagina oficiala a standardului: https://www.opengl.org/sdk/docs/man/
<note tip>Atunci cand nu sunteti siguri ce face o anumita comanda sau ce reprezinta paramaterii functiilor este recomandat sa consultati documentatia functiei respective: https://www.opengl.org/sdk/docs/man/
</note>
Versiunea curenta a acestui standard este 4.5. Pentru cursul de EGC vom folosi standardul 3.0/3.3, care este in acelasi timp si versiunea actuala pentru varianta pentru mobile a OpenGL, numita OpenGL ES https://en.wikipedia.org/wiki/OpenGL_ES.\\ 
\\ 
Incepand cu 2016 a fost lansat si API-ul Vulkan ce ofera access avansat low-level la capababilitatile grafice moderne ale placilor video. Standardul Vulkan este orientat dezvoltarii aplicatiilor de intalta performanta iar complexitatea acestuia depaseste mult aspectele de baza ce vor fi prezentate in cadrul cusului/laboratorului.   

#### Desenare folosind standardul OpenGL

Pe parcursul laboratoarelor (dar si a cursului) se va trece prin toate etapele importante ce stau la baza randarii grafice. Atfel vor fi invatate concepte precum:
  * incarcare si randare de obiecte 3D simple
  * functionarea pipeline-ului grafic
  * vizualizarea, proiectie
  * utilizare shadere (vertex si fragment shader)
  * texturare

### Cerinte generale laborator:

  * Cititi cu foarte mare atentie Framwork-ul de laborator intrucat il veti utiliza pe tot parcursul cursului de EGC inclusiv si la temele de casa
  * Cititi comentariile din cod – ar trebui sa raspunda la majoritatea intrebarilor pe care le aveti
  * Cititi documentatia de la InputController.h intrucat veti utiliza constant functiile din cadrul acestei clase (prin suprascriere) pentru definirea de interactiuni si comportament personalizat
  * Daca nu intelegeti modelul de functionare al aplicatiei rugati asistentul sa explice inca o data cum functioneaza toata aplicatia

### Laboratorul 1

In cadrul laboratorului 1 puteti incarca modele 3D si randa in scene utilizand functia
``` cpp
RenderMesh(Mesh * mesh, glm::vec3 position, glm::vec3 scale)
```

Pentru a desena trebuie sa salvam culorile generate intr-un buffer, numit Framebuffer.\\ 

Functii API OpenGL utilizate in cadrul laboratorului:
``` cpp
// defineste un spatiu de desenare in spatiul ferestrei de vizualizare
// x, y reprezinta coordonatele coltului stanga jos
// width, height reprezinta dimensiunea spatiului de desenare.
void glViewport(GLint x,  GLint y,  GLsizei width,  GLsizei height); 

// seteaza culoarea cu care va fi colorat tot ecranul la operatia de clear
void glClearColor(float r, float g, float b, float a);

 // implementeaza operatia de clear
void glClear(GL_COLOR_BUFFER_BIT);
```

__ATENTIE! Culorile in OpenGL sunt specificate ca float in intervalul 0 – 1__

Bufferul de culoare utilizat (atat in cadrul laboratorului dar si in mod uzual datorita limitarilor impuse de afisarea pe monitore) este RGBA32. Fiecare componenta (red, green, blue, alpha) ocupa 8 biti deci intervalul 0 – 255. Deci culoarea rosu (255, 0, 0) este reprezentata ca (1, 0, 0) pe placa video. Galben este (1, 1, 0) si tot asa.

### GLM

In grafica, matematica este folosita peste tot, de la simple matrici pentru rotatii pana la integrale infinit dimensionale pentru algoritmii folositi in industria filmului, de aceea ne dorim sa avem un suport de matematica robust, bine documentat si nu il ultimul rand cat  mai apropiat de formatul OpenGL. In loc sa scriem noi o librarie de matematica vom folosi libraria GLM. GLM ne ofera rotatii, translatii, vectori de dimensiune 2/3/4, matrici si multe alte functionalitati avansate (e.g. modele de zgomot). Vom folosi doar cele mai simple functionalitati in laboratoarele de la aceasta materie. 

``` cpp
glm::mat4 identity = glm::mat4 (1, 0, 0, 0, 
                                0, 1, 0, 0,
                                0, 0, 1, 0,
                                0, 0, 0, 1); 
glm::mat4 identity2 = glm::mat4(1); // short form for writing identity matrices           
glm::vec3 culoare = glm::vec3(1, 0.5, 1);
glm::vec2 directie = glm::vec3(-1, 1);
glm::vec3 pozitie = glm::vec3(100, 10, -20);
```



