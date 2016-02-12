#include <cmath>

abs(y) = |y|
fmod(x,z) -- returns the remainder of x/z, ex: fmod(11,5)=1
log(x)
pow(a,b) = a^b
sqrt(x) = x^1/2
tan(x)
cos(x)
sin(x)

Random Number
#include <cstdlib>
rand() -> Returns INT value
[{rand() % (MaxVal - MinVal + 1)} + MinVal]
rand()%(10-1+1)+1; or rand()%10+1;

Practical use:
int Min = 1;
int Max = 10;
int y   = rand() % (Max - Min + 1) + Min;

Seed is passed for different random numbers:
srand sets the seed. srand(seed);
Then, when you call rand, it uses that seed.
The seed is usually time, unless you intentionally want the random numbers to always be the same random numbers.
EXAMPLE:
#include <cstdlib>
#include <ctime>
srand(time(NULL));
int Min = 1;
int Max = 10;
int y   = rand() % (Max - Min + 1) + Min;

Scope of the variable is limited to the { and }