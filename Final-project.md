# 跟隨機器人
## 概念
要做出一個做出命令即會跟著人走的功能，以及可用手勢形狀來跑出那個形狀的功能

## 實作
做的時候中間就遇到一個很大的問題：車子壞了，故時間很緊湊，(之前都只能趁別人不用車子時用別人的)到倒數兩天才有車子可以用。
想先做第一個，也就是跟隨人的功能，想法是利用超聲波sensor感測保持距離，利用紅外線sensor確認人左轉右轉的方向，利用Xbee傳命令給車子。

source code:
超聲波的:http://learn.parallax.com/tutorials/language/propeller-c/propeller-c-simple-devices/sense-distance-ping

紅外線的:http://learn.parallax.com/tutorials/robot/activitybot/activitybot/navigate-infrared-flashlights/build-ir-sensor-circuits

Xbee的:lab11的2.5的code

實作時主要遇到兩個問題:
1.超聲波感測器一直擋到紅外線感測器
2.紅外線感測器非常不靈敏
改善方法:拆掉改裝超聲波感測器、把紅外線感測器線路上的電組改小

但仍無法讓它跟隨人，感測距離、方向不夠靈敏，於是我用書代替腳來讓它跟隨

由於第一個功能遲遲無法完善，第二個功能只有做簡單的輸入命令來做動作而已(如輸入a，它就跑"A"的形狀)

## 展示
有展示出跟隨書本的功能以及輸入命令就會跑形狀的功能

## Code
/#include "simpletools.h"
/#include "servo.h"
/#include "fdserial.h"
/#include "wavplayer.h"
/#include "servodiffdrive.h"
/#include "ping.h"                             // Include ping header
/#include "abdrive.h"  
/#define PIN_SOUND       26 // pin for the speaker, default=26
/#define PIN_XBEE_RX      0
/#define PIN_XBEE_TX      1
/#define PIN_SERVO_LEFT  14
/#define PIN_SERVO_RIGHT 15
/#define PIN_SERVO_MID 16

int irLeft, irRight;                            // Global variables
int distance, setPoint, errorVal, kp, speed;
char char2lowercase (char c);

volatile int ch;
volatile int XeeChange=0;
volatile int cmDist=0;
volatile int turn=0;
volatile unsigned int lockR;            // Lock ID 
int DO = 22, CLK = 23, DI = 24, CS = 25;        // SD I/O pins
int * cog_ptr[8];
const char *WAVfile[] = {"jagger.wav","somebody.wav","callme.wav","rolling.wav","origin.wav","techloop.wav"};       // Set up techloop string
int degree[] = {1080,1260,1440,1620,1800,
                1620,1440,1260,1080,900,
                720,540,360,180,0,
                180,360,540,720,900};
int degreeindex=0;
int pinLeft, pinRight, rampLeft, rampRight;   // Variables shared by functions
volatile fdserial *xbee;

void XBee();

