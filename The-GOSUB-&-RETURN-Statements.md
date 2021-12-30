GOSUB [line #] = Go to subroutine on [line #].

This statement will temporarily transfer control to the given subroutine.  [line #] can be any expression that evaluates to a number, and a runtime error will occur if that line number doesn't exist.  Control will transfer back to the next line number after the GOSUB when a RETURN is called.  Attempting a RETURN without a corresponding GOSUB will generate a runtime error.
