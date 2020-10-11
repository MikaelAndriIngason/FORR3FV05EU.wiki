## 2.1) Grunnatriðin í 3D tölvugrafík
**A) Rasterization og ray-tracing**  
Rasterization breytir þríhyrningunum í 3D model-um í pixels eða punkta á 2D skjá. Hvert pixel er gefið upphaflega litagildið úr þríhyrninginum. Skyggingin fer svo eftir hverning ljósin í senuni hittir pixel-ið. 

Ray-tracing er tækni sem fær ljós í tölvum til að haga sér eins og í alvöru heimunum. Það virkar með því að líkja eftir raunverulegum ljósgeislum, með því að nota algorithm til að rekja þá braut sem geisli ljóss myndi fara í alvöru heimunum.  

Rasterization er miklu hraðara en ray-tracing or er því notað meira.  

━━  
**B) Hugtök**  
* **WebGL:**  
(Web Graphics Library) er JavaScript API til að birta gagnvirka 2D og 3D grafík innan vafra án þess að nota plug-ins.
* **GPU**  
(Graphics Processing Unit) er forritanlegur örgjörvi sem sérhæfir sig í að birta allar myndir á skjá tölvunnar.
* **GLSL**  
(OpenGL Shading Language) er "shading language" á háu stigi með syntax byggt á C forritunarmálinu. Með GLSL er hægt að kóða shaders.
* **Vertex**  
Punktur þar sem tveir eða fleiri sveigjur, línur eða brúnir mætast.
* **Primitive**  
Einföld rúmfræðileg form eins og teningur, strokka, kúla, keila, pýramídi og torus.
* **Fragment**  
Lítill hluti brotinn af eða aðskilinn frá einhverju.
* **Pixel**  
(Picture Element) minnsta byggingareiningin á skjánum þínum, þeir eru það sem mynda myndirnar á tölvuskjánum.
* **Clip space**  
WebGL er með sérstakt hnitakerfi sem kallast clip space. Öll gögn sem ná utan clip space-ið eru klippt af og ekki sýnt.
* **View frustum**  
Í 3D tölvugrafík er "view frustum" það svæði veraldarinar í tölvuni sem getur birtst á skjánum, það er sjónsvið myndavélakerfis.
* **Z-buffering**  
Tækni í tölvugrafíkforritun sem er notuð til að ákvarða hvort hlutur sést í senu eða ekki.
* **Right-hand coordinate system (RHS)**  
Algeng leið til að skilja stefnu ása í 3D rými.
* **Frame buffer**  
Hluti af RAM sem inniheldur bitmap sem keyrir myndbönd. Það inniheldur gögn sem tákna alla pixla í vídeórammanum.
* **Shaders**  
Tegund af tölvuforriti sem er notað til að skyggja í 3D senur til að framleiða viðeigandi stig ljóss, myrkurs og lita í mynd.
* **FPS. Afhverju er það mismunandi eftir t.d. bíómyndum og tölvuleikjum**  
(Frames per second) er notað til að mæla framerate, fjöldi af skjámyndum sem birtast á sekúndu. Tölvuleikir þurfa að hafa hærra FPS vegna þess að þeir taka inn input.
* **Refresh rate t.d. 60 Hertz**   
Mæling á tíðni (Hz), hversu of skjárinn endurteiknar sig á sekúndu. 60Hz myndi endurteikna sig 60 sinnum á sekúndu.  

━━  
**C) Rendering pipeline í WebGL útfrá JavaScript, GLSL, buffer, triangle, rasterizer, fragment shaders**  
Javascript byrjar á því að búa til gögn fyrir öll formin. 
Vertex shader tekur við og færir alla punktana á rétta staði or reiknar síðan t.d. liti, texture.
Síðan eru allir punktanir breyttir í þrýhyrninga, þá getur rasterization-ið byrjað að búa til pixels.
Fragment shaders setur síðan liti á hvert pixel, þegar það allt er búið þá er 2D myndin loksins kominn!

***

## 2.2) 3D hlutur með Three.js

* Kóði:  https://github.com/MikaelAndriIngason/FORR3FV05EU-Verkefni-2
* Síðan: https://mikaelandriingason.github.io/FORR3FV05EU-Verkefni-2/index.html


