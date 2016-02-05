A recursive function is one that calls itself.
Example:
int i = 0;
void message()
{
if (i < 5)
{
cout << "Hello, this is a recursive function \n";
message();
i++;
} else 
{
cout << "Done.";
}
}

int factorial (int n)
{
if (n==0) return 1;
else return n*factorial(n-1);
}