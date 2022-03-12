# Contents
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

***

# DMA Macros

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
