#### Lab 2
```c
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

int command_readmem_k(int number_of_arguments, char **arguments)
{
	/*
	 read from memory, rm 0
	 	 */
	unsigned int address = strtol(arguments[1], NULL, 16);
	unsigned char *ptr = (unsigned char *)(address + KERNEL_BASE) ;
	// %x for hexa, %c for single characters
	cprintf("value at virtual address %x = %c\n", ptr, *ptr);
	return 0;
}

int command_writemem_k(int number_of_arguments, char **arguments)
{
	/*
	 write in memory, wm 0 mostafa
	 0 -> m (start add)
	 .
	 .
	 6 -> a
	 */
	// va = pa + kernel base
	unsigned char* address = (unsigned char*)strtol(arguments[1], NULL, 16)+KERNEL_BASE;
	int stringLen = strlen(arguments[2]);
	for(int i=0;i < stringLen; i++)
	{
		*address = arguments[2][i];
		address++;
	}
	return 0;
}
```
#### Lab 3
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
#### Lab 4
```c
uint32 calculate_free_space(uint32* page_directory, uint32 sva, uint32 eva)
{
	// calculate free space in range
	int numbeOfFreePages = 0;
	uint32 start = ROUNDDOWN(sva,PAGE_SIZE);
	uint32 end = ROUNDUP(eva,PAGE_SIZE);

	for(uint32 x = sva;x<end;x+=PAGE_SIZE){
		uint32 *ptr_table;
		int ret = get_page_table(page_directory,x,&ptr_table);
		if(ret == TABLE_IN_MEMORY){
			uint32 index_page_table = PTX(x);
			uint32 page_table_entry = (ptr_table)[index_page_table];

			if ((page_table_entry & ~0xFFF) == 0){
				numbeOfFreePages++;
			}
		}
		else numbeOfFreePages++;
	}		
	return numbeOfFreePages;
}
```
##### Examples
```c
int command_nr(int number_of_arguments, char **arguments)
{
	//Number of references on the given physical address
	uint32 pa  = strtol(arguments[1], NULL, 16);
	int num_of_ref = num_of_references(pa);
	cprintf("Num of ref's @ pa %x = %d\n", pa, num_of_ref);
	return 0;
}

//[2] Allocate Page
int command_ap(int number_of_arguments, char **arguments)
{
	uint32 va = strtol(arguments[1], NULL, 16);
	bool set_to_zero = 0;
	if (number_of_arguments == 3)
	{
		if (arguments[2][0] == '0')
			set_to_zero = 1;
	}
	int ret = alloc_page(ptr_page_directory, va, PERM_USER | PERM_WRITEABLE, set_to_zero);
	if (ret == 1)
	{
		cprintf("Page @ va %x already exists!\n", va);
	}
	else if (ret == E_NO_MEM)
	{
		cprintf("No enough memory!\n");
	}
	else
	{
		cprintf("New page is allocated @ va %x\n", va);
		if (set_to_zero)
			cprintf("and initialized by ZERO\n");
	}
	return 0 ;
}
```

---
## Group modules
