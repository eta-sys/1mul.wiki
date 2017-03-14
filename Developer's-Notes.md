# Developer's Notes
  mul runs as an interpreter, reading user's program row-by-row and executing row content. 
Next will trough light at main idea.

## main.c  
Main program has to initialize hardware, file system and mul machine. Then it runs in an infinite loop checking inputs and calling mul(). 

    main(){
        HDinit();
        initFS();
        mulInit();
        while(TRUE){
             doIns();
             mul();
        }
    }

    myInterrupts(){
        if(timerInterrupt) doTimers();			// every 250uS
        if(consoleInterrupt) rock();
    }
    
doIns() sets all digital (in overall count up to RANGE) and analog (in overall count up to RANGE) inputs in current state. This is done once per mul() cycle, so all the checks inside mul program can be done at same input conditions.
	Main program has to contain also an interrupt routine.  A HD timer initialized in HDinit() should fire every 250uS to call mul's doTimers(). Console incoming data should trigger mul's rock().

## mul.c
mul.c programs serve tasks named Jobs in overall count up to NUM_TASK including console Task0  in order that user stated in mul-program.
	It contains next programs given in order of dependence: 
* **mul()**
main navigation cycle which  performs in-row move, row-to-row and task-to-task switch.
* **mulSentence()**
sub, called from mul() if an mul expression encountered
* **rock()**
console interrupt routine
* **mulInit()**
Loads mul program (if one presents), initial sets row and stack pointers and zeroes all the mul variables.
* **doTimers()**
250uS HDTimer interrupt routine. Updates timer's values 
allTimers[u16]
	and timer's flags 
RANGE myTimers 
	in overall count RANGE+NUM_TASK, as each task has a hidden extra timer used by HALT 	mul commands. Additional it runs the Real Time Clock.
* Several help functions  **push(), pop(), loadTimer(), clearTimer(), getIndex(), breakCheck()**.