int switch1=2;
int switch2=3;
int led=9;
int read1;
int read2;
int j=0;
void setup() {
  Serial.begin(9600);
  pinMode(led,OUTPUT);
  pinMode(switch1,INPUT);
  pinMode(switch2,INPUT);

  // put your setup code here, to run once:

}

void loop() {
read1=digitalRead(switch1);
Serial.println(read1);
delay(300);
if (read1==0){
  j=j+1;
  analogWrite(led,j);
}


read2=digitalRead(switch2);
Serial.println(read2);
delay(300);
if (read2==0){
  j=j-1;
  analogWrite(led,j);
}

  // put your main code here, to run repeatedly:

}

