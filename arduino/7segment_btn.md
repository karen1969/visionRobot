## 버튼 클릭하면 숫자 증가

```c

int SEG_PIN[7] = {3,4,5,6,7,8,9};
int BTN_PIN = 2;
int count = 0;

//0~10 숫자 표현
const int digitArr[10][7] = {
  {0,0,0,0,0,0,1},    //0
  {1,0,0,1,1,1,1},    //1
  {0,0,1,0,0,1,0},    //2
  {0,0,0,0,1,1,0},    //3
  {1,0,0,1,1,0,0},    //4
  {0,1,0,0,1,0,0},    //5
  {0,1,0,0,0,0,0},    //6
  {0,0,0,1,1,1,1},    //7
  {0,0,0,0,0,0,0},    //8
  {0,0,0,0,1,0,0},    //9
};

void setup() {
  // input 모드
  pinMode(BTN_PIN, INPUT_PULLUP);

  // output 모드
  for(int pin=3; pin<=9; pin++){
    pinMode(pin, OUTPUT);  
  }

  // 세그먼트 꺼짐
  for(int pin=3; pin<=9; pin++){
    digitalWrite(pin, HIGH);
  } 
}

//지정된 숫자 출력
void timeDisp(int count){
    for(int j=0; j<7; j++) {
      digitalWrite(SEG_PIN[j], digitArr[count][j]); 
    }
}

void loop() {
  // 버튼 상태 확인
  int state = digitalRead(BTN_PIN);
  delay(100);

  // 버튼이 눌린상태이면
  if ( state == LOW ) {
    count = ++count % 10;
    timeDisp(count);
  } 

  // 다른 작업 처리
  delay(1);
}
```

<img src="https://github.com/karen1969/visionRobot/blob/main/arduino/images/7세그먼트숫자출력_버튼.drawio.png">


### 버튼 상태 저장하여 비교 
- preState 변수가 추가되었음
- 버튼 다운 시에 동작 : state:LOW,  preState: HIGH
- 버튼 업 시에 동작 : state:HIGH,  preState: LOW
  
```c
int SEG_PIN[7] = {3,4,5,6,7,8,9};
int BTN_PIN = 2;
int count = 0;
int preState = 0;

//0~10 숫자 표현
const int digitArr[10][7] = {
  {0,0,0,0,0,0,1},    //0
  {1,0,0,1,1,1,1},    //1
  {0,0,1,0,0,1,0},    //2
  {0,0,0,0,1,1,0},    //3
  {1,0,0,1,1,0,0},    //4
  {0,1,0,0,1,0,0},    //5
  {0,1,0,0,0,0,0},    //6
  {0,0,0,1,1,1,1},    //7
  {0,0,0,0,0,0,0},    //8
  {0,0,0,0,1,0,0},    //9
};

void setup() {
  // input 모드
  pinMode(BTN_PIN, INPUT_PULLUP);

  // output 모드
  for(int pin=3; pin<=9; pin++){
    pinMode(pin, OUTPUT);  
  }

  // 세그먼트 꺼짐
  for(int pin=3; pin<=9; pin++){
    digitalWrite(pin, HIGH);
  } 
}

//지정된 숫자 출력
void timeDisp(int count){
    for(int j=0; j<7; j++) {
      digitalWrite(SEG_PIN[j], digitArr[count][j]); 
    }
}

void loop() {
  int state = digitalRead(BTN_PIN);
  //delay(150);

  // 연속으로 빠르게 누르거나 계속 누르고 있는 경우를 해결하기 위해 이전 상태를 비교
  //if ( state == LOW && preState == HIGH ) {   // 버튼 DOWN시에 동작
  if ( state == HIGH && preState == LOW ) {     // 버튼 UP시에 동작
    count = ++count % 10;
    timeDisp(count);
  } 
  preState = state;

  // 다른 작업 처리
  delay(1);
}


```
