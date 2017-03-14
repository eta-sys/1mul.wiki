# Developer's Notes
  mul runs as an interpreter, reading user's program row-by-row and executing row content. 
Next will trough light at main idea.

## main.c  
Main program has to initialize hardware, file system and mul machine. Then it runs in an infinite loop checking inputs and calling mul(). 

    main()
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
loads mul program (if one presents), initial sets row and stack pointers and zeroes all the mul variables.
* **doTimers()**
250uS HDTimer interrupt routine. Updates timer's values 
allTimers[u16]
	and timer's flags 
RANGE myTimers 
	in overall count RANGE+NUM_TASK, as each task has a hidden extra timer used by HALT 	mul commands. Additional it runs the Real Time Clock.
* Several help functions  **push(), pop(), loadTimer(), clearTimer(), getIndex(), breakCheck()**.  

### push() & pop()

mul sustain a 2-dimentional array named rowStack[task, struct{task, row, position}]  range of [NUM_TASK][STACK_DEPTH]. STACK_DEPTH defined up most in mul.c as =8.
An additional array rowStackIndex[taskNindex,..., task1index, task0index] holds each task's current index in stack. Those arrays are dedicated to track each task's load row and position-in-row when task is forced to load itself to execute.  
	The bottom of each task's stack (i.e. rowStack[task][0].task) holds next task to load.
	The first position in stack (i.e. rowStack[task][1]) holds common task entry point row and position (where first time J1...J7 found).  
	Each call from a task to a  subroutine in user's mul program increments rowStackIndex[task] , then pushes in stack return row and in-row position after call instruction. Then loads subroutine's first row, to execute sub.  
	If a task is halted, its task-corresponding bit in 'halt' variable is set. The row and position where halt occur are pushed in stack too. In case halt caused by one halt instruction waiting an event or/for a time-out left-most 2 bits from task-field in   

    rowStack[task][rowStackIndex[task]].task<bits6,7>  
  
 are set according to halt cause. So next cycle the task is loaded and mul detects that task is halted checking  
 
    rowStack[task][rowStackIndex[task]].task<bit 6>  

 mul knows it have to check if the halt condition still persist. Same situation when a task's halt timer expire – it can check  

     rowStack[task][rowStackIndex[task]].task<bit 7>  
 
to see if task is waiting for it, then release task if yes.  
  The top of each task's stack holds task's row and position to load  
  push(task) and pop(task) serve to make and retrieve a record to/from task's stack.   

**How all works:**
	At power-up mulInit() is called. It sets all processor pins as digital inputs and clears mul variables. An interface usually an USART is initialized as console interface at 9600, 8N1. Pipe P0 is attached to it.     
	Next mulInit() tries to fetch mul-program “main.ml” from File System or from FLASH. The address of each row beginning is written to pointers array m_program[M_ROWS] starting from index 1 for first row address upward. At the end of this procedure variable maxRowN is set to show last row number available, so mul could prevent a jump outside user's main.ml program.  
	If main.ml read was done successful begins Stack load such way:  

	1. rowStack[0][0].task=0;	// task0 will call itself for now  

	2. read m_program[] until a mark for a Job beginning found in format “Jn<spc>” or “Jn,” or “J<crlf>” 

	3. set rowStack[0][0].task=n;		// task0 will call Jn  

	4. set rowStack[n][0].task=0;		// taskN will roll back to task0  

		4.1. rowStack[n][1].row=row;		// taskN common in-point row  

		4.2. rowStack[n][1].position=0;		// taskN common in-point position in row  


as this is first user Job, we wold like to make it those Job which will execute all rows until current row i.e. the common beginning initialization job in mul program. So we assign   

    1. stopPos.task = n;  // default task will start from row 1 and will do the set-up jobs  
    2. stopPos.position = 0;  
    3. stopPos.row = 1;  
    4. stopPos is a structure used when debugging a mul program, executing it step-by-step.  


We continue reading m_program[ ] looking for other jobs. Each time we found a new one we rewrite  
 
	* rowStack[pre-task][0].task=newTask;	// previous task will load new one
	* newTask[newTask][0]=task0;		// new one will roll back to task0

Next runs mul() program. Mul() works over a RAM buffer named myRow[] in which current task loads appropriate m_program row.  Each time mul() was called it starts with loading task0. Most the time task0 is blocked, except when user sends data to console and rock() do not know what to do with this data. Then rock() releases task0. Task0 loads console buffer to myRow and executes it. No mater is task0 blocked or not finally it passes execution to task written it its 

    rowStack[0][0] task.  

When mul encountered that should pass to task0 (roll-over) it returns.  
One cycle was done.  
In general mul() sustains in-row, row-to-row and task-to-task navigation. If it don't knows what to do with current row content, it calls mulSentence(). MulSentence() covers all the mul instructons as per User manual. To process math and string expressions it uses math$Expressions(). More over if a sentence does not fit to any instruction pattern it passes sentence 'as is' to math$Expressions() to produce a result back to mul().  

    Mul does not use standard C-lib functions, rather those from mySubroutines.c. So you are not forced to include most standard C-libs.  

