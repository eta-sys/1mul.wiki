Welcome to the 1mul wiki!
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
    