void robot();
void PING();
char char2lowercase (char c);
void lin();
void right();
void left();
int main (void) {
  int start=0;
  xbee = fdserial_open(PIN_XBEE_RX, PIN_XBEE_TX, 0, 9600);
  sd_mount(DO, CLK, DI, CS);                      // Mount SD card
  drive_pins(PIN_SERVO_LEFT, PIN_SERVO_RIGHT);    // Set the Left and Right servos
  print("\n=================================\n");
  print("  Player \n");
  print("=================================\n\n");
  print("input '1'=following  '2' =stop \n      'a' =run 'A'  'q' =run 'q'");
  
  low(26);                                      // D/A0 & D/A1 to 0 V
  low(27);
  setPoint = 6;
  
  cog_ptr[1] = cog_run(&XBee,32);
  
  while(1)
  {
    if(XeeChange)
    {

      ch = char2lowercase(ch);
      switch ((char) ch)
      {
        case '1':
          start=1;   
          break  ; 
        case '2':
          start=0;   
          servo_stop();
          break;
        case 'a':
          start=0;
          servo_speed(14,50); //run at speed = 50 for 2s
          servo_speed(15,-50);
          pause(1700);
          servo_speed(14,50);
          servo_speed(15,50);
          pause(1250);
          servo_speed(14,50);
          servo_speed(15,-50);
          pause(1700);
          servo_speed(14,-50);
          servo_speed(15,50);
          pause(400);
          servo_speed(14,-50);
          servo_speed(15,-50);
          pause(600);
          servo_speed(14,-50);
          servo_speed(15,50);
          pause(700);
          servo_stop();
                     
          break;
        case 'q':
          start=0;
          lin();
          left();
          lin();
          right();
          lin();
          right();
          lin();
          right();
          lin();
          servo_stop();
          break;
        case 'g':
          start=0;
          lin();
          servo_stop();
          break;
        case 'r':
          start=0;
          right();  
          servo_stop(); 
          break;
        case 'l':
          start=0;
          left();  
          servo_stop(); 
          break;  
        default:
           print("%c", (char) ch);
      }
    }                
      XeeChange = 0;
      if(start==1){
      freqout(11, 1, 38000);                      // Left IR LED light
        irLeft = input(10);                         // Check left IR detector
         freqout(2, 1, 38000);                       // Repeat for right detector
           irRight = input(3);
  
         
          distance = ping_cm(8) ; 
        if(irLeft==1)
         {servo_speed(14, 30); 
         servo_speed(15, 30);  
           pause(300);
           servo_stop();
           }
        if(irRight==1)
         {servo_speed(14, -30); 
          servo_speed(15, -30);  
          pause(300);
          servo_stop();
          }     
        else if(distance>setPoint)
            {servo_speed(14,50); //run at speed = 50 for 2s
         servo_speed(15,-50);}              // Limit top speed
         else if(distance<setPoint) 
           {servo_speed(14,0); //run at speed = 50 for 2s
             servo_speed(15,0);} 
          print("%c irLeft = %d, irRight = %d   distance = %d ",       // Display detector states
           HOME,       irLeft,       irRight,         distance);
         pause(50);  
       }  
   
    pause(1);
   }       

  return 0;
}

void lin(){
            servo_speed(14,50); 
          servo_speed(15,-50);
          pause(1000);}
void right(){
            servo_speed(14,50);
          servo_speed(15,50);
          pause(835);}
void left(){
            servo_speed(14,-50);
          servo_speed(15,-50);
          pause(835);}

void XBee(){
   
   putchar(CLS);
   fdserial_rxFlush(xbee);
   while(1){
     ch = fdserial_rxChar(xbee);
     XeeChange = 1;
     fdserial_txChar(xbee, ch);
     fdserial_txFlush(xbee);
   }
}  

 

void robot(){
  lockR = locknew();                              // Check out a lock
  servo_angle(PIN_SERVO_MID, 900);                // Turn the standard servo to 90 degrees
  servo_stop();                                   // Close those Cogs which control the servo 
  cog_ptr[7] = cog_run(&PING,16);                 // Ask a cog to run the function PING()
  while(1){
    pause(10);
    while(lockset(lockR));                        // Set the lock
      if(cmDist>=40){               
        drive_speeds(50, 50);                     
        pause(100);
        turn = rand()%2;
      }
      else if(cmDist>=20){
        if (turn)
          drive_speeds(50, -50);          
        else
          drive_speeds(-50, 50);
        pause(100);
      }
      else
      {
        drive_speeds(-50, -50);          
        pause(100);
      }
      servo_stop();
      degreeindex=(++degreeindex)%20;
      servo_angle(PIN_SERVO_MID, degree[degreeindex]);
      pause(50);
      servo_stop();
      cog_ptr[7] = cog_run(&PING,16);    
      lockclr(lockR);

  }    
}  

void PING(){                //Use Ping))) to measure distance
  while(lockset(lockR));   //Set the lock 
    cmDist = ping_cm(17);   //get the distance
    lockclr(lockR);        // Clear the lock
    cog_end(cog_ptr[7]);    //close itself
}  


char char2lowercase (char c) {
	return ('A'<=c && c<='Z') ? c+32 : c;
}
