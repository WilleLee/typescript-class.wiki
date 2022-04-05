Welcome to the typescript-class wiki!

typescript -> predictable, easier to read, an upgraded version of JavaScript

npm init -> package.json 생성

npm install -g typescript -> typescript 설치

make tsconfig.json
{
 "compilerOption": {
  "module": "commonjs", // node.js를 사용하여 import, export
  "target": "ES2015", // 어떤 버전의 js로 컴파일?
  "sourceMap": true
 },
 "include": ["index.ts"], // 컴파일 과정에 어떤 파일을 포함시킬 것인지
 "exclude": ["node_modules"]
}

tsc : index.ts -> index.js

npm start 할 때마다 index.ts를 컴파일하고 실행하려면?

package.json
{
 ...
 "scripts": {
  "start": "node index.js", //start 할 때마다 노드에서 index.js 실행
  "prestart": "tsc" // start를 실행 하기 이전에 tsc (ts를 js로 컴파일) 먼저 실행
 }
}

- class 3

/index.ts/

const name = 'Orange',
  age = 13,
  gender = 'male';

const sayHi = (name, age, gender) => {
  console.log(`Hello, ${name}, you're ${age} years old and ${gender}.`);
};

sayHi(name, age); // typescript shows an error!

export {}; 

...

const sayHi = (name, age, gender?) => {...};
sayHi(name, age); // doesn't show any error here!

...

const sayHi = (name:string, age:number, gender:string):string => {
// parameters와 returned value의 데이터타입을 지정!
// 지정 타입에 맞지 않는 인수를 할당할 경우 error!
// much more predictable codes!
 return `hello, ${name}, you're ${age} and ${gender}.`;
};

console.log(sayHi('orange', 13, 'male'));

start 반복하는 거 싫어용

npm install tsc-watch --dev

/package.json/ (폴더 src와 dist 생성, index.ts는 src폴더로 옮김, 기존 index.js 제거)

"scripts": {
 "start": "tsc-watch --onSuccess \"node dist/index.js\" "
}

/tsconfig.json/

"include": ["src/**/*"]

class 6: the interface in TypeScript

/index.ts/

interface Human {
    name:string,
    age:number,
    gender:string
} // 인터페이스를 만들어 참조할 객체의 구조를 지정할 수 있음!

const person = {
    name: "Orange",
    age: 13,
    gender: "male"
};

//typescript is going to check whether the object person has the same structure of the interface Human!
const sayHi = (person: Human):string => {
    return `Hello, ${person.name}, you are ${person.age}, you are ${person.gender}!`;
};

console.log(sayHi(person));

export {};

class 6 classes

interface in ts는 js파일로 컴파일되지 않음
그러나 간혹 js파일에 해당 내용이 컴파일되기를 바랄 수 있음

/index.ts/

class Human {
    public name: string;
    public age: number;
    public gender: string;
    // 
    constructor(name: string, age: number, gender: string){
        this.name = name;
        this.age = age;
        this.gender = gender;
    }
}

const orange = new Human("orange", 13, "male");

const sayHi = (person: Human):string => {
    return `Hello, ${person.name}, you are ${person.age}, you are ${person.gender}!`;
};

console.log(sayHi(orange));

export {};

인터페이스 사용 -> ts 입장에선 더 secure함
class 형태로 인터페이스 형성 시 js 파일에서 확인 가능

한편 ts에서 어떤 변수를 public이 아닌 private 키워드로 지정하면 외부 호출 불가능
error! Property 'age' is private and only accessible within class 'Human'.


// Blockchain을 만들어보자!
// install crypto-js and import * as CryptoJS from "crypto-js";

class Block {
  public index: number;
  public hash: strng;
  public previousHash: string;
  public data: string;
  public timeStamp: number;

  static calculateBlockHash = (
    index: number,
    previousHash: string,
    timeStamp: number,
    data: string
  ): string => {
    return CryptoJS.SHA256(index + previousHash + timeStamp + data).toString();
  } // 객체를 생성하지 않고도 메서드 사용 가능(static)

  constructor(
    index: number,
    hash: strng,
    previousHash: string,
    data: string,
    timeStamp: number
  ){
    this.index = index;
    this.hash = hash;
    this.previousHash = previousHash;
    this.data = data;
    this.timeStamp = timeStamp;
  }
}

const genesisBlock:Block = new Block(0, "38258625", "", "Hello", 123456);

let blockchain: Block[] = [genesisBlock]; // blockchain = array of blocks

const getBlockchain = (): Block[] => blockchain;

const getLatestBlock = (): Block => blockchain[blockchain.length - 1];

const getNewTimeStamp = (): number => Math.round(new Date().getTime() / 1000);

export {};

// install crypto-js and import * as CryptoJS from "crypto-js";