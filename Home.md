Welcome to the Code wiki!
// Import stylesheets
import './style.css';

// Write Javascript code!
const appDiv = document.getElementById('app');
appDiv.innerHTML = `<h1>JS Starter</h1>`;

let arr = [1, 2, 3];
let arrR = arr.reduce((prev, next) => prev + next, 0);
console.log(arrR);





let arr1 = [{id:'pippo'}, {id:'pippo'}, {id:'luca'},{id:'x3'},{id:'pippo'}];

let count = 0;
let arrR1 = arr1.reduce((obj, next) => {
 
  obj[next['id']] = obj[next['id']] ? obj[next['id']]+1 : 1;
  return obj;
},{});
console.log(arrR1);