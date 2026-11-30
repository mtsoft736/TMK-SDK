# TMK-SDK
### Truxa Minimal Kernel SDK for creating programs

----------------------------------------------------------

#### 1) mathlibs/libfactor
libfactor is a library that calculates the factorial of a number n. It includes the CalcFactorial() function, which is called by passing a number: CalcFactorial(int NumberInput). The function returns the factorial of the number or 1 if an error occurs.

Example of use:
```c
#include <stdio.h>
#include "libfactor.h"

int main(void) {

    int Number;

    printf("Enter a number: ");
    scanf("%d", &Number);

    int Result = CalcFactorial(Number);

    if (Result == 1) {
        printf("Invalid input!\n");
    } else {
        printf("Factorial: %d\n", Result);
    }

    return 0;
}
```

#### 2) mathlibs/libpower
THE libpower LIBRARY CURRENTLY SUPPORTS ONLY NON-NEGATIVE EXPOSANTS!!

SUPPORT FOR NEGATIVE EXPOSANTS WILL BE ADDED IN THE FUTURE

Example of use:
```c

#include <stdio.h>
#include "libpower.h"

int main(void) {

    int zaklad;
    int mocnitel;
    int vysledek;

    printf("TMK SDK - libpower demonstration\n");
    printf("---------------------------------\n");

    printf("Enter base: ");
    scanf("%d", &zaklad);

    printf("Enter exponent: ");
    scanf("%d", &mocnitel);

    vysledek = CalcPower(zaklad, mocnitel);

    printf("\nResult: %d\n", vysledek);

    return 0;
}
```
