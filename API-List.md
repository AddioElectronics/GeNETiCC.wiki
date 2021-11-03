## Contents

**Initialization Macros**

`All Initialization Macros can be located in "geneticc/list/geneticc_list.h`

* [new_List](#new_List)
* [List_Init](#List_Init)
* [Array_To_List](#Array_To_List)
* [Array_CopyTo_List](#Array_CopyTo_List)
* [Array_Init_List](#Array_Init_List)
* [Array_CopyInit_List](#Array_CopyInit_List)
* [List_ToArray](#List_ToArray)
* [List_Delete](#List_Delete)

**Get/Set Macros**

`All Get/Set Macros can be located in "geneticc/list/geneticc_list.h`

* [List_Array](#List_Array)
* [List_Get](#List_Get)
* [List_Get_Std](#List_Get_Std)
* [List_Set](#List_Set)
* [List_Val](#List_Val)

**Size and Capacity Macros**

`All macros can be located in "geneticc/list/geneticc_list.h`

* [List_Capacity](#List_Capacity)
* [List_Get_CapacitySize](#List_Get_CapacitySize)
* [List_Set_Capacity](#List_Set_Capacity)
* [List_Get_Capacity](#List_Get_Capacity)
* [List_Size](#List_Size)
* [List_Count](#List_Count)
* [List_Realign](#List_Realign)
* [List_TrimExcess](#List_TrimExcess)
* [List_AdjustHead](#List_AdjustHead)
* [List_AdjustTail](#List_AdjustTail)


**Macros**

`All Macros can be located in "geneticc/list/geneticc_list.h`

* [List_Contains](#List_Contains)
* [List_Exists](#List_Exists)
* [List_IndexOf](#List_IndexOf)
* [List_LastIndexOf](#List_LastIndexOf)
* [List_ValueCount](#List_ValueCount)
* [List_Max](#List_Max)
* [List_Max_Val](#List_Max_Val)
* [List_Min](#List_Min)
* [List_Min_Val](#List_Min_Val)
* [List_Sum](#List_Sum)
* [List_Average](#List_Average)
* [List_ForEach](#List_ForEach)
* [List_All](#List_All)
* [List_Any](#List_Any)
* [List_FindIndex](#List_FindIndex)
* [List_FindIndexArgs](#List_FindIndexArgs)
* [List_FindIndexVargs](#List_FindIndexVargs)
* [List_Find](#List_Find)
* [List_FindArgs](#List_FindArgs)
* [List_FindVargs](#List_FindVargs)


**Unsafe Macros**

`All Unsafe Macros can be located in "geneticc/list/geneticc_list.h`

`Unsafe macros use malloc internally`

* [List_FindAllIndexes](#List_FindAllIndexes)
* [List_FindAll](#List_FindAll)
* [List_FindAllValues](#List_FindAllValues)
* [List_FindAllIndexesArgs](#List_FindAllIndexesArgs)
* [List_FindAllArgs](#List_FindAllArgs)
* [List_FindAllValuesArgs](#List_FindAllValuesArgs)
* [List_FindAllIndexesVargs](#List_FindAllIndexesVargs)
* [List_FindAllVargs](#List_FindAllVargs)
* [List_FindAllValuesVargs](#List_FindAllValuesVargs)
* [List_GetRange](#List_GetRange)
* [List_InsertRange](#List_InsertRange)
* [List_InsertList](#List_InsertList)
* [List_Insert](#List_Insert)
* [List_AddRange](#List_AddRange)
* [List_AddList](#List_AddList)
* [List_Add](#List_Add)
* [List_PrependRange](#List_PrependRange)
* [List_PrependList](#List_PrependList)
* [List_Prepend](#List_Prepend)
* [List_RemoveRange](#List_RemoveRange)
* [List_RemoveAt](#List_RemoveAt)
* [List_Remove](#List_Remove)
* [List_RemoveAll](#List_RemoveAll)
* [List_RemoveMatch](#List_RemoveMatch)
* [List_RemoveAllMatching](#List_RemoveAllMatching)
* [List_RemoveMatch_Vargs](#List_RemoveMatch_Vargs)
* [List_RemoveAllMatching_Vargs](#List_RemoveAllMatching_Vargs)
* [List_RemoveMatch_Args](#List_RemoveMatch_Args)
* [List_RemoveAllMatching_Args](#List_RemoveAllMatching_Args)
* [List_Sort](#List_Sort)
* [List_Reverse](#List_Reverse)
* [List_ConvertTo](#List_ConvertTo)
* [List_ConvertAll](#List_ConvertAll)

**DMA Macros**
<a name="dma_macros"/>

`All DMA Macros can be located in "geneticc/list/geneticc_list.h`

`GENETICC_USE_DMA in "geneticc_config.h must be set to true to have DMA Macros/Functions available to you`

* [Array_DMA_CopyTo_List](#Array_DMA_CopyTo_List)
* [Array_DMA_Copy_Init_List](#Array_DMA_Copy_Init_List)
* [List_DMA_GetRange](#List_DMA_GetRange)
* [List_DMA_InsertRange](#List_DMA_InsertRange)
* [List_DMA_InsertList](#List_DMA_InsertList)
* [List_DMA_Insert](#List_DMA_Insert)
* [List_DMA_AddRange](#List_DMA_AddRange)
* [List_DMA_AddList](#List_DMA_AddList)
* [List_DMA_Add](#List_DMA_Add)
* [List_DMA_PrependRange](#List_DMA_PrependRange)
* [List_DMA_PrependList](#List_DMA_PrependList)
* [List_DMA_Prepend](#List_DMA_Prepend)
* [List_DMA_RemoveRange](#List_DMA_RemoveRange)
* [List_DMA_RemoveAt](#List_DMA_RemoveAt)
* [List_DMA_Remove](#List_DMA_Remove)
* [List_DMA_RemoveAll](#List_DMA_RemoveAll)
* [List_DMA_RemoveMatch](#List_DMA_RemoveMatch)
* [List_DMA_RemoveAllMatching](#List_DMA_RemoveAllMatching)
* [List_DMA_RemoveMatch_Vargs](#List_DMA_RemoveMatch_Vargs)
* [List_DMA_RemoveAllMatching_Vargs](#List_DMA_RemoveAllMatching_Vargs)
* [List_DMA_RemoveMatch_Args](#List_DMA_RemoveMatch_Args)
* [List_DMA_RemoveAllMatching_Args](#List_DMA_RemoveAllMatching_Args)

**Internal Macros**

`All Internal Macros can be located in "geneticc/list/internal/geneticc_list_internal_macros.h`

**Internal Functions**

_**Coming soon**_

***

## Initialization Macros

### new_List

Allocates and Initializes a list.

**Prototypes/Overloads**
*	new_List(elem_size)
*	new_List(elem_size, capacity)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>elem_size</td>
<td>element_size_t </td>
<td>No</td>
<td>How many bytes one element equals.</td>
</tr>
<tr>
<td>capacity</td>
<td>capacity_count_t</td>
<td>Yes</td>
<td>The initial size of the internal array. (Default = 4)</td>
</tr>
</table>

**Returns**

`LIST_PTR (list_t*)`	

A pointer to the newly allocated list.

**Example**
``` C
LIST_PTR list = new_List(1); //Allocates and initializes a list which holds 1 byte values of any type, with a capacity of 4.
```

***

### List_Init

Properly initializes a list_t.

**Prototypes/Overloads**
*	List_New(out_list, elem_size)
*	List_New(out_list, elem_size, capacity)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>*out_list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list_t you are initializing..</td>
</tr>
<tr>
<td>elem_size</td>
<td>element_size_t</td>
<td>No</td>
<td>How many bytes one element equals.</td>
</tr>
<tr>
<td>capacity</td>
<td>capacity_count_t</td>
<td>Yes</td>
<td>The initial size of the internal array. (Default = 4)</td>
</tr>
</table>

**Returns**

`void`	


**Example**
``` C
list_t list;
List_Init(&list, 1);    //Initializes a list which holds 1 byte values of any type, with a capacity of 4.
```

***

### Array_To_List

Initializes a list from an already existing array.

**Prototypes/Overloads**
*	Array_To_List(array)
*	Array_To_List(array, length)
*	Array_To_List(array, length, populated_length)
*	Array_To_List(array, length, populated_length, elem_size)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>array</td>
<td>ARRAY_PTR</td>
<td>No</td>
<td>Pointer to the start of the array.</td>
</tr>
<tr>
<td>length</td>
<td>length_t</td>
<td>Yes</td>
<td>The length of the array.</td>
</tr>
<tr>
<td>populated_length</td>
<td>length_t</td>
<td>Yes</td>
<td>The amount of elements currently in the array.</td>
</tr>
<tr>
<td>elem_size</td>
<td>element_size_t</td>
<td>Yes</td>
<td>The size of a single element in the array. *Required if passing a pointer whos type does not represent the internal values. (ARRAY_PTR, void*)</td>
</tr>
</table>

**Returns**

`LIST_PTR(list_t*)`	

A pointer to the newly allocated list.

**Example**
``` C
char array[10];

for(int i = 0; i < 5; i++)
{
	//Populate 5 elements in the array.
	array[i] = i;
}

//Create a list from the array, with a capacity of 10, and a Count of 5.
//Internal array points to "array."
LIST_PTR list = Array_To_List(&array, 10, 5); 

capacity_count_t capacity = List_Get_Capacity(list); //Returns 10
length_t count = List_Count(list);                   //Returns 5

```

***

### Array_CopyTo_List

Allocates and Initializes a list from an already existing array.
Copies the array into a new block of memory. (Use Array_To_list to use the same array)

**Prototypes/Overloads**
*	Array_CopyTo_List(array)
*	Array_CopyTo_List(array, length)
*	Array_CopyTo_List(array, length, populated_length)
*	Array_CopyTo_List(array, length, populated_length, elem_size)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>array</td>
<td>ARRAY_PTR</td>
<td>No</td>
<td>Pointer to the start of the array.</td>
</tr>
<tr>
<td>length</td>
<td>length_t</td>
<td>Yes</td>
<td>The length of the array.</td>
</tr>
<tr>
<td>populated_length</td>
<td>length_t</td>
<td>Yes</td>
<td>The amount of elements currently in the array.</td>
</tr>
<tr>
<td>elem_size</td>
<td>element_size_t</td>
<td>Yes</td>
<td>The size of a single element in the array. *Required if passing a pointer whos type does not represent the internal values. (ARRAY_PTR, void*)</td>
</tr>
</table>

**Returns**

`LIST_PTR(list_t*)`	

A pointer to the newly allocated list.

**Example**
``` C
char array[10];

for(int i = 0; i < 5; i++)
{
	//Populate 5 elements in the array.
	array[i] = i;
}

//Create a list from the array, with a capacity of 10, and a Count of 5.
LIST_PTR list = Array_To_List(&array, 10, 5); 

capacity_count_t capacity = List_Get_Capacity(list); //Returns 10
length_t count = List_Count(list);                   //Returns 5

//list->array != &array

```

***

### Array_Init_List

Initializes a list from an already existing array.

**Prototypes/Overloads**
*	Array_Init_List(array, out_list)
*	Array_Init_List(array, length, out_list)
*	Array_Init_List(array, length, populated_length, out_list)
*	Array_Init_List(array, length, populated_length, elem_size, out_list)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>array</td>
<td>ARRAY_PTR</td>
<td>No</td>
<td>Pointer to the start of the array.</td>
</tr>
<tr>
<td>length</td>
<td>length_t</td>
<td>Yes</td>
<td>The length of the array.</td>
</tr>
<tr>
<td>populated_length</td>
<td>length_t</td>
<td>Yes</td>
<td>The amount of elements currently in the array.</td>
</tr>
<tr>
<td>elem_size</td>
<td>element_size_t</td>
<td>Yes</td>
<td>The size of a single element in the array. *Required if passing a pointer whos type does not represent the internal values. (ARRAY_PTR, void*)</td>
</tr>
<tr>
<td>*out_list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list_t you are initializing..</td>
</tr>
</table>

**Returns**

`void`	

**Example**
``` C
char array[10];
list_t list;

for(int i = 0; i < 5; i++)
{
	//Populate 5 elements in the array.
	array[i] = i;
}

//Create a list from the array, with a capacity and count of 10.
//Array_Init_List(&array, &list); 

//The array only has 5 valid values, so we must pass the length and populated_length.

//Create a list from the array, with a capacity of 10,
//and a Count of 5.
Array_Init_List(&array, 10, 5, &list); 

capacity_count_t capacityCount = List_Get_Capacity(list);     //Returns 10
capacity_size_t capacitySize = List_Get_CapacitySize(list);   //Returns 10
length_t count = List_Count(list);                            //Returns 5
size_t size= List_Size(list);                                 //Returns 5

//list->array == &array

```

***

### Array_CopyInit_List

Allocates and initializes a list, and then copies an already existing array to the list.

**Prototypes/Overloads**
*	Array_CopyInit_List(array, out_list)
*	Array_CopyInit_List(array, length, out_list)
*	Array_CopyInit_List(array, length, populated_length, out_list)
*	Array_CopyInit_List(array, length, populated_length, elem_size, out_list)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>array</td>
<td>ARRAY_PTR</td>
<td>No</td>
<td>Pointer to the start of the array.</td>
</tr>
<tr>
<td>length</td>
<td>length_t</td>
<td>Yes</td>
<td>The length of the array.</td>
</tr>
<tr>
<td>populated_length</td>
<td>length_t</td>
<td>Yes</td>
<td>The amount of elements currently in the array.</td>
</tr>
<tr>
<td>elem_size</td>
<td>element_size_t</td>
<td>Yes</td>
<td>The size of a single element in the array. *Required if passing a pointer whos type does not represent the internal values. (ARRAY_PTR, void*)</td>
</tr>
<tr>
<td>*out_list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list_t you are initializing..</td>
</tr>
</table>

**Returns**

`void`	

**Example**
``` C
int array[10];
list_t list;

for(int i = 0; i < 5; i++)
{
	//Populate 5 elements in the array.
	array[i] = i;
}

//Create a list from the array, with a capacity of 10,
//and a Count of 5.
Array_CopyInit_List(&array, 10, 5, &list); 

capacity_count_t capacityCount = List_Get_Capacity(list);     //Returns 10
capacity_size_t capacitySize = List_Get_CapacitySize(list);   //Returns 40
length_t count = List_Count(list);                            //Returns 5
size_t size= List_Size(list);                                 //Returns 20

//list->array != &array

```

***

### List_ToArray

Allocates a new array and copies the elements from the list.


**Prototypes/Overloads**
*	List_ToArray(list)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
</table>

**Returns**

`ARRAY_PTR`

**Example**
``` C
char array[5] = {1, 2, 3, 4, 5};

LIST_PTR list = Array_CopyTo_List(&array);

List_Remove(list, 1); //Result = {..., 2, 3, 4, 5}

//Allocates an array that can fit all the list's elements, discarding the unpopulated elements.
char array = List_ToArray(list); //Result = {2, 3, 4, 5}

```

***

### List_Delete

Frees the list and its internal array from memory.


**Prototypes/Overloads**
*	List_Delete(list)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
</table>

**Returns**

`void`

**Example**
``` C
char array[5] = {1, 2, 3, 4, 5};

LIST_PTR list = Array_CopyTo_List(&array);

/*
Do stuff with the list.
*/

//Free the internal array, and the list.
List_Delete(list);

```

***

## Get/Set Macros

### List_Array

Gets a pointer aligned to the first element in the array.

**Prototypes/Overloads**
*	List_Array(list)


**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
</table>

**Returns**

`ARRAY_PTR`

Returns a pointer to the first element in the internal array.

Is equal to list->array + list->tail;

**Example**
``` C
char array[5] = {1, 2, 3, 4, 5};

LIST_PTR list = Array_To_List(&array);

//Remove the first 2 elements from the list.
List_RemoveRange(list, 0, 2); //list->array = {0, 0, 3, 4, 5} | First element = [2]

//list->array[0] = 1;           does not set the first item.
//list->array[list->tail] = 1   does set the first item, but is an annoyance.

List_Array(list)[0] = 1;        //So instead we can use List_Array(list) | list->array = {0, 0, 1, 4, 5}

```

**Remarks**

List_Array allows you to set a specific index in the array using [].

When tail is greater than 0, the first element in the array is not [0],
and doing `list->array[0] = 1;` will not set the first item.
To set the first item you would have to do list->array[list->tail];
List_Array does that for you, so setting the first item would look like `List_Array(list)[0] = 1;`

***

### List_Get

Moves the tail, changing the size of the internal array.


**Prototypes/Overloads**
*	List_Get(list)


**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
</table>

**Returns**

`ELEMENT_PTR`

Pointer to the element at the index, or null if the index was out of range.

**Example**
``` C
char array[5] = {1, 2, 3, 4, 5};

LIST_PTR list = Array_To_List(&array);

List_AdjustTail(list, 2, true);    //List->array = {0, 0, 3, 4, 5}

char* element = List_Get(list, 0); //Returns pointer to index 0, which is the 3.

```

***

### List_Get_Std

`Standard value types only`

Gets a value which resides at the specified index in the list.


**Prototypes/Overloads**
*	List_Get_Std(list, index, type)


**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list. `Can only be holding a standard data type.`</td>
</tr>
<tr>
<td>index</td>
<td>index_t</td>
<td>No</td>
<td>Index of the value</td>
</tr>
<tr>
<td>type</td>
<td>Any Standard Value</td>
<td>No</td>
<td>Any value which is equal to the list'sdata type. This is used to do a generic cast in a macro.</td>
</tr>
</table>

**Returns**

`Any Standard Data Type`

The value residing at the index.

**Example**
``` C
char array[5] = {1, 2, 3, 4, 5};

LIST_PTR list = Array_To_List(&array);

List_AdjustTail(list, 2, true);    //List->array = {0, 0, 3, 4, 5}

char value = List_Get_Std(list, 0, value); //Returns 3. *Value is passed as the third argument to get the type to cast to.

```

***

### List_Set

Sets the element at the index to the value.

**Prototypes/Overloads**
*	List_Set(list, value, index)


**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list. `Can only be holding a standard data type.`</td>
</tr>
<tr>
<td>value</td>
<td>A value or pointer to a value.</td>
<td>No</td>
<td>The value to set.</td>
</tr>
<td>index</td>
<td>index_t</td>
<td>No</td>
<td>Index of the element to set.</td>
</tr>
<tr>
</table>

**Returns**

`bool`

True if the value was set, or null if the index was out of range.

**Example**
``` C
char array[5] = {1, 2, 3, 4, 5};

LIST_PTR list = Array_To_List(&array);

List_Set(list, 0, 2); //Result = {1, 2, 0, 4, 5}

```

***

### List_Val

`Note: The 2 overloads do completely different things. One will set a value, and the other gets a value.`

Either gets a value from the index, or sets the value at the index.

**Prototypes/Overloads**
*	ELEMENT_PTR	        List_Val(list, index) 'Gets a pointer to the value at the index'
*	bool			List_Val(list, value, index) `Sets the value at the index`

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>index</td>
<td>index_t</td>
<td>No/td>
<td>The index of the value to get or set.</td>
</tr>
<tr>
<td>value</td>
<td>Any Value or Pointer</td>
<td>Yes/td>
<td>The value to set. `Passing this parameter will set the value, omitting will get a pointer to the value.`</td>
</tr>
</table>

**Returns**

`ELEMENT_PTR`

Pointer to the value at the specified index..

_or_

`bool`

True if the capacity was able to bet set.

False if the index was out of range.

**Example**
``` C
char array = {1, 2, 3, 4, 5};
LIST_PTR list = Array_To_List(&array);

char* get = List_Val(list, 2);           //Result = pointer to index[2]
char getV = *(char*)List_Val(list, 2);   //Result = 3

List_Val(list, 0, 2);

char getV = *(char*)List_Val(list, 2);   //Result = 0

```

***

## Size and Capacity Macros

### List_Capacity

`Note: The 2 overloads do completely different things. One will set the capacity, and the other gets the capacity.`

Either returns the current capacity, or sets a new capacity for the list.

**Prototypes/Overloads**
*	capacity_count_t	List_Capacity(list) `Gets the capacity`
*	bool			List_Capacity(list, capacity) `Sets the capacity`

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>*capacity</td>
<td>capacity_count_t</td>
<td>Yes/td>
<td>The new capacity. `Passing this parameter will set the list's capacity, omitting will get the capacity.`</td>
</tr>
</table>

**Returns**

`capacity_count_t`

The current capacity of the list (how many elements fit in the internal array).

_or_

`bool`

True if the capacity was able to bet set.

False if the capacity is greater than the maximum, or less than the count (How many elements in the array are populated).

**Example**
``` C
LIST_PTR list = new_List(sizeof(int));

capacity_count_t capacityCount = List_Capacity(list);           //Returns 4
capacity_size_t capacitySize =   List_Get_CapacitySize(list);   //Returns 16
length_t count = List_Count(list);                              //Returns 0

List_Capacity(list, 10);

capacity_count_t capacityCount = List_Capacity(list);           //Returns 10
capacity_size_t capacitySize =   List_Get_CapacitySize(list);   //Returns 40
length_t count = List_Count(list);                              //Returns 0

```

***

### List_Get_CapacitySize

`Same as list->capacity`

Gets the capacity represented as bytes.

**Prototypes/Overloads**
*	List_Get_CapacitySize(list)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
</table>

**Returns**

`capacity_size_t`

The current capacity of the list, represented as bytes.

**Example**
``` C
LIST_PTR list = new_List(sizeof(int));

capacity_size_t capacitySize =   List_Get_CapacitySize(list);   //Returns 16
same as
capacity_size_t capacitySize = list->capacity;                  //Returns 16

```

***

### List_Get_Capacity

Gets the capacity of of the list, represented as element count.

**Prototypes/Overloads**
*	List_Get_Capacity(list)


**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>*capacity</td>
<td>capacity_count_t</td>
<td>No/td>
<td>The new capacity.</td>
</tr>
</table>

**Returns**

`bool`

True if the capacity was able to bet set.

False if the capacity is greater than the maximum, or less than the count (How many elements in the array are populated).

**Example**
``` C
LIST_PTR list = new_List(sizeof(int));

capacity_count_t capacityCount = List_Get_Capacity(list);           //Returns 4

```

***

### List_Size

Gets the total size of elements in the list.

**Prototypes/Overloads**
*	List_Size(list)


**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
</table>

**Returns**

`size_t`

Size of the populated elements in the list represented as bytes. `Not equal to the size of the internal array.`

**Example**
``` C
LIST_PTR list = new_List(sizeof(int));

size_t size = List_Size(list);           //Returns 0

List_Add(list, 1);

size = List_Size(list);                   //Returns 4

```

***

### List_Count

Gets the total count of elements in the list.

**Prototypes/Overloads**
*	List_Count(list)


**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
</table>

**Returns**

`length_t`

Count of the populated elements in the list. `Not equal to the size of the internal array.`

**Example**
``` C
LIST_PTR list = new_List(sizeof(int));

length_t size = List_Count(list);           //Returns 0

List_Add(list, 1);

size = List_Count(list);                    //Returns 1

```

***



### List_Realign

Moves the elements in the array so the tail is at index 0.


**Prototypes/Overloads**
*	List_Realign(list)


**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
</table>

**Returns**

`void`

**Example**
``` C
char array = {1, 2, 3, 4, 5};
LIST_PTR list = Array_To_List(&array);

int tail = list->tail;        //Equals 0

//Remove the first 2 elements from the list.
List_RemoveRange(list, 0, 2); //List->array = {0, 0, 3, 4, 5};

tail = list->tail;            //Equals 2

List_Realign(list);           //List->array = {3, 4, 5, 0, 0};

tail = list->tail;            //Equals 0

```

***

### List_TrimExcess

Realigns the internal array, sets the capacity to the size of the array,
and then reallocates the array.

**Prototypes/Overloads**
*	List_TrimExcess(list)


**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
</table>

**Returns**

`void`

**Example**
``` C
char array[10];

for(int i = 0; i < 5; i++)
{
	//Populate 5 elements in the array.
	array[i] = i;
}

LIST_PTR list = Array_To_List(&array, 10, 5); //List->array = {0, 1, 2, 3, 4, 0, 0, 0, 0, 0};

int tail = list->tail;        //Equals 0
int head = list->head;        //Equals 5


//Remove the first 2 elements from the list.
List_RemoveRange(list, 0, 2); //List->array = {0, 0, 2, 3, 4, 0, 0, 0, 0, 0};

tail = list->tail;            //Equals 2

List_Realign(list);           //List->array = {2, 3, 4};

tail = list->tail;            //Equals 0
head = list->head;            //Equals 3

```

***

### List_AdjustHead

Moves the head, changing the size of the internal array, while making sure the head does not reach an invalid state.


**Prototypes/Overloads**
*	List_AdjustHead(list, n)
*	List_AdjustHead(list, n, erase)


**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>n</td>
<td>int</td>
<td>No</td>
<td>How many elements the head will be moved.</td>
</tr>
<tr>
<td>erase</td>
<td>bool</td>
<td>No</td>
<td>If head is less than its initial value. Should the memory be set to 0?</td>
</tr>
</table>

**Returns**

`length_t`

Returns the new size of the list.

**Example**
``` C
char array[5] = {1, 2, 3, 4, 5};

LIST_PTR list = Array_To_List(&array);

int head = list->head;           //Equals 5

List_AdjustHead(list, -2, true); //List->array = {1, 2, 3, 0, 0}

int head = list->head;           //Equals 3 

List_AdjustHead(list, 4);        //ERROR, out of range

```

**Remarks**

`Positive value will add values, negative will remove values.`

~~`Nothing will change if the result will be less than the tail, or greater than the capacity.`~~
`An error state will be reached if the head is less than tail, or greater than the capacity`

***

### List_AdjustTail

Moves the tail, changing the size of the internal array.


**Prototypes/Overloads**
*	List_AdjustTail(list, n)
*	List_AdjustTail(list, n, erase)


**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>n</td>
<td>int</td>
<td>No</td>
<td>How many elements the head will be moved.</td>
</tr>
<tr>
<td>erase</td>
<td>bool</td>
<td>No</td>
<td>If head is less than its initial value. Should the memory be set to 0?</td>
</tr>
</table>

**Returns**

`length_t`

Returns the new size of the list.

**Example**
``` C
char array[5] = {1, 2, 3, 4, 5};

LIST_PTR list = Array_To_List(&array);

int tail = list->tail;           //Equals 0

List_AdjustTail(list, 2, true);  //List->array = {0, 0, 3, 4, 5}

tail = list->tail;               //Equals 2 

List_AdjustTail(list, 2);        //List->array = {0, 0, 3, 4, 5}

tail = list->tail;               //Equals 4
int size = List_Size(list);      //Equals 1

List_AdjustTail(list, -5);       //ERROR, out of range

```

**Remarks**

`Positive value will remove values, negative will add values.`

~~`Nothing will happen if the tail will be less than zero, or greater than the head.`~~

`An error state will be reached if the tail is less than zero, or greater than the head`

***

## Macros

### List_Contains

Searches n list for a value, and confirms its existence.


**Prototypes/Overloads**
*	List_Contains(list, value )
*	List_Contains(list, value, index)
*	List_Contains(list, value, index, length)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>value</td>
<td>Any Value or pointer to value</td>
<td>No</td>
<td>The value to search for</td>
</tr>
<tr>
<td>index</td>
<td>index_t</td>
<td>Yes</td>
<td>The index to start searching at</td>
</tr>
<tr>
<td>length</td>
<td>unsigned int</td>
<td>Yes</td>
<td>The amount of elements to search</td>
</tr>
</table>

**Returns**

`bool`

If the list contains the value.

**Example**
``` C
char array[5] = {1, 2, 3, 4, 5};

LIST_PTR list = Array_To_List(&array);

bool contains = List_Contains(list, 3); //True

```

***

### List_Exists

Enumerates through all elements in the list, checking them to the predicate's conditions,
and returning if the predicate was satisfied.


**Prototypes/Overloads**
*	List_Exists(list, predicate)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>predicate</td>
<td>PREDICATE</td>
<td>No</td>
<td>Function pointer of type PREDICATE, used to check if an element satisfies a condition.</td>
</tr>
</table>

**Returns**

`bool`

True if an element in the list satisfied the predicate's condition, false if the predicate was unsatisfied.

**Example**
``` C
//Checks to see if the element is above 5.
bool predicate(const uint8_t* value)
{
	return *((int*)value) > 5;
}

int array[10] = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};

LIST_PTR list = Array_To_List(array);

bool exists = List_Exists(list, predicate);               //Returns true
```

***

### List_IndexOf

Search an list for a specific value, and returns the first index.


**Prototypes/Overloads**
*	List_IndexOf(list, value)
*	List_IndexOf(list, value,  start)
*	List_IndexOf(list, value,  start, length)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>value</td>
<td>Any</td>
<td>No</td>
<td>The value or pointer to the value to search for.</td>
</tr>
<tr>
<td>index</td>
<td>index_t</td>
<td>Yes</td>
<td>The index to start searching at</td>
</tr>
<tr>
<td>length</td>
<td>length_t</td>
<td>Yes</td>
<td>The amount of elements to search</td>
</tr>
</table>

**Returns**

`int`

The zero-based index of the value, or -1 if the value does not exist in the array

**Example**
``` C
char array[5] = {1, 2, 3, 4, 5};

LIST_PTR list = Array_To_List(&array);

int index = List_IndexOf(list, 3); //Result = 2

```

***

### List_LastIndexOf

Searches an list from back to front for a value, and returns the index of the first match (latest index).


**Prototypes/Overloads**
*	List_LastIndexOf(list, value)
*	List_LastIndexOf(list, value, index)
*	List_LastIndexOf(list, value, index, length)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>value</td>
<td>Any</td>
<td>No</td>
<td>The value or pointer to the value to search for.</td>
</tr>
<tr>
<td>index</td>
<td>index_t</td>
<td>Yes</td>
<td>The index to start searching at</td>
</tr>
<tr>
<td>length</td>
<td>length_t</td>
<td>Yes</td>
<td>The amount of elements to search</td>
</tr>
</table>

**Returns**

`int`

The last index of the value, or -1 if the value does not exist in the array.

**Example**
``` C
uint32_t array[8] = {1, 2, 3, 4, 1, 2, 3, 4};

LIST_PTR list = Array_To_List(&array);

int index = List_LastIndexOf(list, 3); //Result = 5


```

***

### List_ValueCount

Counts how many times "value" is seen in the list.


**Prototypes/Overloads**
*	List_ValueCount(list, value)
*	List_ValueCount(list, value, index)
*	List_ValueCount(list, value, index, length)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>value</td>
<td>Any</td>
<td>No</td>
<td>The value or pointer to the value to search for.</td>
</tr>
<tr>
<td>index</td>
<td>index_t</td>
<td>Yes</td>
<td>The index to start searching at</td>
</tr>
<tr>
<td>length</td>
<td>;ength_t</td>
<td>Yes</td>
<td>The amount of elements to search</td>
</tr>
</table>

**Returns**

`int`

A count of how many times "value" was in the list.

**Example**
``` C
uint32_t array[8] = {1, 2, 3, 4, 1, 2, 3, 4};

LIST_PTR list = Array_To_List(&array);

int count = List_ValueCount(list, 3); //Result = 2


```

***

### List_Max

Searches an list for the largest value, and returns its index.


**Prototypes/Overloads**
*	List_Max(list)
*	List_Max(list, index)
*	List_Max(list, index, length)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>index</td>
<td>index_t</td>
<td>Yes</td>
<td>The index to start searching at</td>
</tr>
<tr>
<td>length</td>
<td>length_t</td>
<td>Yes</td>
<td>The amount of elements to search</td>
</tr>
</table>

**Returns**

`uint`

The index of the largest value in the list.

**Example**
``` C
uint32_t array[8] = {1, 2, 3, 4, 1, 2, 3, 4};

LIST_PTR list = Array_To_List(&array);

int index = List_Max(list); //Result = 3


```

***

### List_Max_Val

Searches an list for the largest value, and returns the value.


**Prototypes/Overloads**
*	List_Max_Val(list)
*	List_Max_Val(list, index)
*	List_Max_Val(list, index, length)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>index</td>
<td>index_t</td>
<td>Yes</td>
<td>The index to start searching at</td>
</tr>
<tr>
<td>length</td>
<td>length_t</td>
<td>Yes</td>
<td>The amount of elements to search</td>
</tr>
</table>

**Returns**

`uint`

The largest value in the list.

**Example**
``` C
uint32_t array[8] = {1, 2, 3, 4, 1, 2, 3, 4};

LIST_PTR list = Array_To_List(&array);

int value = List_Max_Val(list); //Result = 4


```

***

### List_Min

Searches an list for the smallest value, and returns its index.


**Prototypes/Overloads**
*	List_Min(list)
*	List_Min(list, index)
*	List_Min(list, index, length)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>index</td>
<td>index_t</td>
<td>Yes</td>
<td>The index to start searching at</td>
</tr>
<tr>
<td>length</td>
<td>length_t</td>
<td>Yes</td>
<td>The amount of elements to search</td>
</tr>
</table>

**Returns**

`uint`

The index of the smallest value in the list.

**Example**
``` C
int array[8] = {1, 2, 3, -4, 1, 2, 3, 4};

LIST_PTR list = Array_To_List(&array);

int index = List_Min(list); //Result = 3


```

***

### List_Min_Val

Searches an list for the smallest value, and returns the value.


**Prototypes/Overloads**
*	List_Min_Val(list)
*	List_Min_Val(list, index)
*	List_Min_Val(list, index, length)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>index</td>
<td>index_t</td>
<td>Yes</td>
<td>The index to start searching at</td>
</tr>
<tr>
<td>length</td>
<td>length_t</td>
<td>Yes</td>
<td>The amount of elements to search</td>
</tr>
</table>

**Returns**

`uint`

The smallest value in the list.

**Example**
``` C
int array[8] = {1, 2, 3, -4, 1, 2, 3, 4};

LIST_PTR list = Array_To_List(&array);

int value = List_Min_Val(list); //Result = -4


```

***

### List_Sum

Gets the sum of all values in the list.


**Prototypes/Overloads**
*	List_Sum(list)
*	List_Sum(list, index)
*	List_Sum(list, index, length)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>index</td>
<td>index_t</td>
<td>Yes</td>
<td>The index to start searching at</td>
</tr>
<tr>
<td>length</td>
<td>length_t</td>
<td>Yes</td>
<td>The amount of elements to search</td>
</tr>
</table>

**Returns**

`Any Standard Data Type`

The sum of all values in the list.

**Example**
``` C
uint32_t array[8] = {1, 2, 3, 4, 1, 2, 3, 4};

LIST_PTR list = Array_To_List(&array);

int sum= List_Sum(list); //Result = 20


```

***

### List_Average

Gets the average of all values in the list.


**Prototypes/Overloads**
*	List_Average(list)
*	List_Average(list, index)
*	List_Average(list, index, length)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>index</td>
<td>index_t</td>
<td>Yes</td>
<td>The index to start searching at</td>
</tr>
<tr>
<td>length</td>
<td>length_t</td>
<td>Yes</td>
<td>The amount of elements to search</td>
</tr>
</table>

**Returns**

`Any Standard Data Type`

The index of the smallest value in the list.

**Example**
``` C
float array[8] = {1, 2, 3, 4, 1, 2, 3, 4};

LIST_PTR list = Array_To_List(&array);

float average;
average= List_Average(array);			//Result = 2.5f	
average= List_Average(array, 5, 3);		//Result = 3

```

***

### List_ForEach

Enumerates each element in the list, and performs an action on them.


**Prototypes/Overloads**
*	List_ForEach(list, action)
*	List_ForEach(list, action, index)
*	List_ForEach(list, action, index, length)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>action</td>
<td>ACTION</td>
<td>No</td>
<td>Function pointer of type action.</td>
</tr>
<tr>
<td>index</td>
<td>index_t</td>
<td>Yes</td>
<td>The element to start performing actions at.</td>
</tr>
<tr>
<td>length</td>
<td>length_t</td>
<td>Yes</td>
<td>How many elements to perform an action on.</td>
</tr>
</table>

**Returns**

`void`


**Example**
``` C
void action_example(ELEMENT_PTR element)
{
	free(*(int**)element);
}

int pointers[4];
LIST_PTR list = new_List(sizeof(int*));

pointers[0] = malloc(4);
pointers[1] = malloc(4);
pointers[2] = malloc(4);
pointers[3] = malloc(4);

List_AddRange(list, pointers);

//Will free each pointer in the list.
List_ForEach(list, action_example);
```

***

### List_All

Determines whether all elements of a sequence satisfy a condition.


**Prototypes/Overloads**
*	List_All(list, predicate)
*	List_All(list, predicate, index)
*	List_All(list, predicate, index, length)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>predicate</td>
<td>PREDICATE</td>
<td>No</td>
<td>Function pointer of type PREDICATE, used to check if an element satisfies a condition.</td>
</tr>
<tr>
<td>index</td>
<td>index_t</td>
<td>Yes</td>
<td>The element to start at.</td>
</tr>
<tr>
<td>length</td>
<td>length_t</td>
<td>Yes</td>
<td>How many elements to enumerate.</td>
</tr>
</table>

**Returns**

`bool`

True if all elements in the sequence satisfied the condition.

**Example**
``` C
//Checks to see if the element is positive.
bool predicate(const ELEMENT_PTR value)
{
	return *((int*)value) > 0;
}

int array1[10] = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
int array2[10] = {1, 2, 3, 4, -5, 6, 7, 8, 9, 10};

LIST_PTR list1 = Array_To_List(array1);
LIST_PTR list2 = Array_To_List(array2);

bool allTrue1 = List_All(list1, predicate); //Returns true
bool allTrue2 = List_All(list2, predicate); //Returns false
```

***

### List_Any

Determines whether any element of a sequence exists or satisfies a condition.


**Prototypes/Overloads**
*	List_Any(list, predicate)
*	List_Any(list, predicate, index)
*	List_Any(list, predicate, index, length)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>predicate</td>
<td>PREDICATE</td>
<td>No</td>
<td>Function pointer of type PREDICATE, used to check if an element satisfies a condition.</td>
</tr>
<tr>
<td>index</td>
<td>index_t</td>
<td>Yes</td>
<td>The element to start at.</td>
</tr>
<tr>
<td>length</td>
<td>length_t</td>
<td>Yes</td>
<td>How many elements to enumerate.</td>
</tr>
</table>

**Returns**

`bool`

True if any elements in the sequence satisfied the condition.

**Example**
``` C
//Checks to see if the element is negative.
bool predicate(const ELEMENT_PTR value)
{
	return *((int*)value) < 0;
}

int array1[10] = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
int array2[10] = {1, 2, 3, 4, -5, 6, 7, 8, 9, 10};

LIST_PTR list1 = Array_To_List(array1);
LIST_PTR list2 = Array_To_List(array2);

bool allTrue1 = List_Any(list1, predicate); //Returns false
bool allTrue2 = List_Any(list2, predicate); //Returns true
```

***

### List_FindIndex

Retrieves the index to the first value in the list that matches the predicate.


**Prototypes/Overloads**
*	List_FindIndex(list, predicate)
*	List_FindIndex(list, predicate, index)
*	List_FindIndex(list, predicate, index, length)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>predicate</td>
<td>PREDICATE</td>
<td>No</td>
<td>Function pointer of type PREDICATE, used to check if an element satisfies a condition.</td>
</tr>
<tr>
<td>index</td>
<td>index_t</td>
<td>Yes</td>
<td>The element to start at.</td>
</tr>
<tr>
<td>length</td>
<td>length_t</td>
<td>Yes</td>
<td>How many elements to enumerate.</td>
</tr>
</table>

**Returns**

`int`

Zero based index of the first value in the array that matches the predicate, or -1 if the value does not exist.

**Example**
``` C
//Checks to see if the element is above 5.
bool predicate(const uint8_t* value)
{
	return *((int*)value) > 5;
}

int array[10] = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};

LIST_PTR list = Array_To_List(array);

int index = List_FindIndex(list, predicate);               //Returns 5
int index = List_FindIndex(list, predicate, 5);		//Result = -1
int index = List_FindIndex(list, predicate, 4, 6);	        //Result = 6

```

***

### List_FindIndexArgs

Retrieves the index to the first value in the list that matches the predicate.


**Prototypes/Overloads**
*	List_FindIndexArgs(list, predicate, arg_count, ...)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>predicate</td>
<td>PREDICATE_ARGS</td>
<td>No</td>
<td>Function pointer of type PREDICATE_ARGS, used to check if an element satisfies a condition.</td>
</tr>
<tr>
<td>arg_count</td>
<td>int</td>
<td>No</td>
<td>How many variadic arguments have been passed.</td>
</tr>
<tr>
<td>...</td>
<td>Variadic</td>
<td>No</td>
<td>The variadic arguments.</td>
</tr>
</table>

**Returns**

`int`

Zero based index of the first value in the array that matches the predicate, or -1 if the value does not exist.

**Example**
``` C
//Checks to see if the element equals 3 + 4
bool predicate_args( const uint8_t* value, int arg_count, va_list ap)
{
	return *((int*)value) == va_arg(ap, int) + va_arg(ap, int);
}

uint32_t array[10] = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
LIST_PTR list = Array_To_List(array);

int index = List_FindIndexArgs(array, predicate_args, 2, 3, 4);	//Result = 6

```

***

### List_FindIndexVargs

Retrieves the index to the first value in the list that matches the predicate.


**Prototypes/Overloads**
*	List_FindIndexVargs(list, predicate, arg_count, ap)
*	List_FindIndexVargs(list, predicate, arg_count, ap, index)
*	List_FindIndexVargs(list, predicate, arg_count, ap, index, length)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>predicate</td>
<td>PREDICATE_ARGS</td>
<td>No</td>
<td>Function pointer of type PREDICATE_ARGS, used to check if an element satisfies a condition.</td>
</tr>
<tr>
<td>arg_count</td>
<td>int</td>
<td>No</td>
<td>How many variadic arguments have been passed.</td>
</tr>
<tr>
<td>ap</td>
<td>va_list</td>
<td>No</td>
<td>The variadic arguments.</td>
</tr>
<tr>
<td>index</td>
<td>index_t</td>
<td>Yes</td>
<td>The index to start searching at</td>
</tr>
<tr>
<td>length</td>
<td>length_t</td>
<td>Yes</td>
<td>How many elements to enumerate.</td>
</tr>
</table>

**Returns**

`int`

Zero based index of the first value in the array that matches the predicate, or -1 if the value does not exist.

**Example**
``` C
bool predicate_args( const uint8_t* value, int arg_count, va_list ap)
{
	return *((int*)value) == va_arg(ap, int) + va_arg(ap, int);
}


int example(int arg_count, ...)
{
	va_list ap;
	va_start(ap, arg_count);
	
	uint32_t array[10] = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
        LIST_PTR list = new_List(sizeof(uint32_t));

	return List_FindIndexVargs(list, predicate_args, arg_count, ap);	
}

void main()
{
	int index = example(2, 4, 5); //Result = 8
}

```

***

### List_Find

Retrieves a pointer to the first value in the list that matches the predicate.


**Prototypes/Overloads**
*	List_Find(list, predicate)
*	List_Find(list, predicate, index)
*	List_Find(list, predicate, index, length)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>predicate</td>
<td>PREDICATE</td>
<td>No</td>
<td>Function pointer of type PREDICATE, used to check if an element satisfies a condition.</td>
</tr>
<tr>
<td>index</td>
<td>index_t</td>
<td>Yes</td>
<td>The element to start at.</td>
</tr>
<tr>
<td>length</td>
<td>length_t</td>
<td>Yes</td>
<td>How many elements to enumerate.</td>
</tr>
</table>

**Returns**

`*`

Zero based index of the first value in the array that matches the predicate, or -1 if the value does not exist.

**Example**
``` C
//Checks to see if the element is above 5.
bool predicate(const uint8_t* value)
{
	return *((int*)value) > 5;
}

int array[10] = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};

LIST_PTR list = Array_To_List(array);

int* pointer = List_FindIndex(list, predicate);               //Returns pointer to index [5] which is 6
int* index = List_FindIndex(list, predicate, 5);		   //Result = NULL
```

***

### List_FindArgs

Retrieves a pointer to the first value in the list that matches the predicate.


**Prototypes/Overloads**
*	List_FindArgs(list, predicate, arg_count, ...)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>predicate</td>
<td>PREDICATE_ARGS</td>
<td>No</td>
<td>Function pointer of type PREDICATE_ARGS, used to check if an element satisfies a condition.</td>
</tr>
<tr>
<td>arg_count</td>
<td>int</td>
<td>No</td>
<td>How many variadic arguments have been passed.</td>
</tr>
<tr>
<td>...</td>
<td>Variadic</td>
<td>No</td>
<td>The variadic arguments.</td>
</tr>
</table>

**Returns**

`*`

A pointer to the first value in the array that matches the predicate

**Example**
``` C
//Checks to see if the element equals 3 + 4
bool predicate_args( const uint8_t* value, int arg_count, va_list ap)
{
	return *((int*)value) == va_arg(ap, int) + va_arg(ap, int);
}

uint32_t array[10] = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
LIST_PTR list = Array_To_List(array);

int* pointer = List_FindIndexArgs(array, predicate_args, 2, 3, 4);	//Result = pointer to index 6, which holds a 7

```

***

### List_FindVargs

Retrieves a pointer to the first value in the list that matches the predicate.


**Prototypes/Overloads**
*	List_FindVargs(list, predicate, arg_count, ap)
*	List_FindVargs(list, predicate, arg_count, ap, index)
*	List_FindVargs(list, predicate, arg_count, ap, index, length)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>predicate</td>
<td>PREDICATE_ARGS</td>
<td>No</td>
<td>Function pointer of type PREDICATE_ARGS, used to check if an element satisfies a condition.</td>
</tr>
<tr>
<td>arg_count</td>
<td>int</td>
<td>No</td>
<td>How many variadic arguments have been passed.</td>
</tr>
<tr>
<td>ap</td>
<td>va_list</td>
<td>No</td>
<td>The variadic arguments.</td>
</tr>
<tr>
<td>index</td>
<td>index_t</td>
<td>Yes</td>
<td>The element to start at.</td>
</tr>
<tr>
<td>length</td>
<td>length_t</td>
<td>Yes</td>
<td>How many elements to enumerate.</td>
</tr>
</table>

**Returns**

`*`

A pointer to the first value in the array that matches the predicate

**Example**
``` C
bool predicate_args( const uint8_t* value, int arg_count, va_list ap)
{
	return *((int*)value) == va_arg(ap, int) + va_arg(ap, int);
}


int* example(int arg_count, ...)
{
	va_list ap;
	va_start(ap, arg_count);
	
	uint32_t array[10] = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
        LIST_PTR list = new_List(sizeof(uint32_t));

	return List_FindIndexVargs(list, predicate_args, arg_count, ap);	
}

void main()
{
	int* index = example(2, 4, 5); //Result = pointer to index 8, which holds a 9
}

```

***

## Unsafe Macros

`Unsafe macros use malloc internally, and when you are done using, the array must be freed.`

### List_FindAllIndexes

Enumerates through each value in the list, and checks it against the predicate's condition.
Every value that satisfied the condition, its index will be added to a list and returned.


**Prototypes/Overloads**
*	List_FindAllIndexes(list, predicate)
*	List_FindAllIndexes(list, predicate, index)
*	List_FindAllIndexes(list, predicate, index, length)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>predicate</td>
<td>PREDICATE</td>
<td>No</td>
<td>Function pointer of type PREDICATE, used to check if an element satisfies a condition.</td>
</tr>
<tr>
<td>arg_count</td>
<td>int</td>
<td>No</td>
<td>How many variadic arguments have been passed.</td>
</tr>
<tr>
<td>ap</td>
<td>va_list</td>
<td>No</td>
<td>The variadic arguments.</td>
</tr>
<tr>
<td>index</td>
<td>index_t</td>
<td>Yes</td>
<td>Zero based index at which to start enumeration.</td>
</tr>
<tr>
<td>length</td>
<td>length_t</td>
<td>Yes</td>
<td>The number of elements to enumerate.</td>
</tr>
</table>

**Returns**

`LIST_PTR`

A list of zero based indexes to all values in the array that matched the predicate, or NULL if there were no matches.

**Example**
``` C
bool predicate( const ELEMENT_PTR value)
{
	return *((int*)value) > 5;
}

int array[10] = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};

LIST_PTR list = Array_To_List(array);

LIST_PTR indexes = List_FindAllIndexes(list, predicate); //Result = A list containing indexes to all the elements that satisfied the predicate.

index_t* aligned = indexes->array;

for(int i = 0; i < List_Count(indexes ); i++)
{
	int value = list->array[aligned[i]];
}

```

***

### List_FindAll

Enumerates through each value in the list, and checks it against the predicate's condition.
Every value that satisfied the condition, will have a pointer to them added to a list that will be returned.


**Prototypes/Overloads**
*	List_FindAll(list, predicate)
*	List_FindAll(list, predicate, index)
*	List_FindAll(list, predicate, index, length)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>predicate</td>
<td>PREDICATE</td>
<td>No</td>
<td>Function pointer of type PREDICATE, used to check if an element satisfies a condition.</td>
</tr>
<tr>
<td>arg_count</td>
<td>int</td>
<td>No</td>
<td>How many variadic arguments have been passed.</td>
</tr>
<tr>
<td>ap</td>
<td>va_list</td>
<td>No</td>
<td>The variadic arguments.</td>
</tr>
<tr>
<td>index</td>
<td>index_t</td>
<td>Yes</td>
<td>Zero based index at which to start enumeration.</td>
</tr>
<tr>
<td>length</td>
<td>length_t</td>
<td>Yes</td>
<td>The number of elements to enumerate.</td>
</tr>
</table>

**Returns**

`LIST_PTR`

A list of pointers to each value in the list that matched the predicate's conditions, or NULL if there were no matches.

**Example**
``` C
bool predicate( const ELEMENT_PTR value)
{
	return *((int*)value) > 5;
}

int array[10] = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};

LIST_PTR list = Array_To_List(array);

LIST_PTR pointers = List_FindAllIndexes(list, predicate); //Result = A list containing pointers to all the elements that satisfied the predicate.

int** aligned = pointers->array;

for(int i = 0; i < List_Count(pointers); i++)
{
	int value = *aligned[i];
}

```

***

### List_FindAllValues

Enumerates through each value in the list, and checks it against the predicate's condition.
Every value that satisfied the condition, will be added to a list and returned.


**Prototypes/Overloads**
*	List_FindAllValues(list, predicate)
*	List_FindAllValues(list, predicate, index)
*	List_FindAllValues(list, predicate, index, length)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>predicate</td>
<td>PREDICATE</td>
<td>No</td>
<td>Function pointer of type PREDICATE, used to check if an element satisfies a condition.</td>
</tr>
<tr>
<td>arg_count</td>
<td>int</td>
<td>No</td>
<td>How many variadic arguments have been passed.</td>
</tr>
<tr>
<td>ap</td>
<td>va_list</td>
<td>No</td>
<td>The variadic arguments.</td>
</tr>
<tr>
<td>index</td>
<td>index_t</td>
<td>Yes</td>
<td>Zero based index at which to start enumeration.</td>
</tr>
<tr>
<td>length</td>
<td>length_t</td>
<td>Yes</td>
<td>The number of elements to enumerate.</td>
</tr>
</table>

**Returns**

`LIST_PTR`

A list of values from the original list that matched the conditions defined by predicate, or NULL if there was no matches.

**Example**
``` C
bool predicate( const ELEMENT_PTR value)
{
	return *((int*)value) > 5;
}

int array[10] = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};

LIST_PTR list = Array_To_List(array);

LIST_PTR values = List_FindAllIndexes(list, predicate); //Result = A list containing copies of the values that satisfied the predicate.

int* aligned = values->array;

for(int i = 0; i < List_Count(values ); i++)
{
	int value = aligned[i];
}

```

***

### List_FindAllIndexesArgs

Enumerates through each value in the list, and checks it against the predicate's condition.
Every value that satisfied the condition, its index will be added to a list and returned.


**Prototypes/Overloads**
*	List_FindAllIndexesArgs(list, predicate, arg_count, ...)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>predicate</td>
<td>PREDICATE_ARGS</td>
<td>No</td>
<td>Function pointer of type PREDICATE_ARGS, used to check if an element satisfies a condition.</td>
</tr>
<tr>
<td>arg_count</td>
<td>int</td>
<td>No</td>
<td>How many variadic arguments have been passed.</td>
</tr>
<tr>
<td>...</td>
<td>Variadic</td>
<td>No</td>
<td>The variadic arguments.</td>
</tr>
</table>

**Returns**

`LIST_PTR`

A list of zero based indexes to all values in the array that matched the predicate, or NULL if there were no matches.

**Example**
``` C
bool predicate_args( const uint8_t* value, int arg_count, va_list ap)
{
        int value = *((int*)value);
	return value  > va_arg(ap, int) || value  < va_arg(ap, int);
}

void main()
{
	index_t* indexes = List_FindAllIndexesArgs(list, predicate_args, 2, 3, 6);	

	if(index != NULL)
	{
		for(int i = 0; i < List_Count(indexes ); i++)
		{
			int value = list->array[indexes[i]];
		}
	}
}

```

***

### List_FindAllArgs

Enumerates through each value in the list, and checks it against the predicate's condition.
Every value that satisfied the condition, will have a pointer to them added to a list that will be returned.


**Prototypes/Overloads**
*	List_FindAllArgs(list, predicate, arg_count, ...)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>predicate</td>
<td>PREDICATE_ARGS</td>
<td>No</td>
<td>Function pointer of type PREDICATE_ARGS, used to check if an element satisfies a condition.</td>
</tr>
<tr>
<td>arg_count</td>
<td>int</td>
<td>No</td>
<td>How many variadic arguments have been passed.</td>
</tr>
<tr>
<td>...</td>
<td>Variadic</td>
<td>No</td>
<td>The variadic arguments.</td>
</tr>
</table>

**Returns**

`LIST_PTR`

A list containing pointers to each value in the list that matched the predicate's conditions, or NULL if there were no matches.

**Example**
``` C
bool predicate_args( const uint8_t* value, int arg_count, va_list ap)
{
        int value = *((int*)value);
	return value  > va_arg(ap, int) || value  < va_arg(ap, int);
}

void main()
{
	int** pointers = List_FindAllIndexesArgs(list, predicate_args, 2, 3, 6);

	if(index != NULL)
	{
		for(int i = 0; i < List_Count(pointers ); i++)
		{
			int value = *pointers[i];
		}
	}
}

```

***

### List_FindAllValuesArgs

Enumerates through each value in the list, and checks it against the predicate's condition.
Every value that satisfied the condition, will be added to a list and returned.


**Prototypes/Overloads**
*	List_FindAllValuesArgs(list, predicate, arg_count, ...)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>predicate</td>
<td>PREDICATE_ARGS</td>
<td>No</td>
<td>Function pointer of type PREDICATE_ARGS, used to check if an element satisfies a condition.</td>
</tr>
<tr>
<td>arg_count</td>
<td>int</td>
<td>No</td>
<td>How many variadic arguments have been passed.</td>
</tr>
<tr>
<td>...</td>
<td>Variadic</td>
<td>No</td>
<td>The variadic arguments.</td>
</tr>
</table>

**Returns**

`LIST_PTR`

A list of values from the original list that matched the conditions defined by predicate, or NULL if there was no matches.

**Example**
``` C
bool predicate_args( const uint8_t* value, int arg_count, va_list ap)
{
        int value = *((int*)value);
	return value  > va_arg(ap, int) || value  < va_arg(ap, int);
}

void main()
{
	int* values = List_FindAllIndexesArgs(list, predicate_args, 2, , 3, 6);	

	if(values != NULL)
	{
		int value = values[i];
	}
}

```

***

### List_FindAllIndexesVargs

Enumerates through each value in the list, and checks it against the predicate's condition.
Every value that satisfied the condition, its index will be added to a list and returned.


**Prototypes/Overloads**
*	List_FindAllIndexesVargs(list, predicate, arg_count, ...)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>predicate</td>
<td>PREDICATE_ARGS</td>
<td>No</td>
<td>Function pointer of type PREDICATE_ARGS, used to check if an element satisfies a condition.</td>
</tr>
<tr>
<td>arg_count</td>
<td>int</td>
<td>No</td>
<td>How many variadic arguments have been passed.</td>
</tr>
<tr>
<td>ap</td>
<td>va_list</td>
<td>No</td>
<td>The variadic arguments.</td>
</tr>
</table>

**Returns**

`LIST_PTR`

A list of zero based indexes to all values in the array that matched the predicate, or NULL if there were no matches.

**Example**
``` C
bool predicate_args( const uint8_t* value, int arg_count, va_list ap)
{
        int value = *((int*)value);
	return value  > va_arg(ap, int) || value  < va_arg(ap, int);
}


LIST_PTR example(int arg_count, ...)
{
	va_list ap;
	va_start(ap, arg_count);
	
	uint32_t array[10] = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
        LIST_PTR list = new_List(sizeof(uint32_t));

	LIST_PTR matches = List_FindAllIndexesArgs(list, predicate_args, arg_count, ap);	

	List_Delete(list);

	return matches;
}

void main()
{
	index_t* indexes = example(2, 3, 6);

	if(index != NULL)
	{
		for(int i = 0; i < List_Count(indexes ); i++)
		{
			int value = list->array[indexes [i]];
		}
	}
}

```

***

### List_FindAllVargs

Enumerates through each value in the list, and checks it against the predicate's condition.
Every value that satisfied the condition, will have a pointer to them added to a list that will be returned.


**Prototypes/Overloads**
*	List_FindAllVargs(list, predicate, arg_count, ...)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>predicate</td>
<td>PREDICATE_ARGS</td>
<td>No</td>
<td>Function pointer of type PREDICATE_ARGS, used to check if an element satisfies a condition.</td>
</tr>
<tr>
<td>arg_count</td>
<td>int</td>
<td>No</td>
<td>How many variadic arguments have been passed.</td>
</tr>
<tr>
<td>ap</td>
<td>va_list</td>
<td>No</td>
<td>The variadic arguments.</td>
</tr>
</table>

**Returns**

`LIST_PTR`

A list containing pointers to each value in the list that matched the predicate's conditions, or NULL if there were no matches.

**Example**
``` C
bool predicate_args( const uint8_t* value, int arg_count, va_list ap)
{
        int value = *((int*)value);
	return value  > va_arg(ap, int) || value  < va_arg(ap, int);
}


LIST_PTR example(int arg_count, ...)
{
	va_list ap;
	va_start(ap, arg_count);
	
	uint32_t array[10] = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
        LIST_PTR list = new_List(sizeof(uint32_t));

	LIST_PTR matches = List_FindAllIndexesArgs(list, predicate_args, arg_count, ap);	

	List_Delete(list);

	return matches;
}

void main()
{
	int** pointers = example(2, 3, 6);

	if(index != NULL)
	{
		for(int i = 0; i < List_Count(pointers ); i++)
		{
			int value = *pointers[i];
		}
	}
}

```

***

### List_FindAllValuesVargs

Enumerates through each value in the list, and checks it against the predicate's condition.
Every value that satisfied the condition, will be added to a list and returned.


**Prototypes/Overloads**
*	List_FindAllValuesVargs(list, predicate, arg_count, ...)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>predicate</td>
<td>PREDICATE_ARGS</td>
<td>No</td>
<td>Function pointer of type PREDICATE_ARGS, used to check if an element satisfies a condition.</td>
</tr>
<tr>
<td>arg_count</td>
<td>int</td>
<td>No</td>
<td>How many variadic arguments have been passed.</td>
</tr>
<tr>
<td>ap</td>
<td>va_list</td>
<td>No</td>
<td>The variadic arguments.</td>
</tr>
</table>

**Returns**

`LIST_PTR`

A list of values from the original list that matched the conditions defined by predicate, or NULL if there was no matches.

**Example**
``` C
bool predicate_args( const uint8_t* value, int arg_count, va_list ap)
{
        int value = *((int*)value);
	return value  > va_arg(ap, int) || value  < va_arg(ap, int);
}


LIST_PTR example(int arg_count, ...)
{
	va_list ap;
	va_start(ap, arg_count);
	
	uint32_t array[10] = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
        LIST_PTR list = new_List(sizeof(uint32_t));

	LIST_PTR matches = List_FindAllIndexesArgs(list, predicate_args, arg_count, ap);	

	List_Delete(list);

	return matches;
}

void main()
{
	int* values = example(2, 3, 6);

	if(index != NULL)
	{
		int value = values [i];
	}
}

```

***

### List_GetRange

Gets a range of elements from a list, and returns them inside a new list.


**Prototypes/Overloads**
*	List_GetRange(list, index, length)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>index</td>
<td>index_t</td>
<td>No</td>
<td>Zero based index at which to start enumeration.</td>
</tr>
<tr>
<td>length</td>
<td>length_t</td>
<td>No</td>
<td>The number of elements to get.</td>
</tr>
</table>

**Returns**

`LIST_PTR`

Pointer to the new list containing the range.

**Example**
``` C
int array[10] = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};

LIST_PTR list = Array_To_List(array);

LIST_PTR range = List_GetRange(list, 5, 3);     //Result = range->array = {6, 7, 8}
```

***

### List_InsertRange

Inserts an array of values into a list, at the specified index.
If range has elements that are a different size than the list, it will discard or pad bytes while inserting.


**Prototypes/Overloads**
*	List_InsertRange(list, range, index)
*	List_InsertRange(list, range, index, length)
*	List_InsertRange(list, range, index, length, elem_size)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>range</td>
<td>ARRAY_PTR</td>
<td>No</td>
<td>The range of values to insert.</td>
</tr>
<tr>
<td>index</td>
<td>index_t</td>
<td>No</td>
<td>Zero based index at which to insert the range.</td>
</tr>
<tr>
<td>length</td>
<td>length_t</td>
<td>Yes</td>
<td>The number of elements in range. *Required for pointer arrays.</td>
</tr>
<tr>
<td>elem_size</td>
<td>element_size_t</td>
<td>Yes</td>
<td>The size of the type of elements in "range." *Required when passing a struct.</td>
</tr>
</table>

**Returns**

`bool`

True if the range was inserted, or false if the capacity was at its limit.

**Example**
``` C
int array[4] = {'1', '2', '3', '4'};
char range[5] = {'r', 'a', 'n', 'g', 'e'};

LIST_PTR list = Array_To_List(array);

List_InsertRange(list, range, 2);     //Result = list->array = {'1', '2', 'r', 'a', 'n', 'g', 'e', '3', '4'}
```

***

### List_InsertList

Inserts an array of values into a list, at the specified index.

`If insert_list->elem_size is different than list->elem_size, it will discard or pad bytes while inserting.`


**Prototypes/Overloads**
*	List_InsertList(list, insert_list, index)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>insert_list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list_t which will be inserted.</td>
</tr>
<tr>
<td>index</td>
<td>index_t</td>
<td>No</td>
<td>Zero based index at which to insert the list.</td>
</tr>
</table>

**Returns**

`bool`

True if the range was inserted, or false if the capacity was at its limit.

**Example**
``` C
int array[4] = {'1', '2', '3', '4'};
char range[5] = {'r', 'a', 'n', 'g', 'e'};

LIST_PTR list = Array_To_List(array);
LIST_PTR listRange= Array_To_List(range);

List_InsertList(list, listRange, 2);     //Result = list->array = {'1', '2', 'r', 'a', 'n', 'g', 'e', '3', '4'}
```

***

### List_Insert

Inserts a value into the list, at the specified index.

`If the value is a different size than values in the list, it will discard or pad bytes while inserting.`

**Prototypes/Overloads**
*	List_Insert(list, value, index)
*	List_Insert(list, value, index, elem_size)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>value</td>
<td>Any</td>
<td>No</td>
<td>Value or pointer to the value..</td>
</tr>
<tr>
<td>index</td>
<td>index_t</td>
<td>No</td>
<td>Zero based index at which to insert the value.</td>
</tr>
<tr>
<td>elem_size</td>
<td>element_size_t</td>
<td>Yes</td>
<td>The size of the type of elements in "range." *Required when passing a struct or pointer.</td>
</tr>
</table>

**Returns**

`bool`

True if the value was inserted, or false if the capacity was at its limit.

**Examples**

_Constant_
``` C
int array[4] = {'1', '2', '3', '4'};

LIST_PTR list = Array_To_List(array);

List_Insert(list, 'a', 2);     //Result = list->array = {'1', '2','a','3', '4'}
```

_Struct_
``` C
typedef struct
{
	int a;
	float b;
}example_struct_t;

example_struct_t array[4];

for(int i = 0; i < 4; i++)
{
	array[i].a = i;
	array[i].b = i + 0.5f;
}

example struct_t value = {.a = -1, .b = -0.5f};

LIST_PTR list = Array_To_List(array);

//elem_size required when passing structs with this method.
List_Insert(list, &value, 2, sizeof(example_struct_t); 

```

***

### List_AddRange

Adds an array of values on to the end of the list.

`If range has elements that are a different size than the list, it will discard or pad bytes while adding.`


**Prototypes/Overloads**
*	List_AddRange(list, range)								
*	List_AddRange(list, range, range_length)
*	List_AddRange(list, range, range_length, elem_size)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>range</td>
<td>ARRAY_PTR</td>
<td>No</td>
<td>The range of values to add.</td>
</tr>
<tr>
<td>length</td>
<td>length_t</td>
<td>Yes</td>
<td>The amount of elements in "range." *Required for pointer arrays.</td>
</tr>
<tr>
<td>elem_size</td>
<td>element_size_t</td>
<td>Yes</td>
<td>The size of the type of elements in "range." *Required when passing a struct.</td>
</tr>
</table>

**Returns**

`bool`

True if the range was added, or false if the capacity was at its limit.

**Example**
``` C
int array[4] = {'1', '2', '3', '4'};
char range[5] = {'r', 'a', 'n', 'g', 'e'};

LIST_PTR list = Array_To_List(array);

List_AddRange(list, range);     //Result = list->array = {'1', '2', '3', '4', 'r', 'a', 'n', 'g', 'e'}
```

***

### List_AddList

Adds a list of values on to the end of a list.

`If add_list->elem_size is different than list->elem_size, it will discard or pad bytes while adding.`

**Prototypes/Overloads**
*	List_AddList(list, add_list)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>add_list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list_t which will be added.</td>
</tr>
</table>

**Returns**

`bool`

True if the list was added, or false if the capacity was at its limit.

**Example**
``` C
int array[4] = {'1', '2', '3', '4'};
char range[5] = {'r', 'a', 'n', 'g', 'e'};

LIST_PTR list = Array_To_List(array);
LIST_PTR rangeList = Array_To_List(rangeList );

List_AddList(list, rangeList);     //Result = list->array = {'1', '2', '3', '4', 'r', 'a', 'n', 'g', 'e'}
```

***

### List_Add

Adds a value to the end of a list.

`If the value is a different size than values in the list, it will discard or pad bytes while adding.`


**Prototypes/Overloads**
*	List_Add(list, value)	
*	List_Add(list, value, elem_size)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>value</td>
<td>Any</td>
<td>No</td>
<td>Value or pointer to the value..</td>
</tr>
<tr>
<td>elem_size</td>
<td>element_size_t</td>
<td>Yes</td>
<td>The size of the type of elements in "range." *Required when passing a struct or pointer.</td>
</tr>
</table>

**Returns**

`bool`

True if the value was added, or false if the capacity was at its limit.

**Example**
``` C
int array[4] = {'1', '2', '3', '4'};

LIST_PTR list = Array_To_List(array);

List_Add(list, '5');     //Result = list->array = {'1', '2', '3', '4', '5'}
```

***

### List_PrependRange

Adds a range of values to the start of a list.

`If range has elements that are a different size than the list, it will discard or pad bytes while inserting.`


**Prototypes/Overloads**
*	List_PrependRange(list, range)
*	List_PrependRange(list, range, length)	
*	List_PrependRange(list, range, length, elem_size)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>range</td>
<td>ARRAY_PTR</td>
<td>No</td>
<td>The range of values to prepend.</td>
</tr>
<tr>
<td>length</td>
<td>length_t</td>
<td>Yes</td>
<td>The amount of elements in "range." *Required for pointer arrays.</td>
</tr>
<tr>
<td>elem_size</td>
<td>element_size_t</td>
<td>Yes</td>
<td>The size of the type of elements in "range." *Required when passing a struct.</td>
</tr>
</table>

**Returns**

`bool`

True if the values were prended, or false if the capacity was at its limit.

**Example**
``` C
int array[4] = {'1', '2', '3', '4'};
char range[5] = {'r', 'a', 'n', 'g', 'e'};

LIST_PTR list = Array_To_List(array);

List_PrependRange(list, range);     //Result = list->array = {'r', 'a', 'n', 'g', 'e', '1', '2', '3', '4'}
```

***

### List_PrependList

Adds a list of values to the start of a list.

`If prepend_list->elem_size is different than list->elem_size, it will discard or pad bytes while inserting.`


**Prototypes/Overloads**
*	/param	list			Pointer to the list
*	/param	prepend_list	Pointer to the list to prepend.

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>prepend_list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to a list_t which will be added to the start of "list."</td>
</tr>
</table>

**Returns**

`bool`

True if the list was prepended, or false if the capacity was at its limit.

**Example**
``` C
int array[4] = {'1', '2', '3', '4'};
char range[5] = {'r', 'a', 'n', 'g', 'e'};

LIST_PTR list = Array_To_List(array);
LIST_PTR listRange = Array_To_List(array);

List_PrependList(list, listRange );     //Result = list->array = {'r', 'a', 'n', 'g', 'e', '1', '2', '3', '4'}
```

***

### List_Prepend

Prepends a value to the start of a list.

`If the value is a different size than values in the list, it will discard or pad bytes while prepending.`


**Prototypes/Overloads**
*	List_Prepend(list, value)
*	List_Prepend(list, value, elem_size)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>value</td>
<td>Any</td>
<td>No</td>
<td>Value or pointer to the value..</td>
</tr>
<tr>
<td>elem_size</td>
<td>element_size_t</td>
<td>Yes</td>
<td>The size of the type of elements in "range." *Required when passing a struct or pointer.</td>
</tr>
</table>

**Returns**

`bool`

True if the value was prepended, or false if the capacity was at its limit.

**Example**
``` C
int array[4] = {'1', '2', '3', '4'};

LIST_PTR list = Array_To_List(array);

List_Prepend(list, '0');     //Result = list->array = {'0', '1', '2', '3', '4'}
```

***

### List_RemoveRange

Removes a range of values from a list.

**Prototypes/Overloads**
*	List_RemoveRange(list,  index, length)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>index</td>
<td>index_t</td>
<td>No</td>
<td>The element to start removing at.</td>
</tr>
<tr>
<td>length</td>
<td>length_t</td>
<td>No</td>
<td>How many elements to remove.</td>
</tr>
</table>

**Returns**

`void`

**Example**
``` C
int array[4] = {'1', '2', '3', '4'};

LIST_PTR list = Array_To_List(array);

List_RemoveRange(list, 1, 2);     //Result = list->array = {'1', '4'}
```

***

### List_RemoveAt

Removes an element from a list, at a specified index.

**Prototypes/Overloads**
*	List_RemoveAt(list,  index)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>index</td>
<td>index_t</td>
<td>No</td>
<td>The element to start removing at.</td>
</tr>
</table>

**Returns**

`void`

**Example**
``` C
int array[4] = {'1', '2', '3', '4'};

LIST_PTR list = Array_To_List(array);

List_Remove(list, 1);     //Result = list->array = {'1', '3', '4'}
```

***

### List_RemoveAt

Removes the first element from the list that matches value.

**Prototypes/Overloads**
*	List_Remove(list, value)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>value</td>
<td>Any</td>
<td>No</td>
<td>The value to remove from the list.</td>
</tr>
</table>

**Returns**

`bool`

True or false depending if a value was removed.

**Example**
``` C
int array[4] = {'1', '2', '3', '4'};

LIST_PTR list = Array_To_List(array);

bool removed = List_Remove(list, '2');     //Result = true | list->array = {'1', '3', '4'}

removed  = List_Remove(list, 1);           //Result = false | list->array = {'1', '3', '4'}
```

***

### List_RemoveAll

Removes all elements from the list that matches the value.

**Prototypes/Overloads**
*	List_RemoveAll(list, value)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>value</td>
<td>Any</td>
<td>No</td>
<td>The value used to determine what elements to remove from "list."</td>
</tr>
</table>

**Returns**

`uint32_t`

A count of how many elements were removed.

**Example**
``` C
int array[8] = {'1', '2', '3', '4', '1', '2', '3', '4'};

LIST_PTR list = Array_To_List(array);

uint32_t removed = List_RemoveAll(list, '3');     //Result = 2 | list->array = {'1', '2', '4', '1', '2', '4'}
```

***

### List_RemoveMatch

Removes the first element in the list, that satisfies the predicate's condition.

**Prototypes/Overloads**
*	List_RemoveMatch(list, predicate)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>predicate</td>
<td>PREDICATE</td>
<td>No</td>
<td>Function pointer of type PREDICATE, used to check if an element satisfies a condition.</td>
</tr>
</table>

**Returns**

`bool`

True or false depending on if an item was matched and removed.

**Example**
``` C

bool predicate(const ELEMENT_PTR element)
{
	return *(int*)element % 2 == 1;
}

int array[8] = {'1', '2', '3', '4', '1', '2', '3', '4'};

LIST_PTR list = Array_To_List(array);

bool removed = List_RemoveMatch(list, predicate);     //Result = true | list->array = {'2', '3', '4', '1', '2', '3', '4'}
```

***

### List_RemoveAllMatching

Removes all elements in the list that satisfies the predicate's condition.

**Prototypes/Overloads**
*	List_RemoveAllMatching(list, predicate)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>predicate</td>
<td>PREDICATE</td>
<td>No</td>
<td>Function pointer of type PREDICATE, used to check if an element satisfies a condition.</td>
</tr>
</table>

**Returns**

`bool`

True or false depending on if an item was matched and removed.

**Example**
``` C

bool predicate(const ELEMENT_PTR element)
{
	return *(int*)element % 2 == 1;
}

int array[8] = {'1', '2', '3', '4', '1', '2', '3', '4'};

LIST_PTR list = Array_To_List(array);

uint32_t removed = List_RemoveAllMatching(list, predicate);     //Result = 4 | list->array = {'2', '4', '2', '4'}
```

***

### List_RemoveMatch_Vargs

Removes the first element in the list, that satisfies the predicate's condition.

**Prototypes/Overloads**
*	List_RemoveMatch_Vargs(list, predicate, arg_count, ap)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>predicate</td>
<td>PREDICATE_ARGS</td>
<td>No</td>
<td>Function pointer of type PREDICATE_ARGS, used to check if an element satisfies a condition.</td>
</tr>
<tr>
<td>arg_count</td>
<td>int</td>
<td>No</td>
<td>How many variadic arguments have been passed.</td>
</tr>
<tr>
<td>ap</td>
<td>va_list</td>
<td>No</td>
<td>The variadic arguments.</td>
</tr>
</table>

**Returns**

`bool`

True or false depending on if an item was matched and removed.

**Example**
``` C
bool predicate_args( const uint8_t* value, int arg_count, va_list ap)
{
	return *((int*)value) % va_arg(ap, int) == va_arg(ap, int);
}


bool example(LIST_PTR  list, int arg_count, ...)
{
	va_list ap;
	va_start(ap, arg_count);
	return List_RemoveMatch_Vargs(list, predicate_args, arg_count, ap);	
}

void main()
{
        uint32_t array[10] = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
        LIST_PTR list = new_List(sizeof(uint32_t));
	bool removed = example(list, 2, 3, 0); //Result = true | list->array = {1, 2, 4, 5, 6, 7, 8, 9, 10}
}

```

***

### List_RemoveAllMatching_Vargs

Removes all elements in the list that satisfies the predicate's condition.

**Prototypes/Overloads**
*	List_RemoveAllMatching_Vargs(list, predicate, arg_count, ap)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>predicate</td>
<td>PREDICATE_ARGS</td>
<td>No</td>
<td>Function pointer of type PREDICATE_ARGS, used to check if an element satisfies a condition.</td>
</tr>
<tr>
<td>arg_count</td>
<td>int</td>
<td>No</td>
<td>How many variadic arguments have been passed.</td>
</tr>
<tr>
<td>ap</td>
<td>va_list</td>
<td>No</td>
<td>The variadic arguments.</td>
</tr>
</table>

**Returns**

`uint32_t`

Count of how many elements were removed from the list.

**Example**
``` C
bool predicate_args( const uint8_t* value, int arg_count, va_list ap)
{
	return *((int*)value) % va_arg(ap, int) == va_arg(ap, int);
}


bool example(LIST_PTR  list, int arg_count, ...)
{
	va_list ap;
	va_start(ap, arg_count);
	return List_RemoveAllMatching_Vargs(list, predicate_args, arg_count, ap);	
}

void main()
{
        uint32_t array[10] = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
        LIST_PTR list = new_List(sizeof(uint32_t));
	uint32_t removed = example(list, 2, 3, 1); //Result = 4 | list->array = {2, 3, 5, 6, 8, 9}
}

```

***

### List_RemoveMatch_Args

Removes the first element in the list, that satisfies the predicate's condition.

**Prototypes/Overloads**
*	List_RemoveMatch_Args(list, predicate, arg_count, ...)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>predicate</td>
<td>PREDICATE_ARGS</td>
<td>No</td>
<td>Function pointer of type PREDICATE_ARGS, used to check if an element satisfies a condition.</td>
</tr>
<tr>
<td>arg_count</td>
<td>int</td>
<td>No</td>
<td>How many variadic arguments have been passed.</td>
</tr>
<tr>
<td>...</td>
<td>Variadic</td>
<td>No</td>
<td>The variadic arguments.</td>
</tr>
</table>

**Returns**

`bool`

True or false depending on if an item was matched and removed.

**Example**
``` C
bool predicate_args( const uint8_t* value, int arg_count, va_list ap)
{
	return *((int*)value) % va_arg(ap, int) == va_arg(ap, int);
}


void main()
{
        uint32_t array[10] = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
        LIST_PTR list = new_List(sizeof(uint32_t));
	bool removed = List_RemoveMatch_Vargs(list, predicate_args, 2, 3, 0); //Result = true | list->array = {1, 2, 4, 5, 6, 7, 8, 9, 10}
}

```

***

### List_RemoveAllMatching_Args

Removes all elements in the list that satisfies the predicate's condition.

**Prototypes/Overloads**
*	List_RemoveAllMatching_Args(list, predicate, arg_count, ...)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>predicate</td>
<td>PREDICATE_ARGS</td>
<td>No</td>
<td>Function pointer of type PREDICATE_ARGS, used to check if an element satisfies a condition.</td>
</tr>
<tr>
<td>arg_count</td>
<td>int</td>
<td>No</td>
<td>How many variadic arguments have been passed.</td>
</tr>
<tr>
<td>...</td>
<td>Variadic</td>
<td>No</td>
<td>The variadic arguments.</td>
</tr>
</table>

**Returns**

`uint32_t`

Count of how many elements were removed from the list.

**Example**
``` C
bool predicate_args( const uint8_t* value, int arg_count, va_list ap)
{
	return *((int*)value) % va_arg(ap, int) == va_arg(ap, int);
}

void main()
{
        uint32_t array[10] = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
        LIST_PTR list = new_List(sizeof(uint32_t));
	uint32_t removed =  List_RemoveAllMatching_Vargs(list, predicate_args, 2, 3, 1); //Result = 4 | list->array = {2, 3, 5, 6, 8, 9}
}

```

***

### List_Reverse

Reverse the list's elements in memory.

**Prototypes/Overloads**
*	List_Reverse(list)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
</table>

**Returns**

`void`


**Example**
``` C
int array[4] = {1, 2, 3, 4};
LIST_PTR list = Array_To_List(array);

List_Reverse(list);

/*list->array = {4, 3, 2, 1}


```

***

### List_ConvertTo

Casts all values in a list, and returns a new list containing all the cast values.

**Prototypes/Overloads**
*	List_ConvertTo(list, oldType, newType)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>oldType</td>
<td>enum  type_sized_t</td>
<td>No</td>
<td>The current type of elements in the list.</td>
</tr>
<tr>
<td>newType</td>
<td>enum type_sized_t</td>
<td>No</td>
<td>The type to cast the elements to.</td>
</tr>
</table>

**Returns**

`LIST_PTR`

A new list containing the converted values.

**Example**
``` C

float array[4] = {-1.5f, 2.5f, 3.5f, -4.5f};
LIST_PTR list = Array_To_List(array);

LIST_PTR castList= List_ConvertTo(list, TYPE_SIZED_FLOAT, TYPE_SIZED_I32);

/*castList->array = {-1, 2, 3, -4};

```

## DMA Macros

### Array_DMA_CopyTo_List

Initializes a list, and copies an already existing array to the list via DMA.

**Prototypes/Overloads**
*	Array_DMA_CopyTo_List(array)
*	Array_DMA_CopyTo_List(array, length)
*	Array_DMA_CopyTo_List(array, length, populated_length)
*	Array_DMA_CopyTo_List(array, length, populated_length, elem_size)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>array</td>
<td>ARRAY_PTR</td>
<td>No</td>
<td>Pointer to the start of the array.</td>
</tr>
<tr>
<td>length</td>
<td>length_t</td>
<td>Yes</td>
<td>The length of the array.</td>
</tr>
<tr>
<td>populated_length</td>
<td>length_t</td>
<td>Yes</td>
<td>The amount of elements currently in the array.</td>
</tr>
<tr>
<td>elem_size</td>
<td>element_size_t</td>
<td>Yes</td>
<td>The size of a single element in the array. *Required if passing a pointer whos type does not represent the internal values. (ARRAY_PTR, void*)</td>
</tr>
</table>

**Returns**

`LIST_PTR(list_t*)`	

A pointer to the newly allocated list.

**Example**
``` C
int length = GENETICC_DMA_MIN_TRANSACTION_COUNT;
int array[length];

//Fill the array with something
for(int i = 0; i < length ; i++)
{
	array[i] = i;
}

LIST_PTR list = Array_DMA_CopyTo_List(&array); 

/*Do other stuff*/


//Wait for DMA transfer to finish.
geneticc_dma_wait_for_transfer(list);

```

***

### Array_DMA_Copy_Init_List

Allocates and initializes a list, and then copies an already existing array to the list via DMA.

**Prototypes/Overloads**
*	Array_DMA_Copy_Init_List(array, out_list)
*	Array_DMA_Copy_Init_List(array, length, out_list)
*	Array_DMA_Copy_Init_List(array, length, populated_length, out_list)
*	Array_DMA_Copy_Init_List(array, length, populated_length, elem_size, out_list)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>array</td>
<td>ARRAY_PTR</td>
<td>No</td>
<td>Pointer to the start of the array.</td>
</tr>
<tr>
<td>length</td>
<td>length_t</td>
<td>Yes</td>
<td>The length of the array.</td>
</tr>
<tr>
<td>populated_length</td>
<td>length_t</td>
<td>Yes</td>
<td>The amount of elements currently in the array.</td>
</tr>
<tr>
<td>elem_size</td>
<td>element_size_t</td>
<td>Yes</td>
<td>The size of a single element in the array. *Required if passing a pointer whos type does not represent the internal values. (ARRAY_PTR, void*)</td>
</tr>
<tr>
<td>out_list</td>
<td>LIST_PTR</td>
<td>Yes</td>
<td>The initialized list.</td>
</tr>
</table>

**Returns**

`void`	

**Example**
``` C
int length = GENETICC_DMA_MIN_TRANSACTION_COUNT;
int array[length];

//Fill the array with something
for(int i = 0; i < length ; i++)
{
	array[i] = i;
}

list_t list;

Array_DMA_Copy_Init_List(&array, &list); 

/*Do other stuff*/


//Wait for DMA transfer to finish.
geneticc_dma_wait_for_transfer(list);

```

***

### List_DMA_GetRange

Allocates a new list, and copies a range of values from the old list to the new via DMA.

**Prototypes/Overloads**
*	List_DMA_GetRange(list, index, length)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list of values that will be copied.</td>
</tr>
<tr>
<td>index</td>
<td>index_t</td>
<td>No</td>
<td>The zero-based index at which to start copying values.</td>
</tr>
<tr>
<td>length</td>
<td>length_t</td>
<td>No</td>
<td>The amount of elements to copy..</td>
</tr>
</table>

**Returns**

`LIST_PTR`	

Pointer to the new list.

**Example**
``` C
int length = GENETICC_DMA_MIN_TRANSACTION_COUNT * 2;
int array[length];

//Fill the array with something
for(int i = 0; i < length ; i++)
{
	array[i] = i;
}

LIST_PTR list = Array_To_List(&array); 

LIST_PTR range = List_DMA_GetRange(list, GENETICC_DMA_MIN_TRANSACTION_COUNT / 2, GENETICC_DMA_MIN_TRANSACTION_COUNT / 2);

/*Do other stuff*/

//Wait for DMA transfer to finish.
geneticc_dma_wait_for_transfer(list);

```

***

### List_DMA_InsertRange

Inserts an array of values into a list, at the specified index, using DMA.

**Prototypes/Overloads**
*	List_DMA_InsertRange(list, range, index)
*	List_DMA_InsertRange(list, range, index, range_length)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list that will receive the values.</td>
</tr>
<tr>
<td>range</td>
<td>ARRAY_PTR</td>
<td>No</td>
<td>Pointer to the array of values to insert.</td>
</tr>
<tr>
<td>index</td>
<td>index_t</td>
<td>No</td>
<td>The zero-based index at which to start inserting values.</td>
</tr>
<tr>
<td>length</td>
<td>length_t</td>
<td>No</td>
<td>The amount of elements to insert.</td>
</tr>
</table>

**Returns**

`bool`	

True if the DMA transfer was registered. False if there was no capacity in the list, or if the maximum transfer count has been reached.

**Example**
``` C
int length = GENETICC_DMA_MIN_TRANSACTION_COUNT;
int array1[length];
int array2[length];

//Fill the array with something
for(int i = 0; i < length ; i++)
{
	array1[i] = i;
	array2[i] = -i;
}

LIST_PTR list = Array_To_List(&array1); 

List_DMA_InsertRange(list, array2, GENETICC_DMA_MIN_TRANSACTION_COUNT / 2, GENETICC_DMA_MIN_TRANSACTION_COUNT);

/*Do other stuff*/

//Wait for DMA transfer to finish.
geneticc_dma_wait_for_transfer(list);

```

***

### List_DMA_InsertList

Inserts a list of values into a another list, at the specified index, using DMA.

**Prototypes/Overloads**
*	List_DMA_InsertList_DMA(list, insert_list, index)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list that will receive the values.</td>
</tr>
<tr>
<td>insert_list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list that will be inserted</td>
</tr>
<tr>
<td>index</td>
<td>index_t</td>
<td>No</td>
<td>The zero-based index at which to start inserting values.</td>
</tr>
</table>

**Returns**

`bool`	

True if the DMA transfer was registered. False if there was no capacity in the list, or if the maximum transfer count has been reached.

**Example**
``` C
int length = GENETICC_DMA_MIN_TRANSACTION_COUNT;
int array1[length];
int array2[length];

//Fill the array with something
for(int i = 0; i < length ; i++)
{
	array1[i] = i;
	array2[i] = -i;
}

LIST_PTR list1 = Array_To_List(&array1); 
LIST_PTR list2 = Array_To_List(&array2); 

List_DMA_InsertList(list1, list2 , GENETICC_DMA_MIN_TRANSACTION_COUNT / 2);

/*Do other stuff*/

//Wait for DMA transfer to finish.
geneticc_dma_wait_for_transfer(list1);

```

***

### List_DMA_Insert

Inserts a list of values into a another list, at the specified index, using DMA.

**Prototypes/Overloads**
*	List_DMA_Insert(list, value, index)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list that will receive the values.</td>
</tr>
<tr>
<td>value</td>
<td>Any</td>
<td>No</td>
<td>Value or pointer to a value.</td>
</tr>
<tr>
<td>index</td>
<td>index_t</td>
<td>No</td>
<td>The zero-based index at which to insert the value.</td>
</tr>
</table>

**Returns**

`bool`	

True if the DMA transfer was registered. False if there was no capacity in the list, or if the maximum transfer count has been reached.

**Example**
``` C
int length = GENETICC_DMA_MIN_TRANSACTION_COUNT * 2;
int array[length];

//Fill the array with something
for(int i = 0; i < length ; i++)
{
	array[i] = i;
}

LIST_PTR list = Array_To_List(&array); 

//Even though only 4 bytes are being inserted,
//insert functions shuffle the memory around to achieve its goal.
List_DMA_Insert(list, 0x0abccdd, GENETICC_DMA_MIN_TRANSACTION_COUNT / 2);

/*Do other stuff*/

//Wait for DMA transfer to finish.
geneticc_dma_wait_for_transfer(list1);

```

***

### List_DMA_AddRange

Inserts an array of values into a list, at the specified index, using DMA.

**Prototypes/Overloads**
*	List_DMA_AddRange(list, range)
*	List_DMA_AddRange(list, range, length)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list that will receive the values.</td>
</tr>
<tr>
<td>range</td>
<td>ARRAY_PTR</td>
<td>No</td>
<td>Pointer to the array of values to add.</td>
</tr>
<tr>
<td>length</td>
<td>length_t</td>
<td>No</td>
<td>The amount of elements to add.</td>
</tr>
</table>

**Returns**

`bool`	

True if the DMA transfer was registered. False if there was no capacity in the list, or if the maximum transfer count has been reached.

**Example**
``` C
int length = GENETICC_DMA_MIN_TRANSACTION_COUNT;
int array1[length];
int array2[length];

//Fill the array with something
for(int i = 0; i < length ; i++)
{
	array1[i] = i;
	array2[i] = -i;
}

LIST_PTR list = Array_To_List(&array1); 

List_DMA_AddRange(list, array2, GENETICC_DMA_MIN_TRANSACTION_COUNT);

/*Do other stuff*/

//Wait for DMA transfer to finish.
geneticc_dma_wait_for_transfer(list);

```

***

### List_DMA_AddList

Inserts a list of values into a another list, at the specified index, using DMA.

**Prototypes/Overloads**
*	List_DMA_AddList_DMA(list, add_list)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list that will receive the values.</td>
</tr>
<tr>
<td>add_list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list that will be added to the end</td>
</tr>
</table>

**Returns**

`bool`	

True if the DMA transfer was registered. False if there was no capacity in the list, or if the maximum transfer count has been reached.

**Example**
``` C
int length = GENETICC_DMA_MIN_TRANSACTION_COUNT;
int array1[length];
int array2[length];

//Fill the array with something
for(int i = 0; i < length ; i++)
{
	array1[i] = i;
	array2[i] = -i;
}

LIST_PTR list1 = Array_To_List(&array1); 
LIST_PTR list2 = Array_To_List(&array2); 

List_DMA_AddList(list1, list2);

/*Do other stuff*/

//Wait for DMA transfer to finish.
geneticc_dma_wait_for_transfer(list1);

```

***

### List_DMA_Add

`Not recommended, DMA will only be used in rare cases and will cause a performance hit over regular List_Add`

Adds a value to the end of a list, using DMA.

**Prototypes/Overloads**
*	List_DMA_Add(list, value)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list that will receive the values.</td>
</tr>
<tr>
<td>value</td>
<td>Any</td>
<td>No</td>
<td>Value or pointer to a value.</td>
</tr>
</table>

**Returns**

`bool`	

True if the DMA transfer was registered. False if there was no capacity in the list, or if the maximum transfer count has been reached.

**Example**
``` C
int length = GENETICC_DMA_MIN_TRANSACTION_COUNT * 2;
int array[length];

//Fill the array with something
for(int i = 0; i < length ; i++)
{
	array[i] = i;
}

LIST_PTR list = Array_To_List(&array); 

List_DMA_Add(list, 0x0abccdd);

/*Do other stuff*/

//Wait for DMA transfer to finish.
geneticc_dma_wait_for_transfer(list1);

```

***

### List_DMA_PrependRange

Inserts an array of values into a list, at the specified index, using DMA.

**Prototypes/Overloads**
*	List_DMA_PrependRange(list, range)
*	List_DMA_PrependRange(list, range, range_length)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list that will receive the values.</td>
</tr>
<tr>
<td>range</td>
<td>ARRAY_PTR</td>
<td>No</td>
<td>Pointer to the array of values to add.</td>
</tr>
<tr>
<td>length</td>
<td>length_t</td>
<td>No</td>
<td>The amount of elements to add.</td>
</tr>
</table>

**Returns**

`bool`	

True if the DMA transfer was registered. False if there was no capacity in the list, or if the maximum transfer count has been reached.

**Example**
``` C
int length = GENETICC_DMA_MIN_TRANSACTION_COUNT;
int array1[length];
int array2[length];

//Fill the array with something
for(int i = 0; i < length ; i++)
{
	array1[i] = i;
	array2[i] = -i;
}

LIST_PTR list = Array_To_List(&array1); 

List_DMA_PrependRange(list, array2);

/*Do other stuff*/

//Wait for DMA transfer to finish.
geneticc_dma_wait_for_transfer(list);

```

***

### List_DMA_PrependList

Adds a list of values to the start of a list, using DMA.

**Prototypes/Overloads**
*	List_DMA_Prepend(list, value)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list that will receive the values.</td>
</tr>
<tr>
<td>prepend_list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list that will be added to the start.</td>
</tr>
</table>

**Returns**

`bool`	

True if the DMA transfer was registered. False if there was no capacity in the list, or if the maximum transfer count has been reached.

**Example**
``` C
int length = GENETICC_DMA_MIN_TRANSACTION_COUNT;
int array1[length];
int array2[length];

//Fill the array with something
for(int i = 0; i < length ; i++)
{
	array1[i] = i;
	array2[i] = -i;
}

LIST_PTR list1 = Array_To_List(&array1); 
LIST_PTR list2 = Array_To_List(&array2); 

List_DMA_PrependList(list1, list2);

/*Do other stuff*/

//Wait for DMA transfer to finish.
geneticc_dma_wait_for_transfer(list1);

```

***

### List_DMA_Prepend

Adds a list of values to the start of a list, using DMA.

**Prototypes/Overloads**
*	List_DMA_Prepend(list, value)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list that will receive the values.</td>
</tr>
<tr>
<td>value</td>
<td>Any</td>
<td>No</td>
<td>Value or pointer to a value.</td>
</tr>
</table>

**Returns**

`bool`	

True if the DMA transfer was registered. False if there was no capacity in the list, or if the maximum transfer count has been reached.

**Example**
``` C
int length = GENETICC_DMA_MIN_TRANSACTION_COUNT * 2;
int array[length];

//Fill the array with something
for(int i = 0; i < length ; i++)
{
	array[i] = i;
}

LIST_PTR list = Array_To_List(&array); 

List_DMA_Prepend(list, 0x0abccdd);

/*Do other stuff*/

//Wait for DMA transfer to finish.
geneticc_dma_wait_for_transfer(list);

```

***

### List_DMA_RemoveRange

Removes a range of values from a list, using DMA.

**Prototypes/Overloads**
*	List_DMA_RemoveRange(list,  index, length)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>index</td>
<td>index_t</td>
<td>No</td>
<td>The element to start removing at.</td>
</tr>
<tr>
<td>length</td>
<td>length_t</td>
<td>No</td>
<td>How many elements to remove.</td>
</tr>
</table>

**Returns**

`void`

**Example**
``` C
int length = GENETICC_DMA_MIN_TRANSACTION_COUNT;
int array[length];

//Fill the array with something
for(int i = 0; i < length ; i++)
{
	array[i] = i;
}

LIST_PTR list = Array_To_List(array);

List_RemoveRange(list, GENETICC_DMA_MIN_TRANSACTION_COUNT / 4, GENETICC_DMA_MIN_TRANSACTION_COUNT / 10);

/*Do other stuff*/

//Wait for DMA transfer to finish.
geneticc_dma_wait_for_transfer(list);
```

***

### List_RemoveAt

Removes an element from a list, at a specified index, using DMA.

**Prototypes/Overloads**
*	List_DMA_RemoveAt(list,  index)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>index</td>
<td>index_t</td>
<td>No</td>
<td>The element to start removing at.</td>
</tr>
</table>

**Returns**

`void`

**Example**
``` C
int length = GENETICC_DMA_MIN_TRANSACTION_COUNT;
int array[length];

//Fill the array with something
for(int i = 0; i < length ; i++)
{
	array[i] = i;
}

LIST_PTR list = Array_To_List(array);

List_DMA_RemoveAt(list, GENETICC_DMA_MIN_TRANSACTION_COUNT / 10);

/*Do other stuff*/

//Wait for DMA transfer to finish.
geneticc_dma_wait_for_transfer(list);
```

***

### List_DMA_Remove

Removes the first element from the list that matches value, using DMA.

**Prototypes/Overloads**
*	List_DMA_Remove(list, value)
*	List_DMA_Remove(list, value, *out_removed)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>value</td>
<td>Any</td>
<td>No</td>
<td>The value to remove from the list.</td>
</tr>
<tr>
<td>out_removed</td>
<td>bool*</td>
<td>Yes</td>
<td>Out parameter that returns true or false depending on if a value was removed.</td>
</tr>
</table>

**Returns**

`bool`

True if the DMA transfer was registered, or if there were no values to remove, out_removed will also be false. When False and out_removed true, the maximum transfer count has been reached.

**Example**
``` C
int length = GENETICC_DMA_MIN_TRANSACTION_COUNT;
int array[length];

//Fill the array with something
for(int i = 0; i < length ; i++)
{
	array[i] = i;
}

LIST_PTR list = Array_To_List(array);

bool out_removed;
List_DMA_Remove(list, 100, &out_removed);

/*Do other stuff*/

//Wait for DMA transfer to finish.
geneticc_dma_wait_for_transfer(list);

if(out_removed)
{
        //Do more stuff
}

```

***

### List_DMA_RemoveAll

Removes all elements from a list, that match the value, using DMA.

**Prototypes/Overloads**
*	List_DMA_RemoveAll(list, value)
*	List_DMA_RemoveAll(list, value, *out_remove_count)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>value</td>
<td>Any</td>
<td>No</td>
<td>The value used to determine what elements to remove from "list."</td>
</tr>
<tr>
<td>out_remove_count</td>
<td>uint32_t</td>
<td>Yes</td>
<td>A count of how many values were removed.</td>
</tr>
</table>

**Returns**

`bool`

True if the DMA transfer was registered, or if there were no values to remove, out_remove_count will also be 0. When False and out_remove_count > 0, the maximum transfer count has been reached.

**Example**
``` C
int length = GENETICC_DMA_MIN_TRANSACTION_COUNT;
int array[length];

//Fill the array with something
for(int i = 0; i < length ; i++)
{
	array[i] = i;
}

LIST_PTR list = Array_To_List(array);

uint32_t out_count;

List_DMA_RemoveAll(list, 0x0abbccdd, &out_count);

/*Do other stuff*/

//Wait for DMA transfer to finish.
geneticc_dma_wait_for_transfer(list);

if(out_count > 20)
{
       //Do stuff
}

```

***

### List_DMA_RemoveMatch

Removes the first element in the list, that satisfies the predicate's condition, using DMA.

**Prototypes/Overloads**
*	List_DMA_Remove(list, predicate)
*	List_DMA_Remove(list, predicate, *out_removed)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>predicate</td>
<td>PREDICATE</td>
<td>No</td>
<td>Function pointer of type PREDICATE, used to check if an element satisfies a condition.</td>
</tr>
<tr>
<td>out_removed</td>
<td>bool*</td>
<td>Yes</td>
<td>Out parameter that returns true or false depending on if a value was removed.</td>
</tr>
</table>

**Returns**

`bool`

True or false depending on if an item was matched and removed.

**Example**
``` C

bool predicate(const ELEMENT_PTR element)
{
	return *(int*)element % 2 == 1;
}

int length = GENETICC_DMA_MIN_TRANSACTION_COUNT;
int array[length];

//Fill the array with something
for(int i = 0; i < length ; i++)
{
	array[i] = i;
}

LIST_PTR list = Array_To_List(array);

List_DMA_RemoveMatch(list, predicate);

/*Do other stuff*/

//Wait for DMA transfer to finish.
geneticc_dma_wait_for_transfer(list);
```

***

### List_DMA_RemoveAllMatching

Removes all elements in the list that satisfies the predicate's condition, using DMA.

**Prototypes/Overloads**
*	List_DMA_RemoveAllMatching(list, predicate)
*	List_DMA_RemoveAllMatching(list, predicate, *out_remove_count)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>predicate</td>
<td>PREDICATE</td>
<td>No</td>
<td>Function pointer of type PREDICATE, used to check if an element satisfies a condition.</td>
</tr>
<tr>
<td>out_remove_count</td>
<td>uint32_t</td>
<td>Yes</td>
<td>A count of how many values were removed.</td>
</tr>
</table>

**Returns**

`bool`

True if the DMA transfer was registered, or if there were no values to remove, out_remove_count will also be 0. When False and out_remove_count > 0, the maximum transfer count has been reached.

**Example**
``` C

bool predicate(const ELEMENT_PTR element)
{
	return *(int*)element % 2 == 1;
}

int length = GENETICC_DMA_MIN_TRANSACTION_COUNT;
int array[length];

//Fill the array with something
for(int i = 0; i < length ; i++)
{
	array[i] = i;
}

LIST_PTR list = Array_To_List(array);

List_DMA_RemoveAllMatching(list, predicate);

/*Do other stuff*/

//Wait for DMA transfer to finish.
geneticc_dma_wait_for_transfer(list);
```

***

### List_DMA_RemoveMatch_Vargs

Removes the first element in the list, that satisfies the predicate's condition, using DMA.

**Prototypes/Overloads**
*	List_DMA_RemoveMatch_Vargs(list, predicate, arg_count, ap)
*	List_DMA_RemoveMatch_Vargs(list, predicate, arg_count, ap, *out_removed)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>predicate</td>
<td>PREDICATE_ARGS</td>
<td>No</td>
<td>Function pointer of type PREDICATE_ARGS, used to check if an element satisfies a condition.</td>
</tr>
<tr>
<td>arg_count</td>
<td>int</td>
<td>No</td>
<td>How many variadic arguments have been passed.</td>
</tr>
<tr>
<td>ap</td>
<td>va_list</td>
<td>No</td>
<td>The variadic arguments.</td>
</tr>
<tr>
<td>out_removed</td>
<td>bool*</td>
<td>Yes</td>
<td>True or false depending on if an item was matched and removed.</td>
</tr>
</table>

**Returns**

`bool`

True if the DMA transfer was registered, or if there were no values to remove, out_removed will also be false. When False and out_removed true, the maximum transfer count has been reached.

**Example**
``` C
bool predicate_args( const uint8_t* value, int arg_count, va_list ap)
{
	return *((int*)value) % va_arg(ap, int) == va_arg(ap, int);
}


bool example(LIST_PTR  list, int arg_count, ...)
{
	va_list ap;
	va_start(ap, arg_count);
	return List_DMA_RemoveMatch_Vargs(list, predicate_args, arg_count, ap);	
}

void main()
{
int length = GENETICC_DMA_MIN_TRANSACTION_COUNT;
int array[length];

//Fill the array with something
for(int i = 0; i < length ; i++)
{
	array[i] = i;
}

LIST_PTR list = Array_To_List(array);

example(list, 10, 2, 1);

/*Do other stuff*/

//Wait for DMA transfer to finish.
geneticc_dma_wait_for_transfer(list);
}

```

***

### List_DMA_RemoveAllMatching_Vargs

Removes all elements in the list that satisfies the predicate's condition, using DMA.

**Prototypes/Overloads**
*	List_DMA_RemoveAllMatching_Vargs(list, predicate, arg_count, ap)
*	List_DMA_RemoveAllMatching_Vargs(list, predicate, arg_count, ap, *out_remove_count)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>predicate</td>
<td>PREDICATE_ARGS</td>
<td>No</td>
<td>Function pointer of type PREDICATE_ARGS, used to check if an element satisfies a condition.</td>
</tr>
<tr>
<td>arg_count</td>
<td>int</td>
<td>No</td>
<td>How many variadic arguments have been passed.</td>
</tr>
<tr>
<td>ap</td>
<td>va_list</td>
<td>No</td>
<td>The variadic arguments.</td>
</tr>
<tr>
<td>out_remove_count</td>
<td>uint32_t</td>
<td>Yes</td>
<td>A count of how many values were removed.</td>
</tr>
</table>

**Returns**

`uint32_t`

Count of how many elements were removed from the list.

**Example**
``` C
bool predicate_args( const uint8_t* value, int arg_count, va_list ap)
{
	return *((int*)value) % va_arg(ap, int) == va_arg(ap, int);
}


bool example(LIST_PTR  list, int arg_count, ...)
{
	va_list ap;
	va_start(ap, arg_count);
	return List_RemoveAllMatching_Vargs(list, predicate_args, arg_count, ap);	
}

void main()
{
int length = GENETICC_DMA_MIN_TRANSACTION_COUNT;
int array[length];

//Fill the array with something
for(int i = 0; i < length ; i++)
{
	array[i] = i;
}

LIST_PTR list = Array_To_List(array);

example(list, 2, 10, 1);

/*Do other stuff*/

//Wait for DMA transfer to finish.
geneticc_dma_wait_for_transfer(list1);
}

```

***

### List_DMA_RemoveMatch_Args

Removes the first element in the list, that satisfies the predicate's condition, using DMA.

**Prototypes/Overloads**
*	List_DMA_RemoveMatch_Args(list, predicate, *out_removed, arg_count, ...)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>predicate</td>
<td>PREDICATE_ARGS</td>
<td>No</td>
<td>Function pointer of type PREDICATE_ARGS, used to check if an element satisfies a condition.</td>
</tr>
<tr>
<td>out_removed</td>
<td>bool*</td>
<td>Yes</td>
<td>True or false depending on if an item was matched and removed.</td>
</tr>
<tr>
<td>arg_count</td>
<td>int</td>
<td>No</td>
<td>How many variadic arguments have been passed.</td>
</tr>
<tr>
<td>...</td>
<td>Variadic</td>
<td>No</td>
<td>The variadic arguments.</td>
</tr>
</table>

**Returns**

`bool`

True if the DMA transfer was registered, or if there were no values to remove, out_removed will also be false. When False and out_removed true, the maximum transfer count has been reached.

**Example**
``` C
bool predicate_args( const uint8_t* value, int arg_count, va_list ap)
{
	return *((int*)value) % va_arg(ap, int) == va_arg(ap, int);
}


void main()
{
int length = GENETICC_DMA_MIN_TRANSACTION_COUNT;
int array[length];

//Fill the array with something
for(int i = 0; i < length ; i++)
{
	array[i] = i;
}

LIST_PTR list = Array_To_List(array);

List_DMA_RemoveMatch_Args(list, predicate_args, NULL, 2, 5 4);

/*Do other stuff*/

//Wait for DMA transfer to finish.
geneticc_dma_wait_for_transfer(list1);
}

```

***

### List_DMA_RemoveAllMatching_Args

Removes all elements in the list that satisfies the predicate's condition, using DMA.

**Prototypes/Overloads**
*	List_DMA_RemoveAllMatching_Args(list, predicate, *out_remove_count, arg_count, ...)

**Parameters**

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Optional</th>
<th>Description</th>
</tr>
<tr>
<td>list</td>
<td>LIST_PTR</td>
<td>No</td>
<td>Pointer to the list.</td>
</tr>
<tr>
<td>predicate</td>
<td>PREDICATE_ARGS</td>
<td>No</td>
<td>Function pointer of type PREDICATE_ARGS, used to check if an element satisfies a condition.</td>
</tr>
<tr>
<td>out_remove_count</td>
<td>uint32_t</td>
<td>Yes</td>
<td>A count of how many values were removed.</td>
</tr>
<tr>
<td>arg_count</td>
<td>int</td>
<td>No</td>
<td>How many variadic arguments have been passed.</td>
</tr>
<tr>
<td>...</td>
<td>Variadic</td>
<td>No</td>
<td>The variadic arguments.</td>
</tr>
</table>

**Returns**

`uint32_t`

Count of how many elements were removed from the list.

**Example**
``` C
bool predicate_args( const uint8_t* value, int arg_count, va_list ap)
{
	return *((int*)value) % va_arg(ap, int) == va_arg(ap, int);
}

void main()
{
int length = GENETICC_DMA_MIN_TRANSACTION_COUNT;
int array[length];

//Fill the array with something
for(int i = 0; i < length ; i++)
{
	array[i] = i;
}

LIST_PTR list = Array_To_List(array);

List_DMA_RemoveAllMatching_Args(list, predicate_args, 2, 5, 4);

/*Do other stuff*/

//Wait for DMA transfer to finish.
geneticc_dma_wait_for_transfer(list1);
}

```

***

## Internal Functions

## Internal Unsafe Functions

**_Coming Soon_**
