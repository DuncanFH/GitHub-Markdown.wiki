# This is a *header*

this is plain 'ole paragraph text.

... and this:

- is
  
- a
  
- list
  
  - which can contain sub-items
    
    - and sub-sub-items
      
      - and sub-sub-sub -- you get the point

Use the <kbd>Enter</kbd> key to go back in these lists

> Quotes are important. use the <kbd>Shift</kbd> + <kbd>.</kbd> keys to write a `>` symbol, and all text that follows will be enclosed in a *block quote* format such as this.
> 
> > You can even nest them like we see in email threads.

Horizontal Bar

---

Tables

| Operation | A   | B   | x   |
| --- | --- | --- | --- |
| `AND` | 0   | 1   | 0   |
| `OR` | 0   | 1   | 1   |

By typing:

> ````typescript`
> 
> ....some code here... followed by
> 
> ```` `

We can do the things like this:

```typescript
VAR_GLOBAL

    gCycleTime_us		: UINT;		// Cycle Time (in Microseconds [µs] )
    gCycleTime_100ns		: ULINT;	// Cycle Time (100 Nanoseconds [ns] )

    // SECURE ACCESS PROFILE INFORMATION
    giSecurityLvl		: INT:=1;	//Start off unauthorized (0 = authorized, 2 = welcome commissioning screen)
    gstrMACaddress		: STRING;	//media access control address 
    gstrIpAddress		: STRING;	//Wi-Fi network IP

    // INPUT/OUTPUT (I/O) DATA STRUCTURES - ANYTHING DEFINED IN THESE STRUCTS SHOULD BE OF TYPES THAT MAP BACK TO SPECIFIC TERMINALS
    gstInputs			AT %I*	: TInputs;
    gstOutputs			AT %Q*	: TOutputs;

    // PROGRAM INTERFACE DATA AREAS
    gstProcessData		: TProcessData;

    // Alarm Interface Data area
    gstAlarmFlags		: TAlarmData;

END_VAR
```

`typescript` seems to be the closest matching language to *structured text* (`*.st`)