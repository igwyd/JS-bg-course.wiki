# Массивы
**Массив** - это **объект** с цифровыми именами св-в
```
const myArray = [1, 2, 3] // Первый способ создания массива
console.log(myArray) // [1, 2, 3]

const myArray1 = new Array(1, 2, 3) // второй способ создания массива
console.log(myArray1) // [1, 2, 3]

const myArray = [1, true, 'Igor']
console.log(myArray) // [ 1, true, 'Igor' ]
console.log(myArray.length) // при создании массива добавляется св-во length = 3, оно равняется длине массива и будет изменяться если массив буде увеличиваться/уменьшаться
```
# Оператор сравнения массивов и объектов
```
const myArray = [1, true, 'igor']
const myArray2 = [1, true, 'igor']
myArray === myArray2 // false т.к. это разные массивы которые находятся в разных местах памяти.

const myArray3 = myArray
myArray3 === myArray // екгу
```