# tys
Test your skills
# Скрипт для тестирования своих знаний.

### Функции:
  - Выбор ответа
  - Подсчет ответов
  - Ввод имени
  - Сохранение промежуточного результата
  - Загрузка файла вопросов
  - Рейтинг опрошенных
  

***
  
### Интерфейс программы:

 ```javascript
class Tys{
   construct(){
     // questions
     // answers
     // name
     // ratings
   }
   // методы
   loadQuestions(){}
   chooseAnswer(){}
   calcAnswers(){}
   inputName(){}
   saveResult(){}
   getRatings(){}
 }
```

### Свойство _questions_

```javascript
/* Массив объектов с вопросами */
/* Объект вопроса:  */
   question:{
    id(Number)
    title(String) // Заголовок вопроса (строка)
    answers(Array) // Варианты ответов (массив объектов ответов)
   };
   answer(объект ответа): {id(Number),title(String),correct(Boolean)};
```

### Свойство _answers_
```javascript
// Массив объектов ответов
// Объект ответа: 
{questId(Number),answersIds(Array)}
```
  
### Свойство _name_
```javascript
 //Строка с именем пользователя
```
### Метод _loadQuestions_
### Метод _chooseAnswer_
### Метод _calcAnswers_
### Метод _inputName_
### Метод _saveResult_
### Метод _getRatings_
*** 
Программа использует паттерн PubSub, и реализует шину событий.




