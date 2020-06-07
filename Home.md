## Игра Lander  
В проектът се използва библиотеката [SFML](https://www.sfml-dev.org/learn.php) за създаването и изрисуването на обектите.

## Допълнително написани класове
***
### Lander - Класът съдържа информация за кораба, който е оправляван от играча.
***
### Член-данни
* sf::Vector2f fLanderThrustVector - вектор на тягата
* sf::Sprite fLanderSprite - Обектът на кораба - геометричната фигура(определя се от снимката) + изображението върху нея.
* sf::Texture fLanderTexute - изображението на кораба.
* sf::Texture fLangerWithEngineTexure - изображение на кораба с вкючен двигател.
***  
* fThrust - Tласъкът на двигателя измерен в нютони.
* fMass - Масата на кораба измерена в килограми
* fGravityAcceleration - Гравитационното ускорение на мястото на приземяване.
* fWeight - Теглото на кораба (масата * гравитацията) - Пресмята се автоматично
* fResultantForcе - Резултатната сила на двигателя(тласък - тегло) - Пресмята се автоматично(измерва се в нютони).
* fAcceleration - Ускорението на ракетата (измерено в мерър/секунда^2)
* fLanderRotation - Градуси на завъртане на кораба.
* engineOn - Състояние на двигателя - вкючен/изкючен.
### Методи
* Lander(float thrust,float mass,float gravity) - Конструкторът създава кораб със съответните характеристики.
* void CalcVecs() - Пресмята резултатната сила, ускорението и вектора на тягата за кораба.
* void EngineOn() - Подменя картинката на кораба с тази с включен двигател.
* void EngineOn() - Подменя картинката на кораба с тази с изключен двигател.
* void changeGravity(float newGravity) - Променя гравитацията(която променя горните сметки).
* changeRotation(int newRotation) - Променя ъгъла на завъртане на кораба/ Завърта кораба.
* changeThrust(float newThrust) - Променя тласъка на двигателя.
* changeMass(float newMass) - Променя масата на кораба.
* getLanderWidth() - Връща ширината на кораба.
* getAcceleration() - Връща ускорението на кораба.
* getThrust() - Връща тягата на кораба.
* getRotation() - Връща завъртането на кораба.
* getPosition() - Връща позицията на кораба.    

***
### Terrain - класът съдържа информация за геометрията и цвета на терена.
***
void newRandomTerrain(unsigned int levelWidth, unsigned int levelHeight, float triangleWidth) - Методът в класа гинерира произволен терен по зададени големината на екрана и ширината на триъгълниците, от които е изграден теренът. 
 
***
### Level- класът съдържа Terrain и е предназначен за добавянето на допълнителни елементи.
***
* void newRandomTerrain(unsigned int levelWidth, unsigned int levelHeight, float triangleWidth) - Методът в класа гинерира произволен терен по зададени големината на екрана и ширината на триъгълниците, от които е изграден теренът.  
 
***
### TextAndMessages - Класът представлява текст със подадените параметри.
***
* TextAndMessages(const char* text, int size, unsigned int positionX, unsigned int positionY, sf::Color color);
* void chageTxt(const char* text) - Променя изписаният текст.
* void chagePosition(unsigned int positionX, unsigned int positionY) - Променя позицията на текста.
* void chageSize(int size) - Променя размера на текста.
* void changeColor(sf::Color newColor) - Променя цвета на текста.
* void create(const char* text, int size, unsigned int positionX, unsigned int positionY, sf::Color color) - Създава текст с посочените параметри
* sf::Text getText() - Връща обекта "sf::Text"(за подаване на функцията за render) с параметрите зададени с останалите функции.  
 
***
### UI - Класът съдържа интерфейс елементи за кораба
***
* TextAndMessages startGameMsg - съобшението, показано преди играта да започне.
* TextAndMessages endGameMsg - съобшението, показано при край на играта на кораба.
* TextAndMessages XVelocityText - текст, показващ хоризонталната скорост на кораба.
* TextAndMessages YVelocityText - текст, показващ вертикалната скорост на кораба.
* TextAndMessages RotationText - текст, показващ завъртането на кораба.
* void XVelDriver(float movementVecX) - контролира графичния скоростомер(вертикална скорост)
* void YVelDriver(float movementVecY) - контролира графичния скоростомер(хоризонтална скорост)  
 
***
### Button - Класът съдържа елементите на бутон
***
* Button(const char* notPressedImage,const char* pressedImage, float positionX, float positionY);
* void create(const char* notPressedImage, const char* pressedImage, float positionX, float positionY) - Създава бутон с посочените агрументи
* void setPos() - Задава позицията на бутона(горен ляв ъгъл).
* sf::Sprite getSprite() - Връща графичния обект на бутона(за подаване на функцията за render).
* bool isClicked(float mouseX, float mouseY, bool click) - Показва дали бутонът е натиснат.  

***
### AIPlayer - Класът риземява корабът самостоятелно.
***
* bool isRunning - дали класът управлява кораба.
* bool left - копчето, което кластът иска да натисне за да приземи кораба.
* bool right - копчето, което кластът иска да натисне за да приземи кораба.
* bool up - копчето, което кластът иска да натисне за да приземи кораба.
* void calcNextMove(Lander& lander, sf::Vector2f& movementVec) - пресмята комбинацията от натискане копчета за призеняването на кораба.  

***
### LanderGame - Главният клас на играта.
***
* void startGame() - Стартира играта.
* float maxImpactX - Параметър за успешно приземяване на кораба.
* float maxImpactY - Параметър за успешно приземяване на кораба.
* float maxRotation - Параметър за успешно приземяване на кораба.