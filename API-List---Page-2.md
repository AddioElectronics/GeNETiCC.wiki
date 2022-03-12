# Contents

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


***

# Macros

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
	return *((int*)value) == 3 + 3;
}

int array[10] = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};

LIST_PTR list = Array_To_List(array);

bool exists = List_Exists(list, predicate);      //Returns true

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
