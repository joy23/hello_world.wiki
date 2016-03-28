###### 1. Cхема прецедентов.

Эта схема описывает актеров, участвующих в системе и различные функции, необходимые актерам для взаимодействия с системой.
В нашем случае есть один актер (пользователь), который скачал себе приложение. С помощью приложения актер может:
  * Загрузить файл
  * Зашифровать файл
  * Получить ключ
  * Расшифровать файл
  * Открыть файл


![Рис.1 - схема прецедентов](http://cs633130.vk.me/v633130767/2b652/7mhkOrfDoTc.jpg)

Рис.1 - схема прецедентов

<details> 
  <summary>Код на PlantUML </summary>
'''
  @startuml
left to right direction
skinparam packageStyle rect
actor user
rectangle прецеденты {
 usecase Загрузить_файл
usecase Зашифровать_файл
usecase Получить_ключ
usecase Расшифровать_файл
usecase Открыть_файл
}
user -> Загрузить_файл
user -> Зашифровать_файл
user -> Получить_ключ
user -> Расшифровать_файл
user -> Открыть_файл
@enduml
'''
</details>

<details> 
  <summary>Q1: Whate is the best Language in the World? </summary>
   A1: JavaScript <Enter> A@:
</details>