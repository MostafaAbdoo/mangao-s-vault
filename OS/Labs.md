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

#### Lab 2
Pointers have fixed size of 4 bytes, so when u increment u increment by 4.
u can access struct members using`->` (as a pointer) // `.` (as a variable)
`pa = va - kernel base`
> read the code for the lab examples

```c
// read block of chars from memory
int command_rblk(int number_of_arguments, char **arguments){
	unsigned int address = strtol(arguments[1],NULL,16);
	int size = strtol(arguments[2],NULL,10);
	unsigned char *ptr = (unsigned char *)(address); // the input is virtual address
	for(int i = 0; i<size;i++){
		cprintf("value at virtual address %x = %c\n",ptr,*ptr);
		ptr++;
	}
	return 0;
}

// save array of integers in memory from a given address
// global so u save multiple arrays
unsigned int *adddress = (unsigned int *)0xF1000000;
int create_array_int(int number_of_arguments, char **arguments){
	
	for(int i = 1; i<number_of_arguments;i++){
		*adddress = strtol(arguments[i],NULL,10);
		cprintf("Value at %x is %d\n",adddress,*adddress);
		adddress++;
	}
	return 0;
}
```
#### Lab 3
- PTX: returns the 10 bits from which u can get the page table index
- PDX: returns to the 10 bits from which u can get the page directory index
```c
int command_get_page_table(int number_of_arguments, char **arguments)
{
	//TODO: LAB3 Example#1,2: fill this function. corresponding command name is "gpt"
	//Comment the following line
	//panic("Function is not implemented yet!");
	uint32 va = strtol(arguments[1],NULL,16);
	uint32 *ptr_page_table = NULL;
	int ret = get_page_table(ptr_page_directory,va,&ptr_page_table);
	if(ret==TABLE_IN_MEMORY){
		cprintf("Page table found at va:%x\n",ptr_page_table);
	}
	else if(ret==TABLE_NOT_EXIST){
		ptr_page_table = create_page_table(ptr_page_directory,va);
		cprintf("Page table created at va:%x\n",ptr_page_table);
	}

	return 0;
}
// we will make it to return info about any given va not just kernel base
int command_kernel_base_info(int number_of_arguments, char **arguments)
{
	//TODO: LAB3 Example#3: fill this function. corresponding command name is "ikb"
	//Comment the following line
	//panic("Function is not implemented yet!");
	uint32 va = strtol(arguments[1],NULL,16);
	int dirIndex = PDX(va);
	int pageIndex = PTX(va);
	uint32 *ptr_page_table = NULL;
	int ret = get_page_table(ptr_page_directory,va,&ptr_page_table);
	if(ptr_page_table !=NULL){
		int tableFrameNum = ptr_page_directory[dirIndex]>>12;
		int pageFrameNum = ptr_page_table[pageIndex]>>12;
		cprintf("\n dirIndex =%d\n tableIndex =%d\n tableVA =%x\n tableFrameNum =%d\n pageFrameNum =%d\n",dirIndex
				, pageIndex, ptr_page_table, tableFrameNum, pageFrameNum);
	}
	return 0;
}
// delete kernel base
int command_del_kernel_base(int number_of_arguments, char **arguments)
{
	//TODO: LAB3 Example#4: fill this function. corresponding command name is "dkb"
	//Comment the following line
	//panic("Function is not implemented yet!");
	int tableIndex = PTX(KERNEL_BASE);
	uint32 *ptr_page_table = NULL;
	int ret = get_page_table(ptr_page_directory,KERNEL_BASE,&ptr_page_table);
	if(ptr_page_table!=NULL || ret==TABLE_IN_MEMORY){
		ptr_page_table[tableIndex] = ptr_page_table[tableIndex] & (~PERM_PRESENT);
		cprintf("Kernel base is deleted!!\n");
	}
	return 0;
}
// make two pages share the same content
int command_share_page(int number_of_arguments, char **arguments)
{
	//TODO: LAB3 Example#5: fill this function. corresponding command name is "shr"
	//Comment the following line
	//panic("Function is not implemented yet!");
	uint32 va1 = strtol(arguments[1],NULL,16);
	uint32 *ptr_page_table1= NULL;
	get_page_table(ptr_page_directory,va1,&ptr_page_table1);
	if(ptr_page_table1!=NULL){
		uint32 va2 = strtol(arguments[2],NULL,16);
		uint32 *ptr_page_table2 = NULL;
		get_page_table(ptr_page_directory,va2,&ptr_page_table2);
		if(ptr_page_table2 == NULL)
			ptr_page_table2 = create_page_table(ptr_page_directory,va2);
		ptr_page_table2[PTX(va2)] = ptr_page_table1[PTX(va1)];
	}
	return 0;
}
```
