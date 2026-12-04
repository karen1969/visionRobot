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
