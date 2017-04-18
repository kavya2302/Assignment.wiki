Progress in Software part:

We had planned to trigger key strokes programmatically after mapping the gestures with actions. We have been able to write code to trigger actions on OS and active applications.
Following is a code snippet to trigger the Key combination: Alt+Tab, to switch between active applications:
   

                                                                                                                           
                                                                                                                          



    BYTE keyState[256];
    GetKeyboardState((LPBYTE)&keyState);
 
             keybd_event( VK_TAB,
                          0x8F,
                          KEYEVENTF_EXTENDEDKEY | 0,
                          0 );
             keybd_event( VK_MENU,
                          0xB8,
                          KEYEVENTF_EXTENDEDKEY | KEYEVENTF_KEYUP,
                          0);
    

Following is a code snippet to trigger Play and Pause on Windows Media Player Application:

                                                                                                                           

                          //key_press


                          keybd_event( VK_MEDIA_PLAY_PAUSE,
                                       0xB3,
                                       KEYEVENTF_EXTENDEDKEY | 0,
                                       0 );



                           //key_release


                           keybd_event( VK_MEDIA_PLAY_PAUSE,
                                        0xB3,
                                        KEYEVENTF_EXTENDEDKEY | KEYEVENTF_KEYUP,
                                        0 );

Actions need to be coded for both key press and release.

We are also parallely working on Button signals and Gesture Trainer.
Once done, we need to map the both, dynamically as the user gives his or her preferences.

Dependent variables of our system would be:
Task completion time – Measure of time starting from user performing an action using wiimote till the corresponding task getting completed on laptop.
Accuracy – Measure of how accurately the gesture was recognized by our system and if it was differentiated from other gestures.
Task retries – If a correct gesture was not recognized by our system then how many retries were needed by the user to get the gesture recognized.

Independent variables of our would be:
Design of the UI provided by us.
Design of the wii mote and it connection to the laptop via bluetooth.
Gesture options and Application options provided by us.
Feedback from the laptop.

Experimental Design:
We can provide gesture recognition for 2 different applications for 2 different groups and measure the accuracy, ease of operation and time taken to learn and use the same.

Correlational Design:
We can provide the application to a set of people and then interpret the data for different age groups, gender and based on their prior knowledge on using a laptop.

Method Section:
We execute our user study with 10 people, the independent variables in this case would be the age of the users,(21-25) and (25-30), gender, (M/F). We give 2 different Operating Systems and several application to test the gestures and actions. The dependent variable would be the accuracy and task completion time, we can also make a note of the number of tries. This data can then be analysed based on parameters like accuracy, time to decide how good our Gesture Recognition System is.