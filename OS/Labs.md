#### Lab 1
```c
struct Command
{
      char *name;
      char *description;
      // return -1 to force command prompt to exit_
      int (*function_to_execute)(int number_of_arguments, char** arguments);
int num_of_args ;
```
`{ "help", "Display this list of commands", command_help, 0 },` -> example of a command, write it in `commands.c` 
implement ` command_help` in `commands.c` and write its definition in `commands.h` like this:
`int command_help(int , char **);` 
`arguments[0]` holds command name
in `cprintf`: 
- `%s` print variable after `,`
- `%d` print integer after `,`
```c
{"add", "To add two numbers", command_add, 0},
int command_add(int , char **);

int command_add(int number_of_arguments, char **arguments){
	int n1 = strtol(arguments[1],NULL,10);
	int n2 = strtol(arguments[2],NULL,10);
	int result = n1+n2;
	cprintf("%d + %d = %d\n",n1,n2,result);
	return 0;
}
```
> do we have to memorize the Helper Functions?